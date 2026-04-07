# 📦 `StepStartContainer` 详细解析

## 📋 核心功能概览

这个文件实现了 **API 实例升级流程中的容器启动步骤**，负责在目标主机上通过 Docker API 创建并启动一个运行新版本 API 的容器。这是升级流程中的**第四步**，也是最关键的一步——让新版本真正运行起来。

## 🏗️ 系统架构

### **容器部署架构**：
```
Control Plane (本地)                    Target Host (远程)
┌─────────────────┐                    ┌──────────────────────┐
│ StepStartContainer│  Docker API      │  Docker Engine       │
│                 │ ─────────────────> │  (Port: 2375)        │
│                 │    tcp://host:port │                      │
└─────────────────┘                    │  ┌────────────────┐  │
                                       │  │  API Container │  │
                                       │  │  v2.0.1        │  │
                                       │  └────────────────┘  │
                                       └──────────────────────┘
```

### **数据结构**：
```go
type StepStartContainer struct {
    conf        *config.Config              // 全局配置
    dao         dao.DAO                     // 数据访问层
    op          *api.ControlPlaneInstanceOperation  // 当前操作信息
    containerID string                      // 创建的容器ID（用于回滚）
}
```

### **容器挂载结构**：
```
Host Machine                          Container
┌─────────────────────────────────────────────────┐
│ /config-source/                                 │
│   └── config.yaml  ──────┐                      │
│                          │ Mount                │
│ /log-source/     ────────┼─────────┐            │
│                          │         │            │
│ /root/.kube/     ────────┼─────────┼─────┐      │
│                          ▼         ▼     ▼      │
│                    /config-target/ /log/ /.kube │
│                         Container内部            │
└─────────────────────────────────────────────────┘
```

## 🔍 详细逻辑分解

### **阶段 1: 初始化日志记录器 (42-45 行)**

```go
logger := log.Extract(ctx).WithFields(map[string]interface{}{
    "operationID": s.op.GetId(),
    "instanceID":  s.op.GetInstanceId(),
})
```

**作用**：
- 从上下文提取日志器
- 添加操作ID和实例ID字段
- 便于在分布式日志系统中追踪整个升级流程

**日志示例**：
```json
{
  "operationID": "op-12345",
  "instanceID": "api-inst-67890",
  "message": "start container success"
}
```

### **阶段 2: 获取目标版本信息 (47-51 行)**

```go
toVer, err := s.dao.CPVersion().Get(ctx, api.InstanceType_INSTANCE_TYPE_API, s.op.GetToVersionId())
if err != nil {
    logger.WithError(err).Errorf("[StepStartContainer] failed to get version")
    return err
}
```

**获取的版本信息**：
```go
toVer = &CPVersion{
    VersionID:    "ver-20231020-001",
    VersionName:  "v2.0.1",
    VersionImage: "registry.company.com/cache-api:v2.0.1",
    // ... 其他字段
}
```

**为什么需要查询版本？**
- ✅ 获取 Docker 镜像地址（`toVer.GetVersionImage()`）
- ✅ 获取版本名称（用于容器命名和标签）
- ✅ 确保版本存在且可用

### **阶段 3: 获取实例信息 (53-57 行)**

```go
instance, err := s.dao.CPApiInstance().Get(ctx, s.op.GetInstanceId())
if err != nil {
    logger.WithError(err).Errorf("[StepStartContainer] failed to get instance")
    return err
}
```

**获取的实例信息**：
```go
instance = &CPApiInstance{
    InstanceID: "api-inst-67890",
    HostIP:     "192.168.1.100",  // ⭐ 关键：目标主机IP
    Port:       8080,
    // ... 其他字段
}
```

**用途**：
- 🎯 **确定容器部署位置**：使用 `instance.GetHostIp()` 连接到远程 Docker Engine

### **阶段 4: 创建 Docker 客户端 (59-66 行)**

```go
cli, err := client.NewClientWithOpts(
    client.WithHost(fmt.Sprintf("tcp://%s:%s", instance.GetHostIp(), s.conf.Upgrade.DockerEnginePort)),
    client.WithVersion("1.40"),
)
if err != nil {
    logger.WithError(err).Errorf("[StepStartContainer] failed to new docker client")
    return err
}
```

**连接示例**：
```
连接地址: tcp://192.168.1.100:2375
API版本:  1.40 (兼容 Docker 18.09+)
```

**为什么使用远程 Docker？**
- Control Plane 运行在中心节点
- API 实例分布在不同的物理机上
- 通过 TCP 连接远程 Docker Engine 进行容器管理

**安全注意**⚠️：
```
生产环境应该：
1. 使用 TLS 加密（client.WithTLSClientConfig）
2. 配置证书验证
3. 限制 Docker Engine 暴露端口的访问权限
```

### **阶段 5: 准备配置文件路径 (68-69 行)**

```go
configFilename := filepath.Base(configcontroller.ConfigURI)
configPath := filepath.Join(s.conf.Upgrade.ConfigTargetDir, configFilename)
```

**路径解析**：
```go
// 假设：
configcontroller.ConfigURI = "gs://bucket/configs/config.yaml"
s.conf.Upgrade.ConfigTargetDir = "/app/config"

// 执行过程：
configFilename = filepath.Base("gs://bucket/configs/config.yaml") 
                // → "config.yaml"

configPath = filepath.Join("/app/config", "config.yaml")
            // → "/app/config/config.yaml"
```

**这个路径的用途**：
- 📍 指向容器内的配置文件位置
- 🔗 对应宿主机通过 Mount 挂载的配置目录
- 🚀 启动容器时作为命令行参数传入：`--config /app/config/config.yaml`

### **阶段 6: 检查环境变量 (71-73 行)**

```go
if os.Getenv("kms_server_token") == "" {
    logger.Errorf("[StepStartContainer] no kms_server_token")
}
```

**KMS Token 的作用**：
- 🔐 **Key Management Service** 令牌
- 用于访问加密服务（如解密数据库密码、API密钥等）
- 容器内的应用需要这个 token 来解密敏感配置

**注意**：这里只是警告日志，不会中断流程（可能是为了向后兼容）

### **阶段 7: 创建容器配置 (75-95 行)**

这是最核心的部分，让我们逐个分解配置项：

#### **7.1 容器配置（Container.Config）**

```go
&container.Config{
    Image: toVer.GetVersionImage(),
    Cmd:   []string{"--config", configPath, "--version", toVer.GetVersionName()},
    Labels: map[string]string{
        LabelKeyInstanceType: InstanceTypeCacheAPI,
        LabelKeyVersion:      toVer.GetVersionName(),
    },
    Env: []string{fmt.Sprintf("kms_server_token=%s", os.Getenv("kms_server_token"))},
}
```

**详细解析**：

| 配置项     | 值                                                           | 用途                       |
| ---------- | ------------------------------------------------------------ | -------------------------- |
| **Image**  | `registry.company.com/cache-api:v2.0.1`                      | 新版本的 Docker 镜像       |
| **Cmd**    | `["--config", "/app/config/config.yaml", "--version", "v2.0.1"]` | 容器启动命令参数           |
| **Labels** | `{"instance_type": "cache-api", "version": "v2.0.1"}`        | 元数据标签，用于识别和管理 |
| **Env**    | `["kms_server_token=xxx"]`                                   | 环境变量，传递加密服务令牌 |

**启动命令完整形式**：
```bash
# 容器内实际执行的命令
/app/cache-api \
  --config /app/config/config.yaml \
  --version v2.0.1
```

#### **7.2 主机配置（Container.HostConfig）**

```go
&container.HostConfig{
    RestartPolicy: container.RestartPolicy{Name: "on-failure", MaximumRetryCount: 10},
    Mounts: []mount.Mount{
        {Type: mount.TypeBind, Source: s.conf.Upgrade.ConfigSourceDir, Target: s.conf.Upgrade.ConfigTargetDir},
        {Type: mount.TypeBind, Source: s.conf.Upgrade.LogSourceDir, Target: BindLogDir},
        {Type: mount.TypeBind, Source: s.conf.Cluster.Kube.ConfigBasePath, Target: s.conf.Cluster.Kube.ConfigBasePath},
    },
    NetworkMode: "host",
}
```

**详细解析**：

##### **重启策略**
```go
RestartPolicy: {Name: "on-failure", MaximumRetryCount: 10}
```
- 🔄 **on-failure**：仅在容器异常退出时重启（退出码非0）
- 🔢 **最多重试 10 次**：避免无限重启循环
- ✅ **正常退出（exit 0）不会重启**

**行为示例**：
```
启动 → 异常退出(1) → 重启(1/10)
     → 异常退出(1) → 重启(2/10)
     → 异常退出(1) → 重启(3/10)
     ...
     → 异常退出(1) → 重启(10/10)
     → 异常退出(1) → 停止（达到最大重试次数）
```

##### **挂载点配置**

**Mount 1: 配置文件挂载**
```go
{Type: mount.TypeBind, Source: "/data/config", Target: "/app/config"}
```
```
Host:      /data/config/config.yaml
           └─────────────────────┐
Container:                /app/config/config.yaml

作用：让容器读取宿主机上的配置文件
读写：只读（容器不应修改配置）
```

**Mount 2: 日志目录挂载**
```go
{Type: mount.TypeBind, Source: "/data/logs", Target: "/log"}
```
```
Host:      /data/logs/
           └────────────────┐
Container:            /log/

作用：容器日志写入宿主机，便于持久化和查看
读写：读写（容器需要写入日志）
```

**Mount 3: Kubernetes 配置挂载**
```go
{Type: mount.TypeBind, Source: "/root/.kube", Target: "/root/.kube"}
```
```
Host:      /root/.kube/config
           └─────────────────────────┐
Container:                 /root/.kube/config

作用：容器内的应用需要访问 K8s 集群
用途：管理 K8s 资源（如创建 Pod、Service 等）
```

##### **网络模式**
```go
NetworkMode: "host"
```
- 🌐 **直接使用宿主机网络栈**
- 容器端口直接绑定到宿主机
- 无需端口映射（-p 8080:8080）
- 性能最优，但端口可能冲突

**网络示意**：
```
传统桥接模式：
  宿主机:8080 → 容器bridge:8080 → 容器进程:8080 (有性能损耗)

Host模式：
  宿主机:8080 → 容器进程:8080 (无额外转发)
```

#### **7.3 容器命名**

```go
ApiInstanceContainerName(toVer.GetVersionName())
// 返回类似: "cache-api-v2.0.1"
```

**命名规则**：
- 格式：`cache-api-{version}`
- 唯一性：同一主机上不能有同名容器
- 可读性：方便手动运维（`docker ps` 时容易识别）

### **阶段 8: 创建容器 (92-100 行)**

```go
resp, err := cli.ContainerCreate(ctx, &container.Config{...}, &container.HostConfig{...}, nil, nil, "cache-api-v2.0.1")
if err != nil {
    logger.WithError(err).Errorf("failed to create contanier")  // 注意：拼写错误 contanier
    return err
}

s.containerID = resp.ID

logger = logger.WithField("containerID", resp.ID)
logger.Infof("succeed to create container")
```

**此时容器状态**：
```
状态：Created（已创建，未启动）
ID：  sha256:abc123...（64位哈希）
状态码：docker ps -a 可见，但 Status 为 Created
```

**为什么分两步（Create + Start）？**
- ✅ 解耦操作：创建失败和启动失败可以分别处理
- ✅ 保存 ID：在启动前保存容器ID，用于回滚
- ✅ 配置验证：Docker 会在 Create 阶段验证配置合法性

### **阶段 9: 等待端口准备 (102-103 行)**

```go
// wait 3s for ports are ready
time.Sleep(3 * time.Second)
```

**为什么等待？**
- 🔌 某些环境下，端口绑定需要时间
- 🚦 避免立即启动时端口冲突
- ⚠️ **这是一个 workaround**，更好的做法是轮询检查端口状态

**可能的问题**：
```
如果端口被旧容器占用：
  3秒后启动 → 端口冲突 → 启动失败
  
更好的方案：
  检查端口是否被占用 → 等待/清理 → 再启动
```

### **阶段 10: 启动容器 (105-109 行)**

```go
logger.Info("begin to start container")
if err := cli.ContainerStart(ctx, resp.ID, types.ContainerStartOptions{}); err != nil {
    logger.WithError(err).Errorf("failed to start container")
    return err
}
```

**状态转换**：
```
Created → Starting → Running/Exited
```

**启动过程**：
```
1. Docker Engine 分配资源（CPU、内存）
2. 设置 cgroup 和 namespace 隔离
3. 挂载文件系统和 Mount
4. 配置网络（host 模式直接使用宿主机网络）
5. 执行容器入口点（ENTRYPOINT）和命令（CMD）
```

### **阶段 11: 等待容器启动 (111-112 行)**

```go
// Wait 3s for container starting
time.Sleep(3 * time.Second)
```

**为什么等待？**
- 🏃 容器启动需要时间（拉起进程、初始化）
- 📡 应用监听端口需要时间
- 🔍 给下一步的健康检查留出缓冲

### **阶段 12: 循环检查容器状态 (114-132 行)**

```go
for i := 0; i < 10; i++ {
    // Check container is running or not
    info, err := cli.ContainerInspect(ctx, resp.ID)
    if err != nil {
        logger.WithError(err).Errorf("failed to inspect container")
        return err
    }

    if info.State.Running {
        break
    }

    time.Sleep(3 * time.Second)

    if i == 9 {
        logger.Errorf("container is not running")
        return fmt.Errorf("container is not running")
    }
}
```

**检查逻辑**：
```
循环 10 次，每次间隔 3 秒
总超时时间：30 秒

第 0 次: 检查 → 未运行 → 等待 3s
第 1 次: 检查 → 未运行 → 等待 3s
第 2 次: 检查 → 正在运行 → 退出循环 ✅
...
第 9 次: 检查 → 未运行 → 返回错误 ❌
```

**ContainerInspect 返回的状态**：
```go
info.State = {
    Status:     "running",      // running/exited/paused
    Running:    true,
    Paused:     false,
    Restarting: false,
    Dead:       false,
    ExitCode:   0,
    Error:      "",
    StartedAt:  "2023-10-20T10:30:00Z",
    FinishedAt: "0001-01-01T00:00:00Z",
}
```

**为什么需要循环检查？**
- 🐌 容器启动有延迟（可能需要几秒到十几秒）
- 💥 容器可能启动后立即崩溃
- 🔍 确保容器真正稳定运行

**可能的失败场景**：
```
场景 1：配置错误
  启动 → 解析配置失败 → 退出(1) → 重启 → 失败 → ...

场景 2：端口冲突
  启动 → 监听端口失败 → 退出(1) → 重启 → 失败 → ...

场景 3：依赖服务不可用
  启动 → 连接数据库失败 → 退出(1) → 重启 → 失败 → ...
```

### **阶段 13: 记录成功日志 (134-136 行)**

```go
logger.Infof("start container success")

return nil
```

**此时系统状态**：
```
✅ 容器已创建
✅ 容器正在运行
✅ 应用进程已启动
⏳ 等待应用完全就绪（可能需要后续健康检查）
```

## 🔄 回滚机制（Rollback 方法）

### **回滚逻辑 (139-167 行)**

```go
func (s *StepStartContainer) Rollback(ctx context.Context) error {
    if s.containerID == "" {
        return nil  // 容器未创建，无需回滚
    }

    logger := log.Extract(ctx).WithFields(map[string]interface{}{
        "operationID": s.op.GetId(),
        "instanceID":  s.op.GetInstanceId(),
    })

    instance, err := s.dao.CPApiInstance().Get(ctx, s.op.GetInstanceId())
    if err != nil {
        logger.WithError(err).Errorf("[StepStartContainer] failed to get instance")
        return err
    }

    cli, err := client.NewClientWithOpts(
        client.WithHost(fmt.Sprintf("tcp://%s:%s", instance.GetHostIp(), s.conf.Upgrade.DockerEnginePort)),
        client.WithVersion("1.40"),
    )

    err = cli.ContainerRemove(ctx, s.containerID, types.ContainerRemoveOptions{Force: true})
    if err != nil {
        logger.WithError(err).Errorf("[StepStartContainer] Failed to remove container")
        return err
    }

    return nil
}
```

**回滚场景**：
```
正常流程：
  StepPullImage → StepStopService → StepInitConfig → StepStartContainer → StepHealthCheck
                                                              ↓
                                                          启动失败
                                                              ↓
                                                       触发回滚 ⬅️
                                                              ↓
                                                  删除刚创建的容器
```

**Force Remove 的作用**：
```go
types.ContainerRemoveOptions{Force: true}
```
- 🔨 强制删除，即使容器正在运行
- 📦 等价于 `docker rm -f <container_id>`
- 🧹 清理失败的部署，避免遗留容器

**回滚的幂等性**：
```go
if s.containerID == "" {
    return nil  // 容器未创建，直接返回成功
}
```
- ✅ 多次调用 Rollback 不会出错
- ✅ 如果容器已被删除，Force 删除会返回错误（但这里会传播错误）

**潜在改进点**：
```go
// 更健壮的回滚
err = cli.ContainerRemove(ctx, s.containerID, types.ContainerRemoveOptions{Force: true})
if err != nil && !client.IsErrNotFound(err) {  // 忽略"容器不存在"的错误
    logger.WithError(err).Errorf("[StepStartContainer] Failed to remove container")
    return err
}
```

## 🎯 完整使用场景

### **场景 1：正常升级流程**

```go
// 步骤序列
pipeline := []Step{
    NewStepPullImage(...),       // 1. 拉取新镜像
    NewStepStopService(...),     // 2. 停止旧服务
    NewStepInitConfig(...),      // 3. 初始化配置
    NewStepStartContainer(...),  // 4. ⭐ 启动新容器
    NewStepHealthCheck(...),     // 5. 健康检查
}

for _, step := range pipeline {
    if err := step.Run(ctx); err != nil {
        // 回滚所有已执行的步骤
        for i := len(executed) - 1; i >= 0; i-- {
            executed[i].Rollback(ctx)
        }
        return err
    }
    executed = append(executed, step)
}
```

**时间线**：
```
T+0s:  StepPullImage        → 拉取镜像 registry.company.com/cache-api:v2.0.1
T+30s: StepStopService      → 停止旧容器 cache-api-v1.5.0
T+33s: StepInitConfig       → 保存配置 /data/config/config.yaml
T+35s: StepStartContainer   → 启动新容器 cache-api-v2.0.1
       ├─ 创建容器 (3s)
       ├─ 等待端口 (3s)
       ├─ 启动容器 (3s)
       └─ 检查运行 (最多 30s)
T+44s: StepHealthCheck      → 验证服务可用
T+50s: 升级完成 ✅
```

### **场景 2：启动失败回滚**

```go
// 容器启动失败
step := NewStepStartContainer(conf, dao, op)

err := step.Run(ctx)
// 返回错误: "container is not running"

// 触发回滚
step.Rollback(ctx)
// 删除刚创建的容器

// 系统状态恢复
// - 新容器已删除
// - 旧容器仍在运行（由 StepStopService 的回滚恢复）
// - 配置文件回滚到旧版本
```

**回滚流程图**：
```
StepStartContainer.Run()
    ↓
创建容器成功 (ID: abc123)
    ↓
启动容器成功
    ↓
循环检查容器状态 (10次)
    ├─ 第1次: 未运行
    ├─ 第2次: 未运行
    ├─ 第3次: 未运行
    ...
    └─ 第10次: 未运行 ❌
         ↓
    返回错误: "container is not running"
         ↓
    触发回滚链
         ↓
StepStartContainer.Rollback()
    ↓
docker rm -f abc123
    ↓
容器已删除 ✅
```

### **场景 3：多实例并发升级**

```go
// 假设有 10 个 API 实例需要升级
instances := []string{
    "api-inst-1", "api-inst-2", ..., "api-inst-10"
}

// 并发升级（受限于并发数）
var wg sync.WaitGroup
semaphore := make(chan struct{}, 3)  // 最多3个实例同时升级

for _, instanceID := range instances {
    wg.Add(1)
    go func(id string) {
        defer wg.Done()
        semaphore <- struct{}{}        // 获取信号量
        defer func() { <-semaphore }() // 释放信号量

        op := getOperationForInstance(id)
        step := NewStepStartContainer(conf, dao, op)
        
        if err := step.Run(ctx); err != nil {
            log.Errorf("failed to upgrade instance %s: %v", id, err)
            step.Rollback(ctx)
            return
        }
        
        log.Infof("successfully upgraded instance %s", id)
    }(instanceID)
}

wg.Wait()
```

**并发控制**：
- 🚦 信号量限制并发数（避免同时升级过多实例）
- 🎯 每个实例连接到不同的主机（不同的 Docker Engine）
- 🔒 容器名称包含版本号，避免冲突

## 💡 设计亮点

### **1. 两阶段容器创建** 🏗️
```go
// 阶段1: 创建
resp, err := cli.ContainerCreate(...)
s.containerID = resp.ID  // 保存ID用于回滚

// 阶段2: 启动
err := cli.ContainerStart(ctx, resp.ID, ...)
```
- ✅ **解耦配置和运行**：创建失败不会启动
- ✅ **支持回滚**：保存容器ID后可以在任何时候清理
- ✅ **配置验证**：Docker 在创建时验证所有配置

### **2. 渐进式健康检查** 🔍
```go
time.Sleep(3 * time.Second)  // 初始等待
for i := 0; i < 10; i++ {     // 循环检查
    if info.State.Running {
        break                 // 成功退出
    }
    time.Sleep(3 * time.Second)
}
```
- ✅ **容忍启动延迟**：给应用足够的启动时间
- ✅ **及早失败检测**：不等到超时就能发现问题
- ✅ **避免假阳性**：多次检查确保稳定运行

### **3. 远程 Docker 管理** 🌐
```go
client.WithHost(fmt.Sprintf("tcp://%s:%s", instance.GetHostIp(), dockerPort))
```
- ✅ **中心化控制**：一个 Control Plane 管理多个主机
- ✅ **灵活部署**：容器可以部署到任意主机
- ✅ **便于扩展**：添加新主机无需修改代码

### **4. Host 网络模式** ⚡
```go
NetworkMode: "host"
```
- ✅ **性能最优**：无 NAT 转发开销
- ✅ **简化配置**：无需端口映射
- ⚠️ **注意端口冲突**：需要确保端口未被占用

### **5. 完善的挂载配置** 📦
```go
Mounts: []mount.Mount{
    {Type: mount.TypeBind, Source: configDir, Target: configDir},  // 配置
    {Type: mount.TypeBind, Source: logDir, Target: "/log"},        // 日志
    {Type: mount.TypeBind, Source: kubeConfig, Target: kubeConfig}, // K8s
}
```
- ✅ **配置热更新**：修改宿主机配置，容器内立即生效
- ✅ **日志持久化**：容器删除后日志仍保留
- ✅ **K8s 集成**：容器内可管理 K8s 资源

### **6. 优雅的回滚机制** ♻️
```go
func (s *StepStartContainer) Rollback(ctx context.Context) error {
    if s.containerID == "" {
        return nil  // 幂等性
    }
    cli.ContainerRemove(ctx, s.containerID, types.ContainerRemoveOptions{Force: true})
}
```
- ✅ **幂等操作**：多次回滚不会出错
- ✅ **强制清理**：确保容器被删除
- ✅ **无残留**：失败的部署完全清理

### **7. 结构化日志** 📊
```go
logger := log.Extract(ctx).WithFields(map[string]interface{}{
    "operationID": s.op.GetId(),
    "instanceID":  s.op.GetInstanceId(),
    "containerID": resp.ID,
})
```
- ✅ **可追踪性**：通过 operationID 追踪整个升级流程
- ✅ **可调试性**：包含所有关键ID
- ✅ **可分析性**：结构化日志便于聚合分析

## 📊 数据流图

```
NewStepStartContainer(conf, dao, op)
    │
    ▼
┌───────────────────────────────────┐
│  Run(ctx)                         │
│                                   │
│  1. 初始化日志器                   │
│     ├─ operationID                │
│     └─ instanceID                 │
└──────────────┬────────────────────┘
               │
               ▼
┌───────────────────────────────────┐
│  2. 查询数据库                     │
│     ├─ 获取目标版本信息            │
│     │  └─ toVer.VersionImage      │
│     └─ 获取实例信息                │
│        └─ instance.HostIP         │
└──────────────┬────────────────────┘
               │
               ▼
┌───────────────────────────────────┐
│  3. 连接远程 Docker               │
│     tcp://192.168.1.100:2375      │
└──────────────┬────────────────────┘
               │
               ▼
┌───────────────────────────────────┐
│  4. 准备容器配置                   │
│     ├─ Image: cache-api:v2.0.1    │
│     ├─ Cmd: [--config, --version] │
│     ├─ Mounts: [config, log, kube]│
│     ├─ Env: [kms_server_token]    │
│     └─ NetworkMode: host          │
└──────────────┬────────────────────┘
               │
               ▼
┌───────────────────────────────────┐
│  5. 创建容器                       │
│     docker create                 │
│     └─ 保存 containerID           │
└──────────────┬────────────────────┘
               │
               ▼
┌───────────────────────────────────┐
│  6. 等待端口准备                   │
│     sleep 3s                      │
└──────────────┬────────────────────┘
               │
               ▼
┌───────────────────────────────────┐
│  7. 启动容器                       │
│     docker start                  │
└──────────────┬────────────────────┘
               │
               ▼
┌───────────────────────────────────┐
│  8. 等待启动                       │
│     sleep 3s                      │
└──────────────┬────────────────────┘
               │
               ▼
┌───────────────────────────────────┐
│  9. 循环检查状态 (10次)            │
│     ├─ docker inspect             │
│     ├─ info.State.Running?        │
│     └─ sleep 3s                   │
└──────┬───────────────┬────────────┘
    YES│               │NO (10次后)
       │               │
       ▼               ▼
┌─────────────┐ ┌─────────────────┐
│  成功返回    │ │  返回错误        │
└─────────────┘ │  ├─ 触发回滚     │
                │  └─ 删除容器     │
                └─────────────────┘
```

## 📝 总结

`StepStartContainer` 是 API 升级流程中的**核心执行步骤**，它实现了：

1. ✅ **远程容器部署**：通过 Docker API 在远程主机上创建和启动容器
2. ✅ **完善的配置**：挂载配置、日志、K8s 证书等必要资源
3. ✅ **健壮的启动检查**：多次验证容器真正运行
4. ✅ **优雅的回滚机制**：失败时清理创建的资源
5. ✅ **结构化日志**：便于追踪和调试
6. ✅ **高性能网络**：使用 host 模式避免性能损失

**关键特点**：
- 🔐 **安全**：传递 KMS token，支持加密配置
- 🚀 **高效**：host 网络模式，无额外转发
- 🔄 **可靠**：重启策略 + 健康检查，确保服务稳定
- 🧹 **清洁**：完善的回滚机制，不留残留资源
- 📊 **可观测**：结构化日志，便于监控和调试

**改进建议**：
1. ⚠️ 用端口探测替代硬编码的 `sleep`
2. ⚠️ 在回滚时忽略"容器不存在"错误
3. ⚠️ 添加容器健康检查配置（Healthcheck）
4. ⚠️ 考虑使用 TLS 加密 Docker 连接

这是一个典型的**容器化应用部署最佳实践**，适用于需要远程管理多个容器实例的场景！🚀
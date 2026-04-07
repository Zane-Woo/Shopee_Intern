## 📡 事件触发机制：从 API 变更到 Operator 调谐

> **前置知识**：在深入 Reconcile 函数逻辑之前，先理解整个调谐过程是如何被触发的。

### 🎯 核心问题

当 CacheAPI 修改 Cluster CR（比如打上软删除注解）时，Operator 是如何感知到变化并触发 Reconcile 的？

### 📊 完整流程图

```
CacheAPI (修改 Cluster CR)
    ↓ 1. 构造 Patch
getPatch() → 生成 JSON Patch
    ↓
    ↓ 2. 调用 K8s API
clientset.Patch(Cluster CR)
    ↓
    ↓ 3. HTTP 请求
┌─────────────────────────────────┐
│      Kubernetes APIServer       │
│  (唯一能访问 etcd 的组件)        │
└─────────────────────────────────┘
    ↓ 4. 验证 & 准入
Admission Controllers 校验
    ↓
    ↓ 5. 持久化
更新 etcd 中的 Cluster 对象
    ↓
    ↓ 6. 触发 Watch
etcd Watch 机制通知 APIServer
    ↓
    ↓ 7. 推送事件
APIServer 推送 Update 事件
    ↓
┌─────────────────────────────────┐
│         Operator 侧              │
└─────────────────────────────────┘
    ↓ 8. Reflector 接收
List/Watch 接口收到变更
    ↓
    ↓ 9. 放入队列
Delta FIFO Queue
    ↓
    ↓ 10. Informer 处理
更新 Local Cache + 触发回调
    ↓
    ↓ 11. 入队
Work Queue (namespace/name)
    ↓
    ↓ 12. Worker 取出
Cluster Controller Worker
    ↓
    ↓ 13. 调用 Reconcile
Reconcile(ctx, req)
    ↓
    ↓ 14. 获取最新对象
从 Local Cache 获取 Cluster
    ↓
    ↓ 15. 检测变更
检查注解、Spec、Status 变化
    ↓
✅ 开始执行调谐逻辑！
```

---

### 📝 详细步骤解析

#### **第一阶段：CacheAPI 发起变更**

##### **Step 1-2: 构造并发送 Patch**

```go
// api/cluster/service/deletecluster/s1_delete_cluster.go
// 1. 生成 Patch（以软删除为例）
patch, err := s.getPatch(hardDeleteDelayDuration)
// 生成的 Patch 内容：
{
  "metadata": {
    "annotations": {
      "cc.shopee.io/cluster-deletion-timestamp": "2025-11-14T10:30:00Z",
      "cc.shopee.io/hard-delete-delay": "7200"  // 2小时后硬删除
    }
  }
}

// 2. 调用 K8s Client 发送 Patch
err = s.clusterClient.Patch(
    ctx,
    clusterName,
    types.MergePatchType,  // Patch 类型
    patch,
)
```

**关键点：**
- 使用 **MergePatch** 类型（只更新指定字段）
- 只修改 `metadata.annotations`，不影响 `spec` 或 `status`

---

#### **第二阶段：APIServer 处理请求**

##### **Step 3: HTTP 请求到达 APIServer**

```http
PATCH /apis/cc.shopee.io/v1/namespaces/elastic-28cmj/clusters/elastic-28cmj
Host: kubernetes-api-server:6443
Content-Type: application/merge-patch+json
Authorization: Bearer <token>

{
  "metadata": {
    "annotations": {
      "cc.shopee.io/cluster-deletion-timestamp": "2025-11-14T10:30:00Z"
    }
  }
}
```

##### **Step 4: 准入控制器验证**

```
MutatingAdmissionWebhook
    ↓ 可能修改请求（添加默认值）
ValidatingAdmissionWebhook
    ↓ 验证请求是否合法
RBAC 鉴权
    ↓ 检查用户是否有 PATCH 权限
Schema 验证
    ↓ 确保 Patch 符合 CRD 定义
```

##### **Step 5: 更新 etcd**

```
APIServer 写入 etcd：

旧对象（resourceVersion: "12345"）：
{
  "metadata": {
    "annotations": {},
    "resourceVersion": "12345"
  }
}

新对象（resourceVersion: "12346"）：
{
  "metadata": {
    "annotations": {
      "cc.shopee.io/cluster-deletion-timestamp": "2025-11-14T10:30:00Z"
    },
    "resourceVersion": "12346"  ← 版本号递增
  }
}
```

**关键字段变化：**
- ✅ `annotations` 新增删除时间戳
- ✅ `resourceVersion` 递增（12345 → 12346）
- ✅ `generation` 不变（因为 `spec` 未变）

---

#### **第三阶段：etcd Watch 触发**

##### **Step 6: etcd 通知 APIServer**

```go
// etcd 的 Watch 机制
etcd.Watch("/registry/cc.shopee.io/clusters/...", func(event) {
    // event.Type = UPDATE
    // event.PrevKV = 旧对象
    // event.KV = 新对象
    
    APIServer.notifyWatchers(event)
})
```

etcd 检测到 key 变化，推送 **UPDATE** 事件。

---

#### **第四阶段：Operator Informer 接收事件**

##### **Step 7-8: APIServer 推送 & Reflector 接收**

```go
// Operator 启动时建立的 Watch 连接
clientset.Watch(
    "/apis/cc.shopee.io/v1/clusters",
    resourceVersion: "12345",
)

// APIServer 推送事件（HTTP/2 长连接）
{
  "type": "MODIFIED",  // 事件类型
  "object": {
    "apiVersion": "cc.shopee.io/v1",
    "kind": "Cluster",
    "metadata": {
      "name": "elastic-28cmj",
      "namespace": "elastic-28cmj",
      "resourceVersion": "12346",  ← 新版本
      "annotations": {
        "cc.shopee.io/cluster-deletion-timestamp": "2025-11-14T10:30:00Z"
      }
    },
    "spec": {...},
    "status": {...}
  }
}
```

**Watch 机制特点：**
- 🔌 **长连接**：HTTP/2 长连接，实时推送
- 📦 **增量传输**：只传输变化的对象
- 🔁 **断线重连**：从 `resourceVersion` 续传

##### **Step 9: 放入 Delta FIFO Queue**

```go
// client-go/tools/cache/reflector.go
func (r *Reflector) watchHandler(w watch.Interface) error {
    for {
        event := <-w.ResultChan()
        
        switch event.Type {
        case watch.Modified:
            // 放入 Delta FIFO 队列
            r.store.Update(event.Object)
            // Delta = {Type: Updated, Object: Cluster}
        }
    }
}
```

**Delta FIFO 队列作用：**
- 📋 **缓冲事件**：避免阻塞 Reflector
- 🎯 **去重**：合并同一对象的多个事件
- 📝 **记录操作类型**：Added/Updated/Deleted/Sync

---

#### **第五阶段：Informer 处理与回调**

##### **Step 10: Informer 处理事件**

```go
// client-go/tools/cache/controller.go
func (c *controller) processLoop() {
    for {
        obj := c.config.Queue.Pop()  // 从 Delta FIFO 取出
        
        // 1. 更新本地缓存
        c.config.Process(obj)
        // Local Store["elastic-28cmj/elastic-28cmj"] = 最新 Cluster
        
        // 2. 触发事件回调
        for _, handler := range c.eventHandlers {
            handler.OnUpdate(oldObj, newObj)
        }
    }
}
```

**Informer 做两件事：**
1. ✅ **更新 Local Cache**：缓存最新 Cluster 对象
2. ✅ **触发回调函数**：调用 `UpdateFunc`

##### **Step 11: 回调函数入队**

```go
// controller-runtime 注册的回调
OnUpdate: func(oldObj, newObj interface{}) {
    // 1. 提取 key
    key := "elastic-28cmj/elastic-28cmj"
    
    // 2. 检测到变化（annotations 不同）
    
    // 3. 添加到 Work Queue
    workQueue.Add(key)
}
```

**Work Queue 特点：**
- 🎯 **去重**：相同 key 只保留一个
- 📊 **限流**：避免频繁调谐
- 🔄 **重试**：失败后指数退避

---

#### **第六阶段：Controller Reconcile**

##### **Step 12-13: Worker 取出并调用 Reconcile**

```go
// operator/internal/controller/cluster_controller.go

// Worker goroutine（默认 200 个并发）
func (r *ClusterReconciler) worker() {
    for {
        // 从 Work Queue 取出 key
        key := workQueue.Get()  // "elastic-28cmj/elastic-28cmj"
        
        // 调用 Reconcile 方法
        result, err := r.Reconcile(ctx, reconcile.Request{
            NamespacedName: key,
        })
        
        // 处理结果
        if err != nil {
            workQueue.AddRateLimited(key)  // 重试
        } else if result.Requeue {
            workQueue.AddAfter(key, result.RequeueAfter)
        }
    }
}
```

##### **Step 14-15: 获取对象并检测变更**

```go
// Reconcile 方法开始
func (r *ClusterReconciler) Reconcile(ctx context.Context, req ctrl.Request) {
    // 1. 从 Local Cache 获取最新对象
    cluster := &v1.Cluster{}
    err := r.Get(ctx, req.NamespacedName, cluster)
    // 此时拿到的是带删除注解的最新对象！
    
    // 2. 检测变更
    if _, ok := cluster.Annotations["cc.shopee.io/cluster-deletion-timestamp"]; ok {
        // ✅ 检测到软删除注解！
        return r.HandleDelete(ctx, cluster)
    }
    
    // 3. 继续后续调谐逻辑...
}
```

**✅ 至此，完成从 API 变更到 Reconcile 执行的全流程！**

---

### 🎯 关键时间线

```
T0:  CacheAPI Patch 请求发出
     ↓ ~10ms
T1:  APIServer 验证并写入 etcd
     ↓ ~1ms
T2:  etcd Watch 通知 APIServer
     ↓ ~1ms
T3:  APIServer 推送给 Operator
     ↓ ~1ms
T4:  Reflector 接收事件
     ↓ ~1ms
T5:  Delta FIFO 入队
     ↓ ~1ms
T6:  Informer 处理（更新缓存 + 回调）
     ↓ ~1ms
T7:  Work Queue 入队
     ↓ ~几毫秒到几秒（取决于队列长度）
T8:  Worker 取出 Key
     ↓ ~1ms
T9:  Reconcile 执行

总延迟：通常 20-100ms（不含排队时间）
```

---

### 💡 核心设计亮点

#### 1️⃣ **Local Cache 的价值**

```
如果每次都查 APIServer：
❌ APIServer 压力大
❌ 网络延迟高
❌ 可能被限流

使用 Local Cache：
✅ 读取速度快（内存）
✅ 减轻 APIServer 压力
✅ APIServer 短暂不可用也能工作
```

#### 2️⃣ **Work Queue 的价值**

```
直接在回调里执行：
❌ 可能阻塞 Informer
❌ 无法去重
❌ 无法控制并发

使用 Work Queue：
✅ 解耦生产者和消费者
✅ 自动去重（相同 key）
✅ 支持限流和重试
✅ 控制并发数
```

#### 3️⃣ **只传 namespace/name 的原因**

```
如果队列存完整对象：
❌ 内存占用大
❌ 可能不是最新的

只传 key：
✅ 内存占用小
✅ Reconcile 时拿最新的
✅ 天然去重
```

---

### 🔍 调试技巧

#### 1. 查看 Operator 日志

```bash
kubectl logs -n operator-system deployment/cache-operator -f | grep "elastic-28cmj"
```

输出示例：
```
2025-11-14T10:30:00.123Z  INFO  Reconcile triggered  {"cluster": "elastic-28cmj", "rv": "12346"}
2025-11-14T10:30:00.125Z  INFO  Detected deletion    {"timestamp": "2025-11-14T10:30:00Z"}
```

#### 2. Watch Cluster 变化

```bash
kubectl get cluster elastic-28cmj -n elastic-28cmj -o yaml --watch
```

#### 3. 查看 API 审计日志

```bash
grep "PATCH.*clusters/elastic-28cmj" /var/log/kubernetes/audit.log
```

---

### 📚 小结

**完整链路：**

```
CacheAPI Patch
    → APIServer 验证
    → etcd 持久化
    → etcd Watch 触发
    → APIServer 推送
    → Reflector 接收
    → Delta FIFO 缓冲
    → Informer 处理（更新缓存 + 回调）
    → Work Queue 入队
    → Worker 取出
    → Reconcile 执行 ✅
```

**三大核心机制：**
- 🎯 **Watch 机制**：实时推送变更
- 💾 **Local Cache**：高效读取
- 📋 **队列解耦**：异步处理

理解了这个机制，就能明白为什么 Operator 能如此高效地响应集群变化！

---

## ** Cluster Reconcile 函数详细执行逻辑**

这是 Redis 集群调谐的核心函数,采用**流水线式调谐模式**,让我逐步解析:

---

### **前置准备阶段 (67-97行)**

#### **1. 创建 PatchHelper (67-70行)**
```go
patchHelper, err := patch.NewHelper(c.Cluster, c.Client)
```
- 创建一个补丁助手,用于在函数结束时高效更新 Cluster 对象
- 只会更新实际变化的字段,避免不必要的 API 调用

#### **2. Defer 收尾逻辑 (72-97行)**
这是一个**延迟执行函数**,在 Reconcile 函数返回前执行:

```go
defer func() {
    // 1. 如果集群已删除,清理监控指标
    if hasDeleted {
        runtimeprom.DelClusterMetrics(...)
        return
    }
    
    // 2. 更新 Status 状态
    c.updateStatus(ctx)
    
    // 3. 将所有变更 Patch 回 etcd
    changes, err := patchHelper.Patch(context.TODO(), c.Cluster)
    
    // 4. 如果集群异常,10秒后重新调谐
    if c.Status.Phase == ccv1.ClusterPhaseUnavailable || 
       c.Status.Phase == ccv1.ClusterPhaseUnexpected ||
       isRedisSlotMissing {
        result = ctrl.Result{RequeueAfter: 10 * time.Second}
    }
}()
```

---

### **第一阶段: OnOff 控制 (99-102行)**

```go
result, err = c.ReconcileOnOff(ctx)
```

**作用**: 处理集群的暂停/恢复和 Takeover 功能

**详细逻辑**:
```go
func (c *Cluster) ReconcileOnOff(ctx context.Context) {
    // 1. 如果集群未暂停,打开 Shards 和 Proxy 的调谐
    if !c.Spec.Paused {
        c.OpenShardsReconcile(ctx)  // 恢复 Shard 调谐
        c.OpenProxyReconcile(ctx)   // 恢复 Proxy 调谐
    }
    
    // 2. 处理 Takeover 功能(故障转移)
    if c.Spec.EnableTakeover {
        c.EnableShardsTakeover(ctx)  // 启用自动故障转移
    } else {
        c.DisableShardsTakeover(ctx) // 禁用自动故障转移
    }
}
```

---

### **第二阶段: 删除处理 (104-118行)**

#### **1. 处理 K8s 删除 (104-106行)**
```go
if !c.DeletionTimestamp.IsZero() {
    return c.HandlePreDelete(ctx)
}
```
- 当在 K8s 中执行 `kubectl delete cluster xxx` 时
- `DeletionTimestamp` 会被设置
- 执行删除前的清理工作

#### **2. 确保 Finalizer (108-111行)**
```go
err = c.EnsureFinalizer()
```
- 添加 Finalizer,防止 K8s 立即删除资源
- 确保有机会执行清理逻辑

#### **3. 软删除处理 (113-118行)**
```go
if c.hasDeletionTimestampAnnotation() {
    hasDeleted, result, retErr = c.TryDelete(ctx)
}
```
- 检查是否有删除标记的 Annotation
- 执行软删除逻辑(可能支持恢复)
- 与 K8s 原生的硬删除不同

---

### **第三阶段: 核心调谐流水线 (120-136行)**

这是**最核心**的部分,按顺序执行 6 个调谐阶段:

```go
phases := []func(context.Context) (ctrl.Result, error){
    c.EnsurePubs,              // 1. 确保 PUB 资源
    c.ReconcileBootstrapping,   // 2. 引导初始化
    c.ReconcileRelocation,      // 3. Pod 迁移调谐
    c.ReconcileScaling,         // 4. 扩缩容调谐
    c.ReconcileUpgrading,       // 5. 升级调谐
    c.ReconcileCleanup,         // 6. 清理调谐
}

for _, phase := range phases {
    result, retErr = phase(ctx)
    if retErr != nil || !result.IsZero() {
        return result, retErr  // 任何阶段失败都会中断后续阶段
    }
}
```

#### **重要特性**:
- **顺序执行**: 前一个阶段完成才会执行下一个
- **短路机制**: 任何阶段返回非零 `result` 或错误,立即中断
- **重新排队**: 返回 `RequeueAfter` 表示需要等待后重试

---

## **六大调谐阶段详解**

### **阶段1: EnsurePubs - 确保 PUB 资源**
- 确保 PodUnavailableBudget (PUB) 资源存在
- 控制滚动更新时的不可用 Pod 数量

---

### **阶段2: ReconcileBootstrapping - 引导初始化**

这是**集群初始化的核心阶段**:

```go
phases := []func(context.Context) (ctrl.Result, error){
    c.EnsureRevisions,      // 1. 确保版本历史记录
    c.EnsureRedisConfig,    // 2. 确保 Redis ConfigMap
    c.EnsureProxyConfig,    // 3. 确保 Proxy ConfigMap
    c.EnsureSeedShard,      // 4. 确保种子 Shard 创建
    c.EnsureShardsOrdinal,  // 5. 确保 Shard 编号顺序
    c.EnsureEntryPoint,     // 6. 确保入口点可访问
    c.EnsureClusterInfos,   // 7. 确保集群信息收集完整
}
```

**关键步骤**:
- **EnsureRevisions**: 创建 ControllerRevision,记录配置变更历史
- **EnsureSeedShard**: 创建第一个 Shard (000),作为集群的种子节点
- **EnsureEntryPoint**: 找到一个可用的 Redis 节点作为入口,用于执行集群命令

---

### **阶段3: ReconcileRelocation - Pod 迁移调谐**

处理 **Pod 节点迁移**场景:

```go
func (c *Cluster) ReconcileRelocation(ctx context.Context) {
    // 1. 如果暂停,清理迁移标记
    if c.Spec.Paused {
        c.Annotations[AnnotationRelocationPods] = ""
        c.PauseShardsReconcile(ctx)
        c.PauseProxyReconcile(ctx)
        return
    }
    
    // 2. 解析需要迁移的 Pod 列表
    relocationPods := strings.Split(c.Annotations[AnnotationRelocationPods], ",")
    
    // 3. 逐个处理
    for _, podName := range relocationPods {
        // Proxy Pod 直接 patch
        if strings.Contains(podName, "proxy") {
            c.patchPodRelocationAnnotation(ctx, podName)
        } else {
            // Redis Pod 需要等待,一个一个处理
            if c.hasRedisPodInRelocating() {
                return RequeueAfter(3s)  // 等待当前迁移完成
            }
            c.patchPodRelocationAnnotation(ctx, podName)
        }
    }
}
```

**用途**: 当 K8s 节点需要维护时,通过 Annotation 指定要迁移的 Pod

---

### **阶段4: ReconcileScaling - 扩缩容调谐** ⭐

这是**最复杂的阶段**,处理集群的水平扩缩容:

```go
func (c *Cluster) ReconcileScaling(ctx context.Context) {
    if c.Spec.Paused {
        return  // 暂停时跳过
    }
    
    phases := []func(context.Context) (ctrl.Result, error){
        c.ScaleOutProxyReplica,     // 1. 扩容 Proxy 副本数
        c.ScaleOutShardsReplica,    // 2. 扩容 Shard 副本数(从副本)
        c.ScaleOutShards,           // 3. 扩容 Shard 数量
        c.ScaleInShardsReplica,     // 4. 缩容 Shard 副本数
        c.ScaleInShards,            // 5. 缩容 Shard 数量
        c.ScaleInProxyReplica,      // 6. 缩容 Proxy 副本数
    }
}
```

**ScaleOutShards 详细流程**:
```go
func (c *Cluster) ScaleOutShards(ctx context.Context) {
    shardCnt := len(c.Shards)
    
    // 1. 创建新的 Shard
    if shardCnt < c.Spec.Shards {
        for i := shardCnt; i < c.Spec.Shards; i++ {
            shard := c.CreateVersionedShard(ctx, i)
            c.Shards = append(c.Shards, shard)
        }
        return RequeueAfter(3s)  // 等待 Pod 创建
    }
    
    // 2. Shard 创建完成后,执行 Rebalance
    if shardCnt == c.Spec.Shards {
        return c.Rebalance(ctx, nil)
    }
}
```

**Rebalance 流程** (关键!):
```go
func (c *Cluster) Rebalance(ctx context.Context, removeNodes []string) {
    balance := rebalance.NewBalance(...)
    
    phases := []func{
        balance.FillMissingSlots,          // 1. 填补丢失的 slot
        balance.EnsureTopologyShards,      // 2. 确保拓扑结构
        balance.HandleMigrationInterrupt,  // 3. 处理中断的迁移
        balance.EnsureConsistencyCluster,  // 4. 确保集群一致性
        balance.ReconcileShardSlots,       // 5. 调谐 Shard 的 slot 分配
        balance.ReconcileRedisSlots,       // 6. 执行实际的 slot 迁移
    }
}
```

**ReconcileShardSlots**:
- 计算新的 slot 分配方案
- Redis Cluster 有 16384 个 slot,需要均匀分配到各个 Shard
- 生成迁移计划: `GenBalancePlan`
- 执行 slot 迁移: `cluster setslot`, `migrate` 命令

**ReconcileRedisSlots**:
- 逐个执行 slot 迁移任务
- 使用 Redis 命令: `CLUSTER SETSLOT`, `MIGRATE`
- 处理迁移冲突(key 冲突)
- 更新 `Status.MigratingStatus` 记录进度

---

### **阶段5: ReconcileUpgrading - 升级调谐**

处理**镜像升级、配置更新**:

```go
func (c *Cluster) ReconcileUpgrading(ctx context.Context) {
    if c.Spec.Paused {
        return
    }
    
    phases := []func{
        c.UpgradeShards,  // 升级 Shard
        c.UpgradeProxy,   // 升级 Proxy
    }
}
```

**UpgradeShards 流程**:
```go
func (c *Cluster) UpgradeShards(ctx context.Context) {
    // 倒序遍历,从最后一个 Shard 开始升级
    for i := len(c.Shards) - 1; i >= 0; i-- {
        shard := c.Shards[i]
        targetObj := c.constructVersionedShard(i)  // 构造目标配置
        
        // 检查是否可以升级
        canUpgrade, hasUpgraded := shard.CheckUpgradable(targetObj)
        
        if canUpgrade {
            // 更新 Shard 的 Template
            shard.Spec.Template = targetObj.Spec.Template
            // Shard Controller 会接管后续的滚动更新
            changes := shard.Upgrade(ctx, targetObj)
            
            if len(changes) > 0 {
                return RequeueAfter(3s)  // 一次只升级一个 Shard
            }
        }
    }
}
```

**升级策略**:
- **金丝雀发布**: 从最后一个 Shard 开始
- **滚动更新**: 每个 Shard 内部逐个 Pod 更新
- **健康检查**: 等待 Pod Ready 后才继续

---

### **阶段6: ReconcileCleanup - 清理调谐**

清理过期资源:
- 删除旧的 ControllerRevision
- 清理已删除 Shard 的遗留资源
- 清理临时 ConfigMap

---

## **状态更新机制**

在 defer 函数中的 `c.updateStatus(ctx)` 会更新集群状态:

```go
func (c *Cluster) updateStatus(ctx context.Context) {
    // 1. 更新 Phase
    if c.isCreating() {
        c.Status.Phase = ClusterPhaseCreating
    } else if c.isScalingPhase() {
        c.Status.Phase = ClusterPhaseScaling
    } else if c.isUpgrading() {
        c.Status.Phase = ClusterPhaseUpgrading
    } else if unAvailable {
        c.Status.Phase = ClusterPhaseUnavailable
    } else if unexpected {
        c.Status.Phase = ClusterPhaseUnexpected
    } else {
        c.Status.Phase = ClusterPhaseRunning
    }
    
    // 2. 更新 Conditions
    conditionsutil.MarkTrue/False(c, ConditionTypeClusterScaled)
    conditionsutil.MarkTrue/False(c, ConditionTypeClusterUpgraded)
    conditionsutil.MarkTrue/False(c, ConditionTypeAvailable)
    
    // 3. 更新统计信息
    c.Status.Shards = len(c.Shards)
    c.Status.ReadyReplicas = ...
}
```

---

## **重新排队机制**

各个阶段返回的 `ctrl.Result` 控制重新调谐:

| 返回值                          | 含义            | 示例场景         |
| ------------------------------- | --------------- | ---------------- |
| `ctrl.Result{}`                 | 成功,不重新排队 | 所有工作完成     |
| `ctrl.Result{Requeue: true}`    | 立即重新排队    | 遇到临时错误     |
| `ctrl.Result{RequeueAfter: 3s}` | 3秒后重新排队   | 等待 Pod 创建    |
| 返回 error                      | 指数退避重试    | 1s→2s→4s→...→30s |

---

## **总结流程图**

```
┌─────────────────────────────────────────────┐
│          Reconcile 函数入口                  │
└──────────────────┬──────────────────────────┘
                   ↓
┌─────────────────────────────────────────────┐
│  前置准备: 创建 PatchHelper                  │
└──────────────────┬──────────────────────────┘
                   ↓
┌─────────────────────────────────────────────┐
│  阶段1: ReconcileOnOff (暂停/恢复控制)       │
│  - 打开/关闭 Shard/Proxy 调谐               │
│  - 启用/禁用 Takeover                       │
└──────────────────┬──────────────────────────┘
                   ↓
┌─────────────────────────────────────────────┐
│  阶段2: 删除处理                            │
│  - 检查 DeletionTimestamp                   │
│  - 确保 Finalizer                           │
│  - 执行软删除                               │
└──────────────────┬──────────────────────────┘
                   ↓
┌─────────────────────────────────────────────┐
│  阶段3: ReconcileBootstrapping (初始化)     │
│  ├─ EnsureRevisions (版本记录)              │
│  ├─ EnsureRedisConfig (Redis 配置)          │
│  ├─ EnsureProxyConfig (Proxy 配置)          │
│  ├─ EnsureSeedShard (创建种子 Shard)        │
│  ├─ EnsureShardsOrdinal (Shard 排序)        │
│  ├─ EnsureEntryPoint (确保入口点)           │
│  └─ EnsureClusterInfos (收集集群信息)       │
└──────────────────┬──────────────────────────┘
                   ↓
┌─────────────────────────────────────────────┐
│  阶段4: ReconcileRelocation (Pod 迁移)      │
│  - 处理需要迁移的 Pod 列表                  │
│  - 逐个标记 Pod 进行迁移                    │
└──────────────────┬──────────────────────────┘
                   ↓
┌─────────────────────────────────────────────┐
│  阶段5: ReconcileScaling (扩缩容) ⭐         │
│  ├─ ScaleOutProxyReplica                    │
│  ├─ ScaleOutShardsReplica                   │
│  ├─ ScaleOutShards                          │
│  │   └─ Rebalance (Slot 重新分配)          │
│  │       ├─ FillMissingSlots               │
│  │       ├─ EnsureTopologyShards           │
│  │       ├─ HandleMigrationInterrupt       │
│  │       ├─ EnsureConsistencyCluster       │
│  │       ├─ ReconcileShardSlots (计划)     │
│  │       └─ ReconcileRedisSlots (执行)     │
│  ├─ ScaleInShardsReplica                    │
│  ├─ ScaleInShards                           │
│  └─ ScaleInProxyReplica                     │
└──────────────────┬──────────────────────────┘
                   ↓
┌─────────────────────────────────────────────┐
│  阶段6: ReconcileUpgrading (升级)           │
│  ├─ UpgradeShards (滚动升级 Shard)          │
│  └─ UpgradeProxy (滚动升级 Proxy)           │
└──────────────────┬──────────────────────────┘
                   ↓
┌─────────────────────────────────────────────┐
│  阶段7: ReconcileCleanup (清理)             │
│  - 清理旧版本资源                           │
└──────────────────┬──────────────────────────┘
                   ↓
┌─────────────────────────────────────────────┐
│  收尾 (defer 执行):                         │
│  1. 更新 Status.Phase                       │
│  2. Patch 回 etcd                           │
│  3. 如果异常,RequeueAfter 10s               │
└─────────────────────────────────────────────┘
```

---

## **关键设计思想**

1. **声明式调谐**: 比较期望状态(Spec) vs 当前状态(Status),执行必要操作
2. **流水线模式**: 6个阶段顺序执行,前置条件满足才进入下一阶段
3. **幂等性**: 多次调用产生相同结果,支持重试
4. **渐进式推进**: 每次只做一小步,通过重新排队逐步完成
5. **最终一致性**: 通过不断 Reconcile 最终达到期望状态

这就是整个 Cluster 调谐的完整执行逻辑！每次 HTTP 请求触发 etcd 变更后,Operator 都会执行这个完整流程来确保集群状态符合预期。





## Q：引导初始化主要干了什么事？这个会触发子资源proxy，shard的调谐吗

让我详细查看引导初始化阶段的各个函数实现：

[4 tools called]

让我再查看最后一个关键函数和子资源的触发机制：

[2 tools called]

完美！现在我可以详细解释引导初始化阶段的完整逻辑了。

---

## **引导初始化阶段 (ReconcileBootstrapping) 详解**

这个阶段是集群**从无到有**的关键阶段，主要负责集群的基础设施初始化。让我逐个解释这 7 个步骤：

---

### **步骤1: EnsureRevisions - 确保版本历史**

**代码位置**: `cluster_revision.go:28-73`

**主要工作**:
```go
func (c *Cluster) EnsureRevisions(ctx context.Context) {
    // 1. 构造版本历史
    currentRev, updateRev, oldRevisions := c.constructRevisions(ctx)
    
    // 2. 应用版本到 Cluster 对象
    c.CurrentCluster = c.ApplyRevision(currentRev)  // 当前运行版本
    c.UpdateCluster = c.ApplyRevision(updateRev)    // 最新期望版本
    
    // 3. 保存版本历史
    c.ClusterHistories[currentRev.Name] = c.CurrentCluster
    c.ClusterHistories[updateRev.Name] = c.UpdateCluster
    
    // 4. 更新 Status
    c.Status.CurrentRevision = currentRev.Name
    c.Status.UpdateRevision = updateRev.Name
}
```

**核心作用**:
- 创建 **ControllerRevision** 对象记录配置快照
- 支持回滚和灰度发布
- 计算 Template Hash (`ProxyTemplateHash`, `ShardTemplateHash`)
- 类似 Deployment 的 ReplicaSet 版本管理机制

**示例版本对象**:
```yaml
apiVersion: apps/v1
kind: ControllerRevision
metadata:
  name: my-cluster-5c8d9f7b
  annotations:
    proxy-template-hash: "abc123"
    shard-template-hash: "def456"
spec:
  revision: 1
  data: <Cluster Spec 的快照>
```

---

### **步骤2: EnsureRedisConfig - 确保 Redis 配置**

**代码位置**: `cluster_redis_config.go:18-63`

**主要工作**:
```go
func (c *Cluster) EnsureRedisConfig(ctx context.Context) {
    // 遍历所有版本的 Cluster
    for _, clusterHistory := range c.ClusterHistories {
        // 1. 构造 Redis ConfigMap
        configCM := c.constructRedisConfig(clusterHistory)
        
        // 2. 如果不存在则创建
        if !exists(configCM.Name) {
            c.Client.Create(ctx, configCM)
            c.RedisConfigs[configCM.Name] = configCM
        }
    }
}
```

**ConfigMap 内容**:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-cluster-def456-redis-config
  labels:
    module: redis-config
data:
  redis.conf: |
    maxmemory 2gb
    maxmemory-policy allkeys-lru
    save ""
  redis.conf.json: '{"maxmemory":"2gb","maxmemory-policy":"allkeys-lru"}'
```

**为什么要为每个版本创建 ConfigMap?**
- 支持**灰度发布**: 旧版本 Pod 使用旧配置,新版本 Pod 使用新配置
- 避免配置冲突
- ConfigMap 名称包含 `shard-template-hash`

---

### **步骤3: EnsureProxyConfig - 确保 Proxy 配置**

**代码位置**: `cluster_proxy_config.go:31-63`

**逻辑与 Redis 配置类似**:
```go
func (c *Cluster) EnsureProxyConfig(ctx context.Context) {
    for _, clusterHistory := range c.ClusterHistories {
        configCM := c.constructProxyConfig(clusterHistory)
        if !exists(configCM.Name) {
            c.Client.Create(ctx, configCM)
        }
    }
}
```

**ConfigMap 示例**:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-cluster-abc123-proxy-config
data:
  proxy.toml: |
    [server]
    listen = "0.0.0.0:6379"
    max_connections = 1000
```

---

### **步骤4: EnsureSeedShard - 确保种子 Shard** ⭐

**代码位置**: `cluster_shard.go:37-98`

**这是最关键的步骤！**

```go
func (c *Cluster) EnsureSeedShard(ctx context.Context) {
    // 1. 检查种子 Shard 是否已正常启动
    if c.checkSeedShardStartupNormally() {
        return  // 已启动,直接返回
    }
    
    // 2. 如果种子 Shard 存在但 Pod 未运行
    if c.SeedShard != nil {
        if len(c.SeedShard.ActiveRedisNodes) == 0 {
            // 尝试升级(可能是镜像配置错误)
            c.TryUpgradeSeedShard(ctx)
        }
        
        if len(c.SeedShard.RunningAndReadyRedisNodes) == 0 {
            // 等待 Pod 启动
            return RequeueAfter(3s)
        }
        
        return  // 有 Pod 在运行,可以继续
    }
    
    // 3. 创建种子 Shard (ordinal=0)
    return c.CreateSeedShard(ctx)
}
```

**CreateSeedShard 核心逻辑**:
```go
func (c *Cluster) CreateSeedShard(ctx context.Context) {
    // 创建编号为 000 的 Shard
    shard := c.CreateVersionedShard(ctx, 0)
    
    c.Shards = append(c.Shards, shard)
    
    // 等待 Shard Controller 创建 Pod
    return RequeueAfter(3s)
}
```

**创建的 Shard 对象**:
```yaml
apiVersion: cc.shopee.io/v1
kind: Shard
metadata:
  name: my-cluster-000  # 种子 Shard 编号固定为 000
  ownerReferences:
  - apiVersion: cc.shopee.io/v1
    kind: Cluster
    name: my-cluster
    controller: true
spec:
  replicas: 3  # 1主2从
  template:
    spec:
      containers:
      - name: redis
        image: redis:7.0
        ports:
        - containerPort: 6379
```

**重要**: 
- 这里**只创建了 Shard CRD 对象**
- 实际的 Pod 创建由 **Shard Controller** 负责
- Cluster Controller 等待 3 秒后重新检查

---

### **步骤5: EnsureShardsOrdinal - 确保 Shard 编号连续**

**代码位置**: `cluster_shard.go:142-193`

**主要工作**:
```go
func (c *Cluster) EnsureShardsOrdinal(ctx context.Context) {
    maxOrdinal := 0
    shardToOrdinal := make(map[int32]*Shard)
    
    // 1. 收集现有 Shard 的编号
    for _, shard := range c.shardObjects {
        ordinal := ExtractShardOrdinal(shard.Name)  // 从 "my-cluster-003" 提取 3
        if maxOrdinal < ordinal {
            maxOrdinal = ordinal
        }
        shardToOrdinal[ordinal] = shard
    }
    
    // 2. 确保编号连续 (0, 1, 2, 3, ...)
    for ordinal := 0; ordinal <= maxOrdinal; ordinal++ {
        if !exists(shardToOrdinal[ordinal]) {
            // 创建缺失的 Shard
            newShard := c.CreateVersionedShard(ctx, ordinal)
            c.Shards = append(c.Shards, newShard)
            created = true
        } else {
            c.Shards = append(c.Shards, shardToOrdinal[ordinal])
        }
    }
    
    // 3. 如果有新创建的 Shard,等待其启动
    if created {
        return RequeueAfter(3s)
    }
}
```

**用途**: 
- 确保 Shard 编号没有"空洞"
- 例如: 如果有 000, 001, 003,会自动创建 002
- 保证编号连续性,方便管理

---

### **步骤6: EnsureEntryPoint - 确保入口点** ⭐

**代码位置**: `cluster_entry_point.go:19-257`

**这是非常重要的一步！**

```go
func (c *Cluster) EnsureEntryPoint(ctx context.Context) {
    // 1. 检查并选择入口点
    rn := c.CheckAndSelectEntryPoint(ctx)
    if rn == nil {
        return RequeueAfter(3s), error("no available entry point")
    }
    
    // 2. 更新入口点
    c.UpdateEntryPoint(ctx, rn)
}
```

**选择入口点的逻辑**:
```go
func (c *Cluster) CheckAndSelectEntryPoint(ctx context.Context) RedisNode {
    // 1. 如果已有入口点,检查是否仍然有效
    if c.HasEntryPoint() {
        address := c.GetEntryPointAddress()
        rn := c.findRedisNodeByAddress(address)
        
        // 检查条件:
        // - 节点是否存在
        // - 是否是 Master
        // - 是否有 Slot
        // - 是否认识集群中大多数节点
        if rn != nil && rn.IsMaster() && rn.HasSlots() && 
           rn.HasMetMostNodes() {
            return rn  // 仍然有效
        }
    }
    
    // 2. 选择新的入口点
    return c.selectEntryPoint(ctx)
}

func (c *Cluster) selectEntryPoint(ctx context.Context) RedisNode {
    // 如果只有一个 Shard,随便选一个 Running 的 Pod
    if len(c.Shards) == 1 {
        for _, rn := range c.Shards[0].RunningAndReadyRedisNodes {
            return rn
        }
    }
    
    // 多个 Shard 时,选择一个 Master 且认识大多数节点的
    for _, shard := range c.Shards {
        for _, rn := range shard.RunningAndReadyRedisNodes {
            if !rn.IsMaster() {
                continue
            }
            
            // 检查是否认识集群中大多数节点 (>50%)
            if rn.HasMetMostNodes() {
                return rn
            }
        }
    }
}
```

**更新入口点配置**:
```go
func (c *Cluster) UpdateEntryPoint(ctx context.Context, rn RedisNode) {
    c.EntryPoint = rn
    
    // 创建或更新 EntryPoint ConfigMap
    if c.EntryPointConfig == nil {
        configMap := &ConfigMap{
            Name: "my-cluster-entry-point",
            Data: {
                "address": rn.Address(),  // "10.0.1.5:6379"
            },
        }
        c.Client.Create(ctx, configMap)
    } else {
        // 更新地址
        c.EntryPointConfig.Data["address"] = rn.Address()
        c.Client.Update(ctx, c.EntryPointConfig)
    }
}
```

**为什么需要 EntryPoint?**
- Operator 需要一个稳定的 Redis 节点来执行集群管理命令
- 用于执行: `CLUSTER NODES`, `CLUSTER SLOTS`, `CLUSTER SETSLOT` 等
- 如果入口点挂了,自动切换到其他健康节点

---

### **步骤7: EnsureClusterInfos - 确保集群信息收集**

**代码位置**: `cluster.go:1097-1132`

```go
func (c *Cluster) EnsureClusterInfos(ctx context.Context) {
    ignoreFailedNode := false
    if c.Spec.Paused || c.Status.Phase == ClusterPhaseCreating {
        ignoreFailedNode = true  // 初始化阶段忽略失败节点
    }
    
    // 通过 EntryPoint 收集整个集群的信息
    clusterInfos := rebalance.GetClusterInfos(
        c.EntryPoint.Address(),
        ignoreFailedNode,
        Auth{Username: "...", Password: "..."},
    )
    
    if clusterInfos == nil || len(clusterInfos) == 0 {
        return RequeueAfter(3s), error("cluster infos is empty")
    }
    
    // 保存到 Cluster 对象
    c.ClusterWholeInfos = clusterInfos
}
```

**GetClusterInfos 做了什么**:
```go
func GetClusterInfos(entryPoint string, ignoreFailedNode bool, auth Auth) []*ClusterInfos {
    // 1. 通过 EntryPoint 执行 CLUSTER NODES
    clusterNodes := GetClusterNodes(entryPoint, auth)
    
    // 2. 并发收集每个节点的详细信息
    var clusterInfos []*ClusterInfos
    for _, node := range clusterNodes {
        go func(node RedisNode) {
            // 执行多个 Redis 命令
            clusterInfo := redis.ClusterInfo()      // CLUSTER INFO
            clientsInfo := redis.Info("clients")    // INFO CLIENTS
            memoryInfo := redis.Info("memory")      // INFO MEMORY
            
            clusterInfos = append(clusterInfos, &ClusterInfos{
                RedisNode:    node,
                ClusterNodes: clusterNodes,
                ClusterInfo:  clusterInfo,
                ClientsInfo:  clientsInfo,
                MemoryInfo:   memoryInfo,
            })
        }(node)
    }
    
    return clusterInfos
}
```

**收集的信息包括**:
- **ClusterNodes**: 集群拓扑 (`CLUSTER NODES`)
- **ClusterInfo**: 集群状态 (`CLUSTER INFO`)
- **ClientsInfo**: 客户端连接数
- **MemoryInfo**: 内存使用情况

**用途**:
- 后续阶段(扩缩容、Rebalance)需要这些信息
- 用于计算 Slot 迁移计划
- 监控集群健康状态

---

## **是否会触发子资源 (Shard/Proxy) 的调谐?** ⭐

**答案: 会！而且是自动触发的！**

### **触发机制分析**

查看 `cluster_controller.go:409-413`:

```go
func (r *ClusterReconciler) SetupWithManager(mgr ctrl.Manager) error {
    return ctrl.NewControllerManagedBy(mgr).
        For(&ccv1.Cluster{}).              // 监听 Cluster 资源
        Owns(&ccv1.Shard{}).                // 声明拥有 Shard 资源 ⭐
        Owns(&ccv1.Proxy{}).                // 声明拥有 Proxy 资源 ⭐
        Complete(r)
}
```

**关键点**:
1. **`.Owns(&ccv1.Shard{})`**: 声明 Cluster 拥有 Shard 资源
2. **OwnerReference**: 创建的 Shard 对象包含 `ownerReferences` 指向 Cluster
3. **自动触发**: 当 Cluster Controller 创建 Shard 时,Kubernetes 会自动通知 Shard Controller

### **完整的调谐链路**

```
HTTP 请求 → API Server → etcd 更新 Cluster
                ↓
        Cluster Controller Watch 触发
                ↓
        Cluster Reconcile 执行
                ↓
    ReconcileBootstrapping 引导初始化
                ↓
    ┌───────────────────────────────────────┐
    │  EnsureSeedShard: 创建 Shard CRD      │
    │  - c.Client.Create(ctx, shardObj)     │ ← 写入 etcd
    └───────────────────────────────────────┘
                ↓
            etcd 中创建 Shard 对象
                ↓
        Shard Controller Watch 触发 ⭐
                ↓
        Shard Reconcile 执行
                ↓
    ┌───────────────────────────────────────┐
    │  Shard Controller 的工作:             │
    │  1. 创建 StatefulSet                  │
    │  2. StatefulSet 创建 Pods             │
    │  3. 配置 Redis 主从关系              │
    │  4. 更新 Shard Status                 │
    └───────────────────────────────────────┘
                ↓
            Pods Running
                ↓
        Cluster Controller 下次 Reconcile
                ↓
    检测到 Pod 运行,继续后续阶段
```

### **示例: 创建 Shard 的完整流程**

```go
// 1. Cluster Controller 创建 Shard CRD
shardObj := &ccv1.Shard{
    ObjectMeta: metav1.ObjectMeta{
        Name: "my-cluster-000",
        OwnerReferences: []metav1.OwnerReference{
            {
                APIVersion: "cc.shopee.io/v1",
                Kind:       "Cluster",
                Name:       "my-cluster",
                UID:        "uuid-1234",
                Controller: true,  // 标记为 Controller
            },
        },
    },
    Spec: ccv1.ShardSpec{
        Replicas: 3,
        Template: ...,
    },
}
c.Client.Create(ctx, shardObj)  // ← 写入 etcd

// 2. Shard Controller 被触发 (自动!)
func (r *ShardReconciler) Reconcile(ctx context.Context, req ctrl.Request) {
    // 获取 Shard 对象
    shard := &ccv1.Shard{}
    r.Get(ctx, req.NamespacedName, shard)
    
    // 创建或更新 StatefulSet
    sts := &appsv1.StatefulSet{
        Spec: appsv1.StatefulSetSpec{
            Replicas: shard.Spec.Replicas,  // 3
            Template: shard.Spec.Template,
        },
    }
    r.Client.Create(ctx, sts)
    
    // StatefulSet Controller 会创建 Pods
}

// 3. Cluster Controller 下次 Reconcile 时
func (c *Cluster) EnsureSeedShard(ctx context.Context) {
    // 检查 Seed Shard 是否有运行的 Pod
    if len(c.SeedShard.RunningAndReadyRedisNodes) == 0 {
        return RequeueAfter(3s)  // 继续等待
    }
    
    // 有 Pod 运行了,可以继续后续步骤
    return nil
}
```

### **为什么需要等待和重新排队?**

因为**子资源的创建是异步的**:
1. Cluster Controller 创建 Shard CRD → 返回成功
2. 但 Shard Controller 创建 Pod 需要时间
3. Cluster Controller **3秒后重新 Reconcile**
4. 检查 Pod 是否 Ready,未 Ready 继续等待
5. Pod Ready 后,进入下一阶段

---

## **总结流程图**

```
ReconcileBootstrapping 引导初始化阶段
│
├─ 步骤1: EnsureRevisions
│   ├─ 创建 ControllerRevision (版本快照)
│   ├─ 计算 Template Hash
│   └─ 支持回滚和灰度发布
│
├─ 步骤2: EnsureRedisConfig
│   ├─ 为每个版本创建 Redis ConfigMap
│   ├─ 包含 redis.conf 配置
│   └─ 支持灰度发布时的配置隔离
│
├─ 步骤3: EnsureProxyConfig
│   ├─ 为每个版本创建 Proxy ConfigMap
│   └─ 包含 proxy.toml 配置
│
├─ 步骤4: EnsureSeedShard ⭐ (会触发子资源调谐!)
│   ├─ 检查种子 Shard (000) 是否存在
│   ├─ 不存在则创建 Shard CRD
│   │   └─ 触发 Shard Controller → 创建 StatefulSet → 创建 Pods
│   ├─ 等待至少一个 Pod Running
│   └─ RequeueAfter(3s) 持续检查
│
├─ 步骤5: EnsureShardsOrdinal
│   ├─ 检查 Shard 编号是否连续
│   ├─ 填补编号空洞 (如缺少 002)
│   └─ 每创建一个 Shard 都会触发其 Controller
│
├─ 步骤6: EnsureEntryPoint ⭐
│   ├─ 从运行的 Redis Pod 中选择一个入口点
│   ├─ 条件: Master + 有 Slot + 认识大多数节点
│   ├─ 创建 EntryPoint ConfigMap
│   └─ 后续所有集群操作都通过这个入口点执行
│
└─ 步骤7: EnsureClusterInfos
    ├─ 通过 EntryPoint 执行 CLUSTER NODES
    ├─ 收集每个节点的详细信息:
    │   ├─ ClusterInfo (CLUSTER INFO)
    │   ├─ ClientsInfo (INFO CLIENTS)
    │   └─ MemoryInfo (INFO MEMORY)
    └─ 为后续 Rebalance 提供数据
```

---

## **关键要点**

1. **引导初始化是集群启动的基石**: 创建配置、Shard、入口点
2. **会触发子资源调谐**: 通过 `.Owns()` 机制自动触发
3. **异步等待**: 创建资源后通过 `RequeueAfter` 等待就绪
4. **EntryPoint 是灵魂**: 所有集群操作都依赖它
5. **版本管理**: 支持灰度发布和回滚

这就是整个引导初始化阶段的完整逻辑！
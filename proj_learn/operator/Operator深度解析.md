# Cache Cloud Kubernetes Operator 深度解析

> 本文档详细介绍 Cache Cloud 中 Kubernetes Operator 的架构、工作原理和实践，适用于面试复习和技术深入理解。

---

## 目录

1. [Operator 概念与定位](#1-operator-概念与定位)
2. [Operator 工作原理](#2-operator-工作原理)
3. [CRD 资源层级](#3-crd-资源层级)
4. [Controller 机制](#4-controller-机制)
5. [Reconcile 循环深度解析](#5-reconcile-循环深度解析)
6. [Cluster Controller 详解](#6-cluster-controller-详解)
7. [Shard Controller 详解](#7-shard-controller-详解)
8. [监控与可观测性](#8-监控与可观测性)
9. [故障排查指南](#9-故障排查指南)
10. [最佳实践](#10-最佳实践)

---

## 1. Operator 概念与定位

### 1.1 什么是 Kubernetes Operator

**Kubernetes Operator** 是一种**软件扩展模式**，用于自动化管理复杂有状态应用的全生命周期。它将**人工运维经验编码化**，通过声明式 API 实现应用的部署、扩缩容、升级、备份和故障恢复。

**核心定位**：
```
人工运维专家
  ↓ 编码化
Operator = CRD + Controller
  ↓
自动化运维
```

**核心公式**：
```
Operator = Custom Resource (CRD) + Custom Controller
         = 自定义资源      +    自定义控制器
```

### 1.2 为什么需要 Operator

**问题背景**：
- Redis Cluster 部署复杂：需要配置主从关系、Slot 分配、故障转移
- 传统方式依赖人工：部署脚本 + 监控告警 + 人工介入
- 扩缩容困难：需要手动迁移 Slot、更新拓扑
- 升级风险高：需要精心编排升级顺序

**Operator 的价值**：

| 维度 | 传统部署方式 | Operator 模式 |
|------|------------|--------------|
| **部署复杂度** | 高（脚本 + 人工） | 低（一条 kubectl 命令） |
| **运维自动化** | 有限（依赖监控告警） | 完全自动化（自愈） |
| **扩缩容** | 手动迁移 Slot | 自动重平衡 |
| **升级** | 需要停机或手动滚动 | 自动金丝雀发布 |
| **故障恢复** | 人工介入 | 自动故障转移 |
| **配置管理** | 分散在多个地方 | 集中在 CR 中 |

### 1.3 Cache Cloud Operator 的架构

**整体架构**：

```
┌─────────────────────────────────────────────┐
│              用户/API                        │
│          kubectl apply cluster.yaml         │
└──────────────────┬──────────────────────────┘
                   ↓
┌─────────────────────────────────────────────┐
│         Kubernetes API Server               │
│              (etcd 存储)                    │
└──────────────────┬──────────────────────────┘
                   ↓ Watch
┌─────────────────────────────────────────────┐
│         Cache Cloud Operator                │
│  ┌─────────────────────────────────────┐  │
│  │   Cluster Controller                │  │
│  │     ├─ Shard Controller             │  │
│  │     │    └─ ShardReplica Controller │  │
│  │     └─ Proxy Controller             │  │
│  │          └─ ProxyReplica Controller │  │
│  └─────────────────────────────────────┘  │
└──────────────────┬──────────────────────────┘
                   ↓
┌─────────────────────────────────────────────┐
│         Kubernetes 资源                     │
│  StatefulSet → Pod → Service → ConfigMap   │
└─────────────────────────────────────────────┘
```

**核心组件**：

1. **CRD（Custom Resource Definition）**
   - 定义新的 Kubernetes 资源类型
   - 例如：`Cluster`, `Shard`, `Proxy`, `ShardReplica`

2. **Controller（控制器）**
   - 监听 CRD 资源的变化
   - 执行 Reconcile 循环，确保实际状态与期望状态一致

3. **Informer & WorkQueue**
   - Informer：监听资源变化，缓存数据
   - WorkQueue：缓冲事件，防抖动

---

## 2. Operator 工作原理

### 2.1 声明式 API 模式

**核心思想**：用户只需要声明"想要什么"，Operator 负责"如何实现"。

```yaml
# 用户声明：我想要一个 3 Shard 的 Redis 集群
apiVersion: cc.shopee.io/v1
kind: Cluster
metadata:
  name: my-redis
spec:
  shards: 3                # 期望状态
  replicasPerShard: 2      # 每个 Shard 2 个副本
  version: "7.0"           # Redis 版本
```

**Operator 的工作**：

```
Operator 检测到新的 Cluster 资源
  ↓
读取 spec.shards = 3
  ↓
检查当前状态：status.readyShards = 0
  ↓
执行操作：
  1. 创建 Shard-0 (包含 3 个 Pod)
  2. 创建 Shard-1 (包含 3 个 Pod)
  3. 创建 Shard-2 (包含 3 个 Pod)
  4. 配置主从关系
  5. 分配 Hash Slot
  ↓
更新状态：status.readyShards = 3
  ↓
完成！
```

### 2.2 Watch 机制

**Kubernetes 提供的核心机制**：

```
┌──────────────────────────────────────────┐
│         Kubernetes API Server            │
│              (etcd)                      │
└──────────────┬───────────────────────────┘
               │ HTTP Long Polling
               │ (Watch API)
               ↓
┌──────────────────────────────────────────┐
│          Operator Informer               │
│  ┌────────────────────────────────────┐ │
│  │  Reflector (监听 etcd 变化)        │ │
│  │     ↓                              │ │
│  │  DeltaFIFO (事件队列)             │ │
│  │     ↓                              │ │
│  │  Informer (分发事件)              │ │
│  │     ↓                              │ │
│  │  Local Store (本地缓存)           │ │
│  └────────────────────────────────────┘ │
└──────────────┬───────────────────────────┘
               ↓
┌──────────────────────────────────────────┐
│          WorkQueue (工作队列)            │
└──────────────┬───────────────────────────┘
               ↓
┌──────────────────────────────────────────┐
│      Controller Reconcile 函数           │
└──────────────────────────────────────────┘
```

**Watch 流程**：

1. **Reflector**：通过 `LIST` 获取资源列表，通过 `WATCH` 监听变化
2. **DeltaFIFO**：缓冲事件，支持 Added/Updated/Deleted
3. **Informer**：将事件分发到 EventHandler（AddFunc/UpdateFunc/DeleteFunc）
4. **Local Store**：维护资源的本地缓存，减少 API Server 压力
5. **WorkQueue**：将资源的 Key（namespace/name）加入队列

### 2.3 Reconcile 循环

**核心模式**：Level-Triggered（电平触发）

```go
func (r *ClusterReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    // 1. 获取资源
    cluster := &Cluster{}
    r.Client.Get(ctx, req.NamespacedName, cluster)
    
    // 2. 比较期望状态 vs 当前状态
    desired := cluster.Spec.Shards  // 期望：3
    current := len(cluster.Status.ReadyShards)  // 当前：0
    
    // 3. 执行调谐动作
    if current < desired {
        // 扩容：创建新 Shard
        r.createShard(ctx, cluster, current)
        return ctrl.Result{RequeueAfter: 3*time.Second}, nil
    }
    
    if current > desired {
        // 缩容：删除多余 Shard
        r.deleteShard(ctx, cluster, current-1)
        return ctrl.Result{RequeueAfter: 3*time.Second}, nil
    }
    
    // 4. 状态一致，无需操作
    return ctrl.Result{}, nil
}
```

**关键特性**：

- **幂等性**：多次执行产生相同结果
- **最终一致性**：通过不断重试最终达到期望状态
- **Level-Triggered**：不关心具体的变更内容，只关心当前状态是否正确

---

## 3. CRD 资源层级

### 3.1 资源继承关系

```
Cluster (集群)
  ├─ Shard (分片) × N
  │   └─ ShardReplica (分片副本) × M
  │        └─ Pod (Redis 实例)
  │
  └─ Proxy (代理) × 1
       └─ ProxyReplica (代理副本) × K
            └─ Pod (Proxy 实例)
```

### 3.2 各层级详细解析

#### 🌲 Cluster (集群) - 顶层资源

**职责**：定义整个 Redis 集群的规格

**关键字段**：

```yaml
apiVersion: cc.shopee.io/v1
kind: Cluster
metadata:
  name: my-redis
  namespace: default
spec:
  # 集群规格
  shards: 3                     # Shard 数量
  replicasPerShard: 2           # 每个 Shard 的副本数
  version: "7.0"                # Redis 版本
  
  # 资源限制
  resources:
    requests:
      memory: "2Gi"
      cpu: "1"
    limits:
      memory: "4Gi"
      cpu: "2"
  
  # 配置
  redisConfig:
    maxmemory: "2gb"
    maxmemory-policy: "allkeys-lru"
  
  # 代理配置
  proxy:
    enabled: true
    replicas: 3
  
  # 高级配置
  paused: false               # 是否暂停调谐
  enableTakeover: true        # 是否启用自动故障转移
  
status:
  # 当前状态
  phase: "Running"            # Creating/Running/Scaling/Upgrading
  shards: 3                   # 当前 Shard 数量
  readyShards: 3              # 就绪的 Shard 数量
  currentRevision: "rev-1"    # 当前版本
  updateRevision: "rev-2"     # 更新目标版本
  
  # Conditions (状态条件)
  conditions:
  - type: "Available"
    status: "True"
    reason: "AllShardsReady"
  - type: "Progressing"
    status: "False"
```

**OwnerReferences**：
- Cluster 是顶层资源，不属于任何其他资源
- 删除 Cluster 会级联删除所有子资源

#### 🍰 Shard (分片) - 中层资源

**职责**：管理一组主从 Redis 实例

**关键字段**：

```yaml
apiVersion: cc.shopee.io/v1
kind: Shard
metadata:
  name: my-redis-000           # 固定格式：cluster-name-xxx
  ownerReferences:
  - apiVersion: cc.shopee.io/v1
    kind: Cluster
    name: my-redis
    uid: "..."
    controller: true           # 标记为 Controller
spec:
  shardId: 0                   # Shard 编号
  replicas: 3                  # 副本数 (1 Master + 2 Slave)
  slots: "0-5460"              # 负责的 Hash Slot 范围
  
  template:                    # Pod 模板
    spec:
      containers:
      - name: redis
        image: "redis:7.0"
        
status:
  phase: "Running"
  masterNode: "my-redis-000-0"  # 当前 Master 节点
  readyReplicas: 3              # 就绪副本数
```

**创建时机**：
- Cluster Controller 在 `ReconcileBootstrapping` 阶段创建
- 扩容时由 `ScaleOutShards` 阶段创建

#### 🧩 ShardReplica (分片副本) - 底层资源

**职责**：对应一个真实的 Redis Pod

**关键字段**：

```yaml
apiVersion: cc.shopee.io/v1
kind: ShardReplica
metadata:
  name: my-redis-000-0
  ownerReferences:
  - apiVersion: cc.shopee.io/v1
    kind: Shard
    name: my-redis-000
    controller: true
spec:
  role: "master"               # master/slave
  ordinal: 0                   # 副本编号
  
  podTemplate:
    spec:
      containers:
      - name: redis
        image: "redis:7.0"
        
status:
  phase: "Running"
  podName: "my-redis-000-0"
  podIP: "10.244.1.10"
  nodeInfo:
    nodeId: "abc123..."
    slots: "0-5460"
```

**创建时机**：
- Shard Controller 在调谐时创建
- 对应的 StatefulSet 会创建实际的 Pod

#### 🚪 Proxy (代理) - 入口资源

**职责**：为客户端提供统一访问入口

**关键字段**：

```yaml
apiVersion: cc.shopee.io/v1
kind: Proxy
metadata:
  name: my-redis-proxy
  ownerReferences:
  - apiVersion: cc.shopee.io/v1
    kind: Cluster
    name: my-redis
spec:
  replicas: 3                  # Proxy 副本数
  type: "mt-proxy"             # Proxy 类型
  
  template:
    spec:
      containers:
      - name: proxy
        image: "mt-proxy:3.3.20"
        
status:
  phase: "Running"
  readyReplicas: 3
```

---

## 4. Controller 机制

### 4.1 Controller 层次结构

```
Manager (控制器管理器)
  ├─ Cluster Controller
  │   └─ 负责 Cluster 资源的调谐
  │
  ├─ Shard Controller
  │   └─ 负责 Shard 资源的调谐
  │
  ├─ ShardReplica Controller
  │   └─ 负责 ShardReplica 资源的调谐
  │
  ├─ Proxy Controller
  │   └─ 负责 Proxy 资源的调谐
  │
  └─ ProxyReplica Controller
      └─ 负责 ProxyReplica 资源的调谐
```

### 4.2 Controller 注册

**入口：`cmd/main.go`**

```go
func main() {
    // 1. 创建 Manager
    mgr, err := ctrl.NewManager(ctrl.GetConfigOrDie(), ctrl.Options{
        Scheme: scheme,
        MetricsBindAddress: ":8080",
        LeaderElection: true,
        LeaderElectionID: "cache-cloud-operator",
    })
    
    // 2. 注册 Cluster Controller
    if err = (&controller.ClusterReconciler{
        Client: mgr.GetClient(),
        Scheme: mgr.GetScheme(),
    }).SetupWithManager(mgr); err != nil {
        panic(err)
    }
    
    // 3. 注册 Shard Controller
    if err = (&controller.ShardReconciler{
        Client: mgr.GetClient(),
        Scheme: mgr.GetScheme(),
    }).SetupWithManager(mgr); err != nil {
        panic(err)
    }
    
    // 4. 启动 Manager
    if err := mgr.Start(ctrl.SetupSignalHandler()); err != nil {
        panic(err)
    }
}
```

### 4.3 SetupWithManager 详解

**Cluster Controller 的设置**：

```go
func (r *ClusterReconciler) SetupWithManager(mgr ctrl.Manager) error {
    return ctrl.NewControllerManagedBy(mgr).
        For(&ccv1.Cluster{}).              // 主资源：Cluster
        Owns(&ccv1.Shard{}).                // 子资源：Shard
        Owns(&ccv1.Proxy{}).                // 子资源：Proxy
        WithOptions(controller.Options{
            MaxConcurrentReconciles: 200,   // 并发数
            RateLimiter: workqueue.NewItemExponentialFailureRateLimiter(
                1*time.Second,              // 基础延迟
                30*time.Second,             // 最大延迟
            ),
        }).
        Complete(r)
}
```

**关键点**：

1. **`.For(&ccv1.Cluster{})`**：监听 Cluster 资源的变化
2. **`.Owns(&ccv1.Shard{})`**：声明拥有 Shard 资源
   - 当 Cluster 创建 Shard 时，Shard 会包含 `ownerReferences` 指向 Cluster
   - 删除 Cluster 时，所有 Shard 会被级联删除
3. **并发控制**：最多同时处理 200 个 Cluster
4. **限流器**：失败重试采用指数退避（1s → 2s → 4s → ... → 30s）

---

## 5. Reconcile 循环深度解析

### 5.1 Reconcile 函数签名

```go
func (r *ClusterReconciler) Reconcile(
    ctx context.Context,
    req ctrl.Request,
) (ctrl.Result, error)
```

**输入**：
- `ctx`：上下文，支持取消和超时
- `req`：请求，包含资源的 Namespace 和 Name

**输出**：
- `ctrl.Result`：控制是否重新排队
- `error`：错误信息

**返回值控制**：

| 返回值 | 含义 | 行为 |
|-------|------|------|
| `ctrl.Result{}, nil` | 成功，无需重新排队 | 完成 |
| `ctrl.Result{Requeue: true}, nil` | 立即重新排队 | 立即再次调谐 |
| `ctrl.Result{RequeueAfter: 10*time.Second}, nil` | 10 秒后重新排队 | 等待 10 秒后再次调谐 |
| `ctrl.Result{}, error` | 失败 | 指数退避重试 |

### 5.2 Reconcile 完整流程

```go
func (r *ClusterReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    // ============ 阶段 1: 加载配置 ============
    operatorConfig := &OperatorConfig{}
    r.Get(ctx, types.NamespacedName{
        Namespace: "operator-system",
        Name: "operator-config",
    }, operatorConfig)
    
    // ============ 阶段 2: 获取 Cluster 资源 ============
    cluster := &ccv1.Cluster{}
    if err := r.Get(ctx, req.NamespacedName, cluster); err != nil {
        if errors.IsNotFound(err) {
            return ctrl.Result{}, nil  // 资源已删除
        }
        return ctrl.Result{}, err
    }
    cluster = cluster.DeepCopy()  // 深拷贝，避免修改缓存
    
    // ============ 阶段 3: 收集当前状态 ============
    // 3.1 获取所有 Shard
    shards, err := r.listShards(ctx, cluster)
    
    // 3.2 获取 Proxy
    proxy, err := r.getProxy(ctx, cluster)
    
    // 3.3 获取所有 Proxy Pods
    proxyPods, err := r.getProxyPods(ctx, cluster, proxy)
    
    // 3.4 获取所有 Redis Pods（按 Shard 组织）
    shardToNodes, err := r.getRedisNodes(ctx, cluster, shards)
    
    // 3.5 获取 EntryPoint 配置
    entryPointConfig, err := r.getEntryPointConfig(ctx, cluster)
    
    // 3.6 获取 Redis 配置
    redisConfigs, err := r.listRedisConfig(ctx, cluster)
    
    // 3.7 获取 Proxy 配置
    proxyConfigs, err := r.listProxyConfig(ctx, cluster)
    
    // 3.8 获取版本历史
    revisions, err := r.listClusterControllerRevision(ctx, cluster)
    
    // ============ 阶段 4: 构建 Cluster 对象 ============
    cc := cluster.NewCluster(
        cluster,
        proxy,
        proxyPods,
        shards,
        shardToNodes,
        entryPointConfig,
        redisConfigs,
        proxyConfigs,
        revisions,
        r.Client,
        r.EventRecorder,
        operatorConfig,
    )
    
    // ============ 阶段 5: 执行调谐逻辑 ============
    result, err := cc.Reconcile(ctx)
    
    return result, err
}
```

### 5.3 辅助函数详解

#### **listShards：获取所有 Shard**

```go
func (r *ClusterReconciler) listShards(ctx context.Context, cluster *Cluster) ([]*Shard, error) {
    shardList := &ShardList{}
    err := r.List(ctx, shardList, client.MatchingLabels{
        "cluster-id": cluster.Name,
        "module": "redis",
    })
    
    activeShards := []*Shard{}
    for _, shard := range shardList.Items {
        if shard.DeletionTimestamp.IsZero() {
            activeShards = append(activeShards, &shard)
        }
    }
    
    return activeShards, nil
}
```

#### **getRedisNodes：获取 Redis Pod 并按 Shard 组织**

```go
func (r *ClusterReconciler) getRedisNodes(
    ctx context.Context,
    cluster *Cluster,
    shards []*Shard,
) (map[string][]*RedisNode, error) {
    podList := &corev1.PodList{}
    err := r.List(ctx, podList, client.MatchingLabels{
        "cluster-id": cluster.Name,
        "module": "redis",
    })
    
    shardToNodes := make(map[string][]*RedisNode)
    for _, pod := range podList.Items {
        shardName := pod.Labels["shard-name"]
        node := &RedisNode{
            Name: pod.Name,
            IP: pod.Status.PodIP,
            Phase: pod.Status.Phase,
        }
        shardToNodes[shardName] = append(shardToNodes[shardName], node)
    }
    
    return shardToNodes, nil
}
```

---

## 6. Cluster Controller 详解

### 6.1 Cluster Reconcile 流程

**流水线式调谐模式**：

```go
func (c *Cluster) Reconcile(ctx context.Context) (ctrl.Result, error) {
    // ========== 前置准备 ==========
    patchHelper, err := patch.NewHelper(c.Cluster, c.Client)
    defer func() {
        // 收尾：更新 Status 并 Patch 回 etcd
        c.updateStatus(ctx)
        patchHelper.Patch(ctx, c.Cluster)
        
        // 如果集群异常，10 秒后重新调谐
        if c.Status.Phase == ClusterPhaseUnavailable {
            result = ctrl.Result{RequeueAfter: 10*time.Second}
        }
    }()
    
    // ========== 阶段 1: OnOff 控制 ==========
    result, err = c.ReconcileOnOff(ctx)
    if err != nil || !result.IsZero() {
        return result, err
    }
    
    // ========== 阶段 2: 删除处理 ==========
    if !c.DeletionTimestamp.IsZero() {
        return c.HandlePreDelete(ctx)
    }
    
    err = c.EnsureFinalizer()
    
    if c.hasDeletionTimestampAnnotation() {
        hasDeleted, result, err = c.TryDelete(ctx)
        return result, err
    }
    
    // ========== 阶段 3: 核心调谐流水线 ==========
    phases := []func(context.Context) (ctrl.Result, error){
        c.EnsurePubs,              // 1. 确保 PodUnavailableBudget
        c.ReconcileBootstrapping,  // 2. 引导初始化
        c.ReconcileRelocation,     // 3. Pod 迁移调谐
        c.ReconcileScaling,        // 4. 扩缩容调谐
        c.ReconcileUpgrading,      // 5. 升级调谐
        c.ReconcileCleanup,        // 6. 清理调谐
    }
    
    for _, phase := range phases {
        result, err = phase(ctx)
        if err != nil || !result.IsZero() {
            return result, err  // 短路：任何阶段失败都中断
        }
    }
    
    return ctrl.Result{}, nil
}
```

### 6.2 阶段详解

#### **阶段 1: EnsurePubs - 确保 PodUnavailableBudget**

**作用**：控制滚动更新时的不可用 Pod 数量

```go
func (c *Cluster) EnsurePubs(ctx context.Context) (ctrl.Result, error) {
    pub := &PodUnavailableBudget{
        ObjectMeta: metav1.ObjectMeta{
            Name: c.Name + "-pub",
        },
        Spec: PUBSpec{
            MaxUnavailable: "20%",  // 最多 20% 的 Pod 不可用
            Selector: metav1.LabelSelector{
                MatchLabels: map[string]string{
                    "cluster-id": c.Name,
                },
            },
        },
    }
    
    return controllerutil.CreateOrUpdate(ctx, c.Client, pub, func() error {
        return nil
    })
}
```

#### **阶段 2: ReconcileBootstrapping - 引导初始化** ⭐

**这是集群从无到有的关键阶段**：

```go
func (c *Cluster) ReconcileBootstrapping(ctx context.Context) (ctrl.Result, error) {
    phases := []func(context.Context) (ctrl.Result, error){
        c.EnsureRevisions,      // 1. 确保版本历史
        c.EnsureRedisConfig,    // 2. 确保 Redis ConfigMap
        c.EnsureProxyConfig,    // 3. 确保 Proxy ConfigMap
        c.EnsureSeedShard,      // 4. 确保种子 Shard (000)
        c.EnsureShardsOrdinal,  // 5. 确保 Shard 编号连续
        c.EnsureEntryPoint,     // 6. 确保入口点
        c.EnsureClusterInfos,   // 7. 收集集群信息
    }
    
    for _, phase := range phases {
        result, err := phase(ctx)
        if err != nil || !result.IsZero() {
            return result, err
        }
    }
    
    return ctrl.Result{}, nil
}
```

**EnsureSeedShard 详解**：

```go
func (c *Cluster) EnsureSeedShard(ctx context.Context) (ctrl.Result, error) {
    // 1. 检查种子 Shard 是否已正常启动
    if c.checkSeedShardStartupNormally() {
        return ctrl.Result{}, nil
    }
    
    // 2. 如果种子 Shard 不存在，创建它
    if c.SeedShard == nil {
        return c.CreateSeedShard(ctx)
    }
    
    // 3. 等待 Pod 启动
    if len(c.SeedShard.RunningAndReadyRedisNodes) == 0 {
        return ctrl.Result{RequeueAfter: 3*time.Second}, nil
    }
    
    return ctrl.Result{}, nil
}

func (c *Cluster) CreateSeedShard(ctx context.Context) (ctrl.Result, error) {
    shard := &Shard{
        ObjectMeta: metav1.ObjectMeta{
            Name: c.Name + "-000",  // 种子 Shard 编号固定为 000
            OwnerReferences: []metav1.OwnerReference{
                *metav1.NewControllerRef(c.Cluster, ccv1.GroupVersion.WithKind("Cluster")),
            },
        },
        Spec: ShardSpec{
            Replicas: c.Spec.ReplicasPerShard,
            Template: c.constructShardTemplate(),
        },
    }
    
    if err := c.Client.Create(ctx, shard); err != nil {
        return ctrl.Result{}, err
    }
    
    // 等待 Shard Controller 创建 Pod
    return ctrl.Result{RequeueAfter: 3*time.Second}, nil
}
```

**EnsureEntryPoint 详解**：

```go
func (c *Cluster) EnsureEntryPoint(ctx context.Context) (ctrl.Result, error) {
    // 1. 选择一个健康的 Redis 节点作为入口点
    node := c.selectEntryPoint(ctx)
    if node == nil {
        return ctrl.Result{RequeueAfter: 3*time.Second}, 
               fmt.Errorf("no available entry point")
    }
    
    // 2. 创建或更新 EntryPoint ConfigMap
    configMap := &corev1.ConfigMap{
        ObjectMeta: metav1.ObjectMeta{
            Name: c.Name + "-entry-point",
        },
        Data: map[string]string{
            "address": node.Address(),  // "10.244.1.10:6379"
        },
    }
    
    return controllerutil.CreateOrUpdate(ctx, c.Client, configMap, func() error {
        configMap.Data["address"] = node.Address()
        return nil
    })
}

func (c *Cluster) selectEntryPoint(ctx context.Context) *RedisNode {
    // 选择条件：
    // 1. 节点是 Master
    // 2. 节点有 Slot
    // 3. 节点认识集群中大多数节点
    
    for _, shard := range c.Shards {
        for _, node := range shard.RunningAndReadyRedisNodes {
            if node.IsMaster() && 
               node.HasSlots() && 
               node.HasMetMostNodes() {
                return node
            }
        }
    }
    
    return nil
}
```

#### **阶段 4: ReconcileScaling - 扩缩容调谐** ⭐⭐⭐

**这是最复杂的阶段**：

```go
func (c *Cluster) ReconcileScaling(ctx context.Context) (ctrl.Result, error) {
    if c.Spec.Paused {
        return ctrl.Result{}, nil
    }
    
    phases := []func(context.Context) (ctrl.Result, error){
        c.ScaleOutProxyReplica,     // 1. 扩容 Proxy 副本
        c.ScaleOutShardsReplica,    // 2. 扩容 Shard 副本（从副本）
        c.ScaleOutShards,           // 3. 扩容 Shard 数量
        c.ScaleInShardsReplica,     // 4. 缩容 Shard 副本
        c.ScaleInShards,            // 5. 缩容 Shard 数量
        c.ScaleInProxyReplica,      // 6. 缩容 Proxy 副本
    }
    
    for _, phase := range phases {
        result, err := phase(ctx)
        if err != nil || !result.IsZero() {
            return result, err
        }
    }
    
    return ctrl.Result{}, nil
}
```

**ScaleOutShards 详解**：

```go
func (c *Cluster) ScaleOutShards(ctx context.Context) (ctrl.Result, error) {
    currentShards := len(c.Shards)
    desiredShards := c.Spec.Shards
    
    // 1. 创建新的 Shard
    if currentShards < desiredShards {
        for i := currentShards; i < desiredShards; i++ {
            shard := c.CreateVersionedShard(ctx, i)
            c.Shards = append(c.Shards, shard)
        }
        
        // 等待 Shard Controller 创建 Pod
        return ctrl.Result{RequeueAfter: 3*time.Second}, nil
    }
    
    // 2. 所有 Shard 创建完成后，执行 Rebalance
    if currentShards == desiredShards {
        return c.Rebalance(ctx, nil)
    }
    
    return ctrl.Result{}, nil
}
```

**Rebalance 流程**：

```go
func (c *Cluster) Rebalance(ctx context.Context, removeNodes []string) (ctrl.Result, error) {
    balance := rebalance.NewBalance(
        c.EntryPoint.Address(),
        c.ClusterWholeInfos,
        c.Shards,
        removeNodes,
    )
    
    phases := []func() error{
        balance.FillMissingSlots,          // 1. 填补丢失的 Slot
        balance.EnsureTopologyShards,      // 2. 确保拓扑结构
        balance.HandleMigrationInterrupt,  // 3. 处理中断的迁移
        balance.EnsureConsistencyCluster,  // 4. 确保集群一致性
        balance.ReconcileShardSlots,       // 5. 调谐 Shard 的 Slot 分配
        balance.ReconcileRedisSlots,       // 6. 执行实际的 Slot 迁移
    }
    
    for _, phase := range phases {
        if err := phase(); err != nil {
            return ctrl.Result{RequeueAfter: 3*time.Second}, err
        }
    }
    
    return ctrl.Result{}, nil
}
```

**ReconcileShardSlots：计算迁移计划**

```go
func (b *Balance) ReconcileShardSlots() error {
    totalSlots := 16384
    shardCount := len(b.Shards)
    slotsPerShard := totalSlots / shardCount
    
    // 1. 计算每个 Shard 应该拥有的 Slot 数量
    desiredSlots := make(map[string]int)
    for i, shard := range b.Shards {
        desiredSlots[shard.Name] = slotsPerShard
        if i < totalSlots%shardCount {
            desiredSlots[shard.Name]++  // 余数分配给前面的 Shard
        }
    }
    
    // 2. 生成迁移计划
    plan := b.GenBalancePlan(desiredSlots)
    
    // 3. 保存迁移计划
    b.MigrationPlan = plan
    
    return nil
}
```

**ReconcileRedisSlots：执行迁移**

```go
func (b *Balance) ReconcileRedisSlots() error {
    for _, task := range b.MigrationPlan {
        // 1. 准备迁移
        b.execCommand(task.SourceNode, 
            fmt.Sprintf("CLUSTER SETSLOT %d MIGRATING %s", task.Slot, task.TargetNodeID))
        b.execCommand(task.TargetNode, 
            fmt.Sprintf("CLUSTER SETSLOT %d IMPORTING %s", task.Slot, task.SourceNodeID))
        
        // 2. 获取 Slot 中的所有 Key
        keys := b.execCommand(task.SourceNode, 
            fmt.Sprintf("CLUSTER GETKEYSINSLOT %d 100", task.Slot))
        
        // 3. 逐个迁移 Key
        for _, key := range keys {
            b.execCommand(task.SourceNode, 
                fmt.Sprintf("MIGRATE %s %d %s 0 5000", 
                    task.TargetNode, task.TargetPort, key))
        }
        
        // 4. 完成迁移
        for _, node := range b.AllNodes {
            b.execCommand(node, 
                fmt.Sprintf("CLUSTER SETSLOT %d NODE %s", task.Slot, task.TargetNodeID))
        }
    }
    
    return nil
}
```

#### **阶段 5: ReconcileUpgrading - 升级调谐**

```go
func (c *Cluster) ReconcileUpgrading(ctx context.Context) (ctrl.Result, error) {
    if c.Spec.Paused {
        return ctrl.Result{}, nil
    }
    
    phases := []func(context.Context) (ctrl.Result, error){
        c.UpgradeShards,  // 升级 Shard
        c.UpgradeProxy,   // 升级 Proxy
    }
    
    for _, phase := range phases {
        result, err := phase(ctx)
        if err != nil || !result.IsZero() {
            return result, err
        }
    }
    
    return ctrl.Result{}, nil
}

func (c *Cluster) UpgradeShards(ctx context.Context) (ctrl.Result, error) {
    // 倒序遍历，从最后一个 Shard 开始升级（金丝雀发布）
    for i := len(c.Shards) - 1; i >= 0; i-- {
        shard := c.Shards[i]
        targetObj := c.constructVersionedShard(i)
        
        // 检查是否需要升级
        canUpgrade, hasUpgraded := shard.CheckUpgradable(targetObj)
        
        if canUpgrade {
            // 更新 Shard 的 Template
            shard.Spec.Template = targetObj.Spec.Template
            if err := c.Client.Update(ctx, shard); err != nil {
                return ctrl.Result{}, err
            }
            
            // 一次只升级一个 Shard
            return ctrl.Result{RequeueAfter: 3*time.Second}, nil
        }
    }
    
    return ctrl.Result{}, nil
}
```

### 6.3 状态更新机制

```go
func (c *Cluster) updateStatus(ctx context.Context) {
    // 1. 更新 Phase
    if c.isCreating() {
        c.Status.Phase = ClusterPhaseCreating
    } else if c.isScalingPhase() {
        c.Status.Phase = ClusterPhaseScaling
    } else if c.isUpgrading() {
        c.Status.Phase = ClusterPhaseUpgrading
    } else if c.hasUnavailableShard() {
        c.Status.Phase = ClusterPhaseUnavailable
    } else if c.hasUnexpectedIssue() {
        c.Status.Phase = ClusterPhaseUnexpected
    } else {
        c.Status.Phase = ClusterPhaseRunning
    }
    
    // 2. 更新 Conditions
    conditionsutil.MarkTrue(c, ConditionTypeAvailable)
    conditionsutil.MarkTrue(c, ConditionTypeClusterScaled)
    conditionsutil.MarkFalse(c, ConditionTypeProgressing)
    
    // 3. 更新统计信息
    c.Status.Shards = len(c.Shards)
    c.Status.ReadyShards = c.countReadyShards()
    c.Status.ReadyReplicas = c.countReadyReplicas()
}
```

---

## 7. Shard Controller 详解

### 7.1 Shard Reconcile 流程

```go
func (r *ShardReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    // 1. 获取 Shard 资源
    shard := &Shard{}
    if err := r.Get(ctx, req.NamespacedName, shard); err != nil {
        return ctrl.Result{}, client.IgnoreNotFound(err)
    }
    
    // 2. 确保 StatefulSet
    sts := r.constructStatefulSet(shard)
    if err := controllerutil.CreateOrUpdate(ctx, r.Client, sts, func() error {
        sts.Spec.Replicas = &shard.Spec.Replicas
        sts.Spec.Template = shard.Spec.Template
        return nil
    }); err != nil {
        return ctrl.Result{}, err
    }
    
    // 3. 配置主从关系
    if err := r.reconcileReplication(ctx, shard); err != nil {
        return ctrl.Result{RequeueAfter: 3*time.Second}, err
    }
    
    // 4. 更新 Status
    shard.Status.ReadyReplicas = r.countReadyPods(shard)
    r.Status().Update(ctx, shard)
    
    return ctrl.Result{}, nil
}
```

### 7.2 构造 StatefulSet

```go
func (r *ShardReconciler) constructStatefulSet(shard *Shard) *appsv1.StatefulSet {
    return &appsv1.StatefulSet{
        ObjectMeta: metav1.ObjectMeta{
            Name:      shard.Name,
            Namespace: shard.Namespace,
            OwnerReferences: []metav1.OwnerReference{
                *metav1.NewControllerRef(shard, ccv1.GroupVersion.WithKind("Shard")),
            },
        },
        Spec: appsv1.StatefulSetSpec{
            Replicas:    &shard.Spec.Replicas,
            ServiceName: shard.Name + "-headless",
            Selector: &metav1.LabelSelector{
                MatchLabels: map[string]string{
                    "shard-name": shard.Name,
                },
            },
            Template: corev1.PodTemplateSpec{
                ObjectMeta: metav1.ObjectMeta{
                    Labels: map[string]string{
                        "shard-name": shard.Name,
                        "module":     "redis",
                    },
                },
                Spec: shard.Spec.Template.Spec,
            },
        },
    }
}
```

### 7.3 配置主从关系

```go
func (r *ShardReconciler) reconcileReplication(ctx context.Context, shard *Shard) error {
    pods := r.listPods(ctx, shard)
    
    // 1. 选择 Master（通常是 Pod-0）
    masterPod := pods[0]
    
    // 2. 配置 Slave
    for i := 1; i < len(pods); i++ {
        slavePod := pods[i]
        
        // 执行 REPLICAOF 命令
        cmd := fmt.Sprintf("REPLICAOF %s 6379", masterPod.Status.PodIP)
        r.execRedisCommand(slavePod, cmd)
    }
    
    return nil
}
```

---

## 8. 监控与可观测性

### 8.1 关键指标

**Operator 级别**：

| 指标 | 说明 | 告警阈值 |
|------|------|---------|
| `operator_reconcile_total` | Reconcile 总次数 | - |
| `operator_reconcile_errors_total` | Reconcile 失败次数 | > 10/min |
| `operator_reconcile_duration_seconds` | Reconcile 耗时 | P99 > 30s |
| `workqueue_depth` | 工作队列深度 | > 1000 |
| `workqueue_adds_total` | 队列添加事件数 | - |

**Cluster 级别**：

| 指标 | 说明 | 告警阈值 |
|------|------|---------|
| `cluster_phase` | 集群状态 | Unavailable |
| `cluster_shards_total` | Shard 总数 | - |
| `cluster_ready_shards` | 就绪 Shard 数 | < 期望值 |
| `cluster_migration_status` | Slot 迁移状态 | 长时间卡住 |

### 8.2 日志级别

```go
// V(0) - 错误和重要状态变化
logger.Error(err, "failed to create shard")

// V(1) - 一般操作信息
logger.V(1).Info("scaling cluster", "from", 3, "to", 6)

// V(2) - 详细调试信息
logger.V(2).Info("comparing specs", "old", oldSpec, "new", newSpec)
```

### 8.3 Event 事件

```go
// 成功事件
r.EventRecorder.Event(cluster, corev1.EventTypeNormal, "Scaled", 
    fmt.Sprintf("Scaled from %d to %d shards", oldCount, newCount))

// 警告事件
r.EventRecorder.Event(cluster, corev1.EventTypeWarning, "ScaleFailed",
    fmt.Sprintf("Failed to scale: %v", err))
```

---

## 9. 故障排查指南

### 9.1 常见问题

**问题 1：Cluster 卡在 Creating 状态**

**现象**：
```bash
kubectl get cluster my-redis
NAME       PHASE      SHARDS   READY
my-redis   Creating   0        0
```

**排查**：
```bash
# 1. 查看 Cluster 事件
kubectl describe cluster my-redis

# 2. 查看 Operator 日志
kubectl logs -n operator-system deploy/cache-cloud-operator

# 3. 检查 Shard 是否创建
kubectl get shard -l cluster-id=my-redis

# 4. 检查 Pod 是否创建
kubectl get pod -l cluster-id=my-redis
```

**解决**：
- 资源不足 → 增加节点或调整资源请求
- 镜像拉取失败 → 检查镜像地址和网络
- Shard Controller 异常 → 重启 Operator

**问题 2：Rebalance 卡住**

**现象**：
```bash
kubectl get cluster my-redis -o yaml | grep migrating
  migratingStatus: "5000/16384"  # 长时间不变
```

**排查**：
```bash
# 1. 查看 EntryPoint
kubectl get cm my-redis-entry-point -o yaml

# 2. 连接 EntryPoint 执行命令
redis-cli -h <entry-point-ip> -p 6379 CLUSTER NODES

# 3. 检查是否有卡住的迁移
redis-cli -h <entry-point-ip> -p 6379 CLUSTER SLOTS
```

**解决**：
- 手动完成迁移：`CLUSTER SETSLOT <slot> NODE <node-id>`
- 重置迁移状态：`CLUSTER SETSLOT <slot> STABLE`
- 增加迁移超时时间

**问题 3：Pod 频繁重启**

**现象**：
```bash
kubectl get pod -l cluster-id=my-redis
NAME              READY   STATUS    RESTARTS   AGE
my-redis-000-0    1/1     Running   10         5m
```

**排查**：
```bash
# 1. 查看 Pod 日志
kubectl logs my-redis-000-0

# 2. 查看 Pod 事件
kubectl describe pod my-redis-000-0

# 3. 检查探针配置
kubectl get pod my-redis-000-0 -o yaml | grep -A 10 livenessProbe
```

**解决**：
- OOM → 增加内存限制
- 探针失败 → 调整探针参数
- 配置错误 → 检查 Redis 配置

### 9.2 诊断命令

**Cluster 级别**：

```bash
# 查看 Cluster 详情
kubectl get cluster my-redis -o yaml

# 查看 Cluster 事件
kubectl describe cluster my-redis

# 查看 Cluster Conditions
kubectl get cluster my-redis -o jsonpath='{.status.conditions}'

# 强制触发 Reconcile
kubectl annotate cluster my-redis debug.timestamp=$(date +%s)
```

**Shard 级别**：

```bash
# 查看所有 Shard
kubectl get shard -l cluster-id=my-redis

# 查看 Shard 详情
kubectl describe shard my-redis-000

# 查看 Shard 的 StatefulSet
kubectl get sts -l shard-name=my-redis-000
```

**Pod 级别**：

```bash
# 查看所有 Redis Pod
kubectl get pod -l cluster-id=my-redis,module=redis

# 连接 Redis Pod
kubectl exec -it my-redis-000-0 -- redis-cli

# 查看 Redis 集群信息
kubectl exec -it my-redis-000-0 -- redis-cli CLUSTER INFO
kubectl exec -it my-redis-000-0 -- redis-cli CLUSTER NODES
```

**Operator 级别**：

```bash
# 查看 Operator 日志
kubectl logs -n operator-system deploy/cache-cloud-operator -f

# 开启详细日志
kubectl patch deploy cache-cloud-operator -n operator-system -p \
  '{"spec":{"template":{"spec":{"containers":[{"name":"manager","args":["--v=2"]}]}}}}'

# 查看 Operator 指标
kubectl port-forward -n operator-system deploy/cache-cloud-operator 8080:8080
curl http://localhost:8080/metrics
```

---

## 10. 最佳实践

### 10.1 资源规划

**Cluster 规格**：

```yaml
apiVersion: cc.shopee.io/v1
kind: Cluster
metadata:
  name: my-redis
spec:
  shards: 3                     # 根据数据量和 QPS 规划
  replicasPerShard: 2           # 至少 2 个副本（1 Master + 1 Slave）
  
  resources:
    requests:
      memory: "2Gi"             # 根据实际需求设置
      cpu: "1"
    limits:
      memory: "4Gi"             # limits 设为 requests 的 2 倍
      cpu: "2"
  
  # 持久化存储
  storage:
    size: "50Gi"
    storageClassName: "fast-ssd"
```

**计算公式**：

```
Shard 数量 = max(
    数据量 / 单 Shard 容量,
    QPS / 单 Shard QPS
)

示例：
  - 数据量：200GB
  - 单 Shard 容量：40GB
  - QPS：100 万
  - 单 Shard QPS：10 万
  
Shard 数量 = max(200/40, 100/10) = max(5, 10) = 10
```

### 10.2 监控告警

**关键告警规则**：

```yaml
# Cluster 不可用
alert: ClusterUnavailable
expr: cluster_phase{phase="Unavailable"} == 1
for: 5m
labels:
  severity: critical
annotations:
  summary: "Cluster {{ $labels.cluster_name }} is unavailable"

# Shard 未就绪
alert: ShardNotReady
expr: cluster_ready_shards < cluster_shards_total
for: 10m
labels:
  severity: warning
annotations:
  summary: "Cluster {{ $labels.cluster_name }} has unready shards"

# Operator Reconcile 失败率高
alert: OperatorReconcileFailureHigh
expr: rate(operator_reconcile_errors_total[5m]) > 0.1
for: 5m
labels:
  severity: warning
annotations:
  summary: "Operator reconcile failure rate is high"
```

### 10.3 变更管理

**安全变更流程**：

```bash
# 1. 暂停自动调谐
kubectl patch cluster my-redis --type=merge -p '{"spec":{"paused":true}}'

# 2. 手动操作（例如：手动迁移 Slot）
redis-cli -h <master-ip> CLUSTER SETSLOT <slot> NODE <node-id>

# 3. 验证操作结果
redis-cli -h <master-ip> CLUSTER SLOTS

# 4. 恢复自动调谐
kubectl patch cluster my-redis --type=merge -p '{"spec":{"paused":false}}'
```

**灰度发布**：

```yaml
# 1. 创建新版本的 Cluster
apiVersion: cc.shopee.io/v1
kind: Cluster
metadata:
  name: my-redis-v2
spec:
  version: "7.2"  # 新版本
  # ... 其他配置与 my-redis 相同

# 2. 验证新集群
kubectl get cluster my-redis-v2
kubectl exec -it my-redis-v2-000-0 -- redis-cli INFO SERVER

# 3. 切换流量（通过应用层配置）
# 例如：修改应用配置，将 10% 流量指向新集群

# 4. 逐步增加流量
# 10% → 50% → 100%

# 5. 下线旧集群
kubectl delete cluster my-redis
```

### 10.4 故障演练

**定期进行故障演练**：

```bash
# 场景 1：Master Pod 删除
kubectl delete pod my-redis-000-0
# 观察：
# - Shard Controller 是否重建 Pod
# - 主从关系是否重新配置
# - Cluster 状态是否正常

# 场景 2：整个 Shard 删除
kubectl delete shard my-redis-002
# 观察：
# - Cluster Controller 是否重建 Shard
# - Rebalance 是否自动触发
# - Slot 是否重新分配

# 场景 3：Operator 重启
kubectl delete pod -n operator-system -l app=cache-cloud-operator
# 观察：
# - Operator 是否正常重启
# - 是否有调谐丢失
# - 集群状态是否保持一致

# 场景 4：网络分区
# 使用 Chaos Mesh 模拟网络分区
kubectl apply -f network-partition-chaos.yaml
# 观察：
# - 集群是否正常检测到分区
# - 是否触发故障转移
# - 数据是否一致
```

### 10.5 性能优化

**并发控制**：

```go
// 调整 Controller 的并发数
controllerOption := controller.Options{
    MaxConcurrentReconciles: 200,  // 根据 Operator 资源调整
}
```

**限流优化**：

```go
// 自定义限流器
rateLimiter := workqueue.NewItemExponentialFailureRateLimiter(
    1*time.Second,   // 基础延迟
    30*time.Second,  // 最大延迟
)
```

**缓存优化**：

```go
// Informer 缓存大小
cache.Options{
    DefaultNamespaces: map[string]cache.Config{
        "default": {
            SyncPeriod: 10 * time.Minute,  // 缓存同步周期
        },
    },
}
```

---

## 总结

### Operator 核心要点

1. **声明式 API**
   - 用户只需声明期望状态
   - Operator 负责实现

2. **Controller 模式**
   - Watch → Queue → Reconcile
   - 幂等性 + 最终一致性

3. **分层设计**
   - Cluster → Shard → Pod
   - 每层只关心自己的职责

4. **自动化运维**
   - 自动扩缩容
   - 自动故障转移
   - 自动升级

5. **可观测性**
   - 日志 + 指标 + 事件
   - 完善的监控告警

---

**文档版本**：v1.0  
**最后更新**：2025-11-13  
**适用范围**：Cache Cloud Kubernetes Operator (Redis Cluster)






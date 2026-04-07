### **1. 触发机制 - Watch 机制**

当 HTTP 请求（比如通过 API Server）更新了 Kubernetes 资源后:
- **etcd 更新**: Kubernetes API Server 将变更持久化到 etcd
- **Watch 触发**: Controller-runtime 通过 `Watch` 机制监听 `Cluster` 资源的变更
- **进入 Reconcile**: 一旦检测到变更,就会将该资源加入工作队列,然后触发 `Reconcile` 函数

查看 ```398:414:operator/internal/controller/cluster_controller.go``` 可以看到监听配置:
- 监听 `Cluster` 资源本身 (`.For(&ccv1.Cluster{})`)
- 监听其拥有的子资源 `Shard` 和 `Proxy` (`.Owns(&ccv1.Shard{}).Owns(&ccv1.Proxy{})`)
- 任何这些资源的变更都会触发 Reconcile

### **2. Reconcile 函数执行逻辑**

这个函数采用了**声明式调谐**模式,主要分`为以下几个阶段:

#### **第一阶段: 加载 Operator 配置 (74-94行)**
```go
// 1. 获取 Operator 全局配置
operatorConfig := &kube.OperatorConfig{}
rawOperatorConf := corev1.ConfigMap{}
err := r.Get(ctx, types.NamespacedName{
    Namespace: pkgcon.OperatorNamespace,
    Name:      pkgcon.OperatorConfigName,
}, &rawOperatorConf)
```
- 从 ConfigMap 中读取 Operator 的全局配置
- 如果不存在则使用默认配置

#### **第二阶段: 获取目标 Cluster 资源 (96-104行)**
```go
// 2. 获取触发 Reconcile 的 Cluster 对象
c := &ccv1.Cluster{}
err = r.Get(ctx, req.NamespacedName, c)
c = c.DeepCopy()  // 深拷贝,避免修改缓存
```
- `req.NamespacedName` 包含了触发 Reconcile 的资源名称和命名空间
- 深拷贝确保修改不会影响缓存中的对象

#### **第三阶段: 收集集群当前状态 (106-160行)**
这是**状态发现**阶段,收集集群的完整当前状态:

```go
// 3. 获取所有 Shard (Redis 分片)
activeShards, _, err := r.listShards(ctx, c)

// 4. 获取 Proxy 对象
proxy, err := r.getProxy(ctx, req)

// 5. 获取所有 Proxy Pods
proxyPods, err := r.getProxyPods(ctx, c, proxy)

// 6. 获取所有 RedisNode (按 shard 组织)
shardToNodes, err := r.getRedisNodes(ctx, c, activeShards)

// 7. 获取入口点配置
entryPointConfig, err := r.getEntryPointConfig(ctx, req)

// 8. 获取 Redis 配置
redisConfigMap, err := r.listRedisConfig(ctx, req)

// 9. 获取 Proxy 配置
proxyConfigMap, err := r.listProxyConfig(ctx, req)

// 10. 获取版本历史
clusterRevisions, err := r.listClusterControllerRevision(ctx, c)
```

每个辅助函数都通过 **Label Selector** 查询相关资源,例如:
- `listShards`: 查询带有 `cluster-id=<name>` 和 `module=redis` 标签的 Shard
- `getRedisNodes`: 查询所有 Redis Pod,并按 Shard 组织

#### **第四阶段: 构建 Cluster 对象 (162-174行)**
```go
// 11. 将所有状态信息封装到一个 Cluster 对象中
cc := cluster.NewCluster(c,
    proxy,
    proxyPods,
    activeShards,
    shardToNodes,
    entryPointConfig,
    redisConfigMap,
    proxyConfigMap,
    clusterRevisions,
    r.Client,
    r.eventRecorder,
    operatorConfig,
)
```
- 将收集到的所有状态信息封装到业务逻辑层的 `Cluster` 对象
- 这个对象包含了进行调谐所需的所有信息

#### **第五阶段: 执行调谐逻辑 (176-185行)**
```go
// 12. 执行实际的调谐逻辑
result, err := cc.Reconcile(ctx)
```
这里调用的是 `cluster.Cluster.Reconcile`,它会:
- 比较**期望状态**（Spec）和**当前状态**（从 etcd 读取的实际资源）
- 执行必要的操作使当前状态趋近于期望状态
- 可能包括:创建/更新/删除 Pod、Shard、Proxy
- 更新 Status 字段反映当前状态

返回值 `ctrl.Result` 控制重新调谐的时机:
- `ctrl.Result{}`: 调谐成功,不需要重新排队
- `ctrl.Result{Requeue: true}`: 立即重新排队
- `ctrl.Result{RequeueAfter: 10*time.Second}`: 10秒后重新排队

### **3. 并发和限流控制 (398-414行)**

```go
controllerOption := controller.Options{
    MaxConcurrentReconciles: 200,  // 最多同时处理 200 个 Cluster
    RateLimiter: ...  // 限流器配置
}
```
- 支持最多 200 个 Cluster 并发调谐
- 使用指数退避和令牌桶算法限流
- 失败的调谐会以指数方式延迟重试(1s → 2s → 4s ... 最多30s)

### **4. 调谐循环的特点**

这是一个**持续循环**的过程:
- **Level-triggered(电平触发)**: 不关心变更的具体内容,只关心当前状态是否匹配期望状态
- **幂等性**: 多次调用应该产生相同的结果
- **最终一致性**: 通过不断重试最终达到期望状态

### **总结流程图**

```
HTTP请求 → API Server → etcd更新
                ↓
            Watch机制检测到变更
                ↓
         加入工作队列(带限流)
                ↓
    ========= Reconcile函数 =========
    1. 加载配置
    2. 获取Cluster对象
    3. 收集当前状态(Shards/Proxy/Pods/ConfigMaps)
    4. 构建完整Cluster视图
    5. 执行调谐逻辑(比较期望vs实际,执行操作)
    6. 更新Status
    7. 返回是否需要重新排队
    ================================
                ↓
    成功 → 完成 / 失败或未完成 → 重新排队
```

这就是 Kubernetes Operator 的核心工作原理！
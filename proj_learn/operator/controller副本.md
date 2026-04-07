好的，我们来庖丁解牛，一个模块一个模块地拆解这个 `Operator` 的核心设计。

首先，我们来看左上角的 **`CR Object` (自定义资源对象)** 模块。

---

### CR Object: 定义我们管理的目标

在讲这几个方块之前，你先要理解一个最重要的概念：**什么是 CR (Custom Resource)**？

在 Kubernetes 的世界里，它原生只认识 `Pod`, `Deployment`, `Service` 这些东西。但我们的需求是管理“Redis 集群”，Kubernetes 压根不认识这是个啥。

**CRD (Custom Resource Definition)** 就是我们给 Kubernetes 的一本“新生词词典”，我们通过它告诉 K8s：“嘿，现在我定义一个新名词叫 `RedisCluster`，它有 `version`, `shards`, `replicas` 这些属性。”

而 **`CR Object`** 就是我们用这本词典创造出来的“新词汇”的**具体实例**。

说白了，`CR Object` 就是我们用 `YAML` 文件定义的、**我们希望最终得到的那个 Redis 集群应该长什么样**。它就是我们给 `Operator`下达的最终“**目标状态**”或“**军令状**”。

<br/>
<img src="https://storage.googleapis.com/cursor-ai-share-images/fc790409-f538-4e8c-905c-37299c8f2f45.png" width="800" />
<br/>

现在我们来拆解这个模块里的五个核心对象，它们形成了一个清晰的“**总-分**”层级结构：

#### 1. `Cluster` (集群)

*   **这是最高层级的对象，也是唯一一个需要用户直接关心的对象。**
*   **作用**: 定义了一个完整的、逻辑上的 Redis 集群。你可以把它想象成一个**“总订单”**。
*   **YAML 定义内容 (Spec)**:
    *   `name`: "my-production-redis"
    *   `version`: "6.2.7"
    *   `totalShards`: 3 (我总共想要3个分片)
    *   `replicasPerShard`: 1 (每个分片带1个从库)
    *   `proxyType`: "default-proxy" (使用哪种代理)
    *   ... 其他高级配置

#### 2. `Shard` (分片)

*   **这是 `Cluster` 的下一级，由 `Cluster Controller` 自动创建和管理，用户一般不直接操作。**
*   **作用**: 代表一个具体的数据分片，也就是 Redis Cluster 里的一个“主从小组”。
*   **YAML 定义内容**:
    *   `owner`: "my-production-redis" (我属于哪个 `Cluster`)
    *   `shardId`: 1 (我是第1个分片)
    *   `slots`: "0-5460" (我负责的哈希槽范围)
    *   `masterNode`: "redis-shard-1-replica-0"
    *   `replicaNodes`: ["redis-shard-1-replica-1"]

#### 3. `ShardReplica` (分片副本)

*   **这是 `Shard` 的下一级，由 `Shard Controller` 自动管理。**
*   **作用**: 代表一个**真实运行的 Redis 实例**，它最终会对应到一个 Kubernetes 的 `Pod`。
*   **YAML 定义内容**:
    *   `ownerShard`: "shard-1" (我属于哪个 `Shard`)
    *   `role`: "master" (我的角色是主库)
    *   `podName`: "redis-pod-xyz123" (我对应的底层 Pod 是谁)
    *   `health`: "healthy"

#### 4. `Proxy` (代理)

*   **与 `Shard` 平级，同样由 `Cluster Controller` 管理。**
*   **作用**: 定义了整个集群的**访问入口**，即代理层。对于一些需要代理的 Redis 模式 (如 Twemproxy 模式)，这个对象是必须的。
*   **YAML 定义内容**:
    *   `owner`: "my-production-redis"
    *   `type`: "default-proxy"
    *   `replicas`: 2 (我需要2个代理实例来保证高可用)
    *   `listenPort`: 6379

#### 5. `ProxyReplica` (代理副本)

*   **`Proxy` 的下一级，由 `Proxy Controller` 管理。**
*   **作用**: 代表一个**真实运行的 Proxy 实例**，同样会对应到一个 `Pod`。

---

### 总结

这个 `CR Object` 模块的核心思想是**“分层委托”**：

*   **用户**只需要提交一个 `Cluster` 对象，像老板一样下达一个最高指示：“我要个3主3从的集群”。
*   **`Cluster Controller`** 看到这个 `Cluster` 对象后，就像部门经理领了任务，它会把任务分解，去创建 3 个 `Shard` 对象和 1 个 `Proxy` 对象。
*   **`Shard Controller`** 看到 `Shard` 对象后，就像项目组长，它会再去创建 1 个 `master` 角色的 `ShardReplica` 和 1 个 `slave` 角色的 `ShardReplica`。
*   最终，`ShardReplica Controller` 这样的**一线员工**，会去创建最底层的 `Pod`。

整个架构通过这种**声明式**和**分层**的设计，将一个复杂的“创建集群”任务，拆解成了每个 `Controller` 只关心自己那一小块资源、逻辑清晰、易于管理的模式。那条 **"Watch Cluster Spec"** 的箭头正是这一切的起点。





[3 tools called]

下面按“代码职责 → 关键流程 → 子文件夹”三层结构，把 `Cluster Controller` 讲清楚。你只要抓住 3 个关键词：监听、对比、调谐。

────────────────────────
一、核心职责（WHAT）  
────────────────────────

1. 监听 `Cluster` CR 的所有增删改事件。  
2. 对比「期望状态 Spec」与「实际状态 Status / K8s 现状」。  
3. 调谐（Reconcile）：  
   • 创建 / 更新 `Shard`、`Proxy` 等下游 CR；  
   • 驱动 Rebalance、扩缩容、升级、故障恢复；  
   • 更新自身 `Status`，记录 Phase / Condition。

────────────────────────
二、关键流程（HOW）  
────────────────────────
下面按 `cluster_controller.go` 里 `Reconcile()` 的主干一步步走。

1. 读取 OperatorConfig  

   ```go
   raw := corev1.ConfigMap{}
   r.Get(ctx, NamespacedName{OperatorNamespace, OperatorConfigName}, &raw)
   operatorConfig := kube.NewOperatorConfig(raw) // 包含限速、重试、默认镜像等
   ```

2. 获取当前 Cluster 对象  

   ```go
   c := &ccv1.Cluster{}
   r.Get(ctx, req.NamespacedName, c)
   ```

3. 列出已存在的 Shard / Proxy  

   ```go
   activeShards, _, _ := r.listShards(ctx, c)
   proxy              := r.getProxy(ctx, req)
   proxyPods          := r.getProxyPods(ctx, c, proxy)
   ```

4. **核心对比逻辑**：  
   调用内部包 `controller/cluster/cluster_entry_point.go` → `Handle(ctx, cluster, activeShards, proxy, pods)`  
   这里会根据 Spec 决定以下动作：  
   • `SetupCluster()`：首次建集群  
   • `ScaleInOutShard()`：扩/缩分片  
   • `ScaleUpDownRedisPod()`：垂直伸缩 Pod 规格  
   • `Rebalance()`：重新分配槽位  
   • `Upgrade()`：版本升级  
   • `Relocation()`：跨 AZ 搬迁  
   每个动作会继续调用更细的 helper（见子模块）。

5. 记录事件并更新 `Status`  
   成功或失败都会 `r.eventRecorder.Eventf(...)`，同时 patch `Status` 字段：Phase、ReadyShard、ReadyProxy、Message 等。

6. 返回 `ctrl.Result{RequeueAfter: ...}`  
   根据限速器 (`rate.Limiter`) 控制重试频率。

────────────────────────
三、代码子模块（WHERE）  
────────────────────────
路径：`operator/internal/controller/cluster/`

1. **cluster_entry_point.go**  
   行为分发器，判断当前 Phase -> 选择对应 action。

2. **cluster_shard.go**  
   创建 / 缩容 Shard CR；分片计数、命名、标签计算。

3. **cluster_proxy.go & cluster_proxy_config.go**  
   生成 Proxy CR 及其 ConfigMap，维持代理层一致性。

4. **cluster_redis_config.go**  
   生成 Redis ConfigMap（比如 `cluster-enabled yes`、`maxmemory-policy noeviction`）。

5. **rebalance/**  
   整个重平衡算法库，步骤大体：  
   • 统计各 Shard 槽位 → 计算迁移计划(`plan.go`)  
   • 生成迁移步骤(`migration_step.go`)  
   • 通过 Redis Cluster 命令在线搬迁槽位(`migration.go`)  
   • `slot_fix.go` 用于校正 slot 丢失 / 多主异常。

6. **helper.go / pub.go**  
   通用工具：label 生成、ownerReference、事件封装。

────────────────────────
四、调用链一图流

```
Cluster CR 变化
   │
WATCH → Reconcile(loop)
   │
   ├─ 读取 OperatorConfig
   ├─ 获取 Cluster / Shard / Proxy / Pod
   │
   └─ cluster_entry_point.Handle()
        ├─ SetupCluster()
        ├─ ScaleIn/OutShard()
        ├─ Rebalance() ──► rebalance/*
        ├─ Upgrade()
        └─ ...
```

────────────────────────
五、怎么入手阅读

1. 先通读 `cluster_entry_point.go` 看它怎样路由到各个 action。  
2. 跳到你关心的 action 对应文件（如扩容就看 `cluster_shard.go`），跟进函数。  
3. 再进 rebalance 子包，理解算法细节。  
4. 最后回头看 `cluster_controller.go` 里事件录入、Status Patch 的套路，照着写测试或新功能。

掌握这条链路，你就真的吃透了 `Cluster Controller`。

先把三件事分清楚：  

1) 工单（你的人类意图）  
2) CR 对象（存进 K8s 的“声明”）  
3) Controller（代码写的“机器人”）

──────────────────────  
一、Cluster CR 和 Cluster Controller 是两码事  
──────────────────────  
• **Cluster CR（Custom Resource）**  

  - 就是一张 YAML，“我要一个 3-分片、1-副本的 Redis 集群”。  
  - 纯数据，存进 Kubernetes 的 etcd，谁都能 `kubectl get` 到。  
  - 它代表 **理想状态（Spec）**，以及系统写回去的 **现实状态（Status）**。

• **Cluster Controller**  

  - 一段常驻进程（Go 程序）  
  - 它订阅 Cluster CR 的事件流，并且定时 or 事件触发地跑 `Reconcile()`。  
  - 职责：把“理想”变成“现实”。必要时创建 Shard CR、Proxy CR，或者删除多余资源。  

一句话：**Cluster CR 是“我要什么”，Cluster Controller 是“帮我实现”。**

──────────────────────  
二、谁来触发调谐？两级触发机制  
──────────────────────  

1) **事件触发（K8s 级）**  
   - 当 **Cluster CR** 被 `create / update / delete` 时，Informer 会向 Controller 发事件，马上排队一次 Reconcile。  
   - 例子：你改 YAML 把 `spec.shards` 从 3 改成 4，Cluster CR 立即更新，Controller 立刻收到事件。

2) **对比触发（业务逻辑级）**  
   - Reconcile 里会对比：Spec（理想） vs. Status / 集群现状（现实）。  
   - 如果不一样，就开始**调谐动作**：扩分片、重平衡、更新状态。  
   - 如果已经一致，就啥也不做；但下一次事件（或定时）来时还是要再对一次，保证幂等。

所以你说的“工单标注的 CRobject 和现状不一样”→**正是第二层对比逻辑**；  
而“CR 变化引起调谐”→**说的是第一层事件触发**。两者缺一不可：

```
改 YAML → CR 更新 (事件) ─┐
                        ├─ Reconcile()
实际 Pod 状态 ← GET ←───┘      ├─ 不同？→ 调整 → 更新 Status
                                 └─ 相同？→ 什么也不做
```

──────────────────────  
三、把工单、CR、Controller 串成一句话  
──────────────────────  

1. 你（或上层系统）下 **工单** → 写/改一张 **Cluster CR YAML**。  
2. CR 存进 K8s 后 **事件** 通知 **Cluster Controller**。  
3. Controller 在 `Reconcile()` 里看：  
   “Spec 说要 4 个分片，但真实只有 3 个” → 创建新 Shard CR。  
4. Shard Controller、Deployment、Pod 等层层落地，直到真实环境达标。  
5. Controller 把进度写回 `status`，整条链路闭环。

这样就能理解：“Cluster” 这个词在架构里出现两次：  
• 作为 **数据**：Cluster CR；  
• 作为 **行为体**：Cluster Controller。  

它们处于“声明-执行”这条流水线上，角色完全不同。
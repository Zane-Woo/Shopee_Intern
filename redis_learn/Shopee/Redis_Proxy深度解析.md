# Shopee Cache Cloud Redis Proxy 深度解析

> 本文档详细介绍 Shopee Cache Cloud 中 Redis Proxy 的架构、工作原理和实践，适用于面试复习和技术深入理解。

---

## 目录

1. [Proxy 概念与定位](#1-proxy-概念与定位)
2. [Proxy 工作原理](#2-proxy-工作原理)
3. [MT-Proxy 架构（多线程版本）](#3-mt-proxy-架构多线程版本)
4. [部署架构与特点](#4-部署架构与特点)
5. [命令支持与限制](#5-命令支持与限制)
6. [Proxy 高级特性](#6-proxy-高级特性)
7. [优点与潜在风险](#7-优点与潜在风险)
8. [使用场景与最佳实践](#8-使用场景与最佳实践)
9. [故障排查指南](#9-故障排查指南)

---

## 1. Proxy 概念与定位

### 1.1 什么是 Redis Proxy

**Redis Proxy** 是 Shopee Cache Cloud 架构中的**核心中间层**，位于客户端和 Redis Cluster 之间。它的本质是一个**智能代理服务器**，为客户端提供透明的 Redis Cluster 访问能力。

**核心定位**：
```
客户端 → [Redis Proxy] → Redis Cluster
         ↑
    智能路由 + 连接池 + 故障屏蔽
```

### 1.2 为什么需要 Proxy

**问题背景**：
- Redis Cluster 使用 **Smart Client** 模式，客户端需要：
  - 维护完整的 Slot 路由表
  - 处理 MOVED/ASK 重定向
  - 实现连接池管理
  - 处理节点故障和拓扑变更

**Proxy 的价值**：

| 维度 | 无 Proxy（原生 Cluster） | 有 Proxy（Cache Cloud） |
|------|------------------------|------------------------|
| **客户端复杂度** | 高（需要 Smart Client 库） | 低（使用普通 Redis 客户端） |
| **接入成本** | 高（各语言需单独适配） | 低（Drop-in 替换） |
| **连接数** | 客户端 × Redis 节点 | 可控（Proxy 连接池） |
| **故障感知** | 客户端自行处理 | Proxy 透明屏蔽 |
| **功能增强** | 受限于 Redis 原生能力 | 可扩展（限流、监控等） |

### 1.3 Proxy 在 Cache Cloud 中的作用

**核心职责**：

1. **智能路由**
   - 根据 Key 计算 Slot
   - 根据 Slot 路由到对应 Shard
   - 处理 MOVED/ASK 重定向

2. **连接池管理**
   - 复用后端 Redis 连接
   - 减少连接开销和资源占用

3. **故障屏蔽**
   - 自动检测 Redis 节点故障
   - 更新拓扑并切换路由

4. **读写分离**
   - 支持从 Slave 读取数据
   - 分担 Master 读压力

5. **增强功能**
   - 过载保护（限流、熔断）
   - 热 Key 本地缓存
   - ACL 权限控制
   - 监控指标采集

---

## 2. Proxy 工作原理

### 2.1 请求处理流程

**完整流程图**：

```
1. 客户端连接 Proxy
   ↓
2. 客户端发送 Redis 命令
   ↓
3. Proxy 解析命令（RESP 协议）
   ↓
4. 提取 Key 并计算 Slot
   Slot = CRC16(Key) mod 16384
   ↓
5. 查询路由表
   Thread-Local Cache → Router Actor
   ↓
6. 选择目标节点
   - 写命令 → Master
   - 读命令 → Master 或 Slave（根据配置）
   ↓
7. 从连接池获取连接
   ↓
8. 转发命令到 Redis
   ↓
9. 接收 Redis 响应
   ↓
10. 处理特殊响应
    - MOVED → 更新路由表，重试
    - ASK → 临时重定向，重试
    - 正常响应 → 返回客户端
    ↓
11. 释放连接到连接池
    ↓
12. 返回响应给客户端
```

**关键步骤详解**：

**步骤 4：Slot 计算**
```go
// CRC16 算法
func CalculateSlot(key string) int {
    // 处理 Hash Tag: {user:123} → user
    if start := strings.IndexByte(key, '{'); start >= 0 {
        if end := strings.IndexByte(key[start+1:], '}'); end >= 0 {
            key = key[start+1 : start+1+end]
        }
    }
    
    crc := CRC16([]byte(key))
    return int(crc) % 16384
}
```

**步骤 5：路由表查询**
- 优先查询 **Thread-Local 缓存**（避免锁竞争）
- 缓存未命中时查询 **Router Actor**
- Router 定期（15 秒）通过 `CLUSTER NODES` 更新拓扑

**步骤 10：重定向处理**
```
MOVED 错误：永久重定向
  - 说明 Slot 已迁移到其他节点
  - Proxy 更新路由表
  - 重新发送命令到新节点

ASK 错误：临时重定向
  - 说明 Slot 正在迁移中
  - Proxy 发送 ASKING 命令
  - 临时转发到目标节点（不更新路由表）
```

### 2.2 负载均衡机制

**DNS 轮询（客户端级别）**：

```
域名：elastic-xxxxx.cache.shopee.io
  ↓ DNS 解析
IP 列表：
  - 10.1.1.1 (Proxy-1)
  - 10.1.1.2 (Proxy-2)
  - 10.1.1.3 (Proxy-3)
  ↓
客户端轮询连接不同 Proxy
```

**连接级负载均衡**：
- 客户端通过 DNS 获取多个 Proxy IP
- 使用**连接池**时，每个连接可能指向不同 Proxy
- 自然形成负载分散

**Shard 级负载均衡（读写分离）**：

```
写请求：
  Key → Slot → Shard Master

读请求（开启 Slave 读）：
  Key → Slot → Shard {Master, Slave-1, Slave-2}
                        ↓
                   轮询或随机选择
```

**配置示例**：
```conf
# 从 Slave 读取配置
read-slave: true
slave-read-policy: roundrobin  # 或 random
```

### 2.3 连接池管理

**设计目标**：
- 复用连接，减少建连开销
- 控制连接数，避免资源耗尽
- 自动清理空闲连接

**连接池架构**：

```
Proxy Worker 1
  ↓
Connection Pool Dictionary
  ├─ "10.1.1.1:6379" → Stack<Connection>
  │   ├─ Conn-1 (idle)
  │   ├─ Conn-2 (idle)
  │   └─ Conn-3 (in-use)
  │
  ├─ "10.1.1.2:6379" → Stack<Connection>
  │   └─ Conn-4 (idle)
  │
  └─ "10.1.1.3:6379" → Stack<Connection>
      ├─ Conn-5 (idle)
      └─ Conn-6 (idle)
```

**核心 API**：

```cpp
// 获取连接
Connection* grabConnection(string host, int port) {
    string key = host + ":" + to_string(port);
    
    if (pool[key].empty()) {
        // 创建新连接
        return createConnection(host, port);
    } else {
        // 复用连接
        Connection* conn = pool[key].top();
        pool[key].pop();
        return conn;
    }
}

// 释放连接
void releaseConnection(Connection* conn) {
    conn->last_used_time = now();
    pool[conn->key].push(conn);
}
```

**连接池参数**：

| 参数 | 说明 | 默认值 | 备注 |
|------|------|--------|------|
| **Inactivity Timeout** | 空闲连接超时时间 | 60 秒 | 超过此时间的空闲连接会被关闭 |
| **Pool Maintenance Cycle** | 清理周期 | 30 秒 | 定时遍历连接池，关闭过期连接 |
| **Max Connections** | 最大连接数 | 无限制 | 通过 Redis `maxclients` 控制 |

**连接清理机制**：

```
定时器每 30 秒触发：
  遍历连接池中所有连接（从栈底到栈顶）
    ↓
  检查连接状态：
    - 连接是否断开？ → 关闭
    - 空闲时间 > 60 秒？ → 关闭
    - 否则 → 保留
```

**为什么不设置 MaxConnectionSize？**
- Proxy 到 Redis 的连接数通常可控
- Redis 本身有 `maxclients` 限制
- 设置上限会增加响应延迟（需要等待连接释放）

### 2.4 容错机制

**故障检测**：

**方式 1：被动检测（命令响应）**
```
Proxy 发送命令到 Redis
  ↓
连接断开 / 超时（默认 10 秒）
  ↓
Proxy 标记该连接不可用
  ↓
从连接池移除
```

**方式 2：主动检测（拓扑更新）**
```
Router 每 15 秒执行：
  CLUSTER NODES
    ↓
  解析节点状态：
    - fail: 节点故障
    - pfail: 可能故障
    - ok: 正常
    ↓
  更新路由表
```

**故障处理流程**：

**场景 1：Master 故障**
```
T0: Proxy 发送命令到 Master
T0+1s: 连接超时
T0+1s: Proxy 标记连接不可用
T0+15s: Router 更新拓扑
         发现 Master 变为 fail 状态
T0+25s: Redis Cluster 完成 Failover
         Slave 提升为新 Master
T0+30s: Router 下次更新时发现新 Master
T0+30s: Proxy 路由到新 Master
```

**场景 2：Slave 故障（开启从读）**
```
T0: Proxy 尝试从 Slave 读取
T0+1s: 连接超时
T0+1s: Proxy 立即切换到其他 Slave 或 Master
         （不等待拓扑更新）
```

**场景 3：Proxy 自身故障**
```
客户端通过 DNS 拥有多个 Proxy IP
  ↓
客户端连接池中的某个连接到 Proxy-1
  ↓
Proxy-1 故障
  ↓
客户端检测到连接断开
  ↓
客户端从连接池移除该连接
  ↓
客户端创建新连接到 Proxy-2（DNS 轮询）
```

**超时配置**：

| 超时类型 | 默认值 | 说明 |
|---------|--------|------|
| **后端超时** | 10 秒 | Proxy 到 Redis 的超时 |
| **客户端超时** | 由客户端设置 | 建议 1-3 秒 |

**重试策略**：

```
命令执行失败：
  ↓
错误类型判断：
  - MOVED / ASK → 更新路由，重试（最多 3 次）
  - 连接超时 → 切换节点，重试（最多 1 次）
  - 其他错误 → 直接返回给客户端
```

---

## 3. MT-Proxy 架构（多线程版本）

### 3.1 从 Redis-Proxy 到 MT-Proxy

**历史演进**：

| 版本 | 实现 | 特点 | 性能 |
|------|------|------|------|
| **Redis-Proxy** | 单线程 | 简单稳定 | 基准 100% |
| **MT-Proxy** | 多线程 | Actor 模型 + 自定义调度器 | 150-200% |

**为什么需要 MT-Proxy？**
- 单线程 Proxy 无法充分利用多核 CPU
- 大促期间 QPS 需求急剧上升
- 需要更高的吞吐量和更低的延迟

### 3.2 Actor 模型

**核心思想**：

> **"Don't communicate by sharing memory; share memory by communicating."**  
> —— Rob Pike

**Actor 特性**：
- 每个 Actor 是独立的执行单元
- Actor 之间通过**消息传递**通信
- Actor 状态是**私有的**，无法被直接访问
- 每个 Actor 有独立的 **Mailbox**（无限容量）

**Actor vs Goroutine**：

| 特性 | Actor 模型 | Go CSP 模型 |
|------|-----------|------------|
| **通信方式** | Mailbox（异步） | Channel（同步/异步） |
| **容量** | 无限 | 固定 |
| **状态** | 私有，不共享 | 可共享内存 |
| **典型语言** | Erlang, Scala | Go |

### 3.3 MT-Proxy 核心 Actor

**Actor 层次结构**：

```
Proxy (Root Actor)
  ↓
Gateway (监听端口，接收连接)
  ↓
Client_Agent (每个客户端连接)
  ↓
Router (路由管理)
  ↓
Redis_Agent (每个 Redis 节点)
  ↓
Redis_Channel (每个 Redis 连接)
```

**核心 Actor 详解**：

**1. Proxy Actor**
- **职责**：根 Actor，管理全局状态
- **生命周期**：Proxy 启动时创建，停止时销毁
- **子 Actor**：Gateway, Router, Logger, Info_Collector

**2. Gateway Actor**
- **职责**：监听客户端连接，接收请求
- **生命周期**：随 Proxy 创建
- **处理**：
  - 接受客户端 TCP 连接
  - 为每个连接创建 `Client_Agent`

**3. Client_Agent Actor**
- **职责**：代表一个客户端连接
- **生命周期**：客户端连接建立时创建，断开时销毁
- **处理**：
  - 接收客户端命令
  - 解析 RESP 协议
  - 发送命令到 Router 或直接到 Redis_Channel
  - 返回响应给客户端

**4. Router Actor**
- **职责**：管理路由表和拓扑信息
- **生命周期**：随 Proxy 创建
- **处理**：
  - 定期更新路由表（15 秒）
  - 处理 MOVED/ASK 重定向
  - 为命令选择目标 Redis 节点
  - 管理所有 `Redis_Agent`

**5. Redis_Agent Actor**
- **职责**：代表一个 Redis 节点（Master 或 Slave）
- **生命周期**：节点加入集群时创建，移除时销毁
- **处理**：
  - 管理到该节点的所有连接
  - 负载均衡（多个 Redis_Channel）
  - 监控节点健康状态

**6. Redis_Channel Actor**
- **职责**：代表一个到 Redis 的 TCP 连接
- **生命周期**：连接建立时创建，断开时销毁
- **处理**：
  - 发送命令到 Redis
  - 接收 Redis 响应
  - 处理 Pipeline 请求

### 3.4 Actor-Thread 调度器

**调度器设计**：

```
类比 Go 的 GMP 调度器：
  G (Goroutine) ≈ Actor
  M (Machine Thread) ≈ Worker Thread
  P (Processor) → MT-Proxy 没有 P
```

**为什么没有 P？**
- Go 的 P 是为了支持 **系统调用阻塞**时的 M 替换
- MT-Proxy 避免使用阻塞系统调用（都用异步 I/O）
- 简化调度器实现

**调度流程**：

```
1. Actor 创建时加入全局队列
   ↓
2. Worker Thread 从队列取 Actor
   ↓
3. 执行 Actor 的消息处理
   ↓
4. Actor 处理完一条消息后：
   - Mailbox 为空 → 放回队列（待机）
   - Mailbox 有消息 → 立即继续执行
   ↓
5. Worker Thread 继续取下一个 Actor
```

**Work Stealing**：
- 每个 Worker Thread 有**本地队列**
- 本地队列为空时，从其他线程**窃取** Actor
- 类似 Go 的 GMP 调度器

### 3.5 消息传递流程

**示例：GET 命令**

```
1. Client 发送 GET key1
   ↓
2. Gateway Actor 接收请求
   ↓ 消息：NewConnection
3. 创建 Client_Agent Actor
   ↓ 消息：ClientCommand
4. Client_Agent 解析命令
   计算 Slot = CRC16("key1") % 16384
   ↓ 消息：RouteRequest（可选，有缓存则跳过）
5. Router Actor 查询路由表
   返回目标节点：10.1.1.1:6379
   ↓ 消息：RedisRequest
6. Redis_Agent Actor 选择 Redis_Channel
   ↓ 消息：SendCommand
7. Redis_Channel Actor 发送命令到 Redis
   ↓ TCP 写入
8. Redis 返回响应
   ↓ TCP 读取
   ↓ 消息：RedisResponse
9. Redis_Channel 发送响应
   ↓ 消息：ClientResponse
10. Client_Agent 发送给客户端
    ↓ TCP 写入
11. Client 收到响应
```

**关键优化：Thread-Local 路由缓存**
- 每个 Worker Thread 缓存路由表
- 大部分请求跳过 Router Actor（减少消息传递）
- 缓存失效时才查询 Router

---

## 4. 部署架构与特点

### 4.1 部署方式

**K8S 部署（EKS）**：

```yaml
# Proxy Deployment 配置示例
apiVersion: apps/v1
kind: Deployment
metadata:
  name: elastic-xxxxx-proxy
spec:
  replicas: 3  # 至少 2 个实例
  selector:
    matchLabels:
      app: redis-proxy
  template:
    spec:
      containers:
      - name: mt-proxy
        image: harbor.shopeemobile.com/cache/redis-proxy:3.3.20
        resources:
          requests:
            cpu: "2"
            memory: "4Gi"
          limits:
            cpu: "4"
            memory: "8Gi"
        env:
        - name: REDIS_CLUSTER_NODES
          value: "redis-000:6379,redis-001:6379,redis-002:6379"
```

**服务暴露（DNS）**：

```
域名：elastic-xxxxx.cache.shopee.io
  ↓ CNAME
子域名：elastic-xxxxx-proxy.default.svc.cluster.local
  ↓ K8S Service
后端：
  - proxy-pod-1: 10.244.1.10:9031
  - proxy-pod-2: 10.244.1.11:9031
  - proxy-pod-3: 10.244.1.12:9031
```

### 4.2 资源配置

**CPU 配置**：

| 集群规模 | Proxy CPU | Worker 线程数 | 说明 |
|---------|----------|--------------|------|
| 小型（< 10 Shards） | 2 核 | 2-4 | 低 QPS 场景 |
| 中型（10-50 Shards） | 4 核 | 4-8 | 常规场景 |
| 大型（> 50 Shards） | 8 核 | 8-16 | 高 QPS 场景 |

**内存配置**：

```
基础内存：2GB
  + 连接池：每万连接约 100MB
  + 路由表：每 Shard 约 1MB
  + Local Cache：根据配置（通常 512MB-2GB）
```

**示例**：
- 100 Shards 集群
- 10000 客户端连接
- 1GB Local Cache
- **总内存需求**：2 + 0.1 + 0.1 + 1 ≈ **4GB**

### 4.3 高可用部署

**最小配置**：
- **至少 2 个 Proxy 实例**
- 单个 Proxy 故障不影响服务

**推荐配置**：
- **3+ 个 Proxy 实例**
- 跨多个 K8S 节点部署（Pod Anti-Affinity）
- 配置 **Pod Disruption Budget**

```yaml
# PDB 配置
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: elastic-xxxxx-proxy-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: redis-proxy
```

### 4.4 监控指标

**关键指标**：

| 类别 | 指标 | 说明 | 告警阈值 |
|------|------|------|---------|
| **连接** | `connected_clients` | 客户端连接数 | > 80% maxclients |
| **QPS** | `total_commands_processed` | 总请求数 | - |
| **延迟** | `usec_per_call` | 命令平均延迟 | P99 > 100ms |
| **错误率** | `total_error_replies` | 错误响应数 | > 1% |
| **CPU** | `used_cpu_sys + used_cpu_user` | CPU 使用率 | > 80% |
| **内存** | `used_memory` | 内存使用 | > 80% |
| **拒绝** | `total_commands_rejected` | 限流拒绝数 | > 0 |

**Grafana 面板**：
- Proxy QPS by worker
- Proxy Response Time by cmd
- Client Connections by proxy
- CPU/Memory Usage by proxy

---

## 5. 命令支持与限制

### 5.1 支持的命令

**完全支持**：
- **String**：GET, SET, INCR, DECR, MGET, MSET, etc.
- **Hash**：HGET, HSET, HMGET, HMSET, HGETALL, etc.
- **List**：LPUSH, RPUSH, LPOP, RPOP, LRANGE, etc.
- **Set**：SADD, SREM, SMEMBERS, SINTER, SUNION, etc.
- **Sorted Set**：ZADD, ZREM, ZRANGE, ZRANK, etc.
- **Pub/Sub**：PUBLISH, SUBSCRIBE, UNSUBSCRIBE, etc.
- **Transaction**：MULTI, EXEC, DISCARD, WATCH
- **Scripting**：EVAL, EVALSHA（v3.3.10+）
- **Blocking**：BLPOP, BRPOP, BRPOPLPUSH

**部分支持**：
- **SCAN**：支持 SCAN, SSCAN, HSCAN, ZSCAN
  - 但跨 Shard 的 SCAN 结果可能不一致
- **KEYS**：仅支持单 Shard 范围
  - 生产环境**不推荐使用**（性能问题）

### 5.2 不支持的命令

| 命令 | 原因 | 替代方案 |
|------|------|---------|
| **FLUSHALL** | 跨 Shard 操作 | 逐 Shard 执行 FLUSHDB |
| **SELECT** | Cluster 只有 DB 0 | 使用 Key 前缀隔离 |
| **MOVE** | 跨 DB 操作 | 不支持 |
| **RANDOMKEY** | 跨 Shard 操作 | 不支持 |

### 5.3 版本差异

**Redis-Proxy vs MT-Proxy**：

| 特性 | Redis-Proxy | MT-Proxy |
|------|-------------|----------|
| **EVALSHA** | 不支持 | v0.8.0+ 支持 |
| **MULTI/EXEC** | 支持 | v0.10.0+ 支持 |
| **Local Cache** | 不支持 | v0.5.0+ 支持 |
| **ACL** | 不支持 | v0.11.0+ 支持 |

---

## 6. Proxy 高级特性

### 6.1 Local Cache（本地缓存）

**功能概述**：
- Proxy 在内存中缓存热 Key
- 减少后端 Redis 访问
- 适用于读多写少场景

**工作原理**：

```
客户端 GET key1
  ↓
Proxy 检查 Local Cache
  ↓
缓存命中？
  ├─ 是 → 直接返回（无需访问 Redis）
  └─ 否 → 访问 Redis
           ↓
         缓存响应（TTL: 60s）
           ↓
         返回客户端
```

**配置参数**：

```conf
# 开启 Local Cache
local-cache-enabled: true

# 全局容量限制
local-cache-capacity: 1GB

# TTL
local-cache-ttl: 60s

# 只缓存特定命令
local-cache-commands: GET,HGET,HMGET
```

**缓存失效机制**：

1. **TTL 过期**
2. **LRU 淘汰**（内存不足时）
3. **主动失效**：
   - SET key → 失效 key 的缓存
   - DEL key → 失效 key 的缓存
   - 通过 `Redis_Cache_Invalidation_Channel` 传播

**性能提升**：
- **缓存命中率 80%** 的场景下
- **QPS 提升 3-5 倍**
- **延迟降低 50-70%**

### 6.2 过载保护

**限流机制**：

**按 QPS 限流**：
```conf
# 全局 QPS 限制
max-qps: 100000

# 单个命令 QPS 限制
max-qps-per-cmd:
  GET: 50000
  SET: 30000
```

**按 Shard 限流**：
```conf
# 单 Shard QPS 限制
max-qps-per-shard: 10000
```

**熔断机制**：

```
Redis 响应时间 > 阈值（如 100ms）
  ↓
累积慢查询计数
  ↓
慢查询比例 > 10%？
  ├─ 是 → 触发熔断
  │      ├─ 拒绝新请求（返回错误）
  │      ├─ 持续时间：10 秒
  │      └─ 之后自动恢复
  └─ 否 → 正常处理
```

**监控指标**：
- `total_commands_rejected`：被限流/熔断的请求数
- `rejected_commands_percentage`：拒绝率

### 6.3 ACL 权限控制

**功能**：
- 客户端需要 `AUTH` 认证
- 支持多用户、多权限
- 基于命令和 Key 模式的细粒度控制

**配置示例**：

```conf
# 开启 ACL
acl-enabled: true

# 用户配置
user default:
  password: "password123"
  commands: +@all -FLUSHDB -FLUSHALL
  keys: "*"

user readonly:
  password: "readonly123"
  commands: +@read
  keys: "public:*"
```

**认证流程**：

```
客户端连接 Proxy
  ↓
发送 AUTH username password
  ↓
Proxy 验证密码
  ↓
验证成功？
  ├─ 是 → 标记连接为已认证
  └─ 否 → 返回 ERR invalid password
```

### 6.4 Slow Log

**功能**：
- 记录慢查询
- 帮助定位性能问题

**配置**：

```conf
# 慢查询阈值（微秒）
slowlog-log-slower-than: 10000  # 10ms

# 慢查询记录数量
slowlog-max-len: 128
```

**查询 Slow Log**：

```redis
127.0.0.1:9031> SLOWLOG GET 10
1) 1) (integer) 3              # Slow log ID
   2) (integer) 1609459200     # 时间戳
   3) (integer) 12345          # 执行时间（微秒）
   4) 1) "HGETALL"             # 命令
      2) "user:12345"
   5) "10.1.1.100:54321"       # 客户端地址
```

---

## 7. 优点与潜在风险

### 7.1 Proxy 的优点

**1. 降低接入复杂度**
- ✅ 客户端无需实现 Smart Client 逻辑
- ✅ 支持所有 Redis 客户端库（Drop-in）
- ✅ 跨语言统一接入方式

**2. 连接数优化**
- ✅ 客户端不直接连接 Redis（减少连接数）
- ✅ Proxy 使用连接池复用连接
- ✅ 大幅降低 Redis 的连接压力

**3. 透明故障处理**
- ✅ 自动检测节点故障
- ✅ 自动更新路由表
- ✅ 对客户端透明

**4. 功能增强**
- ✅ Local Cache（热 Key 优化）
- ✅ 过载保护（限流/熔断）
- ✅ ACL 权限控制
- ✅ 监控指标采集
- ✅ Slow Log 分析

**5. 运维友好**
- ✅ 集中监控和告警
- ✅ 灰度升级（逐个 Proxy 升级）
- ✅ 流量控制和观察

### 7.2 潜在风险

**1. 单点故障风险**
- ⚠️ **问题**：单个 Proxy 故障影响部分客户端
- ✅ **缓解**：部署多个 Proxy 实例（至少 2 个）

**2. 额外延迟**
- ⚠️ **问题**：增加一跳网络延迟（通常 0.5-2ms）
- ✅ **缓解**：
  - 使用 Local Cache（热 Key）
  - Proxy 与 Redis 部署在同一 AZ
  - 使用高性能网络

**3. 资源开销**
- ⚠️ **问题**：Proxy 占用 CPU 和内存
- ✅ **缓解**：
  - 合理配置 Proxy 资源
  - 监控 Proxy 性能指标
  - 必要时扩容 Proxy

**4. 命令兼容性**
- ⚠️ **问题**：部分命令不支持（如 EVALSHA 早期版本）
- ✅ **缓解**：
  - 迁移前检查命令兼容性
  - 升级到最新 Proxy 版本
  - 查阅命令支持列表

**5. 复杂性增加**
- ⚠️ **问题**：增加系统复杂度（额外组件）
- ✅ **缓解**：
  - 完善的监控和告警
  - 详细的 SOP 文档
  - 定期演练故障场景

### 7.3 性能对比

**Benchmark 结果**（MT-Proxy vs Redis-Proxy）：

| 场景 | Redis-Proxy | MT-Proxy 0.11.7 | 提升 |
|------|-------------|----------------|------|
| **无 Pipeline** | 100% | 150% | +50% |
| **Pipeline 10** | 100% | 200% | +100% |
| **Pipeline 100** | 100% | 180% | +80% |

**与直连 Redis 对比**：

| 指标 | 直连 Redis | 通过 Proxy | 差异 |
|------|-----------|-----------|------|
| **QPS** | 100% | 95-98% | -2-5% |
| **延迟（P50）** | 1ms | 2ms | +1ms |
| **延迟（P99）** | 5ms | 8ms | +3ms |

---

## 8. 使用场景与最佳实践

### 8.1 适用场景

**强烈推荐**：
- ✅ **多语言接入**：团队使用多种编程语言
- ✅ **大规模集群**：Shard 数量 > 10
- ✅ **高并发场景**：QPS > 10 万
- ✅ **需要监控**：需要详细的监控指标
- ✅ **热 Key 问题**：可利用 Local Cache

**可选使用**：
- 🟡 **中小规模集群**：Shard 数量 < 10
- 🟡 **低延迟要求**：P99 延迟要求 < 5ms（考虑额外延迟）

**不推荐**：
- ❌ **单机 Redis**：直接连接更简单
- ❌ **极致性能**：对延迟要求极高（< 1ms）

### 8.2 最佳实践

**1. 客户端配置**
```python
# Python 示例
import redis

# 使用连接池
pool = redis.ConnectionPool(
    host='elastic-xxxxx.cache.shopee.io',
    port=9031,
    max_connections=100,
    socket_timeout=3,  # 3 秒超时
    socket_keepalive=True
)

client = redis.Redis(connection_pool=pool)
```

**2. 合理设置超时**
- 客户端超时：**1-3 秒**
- 避免过短（频繁超时）或过长（阻塞太久）

**3. 使用 Pipeline**
```python
# 批量操作使用 Pipeline
pipe = client.pipeline()
for i in range(100):
    pipe.set(f'key_{i}', f'value_{i}')
pipe.execute()
```

**4. 避免大 Key**
- 单个 Key 大小不超过 **1MB**
- 使用 Hash 拆分大对象

**5. 监控告警**
- 配置 Proxy CPU/内存告警
- 配置错误率告警
- 配置延迟告警

**6. 灰度迁移**
```
迁移步骤：
1. 创建 Elastic 集群（包含 Proxy）
2. 双写（旧集群 + 新集群）
3. 验证数据一致性
4. 切换读流量（10% → 50% → 100%）
5. 切换写流量
6. 下线旧集群
```

---

## 9. 故障排查指南

### 9.1 常见问题

**问题 1：Proxy 连接超时**

**现象**：
```
redis.exceptions.TimeoutError: Timeout reading from socket
```

**排查**：
1. 检查 Proxy 是否正常：`kubectl get pods -n <namespace>`
2. 检查 Proxy 日志：`kubectl logs <proxy-pod>`
3. 检查 Redis 后端是否正常
4. 检查网络连通性

**解决**：
- Proxy 故障 → 重启或扩容
- Redis 故障 → 等待 Failover
- 网络问题 → 联系网络团队

**问题 2：命令不支持**

**现象**：
```
ERR unknown command 'EVALSHA'
```

**原因**：
- Proxy 版本过低不支持该命令

**解决**：
1. 查询命令支持列表
2. 升级 Proxy 版本
3. 或修改应用代码使用替代命令

**问题 3：Proxy CPU 过高**

**现象**：
- Grafana 显示 Proxy CPU > 80%
- 延迟增加

**排查**：
1. 检查 QPS 是否异常增长
2. 检查是否有慢查询
3. 检查 Local Cache 命中率

**解决**：
- 扩容 Proxy 实例
- 优化慢查询
- 调整 Local Cache 配置

### 9.2 诊断命令

**Proxy 管理命令**：

```redis
# 查看 Proxy 信息
127.0.0.1:9031> PROXY INFO

# 查看后端连接
127.0.0.1:9031> PROXY CONNECTION LIST

# 查看 Slow Log
127.0.0.1:9031> SLOWLOG GET 10

# 禁用/启用 Slave 读
127.0.0.1:9031> PROXY BAN SLAVE_SLOT 0-5000
127.0.0.1:9031> PROXY UNBAN SLAVE_SLOT 0-5000
```

---

**文档版本**：v1.0  
**最后更新**：2025-11-06  
**适用范围**：Shopee Cache Cloud Elastic Redis & HA Redis


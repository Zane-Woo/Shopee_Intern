# Shopee Cache Cloud Redis Shard 深度解析

> 本文档详细介绍 Shopee Cache Cloud 中 Redis Shard（分片）的架构、工作原理和实践，适用于面试复习和技术深入理解。

---

## 目录

1. [Shard 概念与定位](#1-shard-概念与定位)
2. [Shard 工作原理](#2-shard-工作原理)
3. [Hash Slot 机制](#3-hash-slot-机制)
4. [Shard 架构设计](#4-shard-架构设计)
5. [Slot 迁移机制](#5-slot-迁移机制)
6. [高可用与故障转移](#6-高可用与故障转移)
7. [优点与潜在风险](#7-优点与潜在风险)
8. [使用场景与最佳实践](#8-使用场景与最佳实践)
9. [故障排查指南](#9-故障排查指南)

---

## 1. Shard 概念与定位

### 1.1 什么是 Redis Shard

**Redis Shard（分片）** 是 Redis 集群架构中的**核心概念**，代表集群中的一个数据分区单元。每个 Shard 负责管理 Hash Slot 的一个子集，从而实现数据的水平分片存储。

**核心定位**：
```
数据集
  ↓ 按 Hash Slot 分片
Shard-0 (Slots 0-5460)
Shard-1 (Slots 5461-10922)
Shard-2 (Slots 10923-16383)
  ↓
每个 Shard = Master + Slave(s)
```

### 1.2 为什么需要 Shard

**问题背景**：
- 单个 Redis 实例的**内存容量有限**（通常不超过 256GB）
- 单个实例的**写入吞吐量受限**（单线程处理写请求）
- **无法水平扩展**，只能垂直扩容（加内存/CPU）
- **故障影响范围大**，单点故障导致整个服务不可用

**Shard 的价值**：

| 维度 | 单实例 Redis | 多 Shard 集群 |
|------|------------|--------------|
| **容量** | 受限于单机内存（≤256GB） | 几乎无限（N × 单机容量） |
| **吞吐量** | 单机 QPS（~10万） | N × 单机 QPS |
| **可扩展性** | 无法水平扩展 | 动态增减 Shard |
| **可用性** | 单点故障影响全局 | 故障隔离（仅影响部分 Slot） |
| **写入性能** | 单点写入瓶颈 | 多 Master 并行写入 |

### 1.3 Shard 在 Redis Cluster 中的作用

**核心职责**：

1. **数据分片**
   - 每个 Shard 负责一组 Hash Slot
   - 数据根据 Key 的 Hash 值路由到对应 Shard

2. **独立的主从复制单元**
   - 每个 Shard 由 1 个 Master + N 个 Slave 组成
   - 提供数据冗余和读写分离能力

3. **故障隔离**
   - Shard 之间相互独立
   - 单个 Shard 故障不影响其他 Shard

4. **水平扩展基础**
   - 通过增加 Shard 实现集群扩容
   - 通过 Slot 迁移实现负载均衡

5. **高可用保障**
   - Shard 内部的 Master-Slave 自动故障转移
   - 保证服务连续性

---

## 2. Shard 工作原理

### 2.1 数据分片流程

**完整流程图**：

```
客户端写入 SET key value
  ↓
1. 计算 Hash Slot
   Slot = CRC16(Key) mod 16384
   ↓
2. 查找 Slot 对应的 Shard
   Slot 5000 → Shard-0
   ↓
3. 路由到 Shard Master
   写请求 → Master
   读请求 → Master 或 Slave（根据配置）
   ↓
4. 执行命令
   Master 执行写入
   ↓
5. 主从同步
   Master → Slave 异步复制
   ↓
6. 返回响应
```

**关键步骤详解**：

**步骤 1：Hash Slot 计算**
```go
// CRC16 算法计算 Slot
func CalculateSlot(key string) int {
    // 1. 处理 Hash Tag：{user:123}:profile → user:123
    if start := strings.IndexByte(key, '{'); start >= 0 {
        if end := strings.IndexByte(key[start+1:], '}'); end >= 0 {
            key = key[start+1 : start+1+end]
        }
    }
    
    // 2. CRC16 计算
    crc := CRC16([]byte(key))
    
    // 3. 取模 16384
    return int(crc) % 16384
}
```

**步骤 2：Slot 到 Shard 映射**
- Redis Cluster 使用 **16384 个 Slot**
- 集群创建时，Slot 均匀分配给各个 Shard
- 每个节点维护完整的 **Slot 映射表**

```
Slot 范围映射示例（3 Shard 集群）：
Shard-0 (Master: 10.1.1.1:6379)  → Slots [0-5460]
Shard-1 (Master: 10.1.1.2:6379)  → Slots [5461-10922]
Shard-2 (Master: 10.1.1.3:6379)  → Slots [10923-16383]
```

**步骤 3：请求路由**
```
写请求：
  Key → Slot → Shard Master

读请求（开启 Slave 读）：
  Key → Slot → Shard {Master, Slave-1, Slave-2}
                      ↓
                  根据策略选择
```

### 2.2 Shard 内部架构

**单个 Shard 的组成**：

```
Shard-0 (负责 Slots 0-5460)
  ├─ Master (10.1.1.1:6379)
  │   ├─ 负责写入
  │   ├─ 处理读请求（默认）
  │   └─ 数据持久化（RDB/AOF）
  │
  ├─ Slave-1 (10.1.1.2:6379)
  │   ├─ 从 Master 同步数据
  │   ├─ 可选读请求分担
  │   └─ 故障转移候选
  │
  └─ Slave-2 (10.1.1.3:6379)
      ├─ 从 Master 同步数据
      ├─ 可选读请求分担
      └─ 故障转移候选
```

**Master 职责**：
- 处理所有写请求
- 默认处理读请求
- 向 Slave 异步复制数据
- 参与 Gossip 协议传播集群状态

**Slave 职责**：
- 从 Master 同步数据
- 可选处理读请求（需配置）
- Master 故障时参与选举成为新 Master
- 参与 Gossip 协议传播集群状态

### 2.3 Shard 间通信

**Gossip 协议**：

Redis Cluster 使用 **Gossip 协议**进行节点间通信：

```
节点定期向其他节点发送 PING 消息：
  ↓
内容包括：
  - 自身状态（角色、Slot 范围、健康状态）
  - 已知节点信息
  - 集群配置版本
  ↓
接收节点返回 PONG 消息
  ↓
逐步传播，最终达到一致性
```

**消息类型**：

| 消息类型 | 说明 | 频率 |
|---------|------|------|
| **PING** | 心跳检测 | 每秒向随机节点发送 |
| **PONG** | 响应 PING | 立即响应 |
| **MEET** | 新节点加入 | 加入时一次 |
| **FAIL** | 节点故障通知 | 检测到故障时 |
| **MOVED** | Slot 迁移通知 | Slot 迁移完成后 |

**通信端口**：
- **数据端口**：6379（默认）
- **集群总线端口**：16379（数据端口 + 10000）

---

## 3. Hash Slot 机制

### 3.1 为什么是 16384 个 Slot

**设计考量**：

1. **Gossip 协议开销**
   - 节点间通信需要传输 Slot 位图
   - 16384 个 Slot = 2KB 位图（16384 / 8）
   - 如果是 65536 个 Slot = 8KB 位图，开销过大

2. **集群规模**
   - Redis Cluster 官方推荐最大 1000 个节点
   - 16384 个 Slot / 1000 节点 = 平均每节点 16 Slot
   - 足够细粒度的数据分布

3. **计算效率**
   - 2^14 = 16384，是 2 的幂次
   - 取模运算高效：`CRC16(key) & 0x3FFF`

**对比其他方案**：

| 方案 | Slot 数量 | 位图大小 | 适用场景 |
|------|----------|---------|---------|
| **Codis** | 1024 | 128 字节 | 中小规模集群 |
| **Redis Cluster** | 16384 | 2KB | 大规模集群 |
| **一致性哈希** | 虚拟节点数不固定 | 无位图 | 节点频繁变动 |

### 3.2 Hash Tag 机制

**问题**：如何让多个 Key 路由到同一个 Shard？

**解决方案：Hash Tag**

```
语法：{tag}
示例：
  - user:{123}:profile
  - user:{123}:order
  - user:{123}:cart

只对 {tag} 内的内容计算 Hash：
  Slot = CRC16("123") % 16384
  
所有 user:123 相关的数据都在同一个 Shard
```

**使用场景**：

1. **批量操作**
```redis
# 原子性批量操作（需要在同一个 Shard）
MGET user:{123}:profile user:{123}:order user:{123}:cart

# 事务操作
MULTI
SET user:{123}:profile "..."
SET user:{123}:order "..."
EXEC
```

2. **跨 Key 操作**
```redis
# Set 交集操作（需要在同一个 Shard）
SINTER followers:{user:123} followers:{user:456}
```

**注意事项**：
- ⚠️ 过度使用 Hash Tag 会导致**数据倾斜**
- ⚠️ 热点 Tag 会导致**单 Shard 过载**
- ✅ 合理规划 Tag 设计，避免集中在少数 Shard

### 3.3 Slot 分配策略

**初始分配**（集群创建时）：

```bash
# 假设 3 个 Shard（每个 1 Master + 1 Slave）
redis-cli --cluster create \
  10.1.1.1:6379 10.1.1.2:6379 10.1.1.3:6379 \  # Masters
  10.1.1.4:6379 10.1.1.5:6379 10.1.1.6:6379 \  # Slaves
  --cluster-replicas 1

# Slot 自动均匀分配：
# Shard-0: Slots 0-5460     (5461 个)
# Shard-1: Slots 5461-10922  (5462 个)
# Shard-2: Slots 10923-16383 (5461 个)
```

**动态调整**（扩缩容时）：

```
场景 1：增加 Shard-3
  ↓
从现有 3 个 Shard 各迁移约 1/4 的 Slot 到 Shard-3
  ↓
最终每个 Shard 负责 16384 / 4 = 4096 个 Slot

场景 2：删除 Shard-2
  ↓
将 Shard-2 的 Slot 分配给其他 Shard
  ↓
Shard-0 和 Shard-1 各增加约 2730 个 Slot
```

**手动分配**：

```bash
# 将 Slot 0-1000 分配给节点
redis-cli --cluster addslots 10.1.1.1:6379 0 1 2 ... 1000

# 查看 Slot 分配情况
redis-cli cluster slots
```

---

## 4. Shard 架构设计

### 4.1 部署拓扑

**典型 3 Shard 集群（2 副本）**：

```
[Shard-0]                    [Shard-1]                    [Shard-2]
Master-0 (10.1.1.1:6379)     Master-1 (10.1.2.1:6379)     Master-2 (10.1.3.1:6379)
  ↓ 同步                       ↓ 同步                       ↓ 同步
Slave-0-1 (10.1.1.2:6379)    Slave-1-1 (10.1.2.2:6379)    Slave-2-1 (10.1.3.2:6379)
Slave-0-2 (10.1.1.3:6379)    Slave-1-2 (10.1.2.3:6379)    Slave-2-2 (10.1.3.3:6379)
  ↑                            ↑                            ↑
Slots [0-5460]               Slots [5461-10922]           Slots [10923-16383]
```

**跨 AZ 高可用部署**：

```
[AZ-A]                       [AZ-B]                       [AZ-C]
Master-0 (Slots 0-5460)      Master-1 (Slots 5461-10922)  Master-2 (Slots 10923-16383)
Slave-1-1                    Slave-2-1                    Slave-0-1
Slave-2-2                    Slave-0-2                    Slave-1-2
  ↑                            ↑                            ↑
互为备份，避免单 AZ 故障导致数据丢失
```

### 4.2 Shard 容量规划

**单 Shard 容量建议**：

| 指标 | 建议值 | 说明 |
|------|--------|------|
| **内存** | 10-50GB | 避免过大导致 RDB 持久化慢 |
| **Key 数量** | < 2 亿 | 避免 rehash 时间过长 |
| **QPS** | < 10 万 | 避免单点过载 |
| **网络带宽** | < 1Gbps | 避免网络瓶颈 |

**扩容时机**：

```
内存使用率 > 70%  → 考虑扩容
QPS > 8 万       → 考虑扩容
网络带宽 > 800Mbps → 考虑扩容
Key 数量 > 1.5 亿  → 考虑扩容
```

**计算公式**：

```
总容量 = Shard 数量 × 单 Shard 容量

示例：
  - 需求：200GB 数据
  - 单 Shard 容量：40GB
  - 所需 Shard 数量：200 / 40 = 5 个

考虑增长空间（20%）：
  - 实际 Shard 数量：5 × 1.2 = 6 个
```

### 4.3 Shard 配置优化

**Master 配置**：

```conf
# 内存限制
maxmemory 40gb
maxmemory-policy allkeys-lru

# 持久化
save 900 1
save 300 10
save 60 10000
appendonly yes
appendfsync everysec

# 集群相关
cluster-enabled yes
cluster-config-file nodes.conf
cluster-node-timeout 15000
cluster-replica-validity-factor 10

# 性能优化
tcp-backlog 511
timeout 0
tcp-keepalive 300
```

**Slave 配置**：

```conf
# 继承 Master 配置
# 额外配置读写分离
replica-read-only yes

# 优化同步性能
repl-diskless-sync yes
repl-diskless-sync-delay 5
repl-backlog-size 256mb
```

---

## 5. Slot 迁移机制

### 5.1 迁移流程

**场景：将 Slot 100 从 Shard-A 迁移到 Shard-B**

```
1. 准备阶段
   Shard-B: CLUSTER SETSLOT 100 IMPORTING <Shard-A-ID>
   Shard-A: CLUSTER SETSLOT 100 MIGRATING <Shard-B-ID>
   ↓
2. 迁移数据
   Shard-A: CLUSTER GETKEYSINSLOT 100 10
   获取 10 个 Key：[key1, key2, ..., key10]
   ↓
   Shard-A: MIGRATE <Shard-B-IP> <Port> <key> 0 5000
   逐个迁移 Key 到 Shard-B
   ↓
3. 重复步骤 2，直到 Slot 100 的所有 Key 迁移完成
   ↓
4. 完成阶段
   所有节点: CLUSTER SETSLOT 100 NODE <Shard-B-ID>
   广播 Slot 100 归属变更
```

**迁移期间请求处理**：

```
场景 1：客户端访问 Shard-A（源节点）
  ↓
  Key 已迁移？
    ├─ 否 → 正常处理
    └─ 是 → 返回 ASK 错误
           客户端重定向到 Shard-B

场景 2：客户端访问 Shard-B（目标节点）
  ↓
  收到 ASKING 命令？
    ├─ 是 → 接受请求（临时处理迁移中的 Key）
    └─ 否 → 返回 MOVED 错误
```

### 5.2 MOVED vs ASK 重定向

**MOVED 重定向**（永久）：

```
场景：Slot 100 已完全迁移到 Shard-B
  ↓
客户端访问 Shard-A
  ↓
Shard-A 返回：-MOVED 100 10.1.2.1:6379
  ↓
客户端：
  1. 更新本地 Slot 映射表
  2. 重新发送命令到 Shard-B
```

**ASK 重定向**（临时）：

```
场景：Slot 100 正在迁移，部分 Key 已迁移到 Shard-B
  ↓
客户端访问 Shard-A 的某个已迁移 Key
  ↓
Shard-A 返回：-ASK 100 10.1.2.1:6379
  ↓
客户端：
  1. 发送 ASKING 命令到 Shard-B
  2. 重新发送原命令到 Shard-B
  3. 不更新本地 Slot 映射表（临时重定向）
```

**对比**：

| 特性 | MOVED | ASK |
|------|-------|-----|
| **含义** | Slot 已永久迁移 | Slot 正在迁移中 |
| **客户端行为** | 更新本地映射表 | 不更新映射表 |
| **重定向次数** | 一次（后续直接访问新节点） | 每次都需要 |
| **性能影响** | 较小 | 较大 |

### 5.3 在线扩容实践

**扩容流程**：

```bash
# 1. 添加新 Shard 节点
redis-cli --cluster add-node 10.1.4.1:6379 10.1.1.1:6379

# 2. 添加 Slave 节点
redis-cli --cluster add-node 10.1.4.2:6379 10.1.1.1:6379 \
  --cluster-slave \
  --cluster-master-id <Shard-4-Master-ID>

# 3. 重新分配 Slot（自动）
redis-cli --cluster reshard 10.1.1.1:6379 \
  --cluster-from all \
  --cluster-to <Shard-4-ID> \
  --cluster-slots 4096 \
  --cluster-yes

# 4. 验证
redis-cli --cluster check 10.1.1.1:6379
```

**迁移性能优化**：

```bash
# 调整迁移速度（每批次迁移的 Key 数量）
redis-cli --cluster reshard ... \
  --cluster-pipeline 100 \  # 批量迁移 100 个 Key
  --cluster-timeout 60000    # 超时时间 60 秒
```

**迁移监控**：

```bash
# 实时监控迁移进度
redis-cli --cluster info 10.1.1.1:6379

# 查看 Slot 分布
redis-cli cluster nodes | grep myself
```

---

## 6. 高可用与故障转移

### 6.1 故障检测机制

**主观下线（PFAIL）**：

```
节点 A 向节点 B 发送 PING
  ↓
超时未收到 PONG（默认 15 秒）
  ↓
节点 A 标记节点 B 为 PFAIL（Possible Fail）
```

**客观下线（FAIL）**：

```
节点 A 收到多个节点关于节点 B 的 PFAIL 报告
  ↓
超过半数节点认为 B 下线
  ↓
节点 A 标记节点 B 为 FAIL
  ↓
广播 FAIL 消息到集群
```

**检测时间**：

```
总检测时间 = cluster-node-timeout × 2

默认配置：
  cluster-node-timeout = 15000 (15 秒)
  总检测时间 = 30 秒
```

### 6.2 故障转移流程

**Master 故障转移**：

```
T0: Master-0 故障
  ↓
T0+15s: 部分节点标记 Master-0 为 PFAIL
  ↓
T0+30s: 超过半数节点标记 Master-0 为 FAIL
  ↓
T0+30s: Slave-0-1 和 Slave-0-2 发起选举
  ↓
  选举流程：
    1. Slave 计算自己的优先级
       优先级 = 复制偏移量 + 随机延迟
    2. 向其他 Master 请求投票
    3. 获得多数票的 Slave 晋升为 Master
  ↓
T0+35s: Slave-0-1 当选新 Master
  ↓
T0+35s: 新 Master 广播 PONG 消息
       更新 Slot 映射：Slots [0-5460] → Master-0-1
  ↓
T0+40s: Slave-0-2 切换复制目标到新 Master
  ↓
T0+40s: 故障转移完成
```

**选举规则**：

1. **复制偏移量最大**（数据最新）
2. **优先级最高**（配置 `replica-priority`）
3. **Run ID 最小**（打破平局）

### 6.3 脑裂问题

**问题场景**：

```
网络分区导致集群分裂：
  [分区 A]                    [分区 B]
  Master-0 (无法与多数通信)    Master-1, Master-2
  Slave-0-1, Slave-0-2         Slave-1-1, Slave-2-1
  ↓                            ↓
  Master-0 继续处理写入         Slave-0-1 晋升为新 Master
  ↓                            ↓
  网络恢复后，Master-0 的写入丢失
```

**保护机制**：

```conf
# Master 要求最少 N 个 Slave 在线
cluster-replica-validity-factor 10

# Master 要求最少 N 个 Slave 复制延迟 < X 秒
min-replicas-to-write 1
min-replicas-max-lag 10

# 配置后，Master-0 检测到无法与多数通信时：
#   1. 拒绝新的写入
#   2. 返回错误：CLUSTERDOWN
```

### 6.4 可用性保障

**数据可用性**：

```
场景 1：单个 Master 故障
  影响：负责的 Slot 不可用（约 1/N）
  时间：故障转移时间（30-40 秒）
  数据丢失：可能丢失少量数据（异步复制）

场景 2：单个 Shard 全部故障（Master + 所有 Slave）
  影响：负责的 Slot 完全不可用
  时间：需要人工介入
  数据丢失：该 Shard 的所有数据
```

**配置建议**：

```conf
# 每个 Shard 至少 2 个 Slave
cluster-replicas 2

# 跨 AZ 部署
#   Master 和 Slave 分布在不同 AZ

# 快速故障转移
cluster-node-timeout 5000  # 减少到 5 秒

# 自动故障转移
cluster-require-full-coverage no  # 允许部分 Slot 不可用时继续服务
```

---

## 7. 优点与潜在风险

### 7.1 Shard 的优点

**1. 水平扩展能力**
- ✅ 通过增加 Shard 实现容量线性扩展
- ✅ 每个 Shard 独立扩展，不影响其他 Shard
- ✅ 支持在线扩缩容，无需停机

**2. 高吞吐量**
- ✅ 多个 Master 并行处理写请求
- ✅ Slave 可分担读请求
- ✅ QPS = Shard 数量 × 单 Shard QPS

**3. 故障隔离**
- ✅ 单个 Shard 故障不影响其他 Shard
- ✅ 故障影响范围可控（仅影响 1/N 的数据）
- ✅ 自动故障转移，减少人工介入

**4. 灵活的数据分布**
- ✅ Hash Slot 机制提供细粒度的数据分片
- ✅ Hash Tag 支持多 Key 操作
- ✅ Slot 迁移支持动态负载均衡

**5. 成本优化**
- ✅ 使用多台小规格机器代替单台大规格机器
- ✅ 按需扩容，避免资源浪费
- ✅ 不同 Shard 可使用不同规格机器

### 7.2 潜在风险

**1. 数据倾斜**
- ⚠️ **问题**：某些 Shard 数据量远大于其他 Shard
- ✅ **缓解**：
  - 避免过度使用 Hash Tag
  - 监控 Shard 内存使用，及时调整
  - 使用多个 Hash Tag 分散热点数据

**2. 热点 Key**
- ⚠️ **问题**：某个 Key 访问量过大，导致单 Shard 过载
- ✅ **缓解**：
  - 使用 Proxy 的 Local Cache
  - 业务层缓存热点数据
  - 拆分热点 Key（如 `hot_key_1`, `hot_key_2`）

**3. 跨 Slot 操作限制**
- ⚠️ **问题**：无法原子性地操作多个 Slot 的数据
- ✅ **缓解**：
  - 使用 Hash Tag 确保相关数据在同一 Slot
  - 业务层保证事务性
  - 使用 Lua 脚本（仅支持单 Slot）

**4. 网络开销**
- ⚠️ **问题**：节点间通信（Gossip 协议）占用带宽
- ✅ **缓解**：
  - 控制集群规模（建议 < 1000 节点）
  - 使用高速网络（10Gbps+）
  - 优化 `cluster-node-timeout`

**5. 运维复杂度**
- ⚠️ **问题**：集群管理比单实例复杂
- ✅ **缓解**：
  - 使用 Cache Cloud 平台自动化管理
  - 完善的监控和告警
  - 详细的 SOP 文档

### 7.3 性能对比

**单实例 vs 多 Shard 集群**：

| 指标 | 单实例 (128GB) | 3 Shard 集群 (3×40GB) | 提升 |
|------|---------------|---------------------|------|
| **总容量** | 128GB | 120GB | -6% |
| **写入 QPS** | 10 万 | 30 万 | +200% |
| **读取 QPS** | 10 万 | 60 万（开启从读） | +500% |
| **故障影响** | 100% 不可用 | 33% 不可用 | -67% |
| **扩容方式** | 垂直扩容（换机器） | 水平扩容（加 Shard） | - |

**Shard 数量 vs 性能**：

| Shard 数量 | 总容量 | 写入 QPS | 读取 QPS | Gossip 开销 |
|-----------|--------|---------|---------|------------|
| 3 | 120GB | 30 万 | 60 万 | 低 |
| 10 | 400GB | 100 万 | 200 万 | 中 |
| 50 | 2TB | 500 万 | 1000 万 | 高 |
| 100 | 4TB | 1000 万 | 2000 万 | 很高 |

---

## 8. 使用场景与最佳实践

### 8.1 适用场景

**强烈推荐**：
- ✅ **大数据量**：单实例无法满足（> 100GB）
- ✅ **高吞吐量**：QPS > 10 万
- ✅ **需要水平扩展**：业务快速增长
- ✅ **高可用要求**：无法容忍长时间故障
- ✅ **多租户场景**：不同租户数据隔离

**可选使用**：
- 🟡 **中等数据量**：50-100GB
- 🟡 **中等 QPS**：5-10 万
- 🟡 **未来可能扩展**：预留扩展空间

**不推荐**：
- ❌ **小数据量**：< 10GB（单实例足够）
- ❌ **低 QPS**：< 1 万（单实例足够）
- ❌ **频繁跨 Key 操作**：事务、MGET 等
- ❌ **极致延迟要求**：P99 < 1ms（集群有额外开销）

### 8.2 最佳实践

**1. Shard 数量规划**

```
初始规划：
  - 数据量评估：预计 1 年后的数据量
  - 单 Shard 容量：30-40GB
  - 计算公式：Shard 数量 = 数据量 / 单 Shard 容量 × 1.5（冗余）

示例：
  - 预计 1 年后：500GB
  - 单 Shard 容量：40GB
  - Shard 数量：500 / 40 × 1.5 = 19 个
  - 实际部署：20 个 Shard
```

**2. Hash Tag 设计**

```
✅ 好的 Hash Tag 设计：
  - user:{user_id}:profile
  - user:{user_id}:orders
  - order:{region}:{order_id}
  
原则：
  - Tag 足够分散（避免数据倾斜）
  - 相关数据在同一 Tag（支持批量操作）
  - Tag 数量 >> Shard 数量（便于负载均衡）

❌ 不好的 Hash Tag 设计：
  - user:{region}:*  （region 数量少，数据倾斜）
  - order:*          （所有数据在同一 Shard）
```

**3. 监控告警**

```yaml
# Shard 级别监控
监控指标：
  - 内存使用率：> 80% 告警
  - QPS：> 8 万告警
  - 慢查询：> 100 条/小时告警
  - Slave 延迟：> 5 秒告警
  - Key 数量：> 1.5 亿告警

# 集群级别监控
监控指标：
  - Shard 不可用数量：> 0 告警
  - Slot 迁移状态：监控迁移进度
  - 节点状态：FAIL 状态告警
  - Gossip 延迟：> 1 秒告警
```

**4. 容量规划**

```python
# Python 示例：容量评估
def estimate_shards(data_size_gb, qps, max_shard_size_gb=40, max_shard_qps=80000):
    """
    根据数据量和 QPS 评估所需 Shard 数量
    """
    # 按数据量计算
    shards_by_size = data_size_gb / max_shard_size_gb
    
    # 按 QPS 计算
    shards_by_qps = qps / max_shard_qps
    
    # 取最大值并向上取整
    required_shards = max(shards_by_size, shards_by_qps)
    
    # 增加 50% 冗余
    return int(required_shards * 1.5)

# 示例
print(estimate_shards(200, 500000))  # 输出：12
```

**5. 故障演练**

```bash
# 定期进行故障演练
场景 1：单 Master 故障
  1. 模拟 Master 宕机
  2. 观察故障转移时间
  3. 验证数据一致性
  4. 验证业务影响范围

场景 2：网络分区
  1. 模拟网络隔离
  2. 观察脑裂保护机制
  3. 验证故障恢复流程

场景 3：在线扩容
  1. 添加新 Shard
  2. 迁移 Slot
  3. 验证迁移期间性能影响
  4. 验证数据完整性
```

---

## 9. 故障排查指南

### 9.1 常见问题

**问题 1：数据倾斜**

**现象**：
```bash
# 某个 Shard 内存使用率远高于其他 Shard
redis-cli --cluster check 10.1.1.1:6379

[OK] All nodes agree about slots configuration.
Shard-0: 25GB (memory) 5461 slots
Shard-1: 45GB (memory) 5462 slots  ← 数据倾斜
Shard-2: 20GB (memory) 5461 slots
```

**排查**：
```bash
# 1. 查看 Slot 分布
redis-cli cluster nodes

# 2. 分析 Key 分布
redis-cli --cluster call 10.1.1.1:6379 dbsize

# 3. 查找大 Key
redis-cli --bigkeys -i 0.1
```

**解决**：
```bash
# 方案 1：重新平衡 Slot
redis-cli --cluster rebalance 10.1.1.1:6379

# 方案 2：拆分热点 Key
# 将 hot_key 拆分为 hot_key_1, hot_key_2, ...

# 方案 3：迁移部分 Slot 到新 Shard
redis-cli --cluster reshard 10.1.1.1:6379
```

**问题 2：Slot 迁移卡住**

**现象**：
```bash
# 迁移进度长时间不变
redis-cli cluster nodes | grep importing
```

**排查**：
```bash
# 1. 查看迁移状态
redis-cli cluster nodes

# 2. 查看源节点 Key 数量
redis-cli cluster countkeysinslot <slot>

# 3. 查看网络连接
netstat -an | grep 6379
```

**解决**：
```bash
# 方案 1：手动继续迁移
redis-cli cluster getkeysinslot <slot> 100 | xargs -I {} \
  redis-cli -h <source> migrate <target> <port> {} 0 5000

# 方案 2：取消迁移
redis-cli cluster setslot <slot> stable

# 方案 3：增加迁移并发
redis-cli --cluster reshard ... --cluster-pipeline 200
```

**问题 3：频繁 MOVED 错误**

**现象**：
```bash
# 客户端日志大量 MOVED 错误
ERROR: MOVED 5000 10.1.2.1:6379
ERROR: MOVED 5001 10.1.2.1:6379
...
```

**排查**：
```bash
# 1. 检查集群状态
redis-cli cluster info

# 2. 检查 Slot 分配
redis-cli cluster slots

# 3. 检查客户端缓存
# 确认客户端是否更新了 Slot 映射表
```

**解决**：
```bash
# 方案 1：等待 Slot 迁移完成
# 迁移期间会有大量 MOVED 错误，属于正常现象

# 方案 2：强制客户端刷新映射表
# 不同客户端方式不同，如 redis-py：
connection.read_response()  # 触发刷新

# 方案 3：检查是否有节点故障
redis-cli cluster nodes | grep fail
```

### 9.2 诊断命令

**集群健康检查**：

```bash
# 全面检查集群状态
redis-cli --cluster check 10.1.1.1:6379

# 查看集群信息
redis-cli cluster info

# 查看节点信息
redis-cli cluster nodes

# 查看 Slot 分配
redis-cli cluster slots
```

**Shard 级别诊断**：

```bash
# 查看 Shard 内存使用
redis-cli info memory | grep used_memory_human

# 查看 Shard QPS
redis-cli info stats | grep instantaneous_ops_per_sec

# 查看 Shard Key 数量
redis-cli dbsize

# 查看慢查询
redis-cli slowlog get 10
```

**Slot 级别诊断**：

```bash
# 查看 Slot 的 Key 数量
redis-cli cluster countkeysinslot <slot>

# 查看 Slot 的 Key 列表
redis-cli cluster getkeysinslot <slot> 10

# 查看 Key 属于哪个 Slot
redis-cli cluster keyslot <key>
```

**迁移状态诊断**：

```bash
# 查看正在迁移的 Slot
redis-cli cluster nodes | grep migrating

# 查看正在导入的 Slot
redis-cli cluster nodes | grep importing

# 查看迁移进度
redis-cli cluster countkeysinslot <slot>
```

### 9.3 性能调优

**1. Shard 级别调优**

```conf
# 优化 RDB 持久化
save 3600 1       # 减少 RDB 频率
rdbcompression no # 关闭压缩，节省 CPU

# 优化 AOF 持久化
appendfsync everysec        # 每秒同步一次
no-appendfsync-on-rewrite yes # 重写时不同步

# 优化内存
maxmemory-policy allkeys-lru # LRU 淘汰策略

# 优化网络
tcp-backlog 511
tcp-keepalive 300
```

**2. 集群级别调优**

```conf
# 优化 Gossip 协议
cluster-node-timeout 5000   # 减少故障检测时间
cluster-replica-validity-factor 5 # 减少选举延迟

# 优化客户端
timeout 300                 # 客户端超时时间
maxclients 10000            # 最大客户端连接数
```

**3. 业务层调优**

```python
# 使用连接池
from redis.cluster import RedisCluster

rc = RedisCluster(
    startup_nodes=[{"host": "10.1.1.1", "port": "6379"}],
    decode_responses=True,
    max_connections=100,      # 连接池大小
    socket_timeout=3,         # Socket 超时
    socket_connect_timeout=3, # 连接超时
)

# 批量操作使用 Pipeline
pipe = rc.pipeline()
for i in range(100):
    pipe.set(f"key_{i}", f"value_{i}")
pipe.execute()

# 使用 Hash Tag 实现批量操作
keys = [f"user:{{123}}:profile", f"user:{{123}}:order"]
rc.mget(keys)  # 同一个 Slot，可以使用 MGET
```

---

## 总结

### Shard 核心要点

1. **数据分片基础**
   - 16384 个 Hash Slot
   - CRC16(Key) % 16384
   - Slot → Shard 映射

2. **架构设计**
   - Shard = Master + Slave(s)
   - 无中心化，Gossip 协议
   - 水平扩展，动态迁移

3. **高可用保障**
   - 自动故障检测
   - 故障转移（30-40 秒）
   - 脑裂保护机制

4. **最佳实践**
   - 合理规划 Shard 数量
   - 使用 Hash Tag 避免跨 Slot 操作
   - 监控 + 告警 + 故障演练
   - 定期容量评估

5. **性能优化**
   - 避免数据倾斜
   - 控制单 Shard 规模
   - 优化配置参数
   - 业务层缓存

---

**文档版本**：v1.0  
**最后更新**：2025-11-13  
**适用范围**：Shopee Cache Cloud ElasticRedis (Redis Cluster)






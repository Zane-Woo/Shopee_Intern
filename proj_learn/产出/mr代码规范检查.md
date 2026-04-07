# AI Code Review 通用规范文档 (mr.md)



## AI 审查前置要求（必须遵守）

### 🔴 强制要求（所有条目必须完成）

在开始代码审查前，AI **必须**按顺序完成以下步骤：

#### 1. 获取 MR 信息（使用 GitLab MCP）

- ✅ **必须使用 GitLab MCP 获取 MR 完整元数据**（标题、描述、作者、分支、创建时间）
- ✅ **必须获取所有变更文件的完整列表**（包括文件路径、变更类型）
- ✅ **必须获取每个文件的 diff 详情**（新增行、删除行、变更内容）
- ✅ **必须统计代码变更量**（总新增行数、总删除行数、净变更）

#### 2. 理解代码上下文

- ✅ **必须完整阅读所有变更文件**（不得仅读取 diff 部分）
- ✅ **必须理解每个变更函数的完整逻辑**（从函数签名到返回语句）
- ✅ **必须阅读变更文件的 import 依赖**（识别使用的外部包和内部模块）
- ✅ **必须理解变更前后的差异**（对比原有逻辑和新增逻辑）

#### 3. 分析上下游依赖关系

- ✅ **务必使用 codebase_search 或 grep 搜索所有调用方**（识别哪些代码调用了变更的函数）
- ✅ **务必识别变更函数调用的所有下游依赖**（数据库、RPC、缓存等）
- ✅ **务必评估变更对整个调用链的影响**（是否会影响上游业务逻辑）
- ✅ **务必检查是否存在循环依赖风险**

#### 4. 理解业务上下文

- ✅ **必须阅读相关的配置文件**（config.yaml、常量定义文件等）
- ✅ **必须理解变更涉及的业务流程**（DR 恢复、缓存同步、集群管理等）
- ✅ **必须识别潜在的边界条件**（空值、超时、并发场景等）
- ✅ **必须考虑异常场景**（网络故障、数据库异常、第三方服务不可用等）

#### 5. 验证影响范围

- ✅ **必须使用 grep 搜索被修改/删除的函数的所有引用**
- ✅ **必须使用 grep 搜索被修改/删除的常量/变量的所有引用**
- ✅ **必须确认是否有遗漏的相关修改**（如修改了函数签名但未更新调用方）
- ✅ **必须检查测试用例是否需要同步更新**（新增功能是否有测试、修改逻辑是否更新了测试）

#### 6. 分类整理变更内容

- ✅ **必须将变更分类**（新增功能、逻辑修改、重构优化、删除代码）
- ✅ **必须记录每个变更的具体位置**（文件名和精确行号范围）
- ✅ **必须识别配置变更**（新增/修改/删除的配置项、常量等）
- ✅ **必须总结每个变更的业务目的**

### ⚠️ 审查终止条件

如果未完成上述前置要求，**不得输出审查报告**，必须立即终止并明确说明原因：

```markdown
⛔ **审查终止**：未满足前置条件

#### 缺失项检查
- [ ] **GitLab MCP 不可用**：无法获取 MR 元数据和 diff 信息
- [ ] **代码仓库访问受限**：无法读取变更文件的完整内容
- [ ] **上下游依赖不明确**：搜索工具无法正常工作，无法定位调用方
- [ ] **关键上下文缺失**：变更涉及的核心模块代码无法访问
- [ ] **MR 描述不完整**：缺少背景、动机、影响范围等必要信息

#### 需要的操作
请完成以下操作后重新发起审查：
1. 确保 GitLab MCP 配置正确且有访问权限
2. 确保代码仓库克隆完整（包括 .git 目录）
3. 确保 MR 描述包含必要的背景信息
4. 提供相关模块的架构文档或设计文档（如有）

⚠️ 在未满足前置条件的情况下进行审查，可能导致遗漏关键问题，造成生产事故。
```

### 📝 审查流程建议

**推荐审查流程**（按顺序执行）：

1. 使用 GitLab MCP 获取 MR 信息 → 生成变更统计
2. 逐个阅读变更文件 → 理解变更逻辑
3. 使用 grep/codebase_search → 分析影响范围
4. 对照规范文档 → 检查问题并分类
5. 生成结构化报告 → 输出审查结果

## 



## 1️⃣ 基本信息
- **目标**：为所有 Merge Request 提供统一的自动化审查标准。
- **范围**：适用于 Shopee Cache / Control-plane / Proxy 等 Go 项目。
- **审查维度**：
  1. 逻辑正确性（由 cursor commands 负责）
  2. 通用规范一致性（由本文件指导 AI 进行自动检测）



---

## 2️⃣ 通用工程规范检查项

### ✅ 命名规范（🟠 P1）
- 变量命名应语义清晰、避免无意义缩写（如 `cfg`、`tmp`、`val`）。
- **常量使用驼峰命名**（Go 规范）：`MaxRetryCount`、`DefaultTimeout`。
- 函数命名应体现行为（如 `GetClusterStatus()` 而非 `DoCluster()`）。
- 接口命名以 `-er` 结尾（如 `Reader`、`Writer`、`ClusterManager`）。
- 包名使用小写单词，不使用下划线或驼峰（`metricpush` 而非 `metric_push`）。

❌ **反例**：
```go
const MAX_RETRY = 3  // 错误：非 Go 规范
var tmp string       // 错误：无意义命名
func do() error      // 错误：不清晰的行为
```

✅ **正例**：
```go
const MaxRetryCount = 3
var clusterStatus string
func GetClusterStatus() error
```

### ✅ 结构与可读性（🟡 P2）
- 单个函数逻辑应该尽量不超过 50 行（不含注释和空行）。
- 禁止深层嵌套超过 3 层（if / for / switch），建议 early return。
- 每个逻辑分支必须有注释说明业务意图。
- 重复代码超过 3 处应抽取为公共函数。

❌ **反例**（深层嵌套）：
```go
if condition1 {
    if condition2 {
        if condition3 {
            if condition4 {  // 4 层嵌套
                // 业务逻辑
            }
        }
    }
}
```

✅ **正例**（early return）：
```go
if !condition1 {
    return ErrInvalidCondition
}
if !condition2 {
    return ErrInvalidCondition
}
// 主逻辑
```

### ✅ 错误处理（🔴 P0）
- **错误必须被处理或显式忽略**（`_ = xxx()` 要有注释说明原因）。
- 统一使用项目中定义的错误包装方法（如 `WrapError(err, context)`）。
- 日志中必须打印错误上下文（cluster_id, request_id 等关键字段）。
- error 应作为函数最后一个返回值。
- 不要使用 panic 处理业务错误，仅在程序无法继续运行时使用。

❌ **反例**：
```go
result, _ := fetchData()  // 忽略错误且无注释
return errors.New("failed")  // 缺少上下文
```

✅ **正例**：
```go
result, err := fetchData()
if err != nil {
    return nil, WrapError(err, "failed to fetch data",
        "cluster_id", clusterID,
        "request_id", requestID)
}

// 显式忽略错误（有明确原因）
_ = conn.Close()  // 已经完成操作，关闭失败可忽略
```

### ✅ 日志与监控（🟠 P1）
- 日志级别应合理使用（DEBUG / INFO / WARN / ERROR）。
- **日志中不应暴露敏感数据**（token、密码、密钥等）。
- 所有核心操作（写操作、状态变更）需有 INFO 日志。
- 日志应包含关键上下文字段（cluster_id、request_id、user_id 等）。
- 避免在循环中打印 INFO 日志（改用 DEBUG 或批量汇总）。

❌ **反例**：
```go
log.Info("operation failed")  // 缺少上下文
log.Info("token: %s", userToken)  // 暴露敏感数据
```

✅ **正例**：
```go
log.Infof("cluster status changed",
    "cluster_id", clusterID,
    "old_status", oldStatus,
    "new_status", newStatus,
    "request_id", requestID)
```

### ✅ 并发与资源使用（🔴 P0）
- **禁止在循环中频繁创建 goroutine**，应使用 worker pool 模式。
- **使用 WaitGroup 或 Context 控制并发生命周期**，避免 goroutine 泄露。
- 注意锁粒度，**不得在锁内执行阻塞 IO 操作**。
- defer 不应在循环中使用（会导致资源延迟释放）。
- channel 操作应考虑阻塞风险，使用 select + default 或带缓冲 channel。

❌ **反例**：
```go
for _, item := range items {
    go processItem(item)  // 无控制的 goroutine 创建
}
// 没有等待，可能导致 goroutine 泄露
```

✅ **正例**：
```go
var wg sync.WaitGroup
sem := make(chan struct{}, 10)  // 限制并发数

for _, item := range items {
    wg.Add(1)
    sem <- struct{}{}
    go func(it Item) {
        defer wg.Done()
        defer func() { <-sem }()
        processItem(it)
    }(item)
}
wg.Wait()
```

### ✅ 配置与依赖（🟠 P1）
- **禁止硬编码**（Magic Number 应定义为常量）。
- 外部依赖应通过依赖注入传入（构造函数参数或接口）。
- 初始化时必须有默认配置防止 panic。
- 配置项应有注释说明含义、单位和默认值。

❌ **反例**：
```go
if retryCount > 3 {  // Magic Number
    return err
}
time.Sleep(5 * time.Second)  // 硬编码
```

✅ **正例**：
```go
const (
    MaxRetryCount = 3
    DefaultRetryInterval = 5 * time.Second
)

if retryCount > MaxRetryCount {
    return err
}
```

---

## 3️⃣ 安全与稳定性规范

### ✅ 安全（🔴 P0）
- **禁止打印或传递敏感参数**（token、密码、密钥等）。
- **外部输入必须做校验**（防止 SQL 注入 / panic）。
- 所有 HTTP / RPC 响应都需显式检查状态码。
- 使用参数化查询（防止 SQL 注入）。
- 敏感操作需进行权限校验。

❌ **反例**：
```go
query := fmt.Sprintf("SELECT * FROM users WHERE id = %s", userID)  // SQL 注入风险
log.Infof("auth token: %s", token)  // 泄露敏感信息
```

✅ **正例**：
```go
query := "SELECT * FROM users WHERE id = ?"
rows, err := db.Query(query, userID)

// 日志脱敏
log.Infof("auth token: %s", maskToken(token))
```

### ✅ 稳定性（🔴 P0）
- **所有重试逻辑必须有上限**（防止无限重试）。
- **超时控制必须显式声明**（使用 `context.WithTimeout`）。
- Panic 必须被 recover 包裹在高层逻辑（http handler、goroutine 入口）。
- 所有外部调用必须有熔断/降级机制。

❌ **反例**：
```go
for {
    if err := retry(); err == nil {  // 无限重试
        break
    }
}
resp, _ := http.Get(url)  // 无超时控制
```

✅ **正例**：
```go
ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
defer cancel()

for i := 0; i < MaxRetryCount; i++ {
    if err := retryWithContext(ctx); err == nil {
        break
    }
    time.Sleep(RetryInterval)
}
```

---

## 4️⃣ 测试与可维护性

### ✅ 单元测试要求（🟠 P1）
- **新增公共逻辑函数需附带测试用例**。
- mock 依赖服务，不直接调用真实接口（使用 gomock 或接口抽象）。
- 测试覆盖率不低于 60%（核心逻辑应达 80%）。
- 测试用例应覆盖正常、异常、边界场景。
- 测试函数命名格式：`TestFunctionName_Scenario`。

```go
// 示例
func TestGetClusterStatus_Success(t *testing.T) { ... }
func TestGetClusterStatus_ClusterNotFound(t *testing.T) { ... }
func TestGetClusterStatus_NetworkError(t *testing.T) { ... }
```

### ✅ 注释与文档（🟡 P2）
- **公共函数/方法必须有文档注释**（以函数名开头）。
- 复杂函数需描述输入/输出/副作用/时间复杂度。
- 公共结构体需注明用途和生命周期。
- **TODO/FIXME/HACK 注释必须附带责任人和日期**。
- **不得存在被注释掉的废弃代码**（应直接删除）。

❌ **反例**：
```go
// 这个函数用来处理集群状态  // 描述不清晰
func handle() {}

// TODO: 优化性能  // 缺少责任人和时间
```

✅ **正例**：
```go
// GetClusterStatus 获取指定集群的运行状态
// 参数:
//   - clusterID: 集群唯一标识
//   - ctx: 超时控制上下文
// 返回:
//   - ClusterStatus: 集群状态对象
//   - error: 查询失败时返回错误
// 时间复杂度: O(1)
func GetClusterStatus(ctx context.Context, clusterID string) (*ClusterStatus, error) {
    // TODO(@zhenyu.wu, 2025-11-10): 增加缓存机制优化性能
}
```

### ✅ 代码质量（🟡 P2）
- 重复代码超过 3 处应抽取为公共函数。
- 相似逻辑应使用策略模式/模板方法统一。
- 删除代码需在 MR 描述中说明影响范围与回退策略。

---

## 5️⃣ 性能与数据库规范

### ✅ 性能优化（🟡 P2）
- **避免在循环中进行字符串拼接**（使用 `strings.Builder`）。
- **避免不必要的内存分配**（slice 预分配容量）。
- 注意大对象的值拷贝（使用指针传递）。
- 避免在热路径中使用反射。
- 合理使用 sync.Pool 复用对象。

❌ **反例**：
```go
var result string
for _, s := range items {
    result += s  // 每次分配新内存
}

data := make([]int, 0)  // 未预分配
for i := 0; i < 10000; i++ {
    data = append(data, i)
}
```

✅ **正例**：
```go
var builder strings.Builder
for _, s := range items {
    builder.WriteString(s)
}
result := builder.String()

data := make([]int, 0, 10000)  // 预分配容量
for i := 0; i < 10000; i++ {
    data = append(data, i)
}
```

### ✅ 数据库操作（🔴 P0）
- **必须使用参数化查询**（防止 SQL 注入）。
- **事务操作必须有 defer rollback 保护**。
- 批量操作应分批处理（单批不超过 1000 条）。
- 大查询必须有分页或游标机制。
- 索引字段变更需评估性能影响。
- 避免在循环中执行数据库查询（使用 IN 或 JOIN）。

❌ **反例**：
```go
tx, _ := db.Begin()
_, err := tx.Exec(query)
if err != nil {
    tx.Rollback()  // 如果 panic 会导致事务未回滚
    return err
}
tx.Commit()
```

✅ **正例**：
```go
tx, err := db.BeginTx(ctx, nil)
if err != nil {
    return err
}
defer tx.Rollback()  // 确保异常时回滚

if _, err := tx.Exec(query, args...); err != nil {
    return WrapError(err, "failed to execute query")
}

return tx.Commit()
```

---

## 6️⃣ Go 语言特定规范

### ✅ Go 惯用法（🟠 P1）
- **error 作为最后返回值**。
- **接口定义在使用方包中**（小接口，大组合）。
- **使用 context 传递请求上下文和超时控制**。
- defer 不应在循环中使用（资源延迟释放）。
- 变量声明优先使用短声明 `:=`（函数内）。
- 空结构体用 `struct{}` 表示（零内存占用）。

❌ **反例**：
```go
func GetData(clusterID string) (error, *Data) {  // error 不是最后返回值
    return nil, data
}

for _, f := range files {
    defer f.Close()  // 所有文件延迟到函数结束才关闭
}
```

✅ **正例**：
```go
func GetData(clusterID string) (*Data, error) {
    return data, nil
}

for _, f := range files {
    f.Close()  // 立即关闭
}
// 或者
func processFiles() error {
    for _, fileName := range fileNames {
        if err := processFile(fileName); err != nil {
            return err
        }
    }
    return nil
}
func processFile(name string) error {
    f, err := os.Open(name)
    if err != nil {
        return err
    }
    defer f.Close()  // 在独立函数中使用 defer
    // 处理文件
    return nil
}
```

### ✅ 接口设计（🟡 P2）
- 接口应尽量小（单一职责，1-3 个方法）。
- 接口命名以 `-er` 结尾。
- 使用空接口 `interface{}` 时应有充分理由。
- 优先使用类型断言而非反射。

```go
// 好的接口设计
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Closer interface {
    Close() error
}

// 组合小接口
type ReadCloser interface {
    Reader
    Closer
}
```

---

## 7️⃣ MR 描述要求
- MR 标题遵循格式：`<type>: <module>/<feature> - <description>`
  - 示例：`feat: proxy/cache - add DR recover logic`
- MR 描述需包含：
  - 背景与动机
  - 改动点
  - 风险评估
  - 测试验证方式
  - 回滚方案

---

## 8️⃣ 自动化检查工具配置

### ✅ 可自动检查项（Linter）
- **命名规范**：`golangci-lint` (revive, stylecheck)
- **圈复杂度**：`gocyclo` (建议 < 15)
- **代码重复**：`dupl`
- **安全扫描**：`gosec`
- **测试覆盖率**：`go test -cover`
- **静态分析**：`staticcheck`, `go vet`

### ⚠️ 需人工审查项
- 业务逻辑合理性
- 架构设计合理性
- 错误处理完整性（上下文信息）
- 日志上下文完整性
- 并发安全性评估
- 性能影响评估

---

## 9️⃣ AI 输出模板（用于自动生成审查报告）

AI 输出报告应按以下格式：

```markdown
## 🤖 AI Pre-Review Report

### 📊 代码变更统计
**MR 标题**：{{mr_title}}  
**作者**：{{author}}  
**分支**：{{source_branch}} → {{target_branch}}  
**变更时间**：{{created_at}}

#### 变更文件清单（共 {{total_files}} 个文件）
| 文件路径 | 变更类型 | 新增行 | 删除行 | 净变更 |
|---------|---------|--------|--------|--------|
| `api/cluster/service/dr_recover.go` | 修改 | +156 | -23 | +133 |
| `api/cluster/service/dr_recover_test.go` | 新增 | +89 | 0 | +89 |
| `pkg/common/errors.go` | 修改 | +12 | -5 | +7 |
| **总计** | - | **+257** | **-28** | **+229** |

#### 变更内容摘要
1. **新增功能**（3 处）
   - `api/cluster/service/dr_recover.go:45-89`：新增 DR 恢复逻辑
   - `api/cluster/service/dr_recover.go:120-156`：新增状态同步机制
   - `pkg/common/errors.go:67-78`：新增错误类型 `ErrDRRecoverFailed`

2. **逻辑修改**（2 处）
   - `api/cluster/service/dr_recover.go:23-35`：修改重试逻辑（3次→5次）
   - `api/cluster/service/cluster.go:156-160`：修改集群状态判断条件

3. **重构/优化**（1 处）
   - `api/cluster/service/dr_recover.go:200-230`：重构错误处理逻辑

4. **删除代码**（1 处）
   - `api/cluster/service/old_recover.go`：删除废弃的恢复逻辑（整个文件）

#### 影响范围分析
**上游调用方**（可能受影响）：
- `api/cron/cron.go:78` - 定时任务触发
- `api/handlers/cluster_handler.go:234` - HTTP 接口调用

**下游依赖**（本次变更调用）：
- `pkg/rpc/cluster_client.go` - 集群 RPC 客户端
- `pkg/db/cluster_dao.go` - 数据库操作
- `pkg/common/errors.go` - 错误处理

**配置变更**：
- 无配置文件变更
- 新增常量 3 个（`MaxDRRetryCount`, `DRTimeout`, `DRRetryInterval`）

---

### ✅ 通过项
- [x] 命名规范良好
- [x] 日志覆盖完整
- [x] 错误处理完整
- [x] 并发安全
- [x] 单元测试已添加

### ⚠️ 建议优化（🟡 P2）
1. **代码结构**：函数 `handleDRRecover()` 内嵌层级过深（4 层 if），建议使用 early return 拆分（`dr_recover.go:145-180`）。
2. **性能优化**：建议 `clusterIDs` slice 预分配容量，当前在循环中频繁扩容（`dr_recover.go:78`）。
3. **日志完善**：状态变更缺少 INFO 日志记录（`dr_recover.go:234`）。
4. **测试覆盖**：边界场景测试不完整，建议补充超时场景测试用例（`dr_recover_test.go`）。

### 🔴 严重问题（P0 阻塞）
1. **缺少超时控制**：
   - 位置：`dr_recover.go:120-125`
   - 问题：调用 `clusterClient.SyncStatus()` 未传入带超时的 context
   - 风险：外部 RPC 调用可能无限阻塞，导致 goroutine 堆积
   - 修复建议：
   ```go
   ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
   defer cancel()
  err := clusterClient.SyncStatus(ctx, clusterID)
  
2. **goroutine 泄露风险**：
   - 位置：`dr_recover.go:156-170`
   - 问题：for 循环中创建大量 goroutine 且未使用 WaitGroup 等待
   - 风险：函数可能在 goroutine 执行完成前返回，导致资源泄露
   - 修复建议：使用 WaitGroup + 并发控制（参考文档 2️⃣ 章节示例）

### 🟠 重要问题（P1 需修复）

1. **错误处理缺少上下文**：
   - 位置：`dr_recover.go:45`, `dr_recover.go:89`
   - 问题：直接返回底层错误，缺少 `WrapError` 包装
   - 修复：添加 cluster_id、request_id 等上下文字段

2. **Magic Number**：
   - 位置：`dr_recover.go:102`
   - 问题：重试间隔硬编码为 `5 * time.Second`
   - 修复：定义为常量 `DRRetryInterval`（已在变更中新增，但未使用）```

---

### 📋 审查总结

#### 问题统计

- 🔴 P0 阻塞性问题：**2 个**（必须修复）
- 🟠 P1 重要问题：**2 个**（强烈建议修复）
- 🟡 P2 优化建议：**4 个**（可后续优化）

#### 审查结论

⚠️ **不建议直接合并**

**阻塞原因**：

1. 存在 goroutine 泄露风险（P0）
2. 缺少外部调用超时控制（P0）

**建议操作**：

1. 修复所有 P0 问题后重新提交审查
2. P1 问题建议在本次 MR 中修复
3. P2 问题可创建后续优化 issue

#### 影响评估

- **稳定性风险**：⚠️ 中等（goroutine 泄露可能导致内存泄漏）
- **安全风险**：✅ 低（无明显安全漏洞）
- **性能影响**：✅ 低（变更不涉及热路径）
- **向后兼容性**：✅ 兼容（仅新增功能，未修改现有接口）

---

**生成时间**：{{timestamp}}  
**MR ID**：{{mr_id}}  
**MR URL**：{{mr_url}}  
**审查人**：AI Assistant  
**AI 审查依据**：mr.md（v2.1）  

**优先级说明**：

- 🔴 P0（阻塞）：必须修复才能合并
- 🟠 P1（重要）：强烈建议修复
- 🟡 P2（建议）：可以后续优化

**审查工具链**：

- GitLab MCP：获取 MR 信息和 diff
- codebase_search：语义搜索上下游依赖
- grep：精确搜索函数/变量引用
- read_file：读取完整代码上下文
  
```

---

## 📌 使用说明

### 适用场景
- ✅ Go 语言项目的 Merge Request 代码审查
- ✅ 自动化 CI/CD 流程中的代码质量检查
- ✅ 开发人员提交前的自查规范

### 如何使用本文档

#### 开发人员自查
1. 提交 MR 前，对照「快速检查清单」进行自查
2. 参考各章节规范，确保代码符合团队标准
3. 运行 `golangci-lint` 进行自动化检查

#### AI 辅助审查
1. 将本文档作为 AI 审查的 prompt 指导
2. AI 必须遵循「第 9 章：审查前置要求」
3. AI 按照「第 10 章：输出模板」生成结构化报告

#### 人工 Code Review
1. 使用 AI 生成的报告作为审查起点
2. 重点关注业务逻辑正确性和架构合理性
3. 补充 AI 无法识别的深层次问题

---

**文档维护者**：@zhenyu.wu  
**当前版本**：v2.1  
**最后更新**：2025-11-07  
**反馈与建议**：欢迎通过 MR 提出改进建议  
**文档地址**：`proj_learn/产出/mr代码规范检查.md`
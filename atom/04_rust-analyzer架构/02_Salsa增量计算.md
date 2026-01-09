# Salsa 增量计算

> rust-analyzer 源码学习 - rust-analyzer 架构知识点 #02

---

## 1. 【30字核心】

**Salsa 是 rust-analyzer 的增量计算引擎，通过查询记忆化和依赖追踪实现仅重算变化部分。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题

### Salsa 增量计算的第一性原理 🎯

#### 1. 最基础的定义

**Salsa = 智能缓存 + 依赖追踪 + 按需重算**

仅此而已！Salsa 的本质就是一个知道"什么时候该重新计算、什么时候用缓存"的系统。

```
┌─────────────────────────────────────────────────────────────┐
│                      Salsa 核心机制                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Input 查询 (外部输入)          Derived 查询 (计算结果)     │
│   ┌─────────────┐               ┌─────────────────────┐    │
│   │ file_text() │──────────────▶│      parse()        │    │
│   └─────────────┘    依赖        └──────────┬──────────┘    │
│                                             │ 依赖          │
│                                  ┌──────────▼──────────┐    │
│                                  │    type_check()     │    │
│                                  └─────────────────────┘    │
│                                                             │
│   ┌─────────────────────────────────────────────────────┐  │
│   │  Memo (缓存): 存储每个查询的结果 + 依赖列表          │  │
│   │  Revision (版本): 追踪输入变化的版本号              │  │
│   └─────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

#### 2. 为什么需要 Salsa？

**核心问题：IDE 需要快速响应，但不能每次都从头计算。**

想象一个场景：
```rust
// 项目有 1000 个文件
// 用户修改了其中 1 个文件的 1 行代码
// IDE 需要更新类型检查结果

// 传统做法：全量重算 ❌
for file in all_files {
    parse(file);           // 1000 次解析
    type_check(file);      // 1000 次类型检查
}
// 太慢！用户等不了

// Salsa 做法：增量更新 ✓
// 1. 只有被修改的文件需要重新解析
// 2. 只有依赖变化的查询需要重新计算
// 3. 其他 999 个文件的结果直接复用
```

**Salsa 的解决方案：**
```rust
// 定义查询
#[salsa::query_group(MyDatabaseStorage)]
trait MyDatabase {
    #[salsa::input]
    fn file_text(&self, file: FileId) -> String;

    fn parse(&self, file: FileId) -> ParseResult;
    fn type_check(&self, file: FileId) -> TypeCheckResult;
}

// 实现查询
fn parse(db: &dyn MyDatabase, file: FileId) -> ParseResult {
    let text = db.file_text(file);  // 记录依赖！
    parser::parse(&text)
}

fn type_check(db: &dyn MyDatabase, file: FileId) -> TypeCheckResult {
    let ast = db.parse(file);  // 记录依赖！
    checker::check(&ast)
}

// 使用：Salsa 自动处理缓存和增量更新
let result = db.type_check(file_id);  // 首次计算
let result = db.type_check(file_id);  // 缓存命中！

db.set_file_text(file_id, new_content);  // 输入变化
let result = db.type_check(file_id);  // 自动重算受影响的部分
```

#### 3. Salsa 的三层价值

##### 价值1：记忆化 - 相同输入返回缓存结果
```
Query: parse(file_1)

第一次调用:
  file_1 → [执行 parse] → 结果 A
  存入 Memo: { file_1: 结果 A }

第二次调用:
  file_1 → [查 Memo] → 命中！返回 结果 A
  不执行 parse，直接返回
```

##### 价值2：依赖追踪 - 自动记录查询间依赖
```
执行 type_check(file_1):
  ├── 调用 parse(file_1)      → 记录依赖
  │   └── 调用 file_text(file_1) → 记录依赖
  └── 完成

依赖图:
  type_check(file_1)
       ↓
  parse(file_1)
       ↓
  file_text(file_1)  [Input]
```

##### 价值3：增量失效 - 输入变化只失效受影响的查询
```
修改 file_text(file_1):

  file_text(file_1) ─→ 变化！
       ↓
  parse(file_1) ─────→ 失效！需要重算
       ↓
  type_check(file_1) ─→ 失效！需要重算

  file_text(file_2) ─→ 没变
       ↓
  parse(file_2) ─────→ 仍然有效 ✓
       ↓
  type_check(file_2) ─→ 仍然有效 ✓
```

#### 4. 从第一性原理推导 Salsa 设计

**推理链：**
```
1. IDE 需要快速响应（<100ms）
   ↓
2. 不能每次都重新计算所有内容
   ↓
3. 需要缓存计算结果
   ↓
4. 缓存需要知道何时失效
   ↓
5. 需要追踪输入和输出的依赖关系
   ↓
6. 需要一种方式表达"计算"（查询）
   ↓
7. 需要区分"外部输入"和"派生结果"
   ↓
8. Salsa 的 Input/Derived 查询模型
```

#### 5. 一句话总结第一性原理

**Salsa 的核心是"只重算必要的部分"：通过查询表达计算，通过依赖追踪知道什么受影响，通过记忆化避免重复计算。**

---

## 3. 【核心概念】

### 核心概念1：Input 查询 vs Derived 查询 🔢

**一句话：Input 是外部提供的事实，Derived 是从其他查询计算得出的结果。**

```rust
#[salsa::query_group(DatabaseStorage)]
pub trait Database {
    // Input 查询：外部世界的数据
    // - 由 set_xxx 方法设置
    // - 是依赖链的起点
    #[salsa::input]
    fn file_text(&self, file: FileId) -> Arc<String>;

    #[salsa::input]
    fn crate_graph(&self) -> Arc<CrateGraph>;

    // Derived 查询：从其他查询计算
    // - 有实现函数
    // - 可以调用其他查询（自动记录依赖）
    fn parse(&self, file: FileId) -> Parse<SourceFile>;

    fn item_tree(&self, file: FileId) -> Arc<ItemTree>;
}

// Derived 查询的实现
fn parse(db: &dyn Database, file: FileId) -> Parse<SourceFile> {
    // 调用 Input 查询 → 自动记录依赖
    let text = db.file_text(file);
    parser::parse(&text)
}

fn item_tree(db: &dyn Database, file: FileId) -> Arc<ItemTree> {
    // 调用 Derived 查询 → 自动记录依赖
    let parse = db.parse(file);
    Arc::new(ItemTree::new(&parse))
}
```

**Input vs Derived 对比：**

```
┌─────────────────────────────────────────────────────────────┐
│                    Input 查询                                │
├─────────────────────────────────────────────────────────────┤
│  来源：外部设置 (db.set_file_text(...))                      │
│  变化：手动触发                                              │
│  依赖：无（是依赖链的根）                                     │
│  示例：file_text, crate_graph, cfg_options                   │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                   Derived 查询                               │
├─────────────────────────────────────────────────────────────┤
│  来源：计算得出 (调用函数)                                    │
│  变化：依赖变化时自动失效                                     │
│  依赖：记录所有被调用的查询                                   │
│  示例：parse, item_tree, crate_def_map, infer               │
└─────────────────────────────────────────────────────────────┘
```

**在 rust-analyzer 源码中的体现：**

```rust
// base-db/src/lib.rs
#[salsa::query_group(SourceDatabaseStorage)]
pub trait SourceDatabase: salsa::Database {
    /// Input: 文件内容
    #[salsa::input]
    fn file_text(&self, file_id: FileId) -> Arc<String>;

    /// Input: Crate 依赖图
    #[salsa::input]
    fn crate_graph(&self) -> Arc<CrateGraph>;

    /// Derived: 解析结果
    fn parse(&self, file_id: FileId) -> Parse<ast::SourceFile>;
}
```

---

### 核心概念2：Durability (持久性) 📐

**一句话：Durability 标记输入的变化频率，优化失效范围。**

```rust
// Durability 等级（从低到高）
pub enum Durability {
    LOW,     // 经常变化（如文件内容）
    MEDIUM,  // 偶尔变化（如 Cargo.toml）
    HIGH,    // 很少变化（如标准库配置）
}

// 设置 Input 时指定 Durability
db.set_file_text_with_durability(
    file_id,
    new_content,
    Durability::LOW  // 文件内容经常变
);

db.set_crate_graph_with_durability(
    crate_graph,
    Durability::HIGH  // crate 结构很少变
);
```

**为什么需要 Durability？**

```
场景：用户编辑文件内容（HIGH 频率变化）

没有 Durability:
  file_text 变化 → 所有查询都要检查是否失效

有 Durability:
  file_text(LOW) 变化 →
    只检查依赖 LOW durability 的查询
    HIGH durability 的查询跳过检查（因为 HIGH 没变）

优化效果:
  标准库相关查询 (HIGH) 不会因为用户编辑而重新检查
  大大减少失效检查的范围
```

**在 rust-analyzer 源码中的体现：**

```rust
// rust-analyzer/crates/rust-analyzer/src/reload.rs
fn reload(&mut self, cause: Cause) {
    // 用户编辑 → LOW durability
    if let Some(content) = change.file_changes.get(&file_id) {
        self.analysis_host.raw_database_mut()
            .set_file_text_with_durability(file_id, content, Durability::LOW);
    }

    // crate 结构变化 → HIGH durability
    if crate_graph_changed {
        self.analysis_host.raw_database_mut()
            .set_crate_graph_with_durability(crate_graph, Durability::HIGH);
    }
}
```

---

### 核心概念3：Revision (修订版本) 🔧

**一句话：Revision 是数据库状态的版本号，用于追踪变化和验证缓存。**

```rust
// 每次 Input 变化，Revision 递增
db.set_file_text(file_1, "v1");  // Revision: 1
db.set_file_text(file_1, "v2");  // Revision: 2
db.set_file_text(file_2, "x");   // Revision: 3

// Memo 记录创建时的 Revision
struct Memo<V> {
    value: V,                    // 缓存的值
    verified_at: Revision,       // 上次验证时的 Revision
    dependencies: Vec<Dependency>, // 依赖列表
}

// 验证缓存是否有效
fn is_valid(memo: &Memo, current_revision: Revision) -> bool {
    if memo.verified_at == current_revision {
        return true;  // 已经在当前 Revision 验证过
    }
    // 检查依赖是否变化...
}
```

**Revision 的工作流程：**

```
Initial State (Revision: 0)
│
├─ set_file_text(file_1, "a")  → Revision: 1
│
├─ query parse(file_1)
│   └─ Memo { value: AST_1, verified_at: 1 }
│
├─ query parse(file_1)  [缓存命中]
│   └─ verified_at == current (1) → 返回缓存
│
├─ set_file_text(file_1, "b")  → Revision: 2
│
├─ query parse(file_1)  [需要重新验证]
│   ├─ verified_at (1) != current (2)
│   ├─ 检查依赖 file_text(file_1) → 变化了！
│   └─ 重新计算 → Memo { value: AST_2, verified_at: 2 }
```

**在 rust-analyzer 源码中的体现：**

```rust
// salsa/src/runtime.rs
pub struct Runtime {
    /// 当前 Revision
    current_revision: Revision,
    /// 每个 Durability 级别的最新变化 Revision
    revision_at_durability: [Revision; Durability::MAX],
}
```

---

### 扩展概念4：Memo (备忘录)

**一句话：Memo 存储查询结果和元数据，是缓存的核心数据结构。**

```rust
/// 每个查询的缓存条目
struct Memo<V> {
    /// 缓存的计算结果
    value: Option<V>,

    /// 创建/验证时的 Revision
    verified_at: Revision,

    /// 依赖的其他查询
    dependencies: Vec<Dependency>,

    /// 该查询的 Durability（继承自依赖的最低 Durability）
    durability: Durability,
}
```

---

### 扩展概念5：Cycle Recovery (循环恢复)

**一句话：处理查询之间的循环依赖，避免无限递归。**

```rust
// 可能出现循环的场景
fn foo(db: &dyn Database) -> i32 {
    db.bar()  // bar 调用 foo → 循环！
}

fn bar(db: &dyn Database) -> i32 {
    db.foo()  // 回到 foo
}

// Salsa 的解决方案
#[salsa::query_group(DatabaseStorage)]
trait Database {
    // 声明如何处理循环
    #[salsa::cycle(recover_cycle)]
    fn foo(&self) -> i32;
}

fn recover_cycle(
    db: &dyn Database,
    cycle: &salsa::Cycle,
) -> i32 {
    // 返回一个回退值，打破循环
    0
}
```

---

## 4. 【最小可用】

掌握以下内容，就能理解 rust-analyzer 的增量计算：

### 4.1 理解两种查询类型

```rust
// Input: 外部数据，手动设置
#[salsa::input]
fn file_text(&self, file: FileId) -> Arc<String>;

// Derived: 计算结果，自动缓存
fn parse(&self, file: FileId) -> ParseResult;
```

**记忆：** "Input 是原料，Derived 是产品"

### 4.2 理解依赖追踪

```rust
fn derived_query(db: &dyn Database) -> Result {
    let a = db.query_a();  // 依赖 query_a
    let b = db.query_b();  // 依赖 query_b
    process(a, b)
}
// Salsa 自动记录：derived_query 依赖 [query_a, query_b]
```

### 4.3 理解缓存失效

```
Input 变化 → 依赖它的 Derived 失效 → 连锁失效
             ↓
file_text(1) ──→ parse(1) ──→ type_check(1)
    变化！        失效！         失效！

file_text(2) ──→ parse(2) ──→ type_check(2)
    没变          有效✓          有效✓
```

### 4.4 理解查询调用

```rust
// 在 rust-analyzer 源码中看到这样的代码
let parse = db.parse(file_id);  // ← 这是查询调用

// 意味着：
// 1. 如果有缓存且有效，直接返回
// 2. 否则执行 parse 函数，缓存结果
// 3. 自动记录调用者对 parse 的依赖
```

**这些知识足以：**
- 理解 rust-analyzer 源码中的查询定义和调用
- 知道为什么修改一个文件不会导致整个项目重新分析
- 为后续深入 Salsa 内部机制打基础

---

## 5. 【类比理解】

### 类比1：Salsa = Vue/React 响应式系统 🎨

**相似性：** 依赖追踪、自动更新、计算属性缓存

```javascript
// Vue 3 Composition API
const count = ref(0);  // Input - 响应式数据

// Derived - 计算属性
const doubled = computed(() => {
    console.log('computing doubled');
    return count.value * 2;  // 依赖 count
});

const quadrupled = computed(() => {
    console.log('computing quadrupled');
    return doubled.value * 2;  // 依赖 doubled
});

// 首次访问
console.log(quadrupled.value);
// 输出: computing doubled, computing quadrupled, 0

// 再次访问（缓存）
console.log(quadrupled.value);
// 无输出（缓存命中）

// 修改 Input
count.value = 5;  // 触发依赖链更新

// 访问（重新计算）
console.log(quadrupled.value);
// 输出: computing doubled, computing quadrupled, 20
```

```rust
// Salsa
#[salsa::input]
fn count(&self) -> i32;  // Input

fn doubled(&self) -> i32;  // Derived
fn quadrupled(&self) -> i32;  // Derived

fn doubled(db: &dyn Database) -> i32 {
    println!("computing doubled");
    db.count() * 2  // 依赖 count
}

fn quadrupled(db: &dyn Database) -> i32 {
    println!("computing quadrupled");
    db.doubled() * 2  // 依赖 doubled
}

// 行为完全一致！
```

---

### 类比2：Memo = useMemo/useCallback 📐

**相似性：** 缓存计算结果，依赖不变则不重算

```javascript
// React useMemo
const expensiveValue = useMemo(() => {
    return computeExpensiveValue(a, b);
}, [a, b]);  // 依赖列表

// 只有 a 或 b 变化时才重新计算
// 否则返回缓存的 expensiveValue
```

```rust
// Salsa Memo（自动追踪依赖）
fn expensive_query(db: &dyn Database) -> ExpensiveResult {
    let a = db.query_a();  // 自动记录依赖
    let b = db.query_b();  // 自动记录依赖
    compute_expensive_value(a, b)
}

// 只有 query_a 或 query_b 的结果变化时才重新计算
// 依赖列表是自动追踪的，不需要手动指定！
```

**Salsa 更智能：**
- React useMemo 需要手动指定依赖列表
- Salsa 自动追踪依赖，不会漏掉或写错

---

### 类比3：Durability = React.memo 的依赖粒度 🔒

**相似性：** 区分变化频率，优化更新范围

```javascript
// React - 不同组件有不同的更新频率
const App = () => {
    const [userInput, setUserInput] = useState('');  // 频繁变化
    const config = useContext(ConfigContext);         // 很少变化

    return (
        <div>
            {/* 每次输入都更新 */}
            <InputComponent value={userInput} />

            {/* 用 memo 优化，只有 config 变才更新 */}
            <MemoizedExpensiveComponent config={config} />
        </div>
    );
};

const MemoizedExpensiveComponent = React.memo(
    ExpensiveComponent,
    (prev, next) => prev.config === next.config
);
```

```rust
// Salsa Durability
db.set_file_text_with_durability(file, text, Durability::LOW);   // 频繁变化
db.set_config_with_durability(config, Durability::HIGH);         // 很少变化

// Salsa 自动优化：
// LOW durability 变化时，不会重新验证 HIGH durability 的查询
// 类似于 React.memo 避免不必要的渲染
```

---

### 类比4：查询依赖图 = Redux Selector Chain 🔗

**相似性：** 派生数据的链式计算

```javascript
// Redux + Reselect
const selectUsers = state => state.users;

const selectActiveUsers = createSelector(
    [selectUsers],
    users => users.filter(u => u.active)
);

const selectActiveUserCount = createSelector(
    [selectActiveUsers],
    activeUsers => activeUsers.length
);

// 依赖链: users → activeUsers → activeUserCount
// users 变化 → 触发链式更新
```

```rust
// Salsa 查询链
fn users(db: &dyn Database) -> Vec<User>;

fn active_users(db: &dyn Database) -> Vec<User> {
    db.users().into_iter().filter(|u| u.active).collect()
}

fn active_user_count(db: &dyn Database) -> usize {
    db.active_users().len()
}

// 依赖链: users → active_users → active_user_count
// 完全相同的模式！
```

---

### 类比5：Revision = 状态版本号 / Git Commit 📊

**相似性：** 追踪状态变化的版本

```javascript
// 前端状态管理中的版本概念
const store = {
    state: { count: 0 },
    version: 0,  // 类似 Revision
};

function setState(newState) {
    store.state = newState;
    store.version++;  // 每次变化，版本递增
}

// 检查是否需要更新
function shouldUpdate(lastVersion) {
    return lastVersion !== store.version;
}
```

```rust
// Salsa Revision
// 每次 Input 变化，Revision 递增
db.set_file_text(file, "v1");  // Revision: 1
db.set_file_text(file, "v2");  // Revision: 2

// Memo 记录验证时的 Revision
struct Memo {
    verified_at: Revision,  // 上次验证时的版本
    // ...
}

// 如果 verified_at < current_revision，需要重新验证
```

---

### 类比总结表

| Salsa 概念 | 前端类比 | 相似点 |
|-----------|---------|--------|
| Input 查询 | ref() / useState | 外部数据源 |
| Derived 查询 | computed / useMemo | 派生计算 |
| 依赖追踪 | Vue 响应式 / MobX | 自动收集依赖 |
| Memo | useMemo 缓存 | 存储计算结果 |
| Durability | React.memo | 优化更新范围 |
| Revision | 状态版本号 | 追踪变化 |
| 查询链 | Selector chain | 派生数据链 |

---

## 6. 【反直觉点】

### 误区1："Salsa 就是简单的缓存" ❌

**为什么错？**
- 普通缓存是 key-value 存储，不知道值之间的依赖
- Salsa 追踪查询之间的依赖关系
- Salsa 知道哪些缓存因为输入变化而失效

**为什么人们容易这样错？**
因为最直观的理解是"缓存计算结果"，忽略了依赖追踪的复杂性。

**正确理解：**

```rust
// 普通缓存
struct SimpleCache {
    map: HashMap<Key, Value>,
}

impl SimpleCache {
    fn get(&self, key: Key) -> Option<Value> {
        self.map.get(&key)  // 不知道何时失效
    }

    fn invalidate(&mut self, key: Key) {
        self.map.remove(&key);  // 手动失效，可能漏掉依赖
    }
}

// Salsa 缓存
struct SalsaMemo {
    value: Value,
    dependencies: Vec<QueryId>,  // 关键：记录依赖
    verified_at: Revision,
}

// 自动失效：
// 1. 检查依赖是否变化
// 2. 任何依赖变化 → 当前缓存失效
// 3. 不需要手动管理失效逻辑
```

---

### 误区2："所有查询结果都会被永久缓存" ❌

**为什么错？**
- Salsa 有 LRU 策略淘汰不常用的缓存
- 只有经常访问的查询才会保留在内存中
- 大型项目不可能缓存所有分析结果

**为什么人们容易这样错？**
因为文档经常强调"缓存"，容易理解为无限缓存。

**正确理解：**

```rust
// Salsa 的缓存策略（简化）
struct QueryStorage {
    // 并非简单的 HashMap
    // 有容量限制和淘汰策略
    entries: LruCache<QueryKey, Memo>,
}

// 淘汰策略
// 1. 内存压力大时淘汰旧条目
// 2. 优先保留：
//    - 最近访问的
//    - HIGH durability 的
//    - 计算代价高的
```

**实际影响：**
- 热点查询（经常调用）→ 缓存命中
- 冷门查询（很少调用）→ 可能被淘汰，下次重算
- 大型项目仍然保持合理内存占用

---

### 误区3："修改一个文件会导致所有查询失效" ❌

**为什么错？**
- 只有**依赖**被修改文件的查询才失效
- ItemTree 设计隔离了函数体变化
- Durability 进一步限制失效范围

**为什么人们容易这样错？**
因为担心"牵一发动全身"，认为编译器分析都是全局的。

**正确理解：**

```
场景：修改 file_a.rs 中一个函数的实现

依赖图：
  file_text(file_a) ←── parse(file_a) ←── item_tree(file_a)
                                              ↑
  file_text(file_b) ←── parse(file_b) ←── item_tree(file_b)

变化传播：
  1. file_text(file_a) 变化
  2. parse(file_a) 需要重算
  3. item_tree(file_a) 检查...
     - 只有函数签名变了才需要重算
     - 函数体变化不影响 item_tree！
  4. file_b 相关查询完全不受影响

实际效果：
  ✓ 修改函数实现 → 只重算该函数的类型检查
  ✓ 修改函数签名 → 重算依赖该签名的查询
  ✓ 其他文件 → 完全不受影响
```

---

## 7. 【实战代码】

```rust
//! Salsa 增量计算模拟
//! 展示依赖追踪和缓存失效的核心机制

use std::collections::{HashMap, HashSet};
use std::sync::atomic::{AtomicU64, Ordering};

// ===== 1. 基础类型定义 =====

/// 全局 Revision 计数器
static REVISION: AtomicU64 = AtomicU64::new(0);

fn current_revision() -> u64 {
    REVISION.load(Ordering::SeqCst)
}

fn increment_revision() -> u64 {
    REVISION.fetch_add(1, Ordering::SeqCst) + 1
}

/// 查询 ID
#[derive(Debug, Clone, Copy, Hash, Eq, PartialEq)]
enum QueryId {
    FileText(u32),
    Parse(u32),
    TypeCheck(u32),
}

/// 缓存条目（Memo）
#[derive(Debug, Clone)]
struct Memo<T> {
    value: T,
    verified_at: u64,
    dependencies: Vec<QueryId>,
}

// ===== 2. Input 存储 =====

#[derive(Default)]
struct InputStorage {
    file_texts: HashMap<u32, String>,
    changed_at: HashMap<u32, u64>,  // 记录每个 Input 最后变化的 Revision
}

impl InputStorage {
    fn set_file_text(&mut self, file_id: u32, text: String) {
        let rev = increment_revision();
        println!("[Input] set_file_text({}) at revision {}", file_id, rev);
        self.file_texts.insert(file_id, text);
        self.changed_at.insert(file_id, rev);
    }

    fn get_file_text(&self, file_id: u32) -> Option<&String> {
        self.file_texts.get(&file_id)
    }

    fn changed_at(&self, file_id: u32) -> u64 {
        *self.changed_at.get(&file_id).unwrap_or(&0)
    }
}

// ===== 3. Derived 缓存 =====

#[derive(Default)]
struct DerivedStorage {
    parse_cache: HashMap<u32, Memo<String>>,
    type_check_cache: HashMap<u32, Memo<String>>,
}

// ===== 4. 数据库 =====

#[derive(Default)]
struct Database {
    inputs: InputStorage,
    derived: DerivedStorage,
    /// 当前正在执行的查询的依赖收集器
    current_dependencies: Vec<QueryId>,
}

impl Database {
    // ===== Input 查询 =====

    fn file_text(&mut self, file_id: u32) -> Option<String> {
        // 记录依赖
        self.current_dependencies.push(QueryId::FileText(file_id));

        self.inputs.get_file_text(file_id).cloned()
    }

    fn set_file_text(&mut self, file_id: u32, text: String) {
        self.inputs.set_file_text(file_id, text);
    }

    // ===== Derived 查询 =====

    fn parse(&mut self, file_id: u32) -> Option<String> {
        let query_id = QueryId::Parse(file_id);

        // 1. 检查缓存是否有效
        if let Some(memo) = self.derived.parse_cache.get(&file_id) {
            if self.is_memo_valid(memo) {
                println!("  [Cache] parse({}) HIT at revision {}", file_id, current_revision());
                // 记录依赖（即使缓存命中也要记录）
                self.current_dependencies.push(query_id);
                return Some(memo.value.clone());
            }
        }

        println!("  [Cache] parse({}) MISS, computing...", file_id);

        // 2. 缓存未命中或失效，执行计算
        let old_deps = std::mem::take(&mut self.current_dependencies);

        // 执行查询（会收集依赖）
        let text = self.file_text(file_id)?;
        let result = format!("AST({})", text);  // 模拟解析

        // 收集依赖
        let deps = std::mem::replace(&mut self.current_dependencies, old_deps);

        // 3. 存入缓存
        let memo = Memo {
            value: result.clone(),
            verified_at: current_revision(),
            dependencies: deps,
        };
        self.derived.parse_cache.insert(file_id, memo);

        // 记录依赖
        self.current_dependencies.push(query_id);

        Some(result)
    }

    fn type_check(&mut self, file_id: u32) -> Option<String> {
        let query_id = QueryId::TypeCheck(file_id);

        // 1. 检查缓存
        if let Some(memo) = self.derived.type_check_cache.get(&file_id) {
            if self.is_memo_valid(memo) {
                println!("  [Cache] type_check({}) HIT", file_id);
                self.current_dependencies.push(query_id);
                return Some(memo.value.clone());
            }
        }

        println!("  [Cache] type_check({}) MISS, computing...", file_id);

        // 2. 执行计算
        let old_deps = std::mem::take(&mut self.current_dependencies);

        let ast = self.parse(file_id)?;  // 依赖 parse
        let result = format!("TypeChecked({})", ast);

        let deps = std::mem::replace(&mut self.current_dependencies, old_deps);

        // 3. 存入缓存
        let memo = Memo {
            value: result.clone(),
            verified_at: current_revision(),
            dependencies: deps,
        };
        self.derived.type_check_cache.insert(file_id, memo);

        self.current_dependencies.push(query_id);

        Some(result)
    }

    // ===== 缓存验证 =====

    fn is_memo_valid(&self, memo: &Memo<String>) -> bool {
        // 如果已经在当前 revision 验证过，直接返回有效
        if memo.verified_at == current_revision() {
            return true;
        }

        // 检查所有依赖是否有变化
        for dep in &memo.dependencies {
            match dep {
                QueryId::FileText(file_id) => {
                    // Input 的变化时间晚于 memo 验证时间 → 失效
                    if self.inputs.changed_at(*file_id) > memo.verified_at {
                        return false;
                    }
                }
                QueryId::Parse(file_id) => {
                    // 递归检查依赖的 Derived 查询
                    if let Some(dep_memo) = self.derived.parse_cache.get(file_id) {
                        if !self.is_memo_valid(dep_memo) {
                            return false;
                        }
                    } else {
                        return false;  // 依赖不存在
                    }
                }
                QueryId::TypeCheck(file_id) => {
                    if let Some(dep_memo) = self.derived.type_check_cache.get(file_id) {
                        if !self.is_memo_valid(dep_memo) {
                            return false;
                        }
                    } else {
                        return false;
                    }
                }
            }
        }

        true
    }
}

// ===== 5. 演示 =====

fn main() {
    println!("=== Salsa 增量计算模拟 ===\n");

    let mut db = Database::default();

    // 1. 设置初始文件
    println!("--- 1. 初始化文件 ---");
    db.set_file_text(1, "fn foo() {}".to_string());
    db.set_file_text(2, "fn bar() {}".to_string());

    // 2. 首次查询（缓存未命中）
    println!("\n--- 2. 首次查询 file_1 ---");
    let result = db.type_check(1);
    println!("Result: {:?}", result);

    // 3. 再次查询（缓存命中）
    println!("\n--- 3. 再次查询 file_1（应该命中缓存）---");
    let result = db.type_check(1);
    println!("Result: {:?}", result);

    // 4. 查询 file_2（独立的缓存）
    println!("\n--- 4. 查询 file_2 ---");
    let result = db.type_check(2);
    println!("Result: {:?}", result);

    // 5. 修改 file_1
    println!("\n--- 5. 修改 file_1 ---");
    db.set_file_text(1, "fn foo_updated() {}".to_string());

    // 6. 再次查询 file_1（缓存失效，重新计算）
    println!("\n--- 6. 查询修改后的 file_1 ---");
    let result = db.type_check(1);
    println!("Result: {:?}", result);

    // 7. 查询 file_2（缓存仍然有效）
    println!("\n--- 7. 查询 file_2（应该仍然命中缓存）---");
    let result = db.type_check(2);
    println!("Result: {:?}", result);

    // 8. 演示依赖链
    println!("\n--- 8. 依赖链演示 ---");
    println!("type_check(1) 依赖:");
    if let Some(memo) = db.derived.type_check_cache.get(&1) {
        for dep in &memo.dependencies {
            println!("  → {:?}", dep);
        }
    }

    println!("\nparse(1) 依赖:");
    if let Some(memo) = db.derived.parse_cache.get(&1) {
        for dep in &memo.dependencies {
            println!("  → {:?}", dep);
        }
    }

    println!("\n=== 演示完成 ===");
    println!("\n关键观察:");
    println!("1. 首次查询会执行计算并缓存结果");
    println!("2. 相同查询第二次调用命中缓存");
    println!("3. 修改 Input 会使依赖它的查询失效");
    println!("4. 不相关的查询（file_2）不受影响");
    println!("5. 依赖关系自动追踪：type_check → parse → file_text");
}
```

**运行输出示例：**

```
=== Salsa 增量计算模拟 ===

--- 1. 初始化文件 ---
[Input] set_file_text(1) at revision 1
[Input] set_file_text(2) at revision 2

--- 2. 首次查询 file_1 ---
  [Cache] type_check(1) MISS, computing...
  [Cache] parse(1) MISS, computing...
Result: Some("TypeChecked(AST(fn foo() {}))")

--- 3. 再次查询 file_1（应该命中缓存）---
  [Cache] type_check(1) HIT
Result: Some("TypeChecked(AST(fn foo() {}))")

--- 4. 查询 file_2 ---
  [Cache] type_check(2) MISS, computing...
  [Cache] parse(2) MISS, computing...
Result: Some("TypeChecked(AST(fn bar() {}))")

--- 5. 修改 file_1 ---
[Input] set_file_text(1) at revision 3

--- 6. 查询修改后的 file_1 ---
  [Cache] type_check(1) MISS, computing...
  [Cache] parse(1) MISS, computing...
Result: Some("TypeChecked(AST(fn foo_updated() {}))")

--- 7. 查询 file_2（应该仍然命中缓存）---
  [Cache] type_check(2) HIT
Result: Some("TypeChecked(AST(fn bar() {}))")

--- 8. 依赖链演示 ---
type_check(1) 依赖:
  → Parse(1)

parse(1) 依赖:
  → FileText(1)

=== 演示完成 ===

关键观察:
1. 首次查询会执行计算并缓存结果
2. 相同查询第二次调用命中缓存
3. 修改 Input 会使依赖它的查询失效
4. 不相关的查询（file_2）不受影响
5. 依赖关系自动追踪：type_check → parse → file_text
```

---

## 8. 【面试必问】

### 问题1："Salsa 的增量计算是如何工作的？"

**普通回答（❌ 不出彩）：**
"Salsa 缓存查询结果，输入变化时重新计算。"

**出彩回答（✅ 推荐）：**

> **Salsa 的增量计算基于三个核心机制：**
>
> **1. 查询模型：**
> - Input 查询：外部数据源，手动设置，是依赖链的起点
> - Derived 查询：从其他查询计算得出，自动缓存结果
>
> **2. 依赖追踪：**
> ```rust
> fn type_check(db: &dyn Database, file: FileId) -> Result {
>     let ast = db.parse(file);  // 自动记录依赖
>     check(&ast)
> }
> // Salsa 自动建立依赖图：type_check → parse → file_text
> ```
>
> **3. 增量失效：**
> - 每次 Input 变化，Revision 递增
> - 查询时检查依赖是否在最后验证后变化
> - 只有受影响的查询才重新计算
>
> **实际效果：**
> ```
> 修改 file_a.rs:
>   file_text(a) 变化 → parse(a) 失效 → type_check(a) 失效
>   file_text(b) 不变 → parse(b) 有效 → type_check(b) 有效
> ```
>
> **优化技巧：**
> - Durability 区分变化频率，避免检查不相关的查询
> - ItemTree 设计隔离函数体变化，减少失效范围

**为什么这个回答出彩？**
1. ✅ 结构清晰：三个核心机制
2. ✅ 有代码示例：展示依赖追踪
3. ✅ 有实际效果：说明增量失效
4. ✅ 提到优化：Durability、ItemTree

---

### 问题2："如何选择 Input 和 Derived 查询？"

**普通回答（❌ 不出彩）：**
"外部数据用 Input，计算结果用 Derived。"

**出彩回答（✅ 推荐）：**

> **选择 Input 还是 Derived 的关键是「数据来源」：**
>
> **Input 查询：**
> - 数据来自外部世界（文件系统、用户输入、配置）
> - 需要手动设置（`db.set_xxx(...)`）
> - 是依赖链的根节点
> - 示例：`file_text`, `crate_graph`, `cfg_options`
>
> **Derived 查询：**
> - 数据由程序计算得出
> - 可以调用其他查询
> - 结果可以从依赖推导
> - 示例：`parse`, `item_tree`, `infer`
>
> **判断方法：**
> ```rust
> // 问：这个数据能从其他数据计算出来吗？
>
> // 文件内容 → 不能，必须从文件系统读取 → Input
> fn file_text(&self, file: FileId) -> String;
>
> // AST → 可以，从文件内容解析 → Derived
> fn parse(&self, file: FileId) -> Ast {
>     let text = db.file_text(file);
>     parser::parse(&text)
> }
> ```
>
> **rust-analyzer 的实践：**
> - Input：文件内容、crate 图、配置选项
> - Derived：语法树、HIR、类型推导结果、诊断信息
>
> 一个经验法则：**如果数据需要调用 `set_` 方法更新，它就是 Input。**

**为什么这个回答出彩？**
1. ✅ 给出清晰判断标准
2. ✅ 有具体示例
3. ✅ 联系 rust-analyzer 实践
4. ✅ 提供经验法则

---

## 9. 【化骨绵掌】

### 卡片1：直觉理解 - Salsa 是什么 🎯

**一句话：** Salsa 是个聪明的计算管家，记住所有计算结果，知道什么时候该重算。

**类比：**
```javascript
// 像 Vue 的 computed，但更强大
const doubled = computed(() => count.value * 2);
```

**应用：** rust-analyzer 所有分析都是 Salsa 查询，改一个文件不会重算整个项目。

---

### 卡片2：核心概念 - Input vs Derived 📐

**一句话：** Input 是外部数据（文件内容），Derived 是计算结果（AST、类型）。

**区分：**
```rust
#[salsa::input]
fn file_text(&self) -> String;  // 外部设置

fn parse(&self) -> Ast;  // 计算得出
```

**应用：** 看到 `#[salsa::input]` 就知道这是数据源。

---

### 卡片3：核心概念 - 依赖追踪 🔗

**一句话：** Salsa 自动记录"谁用了谁"，不需要手动声明依赖列表。

**对比：**
```javascript
// React 需要手动声明
useMemo(() => compute(a, b), [a, b]);

// Salsa 自动追踪
fn compute(db) { db.a() + db.b() }
```

**应用：** 依赖链自动建立，改一个 Input 自动知道哪些查询受影响。

---

### 卡片4：核心概念 - Revision 版本号 🔢

**一句话：** 每次 Input 变化，版本号 +1，用于判断缓存是否过期。

**流程：**
```
set_file(1) → Revision: 1
set_file(2) → Revision: 2
check: memo.verified_at < current → 需要重新验证
```

**应用：** 版本号比较是判断缓存有效性的核心机制。

---

### 卡片5：核心概念 - Durability 持久性 🔒

**一句话：** 标记数据变化频率，优化失效检查范围。

**等级：**
```rust
LOW    // 文件内容，经常变
MEDIUM // Cargo.toml，偶尔变
HIGH   // 标准库配置，很少变
```

**应用：** HIGH durability 的查询不会因为 LOW durability 的变化而重新验证。

---

### 卡片6：工作流程 - 查询执行 ⚡

**一句话：** 查询时先检查缓存，无效才重算。

**流程：**
```
query(x):
  1. 有缓存？→ 缓存有效？→ 返回缓存 ✓
  2. 无缓存/失效 → 执行计算 → 存入缓存 → 返回结果
```

**应用：** 热点查询几乎总是命中缓存，响应极快。

---

### 卡片7：工作流程 - 缓存失效 🔄

**一句话：** Input 变化 → 依赖它的 Derived 失效 → 连锁失效。

**示例：**
```
file_text(1) 变化
    ↓
parse(1) 失效
    ↓
type_check(1) 失效

file_text(2) 没变 → parse(2) 有效 ✓
```

**应用：** 修改一个文件，只有相关查询重算，其他文件不受影响。

---

### 卡片8：优化技巧 - ItemTree 隔离 📋

**一句话：** 函数体变化不影响模块结构，减少连锁失效。

**设计：**
```rust
// ItemTree 只记录签名，不记录函数体
// 改函数实现不会让 ItemTree 失效
// 从而不会影响依赖 ItemTree 的其他查询
```

**应用：** 这就是为什么改函数实现通常很快响应。

---

### 卡片9：对比 - Salsa vs 普通缓存 🆚

**一句话：** 普通缓存不知道依赖，Salsa 自动管理依赖和失效。

**对比：**

| 特性 | 普通缓存 | Salsa |
|-----|---------|-------|
| 依赖追踪 | ❌ 手动 | ✅ 自动 |
| 失效管理 | ❌ 手动 | ✅ 自动 |
| 增量更新 | ❌ 不支持 | ✅ 核心能力 |

**应用：** 理解为什么 rust-analyzer 选择 Salsa 而不是简单缓存。

---

### 卡片10：总结与实践 🚀

**一句话：** 看到 `db.xxx()` 调用就是 Salsa 查询，自动缓存和增量更新。

**实践指南：**
```rust
// 在 rust-analyzer 源码中
let ast = db.parse(file_id);        // 查询，自动缓存
let types = db.infer(fn_id);        // 查询，依赖 parse
db.set_file_text(file_id, text);    // 设置 Input，触发失效
```

**延伸学习：**
1. Salsa 源码 → salsa-rs/salsa
2. 语义数据库 → 04_语义数据库
3. 增量实现 → rust-analyzer 如何利用 Salsa

---

## 10. 【一句话总结】

**Salsa 是 rust-analyzer 的增量计算引擎，通过 Input/Derived 查询模型、自动依赖追踪和基于 Revision 的缓存验证，实现了"只重算必要部分"的高效增量更新，是 rust-analyzer 能够快速响应用户编辑的核心基础设施。**

---

## 附录

### 学习检查清单

- [ ] 能区分 Input 查询和 Derived 查询
- [ ] 理解依赖追踪的工作原理
- [ ] 知道 Revision 的作用
- [ ] 理解 Durability 的优化意义
- [ ] 能解释为什么修改一个文件不会导致全量重算
- [ ] 知道 Salsa 和普通缓存的区别

### 下一步学习

1. **HIR 设计** - 理解 Salsa 查询的主要消费者
2. **语义数据库** - 理解 Salsa 在 rust-analyzer 中的具体应用
3. **Salsa 源码** - 深入了解实现细节

### 参考资源

- [Salsa Book](https://salsa-rs.github.io/salsa/)
- [rust-analyzer 架构文档](https://rust-analyzer.github.io/dev/architecture.html)
- [Salsa GitHub](https://github.com/salsa-rs/salsa)
- [增量计算原理](https://ollef.github.io/blog/posts/incremental-compilation.html)

---

**版本：** v1.0
**最后更新：** 2026-01-09
**知识点编号：** 04_rust-analyzer架构/02

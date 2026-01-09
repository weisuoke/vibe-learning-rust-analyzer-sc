# HIR 设计

> rust-analyzer 源码学习 - rust-analyzer 架构知识点 #03

---

## 1. 【30字核心】

**HIR 是 rust-analyzer 的高级中间表示，将源码脱糖为统一的语义结构，支撑类型推导和 IDE 功能。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题

### HIR 设计的第一性原理 🎯

#### 1. 最基础的定义

**HIR = 脱糖后的语义模型 + 完成名称解析 + 类型信息**

仅此而已！HIR 的本质是把语法多样性统一为语义一致性，让后续分析更简单。

```
源码 (多种写法)              HIR (统一表示)
┌─────────────────┐         ┌─────────────────┐
│  for x in iter  │         │  loop {         │
│  { ... }        │  ────▶  │    match next() │
│                 │         │    Some(x) => ..│
│                 │         │    None => break│
│                 │         │  }              │
└─────────────────┘         └─────────────────┘

┌─────────────────┐         ┌─────────────────┐
│  foo?           │  ────▶  │  match foo {    │
│                 │         │    Ok(v) => v   │
│                 │         │    Err(e) =>    │
│                 │         │      return Err │
│                 │         │  }              │
└─────────────────┘         └─────────────────┘
```

#### 2. 为什么需要 HIR？

**核心问题：AST 保留太多语法细节，不适合语义分析。**

想象一个场景：
```rust
// 用户写的代码（多种等价形式）
for x in items { process(x); }
items.into_iter().for_each(|x| process(x));
let mut iter = items.into_iter();
while let Some(x) = iter.next() { process(x); }

// 类型推导器的困境：
// - 三种写法，语法完全不同
// - 但语义相同：遍历 items，对每个元素调用 process
// - 如果直接在 AST 上分析，需要处理每种语法形式
```

**HIR 的解决方案：**
```rust
// HIR 将所有循环统一为基本形式
// 无论用户写 for/while/loop，HIR 都是：
Expr::Loop {
    body: Block {
        stmts: [
            Expr::Match {
                scrutinee: call_next(),
                arms: [
                    MatchArm { pattern: Some(x), body: ... },
                    MatchArm { pattern: None, body: Break },
                ]
            }
        ]
    }
}

// 类型推导器只需处理一种形式！
```

#### 3. HIR 的三层价值

##### 价值1：脱糖 - 统一语法变体
```
┌─────────────────────────────────────────┐
│           源码语法 (繁多)                │
│  for, while, loop, if let, ?, async...  │
└───────────────────┬─────────────────────┘
                    │ 脱糖
                    ▼
┌─────────────────────────────────────────┐
│            HIR (精简)                    │
│  loop, match, call, block...            │
└─────────────────────────────────────────┘
```

##### 价值2：名称解析 - 绑定标识符到定义
```rust
// 源码
fn foo() {
    let x = 1;
    println!("{}", x);  // x 指向哪里？
}

// HIR
fn foo() {
    let x#0 = 1;        // x#0: 唯一 ID
    println!("{}", x#0); // 明确指向 x#0
}
```

##### 价值3：类型附着 - 每个表达式都有类型
```rust
// 源码（类型不明显）
let x = vec![1, 2, 3];
x.iter().map(|n| n * 2);

// HIR（类型明确）
let x: Vec<i32> = vec![1, 2, 3];
x.iter()          // : Iter<'_, i32>
 .map(|n: &i32| n * 2)  // : Map<..., i32>
```

#### 4. 从第一性原理推导 HIR 设计

**推理链：**
```
1. IDE 需要提供类型提示和代码补全
   ↓
2. 这需要知道每个表达式的类型
   ↓
3. 类型推导需要名称解析（知道变量指向哪里）
   ↓
4. 名称解析需要模块结构（DefMap）
   ↓
5. 直接在 AST 上做这些太复杂（语法变体太多）
   ↓
6. 需要一个中间表示：脱糖 + 名称解析 + 类型
   ↓
7. 这就是 HIR
```

#### 5. 一句话总结第一性原理

**HIR 的本质是"语义标准化"：把语法多样性转换为语义一致性，让类型推导和 IDE 功能的实现变得简单。**

---

## 3. 【核心概念】

### 核心概念1：ItemTree - 稳定的项摘要 🔢

**一句话：ItemTree 是文件中所有顶层项（函数、结构体等）的摘要，不包含函数体。**

```rust
// 源码 file.rs
pub fn foo(x: i32) -> String {
    let y = x + 1;
    y.to_string()
}

struct Bar { field: i32 }

// ItemTree（只记录签名）
ItemTree {
    functions: [
        Function {
            name: "foo",
            visibility: Public,
            params: [("x", i32)],
            return_type: String,
            // 注意：没有函数体！
        }
    ],
    structs: [
        Struct {
            name: "Bar",
            fields: [("field", i32)],
        }
    ],
}
```

**为什么不包含函数体？**

```
场景：修改 foo 函数的实现（不改签名）

有函数体的设计：
  修改函数体 → ItemTree 变化 → DefMap 失效 → 所有依赖模块失效
  影响范围：整个 crate 的分析可能重做 ❌

ItemTree 不含函数体：
  修改函数体 → ItemTree 不变 → DefMap 不变 → 只重做该函数的类型检查
  影响范围：只有这一个函数 ✓
```

**在 rust-analyzer 源码中的体现：**

```rust
// hir-def/src/item_tree.rs
pub struct ItemTree {
    /// 文件中的顶层项
    top_level: Box<[ModItem]>,
    /// 函数
    data: ItemTreeData,
}

pub struct Function {
    pub name: Name,
    pub visibility: RawVisibilityId,
    pub params: Box<[ParamData]>,
    pub ret_type: Interned<TypeRef>,
    // 没有 body 字段！
}
```

---

### 核心概念2：DefMap - 模块结构和名称解析 📐

**一句话：DefMap 描述 crate 的模块树结构，记录每个名称解析到哪个定义。**

```
crate my_crate
├── mod foo
│   ├── struct Foo
│   └── fn bar
├── mod baz
│   └── use foo::Foo
└── fn main

DefMap:
┌─────────────────────────────────────────────────────────────┐
│  ModuleId(0) [crate root]                                   │
│    scope: { foo: Module(1), baz: Module(2), main: Fn(0) }   │
├─────────────────────────────────────────────────────────────┤
│  ModuleId(1) [foo]                                          │
│    scope: { Foo: Struct(0), bar: Fn(1) }                    │
├─────────────────────────────────────────────────────────────┤
│  ModuleId(2) [baz]                                          │
│    scope: { Foo: Import -> Struct(0) }                      │
└─────────────────────────────────────────────────────────────┘
```

**DefMap 解决的问题：**

```rust
// 名称解析示例
mod foo {
    pub struct Foo;
}

mod bar {
    use super::foo::Foo;  // Foo 指向哪里？

    fn baz() {
        let f = Foo;      // 这个 Foo 指向哪里？
    }
}

// DefMap 回答这些问题：
// - bar 模块中的 Foo → Import → foo::Foo → Struct(0)
// - 所有名称都解析为唯一的定义 ID
```

**在 rust-analyzer 源码中的体现：**

```rust
// hir-def/src/nameres.rs
pub struct DefMap {
    /// 模块树
    modules: Arena<ModuleData>,
    /// crate 根模块 ID
    root: LocalModuleId,
    /// 预导入的名称
    prelude: Option<ModuleId>,
}

pub struct ModuleData {
    /// 父模块
    parent: Option<LocalModuleId>,
    /// 模块中的定义
    scope: ItemScope,
}

pub struct ItemScope {
    /// 名称到定义的映射
    types: HashMap<Name, (ModuleDefId, Visibility)>,
    values: HashMap<Name, (ModuleDefId, Visibility)>,
    macros: HashMap<Name, MacroId>,
}
```

---

### 核心概念3：Body - 函数体的表达式表示 🔧

**一句话：Body 表示函数/常量体内的表达式和模式，是类型推导的输入。**

```rust
// 源码
fn example(x: i32) -> i32 {
    let y = x + 1;
    if y > 10 {
        y * 2
    } else {
        y
    }
}

// Body 表示
Body {
    params: [Pat::Bind(x)],
    body_expr: Expr::Block {
        stmts: [
            Stmt::Let {
                pat: Pat::Bind(y),
                initializer: Expr::BinaryOp {
                    lhs: Expr::Path(x),
                    op: Add,
                    rhs: Expr::Literal(1),
                }
            }
        ],
        tail: Expr::If {
            condition: Expr::BinaryOp {
                lhs: Expr::Path(y),
                op: Gt,
                rhs: Expr::Literal(10),
            },
            then_branch: Expr::BinaryOp {
                lhs: Expr::Path(y),
                op: Mul,
                rhs: Expr::Literal(2),
            },
            else_branch: Expr::Path(y),
        }
    }
}
```

**Body 的结构：**

```
┌─────────────────────────────────────────────────────────────┐
│                         Body                                 │
├─────────────────────────────────────────────────────────────┤
│  exprs: Arena<Expr>     // 所有表达式                        │
│  pats: Arena<Pat>       // 所有模式                          │
│  params: Vec<PatId>     // 参数模式                          │
│  body_expr: ExprId      // 函数体表达式（入口）               │
│  source_map: BodySourceMap  // 源码位置映射                   │
└─────────────────────────────────────────────────────────────┘
```

**在 rust-analyzer 源码中的体现：**

```rust
// hir-def/src/body.rs
pub struct Body {
    pub exprs: Arena<Expr>,
    pub pats: Arena<Pat>,
    pub params: Vec<PatId>,
    pub body_expr: ExprId,
    // ...
}

// hir-def/src/expr.rs
pub enum Expr {
    Missing,
    Path(Path),
    If { condition: ExprId, then_branch: ExprId, else_branch: Option<ExprId> },
    Block { statements: Box<[Statement]>, tail: Option<ExprId> },
    Loop { body: ExprId },
    Call { callee: ExprId, args: Box<[ExprId]> },
    Match { expr: ExprId, arms: Box<[MatchArm]> },
    // ... 更多表达式类型
}
```

---

### 扩展概念4：source_to_def 映射

**一句话：source_to_def 将源码位置（AST 节点）映射到语义定义（HIR ID）。**

```rust
// IDE 场景：用户点击 "Foo"
//                     ↓ 光标位置
let f: Foo = Foo::new();

// 需要回答：这个 "Foo" 是哪个定义？

// source_to_def 流程：
// 1. 通过光标位置找到 AST 节点
// 2. 查找该 AST 节点对应的 HIR 节点
// 3. 返回 HIR ID（如 StructId(42)）
// 4. 用 HIR ID 获取定义信息
```

---

### 扩展概念5：Ty - HIR 中的类型表示

**一句话：Ty 是 HIR 中类型的统一表示，支持类型推导和 Trait 求解。**

```rust
// hir-ty/src/lib.rs
pub enum TyKind {
    // 基本类型
    Scalar(Scalar),           // i32, bool, char...
    Str,                      // str
    Never,                    // !

    // 复合类型
    Adt(AdtId, Substitution), // 用户定义的类型
    Tuple(Substitution),      // (A, B, C)
    Array(Ty, Const),         // [T; N]
    Slice(Ty),                // [T]
    Ref(Lifetime, Ty, Mutability),  // &T, &mut T
    Raw(Ty, Mutability),      // *const T, *mut T
    FnDef(FnDefId, Substitution),   // 函数类型
    Closure(ClosureId, Substitution), // 闭包

    // 类型参数
    Placeholder(PlaceholderIndex),  // 泛型参数 T
    BoundVar(DebruijnIndex, usize), // 绑定变量

    // 推导相关
    InferenceVar(InferenceVar),  // 待推导的类型
    Unknown,                     // 无法推导
}
```

---

## 4. 【最小可用】

掌握以下内容，就能理解 rust-analyzer 的 HIR：

### 4.1 理解 HIR 的三个层次

```
源码      →    ItemTree    →    DefMap     →    Body
(text)         (项摘要)         (名称解析)       (表达式)

fn foo() {}    Function{foo}   foo: Fn(0)     Expr::Block{}
struct Bar;    Struct{Bar}     Bar: Struct(0)  -
```

### 4.2 理解脱糖

```rust
// 语法糖
for x in iter { body }

// 脱糖后的 HIR
loop {
    match IntoIterator::into_iter(iter).next() {
        Some(x) => body,
        None => break,
    }
}

// 所有循环在 HIR 中都是 loop + match
```

### 4.3 理解 ID 系统

```rust
// HIR 使用 ID 而不是引用
// 这样可以存储在数据库中，支持增量计算

FunctionId      // 函数的唯一标识
StructId        // 结构体的唯一标识
ExprId          // 表达式的唯一标识（在 Body 内）
PatId           // 模式的唯一标识（在 Body 内）

// 使用 ID 查询
let func: Function = db.function_data(func_id);
let body: Body = db.body(func_id);
```

### 4.4 理解 source_map

```rust
// BodySourceMap 建立 HIR 和源码的双向映射
// 用于 IDE 功能

// 源码位置 → HIR
let expr_id = source_map.node_expr(ast_expr)?;

// HIR → 源码位置
let ast_ptr = source_map.expr_syntax(expr_id)?;
```

**这些知识足以：**
- 理解 rust-analyzer 如何表示代码的语义
- 知道类型推导的输入是什么（Body + DefMap）
- 理解 IDE 功能如何找到定义

---

## 5. 【类比理解】

### 类比1：HIR = Virtual DOM 🎨

**相似性：** 都是中间表示，简化后续处理

```javascript
// React：JSX → Virtual DOM → 实际 DOM

// JSX（语法多样）
<div className="box">
    {items.map(i => <Item key={i.id} data={i} />)}
</div>

// Virtual DOM（统一表示）
{
    type: 'div',
    props: { className: 'box' },
    children: [
        { type: Item, props: { key: 1, data: item1 } },
        { type: Item, props: { key: 2, data: item2 } },
    ]
}

// 实际 DOM 操作只需处理 Virtual DOM 结构
```

```rust
// rust-analyzer：源码 → HIR → 类型推导

// 源码（语法多样）
for x in items { process(x); }

// HIR（统一表示）
Expr::Loop {
    body: Expr::Match {
        scrutinee: Expr::Call(next),
        arms: [...]
    }
}

// 类型推导只需处理 HIR 结构
```

---

### 类比2：脱糖 = Babel 转译 📐

**相似性：** 把高级语法转换为基本语法

```javascript
// Babel：ES6+ → ES5

// ES6+ 语法糖
const fn = async () => {
    const result = await fetch(url);
    return result.json();
};

// Babel 转译后
var fn = function() {
    return __awaiter(this, void 0, void 0, function* () {
        var result = yield fetch(url);
        return result.json();
    });
};

// 执行引擎只需处理基本语法
```

```rust
// rust-analyzer：语法糖 → HIR

// Rust 语法糖
async fn fetch() -> Result<Data, Error> {
    let resp = client.get(url).await?;
    Ok(resp.json().await?)
}

// HIR 脱糖后（简化）
fn fetch() -> impl Future<Output = Result<Data, Error>> {
    async_block {
        let resp = match client.get(url).await {
            Ok(v) => v,
            Err(e) => return Err(e.into()),
        };
        Ok(match resp.json().await {
            Ok(v) => v,
            Err(e) => return Err(e.into()),
        })
    }
}
```

---

### 类比3：DefMap = 模块依赖图 🔗

**相似性：** 描述模块结构和名称导出

```javascript
// JavaScript 模块系统
// package.json + import/export

// src/index.js
export { foo } from './foo';
export { Bar } from './bar';

// src/foo.js
export function foo() {}

// 模块解析器需要知道：
// - 'foo' 导出自哪个文件？
// - './foo' 解析到什么路径？
```

```rust
// Rust 模块系统
// DefMap 描述

mod foo {
    pub fn foo() {}
}

mod bar {
    pub struct Bar;
}

pub use foo::foo;
pub use bar::Bar;

// DefMap 回答：
// - crate::foo 在哪个 ModuleId？
// - pub use 重导出指向哪里？
```

---

### 类比4：Body = 组件的 render 函数 🧩

**相似性：** 描述"计算逻辑"的结构化表示

```javascript
// React 组件的 render 函数
function Counter({ initial }) {
    const [count, setCount] = useState(initial);

    return (
        <div>
            <span>{count}</span>
            <button onClick={() => setCount(count + 1)}>+</button>
        </div>
    );
}

// 对应的 Virtual DOM 结构描述了渲染逻辑
```

```rust
// Rust 函数的 Body
fn counter(initial: i32) -> Element {
    let count = use_state(initial);

    div([
        span(count.get()),
        button("+", || count.set(count.get() + 1)),
    ])
}

// Body 结构描述了计算逻辑
Body {
    params: [initial],
    body_expr: Expr::Call {
        callee: div,
        args: [Expr::Array([...])]
    }
}
```

---

### 类比5：ItemTree = package.json 📦

**相似性：** 模块的元信息，不包含实现细节

```javascript
// package.json - 只有元信息，没有代码
{
    "name": "my-package",
    "exports": {
        "./foo": "./src/foo.js",
        "./bar": "./src/bar.js"
    },
    "main": "./src/index.js"
}

// 模块解析器只需 package.json 就能知道模块结构
// 不需要读取实际代码
```

```rust
// ItemTree - 只有签名，没有函数体
ItemTree {
    functions: [
        Function { name: "foo", params: [...], ret: ... },
        Function { name: "bar", params: [...], ret: ... },
    ],
    structs: [...],
}

// DefMap 只需 ItemTree 就能构建模块结构
// 不需要解析函数体
```

---

### 类比总结表

| HIR 概念 | 前端类比 | 相似点 |
|---------|---------|--------|
| HIR | Virtual DOM | 简化后续处理的中间表示 |
| 脱糖 | Babel 转译 | 高级语法 → 基本语法 |
| DefMap | 模块依赖图 | 描述模块结构和名称解析 |
| Body | render 函数 | 描述计算逻辑的结构 |
| ItemTree | package.json | 元信息，不含实现 |
| source_to_def | React DevTools | 源码位置 ↔ 语义实体 |

---

## 6. 【反直觉点】

### 误区1："HIR 和 AST 是一回事" ❌

**为什么错？**
- AST 保留所有语法细节，HIR 脱糖为统一形式
- AST 没有名称解析，HIR 已完成解析
- AST 没有类型信息，HIR 可以附着类型

**为什么人们容易这样错？**
因为两者都是"树形的代码表示"，看起来很像。

**正确理解：**

```rust
// 源码
for x in items {
    println!("{}", x);
}

// AST（保留语法细节）
ForExpr {
    pattern: IdentPat { name: "x" },
    iterable: PathExpr { path: "items" },
    body: BlockExpr { ... }
}

// HIR（脱糖 + 名称解析）
Expr::Loop {
    body: Expr::Match {
        scrutinee: Expr::MethodCall {
            receiver: Expr::Path { def: LocalVar(items#0) },
            method: MethodId(Iterator::next),
        },
        arms: [
            MatchArm {
                pattern: Pat::TupleStruct {
                    path: Option::Some,
                    fields: [Pat::Bind(x#1)]
                },
                body: ...
            },
            MatchArm {
                pattern: Pat::Path(Option::None),
                body: Expr::Break
            }
        ]
    }
}
```

**关键区别：**

| 特性 | AST | HIR |
|-----|-----|-----|
| 语法糖 | 保留 | 脱糖 |
| 名称解析 | 无 | 已完成 |
| 类型信息 | 无 | 可附着 |
| 格式信息 | 保留 | 丢弃 |
| 注释 | 保留 | 丢弃 |

---

### 误区2："修改函数体会影响整个模块的分析" ❌

**为什么错？**
- ItemTree 不包含函数体，只记录签名
- 修改函数体不会让 ItemTree 失效
- DefMap 依赖 ItemTree，也不会失效
- 只有该函数的 Body 和类型推导需要重做

**为什么人们容易这样错？**
因为直觉上认为"修改代码 = 全部重新分析"。

**正确理解：**

```
场景：修改函数 foo 的实现

┌─────────────────────────────────────────────────────────────┐
│                      分析层次                                │
├─────────────────────────────────────────────────────────────┤
│  ItemTree(file)  → 不变（只记录签名）                        │
│       ↓                                                      │
│  DefMap(crate)   → 不变（依赖 ItemTree）                     │
│       ↓                                                      │
│  Body(foo)       → 重新构建！（函数体变了）                   │
│       ↓                                                      │
│  Infer(foo)      → 重新推导！（依赖 Body）                   │
│                                                              │
│  Body(bar)       → 不变（其他函数不受影响）                   │
│  Infer(bar)      → 不变                                      │
└─────────────────────────────────────────────────────────────┘
```

**这个设计的意义：**
- 用户编辑函数实现是最常见的操作
- 如果每次都重建 DefMap，会非常慢
- ItemTree 不含函数体正是为了这个优化

---

### 误区3："一个源码位置只对应一个 HIR 节点" ❌

**为什么错？**
- 宏展开可能让一个源码位置生成多个 HIR 节点
- cfg 条件编译可能有多个分支
- 同一个语法位置在不同上下文有不同语义

**为什么人们容易这样错？**
因为通常一行代码对应一个意思，忽略了宏和条件编译。

**正确理解：**

```rust
// 宏展开：一对多
macro_rules! make_fn {
    ($name:ident) => { fn $name() {} };
}

make_fn!(foo);  // 源码 1 个位置
make_fn!(bar);  // 但展开后有 foo, bar 两个函数定义

// cfg 条件编译：多选一
#[cfg(target_os = "windows")]
fn platform() -> &'static str { "windows" }

#[cfg(target_os = "linux")]
fn platform() -> &'static str { "linux" }

// 同一个 "platform" 可能指向不同定义

// 泛型实例化：一对多
fn generic<T>(x: T) -> T { x }

generic(1);    // generic::<i32>
generic("a");  // generic::<&str>
// 同一个函数定义，多个具体类型
```

**source_to_def 的复杂性：**
```rust
// 不是简单的 1:1 映射
fn source_to_def(position: TextPosition) -> Option<Vec<DefId>> {
    // 可能返回多个定义！
    // - 宏展开的多个实例
    // - 条件编译的多个分支
    // - 泛型的多个实例化
}
```

---

## 7. 【实战代码】

```rust
//! HIR 设计模拟
//! 展示脱糖、名称解析和 Body 结构

use std::collections::HashMap;

// ===== 1. ID 类型 =====

#[derive(Debug, Clone, Copy, Hash, Eq, PartialEq)]
struct FunctionId(u32);

#[derive(Debug, Clone, Copy, Hash, Eq, PartialEq)]
struct StructId(u32);

#[derive(Debug, Clone, Copy, Hash, Eq, PartialEq)]
struct LocalId(u32);  // 局部变量 ID

#[derive(Debug, Clone, Copy, Hash, Eq, PartialEq)]
struct ExprId(u32);

#[derive(Debug, Clone, Copy, Hash, Eq, PartialEq)]
struct PatId(u32);

// ===== 2. ItemTree =====

/// 函数签名（不含函数体）
#[derive(Debug, Clone)]
struct FunctionData {
    name: String,
    params: Vec<(String, String)>,  // (name, type)
    return_type: String,
}

/// 结构体定义
#[derive(Debug, Clone)]
struct StructData {
    name: String,
    fields: Vec<(String, String)>,  // (name, type)
}

/// 文件的 ItemTree
#[derive(Debug, Default)]
struct ItemTree {
    functions: HashMap<FunctionId, FunctionData>,
    structs: HashMap<StructId, StructData>,
}

// ===== 3. DefMap =====

/// 定义类型
#[derive(Debug, Clone)]
enum Definition {
    Function(FunctionId),
    Struct(StructId),
    Local(LocalId),
}

/// 模块作用域
#[derive(Debug, Default)]
struct ModuleScope {
    names: HashMap<String, Definition>,
}

/// 简化的 DefMap
#[derive(Debug, Default)]
struct DefMap {
    scope: ModuleScope,
}

impl DefMap {
    fn resolve(&self, name: &str) -> Option<&Definition> {
        self.scope.names.get(name)
    }

    fn insert(&mut self, name: String, def: Definition) {
        self.scope.names.insert(name, def);
    }
}

// ===== 4. Body（表达式表示）=====

/// 表达式
#[derive(Debug, Clone)]
enum Expr {
    /// 字面量
    Literal(Literal),
    /// 路径引用（已解析）
    Path(Definition),
    /// 二元操作
    BinaryOp { lhs: ExprId, op: BinaryOp, rhs: ExprId },
    /// 函数调用
    Call { callee: ExprId, args: Vec<ExprId> },
    /// 代码块
    Block { stmts: Vec<Statement>, tail: Option<ExprId> },
    /// 条件表达式
    If { condition: ExprId, then_branch: ExprId, else_branch: Option<ExprId> },
    /// 循环（脱糖后的统一形式）
    Loop { body: ExprId },
    /// Match 表达式
    Match { scrutinee: ExprId, arms: Vec<MatchArm> },
    /// Break
    Break,
    /// 方法调用
    MethodCall { receiver: ExprId, method: String, args: Vec<ExprId> },
}

#[derive(Debug, Clone)]
enum Literal {
    Int(i64),
    Bool(bool),
    String(String),
}

#[derive(Debug, Clone)]
enum BinaryOp {
    Add, Sub, Mul, Div,
    Eq, Ne, Lt, Le, Gt, Ge,
}

#[derive(Debug, Clone)]
enum Statement {
    Let { pat: PatId, initializer: ExprId },
    Expr(ExprId),
}

#[derive(Debug, Clone)]
struct MatchArm {
    pattern: PatId,
    body: ExprId,
}

/// 模式
#[derive(Debug, Clone)]
enum Pattern {
    Bind(String, LocalId),  // let x = ...
    Literal(Literal),
    Wildcard,
    Variant { name: String, fields: Vec<PatId> },
}

/// 函数体
#[derive(Debug)]
struct Body {
    exprs: Vec<Expr>,      // Arena<Expr>
    pats: Vec<Pattern>,    // Arena<Pat>
    params: Vec<PatId>,
    body_expr: ExprId,
}

impl Body {
    fn new() -> Self {
        Self {
            exprs: Vec::new(),
            pats: Vec::new(),
            params: Vec::new(),
            body_expr: ExprId(0),
        }
    }

    fn alloc_expr(&mut self, expr: Expr) -> ExprId {
        let id = ExprId(self.exprs.len() as u32);
        self.exprs.push(expr);
        id
    }

    fn alloc_pat(&mut self, pat: Pattern) -> PatId {
        let id = PatId(self.pats.len() as u32);
        self.pats.push(pat);
        id
    }

    fn expr(&self, id: ExprId) -> &Expr {
        &self.exprs[id.0 as usize]
    }

    fn pat(&self, id: PatId) -> &Pattern {
        &self.pats[id.0 as usize]
    }
}

// ===== 5. 脱糖示例 =====

/// 将 for 循环脱糖为 loop + match
fn desugar_for_loop(
    body: &mut Body,
    def_map: &mut DefMap,
    iter_var: &str,
    loop_var: &str,
    loop_body: ExprId,
) -> ExprId {
    // for x in iter { body }
    // 脱糖为:
    // {
    //     let mut __iter = IntoIterator::into_iter(iter);
    //     loop {
    //         match Iterator::next(&mut __iter) {
    //             Some(x) => body,
    //             None => break,
    //         }
    //     }
    // }

    // 1. 创建迭代器变量
    let iter_local = LocalId(def_map.scope.names.len() as u32);
    def_map.insert("__iter".to_string(), Definition::Local(iter_local));
    let iter_pat = body.alloc_pat(Pattern::Bind("__iter".to_string(), iter_local));

    // 模拟 iter 变量的引用
    let iter_ref = if let Some(Definition::Local(id)) = def_map.resolve(iter_var) {
        body.alloc_expr(Expr::Path(Definition::Local(*id)))
    } else {
        body.alloc_expr(Expr::Literal(Literal::Int(0)))  // fallback
    };

    // 2. into_iter 调用
    let into_iter = body.alloc_expr(Expr::MethodCall {
        receiver: iter_ref,
        method: "into_iter".to_string(),
        args: vec![],
    });

    // 3. let __iter = ...
    let let_iter = Statement::Let { pat: iter_pat, initializer: into_iter };

    // 4. 创建循环变量
    let loop_local = LocalId(def_map.scope.names.len() as u32);
    def_map.insert(loop_var.to_string(), Definition::Local(loop_local));
    let loop_pat = body.alloc_pat(Pattern::Bind(loop_var.to_string(), loop_local));

    // 5. Some(x) 模式
    let some_pat = body.alloc_pat(Pattern::Variant {
        name: "Some".to_string(),
        fields: vec![loop_pat],
    });

    // 6. None 模式
    let none_pat = body.alloc_pat(Pattern::Variant {
        name: "None".to_string(),
        fields: vec![],
    });

    // 7. break 表达式
    let break_expr = body.alloc_expr(Expr::Break);

    // 8. iter.next() 调用
    let iter_path = body.alloc_expr(Expr::Path(Definition::Local(iter_local)));
    let next_call = body.alloc_expr(Expr::MethodCall {
        receiver: iter_path,
        method: "next".to_string(),
        args: vec![],
    });

    // 9. match 表达式
    let match_expr = body.alloc_expr(Expr::Match {
        scrutinee: next_call,
        arms: vec![
            MatchArm { pattern: some_pat, body: loop_body },
            MatchArm { pattern: none_pat, body: break_expr },
        ],
    });

    // 10. loop 表达式
    let loop_expr = body.alloc_expr(Expr::Loop { body: match_expr });

    // 11. 外层 block
    body.alloc_expr(Expr::Block {
        stmts: vec![let_iter],
        tail: Some(loop_expr),
    })
}

// ===== 6. 打印 HIR =====

fn print_expr(body: &Body, expr_id: ExprId, indent: usize) {
    let prefix = "  ".repeat(indent);
    match body.expr(expr_id) {
        Expr::Literal(lit) => {
            println!("{}Literal({:?})", prefix, lit);
        }
        Expr::Path(def) => {
            println!("{}Path({:?})", prefix, def);
        }
        Expr::BinaryOp { lhs, op, rhs } => {
            println!("{}BinaryOp({:?})", prefix, op);
            print_expr(body, *lhs, indent + 1);
            print_expr(body, *rhs, indent + 1);
        }
        Expr::Call { callee, args } => {
            println!("{}Call", prefix);
            println!("{}  callee:", prefix);
            print_expr(body, *callee, indent + 2);
            println!("{}  args:", prefix);
            for arg in args {
                print_expr(body, *arg, indent + 2);
            }
        }
        Expr::Block { stmts, tail } => {
            println!("{}Block", prefix);
            for stmt in stmts {
                match stmt {
                    Statement::Let { pat, initializer } => {
                        println!("{}  Let({:?})", prefix, body.pat(*pat));
                        print_expr(body, *initializer, indent + 2);
                    }
                    Statement::Expr(e) => {
                        print_expr(body, *e, indent + 1);
                    }
                }
            }
            if let Some(t) = tail {
                println!("{}  tail:", prefix);
                print_expr(body, *t, indent + 2);
            }
        }
        Expr::If { condition, then_branch, else_branch } => {
            println!("{}If", prefix);
            println!("{}  condition:", prefix);
            print_expr(body, *condition, indent + 2);
            println!("{}  then:", prefix);
            print_expr(body, *then_branch, indent + 2);
            if let Some(eb) = else_branch {
                println!("{}  else:", prefix);
                print_expr(body, *eb, indent + 2);
            }
        }
        Expr::Loop { body: loop_body } => {
            println!("{}Loop", prefix);
            print_expr(body, *loop_body, indent + 1);
        }
        Expr::Match { scrutinee, arms } => {
            println!("{}Match", prefix);
            println!("{}  scrutinee:", prefix);
            print_expr(body, *scrutinee, indent + 2);
            println!("{}  arms:", prefix);
            for arm in arms {
                println!("{}    pattern: {:?}", prefix, body.pat(arm.pattern));
                print_expr(body, arm.body, indent + 3);
            }
        }
        Expr::Break => {
            println!("{}Break", prefix);
        }
        Expr::MethodCall { receiver, method, args } => {
            println!("{}MethodCall({})", prefix, method);
            println!("{}  receiver:", prefix);
            print_expr(body, *receiver, indent + 2);
            if !args.is_empty() {
                println!("{}  args:", prefix);
                for arg in args {
                    print_expr(body, *arg, indent + 2);
                }
            }
        }
    }
}

// ===== 7. 演示 =====

fn main() {
    println!("=== HIR 设计模拟 ===\n");

    // 1. 创建 ItemTree
    println!("--- 1. ItemTree（项摘要）---");
    let mut item_tree = ItemTree::default();

    let fn_id = FunctionId(0);
    item_tree.functions.insert(fn_id, FunctionData {
        name: "process_items".to_string(),
        params: vec![("items".to_string(), "Vec<i32>".to_string())],
        return_type: "i32".to_string(),
    });

    println!("Function: {:?}", item_tree.functions.get(&fn_id));

    // 2. 创建 DefMap
    println!("\n--- 2. DefMap（名称解析）---");
    let mut def_map = DefMap::default();

    // 添加函数定义
    def_map.insert("process_items".to_string(), Definition::Function(fn_id));

    // 添加参数
    let items_local = LocalId(0);
    def_map.insert("items".to_string(), Definition::Local(items_local));

    println!("Scope: {:?}", def_map.scope.names);

    // 3. 构建 Body（展示脱糖）
    println!("\n--- 3. Body 构建（for 循环脱糖）---");
    let mut body = Body::new();

    // 模拟: for x in items { x * 2 }

    // 先创建循环体
    let x_local = LocalId(100);  // 临时 ID，脱糖时会更新
    let x_ref = body.alloc_expr(Expr::Path(Definition::Local(x_local)));
    let two = body.alloc_expr(Expr::Literal(Literal::Int(2)));
    let multiply = body.alloc_expr(Expr::BinaryOp {
        lhs: x_ref,
        op: BinaryOp::Mul,
        rhs: two,
    });

    // 脱糖 for 循环
    let desugared = desugar_for_loop(
        &mut body,
        &mut def_map,
        "items",  // 迭代器变量名
        "x",      // 循环变量名
        multiply, // 循环体
    );

    body.body_expr = desugared;

    println!("\n脱糖后的 HIR 结构:");
    println!("for x in items {{ x * 2 }}");
    println!("↓ 脱糖为 ↓");
    print_expr(&body, body.body_expr, 0);

    // 4. 展示名称解析结果
    println!("\n--- 4. 名称解析结果 ---");
    println!("解析 'items': {:?}", def_map.resolve("items"));
    println!("解析 'x': {:?}", def_map.resolve("x"));
    println!("解析 '__iter': {:?}", def_map.resolve("__iter"));
    println!("解析 'unknown': {:?}", def_map.resolve("unknown"));

    // 5. 展示 ItemTree 不含函数体的优势
    println!("\n--- 5. ItemTree 设计优势 ---");
    println!("ItemTree 只包含:");
    println!("  - 函数名: {}", item_tree.functions.get(&fn_id).unwrap().name);
    println!("  - 参数: {:?}", item_tree.functions.get(&fn_id).unwrap().params);
    println!("  - 返回类型: {}", item_tree.functions.get(&fn_id).unwrap().return_type);
    println!("  - 函数体: 不包含！");
    println!("\n这意味着:");
    println!("  - 修改函数实现不会让 ItemTree 失效");
    println!("  - DefMap 依赖 ItemTree，也不会失效");
    println!("  - 只有该函数的 Body 需要重建");

    println!("\n=== 演示完成 ===");
}
```

**运行输出示例：**

```
=== HIR 设计模拟 ===

--- 1. ItemTree（项摘要）---
Function: Some(FunctionData { name: "process_items", params: [("items", "Vec<i32>")], return_type: "i32" })

--- 2. DefMap（名称解析）---
Scope: {"process_items": Function(FunctionId(0)), "items": Local(LocalId(0))}

--- 3. Body 构建（for 循环脱糖）---

脱糖后的 HIR 结构:
for x in items { x * 2 }
↓ 脱糖为 ↓
Block
  Let(Bind("__iter", LocalId(1)))
    MethodCall(into_iter)
      receiver:
        Path(Local(LocalId(0)))
  tail:
    Loop
      Match
        scrutinee:
          MethodCall(next)
            receiver:
              Path(Local(LocalId(1)))
        arms:
          pattern: Variant { name: "Some", fields: [PatId(1)] }
            BinaryOp(Mul)
              Path(Local(LocalId(100)))
              Literal(Int(2))
          pattern: Variant { name: "None", fields: [] }
            Break

--- 4. 名称解析结果 ---
解析 'items': Some(Local(LocalId(0)))
解析 'x': Some(Local(LocalId(2)))
解析 '__iter': Some(Local(LocalId(1)))
解析 'unknown': None

--- 5. ItemTree 设计优势 ---
ItemTree 只包含:
  - 函数名: process_items
  - 参数: [("items", "Vec<i32>")]
  - 返回类型: i32
  - 函数体: 不包含！

这意味着:
  - 修改函数实现不会让 ItemTree 失效
  - DefMap 依赖 ItemTree，也不会失效
  - 只有该函数的 Body 需要重建

=== 演示完成 ===
```

---

## 8. 【面试必问】

### 问题1："什么是 HIR？它和 AST 有什么区别？"

**普通回答（❌ 不出彩）：**
"HIR 是高级中间表示，AST 是抽象语法树，HIR 更高级一些。"

**出彩回答（✅ 推荐）：**

> **HIR 是 rust-analyzer 的语义表示层，和 AST 有三个核心区别：**
>
> **1. 脱糖：**
> ```rust
> // AST 保留语法糖
> for x in items { body }
>
> // HIR 脱糖为基本形式
> loop { match iter.next() { Some(x) => body, None => break } }
> ```
> 这让类型推导只需处理少数基本结构。
>
> **2. 名称解析：**
> ```rust
> // AST：只有名字字符串
> PathExpr { name: "foo" }
>
> // HIR：已解析到具体定义
> Expr::Path { def: FunctionId(42) }
> ```
> 这让跳转定义、重命名等功能变得简单。
>
> **3. 类型附着：**
> ```rust
> // AST：没有类型信息
> // HIR：可以查询每个表达式的类型
> let ty = db.type_of_expr(expr_id);
> ```
>
> **在 rust-analyzer 中的应用：**
> - AST（syntax crate）：保留格式，用于代码格式化、语法高亮
> - HIR（hir crate）：语义分析，用于类型推导、代码补全、跳转定义
>
> **一句话总结：AST 面向语法，HIR 面向语义。**

**为什么这个回答出彩？**
1. ✅ 结构清晰：三个核心区别
2. ✅ 有代码示例：直观展示差异
3. ✅ 联系应用：说明各自用途
4. ✅ 有总结：面向语法 vs 面向语义

---

### 问题2："ItemTree 为什么不包含函数体？"

**普通回答（❌ 不出彩）：**
"为了节省内存，函数体比较大。"

**出彩回答（✅ 推荐）：**

> **ItemTree 不包含函数体是为了增量计算优化：**
>
> **问题场景：**
> 用户最常做的操作是修改函数实现（不改签名）。如果 ItemTree 包含函数体：
> ```
> 修改函数体 → ItemTree 变化 → DefMap 失效 → 整个模块重新分析
> ```
>
> **ItemTree 设计的效果：**
> ```
> 修改函数体 → ItemTree 不变 → DefMap 不变 → 只重做该函数的类型检查
> ```
>
> **依赖关系：**
> ```
> ItemTree (签名)
>     ↓
> DefMap (名称解析)
>     ↓
> Body (函数体)  ← 只有这一层受影响！
>     ↓
> InferenceResult (类型推导)
> ```
>
> **实际效果：**
> - 修改函数实现：毫秒级响应
> - 修改函数签名：需要重建依赖该签名的分析
> - 用户体验大大提升
>
> **这体现了 rust-analyzer 的核心设计理念：为最常见的操作优化。**

**为什么这个回答出彩？**
1. ✅ 说明设计动机：增量计算优化
2. ✅ 对比有/无函数体的影响
3. ✅ 展示依赖关系
4. ✅ 联系用户体验

---

## 9. 【化骨绵掌】

### 卡片1：直觉理解 - HIR 是什么 🎯

**一句话：** HIR 是代码的"理解"，知道每个名字指向谁、每个表达式是什么类型。

**类比：**
```javascript
// 像 React 的 Virtual DOM
// 把 JSX 语法多样性统一为 createElement 结构
```

**应用：** 类型推导、代码补全、跳转定义都基于 HIR。

---

### 卡片2：核心概念 - 脱糖 📐

**一句话：** 把语法糖展开为基本形式，减少后续处理的复杂度。

**示例：**
```rust
// for 循环脱糖
for x in iter { body }
// ↓
loop { match iter.next() { Some(x) => body, None => break } }
```

**应用：** 类型推导器只需处理 loop/match/call 等基本表达式。

---

### 卡片3：核心概念 - ItemTree 🌳

**一句话：** 文件的"目录"，只记录有什么项，不记录实现细节。

**内容：**
```rust
ItemTree {
    functions: [{ name, params, return_type }],
    structs: [{ name, fields }],
    // 没有函数体！
}
```

**应用：** 修改函数实现不会让 ItemTree 失效。

---

### 卡片4：核心概念 - DefMap 🗺️

**一句话：** 模块结构图，回答"这个名字是什么"。

**功能：**
```rust
def_map.resolve("foo")  // → FunctionId(42)
def_map.resolve("Bar")  // → StructId(7)
```

**应用：** 跳转定义、重命名、补全都依赖 DefMap。

---

### 卡片5：核心概念 - Body 🏋️

**一句话：** 函数体的表达式树，是类型推导的输入。

**结构：**
```rust
Body {
    exprs: Arena<Expr>,    // 所有表达式
    pats: Arena<Pat>,      // 所有模式
    body_expr: ExprId,     // 入口表达式
}
```

**应用：** 类型推导遍历 Body，为每个表达式推导类型。

---

### 卡片6：工作流程 - HIR 构建 🔧

**一句话：** 源码 → ItemTree → DefMap → Body，逐层构建。

**流程：**
```
parse(file) → ItemTree(file) → DefMap(crate) → Body(fn)
   语法树       项摘要          名称解析        函数体
```

**应用：** 每层都是 Salsa 查询，增量更新。

---

### 卡片7：对比 - HIR vs AST 🆚

**一句话：** AST 面向语法（保留格式），HIR 面向语义（已解析类型）。

**对比：**

| 特性 | AST | HIR |
|-----|-----|-----|
| 语法糖 | 保留 | 脱糖 |
| 名称 | 字符串 | 已解析 ID |
| 类型 | 无 | 可附着 |
| 用途 | 格式化 | 分析 |

**应用：** 语法高亮用 AST，代码补全用 HIR。

---

### 卡片8：优化技巧 - 分离 ItemTree 和 Body 📋

**一句话：** ItemTree 不含函数体，修改实现不影响模块结构。

**效果：**
```
修改函数实现:
  ItemTree → 不变 ✓
  DefMap   → 不变 ✓
  Body     → 重建 ✗
```

**应用：** 这就是为什么改函数实现响应很快。

---

### 卡片9：复杂性 - 宏和 cfg 🔀

**一句话：** 宏展开和 cfg 导致一对多映射，source_to_def 处理这种复杂性。

**示例：**
```rust
macro_rules! make { ($n:ident) => { fn $n() {} } }
make!(foo);  // 一个宏调用
make!(bar);  // 展开为多个函数
```

**应用：** IDE 需要处理"点击宏生成的代码"的情况。

---

### 卡片10：总结与实践 🚀

**一句话：** HIR 是 rust-analyzer 语义分析的核心，理解它就理解了 IDE 功能的基础。

**实践指南：**
```rust
// 在 rust-analyzer 源码中
let item_tree = db.item_tree(file_id);     // 项摘要
let def_map = db.crate_def_map(krate);     // 名称解析
let body = db.body(fn_id);                 // 函数体
let infer = db.infer(fn_id);               // 类型推导
```

**延伸学习：**
1. 语义数据库 → 04_语义数据库（HIR 的存储和查询）
2. hir-def crate → DefMap、ItemTree 实现
3. hir-ty crate → 类型推导实现

---

## 10. 【一句话总结】

**HIR 是 rust-analyzer 的高级中间表示，通过脱糖将语法多样性统一为语义一致性，通过 ItemTree 隔离函数体变化实现增量优化，通过 DefMap 完成名称解析，是类型推导和所有 IDE 功能的语义基础。**

---

## 附录

### 学习检查清单

- [ ] 能解释 HIR 和 AST 的区别
- [ ] 理解脱糖的作用（for/while/? 等）
- [ ] 知道 ItemTree 的内容和设计意图
- [ ] 理解 DefMap 的作用（名称解析）
- [ ] 知道 Body 的结构（exprs, pats, body_expr）
- [ ] 理解为什么 ItemTree 不包含函数体

### 下一步学习

1. **语义数据库** - 理解 HIR 如何存储和查询
2. **hir-def 源码** - 深入 ItemTree 和 DefMap 实现
3. **hir-ty 源码** - 理解类型推导如何使用 HIR

### 参考资源

- [rust-analyzer HIR 文档](https://rust-analyzer.github.io/dev/guide.html#hir)
- [hir-def crate 源码](https://github.com/rust-lang/rust-analyzer/tree/master/crates/hir-def)
- [HIR 设计讨论](https://rust-analyzer.github.io/blog/2020/09/16/chalky-days.html)

---

**版本：** v1.0
**最后更新：** 2026-01-09
**知识点编号：** 04_rust-analyzer架构/03

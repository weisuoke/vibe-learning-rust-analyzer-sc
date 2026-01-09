# AST 设计 (Abstract Syntax Tree)

> rust-analyzer 源码学习 - 编译器前端知识点 #03

---

## 1. 【30字核心】

**AST 是源代码的树形抽象表示，舍弃语法细节（空白、注释、括号）只保留语义结构，是编译器理解代码含义的基础。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题

### AST 设计的第一性原理 🎯

#### 1. 最基础的定义

**AST = 代码的结构化表示（只保留语义相关信息）**

仅此而已！没有更基础的了。

```
源代码:
let x = (1 + 2) * 3;  // 计算结果

         ↓ AST

LetStmt {
    name: "x",
    value: BinaryExpr {
        op: Mul,
        left: BinaryExpr {
            op: Add,
            left: Number(1),
            right: Number(2),
        },
        right: Number(3),
    }
}

// 注意：括号消失了！因为优先级已体现在树结构中
// 注释消失了！因为它不影响语义
// 空白消失了！因为它不影响语义
```

#### 2. 为什么需要 AST？

**核心问题：如何让程序能够"理解"和"操作"代码？**

想象一个场景：
```rust
// 你想实现一个功能：找出所有未使用的变量
// 源代码是字符串，无法直接分析
// CST 太复杂，包含了空白、注释等干扰信息
// AST 恰到好处：只有语义信息，结构清晰
```

**AST vs 其他表示形式：**

| 表示形式 | 适合场景 | 不适合场景 |
|---------|---------|----------|
| 源代码字符串 | 显示、存储 | 分析、转换 |
| Token 序列 | 词法分析后 | 理解代码结构 |
| CST | 格式化、语法高亮 | 语义分析（太复杂） |
| **AST** | **语义分析、代码转换** | 还原源码格式 |
| HIR/MIR | 更深层的语义分析 | 简单查询 |

#### 3. AST 设计的三层价值

##### 价值1：支持代码分析
```rust
// 用 AST 可以轻松实现：
// - 找出所有函数调用
// - 统计变量使用次数
// - 检测未使用的代码

fn find_function_calls(node: &Expr) -> Vec<String> {
    match node {
        Expr::Call { func, .. } => vec![func.name.clone()],
        Expr::Binary { left, right, .. } => {
            let mut calls = find_function_calls(left);
            calls.extend(find_function_calls(right));
            calls
        }
        // ...
    }
}
```

##### 价值2：支持代码转换
```rust
// 用 AST 可以实现：
// - 重命名变量
// - 提取函数
// - 自动修复代码问题

fn rename_variable(node: &mut Expr, old: &str, new: &str) {
    match node {
        Expr::Ident(name) if name == old => *name = new.to_string(),
        Expr::Binary { left, right, .. } => {
            rename_variable(left, old, new);
            rename_variable(right, old, new);
        }
        // ...
    }
}
```

##### 价值3：支持代码生成
```rust
// AST → 源代码（代码生成）
// AST → 字节码（编译）
// AST → 另一种语言（转译）

fn to_js(expr: &Expr) -> String {
    match expr {
        Expr::Number(n) => n.to_string(),
        Expr::Binary { left, op, right } => {
            format!("({} {} {})", to_js(left), op_to_js(op), to_js(right))
        }
        // ...
    }
}
```

#### 4. 从第一性原理推导 rust-analyzer 应用

**推理链：**
```
1. rust-analyzer 需要理解 Rust 代码的语义
   ↓
2. 语义分析需要操作代码结构，而非字符串
   ↓
3. CST 包含太多无关细节（空白、注释）
   ↓
4. 需要 AST 这个"干净"的表示
   ↓
5. rust-analyzer 的选择：CST + 类型安全的 AST 包装
   ↓
6. 底层用 rowan 存储 CST，上层提供 ast 模块访问
```

#### 5. 一句话总结第一性原理

**AST 是代码的"语义骨架"，去除语法糖和格式细节，只保留程序的核心结构。**

---

## 3. 【核心概念】

### 核心概念1：节点类型设计 🏗️

**一句话：AST 节点类型是代码结构的分类系统，每种语法结构对应一种节点类型。**

```rust
// 典型的 AST 节点类型设计

// ===== 表达式 (Expression) =====
#[derive(Debug, Clone)]
pub enum Expr {
    // 字面量
    Literal(Literal),

    // 标识符（变量引用）
    Ident(String),

    // 二元运算
    Binary {
        left: Box<Expr>,
        op: BinOp,
        right: Box<Expr>,
    },

    // 一元运算
    Unary {
        op: UnaryOp,
        expr: Box<Expr>,
    },

    // 函数调用
    Call {
        func: Box<Expr>,
        args: Vec<Expr>,
    },

    // 字段访问
    Field {
        base: Box<Expr>,
        field: String,
    },

    // 方法调用
    MethodCall {
        receiver: Box<Expr>,
        method: String,
        args: Vec<Expr>,
    },

    // 索引访问
    Index {
        base: Box<Expr>,
        index: Box<Expr>,
    },

    // if 表达式
    If {
        condition: Box<Expr>,
        then_branch: Box<Block>,
        else_branch: Option<Box<Expr>>,
    },

    // match 表达式
    Match {
        scrutinee: Box<Expr>,
        arms: Vec<MatchArm>,
    },

    // 块表达式
    Block(Block),

    // 闭包
    Closure {
        params: Vec<Param>,
        body: Box<Expr>,
    },
}

// ===== 语句 (Statement) =====
#[derive(Debug, Clone)]
pub enum Stmt {
    // let 绑定
    Let {
        pattern: Pattern,
        ty: Option<Type>,
        initializer: Option<Expr>,
    },

    // 表达式语句
    Expr(Expr),

    // 空语句（单独的分号）
    Empty,
}

// ===== 项 (Item) =====
#[derive(Debug, Clone)]
pub enum Item {
    // 函数定义
    Fn(Function),

    // 结构体定义
    Struct(Struct),

    // 枚举定义
    Enum(Enum),

    // trait 定义
    Trait(Trait),

    // impl 块
    Impl(Impl),

    // 模块
    Mod(Module),

    // use 声明
    Use(UseTree),
}

#[derive(Debug, Clone)]
pub struct Function {
    pub name: String,
    pub params: Vec<Param>,
    pub return_type: Option<Type>,
    pub body: Option<Block>,
}
```

**节点类型的分类原则：**

```
┌─────────────────────────────────────────────────────┐
│                  AST 节点分类                        │
├─────────────────────────────────────────────────────┤
│  Item（项）                                          │
│  ├── 函数、结构体、枚举、trait、impl、模块            │
│  └── 通常在顶层或模块内部                            │
├─────────────────────────────────────────────────────┤
│  Stmt（语句）                                        │
│  ├── let 绑定、表达式语句、空语句                     │
│  └── 在块内部，有顺序                                │
├─────────────────────────────────────────────────────┤
│  Expr（表达式）                                      │
│  ├── 字面量、运算、调用、if、match、闭包              │
│  └── 计算出一个值                                    │
├─────────────────────────────────────────────────────┤
│  Type（类型）                                        │
│  ├── 路径类型、引用类型、数组类型、函数类型           │
│  └── 描述值的类型                                    │
├─────────────────────────────────────────────────────┤
│  Pattern（模式）                                     │
│  ├── 标识符模式、元组模式、结构体模式                 │
│  └── 用于解构和绑定                                  │
└─────────────────────────────────────────────────────┘
```

**在 rust-analyzer 源码中的应用：**

```rust
// crates/syntax/src/ast/generated/nodes.rs
// rust-analyzer 自动生成 AST 节点类型

// 函数定义的 AST 节点
pub struct Fn {
    pub(crate) syntax: SyntaxNode,
}

impl Fn {
    pub fn name(&self) -> Option<Name> { ... }
    pub fn param_list(&self) -> Option<ParamList> { ... }
    pub fn ret_type(&self) -> Option<RetType> { ... }
    pub fn body(&self) -> Option<BlockExpr> { ... }
}

// 表达式的 AST 节点
pub enum Expr {
    ArrayExpr(ArrayExpr),
    AwaitExpr(AwaitExpr),
    BinExpr(BinExpr),
    BlockExpr(BlockExpr),
    // ... 几十种表达式类型
}
```

---

### 核心概念2：rowan 红绿树 🌲

**一句话：rowan 是 rust-analyzer 使用的 CST 库，通过红绿树设计实现高效的增量解析和内存共享。**

```rust
// 红绿树有两层：
// 1. 绿节点 (GreenNode) - 不可变，可共享，只存数据
// 2. 红节点 (SyntaxNode) - 有父指针，可遍历，按需创建

// ===== 绿节点 =====
// 纯数据，不知道自己的父节点
// 可以被多个红节点共享

struct GreenNode {
    kind: SyntaxKind,      // 节点类型
    width: TextSize,       // 文本宽度
    children: Vec<GreenChild>,  // 子节点
}

// 绿节点的好处：
// 1. 不可变 → 可以安全共享
// 2. 只存数据 → 内存紧凑
// 3. 相同子树可以复用

// ===== 红节点 =====
// 在绿节点上包装，添加位置信息

struct SyntaxNode {
    green: GreenNode,      // 底层绿节点
    parent: Option<SyntaxNode>,  // 父节点
    offset: TextSize,      // 在源码中的偏移
}

// 红节点的好处：
// 1. 可以向上遍历（找父节点）
// 2. 知道自己在源码中的精确位置
// 3. 按需创建，不占用额外内存
```

**为什么叫"红绿树"？**

```
可视化理解：

绿树（底层）：           红树（上层）：
    SourceFile              SourceFile
       |                       |
    Function                Function ← 可以找父节点
      / \                    / \
    Name  Body              Name  Body
           |                       |
         Expr                    Expr ← offset=42

绿树是"原材料"，红树是"加工后的视图"
两棵树共享相同的数据结构
```

**rowan 的增量解析优势：**

```rust
// 编辑前：
fn foo() {
    let x = 1;
    let y = 2;  // 准备修改这行
}

// 编辑后：
fn foo() {
    let x = 1;
    let y = 3;  // 只改了 2 → 3
}

// rowan 的处理：
// 1. 只有 "let y = 3" 这部分需要重新解析
// 2. "fn foo()" 和 "let x = 1" 的绿节点可以复用
// 3. 整棵树通过新旧绿节点组合而成
```

**在 rust-analyzer 源码中的应用：**

```rust
// crates/syntax/src/syntax_node.rs
pub type SyntaxNode = rowan::SyntaxNode<RustLanguage>;
pub type SyntaxToken = rowan::SyntaxToken<RustLanguage>;

// 定义 Rust 语言的特性
pub struct RustLanguage;

impl rowan::Language for RustLanguage {
    type Kind = SyntaxKind;

    fn kind_from_raw(raw: rowan::SyntaxKind) -> SyntaxKind {
        SyntaxKind::from(raw.0)
    }

    fn kind_to_raw(kind: SyntaxKind) -> rowan::SyntaxKind {
        rowan::SyntaxKind(kind.into())
    }
}
```

---

### 核心概念3：类型安全的 AST 包装 🔒

**一句话：rust-analyzer 在 CST 上提供类型安全的 AST 接口，既保留了 CST 的完整性，又提供了方便的语义访问。**

```rust
// 底层：SyntaxNode（CST 节点，通用）
// 上层：ast::Fn, ast::Expr 等（AST 节点，类型安全）

// ===== 从 CST 到 AST 的转换 =====

// CST 节点（无类型，需要手动判断）
let syntax_node: SyntaxNode = ...;
println!("{:?}", syntax_node.kind());  // FN

// AST 节点（有类型，编译器检查）
let fn_node: ast::Fn = ast::Fn::cast(syntax_node)?;
let name = fn_node.name()?;  // 类型安全访问

// ===== AST 节点的实现模式 =====

// 1. 包装 SyntaxNode
pub struct Fn {
    pub(crate) syntax: SyntaxNode,
}

// 2. 实现 cast 方法（验证类型）
impl Fn {
    pub fn cast(syntax: SyntaxNode) -> Option<Self> {
        if syntax.kind() == SyntaxKind::FN {
            Some(Self { syntax })
        } else {
            None
        }
    }
}

// 3. 提供语义访问方法
impl Fn {
    pub fn name(&self) -> Option<Name> {
        // 在子节点中找 NAME 类型的节点
        support::child(&self.syntax)
    }

    pub fn param_list(&self) -> Option<ParamList> {
        support::child(&self.syntax)
    }

    pub fn body(&self) -> Option<BlockExpr> {
        support::child(&self.syntax)
    }

    // 保留访问底层 syntax 的能力
    pub fn syntax(&self) -> &SyntaxNode {
        &self.syntax
    }
}
```

**类型安全的好处：**

```rust
// ❌ 没有类型安全的写法（容易出错）
fn process(node: &SyntaxNode) {
    // 需要手动检查类型
    if node.kind() == SyntaxKind::FN {
        // 需要手动找子节点
        for child in node.children() {
            if child.kind() == SyntaxKind::NAME {
                // ...
            }
        }
    }
}

// ✅ 类型安全的写法（编译器帮你检查）
fn process(fn_node: &ast::Fn) {
    // 编译器保证这是一个函数节点
    if let Some(name) = fn_node.name() {
        // 编译器保证 name 是 Name 类型
        println!("{}", name.text());
    }
}
```

**在 rust-analyzer 源码中的应用：**

```rust
// crates/syntax/src/ast/node_ext.rs
// 扩展 AST 节点的便捷方法

impl ast::Fn {
    pub fn is_async(&self) -> bool {
        self.async_token().is_some()
    }

    pub fn is_unsafe(&self) -> bool {
        self.unsafe_token().is_some()
    }
}

// 使用示例：
fn analyze_function(f: &ast::Fn) {
    let name = f.name().map(|n| n.text().to_string());
    let is_async = f.is_async();
    let params: Vec<_> = f.param_list()
        .map(|p| p.params().collect())
        .unwrap_or_default();
    // ...
}
```

---

### 扩展概念4：访问者模式 (Visitor Pattern)

**遍历 AST 的标准方式：**

```rust
// 定义访问者 trait
trait Visitor {
    fn visit_expr(&mut self, expr: &Expr);
    fn visit_stmt(&mut self, stmt: &Stmt);
    fn visit_item(&mut self, item: &Item);
}

// 默认实现：递归遍历所有子节点
fn walk_expr(visitor: &mut dyn Visitor, expr: &Expr) {
    match expr {
        Expr::Binary { left, right, .. } => {
            visitor.visit_expr(left);
            visitor.visit_expr(right);
        }
        Expr::Call { func, args, .. } => {
            visitor.visit_expr(func);
            for arg in args {
                visitor.visit_expr(arg);
            }
        }
        // ...
    }
}

// 具体访问者：统计函数调用次数
struct CallCounter {
    count: usize,
}

impl Visitor for CallCounter {
    fn visit_expr(&mut self, expr: &Expr) {
        if let Expr::Call { .. } = expr {
            self.count += 1;
        }
        walk_expr(self, expr);  // 继续遍历子节点
    }

    fn visit_stmt(&mut self, _stmt: &Stmt) { }
    fn visit_item(&mut self, _item: &Item) { }
}
```

---

## 4. 【最小可用】

掌握以下内容，就能开始进行 rust-analyzer 源码阅读：

### 4.1 理解 AST 和 CST 的关系

```rust
// rust-analyzer 的分层设计：
//
// CST (SyntaxNode)
//   ↑ cast/wrap
// AST (ast::Fn, ast::Expr, ...)

// 从源码到 AST：
let source = "fn foo() { 42 }";
let parse = SourceFile::parse(source);
let syntax: SyntaxNode = parse.tree().syntax().clone();

// 找到函数节点
for child in syntax.children() {
    if let Some(fn_node) = ast::Fn::cast(child) {
        println!("Function: {:?}", fn_node.name());
    }
}
```

### 4.2 常用的 AST 遍历方法

```rust
// 方法1：直接遍历子节点
for child in syntax_node.children() {
    // 处理每个子节点
}

// 方法2：类型安全的访问
if let Some(fn_def) = ast::Fn::cast(node) {
    let name = fn_def.name();
    let params = fn_def.param_list();
    let body = fn_def.body();
}

// 方法3：递归遍历（preorder）
for node in syntax_node.preorder() {
    // 先序遍历所有节点
}

// 方法4：查找特定类型的后代
for expr in syntax_node.descendants().filter_map(ast::Expr::cast) {
    // 找到所有表达式节点
}
```

### 4.3 关键的 AST 类型

```rust
// rust-analyzer 中最常用的 AST 类型：

// 顶层结构
ast::SourceFile  // 整个文件
ast::Fn          // 函数定义
ast::Struct      // 结构体定义
ast::Impl        // impl 块

// 表达式
ast::Expr        // 表达式（枚举）
ast::BinExpr     // 二元表达式
ast::CallExpr    // 函数调用
ast::PathExpr    // 路径表达式
ast::BlockExpr   // 块表达式

// 语句
ast::Stmt        // 语句（枚举）
ast::LetStmt     // let 语句
ast::ExprStmt    // 表达式语句

// 类型
ast::Type        // 类型（枚举）
ast::PathType    // 路径类型
ast::RefType     // 引用类型

// 模式
ast::Pat         // 模式（枚举）
ast::IdentPat    // 标识符模式
```

### 4.4 从 SyntaxNode 到 AST

```rust
// 核心转换函数
fn syntax_to_ast<N: AstNode>(node: SyntaxNode) -> Option<N> {
    N::cast(node)
}

// 示例：找到文件中的所有函数
fn find_functions(file: &ast::SourceFile) -> Vec<ast::Fn> {
    file.syntax()
        .children()
        .filter_map(ast::Fn::cast)
        .collect()
}
```

**这些知识足以：**
- 理解 rust-analyzer 的 AST 设计思路
- 知道如何遍历和查询 AST
- 理解 rowan 红绿树的基本概念
- 为学习 HIR 打基础

---

## 5. 【类比理解】

### 类比1：AST = @babel/types 📦

**相似性：** 都是代码的结构化表示

```javascript
// JavaScript: 使用 @babel/types
const t = require('@babel/types');

// 创建 AST 节点
const ast = t.variableDeclaration('let', [
    t.variableDeclarator(
        t.identifier('x'),
        t.binaryExpression('+',
            t.numericLiteral(1),
            t.numericLiteral(2)
        )
    )
]);

// 对应源码: let x = 1 + 2;
```

```rust
// Rust: rust-analyzer 的 AST
// (概念上类似，但实际上是从解析结果获取而非手动构建)

let source = "let x = 1 + 2;";
let parse = SourceFile::parse(source);
let let_stmt: ast::LetStmt = ...;

// AST 结构类似
// LetStmt { name: "x", value: BinaryExpr(1 + 2) }
```

---

### 类比2：SyntaxNode = DOM 节点 🌐

**相似性：** 都是树形结构，有父子关系，可以遍历

```javascript
// DOM 操作
const div = document.querySelector('div');
const children = div.children;
const parent = div.parentElement;

// 类型检查
if (div.tagName === 'DIV') { ... }
if (div instanceof HTMLDivElement) { ... }

// 遍历
for (const child of div.querySelectorAll('*')) { ... }
```

```rust
// rust-analyzer SyntaxNode 操作
let node: SyntaxNode = ...;
let children = node.children();
let parent = node.parent();

// 类型检查
if node.kind() == SyntaxKind::FN { ... }
if let Some(fn_node) = ast::Fn::cast(node) { ... }

// 遍历
for descendant in node.descendants() { ... }
```

---

### 类比3：红绿树 = Virtual DOM + Immutable.js 🔄

**相似性：** 不可变数据结构 + 高效的增量更新

```javascript
// React Virtual DOM 概念
// 虚拟节点是不可变的，更新时创建新节点
const oldVNode = { type: 'div', children: [a, b, c] };
const newVNode = { type: 'div', children: [a, b, d] };  // 只有 c → d 变了

// React 通过 diff 算法找出最小更新
// 只更新 c → d 的部分

// Immutable.js 的结构共享
const list1 = Immutable.List([1, 2, 3]);
const list2 = list1.push(4);  // list1 不变，list2 共享 [1,2,3] 部分
```

```rust
// rowan 红绿树
// 绿节点不可变，可共享
// 编辑时创建新的绿节点，共享未变化的部分

// 编辑前的树
//     Function
//     ├── Name("foo")
//     └── Body

// 编辑 Body 后
//     Function (新)
//     ├── Name("foo") ← 复用旧节点！
//     └── Body (新)
```

---

### 类比4：AST 类型 = TypeScript 的联合类型 📝

**相似性：** 都是通过类型系统表达"多选一"

```typescript
// TypeScript 的表达式类型
type Expr =
    | { type: 'number', value: number }
    | { type: 'string', value: string }
    | { type: 'binary', left: Expr, op: string, right: Expr }
    | { type: 'call', func: Expr, args: Expr[] };

// 类型安全的处理
function evalExpr(expr: Expr): any {
    switch (expr.type) {
        case 'number': return expr.value;
        case 'string': return expr.value;
        case 'binary': /* ... */
        case 'call': /* ... */
    }
}
```

```rust
// Rust AST 的表达式枚举
pub enum Expr {
    Literal(Literal),
    Binary { left: Box<Expr>, op: BinOp, right: Box<Expr> },
    Call { func: Box<Expr>, args: Vec<Expr> },
    // ...
}

// 类型安全的处理
fn eval_expr(expr: &Expr) -> Value {
    match expr {
        Expr::Literal(lit) => /* ... */,
        Expr::Binary { left, op, right } => /* ... */,
        Expr::Call { func, args } => /* ... */,
    }
}
```

---

### 类比总结表

| Rust/编译器概念 | 前端/日常类比 | 相似点 |
|---------------|-------------|--------|
| SyntaxNode | DOM Node | 树形结构，父子关系 |
| ast::Fn, ast::Expr | @babel/types | 类型化的节点表示 |
| 红绿树 | Virtual DOM + Immutable.js | 不可变 + 结构共享 |
| Expr 枚举 | TypeScript 联合类型 | 多选一的类型表达 |
| AstNode::cast() | instanceof 检查 | 类型验证和转换 |
| descendants() | querySelectorAll | 遍历所有后代 |

---

## 6. 【反直觉点】

### 误区1："AST 就是 CST，只是更简洁" ❌

**为什么错？**
- AST 是**抽象**的，丢弃了语法细节
- CST 是**具体**的，保留所有源码信息
- rust-analyzer 实际使用 CST + AST 包装的设计

**为什么人们容易这样错？**
因为很多教程只讲 AST，或者混用这两个术语。

**正确理解：**

```rust
// 源代码
( 1 + 2 )  // 括号表达式

// CST（rowan 的表示）
ParenExpr
├── L_PAREN "("
├── WHITESPACE " "
├── BinExpr
│   ├── LITERAL "1"
│   ├── WHITESPACE " "
│   ├── PLUS "+"
│   ├── WHITESPACE " "
│   └── LITERAL "2"
├── WHITESPACE " "
└── R_PAREN ")"

// 语义上的 AST
BinExpr { left: 1, op: Add, right: 2 }
// 括号不见了！因为它只影响优先级，已经体现在树结构中
// 空白不见了！因为它不影响语义

// rust-analyzer 的做法：
// 1. 底层存储完整的 CST（使用 rowan）
// 2. 上层提供 ast 模块，忽略空白/括号等语法细节
// 3. 两者共存，按需选择
```

---

### 误区2："遍历 AST 就是简单的递归" ❌

**为什么错？**
- 简单递归可能导致栈溢出（深度嵌套的代码）
- 需要考虑遍历顺序（先序、后序、层序）
- 需要处理循环引用（某些语言的 AST）

**为什么人们容易这样错？**
因为简单例子的 AST 深度很浅，直接递归完全没问题。

**正确理解：**

```rust
// ❌ 简单递归（可能栈溢出）
fn visit(node: &SyntaxNode) {
    // 处理当前节点
    for child in node.children() {
        visit(&child);  // 递归调用
    }
}

// ✅ 使用迭代器避免栈溢出
fn visit_all(root: &SyntaxNode) {
    // preorder() 返回迭代器，内部用栈实现
    for node in root.preorder() {
        // 处理每个节点
    }
}

// ✅ 手动维护栈（控制遍历顺序）
fn visit_with_stack(root: &SyntaxNode) {
    let mut stack = vec![root.clone()];
    while let Some(node) = stack.pop() {
        // 处理当前节点
        // 按需添加子节点到栈中
        for child in node.children().rev() {
            stack.push(child);
        }
    }
}
```

---

### 误区3："AST 节点应该存储尽可能多的信息" ❌

**为什么错？**
- AST 应该**精简**，只存语义相关的信息
- 冗余信息导致内存浪费和同步困难
- 需要的信息可以通过计算获得

**为什么人们容易这样错？**
因为觉得"先存着，万一以后需要"。

**正确理解：**

```rust
// ❌ 过度设计（存了太多冗余信息）
struct LetStmt {
    name: String,
    value: Expr,
    // 冗余信息
    source_text: String,      // 可以从语法树重建
    line_number: usize,       // 可以从 offset 计算
    parent_function: String,  // 可以向上查找
    all_references: Vec<...>, // 这是语义分析的工作
}

// ✅ 精简设计
struct LetStmt {
    syntax: SyntaxNode,  // 只存语法节点引用
}

impl LetStmt {
    // 需要时从语法节点获取
    fn name(&self) -> Option<Name> {
        support::child(&self.syntax)
    }

    fn value(&self) -> Option<Expr> {
        support::child(&self.syntax)
    }

    // 需要源文本时重建
    fn text(&self) -> String {
        self.syntax.text().to_string()
    }

    // 需要位置时计算
    fn text_range(&self) -> TextRange {
        self.syntax.text_range()
    }
}
```

---

## 7. 【实战代码】

```rust
// 完整的 AST 设计和遍历示例
// 可以直接复制运行

use std::fmt;

// ===== AST 节点定义 =====

#[derive(Debug, Clone)]
pub enum Expr {
    Number(i64),
    Ident(String),
    Binary {
        left: Box<Expr>,
        op: BinOp,
        right: Box<Expr>,
    },
    Unary {
        op: UnaryOp,
        expr: Box<Expr>,
    },
    Call {
        func: String,
        args: Vec<Expr>,
    },
    If {
        condition: Box<Expr>,
        then_branch: Vec<Stmt>,
        else_branch: Option<Vec<Stmt>>,
    },
}

#[derive(Debug, Clone)]
pub enum Stmt {
    Let { name: String, value: Expr },
    Return(Option<Expr>),
    Expr(Expr),
}

#[derive(Debug, Clone)]
pub struct Function {
    pub name: String,
    pub params: Vec<String>,
    pub body: Vec<Stmt>,
}

#[derive(Debug, Clone, Copy, PartialEq)]
pub enum BinOp {
    Add, Sub, Mul, Div, Eq, Lt, Gt,
}

#[derive(Debug, Clone, Copy)]
pub enum UnaryOp {
    Neg, Not,
}

// ===== AST 构建辅助函数 =====

fn num(n: i64) -> Expr {
    Expr::Number(n)
}

fn ident(name: &str) -> Expr {
    Expr::Ident(name.to_string())
}

fn binary(left: Expr, op: BinOp, right: Expr) -> Expr {
    Expr::Binary {
        left: Box::new(left),
        op,
        right: Box::new(right),
    }
}

fn call(func: &str, args: Vec<Expr>) -> Expr {
    Expr::Call { func: func.to_string(), args }
}

fn let_stmt(name: &str, value: Expr) -> Stmt {
    Stmt::Let { name: name.to_string(), value }
}

fn return_stmt(value: Option<Expr>) -> Stmt {
    Stmt::Return(value)
}

// ===== 访问者模式 =====

trait Visitor {
    fn visit_expr(&mut self, expr: &Expr);
    fn visit_stmt(&mut self, stmt: &Stmt);
    fn visit_function(&mut self, func: &Function);
}

// 默认遍历实现
fn walk_expr(visitor: &mut dyn Visitor, expr: &Expr) {
    match expr {
        Expr::Number(_) | Expr::Ident(_) => {}
        Expr::Binary { left, right, .. } => {
            visitor.visit_expr(left);
            visitor.visit_expr(right);
        }
        Expr::Unary { expr, .. } => {
            visitor.visit_expr(expr);
        }
        Expr::Call { args, .. } => {
            for arg in args {
                visitor.visit_expr(arg);
            }
        }
        Expr::If { condition, then_branch, else_branch } => {
            visitor.visit_expr(condition);
            for stmt in then_branch {
                visitor.visit_stmt(stmt);
            }
            if let Some(else_stmts) = else_branch {
                for stmt in else_stmts {
                    visitor.visit_stmt(stmt);
                }
            }
        }
    }
}

fn walk_stmt(visitor: &mut dyn Visitor, stmt: &Stmt) {
    match stmt {
        Stmt::Let { value, .. } => {
            visitor.visit_expr(value);
        }
        Stmt::Return(Some(expr)) => {
            visitor.visit_expr(expr);
        }
        Stmt::Return(None) => {}
        Stmt::Expr(expr) => {
            visitor.visit_expr(expr);
        }
    }
}

fn walk_function(visitor: &mut dyn Visitor, func: &Function) {
    for stmt in &func.body {
        visitor.visit_stmt(stmt);
    }
}

// ===== 具体访问者：变量收集器 =====

struct VariableCollector {
    variables: Vec<String>,
}

impl VariableCollector {
    fn new() -> Self {
        Self { variables: Vec::new() }
    }
}

impl Visitor for VariableCollector {
    fn visit_expr(&mut self, expr: &Expr) {
        if let Expr::Ident(name) = expr {
            if !self.variables.contains(name) {
                self.variables.push(name.clone());
            }
        }
        walk_expr(self, expr);
    }

    fn visit_stmt(&mut self, stmt: &Stmt) {
        if let Stmt::Let { name, .. } = stmt {
            if !self.variables.contains(name) {
                self.variables.push(name.clone());
            }
        }
        walk_stmt(self, stmt);
    }

    fn visit_function(&mut self, func: &Function) {
        for param in &func.params {
            if !self.variables.contains(param) {
                self.variables.push(param.clone());
            }
        }
        walk_function(self, func);
    }
}

// ===== 具体访问者：函数调用收集器 =====

struct CallCollector {
    calls: Vec<String>,
}

impl CallCollector {
    fn new() -> Self {
        Self { calls: Vec::new() }
    }
}

impl Visitor for CallCollector {
    fn visit_expr(&mut self, expr: &Expr) {
        if let Expr::Call { func, .. } = expr {
            self.calls.push(func.clone());
        }
        walk_expr(self, expr);
    }

    fn visit_stmt(&mut self, stmt: &Stmt) {
        walk_stmt(self, stmt);
    }

    fn visit_function(&mut self, _func: &Function) {}
}

// ===== 具体访问者：复杂度计算器 =====

struct ComplexityCalculator {
    complexity: usize,
}

impl ComplexityCalculator {
    fn new() -> Self {
        Self { complexity: 1 }  // 基础复杂度为 1
    }
}

impl Visitor for ComplexityCalculator {
    fn visit_expr(&mut self, expr: &Expr) {
        // if 表达式增加复杂度
        if let Expr::If { .. } = expr {
            self.complexity += 1;
        }
        walk_expr(self, expr);
    }

    fn visit_stmt(&mut self, stmt: &Stmt) {
        walk_stmt(self, stmt);
    }

    fn visit_function(&mut self, func: &Function) {
        walk_function(self, func);
    }
}

// ===== AST 打印 =====

fn print_ast(func: &Function, indent: usize) {
    let prefix = "  ".repeat(indent);
    println!("{}Function: {}", prefix, func.name);
    println!("{}  Params: {:?}", prefix, func.params);
    println!("{}  Body:", prefix);
    for stmt in &func.body {
        print_stmt(stmt, indent + 2);
    }
}

fn print_stmt(stmt: &Stmt, indent: usize) {
    let prefix = "  ".repeat(indent);
    match stmt {
        Stmt::Let { name, value } => {
            println!("{}Let {} =", prefix, name);
            print_expr(value, indent + 1);
        }
        Stmt::Return(Some(expr)) => {
            println!("{}Return", prefix);
            print_expr(expr, indent + 1);
        }
        Stmt::Return(None) => {
            println!("{}Return (void)", prefix);
        }
        Stmt::Expr(expr) => {
            println!("{}ExprStmt", prefix);
            print_expr(expr, indent + 1);
        }
    }
}

fn print_expr(expr: &Expr, indent: usize) {
    let prefix = "  ".repeat(indent);
    match expr {
        Expr::Number(n) => println!("{}Number({})", prefix, n),
        Expr::Ident(name) => println!("{}Ident({})", prefix, name),
        Expr::Binary { left, op, right } => {
            println!("{}Binary({:?})", prefix, op);
            print_expr(left, indent + 1);
            print_expr(right, indent + 1);
        }
        Expr::Unary { op, expr } => {
            println!("{}Unary({:?})", prefix, op);
            print_expr(expr, indent + 1);
        }
        Expr::Call { func, args } => {
            println!("{}Call({})", prefix, func);
            for arg in args {
                print_expr(arg, indent + 1);
            }
        }
        Expr::If { condition, then_branch, else_branch } => {
            println!("{}If", prefix);
            println!("{}  Condition:", prefix);
            print_expr(condition, indent + 2);
            println!("{}  Then:", prefix);
            for stmt in then_branch {
                print_stmt(stmt, indent + 2);
            }
            if let Some(else_stmts) = else_branch {
                println!("{}  Else:", prefix);
                for stmt in else_stmts {
                    print_stmt(stmt, indent + 2);
                }
            }
        }
    }
}

// ===== 代码生成（AST → 源代码）=====

fn codegen_expr(expr: &Expr) -> String {
    match expr {
        Expr::Number(n) => n.to_string(),
        Expr::Ident(name) => name.clone(),
        Expr::Binary { left, op, right } => {
            let op_str = match op {
                BinOp::Add => "+",
                BinOp::Sub => "-",
                BinOp::Mul => "*",
                BinOp::Div => "/",
                BinOp::Eq => "==",
                BinOp::Lt => "<",
                BinOp::Gt => ">",
            };
            format!("({} {} {})", codegen_expr(left), op_str, codegen_expr(right))
        }
        Expr::Unary { op, expr } => {
            let op_str = match op {
                UnaryOp::Neg => "-",
                UnaryOp::Not => "!",
            };
            format!("({}{})", op_str, codegen_expr(expr))
        }
        Expr::Call { func, args } => {
            let args_str: Vec<_> = args.iter().map(codegen_expr).collect();
            format!("{}({})", func, args_str.join(", "))
        }
        Expr::If { condition, then_branch, else_branch } => {
            let then_str: Vec<_> = then_branch.iter().map(codegen_stmt).collect();
            let else_str = else_branch.as_ref().map(|stmts| {
                let s: Vec<_> = stmts.iter().map(codegen_stmt).collect();
                format!(" else {{ {} }}", s.join(" "))
            }).unwrap_or_default();
            format!("if {} {{ {} }}{}", codegen_expr(condition), then_str.join(" "), else_str)
        }
    }
}

fn codegen_stmt(stmt: &Stmt) -> String {
    match stmt {
        Stmt::Let { name, value } => {
            format!("let {} = {};", name, codegen_expr(value))
        }
        Stmt::Return(Some(expr)) => {
            format!("return {};", codegen_expr(expr))
        }
        Stmt::Return(None) => {
            "return;".to_string()
        }
        Stmt::Expr(expr) => {
            format!("{};", codegen_expr(expr))
        }
    }
}

fn codegen_function(func: &Function) -> String {
    let params = func.params.join(", ");
    let body: Vec<_> = func.body.iter().map(codegen_stmt).collect();
    format!("fn {}({}) {{\n    {}\n}}", func.name, params, body.join("\n    "))
}

// ===== 演示 =====

fn main() {
    println!("=== AST 设计演示 ===\n");

    // 构建一个示例函数的 AST
    // fn calculate(x, y) {
    //     let sum = x + y;
    //     let result = sum * 2;
    //     return result;
    // }
    let calculate_fn = Function {
        name: "calculate".to_string(),
        params: vec!["x".to_string(), "y".to_string()],
        body: vec![
            let_stmt("sum", binary(ident("x"), BinOp::Add, ident("y"))),
            let_stmt("result", binary(ident("sum"), BinOp::Mul, num(2))),
            return_stmt(Some(ident("result"))),
        ],
    };

    // 打印 AST 结构
    println!("--- AST 结构 ---");
    print_ast(&calculate_fn, 0);
    println!();

    // 使用访问者收集变量
    println!("--- 变量收集 ---");
    let mut var_collector = VariableCollector::new();
    var_collector.visit_function(&calculate_fn);
    println!("发现的变量: {:?}", var_collector.variables);
    println!();

    // 代码生成
    println!("--- 代码生成 ---");
    println!("{}", codegen_function(&calculate_fn));
    println!();

    // 构建一个更复杂的函数
    // fn complex(n) {
    //     if n > 0 {
    //         let x = foo(n);
    //         let y = bar(x, n);
    //         return y;
    //     } else {
    //         return 0;
    //     }
    // }
    let complex_fn = Function {
        name: "complex".to_string(),
        params: vec!["n".to_string()],
        body: vec![
            Stmt::Expr(Expr::If {
                condition: Box::new(binary(ident("n"), BinOp::Gt, num(0))),
                then_branch: vec![
                    let_stmt("x", call("foo", vec![ident("n")])),
                    let_stmt("y", call("bar", vec![ident("x"), ident("n")])),
                    return_stmt(Some(ident("y"))),
                ],
                else_branch: Some(vec![
                    return_stmt(Some(num(0))),
                ]),
            }),
        ],
    };

    println!("--- 复杂函数的 AST ---");
    print_ast(&complex_fn, 0);
    println!();

    // 收集函数调用
    println!("--- 函数调用收集 ---");
    let mut call_collector = CallCollector::new();
    for stmt in &complex_fn.body {
        call_collector.visit_stmt(stmt);
    }
    println!("发现的函数调用: {:?}", call_collector.calls);
    println!();

    // 计算复杂度
    println!("--- 复杂度计算 ---");
    let mut complexity_calc = ComplexityCalculator::new();
    complexity_calc.visit_function(&complex_fn);
    println!("圈复杂度: {}", complexity_calc.complexity);
    println!();

    // 代码生成
    println!("--- 复杂函数代码生成 ---");
    println!("{}", codegen_function(&complex_fn));
}
```

**运行输出示例：**
```
=== AST 设计演示 ===

--- AST 结构 ---
Function: calculate
  Params: ["x", "y"]
  Body:
    Let sum =
      Binary(Add)
        Ident(x)
        Ident(y)
    Let result =
      Binary(Mul)
        Ident(sum)
        Number(2)
    Return
      Ident(result)

--- 变量收集 ---
发现的变量: ["x", "y", "sum", "result"]

--- 代码生成 ---
fn calculate(x, y) {
    let sum = (x + y);
    let result = (sum * 2);
    return result;
}

--- 复杂函数的 AST ---
Function: complex
  Params: ["n"]
  Body:
    ExprStmt
      If
        Condition:
          Binary(Gt)
            Ident(n)
            Number(0)
        Then:
          Let x =
            Call(foo)
              Ident(n)
          Let y =
            Call(bar)
              Ident(x)
              Ident(n)
          Return
            Ident(y)
        Else:
          Return
            Number(0)

--- 函数调用收集 ---
发现的函数调用: ["foo", "bar"]

--- 复杂度计算 ---
圈复杂度: 2

--- 复杂函数代码生成 ---
fn complex(n) {
    if (n > 0) { let x = foo(n); let y = bar(x, n); return y; } else { return 0; };
}
```

---

## 8. 【面试必问】

### 问题："请解释 AST 和 CST 的区别，以及为什么 rust-analyzer 选择了特殊的设计？"

**普通回答（❌ 不出彩）：**
"AST 是抽象语法树，CST 是具体语法树。AST 比 CST 简单。"

**出彩回答（✅ 推荐）：**

> **AST 和 CST 有三个关键区别：**
>
> 1. **信息完整度**：
>    - CST 保留所有源码信息：空白、注释、括号、分隔符
>    - AST 只保留语义信息：变量、表达式、控制流
>    - 示例：`(1 + 2)` 在 CST 中有括号节点，在 AST 中只有加法节点
>
> 2. **用途不同**：
>    - CST 适合：格式化、语法高亮、精确的错误定位
>    - AST 适合：语义分析、代码转换、编译优化
>
> 3. **rust-analyzer 的设计**：
>    - 底层使用 rowan 库存储 CST（红绿树设计）
>    - 上层提供 ast 模块，在 CST 上封装类型安全的语义访问
>    - 这样既保留了完整的源码信息（支持 IDE 功能），又提供了方便的语义操作接口
>
> **为什么这样设计？**
> - IDE 需要保留空白和注释（格式化、语法高亮）
> - 语义分析需要结构化的数据（类型检查、跳转定义）
> - rowan 的红绿树提供高效的增量更新（只重建修改的部分）

**为什么这个回答出彩？**
1. ✅ 清晰对比（三个关键区别）
2. ✅ 联系实际（IDE 场景）
3. ✅ 理解设计决策（为什么 rust-analyzer 这样选择）
4. ✅ 技术深度（红绿树、增量更新）

---

## 9. 【化骨绵掌】

### 卡片1：什么是 AST？ 🎯

**一句话：** AST 是代码的树形表示，只保留语义信息。

**举例：**
```
let x = 1 + 2;

AST:
LetStmt
└── BinaryExpr(Add, 1, 2)
// 没有空白，没有分号
```

**应用：** rust-analyzer 用 AST 理解代码含义。

---

### 卡片2：AST vs CST 🌳

**一句话：** CST 保留所有细节，AST 只保留语义。

**举例：**
```
// CST 有空白和括号
ParenExpr
├── LPAREN
├── BinExpr
└── RPAREN

// AST 没有
BinExpr { ... }
```

**应用：** rust-analyzer 用 CST 支持格式化，用 AST 支持语义分析。

---

### 卡片3：rowan 红绿树 🔴🟢

**一句话：** 绿节点存数据（不可变），红节点加位置（按需创建）。

**举例：**
```
绿树：纯数据，可共享
红树：有父指针，知道位置

编辑时只重建变化的绿节点
```

**应用：** rust-analyzer 用 rowan 实现高效的增量解析。

---

### 卡片4：SyntaxNode 🏠

**一句话：** rust-analyzer 的 CST 节点类型，通用但无类型安全。

**举例：**
```rust
let node: SyntaxNode = ...;
node.kind()      // 节点类型
node.children()  // 子节点
node.parent()    // 父节点
```

**应用：** 所有 AST 节点底层都是 SyntaxNode。

---

### 卡片5：ast 模块 📦

**一句话：** 在 SyntaxNode 上包装类型安全的 AST 接口。

**举例：**
```rust
// 通用
let node: SyntaxNode = ...;

// 类型安全
let fn_def: ast::Fn = ast::Fn::cast(node)?;
fn_def.name()    // 编译器检查
fn_def.body()    // 不会访问错误字段
```

**应用：** 阅读源码时主要和 ast 模块打交道。

---

### 卡片6：AstNode trait 🔧

**一句话：** 所有 AST 节点类型实现的公共接口。

**举例：**
```rust
trait AstNode {
    fn cast(syntax: SyntaxNode) -> Option<Self>;
    fn syntax(&self) -> &SyntaxNode;
}

// 使用
let expr = ast::Expr::cast(node)?;
let syntax = expr.syntax();  // 回到 SyntaxNode
```

**应用：** 写泛型代码时用 `where T: AstNode`。

---

### 卡片7：访问者模式 👀

**一句话：** 遍历 AST 的标准方式，每种节点类型一个方法。

**举例：**
```rust
trait Visitor {
    fn visit_expr(&mut self, expr: &Expr);
    fn visit_stmt(&mut self, stmt: &Stmt);
}

// 统计函数调用
impl Visitor for CallCounter {
    fn visit_expr(&mut self, expr: &Expr) {
        if let Expr::Call { .. } = expr {
            self.count += 1;
        }
    }
}
```

**应用：** 代码分析、lint 检查、代码转换。

---

### 卡片8：descendants() 遍历 🚶

**一句话：** 获取节点的所有后代，不用手写递归。

**举例：**
```rust
for node in syntax.descendants() {
    if let Some(call) = ast::CallExpr::cast(node) {
        // 找到了函数调用
    }
}
```

**应用：** rust-analyzer 大量使用这种模式查找特定节点。

---

### 卡片9：代码生成 🏭

**一句话：** 把 AST 转回源代码（或其他形式）。

**举例：**
```rust
fn codegen(expr: &Expr) -> String {
    match expr {
        Expr::Number(n) => n.to_string(),
        Expr::Binary { left, op, right } => {
            format!("{} {} {}", codegen(left), op, codegen(right))
        }
    }
}
```

**应用：** 代码格式化、重构、转译。

---

### 卡片10：AST 是语义分析的输入 ⚡

**一句话：** AST 之后是 HIR，做更深层的语义分析。

**举例：**
```
源码 → CST → AST → HIR → ...

AST: let x = foo();
HIR: 类型是什么？foo 在哪里定义？x 有没有被使用？
```

**应用：** rust-analyzer 的 hir 模块建立在 ast 之上。

---

## 10. 【一句话总结】

**AST 是源代码的结构化语义表示，rust-analyzer 通过 rowan 红绿树存储 CST 并在其上提供类型安全的 ast 模块，实现了既保留完整源码信息（支持格式化和语法高亮）又方便语义操作的设计，是后续 HIR 语义分析的基础。**

---

## 学习检查清单

- [ ] 理解 AST 和 CST 的区别
- [ ] 知道 rowan 红绿树的基本原理
- [ ] 能使用 ast 模块遍历语法树
- [ ] 理解访问者模式的作用
- [ ] 知道如何从 SyntaxNode 转换到 ast 类型
- [ ] 了解 AST 在编译器/IDE 中的角色

---

## 下一步学习

- 📖 **下一个知识点**：宏展开
- 🔧 **动手实践**：为 AST 添加代码生成功能
- 📚 **源码阅读**：`crates/syntax/src/ast/`

---

## 参考资源

- [rust-analyzer 源码 - syntax crate](https://github.com/rust-lang/rust-analyzer/tree/master/crates/syntax)
- [rowan - 红绿树库](https://github.com/rust-analyzer/rowan)
- [Resilient LL Parsing Tutorial](https://github.com/nickel-lang/nickel/blob/master/docs/parser-resilient-ll.md)

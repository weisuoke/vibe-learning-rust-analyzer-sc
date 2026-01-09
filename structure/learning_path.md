# rust-analyzer 源码学习路线图

## 1. 前置知识清单（地基检查）

| 层级 | 知识领域 | 重要性 | 自检问题 |
|------|----------|--------|----------|
| L0 | Rust 基础语法 | ⭐⭐⭐⭐⭐ | 能否独立写出 1000+ 行的 Rust 项目？ |
| L1 | Rust 高级特性 | ⭐⭐⭐⭐⭐ | 理解 trait object、生命周期、宏吗？ |
| L2 | 编译原理基础 | ⭐⭐⭐⭐⭐ | 知道 Lexer→Parser→AST→IR 流程吗？ |
| L3 | 类型系统理论 | ⭐⭐⭐⭐ | 理解 Hindley-Milner 类型推断吗？ |
| L4 | LSP 协议 | ⭐⭐⭐ | 知道 LSP 的请求/响应模型吗？ |
| L5 | 增量计算 | ⭐⭐⭐⭐ | 理解查询系统和缓存失效吗？ |
| L6 | IDE 功能原理 | ⭐⭐⭐ | 知道代码补全/跳转如何实现吗？ |

---

## 2. 学习路径依赖图

```mermaid
flowchart TB
    subgraph L0["🟢 L0: 编程基础"]
        A1[数据结构与算法]
        A2[树/图遍历]
        A3[递归与迭代]
    end
  
    subgraph L1["🟡 L1: Rust 语言"]
        B1[所有权与借用]
        B2[Trait 系统]
        B3[生命周期]
        B4[泛型与关联类型]
        B5[过程宏]
        B6[Unsafe Rust]
    end
  
    subgraph L2["🟠 L2: 编译原理"]
        C1[词法分析 Lexer]
        C2[语法分析 Parser]
        C3[抽象语法树 AST]
        C4[语义分析]
        C5[名称解析]
        C6[类型检查]
    end
  
    subgraph L3["🔴 L3: rust-analyzer 核心库"]
        D1["rowan<br/>(红绿树)"]
        D2["salsa<br/>(增量计算)"]
        D3["chalk<br/>(类型推断)"]
    end
  
    subgraph L4["🟣 L4: LSP 与 IDE"]
        E1[LSP 协议规范]
        E2[文本同步]
        E3[代码补全]
        E4[跳转定义]
        E5[重构操作]
    end
  
    subgraph L5["⬛ L5: rust-analyzer 源码"]
        F1["syntax crate<br/>(语法层)"]
        F2["hir crate<br/>(语义层)"]
        F3["ide crate<br/>(功能层)"]
        F4["rust-analyzer crate<br/>(LSP 层)"]
    end
  
    A1 --> B1
    A2 --> C2
    A3 --> C2
  
    B1 --> B3
    B2 --> B4
    B3 --> B6
    B4 --> B5
  
    B2 --> D1
    B4 --> D2
    B3 --> D3
  
    C1 --> C2
    C2 --> C3
    C3 --> C4
    C4 --> C5
    C5 --> C6
  
    C3 --> D1
    C6 --> D3
  
    D1 --> F1
    D2 --> F2
    D3 --> F2
  
    E1 --> E2
    E2 --> E3
    E3 --> E4
    E4 --> E5
  
    F1 --> F2
    F2 --> F3
    E5 --> F3
    F3 --> F4
    E1 --> F4
  
    style L0 fill:#e8f5e9
    style L1 fill:#fff9c4
    style L2 fill:#ffe0b2
    style L3 fill:#ffcdd2
    style L4 fill:#e1bee7
    style L5 fill:#37474f,color:#fff
```

---

## 3. 各层级 20/80 核心知识点

### 3.1 L1: Rust 语言（20% 核心）

#### 🎯 必学核心（产生 80% 效果）

| 知识点 | 为什么重要 |
|--------|-----------|
| **Trait Object (`dyn Trait`)** | RA 大量使用动态分发 |
| **Interior Mutability (`Arc<Mutex>`, `RefCell`)** | 增量计算的核心机制 |
| **生命周期标注** | 理解语法树节点的借用关系 |
| **`From/Into` trait 链** | RA 类型转换的核心模式 |
| **闭包与 `Fn` traits** | 遍历器和回调大量使用 |

#### 📋 原子化问题

```
Q1: Arc<T> 和 Rc<T> 的区别是什么？rust-analyzer 为什么选择 Arc？
Q2: 什么是 interior mutability？为什么 salsa 需要它？
Q3: 'static 生命周期在 rust-analyzer 中的典型使用场景？
Q4: impl Trait 作为返回类型 vs dyn Trait 的性能差异？
Q5: 为什么 rust-analyzer 中很多方法返回 Option<T> 而非 panic？
```

#### ⏭️ 可跳过的 80%
- async/await（RA 主要是同步代码）
- FFI/Unsafe 细节（只需知道存在）
- 过程宏的实现细节（用到再查）
- `Pin`/`Unpin`（几乎不涉及）

---

### 3.2 L2: 编译原理（20% 核心）

#### 🎯 必学核心

| 知识点 | 为什么重要 |
|--------|-----------|
| **递归下降解析** | RA parser 的实现方式 |
| **CST vs AST** | 理解 rowan 红绿树的设计 |
| **Name Resolution** | 代码跳转的基础 |
| **类型推断基础** | 理解 chalk 的作用 |
| **错误恢复解析** | IDE 必须处理不完整代码 |

#### 📋 原子化问题

```
Q1: CST（具体语法树）和 AST（抽象语法树）的区别是什么？
Q2: 为什么 IDE 需要保留空白和注释信息？
Q3: 当用户输入 `foo.` 时，parser 如何处理这种不完整代码？
Q4: 名称解析需要处理哪些作用域？（模块、函数、块、impl）
Q5: Hindley-Milner 类型推断的基本思想是什么？
```

#### ⏭️ 可跳过的 80%
- 代码生成/优化（RA 不生成机器码）
- 数据流分析细节
- 寄存器分配
- 链接器原理
- 正规文法/CFG 理论推导

---

### 3.3 L3: rust-analyzer 核心库（20% 核心）

#### 🎯 必学核心

| 库 | 核心概念 | 必学 API |
|----|---------|---------|
| **rowan** | 红绿树、SyntaxNode | `SyntaxNode`, `SyntaxToken`, `GreenNode` |
| **salsa** | 增量查询、数据库 | `#[salsa::query_group]`, `#[salsa::database]` |
| **chalk** | trait 求解 | 理解 Goal/Clause 概念即可 |

#### 📋 原子化问题

```
【rowan】
Q1: GreenNode（绿节点）和 RedNode（语法节点）有什么区别？
Q2: 为什么 rowan 使用 interning（驻留）存储字符串？
Q3: SyntaxNode::parent() 的时间复杂度是什么？为什么？
Q4: 如何通过 SyntaxNode 获取其对应的源代码文本？

【salsa】
Q5: salsa 的 input query 和 derived query 有什么区别？
Q6: 当文件修改时，salsa 如何决定哪些查询需要重新计算？
Q7: 什么是 query 的 durability（持久性）？为什么需要它？
Q8: LRU 缓存在 salsa 中起什么作用？

【chalk】
Q9: chalk 解决了什么问题？它和 rustc 的类型检查有什么关系？
Q10: 什么是 trait goal？给出一个例子。
```

#### ⏭️ 可跳过的 80%
- rowan 的 reparser（增量解析细节）
- salsa 的并行执行细节
- chalk 的 SLG 求解器实现
- 这些库的测试代码

---

### 3.4 L4: LSP 协议（20% 核心）

#### 🎯 必学核心

| 概念 | 说明 |
|-----|------|
| **TextDocumentSyncKind** | 增量/全量同步 |
| **CompletionItem** | 代码补全 |
| **Location/Range** | 位置表示 |
| **Diagnostic** | 错误/警告 |
| **SemanticTokens** | 语法高亮 |

#### 📋 原子化问题

```
Q1: LSP 的 Position 是 0-based 还是 1-based？
Q2: 增量同步（Incremental）相比全量同步的优势是什么？
Q3: CompletionItem 的 insertText 和 textEdit 有什么区别？
Q4: 如何实现"跳转到定义"的请求/响应流程？
Q5: SemanticTokens 是如何编码的？为什么用 delta 编码？
```

#### ⏭️ 可跳过的 80%
- 所有 Window 相关请求
- 大部分 Workspace 请求
- CodeLens 细节
- 调试相关协议
- 笔记本支持

---

### 3.5 L5: rust-analyzer 源码（20% 核心）

#### 🎯 必读 Crate 路径

```
rust-analyzer/
├── crates/
│   ├── syntax/          ← 🔥 第1个读（词法+语法）
│   │   ├── src/
│   │   │   ├── lib.rs
│   │   │   ├── parsing/
│   │   │   └── ast/
│   │
│   ├── hir-def/         ← 🔥 第2个读（定义层）
│   │   ├── src/
│   │   │   ├── lib.rs
│   │   │   ├── nameres/  ← 名称解析
│   │   │   └── resolver.rs
│   │
│   ├── hir-ty/          ← 🔥 第3个读（类型层）
│   │   └── src/
│   │       ├── infer/
│   │       └── traits.rs
│   │
│   ├── ide/             ← 🔥 第4个读（IDE 功能）
│   │   └── src/
│   │       ├── goto_definition.rs
│   │       ├── completion/
│   │       └── hover.rs
│   │
│   └── rust-analyzer/   ← 第5个读（LSP 胶水层）
│       └── src/
│           └── handlers/
```

#### 📋 原子化问题

```
【syntax crate】
Q1: SourceFile 是如何 parse 的？入口函数在哪？
Q2: SyntaxKind 枚举有多少种？如何组织的？
Q3: ast::Expr 和 SyntaxNode 的关系是什么？

【hir-def crate】
Q4: DefMap 存储了什么信息？
Q5: ModuleId 和 CrateId 的关系是什么？
Q6: ItemTree 的作用是什么？为什么需要它？

【hir-ty crate】
Q7: InferenceResult 包含哪些信息？
Q8: Ty 类型的主要 variant 有哪些？

【ide crate】
Q9: goto_definition 是如何找到目标位置的？
Q10: 代码补全的 CompletionContext 包含什么信息？
```

#### ⏭️ 可跳过的 80%
- proc-macro-srv（进程间通信细节）
- flycheck（外部 cargo check）
- 所有 *_edit crate（重构辅助）
- benchmarks
- test_utils
- 各种 fixture 测试文件

---

## 4. 推荐学习顺序（实操路径）

```
阶段1: 热身（1周）
├── 读 rust-analyzer 官方架构文档
├── 跑通开发环境，能 cargo xtask install
└── 找到一个简单功能的代码路径（如 hover）

阶段2: syntax crate（2周）
├── 理解 rowan 红绿树
├── 跟踪一个简单表达式的解析过程
└── 尝试添加一个新的 SyntaxKind

阶段3: hir crate（3周）
├── 理解 DefMap 和名称解析
├── 跟踪 goto_definition 的完整流程
└── 理解 salsa 查询的缓存机制

阶段4: ide crate（2周）
├── 选一个感兴趣的功能深入
├── 尝试修复一个 good-first-issue
└── 提交你的第一个 PR
```

---

## 5. 最小可行学习资源

| 资源 | 链接/说明 |
|-----|----------|
| 官方架构文档 | `docs/dev/architecture.md` |
| rowan 论文 | "Resilient LL Parsing" |
| salsa 教程 | salsa-rs.github.io |
| RA 视频讲解 | Aleksey 的 YouTube 系列 |
| LSP 规范 | microsoft.github.io/language-server-protocol |

需要我展开任何一个部分的详细内容吗？
# LSP 与 IDE 集成知识点列表

> rust-analyzer 源码学习 - LSP 与 IDE 集成模块

---

## 知识点清单

1. **LSP 协议** (Language Server Protocol) - LSP 协议基础、消息格式与生命周期
2. **代码补全** (Code Completion) - textDocument/completion 请求与补全机制
3. **跳转定义** (Go to Definition) - 导航请求与位置解析
4. **重构支持** (Refactoring Support) - 重命名、代码动作与工作区编辑

---

## 学习顺序

```
LSP协议 → 代码补全 → 跳转定义 → 重构支持
   ↓          ↓           ↓          ↓
 协议基础   Request处理   导航实现   编辑操作
 JSON-RPC  CompletionItem Location  WorkspaceEdit
 生命周期   触发机制      多种跳转   Code Actions
```

---

## 与 rust-analyzer 功能的关联

| 知识点 | rust-analyzer 功能 | 关键源码位置 |
|--------|-------------------|-------------|
| LSP 协议 | 协议解析与消息路由 | `crates/rust-analyzer/src/main_loop.rs` |
| 代码补全 | 智能补全、代码片段 | `crates/ide/src/completion/` |
| 跳转定义 | 定义跳转、类型跳转 | `crates/ide/src/goto_definition.rs` |
| 重构支持 | 重命名、代码动作 | `crates/ide/src/rename.rs`, `ssr.rs` |

---

## 前置知识

- `04_rust-analyzer架构/05_LSP集成` - Handler、GlobalState、from_proto/to_proto
- `03_语义分析/01_名称解析` - 符号定义与引用
- `03_语义分析/02_类型推导` - 类型信息用于智能补全
- `02_编译器前端/03_AST设计` - 语法树操作用于重构

---

## 核心概念速览

```
┌─────────────────────────────────────────────────────────────────┐
│                        LSP 协议层                                │
├─────────────────────────────────────────────────────────────────┤
│  编辑器 (Client)          ←───JSON-RPC───→        rust-analyzer  │
│                                                    (Server)      │
│  ┌─────────────────┐      Request/Response    ┌─────────────────┐│
│  │ textDocument/   │ ────────────────────────▶│ handle_xxx()    ││
│  │   completion    │                          │                 ││
│  │   definition    │ ◀────────────────────────│ ide::xxx()      ││
│  │   rename        │      Result              │                 ││
│  └─────────────────┘                          └─────────────────┘│
└─────────────────────────────────────────────────────────────────┘
```

---

## 学习目标

完成本模块学习后，你将能够：

1. **理解 LSP 协议** - 掌握 JSON-RPC 通信、消息类型、协议生命周期
2. **实现代码补全** - 了解补全触发机制、补全项结构、解析流程
3. **实现导航功能** - 掌握跳转定义、声明、类型定义、实现的实现方式
4. **实现重构功能** - 理解重命名、代码动作、工作区编辑的工作原理

---

**版本：** v1.0
**最后更新：** 2026-01-09

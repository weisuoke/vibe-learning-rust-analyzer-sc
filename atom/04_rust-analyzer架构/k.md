# rust-analyzer 架构知识点列表

> rust-analyzer 源码学习 - 架构模块

---

## 知识点清单

1. **整体架构** (Overall Architecture) - rust-analyzer 的分层 crate 设计和数据流
2. **Salsa 增量计算** (Salsa Incremental Computation) - 增量计算引擎的核心机制
3. **HIR 设计** (HIR Design) - 高级中间表示的结构与用途
4. **语义数据库** (Semantic Database) - 数据存储与查询系统
5. **LSP 集成** (LSP Integration) - 与编辑器的通信协议实现

---

## 学习顺序

```
整体架构 → Salsa增量计算 → 语义数据库 → HIR设计 → LSP集成
    ↓           ↓              ↓           ↓          ↓
  分层设计    查询机制       数据组织    语义模型    外部接口
  crate依赖   记忆化        QueryGroup   DefMap     Handler
  数据流      依赖追踪       Snapshot    Body       Request
```

---

## 与 rust-analyzer 功能的关联

| 知识点 | rust-analyzer 功能 |
|--------|-------------------|
| 整体架构 | 理解代码组织和数据流向 |
| Salsa增量计算 | 快速响应编辑的基础机制 |
| HIR设计 | 类型推导、名称解析、代码补全 |
| 语义数据库 | 所有查询的统一入口和缓存 |
| LSP集成 | 编辑器交互、请求处理 |

---

## 前置知识

- `01_Rust语言核心` - Trait 系统、生命周期、异步编程
- `02_编译器前端` - 词法分析、语法分析、AST 设计
- `03_语义分析` - 名称解析、类型推导、Trait 求解

---

## 核心 Crate 速览

```
rust-analyzer (LSP 服务器二进制)
    └── ide (IDE 功能入口)
        └── hir (高级语义接口)
            ├── hir-ty (类型推导)
            └── hir-def (定义与名称解析)
                ├── syntax (语法树)
                │   └── parser (解析器)
                └── base-db (基础数据库)
```

---

**版本：** v1.0
**最后更新：** 2026-01-09

# LSP 集成

> rust-analyzer 源码学习 - rust-analyzer 架构知识点 #05

---

## 1. 【30字核心】

**LSP 集成是 rust-analyzer 与编辑器通信的桥梁，将 IDE 功能请求转换为内部查询并返回标准响应。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题

### LSP 集成的第一性原理 🎯

#### 1. 最基础的定义

**LSP 集成 = 协议解析 + 请求路由 + 响应构建**

仅此而已！LSP 集成的本质是把编辑器发来的 JSON 消息翻译成内部函数调用，再把结果翻译回 JSON。

```
┌─────────────────────────────────────────────────────────────┐
│                      编辑器 (VSCode)                         │
│                           │                                 │
│                           ▼ JSON-RPC                        │
│  ┌────────────────────────────────────────────────────────┐ │
│  │                    LSP Server                          │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │ │
│  │  │  协议解析    │→│  请求路由    │→│  响应构建    │ │ │
│  │  │ JSON → Rust │  │ 分发到Handler│  │ Rust → JSON │ │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘ │ │
│  └────────────────────────────────────────────────────────┘ │
│                           │                                 │
│                           ▼                                 │
│  ┌────────────────────────────────────────────────────────┐ │
│  │                    IDE 功能层                           │ │
│  │  completions, goto_definition, hover, rename...        │ │
│  └────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

#### 2. 为什么需要 LSP？

**核心问题：IDE 功能需要为每个编辑器分别实现吗？**

想象一个场景：
```
没有 LSP 之前：
  VSCode   → VSCode Rust 插件
  IntelliJ → IntelliJ Rust 插件
  Vim      → Vim Rust 插件
  Emacs    → Emacs Rust 插件
  ...每个编辑器都要写一套完整的 Rust 分析器

有 LSP 之后：
  VSCode   ─┐
  IntelliJ ─┼─→ LSP 协议 ─→ rust-analyzer
  Vim      ─┤                (一套实现)
  Emacs    ─┘
```

**LSP 的解决方案：**
```
Language Server Protocol (LSP)
  = 标准化的 IDE 功能接口
  = 编辑器和语言服务器之间的"合同"

编辑器只需要实现 LSP 客户端（一次性工作）
语言服务器只需要实现 LSP 服务端（一次性工作）
```

#### 3. LSP 集成的三层价值

##### 价值1：协议标准化 - 一次实现，多编辑器支持
```
┌─────────────────────────────────────────────────────────────┐
│                     支持 LSP 的编辑器                        │
├─────────────────────────────────────────────────────────────┤
│  VSCode, IntelliJ, Vim/Neovim, Emacs, Sublime Text,        │
│  Atom, Eclipse, Kate, Helix, Zed, ...                       │
│                                                             │
│  全部都可以使用 rust-analyzer！                             │
└─────────────────────────────────────────────────────────────┘
```

##### 价值2：请求/响应模型 - 异步处理 IDE 请求
```
编辑器                           rust-analyzer
   │                                  │
   │─── textDocument/completion ────▶│
   │                                  │ 处理请求
   │◀── CompletionList ──────────────│
   │                                  │
   │─── textDocument/hover ─────────▶│
   │                                  │ 处理请求
   │◀── Hover ───────────────────────│
```

##### 价值3：增量同步 - 高效的文档变化传输
```
用户输入一个字符：
  不发送：整个文件内容 (可能 10KB+)
  发送：  变化增量 { start: 100, end: 100, text: "a" }

大大减少网络传输和解析开销
```

#### 4. 从第一性原理推导 LSP 设计

**推理链：**
```
1. 不同编辑器需要相同的 IDE 功能
   ↓
2. 不应该为每个编辑器重复实现
   ↓
3. 需要标准化的接口
   ↓
4. 接口需要跨进程通信
   ↓
5. JSON-RPC 是成熟的跨进程协议
   ↓
6. LSP = JSON-RPC + IDE 功能定义
   ↓
7. rust-analyzer 实现 LSP 服务端
```

#### 5. 一句话总结第一性原理

**LSP 是"IDE 功能的 API"：标准化接口让语言服务器写一次到处用，JSON-RPC 让跨进程通信变简单。**

---

## 3. 【核心概念】

### 核心概念1：Request vs Notification 🔢

**一句话：Request 需要响应，Notification 不需要。**

```rust
// Request：需要响应
// 格式：{ "jsonrpc": "2.0", "id": 1, "method": "...", "params": {...} }

// 编辑器发送
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "textDocument/completion",
    "params": {
        "textDocument": { "uri": "file:///foo.rs" },
        "position": { "line": 10, "character": 5 }
    }
}

// rust-analyzer 响应
{
    "jsonrpc": "2.0",
    "id": 1,  // 对应请求的 id
    "result": {
        "items": [
            { "label": "println!", "kind": 15 },
            { "label": "print!", "kind": 15 }
        ]
    }
}
```

```rust
// Notification：不需要响应
// 格式：{ "jsonrpc": "2.0", "method": "...", "params": {...} }
// 注意：没有 id 字段

// 编辑器发送（文件变化通知）
{
    "jsonrpc": "2.0",
    "method": "textDocument/didChange",
    "params": {
        "textDocument": { "uri": "file:///foo.rs", "version": 2 },
        "contentChanges": [
            { "range": {...}, "text": "new content" }
        ]
    }
}
// rust-analyzer 不需要响应，只需要更新内部状态
```

**Request vs Notification 对比：**

| 特性 | Request | Notification |
|-----|---------|-------------|
| 有 id | ✅ | ❌ |
| 需要响应 | ✅ | ❌ |
| 典型用途 | 查询（补全、定义） | 通知（文件变化） |
| 编辑器等待 | ✅ | ❌ |

**在 rust-analyzer 源码中的体现：**

```rust
// rust-analyzer/crates/rust-analyzer/src/handlers/request.rs
pub(crate) fn handle_completion(
    snap: GlobalStateSnapshot,
    params: lsp_types::CompletionParams,
) -> Result<Option<lsp_types::CompletionResponse>> {
    // 返回 Result → 是 Request
}

// rust-analyzer/crates/rust-analyzer/src/handlers/notification.rs
pub(crate) fn handle_did_change_text_document(
    state: &mut GlobalState,
    params: lsp_types::DidChangeTextDocumentParams,
) -> Result<()> {
    // 没有返回内容 → 是 Notification
}
```

---

### 核心概念2：Handler - 请求处理函数 📐

**一句话：Handler 是处理特定 LSP 请求的函数，从参数到响应的转换逻辑。**

```rust
// Handler 的签名模式
fn handle_xxx(
    snap: GlobalStateSnapshot,  // 数据库快照（只读）
    params: XxxParams,          // LSP 请求参数
) -> Result<XxxResponse>        // LSP 响应

// 示例：跳转定义 Handler
pub(crate) fn handle_goto_definition(
    snap: GlobalStateSnapshot,
    params: lsp_types::GotoDefinitionParams,
) -> Result<Option<lsp_types::GotoDefinitionResponse>> {
    // 1. 从 LSP 参数提取位置信息
    let position = from_proto::file_position(&snap, params.text_document_position_params)?;

    // 2. 调用 IDE 功能
    let nav_info = snap.analysis.goto_definition(position)?;

    // 3. 转换为 LSP 响应格式
    let res = to_proto::goto_definition_response(&snap, nav_info)?;

    Ok(res)
}
```

**Handler 的职责：**

```
┌─────────────────────────────────────────────────────────────┐
│                        Handler                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   LSP 参数                       IDE 功能                    │
│   ┌────────────────┐            ┌────────────────┐         │
│   │ CompletionParams│    ────▶  │ Analysis::     │         │
│   │ GotoDefParams   │   转换    │  completions() │         │
│   │ HoverParams     │    到     │  goto_def()    │         │
│   └────────────────┘   内部类型  │  hover()       │         │
│                                  └────────────────┘         │
│                                         │                   │
│                                         ▼                   │
│   LSP 响应                        IDE 结果                   │
│   ┌────────────────┐            ┌────────────────┐         │
│   │CompletionResponse│   ◀────  │ Vec<Completion>│         │
│   │GotoDefResponse  │   转换    │ NavInfo        │         │
│   │HoverResponse    │    从     │ HoverResult    │         │
│   └────────────────┘   内部类型  └────────────────┘         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**在 rust-analyzer 源码中的体现：**

```rust
// 请求分发（main_loop.rs）
match event {
    Event::Lsp(lsp_server::Message::Request(req)) => {
        // 根据 method 分发到对应 Handler
        dispatcher
            .on::<lsp_types::request::Completion>(handle_completion)
            .on::<lsp_types::request::GotoDefinition>(handle_goto_definition)
            .on::<lsp_types::request::HoverRequest>(handle_hover)
            // ...更多 Handler
            .finish();
    }
}
```

---

### 核心概念3：GlobalState - 服务器全局状态 🔧

**一句话：GlobalState 包含数据库和运行时状态，是 LSP 服务器的"大脑"。**

```rust
// rust-analyzer/crates/rust-analyzer/src/global_state.rs
pub struct GlobalState {
    /// 发送响应的通道
    sender: Sender<lsp_server::Message>,

    /// 请求队列
    req_queue: ReqQueue,

    /// 任务池（后台任务）
    task_pool: TaskPool<Task>,

    /// 数据库（核心！）
    analysis_host: AnalysisHost,

    /// VFS（虚拟文件系统）
    vfs: Arc<RwLock<Vfs>>,

    /// 当前打开的文件
    mem_docs: MemDocs,

    /// 配置
    config: Config,

    // ... 更多字段
}

impl GlobalState {
    /// 创建数据库快照（用于处理请求）
    pub fn snapshot(&self) -> GlobalStateSnapshot {
        GlobalStateSnapshot {
            analysis: self.analysis_host.analysis(),
            vfs: Arc::clone(&self.vfs),
            // ...
        }
    }

    /// 处理文件变化
    pub fn on_file_change(&mut self, changes: Vec<FileChange>) {
        for change in changes {
            self.analysis_host.apply_change(change);
        }
    }
}
```

**GlobalState 的组成：**

```
┌─────────────────────────────────────────────────────────────┐
│                      GlobalState                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   通信层                         数据层                      │
│   ┌─────────────────┐           ┌─────────────────┐        │
│   │ sender          │           │ analysis_host   │        │
│   │ (响应发送)       │           │ (Salsa 数据库)   │        │
│   ├─────────────────┤           ├─────────────────┤        │
│   │ req_queue       │           │ vfs             │        │
│   │ (请求队列)       │           │ (虚拟文件系统)   │        │
│   └─────────────────┘           └─────────────────┘        │
│                                                             │
│   运行时                         配置                        │
│   ┌─────────────────┐           ┌─────────────────┐        │
│   │ task_pool       │           │ config          │        │
│   │ (后台任务池)     │           │ (用户配置)       │        │
│   ├─────────────────┤           └─────────────────┘        │
│   │ mem_docs        │                                      │
│   │ (打开的文档)     │                                      │
│   └─────────────────┘                                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

### 扩展概念4：TextDocumentSync - 文档同步模式

**一句话：TextDocumentSync 定义编辑器如何将文档变化同步给服务器。**

```rust
// 两种同步模式
enum TextDocumentSyncKind {
    None = 0,
    Full = 1,        // 发送完整内容
    Incremental = 2, // 只发送变化
}

// rust-analyzer 使用增量同步
{
    "textDocumentSync": {
        "change": 2,  // Incremental
        "openClose": true,
        "save": { "includeText": false }
    }
}

// 增量变化格式
{
    "contentChanges": [
        {
            "range": {
                "start": { "line": 5, "character": 10 },
                "end": { "line": 5, "character": 10 }
            },
            "text": "a"  // 在位置插入 "a"
        }
    ]
}
```

---

### 扩展概念5：Capabilities - 服务器能力声明

**一句话：Capabilities 告诉编辑器服务器支持哪些功能。**

```rust
// Initialize 响应中声明能力
{
    "capabilities": {
        "completionProvider": {
            "triggerCharacters": [".", ":", "<"],
            "resolveProvider": true
        },
        "hoverProvider": true,
        "definitionProvider": true,
        "referencesProvider": true,
        "documentFormattingProvider": true,
        "renameProvider": {
            "prepareProvider": true
        },
        "codeActionProvider": {
            "codeActionKinds": ["quickfix", "refactor"]
        },
        // ... 更多能力
    }
}

// 编辑器根据 Capabilities 显示/隐藏功能
// 如果 definitionProvider: false → 禁用"跳转定义"菜单
```

---

## 4. 【最小可用】

掌握以下内容，就能理解 rust-analyzer 的 LSP 集成：

### 4.1 理解消息流程

```
编辑器                    rust-analyzer
   │                           │
   ├── Initialize ────────────▶│
   │◀── InitializeResult ──────┤
   │                           │
   ├── Initialized ───────────▶│  (Notification)
   │                           │
   ├── textDocument/didOpen ──▶│  (Notification)
   │                           │
   ├── textDocument/completion▶│  (Request)
   │◀── CompletionList ────────┤
   │                           │
   ├── textDocument/didChange ▶│  (Notification)
   │                           │
   ├── shutdown ──────────────▶│
   │◀── null ──────────────────┤
   │                           │
   └── exit ──────────────────▶│
```

### 4.2 理解 Handler 模式

```rust
// 每个 LSP 请求对应一个 Handler
fn handle_xxx(
    snap: GlobalStateSnapshot,  // 只读数据库快照
    params: XxxParams,          // 请求参数
) -> Result<XxxResponse>        // 响应

// 常见 Handler
handle_completion       // textDocument/completion
handle_goto_definition  // textDocument/definition
handle_hover            // textDocument/hover
handle_references       // textDocument/references
handle_rename           // textDocument/rename
```

### 4.3 理解 GlobalState

```rust
// GlobalState 是服务器的"大脑"
let state = GlobalState::new(sender, config);

// 创建快照处理请求
let snapshot = state.snapshot();
let result = handle_xxx(snapshot, params);

// 处理文件变化
state.on_file_change(changes);
```

### 4.4 理解 from_proto / to_proto

```rust
// from_proto: LSP 类型 → 内部类型
let position = from_proto::file_position(&snap, lsp_position)?;

// to_proto: 内部类型 → LSP 类型
let response = to_proto::completion_items(&snap, completions)?;
```

**这些知识足以：**
- 理解 rust-analyzer 如何与编辑器通信
- 找到特定 LSP 功能的实现位置
- 理解请求处理的完整流程

---

## 5. 【类比理解】

### 类比1：LSP Server = Express/Koa 服务器 🎨

**相似性：** 接收请求，路由分发，返回响应

```javascript
// Express 服务器
const app = express();

// 路由处理
app.get('/api/users/:id', (req, res) => {
    const user = db.findUser(req.params.id);
    res.json(user);
});

app.post('/api/users', (req, res) => {
    const user = db.createUser(req.body);
    res.json(user);
});

app.listen(3000);
```

```rust
// rust-analyzer LSP Server
impl GlobalState {
    fn main_loop(&mut self) {
        loop {
            match self.recv_event() {
                // 路由处理
                Request::Completion(params) => {
                    let result = handle_completion(self.snapshot(), params);
                    self.send_response(result);
                }
                Request::GotoDefinition(params) => {
                    let result = handle_goto_definition(self.snapshot(), params);
                    self.send_response(result);
                }
                // ...
            }
        }
    }
}
```

---

### 类比2：Request/Notification = HTTP Request/WebSocket Push 📐

**相似性：** 有/无响应的消息类型

```javascript
// HTTP Request：需要响应
fetch('/api/data')
    .then(res => res.json())
    .then(data => console.log(data));  // 等待响应

// WebSocket Push：不需要响应
socket.on('update', (data) => {
    // 服务器推送，不需要回复
    updateUI(data);
});
```

```rust
// LSP Request：需要响应
// textDocument/completion → CompletionList

// LSP Notification：不需要响应
// textDocument/didChange → (无响应)
```

---

### 类比3：Handler = 路由处理函数 🛣️

**相似性：** 处理特定类型的请求

```javascript
// Express 路由处理函数
app.get('/api/users/:id', async (req, res) => {
    const { id } = req.params;           // 提取参数
    const user = await db.getUser(id);   // 业务逻辑
    res.json(userToDTO(user));           // 转换响应
});
```

```rust
// LSP Handler
pub fn handle_goto_definition(
    snap: GlobalStateSnapshot,
    params: GotoDefinitionParams,        // 提取参数
) -> Result<GotoDefinitionResponse> {
    let position = from_proto::file_position(&snap, params)?;
    let nav = snap.analysis.goto_definition(position)?;  // 业务逻辑
    to_proto::goto_definition_response(&snap, nav)       // 转换响应
}
```

---

### 类比4：GlobalState = Express app context 🌐

**相似性：** 服务器的全局状态和上下文

```javascript
// Express app 上下文
const app = express();
app.locals.db = database;           // 数据库连接
app.locals.config = loadConfig();   // 配置
app.locals.cache = new Cache();     // 缓存

// 在路由中使用
app.get('/api/data', (req, res) => {
    const db = req.app.locals.db;
    // ...
});
```

```rust
// GlobalState 全局状态
struct GlobalState {
    analysis_host: AnalysisHost,  // 数据库
    config: Config,               // 配置
    vfs: Vfs,                     // 文件缓存
}

// 在 Handler 中使用
fn handle_xxx(snap: GlobalStateSnapshot) {
    let analysis = snap.analysis;
    // ...
}
```

---

### 类比5：Capabilities = OpenAPI/Swagger 规范 📋

**相似性：** 声明 API 能力

```yaml
# OpenAPI 规范
openapi: 3.0.0
paths:
  /users:
    get:
      summary: List users
      responses:
        200:
          description: User list
    post:
      summary: Create user
  /users/{id}:
    get:
      summary: Get user by ID
```

```json
// LSP Capabilities
{
    "capabilities": {
        "completionProvider": { "triggerCharacters": [".", ":"] },
        "definitionProvider": true,
        "hoverProvider": true,
        "referencesProvider": true
    }
}
```

---

### 类比总结表

| LSP 概念 | 前端类比 | 相似点 |
|---------|---------|--------|
| LSP Server | Express/Koa | 请求/响应服务器 |
| Request | HTTP Request | 需要响应 |
| Notification | WebSocket Push | 不需要响应 |
| Handler | 路由处理函数 | 处理特定请求 |
| GlobalState | app context | 全局状态 |
| Capabilities | OpenAPI spec | 能力声明 |
| TextDocumentSync | 实时协作同步 | 文档变化传输 |

---

## 6. 【反直觉点】

### 误区1："LSP 只支持代码补全" ❌

**为什么错？**
- LSP 定义了几十种功能：补全、跳转、悬停、重命名、格式化...
- rust-analyzer 实现了大部分 LSP 功能
- 还有很多扩展功能（如 inlay hints、semantic tokens）

**为什么人们容易这样错？**
因为代码补全是最明显的 IDE 功能，容易以为只有这个。

**正确理解：**

```
LSP 支持的功能（部分）：
┌─────────────────────────────────────────────────────────────┐
│  导航                    编辑辅助              代码智能      │
├─────────────────────────────────────────────────────────────┤
│  · 跳转定义              · 代码格式化          · 代码补全    │
│  · 跳转声明              · 范围格式化          · 签名帮助    │
│  · 跳转类型定义          · 代码动作            · 悬停提示    │
│  · 跳转实现              · 代码镜头            · 诊断信息    │
│  · 查找引用              · 重命名              · 符号搜索    │
│  · 调用层次              · 折叠范围            · 高亮        │
│  · 类型层次              · 选择范围            · 链接        │
└─────────────────────────────────────────────────────────────┘

rust-analyzer 扩展功能：
  · Inlay Hints (类型提示)
  · Semantic Tokens (语义高亮)
  · Expand Macro
  · View HIR/MIR
  · Run/Debug
  ...
```

---

### 误区2："每次编辑都发送完整文件内容" ❌

**为什么错？**
- LSP 支持增量同步（Incremental Sync）
- rust-analyzer 使用增量同步模式
- 只发送变化的部分，而不是整个文件

**为什么人们容易这样错？**
因为直觉上"文件变了就发送文件"。

**正确理解：**

```json
// Full Sync（低效）
{
    "method": "textDocument/didChange",
    "params": {
        "textDocument": { "uri": "file:///foo.rs" },
        "contentChanges": [
            { "text": "整个文件内容...可能几千行" }
        ]
    }
}

// Incremental Sync（高效）
{
    "method": "textDocument/didChange",
    "params": {
        "textDocument": { "uri": "file:///foo.rs" },
        "contentChanges": [
            {
                "range": {
                    "start": { "line": 10, "character": 5 },
                    "end": { "line": 10, "character": 5 }
                },
                "text": "a"  // 只发送插入的 "a"
            }
        ]
    }
}
```

**效果对比：**
- Full Sync：用户输入一个字符 → 发送 10KB
- Incremental Sync：用户输入一个字符 → 发送 ~100 字节

---

### 误区3："rust-analyzer 只能在 VSCode 使用" ❌

**为什么错？**
- rust-analyzer 是标准的 LSP 服务器
- 任何支持 LSP 的编辑器都可以使用
- 包括：Vim/Neovim, Emacs, IntelliJ, Sublime Text, Helix, Zed...

**为什么人们容易这样错？**
因为 VSCode 是 rust-analyzer 的主要开发/测试平台。

**正确理解：**

```
支持 rust-analyzer 的编辑器：

  ┌─────────────────┬──────────────────────────────────────┐
  │     编辑器      │              配置方式                │
  ├─────────────────┼──────────────────────────────────────┤
  │  VSCode         │  安装 rust-analyzer 扩展             │
  │  Neovim         │  nvim-lspconfig + rust-analyzer     │
  │  Emacs          │  lsp-mode / eglot + rust-analyzer   │
  │  IntelliJ IDEA  │  内置 Rust 插件                      │
  │  Helix          │  内置支持                            │
  │  Zed            │  内置支持                            │
  │  Sublime Text   │  LSP 插件 + rust-analyzer           │
  └─────────────────┴──────────────────────────────────────┘
```

---

## 7. 【实战代码】

```rust
//! LSP 集成模拟
//! 展示请求处理和消息路由的核心机制

use std::collections::HashMap;
use serde::{Deserialize, Serialize};
use serde_json::{json, Value};

// ===== 1. LSP 消息类型 =====

#[derive(Debug, Deserialize)]
struct LspMessage {
    jsonrpc: String,
    #[serde(default)]
    id: Option<i64>,  // Request 有 id，Notification 没有
    method: String,
    #[serde(default)]
    params: Value,
}

#[derive(Debug, Serialize)]
struct LspResponse {
    jsonrpc: String,
    id: i64,
    #[serde(skip_serializing_if = "Option::is_none")]
    result: Option<Value>,
    #[serde(skip_serializing_if = "Option::is_none")]
    error: Option<LspError>,
}

#[derive(Debug, Serialize)]
struct LspError {
    code: i32,
    message: String,
}

// ===== 2. 内部数据结构 =====

#[derive(Debug, Clone)]
struct Position {
    line: u32,
    character: u32,
}

#[derive(Debug, Clone)]
struct FilePosition {
    file: String,
    position: Position,
}

#[derive(Debug, Clone)]
struct CompletionItem {
    label: String,
    kind: String,
}

#[derive(Debug, Clone)]
struct HoverInfo {
    contents: String,
}

#[derive(Debug, Clone)]
struct Definition {
    file: String,
    line: u32,
}

// ===== 3. 模拟 IDE 功能 =====

struct Analysis {
    files: HashMap<String, String>,
}

impl Analysis {
    fn new() -> Self {
        Self { files: HashMap::new() }
    }

    fn set_file(&mut self, uri: &str, content: String) {
        println!("  [Analysis] 更新文件: {}", uri);
        self.files.insert(uri.to_string(), content);
    }

    fn completions(&self, pos: &FilePosition) -> Vec<CompletionItem> {
        println!("  [Analysis] 计算补全: {}:{}:{}", pos.file, pos.position.line, pos.position.character);

        // 模拟补全
        vec![
            CompletionItem { label: "println!".to_string(), kind: "Macro".to_string() },
            CompletionItem { label: "print!".to_string(), kind: "Macro".to_string() },
            CompletionItem { label: "format!".to_string(), kind: "Macro".to_string() },
        ]
    }

    fn hover(&self, pos: &FilePosition) -> Option<HoverInfo> {
        println!("  [Analysis] 计算悬停: {}:{}:{}", pos.file, pos.position.line, pos.position.character);

        Some(HoverInfo {
            contents: "```rust\nfn main()\n```\n\nThe main function.".to_string(),
        })
    }

    fn goto_definition(&self, pos: &FilePosition) -> Option<Definition> {
        println!("  [Analysis] 计算定义: {}:{}:{}", pos.file, pos.position.line, pos.position.character);

        Some(Definition {
            file: pos.file.clone(),
            line: 1,
        })
    }
}

// ===== 4. LSP Server =====

struct LspServer {
    analysis: Analysis,
    initialized: bool,
}

impl LspServer {
    fn new() -> Self {
        Self {
            analysis: Analysis::new(),
            initialized: false,
        }
    }

    /// 主入口：处理消息
    fn handle_message(&mut self, msg: &str) -> Option<String> {
        let message: LspMessage = match serde_json::from_str(msg) {
            Ok(m) => m,
            Err(e) => {
                println!("[Error] 解析消息失败: {}", e);
                return None;
            }
        };

        println!("\n[Recv] method: {}, id: {:?}", message.method, message.id);

        match message.id {
            Some(id) => {
                // Request：需要响应
                let result = self.handle_request(&message.method, &message.params);
                let response = LspResponse {
                    jsonrpc: "2.0".to_string(),
                    id,
                    result: Some(result),
                    error: None,
                };
                let json = serde_json::to_string_pretty(&response).unwrap();
                println!("[Send] Response:\n{}", json);
                Some(json)
            }
            None => {
                // Notification：不需要响应
                self.handle_notification(&message.method, &message.params);
                None
            }
        }
    }

    /// 处理 Request
    fn handle_request(&self, method: &str, params: &Value) -> Value {
        match method {
            "initialize" => self.handle_initialize(),
            "textDocument/completion" => self.handle_completion(params),
            "textDocument/hover" => self.handle_hover(params),
            "textDocument/definition" => self.handle_goto_definition(params),
            "shutdown" => json!(null),
            _ => {
                println!("  [Warn] 未知方法: {}", method);
                json!(null)
            }
        }
    }

    /// 处理 Notification
    fn handle_notification(&mut self, method: &str, params: &Value) {
        match method {
            "initialized" => {
                println!("  [Handler] 客户端已初始化");
                self.initialized = true;
            }
            "textDocument/didOpen" => self.handle_did_open(params),
            "textDocument/didChange" => self.handle_did_change(params),
            "exit" => {
                println!("  [Handler] 退出");
            }
            _ => {
                println!("  [Warn] 未知通知: {}", method);
            }
        }
    }

    // ===== Request Handlers =====

    fn handle_initialize(&self) -> Value {
        println!("  [Handler] Initialize");
        json!({
            "capabilities": {
                "completionProvider": {
                    "triggerCharacters": [".", ":", "<"]
                },
                "hoverProvider": true,
                "definitionProvider": true,
                "textDocumentSync": {
                    "change": 2,  // Incremental
                    "openClose": true
                }
            },
            "serverInfo": {
                "name": "demo-lsp-server",
                "version": "0.1.0"
            }
        })
    }

    fn handle_completion(&self, params: &Value) -> Value {
        let pos = self.extract_position(params);
        let completions = self.analysis.completions(&pos);

        let items: Vec<Value> = completions.iter().map(|c| {
            json!({
                "label": c.label,
                "kind": if c.kind == "Macro" { 15 } else { 1 }
            })
        }).collect();

        json!({ "items": items })
    }

    fn handle_hover(&self, params: &Value) -> Value {
        let pos = self.extract_position(params);
        match self.analysis.hover(&pos) {
            Some(hover) => json!({
                "contents": {
                    "kind": "markdown",
                    "value": hover.contents
                }
            }),
            None => json!(null),
        }
    }

    fn handle_goto_definition(&self, params: &Value) -> Value {
        let pos = self.extract_position(params);
        match self.analysis.goto_definition(&pos) {
            Some(def) => json!({
                "uri": def.file,
                "range": {
                    "start": { "line": def.line, "character": 0 },
                    "end": { "line": def.line, "character": 0 }
                }
            }),
            None => json!(null),
        }
    }

    // ===== Notification Handlers =====

    fn handle_did_open(&mut self, params: &Value) {
        let uri = params["textDocument"]["uri"].as_str().unwrap_or("");
        let text = params["textDocument"]["text"].as_str().unwrap_or("");
        println!("  [Handler] didOpen: {}", uri);
        self.analysis.set_file(uri, text.to_string());
    }

    fn handle_did_change(&mut self, params: &Value) {
        let uri = params["textDocument"]["uri"].as_str().unwrap_or("");
        println!("  [Handler] didChange: {}", uri);

        // 处理增量变化
        if let Some(changes) = params["contentChanges"].as_array() {
            for change in changes {
                if let Some(text) = change["text"].as_str() {
                    if change["range"].is_null() {
                        // Full sync
                        self.analysis.set_file(uri, text.to_string());
                    } else {
                        // Incremental sync（简化处理）
                        println!("  [Handler] 增量更新: {:?}", change["range"]);
                    }
                }
            }
        }
    }

    // ===== Helper =====

    fn extract_position(&self, params: &Value) -> FilePosition {
        let uri = params["textDocument"]["uri"].as_str()
            .or_else(|| params["textDocumentPosition"]["textDocument"]["uri"].as_str())
            .unwrap_or("");

        let pos = &params["position"];
        let pos = if pos.is_null() { &params["textDocumentPosition"]["position"] } else { pos };

        FilePosition {
            file: uri.to_string(),
            position: Position {
                line: pos["line"].as_u64().unwrap_or(0) as u32,
                character: pos["character"].as_u64().unwrap_or(0) as u32,
            },
        }
    }
}

// ===== 5. 演示 =====

fn main() {
    println!("=== LSP 集成模拟 ===\n");

    let mut server = LspServer::new();

    // 1. Initialize 请求
    println!("--- 1. Initialize 握手 ---");
    let init_request = json!({
        "jsonrpc": "2.0",
        "id": 1,
        "method": "initialize",
        "params": {
            "capabilities": {}
        }
    }).to_string();
    server.handle_message(&init_request);

    // 2. Initialized 通知
    println!("\n--- 2. Initialized 通知 ---");
    let initialized = json!({
        "jsonrpc": "2.0",
        "method": "initialized",
        "params": {}
    }).to_string();
    server.handle_message(&initialized);

    // 3. 打开文件
    println!("\n--- 3. 打开文件 ---");
    let did_open = json!({
        "jsonrpc": "2.0",
        "method": "textDocument/didOpen",
        "params": {
            "textDocument": {
                "uri": "file:///main.rs",
                "languageId": "rust",
                "version": 1,
                "text": "fn main() {\n    println!(\"Hello\");\n}"
            }
        }
    }).to_string();
    server.handle_message(&did_open);

    // 4. 代码补全请求
    println!("\n--- 4. 代码补全 ---");
    let completion = json!({
        "jsonrpc": "2.0",
        "id": 2,
        "method": "textDocument/completion",
        "params": {
            "textDocument": { "uri": "file:///main.rs" },
            "position": { "line": 1, "character": 10 }
        }
    }).to_string();
    server.handle_message(&completion);

    // 5. 悬停请求
    println!("\n--- 5. 悬停提示 ---");
    let hover = json!({
        "jsonrpc": "2.0",
        "id": 3,
        "method": "textDocument/hover",
        "params": {
            "textDocument": { "uri": "file:///main.rs" },
            "position": { "line": 0, "character": 3 }
        }
    }).to_string();
    server.handle_message(&hover);

    // 6. 跳转定义
    println!("\n--- 6. 跳转定义 ---");
    let goto_def = json!({
        "jsonrpc": "2.0",
        "id": 4,
        "method": "textDocument/definition",
        "params": {
            "textDocument": { "uri": "file:///main.rs" },
            "position": { "line": 0, "character": 3 }
        }
    }).to_string();
    server.handle_message(&goto_def);

    // 7. 文件变化（增量同步）
    println!("\n--- 7. 文件变化（增量同步）---");
    let did_change = json!({
        "jsonrpc": "2.0",
        "method": "textDocument/didChange",
        "params": {
            "textDocument": { "uri": "file:///main.rs", "version": 2 },
            "contentChanges": [
                {
                    "range": {
                        "start": { "line": 1, "character": 13 },
                        "end": { "line": 1, "character": 18 }
                    },
                    "text": "World"
                }
            ]
        }
    }).to_string();
    server.handle_message(&did_change);

    // 8. Shutdown
    println!("\n--- 8. Shutdown ---");
    let shutdown = json!({
        "jsonrpc": "2.0",
        "id": 5,
        "method": "shutdown",
        "params": null
    }).to_string();
    server.handle_message(&shutdown);

    // 9. Exit
    println!("\n--- 9. Exit ---");
    let exit = json!({
        "jsonrpc": "2.0",
        "method": "exit",
        "params": null
    }).to_string();
    server.handle_message(&exit);

    println!("\n=== 演示完成 ===");
}
```

**运行输出示例：**

```
=== LSP 集成模拟 ===

--- 1. Initialize 握手 ---

[Recv] method: initialize, id: Some(1)
  [Handler] Initialize
[Send] Response:
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "capabilities": {
      "completionProvider": { "triggerCharacters": [".", ":", "<"] },
      "definitionProvider": true,
      "hoverProvider": true,
      "textDocumentSync": { "change": 2, "openClose": true }
    },
    "serverInfo": { "name": "demo-lsp-server", "version": "0.1.0" }
  }
}

--- 2. Initialized 通知 ---

[Recv] method: initialized, id: None
  [Handler] 客户端已初始化

--- 3. 打开文件 ---

[Recv] method: textDocument/didOpen, id: None
  [Handler] didOpen: file:///main.rs
  [Analysis] 更新文件: file:///main.rs

--- 4. 代码补全 ---

[Recv] method: textDocument/completion, id: Some(2)
  [Analysis] 计算补全: file:///main.rs:1:10
[Send] Response:
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "items": [
      { "kind": 15, "label": "println!" },
      { "kind": 15, "label": "print!" },
      { "kind": 15, "label": "format!" }
    ]
  }
}

--- 5. 悬停提示 ---

[Recv] method: textDocument/hover, id: Some(3)
  [Analysis] 计算悬停: file:///main.rs:0:3
[Send] Response:
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "contents": {
      "kind": "markdown",
      "value": "```rust\nfn main()\n```\n\nThe main function."
    }
  }
}

--- 6. 跳转定义 ---

[Recv] method: textDocument/definition, id: Some(4)
  [Analysis] 计算定义: file:///main.rs:0:3
[Send] Response:
{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "range": { "end": { "character": 0, "line": 1 }, "start": { "character": 0, "line": 1 } },
    "uri": "file:///main.rs"
  }
}

--- 7. 文件变化（增量同步）---

[Recv] method: textDocument/didChange, id: None
  [Handler] didChange: file:///main.rs
  [Handler] 增量更新: {"end":{"character":18,"line":1},"start":{"character":13,"line":1}}

--- 8. Shutdown ---

[Recv] method: shutdown, id: Some(5)
[Send] Response:
{
  "jsonrpc": "2.0",
  "id": 5,
  "result": null
}

--- 9. Exit ---

[Recv] method: exit, id: None
  [Handler] 退出

=== 演示完成 ===
```

---

## 8. 【面试必问】

### 问题1："LSP 是什么？rust-analyzer 如何与编辑器通信？"

**普通回答（❌ 不出彩）：**
"LSP 是语言服务器协议，rust-analyzer 通过它和编辑器通信。"

**出彩回答（✅ 推荐）：**

> **LSP (Language Server Protocol) 是微软定义的 IDE 功能标准协议：**
>
> **1. 解决的问题：**
> - 没有 LSP：每个编辑器都要写一套语言支持
> - 有 LSP：语言服务器写一次，所有支持 LSP 的编辑器都能用
>
> **2. 通信方式：**
> - 使用 JSON-RPC 2.0 协议
> - 两种消息：Request（需要响应）、Notification（不需要响应）
> - 通常通过 stdin/stdout 通信
>
> **3. 典型流程：**
> ```
> 编辑器 ─── Initialize ───▶ rust-analyzer
>        ◀── Capabilities ───
>        ─── didOpen ───────▶ (通知)
>        ─── completion ────▶ (请求)
>        ◀── CompletionList ─
> ```
>
> **4. rust-analyzer 的实现：**
> - `GlobalState` 管理服务器状态和数据库
> - 每个 LSP 方法对应一个 Handler 函数
> - Handler 调用 ide crate 的分析功能
> - `from_proto`/`to_proto` 处理类型转换

**为什么这个回答出彩？**
1. ✅ 说明 LSP 解决的问题
2. ✅ 介绍通信协议
3. ✅ 展示典型流程
4. ✅ 联系 rust-analyzer 实现

---

### 问题2："rust-analyzer 如何处理一个代码补全请求？"

**普通回答（❌ 不出彩）：**
"收到请求后调用补全函数返回结果。"

**出彩回答（✅ 推荐）：**

> **代码补全请求的完整处理流程：**
>
> **1. 接收和解析：**
> ```json
> {
>     "id": 1,
>     "method": "textDocument/completion",
>     "params": { "textDocument": {"uri": "..."}, "position": {...} }
> }
> ```
>
> **2. 路由分发：**
> ```rust
> // main_loop.rs
> dispatcher.on::<Completion>(handle_completion)
> ```
>
> **3. Handler 处理：**
> ```rust
> fn handle_completion(snap: GlobalStateSnapshot, params: CompletionParams) {
>     // a. 转换参数
>     let position = from_proto::file_position(&snap, params)?;
>
>     // b. 调用 IDE 分析
>     let completions = snap.analysis.completions(position)?;
>
>     // c. 转换结果
>     to_proto::completion_items(&snap, completions)
> }
> ```
>
> **4. IDE 层处理：**
> ```rust
> // ide/src/completion.rs
> pub fn completions(db: &RootDatabase, position: FilePosition) -> Vec<CompletionItem> {
>     let sema = Semantics::new(db);
>     // 使用 HIR 和类型信息生成补全项
> }
> ```
>
> **5. 返回响应：**
> ```json
> {
>     "id": 1,
>     "result": { "items": [...] }
> }
> ```
>
> **关键点：**
> - Handler 使用 Snapshot，不阻塞主线程
> - IDE 功能基于 Salsa 查询，自动缓存

**为什么这个回答出彩？**
1. ✅ 完整展示流程
2. ✅ 有代码示例
3. ✅ 分层说明
4. ✅ 提到关键技术点

---

## 9. 【化骨绵掌】

### 卡片1：直觉理解 - LSP 是什么 🎯

**一句话：** LSP 是编辑器和语言服务器之间的"通用语言"。

**类比：**
```javascript
// 像 REST API
GET /api/completion?file=foo.rs&line=10
```

**应用：** 让 rust-analyzer 支持所有 LSP 编辑器（VSCode, Vim, Emacs...）。

---

### 卡片2：核心概念 - Request vs Notification 📐

**一句话：** Request 要响应，Notification 不用。

**区分：**
```json
Request:      { "id": 1, "method": "..." }  // 有 id
Notification: { "method": "..." }           // 无 id
```

**应用：** 补全/定义是 Request，文件变化是 Notification。

---

### 卡片3：核心概念 - Handler 🛣️

**一句话：** Handler 是处理特定 LSP 请求的函数。

**模式：**
```rust
fn handle_xxx(
    snap: GlobalStateSnapshot,  // 只读数据库
    params: XxxParams,          // LSP 参数
) -> Result<XxxResponse>        // LSP 响应
```

**应用：** 每个 LSP 方法对应一个 Handler。

---

### 卡片4：核心概念 - GlobalState 🌐

**一句话：** GlobalState 是服务器的大脑，包含数据库和状态。

**组成：**
```rust
GlobalState {
    analysis_host,  // 数据库
    vfs,           // 文件系统
    config,        // 配置
    sender,        // 响应发送
}
```

**应用：** Handler 通过 `state.snapshot()` 获取只读视图。

---

### 卡片5：通信协议 - JSON-RPC 🔧

**一句话：** JSON-RPC 是 LSP 使用的底层协议。

**格式：**
```json
Request:  { "jsonrpc": "2.0", "id": 1, "method": "...", "params": {...} }
Response: { "jsonrpc": "2.0", "id": 1, "result": {...} }
```

**应用：** rust-analyzer 使用 lsp-server crate 处理协议。

---

### 卡片6：能力声明 - Capabilities 📋

**一句话：** Capabilities 告诉编辑器服务器支持哪些功能。

**示例：**
```json
{
    "completionProvider": true,
    "hoverProvider": true,
    "definitionProvider": true
}
```

**应用：** 编辑器根据 Capabilities 显示/隐藏功能按钮。

---

### 卡片7：文档同步 - TextDocumentSync ⚡

**一句话：** 增量同步只发送变化，而不是整个文件。

**对比：**
```
Full:        发送整个文件 (10KB)
Incremental: 发送变化 { range, text: "a" } (100B)
```

**应用：** rust-analyzer 使用增量同步提高性能。

---

### 卡片8：类型转换 - from_proto/to_proto 🔄

**一句话：** 在 LSP 类型和内部类型之间转换。

**使用：**
```rust
// LSP → 内部
let pos = from_proto::file_position(&snap, lsp_pos)?;

// 内部 → LSP
let resp = to_proto::completion_items(&snap, items)?;
```

**应用：** Handler 开头用 from_proto，结尾用 to_proto。

---

### 卡片9：主循环 - main_loop 🔁

**一句话：** main_loop 是事件处理的核心，分发所有消息。

**结构：**
```rust
loop {
    match recv_event() {
        Event::Lsp(Request(r)) => dispatch_request(r),
        Event::Lsp(Notification(n)) => dispatch_notification(n),
        Event::Task(t) => handle_task(t),
    }
}
```

**应用：** 所有 LSP 消息都经过 main_loop。

---

### 卡片10：总结与实践 🚀

**一句话：** 理解 LSP 集成后，可以定位任何 IDE 功能的实现。

**查找指南：**
```
补全功能 → handlers/request.rs::handle_completion
         → ide/src/completion.rs

跳转定义 → handlers/request.rs::handle_goto_definition
         → ide/src/goto_definition.rs
```

**延伸学习：**
1. LSP 规范 → https://microsoft.github.io/language-server-protocol/
2. rust-analyzer main_loop → main_loop.rs
3. Handler 实现 → handlers/ 目录

---

## 10. 【一句话总结】

**LSP 集成是 rust-analyzer 与编辑器通信的桥梁，通过 JSON-RPC 协议接收编辑器请求，由 Handler 函数转换为内部查询调用 IDE 分析功能，最后将结果转换为 LSP 标准响应，实现"写一次，到处用"的跨编辑器支持。**

---

## 附录

### 学习检查清单

- [ ] 能区分 Request 和 Notification
- [ ] 理解 Handler 的职责和签名
- [ ] 知道 GlobalState 的组成
- [ ] 理解增量同步（TextDocumentSync）
- [ ] 知道 Capabilities 的作用
- [ ] 能跟踪一个 LSP 请求的完整处理流程

### 下一步学习

1. **LSP 规范** - 了解完整的协议定义
2. **rust-analyzer 源码** - 阅读 main_loop.rs 和 handlers/
3. **lsp-server crate** - 了解协议处理库

### 参考资源

- [LSP 官方规范](https://microsoft.github.io/language-server-protocol/)
- [rust-analyzer LSP 扩展](https://rust-analyzer.github.io/dev/lsp-extensions.html)
- [lsp-server crate](https://docs.rs/lsp-server/)
- [JSON-RPC 2.0 规范](https://www.jsonrpc.org/specification)

---

**版本：** v1.0
**最后更新：** 2026-01-09
**知识点编号：** 04_rust-analyzer架构/05

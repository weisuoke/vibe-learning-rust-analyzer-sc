# LSP 协议

> rust-analyzer 源码学习 - LSP 与 IDE 集成知识点 #01

---

## 1. 【30字核心】

**LSP (Language Server Protocol) 是编辑器与语言服务器之间的标准通信协议，基于 JSON-RPC 实现跨编辑器的 IDE 功能复用。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题

### LSP 协议的第一性原理 🎯

#### 1. 最基础的定义

**LSP = JSON-RPC + IDE 功能定义**

仅此而已！LSP 本质上是一套基于 JSON-RPC 2.0 的 RPC 协议，定义了编辑器和语言服务器之间如何通信。

```
┌─────────────────────────────────────────────────────────────┐
│                    LSP 协议本质                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   JSON-RPC 2.0 (传输层)                                     │
│   ┌───────────────────────────────────────────────────────┐│
│   │  {"jsonrpc":"2.0","id":1,"method":"...","params":{}}  ││
│   └───────────────────────────────────────────────────────┘│
│                            +                                │
│   LSP 方法定义 (应用层)                                      │
│   ┌───────────────────────────────────────────────────────┐│
│   │  textDocument/completion, textDocument/definition,    ││
│   │  textDocument/hover, textDocument/rename, ...         ││
│   └───────────────────────────────────────────────────────┘│
│                            =                                │
│   标准化的 IDE 功能接口                                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

#### 2. 为什么需要 LSP？

**核心问题：M × N 问题**

想象一下没有 LSP 的世界：

```
没有 LSP：M 个编辑器 × N 种语言 = M × N 个实现

编辑器 (M=5)     语言 (N=10)      实现数量
├── VSCode       ├── Rust         5 × 10 = 50 个插件！
├── IntelliJ     ├── TypeScript
├── Vim          ├── Python       每个插件都要：
├── Emacs        ├── Go           - 理解编辑器 API
├── Sublime      ├── Java         - 实现语言分析
                 ├── ...          - 维护两边的兼容性

有了 LSP：M + N 个实现

编辑器 (M=5)          语言服务器 (N=10)
├── LSP Client  ◀────▶ rust-analyzer
├── LSP Client  ◀────▶ typescript-language-server
├── LSP Client  ◀────▶ pyright
├── LSP Client  ◀────▶ gopls
├── LSP Client  ◀────▶ jdtls

5 + 10 = 15 个实现！

从 O(M×N) 降到 O(M+N)
```

**LSP 的解决方案：**
- 定义**标准协议**，让编辑器和语言服务器解耦
- 编辑器只需实现一个 LSP 客户端
- 语言服务器只需实现一个 LSP 服务端
- 两边独立演进，互不影响

#### 3. LSP 的三层价值

##### 价值1：复用性 - 写一次，到处用

```
rust-analyzer 写一次 LSP 服务端：

  VSCode     ──┐
  IntelliJ   ──┼──▶ rust-analyzer
  Vim/Neovim ──┤
  Emacs      ──┤
  Helix      ──┤
  Zed        ──┘

所有编辑器都能用！
```

##### 价值2：标准化 - 统一的功能定义

```
LSP 定义的标准功能：
┌─────────────────────────────────────────┐
│ 文档同步    │ 语言特性      │ 工作区     │
├─────────────────────────────────────────┤
│ didOpen     │ completion    │ symbol     │
│ didChange   │ hover         │ applyEdit  │
│ didSave     │ definition    │ diagnostic │
│ didClose    │ references    │ config     │
│             │ rename        │            │
│             │ formatting    │            │
│             │ codeAction    │            │
└─────────────────────────────────────────┘
```

##### 价值3：演进性 - 协议可扩展

```
LSP 版本演进：
  LSP 3.0  → 基础功能
  LSP 3.16 → 语义高亮
  LSP 3.17 → Inlay Hints、Type Hierarchy

rust-analyzer 扩展：
  experimental/externalDocs
  experimental/openCargoToml
  rust-analyzer/runSingle
```

#### 4. 从第一性原理推导 LSP 设计

**推理链：**
```
1. IDE 功能需要语言理解（解析、类型推导等）
   ↓
2. 语言理解逻辑复杂，不应重复实现
   ↓
3. 需要将语言理解抽象成服务
   ↓
4. 服务需要与编辑器通信
   ↓
5. 通信需要标准协议
   ↓
6. 协议需要支持请求/响应模式
   ↓
7. JSON-RPC 是成熟的 RPC 协议
   ↓
8. LSP = JSON-RPC + IDE 功能定义
```

#### 5. 一句话总结第一性原理

**LSP 通过标准化 IDE 功能的通信协议，将 M×N 问题简化为 M+N 问题，实现语言服务器的跨编辑器复用。**

---

## 3. 【核心概念】

### 核心概念1：JSON-RPC 2.0 消息格式 🔢

**一句话：JSON-RPC 是 LSP 的传输层协议，定义了请求、响应、通知三种消息格式。**

```rust
// ===== Request (请求) =====
// 客户端 → 服务端，需要响应
{
    "jsonrpc": "2.0",
    "id": 1,                    // 请求标识符（整数或字符串）
    "method": "textDocument/completion",
    "params": {
        "textDocument": { "uri": "file:///main.rs" },
        "position": { "line": 10, "character": 5 }
    }
}

// ===== Response (响应) =====
// 服务端 → 客户端，对应某个请求
{
    "jsonrpc": "2.0",
    "id": 1,                    // 与请求 id 匹配
    "result": {                 // 成功时返回 result
        "items": [...]
    }
}

// 或者错误响应
{
    "jsonrpc": "2.0",
    "id": 1,
    "error": {                  // 失败时返回 error
        "code": -32600,
        "message": "Invalid Request"
    }
}

// ===== Notification (通知) =====
// 单向消息，不需要响应
{
    "jsonrpc": "2.0",
    "method": "textDocument/didOpen",
    "params": { ... }
    // 注意：没有 id 字段
}
```

**三种消息类型对比：**

| 特性 | Request | Response | Notification |
|-----|---------|----------|-------------|
| 方向 | 双向 | 服务端→客户端 | 双向 |
| 有 id | ✅ | ✅ | ❌ |
| 需要响应 | ✅ | N/A | ❌ |
| 示例 | completion | CompletionList | didChange |

**在 rust-analyzer 源码中的体现：**

```rust
// rust-analyzer 使用 lsp-server crate 处理消息
// lsp-server/src/msg.rs

pub enum Message {
    Request(Request),
    Response(Response),
    Notification(Notification),
}

pub struct Request {
    pub id: RequestId,
    pub method: String,
    pub params: serde_json::Value,
}

pub struct Response {
    pub id: RequestId,
    pub result: Option<serde_json::Value>,
    pub error: Option<ResponseError>,
}

pub struct Notification {
    pub method: String,
    pub params: serde_json::Value,
}
```

---

### 核心概念2：LSP 生命周期 📐

**一句话：LSP 会话有明确的生命周期：初始化 → 工作 → 关闭。**

```
┌─────────────────────────────────────────────────────────────┐
│                      LSP 生命周期                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  客户端                              服务端                  │
│     │                                  │                    │
│     │══════ initialize (Request) ════▶│                    │
│     │       { capabilities: {...} }    │                    │
│     │◀════ InitializeResult ══════════│                    │
│     │       { capabilities: {...} }    │                    │
│     │                                  │                    │
│     │────── initialized (Notif) ─────▶│  ← 初始化完成       │
│     │                                  │                    │
│     │══════ textDocument/xxx ════════▶│                    │
│     │◀════ Result ════════════════════│  ← 正常工作        │
│     │                                  │                    │
│     │────── textDocument/didXxx ─────▶│                    │
│     │                                  │                    │
│     │══════ shutdown (Request) ══════▶│                    │
│     │◀════ null ══════════════════════│  ← 准备关闭        │
│     │                                  │                    │
│     │────── exit (Notification) ─────▶│  ← 退出            │
│     │                                  ×                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**关键阶段：**

```rust
// 1. Initialize - 能力协商
//    客户端告诉服务端自己支持什么
//    服务端告诉客户端自己能做什么

// Initialize Request (客户端 → 服务端)
{
    "method": "initialize",
    "params": {
        "processId": 12345,
        "rootUri": "file:///workspace",
        "capabilities": {
            "textDocument": {
                "completion": {
                    "completionItem": {
                        "snippetSupport": true
                    }
                }
            }
        }
    }
}

// Initialize Response (服务端 → 客户端)
{
    "result": {
        "capabilities": {
            "completionProvider": {
                "triggerCharacters": [".", ":", "<"]
            },
            "hoverProvider": true,
            "definitionProvider": true
        },
        "serverInfo": {
            "name": "rust-analyzer",
            "version": "0.3.0"
        }
    }
}

// 2. Initialized - 确认初始化完成
{
    "method": "initialized",
    "params": {}
}

// 3. Shutdown - 优雅关闭
{
    "method": "shutdown"
}

// 4. Exit - 退出进程
{
    "method": "exit"
}
```

**在 rust-analyzer 源码中的体现：**

```rust
// rust-analyzer/crates/rust-analyzer/src/main_loop.rs
impl GlobalState {
    pub fn run(mut self, inbox: Receiver<lsp_server::Message>) -> Result<()> {
        // 初始化阶段
        if let Some(req) = self.connection.initialize_request() {
            let caps = self.handle_initialize(req)?;
            // ...
        }

        // 主循环阶段
        while let Some(event) = self.next_event(&inbox) {
            match event {
                Event::Lsp(msg) => self.handle_lsp_message(msg)?,
                Event::Task(task) => self.handle_task(task)?,
            }
        }

        // Shutdown 已在消息处理中完成
        Ok(())
    }
}
```

---

### 核心概念3：TextDocument 同步 🔧

**一句话：LSP 通过 didOpen/didChange/didClose 通知保持服务端的文档状态与客户端同步。**

```
┌─────────────────────────────────────────────────────────────┐
│                   文档同步流程                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  客户端打开文件                                              │
│     │────── textDocument/didOpen ────────▶│                │
│     │       { uri, text, version: 1 }     │                │
│                                           │                │
│  用户编辑（输入字符 "a"）                                    │
│     │────── textDocument/didChange ──────▶│                │
│     │       { uri, version: 2,            │                │
│     │         contentChanges: [           │                │
│     │           { range: {...}, text: "a" }                │
│     │         ]                           │                │
│     │       }                             │                │
│                                           │                │
│  用户保存                                                   │
│     │────── textDocument/didSave ────────▶│                │
│     │       { uri }                       │                │
│                                           │                │
│  用户关闭文件                                                │
│     │────── textDocument/didClose ───────▶│                │
│     │       { uri }                       │                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**同步模式：**

```rust
// TextDocumentSyncKind
enum TextDocumentSyncKind {
    None = 0,        // 不同步
    Full = 1,        // 每次发送完整内容
    Incremental = 2, // 只发送变化（增量）
}

// rust-analyzer 使用增量同步
{
    "capabilities": {
        "textDocumentSync": {
            "change": 2,  // Incremental
            "openClose": true,
            "save": { "includeText": false }
        }
    }
}
```

**增量同步示例：**

```json
// 用户在第5行第10列插入 "fn "
{
    "method": "textDocument/didChange",
    "params": {
        "textDocument": {
            "uri": "file:///main.rs",
            "version": 3
        },
        "contentChanges": [
            {
                "range": {
                    "start": { "line": 5, "character": 10 },
                    "end": { "line": 5, "character": 10 }
                },
                "text": "fn "
            }
        ]
    }
}
```

**在 rust-analyzer 源码中的体现：**

```rust
// rust-analyzer/crates/rust-analyzer/src/handlers/notification.rs
pub(crate) fn handle_did_open(
    state: &mut GlobalState,
    params: DidOpenTextDocumentParams,
) -> Result<()> {
    let path = from_proto::vfs_path(&params.text_document.uri)?;
    state.vfs.write().set_file_contents(
        path,
        Some(params.text_document.text.into_bytes()),
    );
    Ok(())
}

pub(crate) fn handle_did_change(
    state: &mut GlobalState,
    params: DidChangeTextDocumentParams,
) -> Result<()> {
    let path = from_proto::vfs_path(&params.text_document.uri)?;
    let vfs = &mut state.vfs.write();
    let file_id = vfs.file_id(&path).ok_or_else(|| /* error */)?;

    // 应用增量变化
    let text = apply_changes(
        vfs.file_contents(file_id),
        params.content_changes,
    );
    vfs.set_file_contents(path, Some(text.into_bytes()));
    Ok(())
}
```

---

### 扩展概念4：Capabilities - 能力协商

**一句话：客户端和服务端通过 Capabilities 声明各自支持的功能。**

```rust
// 客户端能力（编辑器支持什么）
ClientCapabilities {
    textDocument: {
        completion: {
            completionItem: {
                snippetSupport: true,      // 支持代码片段
                commitCharactersSupport: true,
                documentationFormat: ["markdown", "plaintext"],
            }
        },
        hover: {
            contentFormat: ["markdown", "plaintext"]
        },
        codeAction: {
            codeActionLiteralSupport: {
                codeActionKind: {
                    valueSet: ["quickfix", "refactor", "source"]
                }
            }
        }
    },
    workspace: {
        applyEdit: true,           // 支持工作区编辑
        workspaceEdit: {
            documentChanges: true   // 支持文档变更
        }
    }
}

// 服务端能力（语言服务器能做什么）
ServerCapabilities {
    completionProvider: {
        triggerCharacters: [".", ":", "<", "\"", "/"],
        resolveProvider: true
    },
    hoverProvider: true,
    definitionProvider: true,
    referencesProvider: true,
    renameProvider: {
        prepareProvider: true
    },
    codeActionProvider: {
        codeActionKinds: ["quickfix", "refactor"]
    },
    inlayHintProvider: true,
    semanticTokensProvider: { /* ... */ }
}
```

---

### 扩展概念5：Position 与 Range

**一句话：Position 表示文档中的位置（行/列），Range 表示一段文本范围。**

```rust
// Position - 零基索引
struct Position {
    line: u32,      // 行号（0开始）
    character: u32, // UTF-16 代码单元偏移（0开始）
}

// Range - 起止位置
struct Range {
    start: Position,
    end: Position,
}

// Location - 带文件的范围
struct Location {
    uri: DocumentUri,
    range: Range,
}

// 示例：选中 "hello" 这个词
// 文件内容：fn main() { println!("hello"); }
//          0         1         2         3
// 位置：    0123456789012345678901234567890
{
    "start": { "line": 0, "character": 22 },
    "end": { "line": 0, "character": 27 }
}
```

**重要说明：character 使用 UTF-16 代码单元**

```rust
// "你好" 在 UTF-16 中
// 你 = 1 个代码单元
// 好 = 1 个代码单元
// 共 2 个代码单元

// "𝄞" (音乐符号) 在 UTF-16 中
// 𝄞 = 2 个代码单元 (代理对)

// rust-analyzer 的处理
// line_index.rs 中有 UTF-8 ↔ UTF-16 转换
```

---

## 4. 【最小可用】

掌握以下内容，就能理解 LSP 协议的工作方式：

### 4.1 三种消息类型

```
┌─────────────────────────────────────────────────────────────┐
│  Request     │  有 id，需要响应    │  completion, hover    │
│  Response    │  有 id，是响应      │  result 或 error      │
│  Notification│  无 id，不需响应    │  didOpen, didChange   │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 生命周期三阶段

```
initialize → (initialized) → [正常工作] → shutdown → exit
   ↓             ↓                              ↓
 能力协商      确认完成                        优雅关闭
```

### 4.3 文档同步流程

```
didOpen → didChange* → didSave? → didClose
   ↓          ↓           ↓          ↓
 打开文件   编辑内容    保存文件    关闭文件
```

### 4.4 常用方法分类

```
查询类（Request）：
  textDocument/completion    - 代码补全
  textDocument/hover         - 悬停提示
  textDocument/definition    - 跳转定义
  textDocument/references    - 查找引用
  textDocument/rename        - 重命名

通知类（Notification）：
  textDocument/didOpen       - 打开文件
  textDocument/didChange     - 文件变化
  textDocument/didClose      - 关闭文件
  textDocument/publishDiagnostics - 发布诊断
```

**这些知识足以：**
- 理解编辑器和语言服务器如何通信
- 阅读 LSP 相关的调试日志
- 定位 rust-analyzer 中特定功能的入口

---

## 5. 【类比理解】

### 类比1：LSP = RESTful API 🎨

**相似性：** 标准化的客户端-服务端通信协议

```javascript
// RESTful API
GET /api/users/123
POST /api/users
PUT /api/users/123
DELETE /api/users/123

// 客户端不需要知道服务端用什么技术
// 只要遵守 HTTP 协议
```

```json
// LSP
textDocument/completion
textDocument/definition
textDocument/hover
textDocument/rename

// 编辑器不需要知道语言服务器如何分析
// 只要遵守 LSP 协议
```

---

### 类比2：Request/Notification = fetch/WebSocket 📐

**相似性：** 有响应/无响应的通信模式

```javascript
// fetch - 请求/响应模式，需要等待
const response = await fetch('/api/data');
const data = await response.json();
console.log(data);

// WebSocket - 推送模式，不需要响应
socket.onmessage = (event) => {
    // 服务器推送，客户端只接收
    updateUI(event.data);
};
```

```rust
// LSP Request - 需要响应
// textDocument/completion → 等待补全列表

// LSP Notification - 不需要响应
// textDocument/didChange → 服务器更新状态，无响应
```

---

### 类比3：Capabilities = Feature Detection 🔍

**相似性：** 声明和检测功能支持

```javascript
// 浏览器功能检测
if ('serviceWorker' in navigator) {
    // 浏览器支持 Service Worker
}

if (CSS.supports('display', 'grid')) {
    // 浏览器支持 CSS Grid
}

// 根据支持情况启用/禁用功能
```

```json
// LSP 能力检测
// 服务端声明
{
    "capabilities": {
        "completionProvider": true,
        "renameProvider": false  // 不支持重命名
    }
}

// 编辑器据此隐藏/显示功能按钮
```

---

### 类比4：TextDocument 同步 = React 状态同步 🔄

**相似性：** 客户端状态与服务端保持同步

```javascript
// React 应用状态同步
// 用户输入 → 发送变化 → 服务端更新 → UI 响应

const [text, setText] = useState('');

const handleChange = async (newText) => {
    setText(newText);  // 本地更新
    await api.syncText(newText);  // 同步到服务端
};
```

```
// LSP 文档同步
// 用户输入 → didChange → 服务端更新 VFS → 触发分析

用户输入 "a"
    ↓
编辑器发送 didChange
    ↓
rust-analyzer 更新 VFS
    ↓
触发增量分析
    ↓
发布新的诊断信息
```

---

### 类比5：Initialize = OAuth 握手 🤝

**相似性：** 建立连接前的能力协商

```javascript
// OAuth 流程
// 1. 客户端请求授权，声明需要的权限
// 2. 服务端确认，返回支持的权限
// 3. 建立会话

const authRequest = {
    scopes: ['read:user', 'write:repo'],
    clientId: 'xxx'
};

const authResponse = {
    grantedScopes: ['read:user'],  // 只授予部分权限
    token: 'xxx'
};
```

```json
// LSP Initialize
// 1. 客户端声明支持的功能
// 2. 服务端声明提供的功能
// 3. 建立会话

// 客户端声明
{
    "capabilities": {
        "textDocument": {
            "completion": { "snippetSupport": true }
        }
    }
}

// 服务端响应
{
    "capabilities": {
        "completionProvider": {
            "triggerCharacters": ["."]
        }
    }
}
```

---

### 类比总结表

| LSP 概念 | 前端类比 | 相似点 |
|---------|---------|--------|
| LSP 协议 | RESTful API | 标准化通信协议 |
| Request | fetch | 需要响应 |
| Notification | WebSocket push | 不需要响应 |
| Capabilities | Feature Detection | 功能检测 |
| TextDocument Sync | React 状态同步 | 客户端-服务端同步 |
| Initialize | OAuth 握手 | 能力协商 |
| Position | DOM Range | 位置表示 |

---

## 6. 【反直觉点】

### 误区1："LSP 是微软专有协议" ❌

**为什么错？**
- LSP 是开放标准，任何人都可以实现
- 协议规范完全公开：https://microsoft.github.io/language-server-protocol/
- 已被广泛采用：Vim, Emacs, Sublime Text, Helix, Zed 等

**为什么人们容易这样错？**
因为 LSP 由微软提出，且 VSCode 是主要推动者。

**正确理解：**
```
LSP 的开放性：
  - 规范：CC BY 4.0 许可
  - 实现：MIT/Apache 许可
  - 社区：由多家公司共同参与

任何编辑器都可以实现 LSP 客户端
任何语言都可以实现 LSP 服务端
```

---

### 误区2："character 字段是字符索引" ❌

**为什么错？**
- `character` 是 **UTF-16 代码单元**偏移，不是字符数
- 对于基本多语言平面外的字符（如 emoji），一个字符可能占 2 个单元

**为什么人们容易这样错？**
因为大多数西文字符确实是一个 UTF-16 单元 = 一个字符。

**正确理解：**

```rust
// 文本: "a𝄞b" (a, 音乐符号, b)
// UTF-16: a(1单元) + 𝄞(2单元) + b(1单元) = 4单元

// 字符 'b' 的位置
// ❌ 错误理解：character = 2 (第3个字符)
// ✅ 正确理解：character = 3 (第4个UTF-16单元)

// rust-analyzer 使用 line_index 处理转换
pub fn offset(&self, line_col: LineCol) -> TextSize {
    // UTF-8 偏移 = 行起始 + 列偏移（考虑编码转换）
}
```

---

### 误区3："每个编辑都触发完整分析" ❌

**为什么错？**
- LSP 支持增量同步（只发送变化部分）
- rust-analyzer 使用 Salsa 实现增量计算
- 只有受影响的查询会重新计算

**为什么人们容易这样错？**
因为直觉上"文件变了就要重新分析"。

**正确理解：**

```
用户输入一个字符：

增量同步：
  发送: { range: {...}, text: "a" }  // ~100 字节
  不是: { text: "整个文件内容..." }  // ~10KB

增量计算：
  用户修改函数A
    ↓
  只重新分析函数A
    ↓
  函数B、C 使用缓存结果
    ↓
  响应时间 < 50ms
```

---

## 7. 【实战代码】

```rust
//! LSP 协议基础演示
//! 展示消息格式、生命周期、文档同步

use serde::{Deserialize, Serialize};
use serde_json::{json, Value};
use std::collections::HashMap;

// ===== 1. 基础类型定义 =====

/// Position - 文档位置（零基索引）
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Position {
    pub line: u32,
    pub character: u32,  // UTF-16 代码单元偏移
}

/// Range - 文本范围
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Range {
    pub start: Position,
    pub end: Position,
}

/// Location - 带文件的位置
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Location {
    pub uri: String,
    pub range: Range,
}

// ===== 2. JSON-RPC 消息 =====

/// Request - 请求消息
#[derive(Debug, Deserialize)]
pub struct Request {
    pub jsonrpc: String,
    pub id: RequestId,
    pub method: String,
    #[serde(default)]
    pub params: Value,
}

/// RequestId - 请求标识符
#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(untagged)]
pub enum RequestId {
    Int(i64),
    String(String),
}

/// Response - 响应消息
#[derive(Debug, Serialize)]
pub struct Response {
    pub jsonrpc: String,
    pub id: RequestId,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub result: Option<Value>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub error: Option<ResponseError>,
}

/// ResponseError - 错误信息
#[derive(Debug, Serialize)]
pub struct ResponseError {
    pub code: i32,
    pub message: String,
}

/// Notification - 通知消息
#[derive(Debug, Deserialize)]
pub struct Notification {
    pub jsonrpc: String,
    pub method: String,
    #[serde(default)]
    pub params: Value,
}

/// Message - 统一消息类型
#[derive(Debug)]
pub enum Message {
    Request(Request),
    Response(Response),
    Notification(Notification),
}

impl Message {
    pub fn parse(json: &str) -> Result<Self, String> {
        let v: Value = serde_json::from_str(json)
            .map_err(|e| format!("JSON parse error: {}", e))?;

        // 根据是否有 id 和 method 判断类型
        let has_id = v.get("id").is_some();
        let has_method = v.get("method").is_some();

        match (has_id, has_method) {
            (true, true) => {
                // Request: 有 id 有 method
                let req: Request = serde_json::from_value(v)
                    .map_err(|e| format!("Request parse error: {}", e))?;
                Ok(Message::Request(req))
            }
            (true, false) => {
                // Response: 有 id 无 method
                // 简化处理，实际需要更复杂的反序列化
                Err("Response parsing not implemented in this demo".to_string())
            }
            (false, true) => {
                // Notification: 无 id 有 method
                let notif: Notification = serde_json::from_value(v)
                    .map_err(|e| format!("Notification parse error: {}", e))?;
                Ok(Message::Notification(notif))
            }
            (false, false) => {
                Err("Invalid message: no id and no method".to_string())
            }
        }
    }
}

// ===== 3. 简单的 LSP 服务器 =====

pub struct SimpleLspServer {
    documents: HashMap<String, String>,
    initialized: bool,
}

impl SimpleLspServer {
    pub fn new() -> Self {
        Self {
            documents: HashMap::new(),
            initialized: false,
        }
    }

    /// 处理消息
    pub fn handle(&mut self, json: &str) -> Option<String> {
        match Message::parse(json) {
            Ok(Message::Request(req)) => {
                let response = self.handle_request(&req);
                Some(serde_json::to_string_pretty(&response).unwrap())
            }
            Ok(Message::Notification(notif)) => {
                self.handle_notification(&notif);
                None  // 通知不需要响应
            }
            Ok(Message::Response(_)) => {
                println!("Received response (ignored in this demo)");
                None
            }
            Err(e) => {
                println!("Error: {}", e);
                None
            }
        }
    }

    fn handle_request(&mut self, req: &Request) -> Response {
        println!("\n📥 Request: {} (id: {:?})", req.method, req.id);

        let result = match req.method.as_str() {
            "initialize" => self.handle_initialize(&req.params),
            "shutdown" => {
                println!("  → Shutting down");
                Ok(json!(null))
            }
            "textDocument/hover" => self.handle_hover(&req.params),
            _ => {
                println!("  → Unknown method: {}", req.method);
                Err(ResponseError {
                    code: -32601,
                    message: format!("Method not found: {}", req.method),
                })
            }
        };

        match result {
            Ok(value) => Response {
                jsonrpc: "2.0".to_string(),
                id: req.id.clone(),
                result: Some(value),
                error: None,
            },
            Err(error) => Response {
                jsonrpc: "2.0".to_string(),
                id: req.id.clone(),
                result: None,
                error: Some(error),
            },
        }
    }

    fn handle_notification(&mut self, notif: &Notification) {
        println!("\n📨 Notification: {}", notif.method);

        match notif.method.as_str() {
            "initialized" => {
                self.initialized = true;
                println!("  → Server initialized");
            }
            "textDocument/didOpen" => {
                if let Some(doc) = notif.params.get("textDocument") {
                    let uri = doc["uri"].as_str().unwrap_or("");
                    let text = doc["text"].as_str().unwrap_or("");
                    self.documents.insert(uri.to_string(), text.to_string());
                    println!("  → Opened: {} ({} bytes)", uri, text.len());
                }
            }
            "textDocument/didChange" => {
                if let Some(doc) = notif.params.get("textDocument") {
                    let uri = doc["uri"].as_str().unwrap_or("");
                    // 简化：只处理全量更新
                    if let Some(changes) = notif.params.get("contentChanges") {
                        if let Some(first) = changes.as_array().and_then(|a| a.first()) {
                            if let Some(text) = first.get("text").and_then(|t| t.as_str()) {
                                self.documents.insert(uri.to_string(), text.to_string());
                                println!("  → Changed: {} ({} bytes)", uri, text.len());
                            }
                        }
                    }
                }
            }
            "textDocument/didClose" => {
                if let Some(doc) = notif.params.get("textDocument") {
                    let uri = doc["uri"].as_str().unwrap_or("");
                    self.documents.remove(uri);
                    println!("  → Closed: {}", uri);
                }
            }
            "exit" => {
                println!("  → Exiting");
            }
            _ => {
                println!("  → Unknown notification: {}", notif.method);
            }
        }
    }

    fn handle_initialize(&mut self, _params: &Value) -> Result<Value, ResponseError> {
        println!("  → Initializing server");

        Ok(json!({
            "capabilities": {
                "textDocumentSync": {
                    "openClose": true,
                    "change": 1  // Full sync for simplicity
                },
                "hoverProvider": true,
                "completionProvider": {
                    "triggerCharacters": [".", ":"]
                }
            },
            "serverInfo": {
                "name": "demo-lsp",
                "version": "0.1.0"
            }
        }))
    }

    fn handle_hover(&self, params: &Value) -> Result<Value, ResponseError> {
        let uri = params["textDocument"]["uri"].as_str().unwrap_or("");
        let line = params["position"]["line"].as_u64().unwrap_or(0);
        let char = params["position"]["character"].as_u64().unwrap_or(0);

        println!("  → Hover at {}:{}:{}", uri, line, char);

        // 简单返回位置信息
        Ok(json!({
            "contents": {
                "kind": "markdown",
                "value": format!("**Hover Info**\n\nFile: `{}`\nLine: {}\nColumn: {}", uri, line, char)
            }
        }))
    }
}

// ===== 4. 演示 =====

fn main() {
    println!("═══════════════════════════════════════════════════════════");
    println!("                    LSP 协议演示");
    println!("═══════════════════════════════════════════════════════════\n");

    let mut server = SimpleLspServer::new();

    // 1. Initialize 请求
    println!("━━━ 1. Initialize 握手 ━━━");
    let init_request = json!({
        "jsonrpc": "2.0",
        "id": 1,
        "method": "initialize",
        "params": {
            "processId": 1234,
            "rootUri": "file:///workspace",
            "capabilities": {}
        }
    }).to_string();

    if let Some(response) = server.handle(&init_request) {
        println!("📤 Response:\n{}\n", response);
    }

    // 2. Initialized 通知
    println!("━━━ 2. Initialized 确认 ━━━");
    let initialized = json!({
        "jsonrpc": "2.0",
        "method": "initialized",
        "params": {}
    }).to_string();
    server.handle(&initialized);

    // 3. 打开文件
    println!("\n━━━ 3. 打开文件 ━━━");
    let did_open = json!({
        "jsonrpc": "2.0",
        "method": "textDocument/didOpen",
        "params": {
            "textDocument": {
                "uri": "file:///main.rs",
                "languageId": "rust",
                "version": 1,
                "text": "fn main() {\n    println!(\"Hello, LSP!\");\n}\n"
            }
        }
    }).to_string();
    server.handle(&did_open);

    // 4. Hover 请求
    println!("\n━━━ 4. Hover 请求 ━━━");
    let hover = json!({
        "jsonrpc": "2.0",
        "id": 2,
        "method": "textDocument/hover",
        "params": {
            "textDocument": { "uri": "file:///main.rs" },
            "position": { "line": 0, "character": 3 }
        }
    }).to_string();

    if let Some(response) = server.handle(&hover) {
        println!("📤 Response:\n{}\n", response);
    }

    // 5. 文件变化
    println!("━━━ 5. 文件变化 ━━━");
    let did_change = json!({
        "jsonrpc": "2.0",
        "method": "textDocument/didChange",
        "params": {
            "textDocument": { "uri": "file:///main.rs", "version": 2 },
            "contentChanges": [
                { "text": "fn main() {\n    println!(\"Hello, World!\");\n}\n" }
            ]
        }
    }).to_string();
    server.handle(&did_change);

    // 6. 关闭文件
    println!("\n━━━ 6. 关闭文件 ━━━");
    let did_close = json!({
        "jsonrpc": "2.0",
        "method": "textDocument/didClose",
        "params": {
            "textDocument": { "uri": "file:///main.rs" }
        }
    }).to_string();
    server.handle(&did_close);

    // 7. Shutdown
    println!("\n━━━ 7. Shutdown ━━━");
    let shutdown = json!({
        "jsonrpc": "2.0",
        "id": 3,
        "method": "shutdown",
        "params": null
    }).to_string();

    if let Some(response) = server.handle(&shutdown) {
        println!("📤 Response:\n{}\n", response);
    }

    // 8. Exit
    println!("━━━ 8. Exit ━━━");
    let exit = json!({
        "jsonrpc": "2.0",
        "method": "exit",
        "params": null
    }).to_string();
    server.handle(&exit);

    println!("\n═══════════════════════════════════════════════════════════");
    println!("                       演示完成");
    println!("═══════════════════════════════════════════════════════════");
}
```

**运行输出示例：**

```
═══════════════════════════════════════════════════════════
                    LSP 协议演示
═══════════════════════════════════════════════════════════

━━━ 1. Initialize 握手 ━━━

📥 Request: initialize (id: Int(1))
  → Initializing server
📤 Response:
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "capabilities": {
      "completionProvider": { "triggerCharacters": [".", ":"] },
      "hoverProvider": true,
      "textDocumentSync": { "change": 1, "openClose": true }
    },
    "serverInfo": { "name": "demo-lsp", "version": "0.1.0" }
  }
}

━━━ 2. Initialized 确认 ━━━

📨 Notification: initialized
  → Server initialized

━━━ 3. 打开文件 ━━━

📨 Notification: textDocument/didOpen
  → Opened: file:///main.rs (43 bytes)

━━━ 4. Hover 请求 ━━━

📥 Request: textDocument/hover (id: Int(2))
  → Hover at file:///main.rs:0:3
📤 Response:
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "contents": {
      "kind": "markdown",
      "value": "**Hover Info**\n\nFile: `file:///main.rs`\nLine: 0\nColumn: 3"
    }
  }
}

━━━ 5. 文件变化 ━━━

📨 Notification: textDocument/didChange
  → Changed: file:///main.rs (44 bytes)

━━━ 6. 关闭文件 ━━━

📨 Notification: textDocument/didClose
  → Closed: file:///main.rs

━━━ 7. Shutdown ━━━

📥 Request: shutdown (id: Int(3))
  → Shutting down
📤 Response:
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": null
}

━━━ 8. Exit ━━━

📨 Notification: exit
  → Exiting

═══════════════════════════════════════════════════════════
                       演示完成
═══════════════════════════════════════════════════════════
```

---

## 8. 【面试必问】

### 问题1："什么是 LSP？为什么需要它？"

**普通回答（❌ 不出彩）：**
"LSP 是语言服务器协议，用于编辑器和语言服务器通信。"

**出彩回答（✅ 推荐）：**

> **LSP (Language Server Protocol) 解决了 IDE 功能的 M×N 问题：**
>
> **1. 问题背景：**
> - 没有 LSP：M 个编辑器 × N 种语言 = M×N 个插件
> - 有了 LSP：M + N 个实现就够了
>
> **2. 技术实现：**
> - 基于 JSON-RPC 2.0 协议
> - 定义标准的 IDE 功能接口
> - 支持请求/响应和通知两种模式
>
> **3. 核心优势：**
> - 语言服务器一次实现，所有编辑器可用
> - 编辑器一次实现，所有语言可用
> - 协议标准化，易于扩展
>
> **4. 实际应用：**
> - rust-analyzer 实现一次，VSCode/Vim/Emacs 都能用
> - 编辑器只需实现 LSP 客户端，不需要理解具体语言

**为什么这个回答出彩？**
1. ✅ 解释了问题背景
2. ✅ 有技术细节
3. ✅ 说明核心价值
4. ✅ 举了实际例子

---

### 问题2："LSP 中 Request 和 Notification 有什么区别？"

**普通回答（❌ 不出彩）：**
"Request 需要响应，Notification 不需要。"

**出彩回答（✅ 推荐）：**

> **从协议层面来看：**
>
> **1. 消息格式：**
> ```json
> Request:      { "id": 1, "method": "...", "params": {...} }
> Notification: { "method": "...", "params": {...} }
> ```
> - Request 有 `id` 字段，用于匹配响应
> - Notification 没有 `id`，表示不需要响应
>
> **2. 使用场景：**
> - Request：查询类操作，需要结果
>   - `textDocument/completion` → 返回补全列表
>   - `textDocument/definition` → 返回位置信息
>
> - Notification：通知类操作，告知状态变化
>   - `textDocument/didChange` → 文件内容变了
>   - `textDocument/didOpen` → 文件打开了
>
> **3. 实现考量：**
> - Request 是同步语义，客户端会等待响应
> - Notification 是异步语义，发完就继续
> - rust-analyzer 对 Notification 的处理更新内部状态，无返回值

**为什么这个回答出彩？**
1. ✅ 从消息格式说明区别
2. ✅ 举例说明使用场景
3. ✅ 提到实现考量

---

## 9. 【化骨绵掌】

### 卡片1：直觉理解 - LSP 是什么 🎯

**一句话：** LSP 是编辑器和语言服务器之间的"普通话"。

**类比：**
```
不同方言的人要交流 → 都说普通话
不同编辑器要用语言服务 → 都说 LSP
```

**应用：** rust-analyzer 用 LSP 与所有编辑器通信。

---

### 卡片2：核心协议 - JSON-RPC 2.0 📐

**一句话：** JSON-RPC 是 LSP 的传输层，定义消息格式。

**格式：**
```json
{
    "jsonrpc": "2.0",
    "id": 1,           // 请求才有
    "method": "xxx",
    "params": {...}
}
```

**应用：** 所有 LSP 消息都是 JSON-RPC 格式。

---

### 卡片3：消息类型 - Request 📥

**一句话：** Request 是需要响应的查询请求。

**特征：**
- 有 `id` 字段
- 需要 Response
- 客户端等待结果

**示例：** `textDocument/completion` → `CompletionList`

---

### 卡片4：消息类型 - Notification 📨

**一句话：** Notification 是不需要响应的单向通知。

**特征：**
- 没有 `id` 字段
- 不需要响应
- 发完即忘

**示例：** `textDocument/didChange` → 无响应

---

### 卡片5：生命周期 - 初始化 🚀

**一句话：** Initialize 握手确定双方支持的功能。

**流程：**
```
客户端 ─── initialize ───▶ 服务端
       ◀── capabilities ──
       ─── initialized ──▶
```

**应用：** rust-analyzer 声明支持补全、悬停、定义等。

---

### 卡片6：生命周期 - 工作阶段 💼

**一句话：** 初始化后进入正常工作，处理各种请求。

**常见请求：**
```
completion  - 补全
hover       - 悬停
definition  - 定义
references  - 引用
```

**应用：** 用户操作触发请求，服务器返回结果。

---

### 卡片7：生命周期 - 关闭 🔚

**一句话：** shutdown + exit 优雅关闭服务器。

**流程：**
```
客户端 ─── shutdown ───▶ 服务端 (准备关闭)
       ◀── null ───────
       ─── exit ──────▶ 服务端 (退出进程)
```

**应用：** 编辑器关闭时通知 rust-analyzer 退出。

---

### 卡片8：文档同步 - didOpen/didClose 📄

**一句话：** 通知服务器文件的打开和关闭。

**流程：**
```
打开文件 → didOpen  → 服务器加载文件
关闭文件 → didClose → 服务器释放文件
```

**应用：** rust-analyzer 维护打开文件的集合。

---

### 卡片9：文档同步 - didChange ✏️

**一句话：** 用户编辑时通知服务器内容变化。

**同步模式：**
```
Full:        发送完整内容
Incremental: 只发送变化部分
```

**应用：** rust-analyzer 用增量同步提高效率。

---

### 卡片10：总结与实践 🎓

**一句话：** 理解 LSP 协议是学习 rust-analyzer 源码的基础。

**关键点：**
1. JSON-RPC + IDE 功能 = LSP
2. Request 需要响应，Notification 不需要
3. 生命周期：initialize → work → shutdown

**延伸学习：**
- LSP 规范：https://microsoft.github.io/language-server-protocol/
- rust-analyzer main_loop.rs

---

## 10. 【一句话总结】

**LSP 是基于 JSON-RPC 的编辑器-语言服务器通信协议，通过标准化 IDE 功能接口（补全、定义、重命名等）将 M×N 问题简化为 M+N，让 rust-analyzer 写一次就能被所有支持 LSP 的编辑器使用。**

---

## 附录

### 学习检查清单

- [ ] 理解 JSON-RPC 2.0 消息格式
- [ ] 能区分 Request 和 Notification
- [ ] 理解 LSP 生命周期（initialize → work → shutdown）
- [ ] 知道文档同步机制（didOpen/didChange/didClose）
- [ ] 理解 Capabilities 的作用
- [ ] 知道 Position 使用 UTF-16 代码单元

### 下一步学习

1. **代码补全** - textDocument/completion 的详细实现
2. **跳转定义** - textDocument/definition 的工作原理
3. **重构支持** - rename 和 codeAction 的实现

### 参考资源

- [LSP 官方规范](https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/)
- [JSON-RPC 2.0 规范](https://www.jsonrpc.org/specification)
- [rust-analyzer LSP 扩展](https://rust-analyzer.github.io/manual.html#lsp-extensions)
- [lsp-types crate](https://docs.rs/lsp-types/)

---

**版本：** v1.0
**最后更新：** 2026-01-09
**知识点编号：** 05_LSP与IDE集成/01

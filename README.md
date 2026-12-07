# AI Chat App Showcase

一个带角色设定、长期记忆和真流式输出的 AI 角色聊天平台。

> 源码是私有的。这个仓库只展示架构、关键实现、取舍和踩坑记录，用于说明项目是怎么做出来的，不包含完整业务代码、密钥和用户数据。

## 这是什么

不是普通 CRUD 聊天页，重点在几个真实问题上：

- DeepSeek SSE 真流式，不是“等完整回复再打字”
- 长上下文下的 prompt 前缀缓存与 token 成本
- 移动端 WebView 的流式卡顿、键盘避让和手势
- 角色卡、分支对话、长期记忆、故事时间与可选上下文压缩

## 截图

![流式输出](<screenshots/images/流式.gif>)

真流式：字是一段一段出现的，不是等完整回复再渲染。

| 聊天 | 角色记忆 | 自定义 |
|---|---|---|
| ![聊天](<screenshots/images/聊天.png>) | ![角色记忆](<screenshots/images/记忆.png>) | ![自定义](<screenshots/images/自定义.jpeg>) |

更多截图在 [`screenshots/images/`](screenshots/images/)：

- `登录流程/登录.png` / `注册.png` / `恢复码.png` / `绑定API.png`
- `聊天.png` / `聊天2.png` / `聊天3.png` / `流式.gif`
- `列表1.png` / `列表2.png`
- `设定.png` / `记忆.png` / `数据.png` / `垃圾桶.png`
- `设置.jpeg` / `主题.jpeg` / `自定义.jpeg`
- `找回.png`
- `token.png`：缓存命中 / 输入 / 输出用量


## 技术栈

| 层 | 技术 |
|---|---|
| 前端 | Vue 3、Vite、Vue Router、Vant、axios |
| 后端 | Node.js、Express、`node:sqlite` |
| 数据库 | SQLite WAL，启动时增量迁移 |
| AI | DeepSeek Chat Completions，SSE 流式 |
| 部署 | Ubuntu、Caddy、systemd、每日 SQLite 备份 |
| 测试 | 自写 Node e2e / 迁移测试 + Vitest |

## 架构

```mermaid
flowchart LR
  U[Browser / Android WebView] -->|HTTPS| C[Caddy]
  C -->|/api| E[Express]
  E -->|JWT / Key 解密| S[Service 层]
  S -->|SQLite WAL| D[(app.db)]
  S -->|SSE / JSON| AI[DeepSeek API]
  AI -->|delta| S
  S -->|SSE| U
```

更细的模块划分见 [`docs/architecture.md`](docs/architecture.md)。

## 核心代码结构

只列最关键的模块，完整源码私有。

```text
frontend/src/
  views/ChatView.vue              页面编排
  components/ChatMessageItem.vue  单条消息 / 流式显示
  components/ReplyContent.vue     Markdown / 表格 / 公式 / 脚注
  components/ChatSidebar.vue      对话列表 / 缓存 / 手势
  composables/useChatSend.js      发送 / SSE 队列 / 重生成
  api/conversation.js             SSE 解析与请求封装

backend/
  controllers/chatController.js   HTTP 入口
  services/deepseek.service.js    chat / chatStream
  services/chatTurn.service.js    上下文组装 / 落库
  services/chatContext.service.js 窗口 / system prompt
  services/compress.service.js    手动 / 自动压缩
  utils/historyWindow.js          12000 / 8000 块状截断
```

## 三个技术亮点

### 1. 真流式，而不是假打字机

- DeepSeek `stream: true` → Node SSE → 前端 `fetch` + `ReadableStream`
- 不能用 `EventSource`，因为要带 `Authorization` 头
- 前端 40ms 消费队列：第一段立即上屏，后续按节奏追加
- 网络块切断中文/emoji 时用 `StringDecoder` 还原
- 断开连接 = 中止上游 + 不保存

见 [`docs/streaming.md`](docs/streaming.md)。

### 2. 稳定前缀 + 可控上下文

- system prompt 只放稳定内容
- 当前时间只在用户问/说时间时注入最后一条用户消息
- 历史窗口按 12000 / 8000 字符块状截断，保持前缀稳定
- 自动压缩默认关，阈值 50000 字符 / 100 轮

实测长对话中 DeepSeek 前缀缓存命中率约 97%。

见 [`docs/caching-and-cost.md`](docs/caching-and-cost.md)。

### 3. 移动端适配

- 流式更新按 40ms 节流，解决 Android WebView 高频重绘卡顿
- 聊天页用 `visualViewport` 的高度和 `offsetTop` 处理键盘
- 侧栏支持右边缘左滑打开、右滑关闭
- 自定义背景、气泡和滚动条都避免大面积实时模糊

## 工程化

- 654 个后端 e2e 断言 + 38 个迁移/老库形状测试
- 33 个前端 Vitest
- 接口契约测试覆盖鉴权、越权、压缩、流式中断、UTF-8 分块
- 部署：Caddy + systemd + 每日 `VACUUM INTO` 备份
- 文档驱动：踩坑、缓存、压缩、交接都留在仓库里

## 取舍

- **SQLite 而不是 Postgres**：目前项目定位为小规模、单机应用，且为个人项目，为节省运维成本而选择
- **窗口截断而不是无限历史**：控制成本，根据内测用户实际使用反馈，用户更在意流畅和成本，能接受旧细节被截断
- **自动压缩默认关**：一个反直觉的现象——在单个对话里，关闭自动压缩反而更省钱。因为前缀缓存已经稳定建立，普通对话的缓存命中率天然很高；频繁压缩会多一次总结调用，并反复重建缓存前缀，费用反而上升。自动压缩的价值是保住窗口容量，但项目已经有“继承对话”和手动压缩，所以把选择权交给用户。这不是绝对结论，取决于对话长度、缓存命中率和用户是否真的需要长期剧情
- **不把每轮时间写进 system**：会打掉前缀缓存
- **不把实时毛玻璃铺满整页**：Android WebView 上很贵

## 已知限制

- 部署在香港，大陆跨境访问可能慢
- Android App 仍从远程加载网页，冷启动较慢
- 没有原生 iOS 包，iPhone 走 Safari
- 没有 Redis / 消息队列 / 多机部署
- 内容合规和安全加固仍是上线前置项

## 目录

```
ai-chat-app-showcase/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── streaming.md
│   ├── caching-and-cost.md
│   └── lessons.md
└── screenshots/
    └── README.md
```

## 说明

这个仓库是“工程复盘 + 架构说明”，不是可直接运行的完整产品。  
完整源码、API Key、数据库和用户数据不公开。

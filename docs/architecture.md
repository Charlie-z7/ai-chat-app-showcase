# 架构

## 总览

```mermaid
flowchart TB
  subgraph Client
    V[Vue 3 + Vite]
    W[Android WebView / Safari]
  end

  subgraph Edge
    C[Caddy HTTPS]
  end

  subgraph Server
    A[Express]
    M[JWT / DeepSeek Key 中间件]
    S[Service 层]
    DB[(SQLite WAL)]
  end

  subgraph AI
    D[DeepSeek API]
  end

  V --> W
  W -->|HTTPS| C
  C -->|/api| A
  A --> M
  M --> S
  S --> DB
  S -->|JSON / SSE| D
  D -->|delta| S
  S -->|SSE| A
  A --> C
  C --> W
```

## 前端

- Vue 3 + Vite，hash 路由，适配 Capacitor WebView
- `views/ChatView.vue` 只做页面编排
- 发送、滚动、输入、状态条、动作分别拆成 composable / 组件
- `api/` 统一封装请求，页面不直接调 axios

关键目录：

```
frontend/src/
  views/
    ChatView.vue
  components/
    ChatMessageItem.vue
    ReplyContent.vue
    ChatSidebar.vue
    ChatComposer.vue
  composables/
    useChatSend.js
    useChatScroll.js
    useChatViewport.js
    useEdgeSwipe.js
  api/
    conversation.js
  utils/
    markdown.js
    replyBlocks.js
```

## 一次消息的调用链

```text
ChatView
  → useChatSend
    → api/conversation.sendMessageStream
      → POST /api/chat/:id/stream
        → chatController.chatStream
          → chatTurn.streamChatTurn
            → chatContext.buildChatSystemPrompt
            → deepseek.chatStream
              → SSE delta
                → useChatSend 40ms 队列
                  → ChatMessageItem
```

## 后端

Controller 只做 HTTP 层，业务在 service：

```text
backend/
  controllers/
    chatController.js
  services/
    deepseek.service.js
    chatTurn.service.js
    chatRegenerate.service.js
    chatGreeting.service.js
    chatContext.service.js
    compress.service.js
    summary.service.js
  utils/
    historyWindow.js
    replyFormat.js
```

一次发送的链路：

1. `POST /api/chat/:conversationId/stream`
2. `jwtAuth` 校验用户
3. `deepseekKey` 解密用户自己的 API Key
4. `chatTurn` 组装 system prompt + 历史 + 当前消息
5. `deepseek.chatStream` 调 DeepSeek
6. SSE 把 delta 推给前端
7. 完整回复落库，再异步做标题/压缩等

## 数据库

SQLite WAL，启动时跑增量迁移，迁移前自动 `VACUUM INTO` 备份。

核心表：

| 表 | 作用 |
|---|---|
| `users` | 账号、加密后的 Key、设置 |
| `personas` | 角色卡、fork 关系 |
| `conversations` | 对话、窗口起点、recap |
| `messages` | 消息、故事时间、版本 alternatives |
| `persona_memories` | 角色级长期记忆 |
| `user_rules` | 账号级用户规则 |

所有查询都带 `user_id`，e2e 有越权用例。

## 部署

- Ubuntu + Caddy + systemd
- Caddy 负责 HTTPS 和 `/api` 反代
- 服务只监听本机回环/Tailscale
- 每日 `VACUUM INTO` 备份，保留最近 7 天
- 迁移前自动备份，避免半截 schema

## 为什么这样拆

- 聊天有“发送 / 重生成 / 开场白”三个入口，共用同一套上下文组装
- 流式和非流式共用 finish 落库逻辑，避免两套行为分叉
- 记忆、时间、压缩都是横切能力，放 service 而不是 controller

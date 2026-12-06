# 真流式：SSE、UTF-8 和渲染节奏

## 为什么不用 EventSource

浏览器原生 `EventSource` 不能带 `Authorization` 头，而 API Key 必须放在后端，不能出现在浏览器。

所以使用：

```
fetch POST + Authorization
  → response.body.getReader()
  → TextDecoder
  → 按 \n\n 切 SSE block
```

## 服务端

DeepSeek 返回 `text/event-stream`，Node 原样转发：

```js
res.setHeader('Content-Type', 'text/event-stream; charset=utf-8')
res.setHeader('Cache-Control', 'no-cache, no-transform')
res.setHeader('Connection', 'keep-alive')
res.setHeader('X-Accel-Buffering', 'no')

for await (const delta of stream) {
  res.write(`event: delta\ndata: ${JSON.stringify({ text: delta })}\n\n`)
}

res.write(`event: done\ndata: ${JSON.stringify(result)}\n\n`)
res.end()
```

`X-Accel-Buffering: no` 是给反向代理看的，避免整段缓冲。

## UTF-8 分块

网络 chunk 可能在任意字节处切断中文/emoji：

```
你 = E4 BD A0
```

如果每块直接 `chunk.toString('utf8')`，半个字符会变成 `�`。

正确做法是带状态的解码器：

```js
const { StringDecoder } = require('node:string_decoder')
const decoder = new StringDecoder('utf8')

stream.on('data', (chunk) => {
  buffer += decoder.write(chunk)
  // 按换行切 SSE 行
})
```

测试里直接把 SSE 每 3 字节切一刀，断言中文 + emoji 能还原。

## 前端 40ms 节流

模型可能在一瞬间吐出几十个 delta。每个都驱动一次 Vue 更新，在部分 Android WebView 上会掉帧。

处理：

- 第一段立即显示
- 后续 delta 进队列
- 每 40ms 追加一小段
- 队列消费完再切定稿

这不是限网速，是限制“重画”的频率。

## 断开不保存

用户关页面/断网：

- 中止上游请求
- 不写入半截回复
- 返回 499

最终只有完整回复才落库。

## 踩过的坑

- 网络块切断 UTF-8 → `���`
- 结束换消息 id → 整个气泡重建 → 闪
- 拿掉 `v-memo` → 侧栏/历史打不开
- 为了渐入把流式渲染换成 chunk span → 逐行渲染坏掉

结论：流式渲染是一条很脆的路径，不要为了装饰效果替换它。

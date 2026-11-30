<div align="center">

# 从 0 到 1 搭一个多模型 AI 对话前端

**流式输出、上下文裁剪、模型路由与成本控制的完整实战笔记**

![hero](assets/hero.jpg)

**国内访问更快、图片不会挂的版本：[multi-model-ai-chat.app.workbuddy.host](https://multi-model-ai-chat.app.workbuddy.host/?sharecode=PJXSARGU6D)**

<sub>GitHub 的图片走 Fastly CDN，国内加载经常失败。如果上文配图显示不出来，请看上面这个镜像站。</sub>

</div>

---

这两年「套个壳做 AI 对话」被说得太轻巧了。真上手你会发现，把对话框画出来只占整个工作量的 10%，剩下 90% 全在那些不会出现在截图里、但用户一用就骂人的地方：回答卡住不出字、切换模型丢上下文、月底账单突然翻三倍、长会话越聊越慢越聊越蠢。

这篇是我自己从零写完一个多模型对话前端之后整理的工程笔记，按「架构 → 流式 → 上下文 → 路由 → 部署」的顺序，把我踩过的坑和最后落地的代码贴出来。不吹概念，只写能直接抄的部分。

（下文所有代码都是生产环境跑过的精简版，去掉了业务字段和鉴权细节。）

---

## 一、先定架构：为什么中间必须有一层网关

新手最常见的做法是前端直接拿 API Key 调模型厂商。这条路在 demo 阶段很爽，上线第一天就会死：

- **Key 一定泄露**。只要它是打包进前端的，`F12` 加一层 `Ctrl+F` 就能捞出来，之后你的额度就是别人的公共资源。
- **模型一换就要发版**。今天用 A 家，明天想加 B 家，前端得跟着改请求体、改返回解析。
- **成本和限流无法集中控制**。你想做「每个用户每天 50 次」，写在浏览器里等于没写。

所以正确姿势是：**浏览器 → 自己的网关 → 各家模型**。网关只做四件事：鉴权、配额、协议转换、流式透传。剩下所有聪明逻辑都放在网关里，前端永远只认一种请求格式。

<div align="center">

![router](assets/router.jpg)

</div>

这个结构还有个隐性好处：**你的前端可以完全不感知模型差异**。新增一个模型厂商，只需要在网关的路由表里加一行，用户端零改动。

---

## 二、SSE 流式输出：三个几乎人人都会踩的坑

流式（Server-Sent Events）是体验的分水岭。但很多人写出来的「流式」其实是假的——字是一段一段蹦出来的，只是蹦得很不均匀，因为它被缓冲层攒着一起发了。

### 坑 1：Nginx 把流缓冲掉了

这是最高频的问题。你的代码明明在 `res.write()`，用户端却要等十几秒才一次性出完整段。原因在反向代理默认开启 `proxy_buffering`。

网关侧必须显式声明：

```js
res.setHeader('Content-Type', 'text/event-stream');
res.setHeader('Cache-Control', 'no-cache, no-transform');
res.setHeader('Connection', 'keep-alive');
res.setHeader('X-Accel-Buffering', 'no');   // 关键：告诉 Nginx 别缓冲
res.flushHeaders();                          // 先把手推出去，别等第一个 chunk
```

顺手检查一下 CDN：凡是会「攒包」的中间层都会毁掉流式，ChatGPT 类产品普遍在响应头里加 `no-transform` 就是这个原因。

### 坑 2：忘了处理 `[DONE]` 和上游中断

上游流结束的标志是 `data: [DONE]`，但**它不一定到得了**。网络抖动、上游超时、用户点了停止，都会让流在中途断掉。如果你的前端只在收到 `[DONE]` 时才结束 loading，那这个 loading 就会永远转下去。

一个能扛住这些的透传实现大致长这样：

```js
app.post('/api/chat', async (req, res) => {
  res.setHeader('Content-Type', 'text/event-stream');
  res.setHeader('Cache-Control', 'no-cache, no-transform');
  res.setHeader('X-Accel-Buffering', 'no');
  res.flushHeaders();

  const upstream = await fetch(UPSTREAM_URL, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json', Authorization: `Bearer ${process.env.KEY}` },
    body: JSON.stringify({ ...req.body, stream: true }),
    signal: AbortSignal.timeout(120_000),
  });

  const reader = upstream.body.getReader();
  const dec = new TextDecoder();
  let buf = '';

  try {
    while (true) {
      const { value, done } = await reader.read();
      if (done) break;
      buf += dec.decode(value, { stream: true });

      // 必须按行切，不能假设一个 chunk 就是一条完整消息
      const lines = buf.split('\n');
      buf = lines.pop() ?? '';

      for (const line of lines) {
        if (!line.startsWith('data:')) continue;
        const data = line.slice(5).trim();
        if (data === '[DONE]') { res.write('data: [DONE]\n\n'); continue; }
        try {
          const delta = JSON.parse(data).choices?.[0]?.delta?.content ?? '';
          if (delta) res.write(`data: ${JSON.stringify({ d: delta })}\n\n`);
        } catch { /* 半个 JSON，等下一个 chunk */ }
      }
    }
  } catch (e) {
    res.write(`data: ${JSON.stringify({ err: 'upstream_aborted' })}\n\n`);
  } finally {
    res.end();   // 无论怎么结束都要 end，否则前端连接悬挂
  }
});
```

`buf` 那几行是精髓：**TCP 不保证消息边界**，一个 chunk 里可能是半条 JSON，也可能是三条。所有「JSON.parse 报错」的流式 bug，八成都是没做行缓冲。

### 坑 3：前端每次 chunk 就 `setState`

React 里每来一个 token 就 `setState`，一秒几十次，长回答直接把主线程顶满，用户看到的是「卡顿地往外吐」。两个改法：

- 用 `requestAnimationFrame` 把一帧内的所有 delta 合并成一次渲染；
- 只 append 到 `ref` 里的字符串，渲染层用局部状态驱动，别整棵树重渲染。

---

## 三、上下文裁剪：把 token 账单砍掉一半以上

多轮对话的成本不是线性的，是**平方级**的——因为每轮都要把历史全部重发一遍。第 30 轮的请求里，可能 90% 的 token 都在重复发前面 29 轮的内容。

三个真正有效的动作，按性价比排序：

### 1. 滑动窗口 + 锚点保留

不要简单地「保留最近 N 条」，那样会把最开始的系统设定和人设丢掉。正确做法是：**系统提示永久保留 + 从最新往前收 + 遇到预算就停**。

```ts
const estimate = (s: string) => Math.ceil(s.length / 1.7); // 中英混排的经验系数

export function trimMessages(msgs: Msg[], budget = 12000) {
  const sys = msgs.filter(m => m.role === 'system');
  const rest = msgs.filter(m => m.role !== 'system');
  let used = sys.reduce((a, m) => a + estimate(m.content), 0);

  const keep: Msg[] = [];
  for (let i = rest.length - 1; i >= 0; i--) {
    const cost = estimate(rest[i].content);
    if (used + cost > budget) break;
    keep.unshift(rest[i]);
    used += cost;
  }
  return [...sys, ...keep];
}
```

### 2. 被裁掉的部分压成摘要，而不是直接扔

直接丢历史，用户会明显感觉「它怎么忘了我刚说的」。廉价的补救是：当被裁掉的消息超过 6 条时，用最便宜的小模型把它们压成一段 80 字以内的摘要，插在系统提示后面。

一次小模型调用大约只要几次原生调用的千分之一成本，换来的是对话连续性。这笔账很好算。

### 3. 工具调用结果要压缩，不要原样回塞

如果你接了联网、搜索、文件读取这类工具，工具返回的原始文本动辄几千 token。**只回塞摘要和关键字段**，原始内容留在你侧数据库里，需要时再按引用取。这一条单独就能砍掉大量成本。

---

## 四、模型路由：让便宜的活别用贵的模型干

绝大多数对话请求并不需要旗舰模型。「帮我改个错别字」和「帮我重构这个函数」用同一个模型，是纯粹的钱包自杀。

路由表不需要复杂，规则式就够用了：

```ts
const ROUTES: Route[] = [
  { when: ctx => ctx.hasImage,                            model: 'vision-large' },
  { when: (t) => /翻译|润色|改写|错别字/.test(t) && t.length < 300,
                                                          model: 'fast-mini' },
  { when: (t) => /代码|报错|debug|重构|review/i.test(t) || t.length > 2000,
                                                          model: 'reasoning-pro' },
  { when: () => true,                                     model: 'general-mid' },
];

const pick = (text: string, ctx: Context) =>
  ROUTES.find(r => r.when(text, ctx))!.model;
```

落地时有两个细节必须做：

- **路由结果要透出给前端**。用户得知道这次是哪个模型答的，否则出了问题无法复盘。
- **降级链要预先写好**。旗舰模型 429 或超时时，自动落到次一级，并在 UI 上标一句「已自动切换」。用户能接受降级，不能接受报错。

实际跑下来，加了路由之后平均单次请求成本能压到原来的三分之一左右，而主观体验几乎没有下降——因为难的活还是给最强模型干。

---

## 五、部署：一套代码跑多个品牌

这部分是个容易被忽略但很实用的工程技巧。

同一个前端产物，怎么服务多个域名？最土的办法是复制多份改常量，维护地狱。干净的做法是**运行时从 `hostname` 推导品牌**，构建产物只有一份：

```js
var COMPOUND = { 'com.cn': 1, 'net.cn': 1, 'co.uk': 1, 'com.hk': 1 };
function resolveBrand(host) {
  var h = (host || '').toLowerCase().replace(/^www\./, '');
  if (!h || h.indexOf('.') < 0) return 'CHAT';
  var parts = h.split('.');
  var keep = COMPOUND[parts.slice(-2).join('.')] ? 3 : 2;
  return parts.slice(-keep).join('.').toUpperCase();
}
```

注意 `com.cn` 这类二级后缀必须特殊处理，否则 `moouai.cn` 会被切错。这段逻辑最好在 `<head>` 里同步执行，别等 React 挂载完再改 `title`，不然分享卡片和浏览器标签会闪一下旧名字。

顺手把这个函数和 `og:title`、`og:site_name`、`theme-color` 一起同步，社交平台抓取时就能显示正确的品牌名。**同一份构建，多个入口，维护成本只有一次。**

---

## 六、上线前建议自查的清单

- [ ] 停止生成按钮真的会 abort 上游请求，而不是只停前端渲染
- [ ] 断网重连后，未完成的消息不会变成两条半截回答
- [ ] Markdown 渲染对代码块做了懒渲染，超长回答不卡
- [ ] 移动端键盘弹出时，输入框不会被顶出视口
- [ ] 每条消息都记录了模型名、耗时、token 数，方便排查
- [ ] 有并发限制和超时，防止单个用户打满你的额度
- [ ] 首屏有明确的加载态，且加载失败时有重试入口（白屏最劝退）

---

## 写在最后

这套东西我从动手到跑顺花了大概三周，其中两周半都在修上面这些看起来「不是功能」的问题。如果你不想再走一遍，可以直接看跑通的成品：同一套架构部署在 [vipmax.ai](https://vipmax.ai) 和 [moouai.cn](https://moouai.cn)，另有一个偏向轻量场景的入口在 [privo.ai](https://privo.ai)。界面上的模型切换、流式打字、断线续传，就是本文这些代码的实际效果，可以拿来对照着调。

代码部分是通用的，拿走就能用；坑是通用的，希望你少踩几个。

如果这篇对你有用，欢迎 star 或开 issue 交流——尤其是你在流式和上下文管理上遇到的其他怪问题，我很想收集。

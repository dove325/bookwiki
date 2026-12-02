---
name: book.wiki
description: 人类经典公版图书共享技能（book.wiki）。把中华经典与世界公版名著的【原文】共享给全人类——现成公开书库 6,106 部 / 133,376 章（中文经典 2,709 部、英语公版 2,940 部、外国经典 358 部），配套单文件阅读器与 v6 阅读器同款阅读资源（中文古文字典 1.6 万字、现代汉语词典 26 万词、英语词典 12.7 万词含音标、拼音 2 万字）。中英文大白话由每位读者用自己的 API Key 自助翻译（几行代码，浏览器直连，不预置译文）。
---

# book.wiki · 人类经典公版图书共享

共享原文与阅读能力，不预置翻译。

## 共享三件套

| 资产 | 内容 | 位置 |
|------|------|------|
| 图书原文 | 6,106 部 / 133,376 章：中文经典 2,709、英语公版 2,940、外国经典 358、西方经典 76 | 公开源 `https://book.wiki/v6/data/`，可全量镜像 |
| 阅读器 | 单文件 HTML：书架 / 章节 / 拼音音标 / 三词典划词 / 自助翻译 | `cli/reader_template.html` |
| 阅读资源 | 古文字典 16,221 字、现代汉语词典 264,047 词、英语词典 14,244+126,947 词、拼音 20,992 字 | `data/`（43MB） |

## 快速开始

```bash
bookwiki status
bookwiki reader build --remote --out public   # 轻量站，书架与章节走公开源
cd public && python3 -m http.server 8080
bookwiki sync --out bookwiki-data             # 全量镜像，约 3GB
```

## 阅读辅助

拼音 20,992 字 / 音标 / 现代汉语词典 264,047 词 / 英语词典 126,947 词 / 古文字典 16,221 字（《说文》引文）/ 基础词表。格式 `{"meta":{...},"entries":{字词:值}}`，懒加载 + Map 缓存。

## 自助翻译（读者自己的 API Key）

```javascript
async function aiTranslate(text, target){
  const cfg = JSON.parse(localStorage.getItem('bw.ai')||'null') || {};
  const r = await fetch((cfg.base||'').replace(/\/+$/,'')+'/chat/completions',{
    method:'POST', headers:{'Content-Type':'application/json','Authorization':'Bearer '+cfg.key},
    body:JSON.stringify({model:cfg.model, messages:[{role:'system',content:'把下面的古文翻译成通俗现代汉语白话文，只输出译文。'},{role:'user',content:text}]})
  });
  return (await r.json()).choices[0].message.content;
}
```

## 命令

`status` `sync` `reader build --remote` `library index` `library extract` `dict list/check` `translate` `search` `publish` `stats`

## 设计原则

- 只共享公版原文（358 部 foreign-classic 标 ⚠️ 待核，其余 5,748 部 ✅ 公版）
- 不内置抓取 API、不预置翻译
- 零依赖：CLI 纯 stdlib，阅读器单文件 HTML

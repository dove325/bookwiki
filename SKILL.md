---
name: book.wiki
description: 人类经典公版图书共享技能（book.wiki）。把中华经典与世界公版名著的原文共享给全人类：中文古籍 10,873 部 / 149,327 卷（index.json 实测），单文件成品包 14,039 部；英文古籍与诗词全量库规模待重数。正文体量 GB 级，走公开源与 Releases，不进 git；译文一律由读者用自己的 API Key 自助完成。
---

# book.wiki · 人类经典公版图书共享

共享原文与阅读能力，不预置翻译。

## 共享二件套

| 资产 | 内容 | 位置 |
| --- | --- | --- |
| 古籍总库 | **10,873 部 / 149,327 卷**，4.66 GB | `数据/古籍cnkgraph/GuJi_organized`（`index.json` meta 实测） |
| 古籍原始卷宗 | 250,143 个 txt（含 OCR 分页碎片），4.87 GB | `数据/古籍cnkgraph/GuJi` |
| 单文件成品包 | 14,039 部 txt，6.92 GB；整包 `guji-v1.tar.gz` 2.24 GiB | `数据/古籍pack/guji-pack` |
| 阅读辅助 | 古文字典、现代汉语词典、英语词典含音标、拼音 | 站点 `v7/` 与 `v6/data/` |

口径区分：**部** 10,873（一《全宋诗》算一部）、**卷** 149,327（卷/篇/回文件数）、**包** 14,039（单文件成品包，是子集）。数字以文件与 index.json 实测为准。

## 不纳入开源的东西

站点内部章节 json（`v6/data/books` 下 159,629 个）是渲染层，混了线上排版、字号锚点、阅读位置这类只对 bok.wiki 前端有意义的字段，不对外开源。开源的只有原始 txt、清单、目录约定、取数脚本。

## 数据清单

- `GuJi_organized/index.json`（27 MB）：`meta` 给总量，`books` 给逐书目录
- `guji-pack/index.json`（2.28 MB）：每条形如
  ```json
  {"id":"000001","title":"御定佩文韵府","file":"books/000001.txt","bytes":64111331,"chars":21370443,"lang":"简"}
  ```
  `bytes` 为 UTF-8 字节数，`chars` 为汉字数。

## 怎么读

- 在线：`https://book.wiki` 的书院与书架页
- 本地全量镜像：拓 `GuJi_organized` 目录即可，卷级 txt 无依赖
- 阅读器：站点 `v7/reader/` 是现成实现（书架 / 章节 / 拼音音标 / 三词典划词 / 自助翻译）；本仓队伍项是把它抽成单文件模板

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

## 设计原则

- 只共享公版原文，不预置译文
- 不内置抓取 API，不代抓有版权内容
- 不把渲染中间数据当成果发布
- 零依赖：卷级 txt + 静态前端，一段 Python `http.server` 就能本地跑
- 许可：原文 CC0，清单与文档 MIT

## 已不再维护的旧口径

上一版本文件写的 `bookwiki status` / `bookwiki sync` / `bookwiki reader build` 那套 CLI 从未发布，仓里也没有 `cli/reader_template.html`，已从文档删除。

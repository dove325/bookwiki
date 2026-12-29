---
name: book.wiki
description: 人类经典公版图书共享技能（book.wiki）。把中华经典与世界公版名著的原文共享给全人类：中文古籍 14,039 部（index.json 实测）、站点章节数据 159,629 个 json，配套唐诗宋词选本与三词典划词阅读；英文古籍与诗词全量库规模待重数。正文体量 GB 级，走 book.wiki 公开源与 Releases，不进 git；译文一律由读者用自己的 API Key 自助完成。
---

# book.wiki · 人类经典公版图书共享

共享原文与阅读能力，不预置翻译。

## 共享二件套

| 资产 | 内容 | 位置 |
| --- | --- | --- |
| 古籍正文 | 14,039 部，6.76 GB，`books/NNNNNN.txt` | 本地 `数据/古籍pack/guji-pack`；整包 `guji-v1.tar.gz` 2.24 GiB，待分卷进 Releases |
| 站点章节 | 159,629 个章节 json | 公开源 `https://book.wiki/v6/data/`，可全量镜像 |
| 阅读辅助 | 古文字典、现代汉语词典、英语词典含音标、拼音 | 站点 `v7/` 与 `v6/data/` |

数字以服务器实测为准，不用旧文档里的 6,106 部 / 2,940 部英文口径。

## 数据清单

`guji-pack/index.json`，每条形如：

```json
{"id":"000001","title":"御定佩文韵府","file":"books/000001.txt","bytes":64111331,"chars":21370443,"lang":"简"}
```

`bytes` 为 UTF-8 字节数，`chars` 为汉字数。

## 怎么读

- 在线：`https://book.wiki` 的书院与书架页
- 本地全量镜像：从 `https://book.wiki/v6/data/` 拉章节 json，古箱就是 `数据/*.txt`，前端任意静态服务器都能起
- 阅读器：站点 `v7/reader/` 是现成实现（书架 / 章节 / 拼音音标 / 三词典划词 / 自助翻译）；本仓的队伍项是把它抽成单文件模板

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
- 零依赖：站点为静态文件，一段 Python `http.server` 就能本地跑起来
- 许可：原文 CC0，清单与文档 MIT；权利存疑条目核实后下架

## 已不再维护的旧口径

上一版本文件写的 `bookwiki status` / `bookwiki sync` / `bookwiki reader build` 那套 CLI 从未发布，仓里也没有 `cli/reader_template.html`。这些命令已从文档删除，避免读者照着敲一遍却找不到程序。

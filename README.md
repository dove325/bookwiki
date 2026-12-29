# book.wiki

人类经典公版图书共享：原文全部公开，翻译由读者用自己的 API Key 自助完成。

book.wiki 是一个人维护的公版书库站点（<https://book.wiki>）。这个仓库放它的**数据清单、目录结构、取数说明**；正文是 GB 级，不进 git——走公开源和 Releases。

## 现在有什么（2026 年 12 月实测）

| 库 | 规模 | 落点 |
| --- | --- | --- |
| 中文古籍（站点在库版） | **23,356 部**，7.6 GB | 站点 `v7/guji/data/books` 目录数；`/guji` 与 `/ancient/` 读的就是这套，页头写：23,340 部 |
| 中文古籍（整理版） | **10,873 部 / 149,327 卷**，4.66 GB | `数据/古籍cnkgraph/GuJi_organized`，`index.json` meta |
| 中文古籍（原始卷宗） | **250,143 个 txt**（含 OCR 分页碎片），4.87 GB | `数据/古籍cnkgraph/GuJi` |
| 中文古籍（单文成品包） | **14,039 部** txt，6.92 GB；整包 `guji-v1.tar.gz` 2,406,947,688 字节 | `数据/古籍pack/guji-pack` |
| 中文诗词库 | **2,021,512 首**（去重后 1,386,342 首），**49,310 位作者**，657 MB | 服务器 `poetry-db2/poetry.db`（`w` 表同数行）+ `poetry-corpus/corpus2.jsonl` |
| 古登堡英语公版 | **53,953 种**书目页 | `站点/v7/library/gutenberg`；正文指向 Project Gutenberg，不落盘 |
| 英语诗 | **3,080 首 / 129 位诗人**，18.3 MB | `站点/v7/worldpoetry`（PoetryDB 来源） |
| 英语书目精选 | 1,511 种 | `站点/v7/library/english-catalog-data.json` |

古籍有**四套口径**，对外报数得说清是哪一套：站点在库 23,356 部（读者点得开的那一套，页头写 23,340）/ 整理版 10,873 部、149,327 卷 / 原始卷宗 250,143 个 txt / 成品包 14,039 部。它们不是同一批文件，不能相加。

诗词两个数字：未去重 2,021,512 条，按「标题+作者」去重 1,386,342 首。对外写「200 万+ 首」是稳的。

## 诗词库分类（库内 `group by k` 实测）

| 类别 | 数量 |
| --- | --- |
| 诗词 | 747,919 |
| 律诗 | 538,677 |
| 绝句 | 393,266 |
| 古风 | 183,876 |
| 词 | 65,564 |
| 曲 | 22,949 |
| 联 | 22,250 |
| 排律 | 14,710 |
| 四言诗 | 9,238 |
| 乐府曲辞 | 7,192 |
| 辞赋 | 6,045 |
| 六言诗 | 4,466 |

## 不上开源的东西

站点内部的章节 json（`v6/data/books` 下 159,629 个）**不进开源范围**。那是渲染层：里面混了线上排版、字号锚点、阅读位置这类只对 book.wiki 前端有意义的字段。开源的只有：原始 txt、书目清单、目录约定、取数脚本。

## 数据怎么拿

1. **古籍清单（整理版）**：`GuJi_organized/index.json`（27 MB），`meta` 给总量，`books` 给逐书目录；单书 1 部 1 目录、卷级 txt。
2. **古籍清单（站点版）**：`v7/guji/data/guji-books-*.json` 按经、史、子、集、道家、释家等分类分文件；`books/` 下 23,356 个书目录。
3. **成品包清单**：`guji-pack/index.json`（2.28 MB），每条形如 `{"id":"000001","title":"御定佩文韵府","file":"books/000001.txt","bytes":64111331,"chars":21370443,"lang":"简"}`。
4. **诗词库**：`poetry-corpus/corpus2.jsonl` 一行一诗，无需数据库；`poetry-db2/poetry.db` 是带 FTS 全文索引的 SQLite 版。
5. **英语公版**：古登堡 53,953 本书目页每页带 `canonical` 与元数据；要全文请走项目官方 mirror。
6. **整包分发**：`guji-v1.tar.gz` 约 2.24 GiB，超过 GitHub 单资产 2 GB 上限，需分卷（`split -b 1900m`）+ `.sha256` 后发 Releases。此项待办。

## 目录约定

```
数据/古籍cnkgraph/GuJi/##          原始卷宗（卷级 txt + 图片清单）
数据/古籍cnkgraph/GuJi_organized/## 整理版：1 书 1 目录，index.json 总清单
数据/古籍pack/guji-pack/##         单文件成品包：books/NNNNNN.txt + index.json
站点/v7/guji/data/##               站点在库版：books/ + 分类清单 json
站点/v7/library/gutenberg/##       古登堡书目：PGID-标题.html
站点/v7/worldpoetry/##             英语诗：poem/ + author/ + data/
站点/poetry-corpus/##              中文诗词 jsonl 平文件
站点/poetry-db2/##                 中文诗词 SQLite（含 FTS）
```

## 定位与不做的事

- 只共享**公版原文**，不预置译文：翻译由读者带自己的 API Key 在前端直连完成，站点不保存译文。
- 不内置抓取第三方站点的接口，不代抓有版权的书。
- 不把渲染用的中间数据当成果发布。

## 许可

古籍、古登堡作品、英语诗与中文古诗词均为公有领域。本仓库的清单、文档、脚本以 MIT 发布，原文文本以 CC0 1.0 释出。若某条目权利状态存疑，开 issue 指出，核实后立刻下架。

## 路线图

- [ ] `guji-v1.tar.gz` 分卷 + 校验和，发 Releases
- [ ] 诗词库（202 万条）分卷 + 校验和，发 Releases
- [ ] 补 `docs/schema.md`：卷级 txt 与 corpus2.jsonl 的字段口径
- [ ] 补单文件阅读器模板（现在只在站点 `v7/reader/` 里）

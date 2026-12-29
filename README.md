# book.wiki

人类经典公版图书共享：原文全部公开，翻译由读者用自己的 API Key 自助完成。

book.wiki 是一个人维护的公版书库站点（<https://book.wiki>）。这个仓库放它的**数据清单、目录结构、取数说明**；正文是 GB 级，不进 git——走公开源和 Releases。

## 现在有什么（2026 年 12 月实测）

| 库 | 规模 | 落点 |
| --- | --- | --- |
| 中文古籍（整理版） | **10,873 部 / 149,327 卷**，4.66 GB | `数据/古籍cnkgraph/GuJi_organized`，`index.json` meta：`books:10873`、`juan_files:149327`、`source_volumes:11149`，生成于 2026-12-26 |
| 中文古籍（原始卷宗） | **250,143 个 txt**（含 OCR 分页碎片），4.87 GB | `数据/古籍cnkgraph/GuJi` |
| 中文古籍（单文成品包） | **14,039 部** txt，6.92 GB；整包 `guji-v1.tar.gz` 2,406,947,688 字节 | `数据/古籍pack/guji-pack` |
| 古登堡英语公版 | **53,953 种**（53,953 本书目页 + 1 个索引 json） | `站点/v7/library/gutenberg`，每本一页带元数据与摘要，正文指向 Project Gutenberg；`read/` 下只放了双语示例 |
| 英语诗 | **3,080 首 / 129 位诗人**，18.3 MB | `站点/v7/worldpoetry`（`poem/` 逐首 html + `author/` 诗人页 + `data/` 索引） |
| 英语书目精选 | 1,511 种 | `站点/v7/library/english-catalog-data.json` |
| 中文诗词全量库（100 万首量级） | 待重数 | **未核实** |

上一版 README 只写了 `guji-pack` 的 14,039 部，那是单文件成品包的口径，不是家底。全库是 **10,873 部 / 149,327 卷**。

三个数字带清楚，不然很容易互相混淆：

- **部**：一部书（《全宋诗》算一部）— 10,873
- **卷**：一部书按卷切碎后的文件数（卷、篇、回）— 149,327
- **包**：打成单个 txt 的成品包，只有 14,039 部，是子集

## 不上开源的东西

站点内部的章节 json（`v6/data/books` 下 159,629 个）**不进开源范围**。那是渲染层：里面混了线上排版、字号锚点、阅读位置这类只对 book.wiki 前端有意义的字段，对外公开没意义。开源的只有：原始 txt、书目清单、目录约定、取数脚本。

## 数据怎么拿

1. **古籍清单**：`GuJi_organized/index.json`（27 MB），`meta` 给总量，`books` 给逐书目录；单书 1 部 1 目录、卷级 txt。
2. **成品包清单**：`guji-pack/index.json`（2.28 MB），每条形如 `{"id":"000001","title":"御定佩文韵府","file":"books/000001.txt","bytes":64111331,"chars":21370443,"lang":"简"}`；`bytes` 为 UTF-8 字节数，`chars` 为汉字数。
3. **英语公版**：古登堡 53,953 本书目页每页带 `canonical` 与元数据，正文不落盘（指向 Gutenberg）。要全文镜像请走项目官方 torrent/mirror，不要抄本站目录页。
4. **整包分发**：`guji-v1.tar.gz` 约 2.24 GiB，超过 GitHub 单资产 2 GB 上限，需分卷（`split -b 1900m`）+ `.sha256` 后发 Releases。此项待办。

## 目录约定

```
数据/古籍cnkgraph/GuJi/##          原始卷宗（卷级 txt + 图片清单）
数据/古籍cnkgraph/GuJi_organized/## 整理版：1 书 1 目录，index.json 总清单
数据/古籍pack/guji-pack/##         单文件成品包：books/NNNNNN.txt + index.json
站点/v7/library/gutenberg/##       古登堡书目：PGID-标题.html
站点/v7/worldpoetry/##             英语诗：poem/ + author/ + data/
```

## 定位与不做的事

- 只共享**公版原文**，不预置译文：翻译由读者带自己的 API Key 在前端直连完成，站点不保存译文。
- 不内置抓取第三方站点的接口，不代抓有版权的书。
- 不把渲染用的中间数据当成果发布。

## 许可

古籍、古登堡作品与英语诗均为公有领域。本仓库的清单、文档、脚本以 MIT 发布，原文文本以 CC0 1.0 释出。若某条目权利状态存疑，开 issue 指出，核实后立刻下架。

## 路线图

- [ ] 重数中文诗词全量库，把上表的「未核实」填成实测数字
- [ ] `guji-v1.tar.gz` 分卷 + 校验和，发 Releases
- [ ] 补 `docs/schema.md`：整理版卷级 txt 的命名与目录规则
- [ ] 补单文件阅读器模板（现在只在站点 `v7/reader/` 里）

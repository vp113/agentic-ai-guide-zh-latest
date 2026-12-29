# 中文版 PDF 验收与历史复验记录

## v1.5-zh.2 免责声明、署名与元数据修订后的最终交付（2026-12-29）

- **修订原因**：旧 PDF p29 的免责声明沿用原中文译本口径，容易把原作者对英文原著的 AI 披露、原译者对原译本的人工审校误解为适用于整个修订版；联系段还留有 `[first_name]r@gmail.com` 占位符却呈现为正式联系信息，并引导读者把修订版问题发给原译者。页内只指向原译本，未说明独立修订者、本修订的 AI 辅助与验证边界，许可证署名义务也未列全三方。以上是译文来源说明与本 PDF 实际归属不符，应更正。
- **源码修订（仅 `book.tex` 与相关交付记录）**：p29 保留英文原著的免责声明实质，但明确归属为原作者对英文原著的声明；反馈改为维护者 @vp113 与本项目 GitHub Issues，移除占位符及原译者个人邮箱；AI 披露明确属于英文原著，修订版并非原作者审定或背书；许可证段列明原作者 Haggai Roitman、原译者 Jiancong Zhu（@Chasing1020）与修订维护者 Rhys Lin（@vp113）三方署名、许可证链接、注明修改及相同方式共享义务；保留原中文译本及人工审校的署名，明确其仅适用于原译本；新增「中文修订版声明」，说明这是 @vp113 基于原译本独立维护的非官方修订版，对照 v1.5 增量修订，原译者与原作者未参与制作、审定或背书，AI 辅助、差异核对、自动检查、独立只读复验及未全书人工逐字校对的边界，修订错误由维护者负责。
- **PDF 元数据**：`pdfauthor` 由「Haggai Roitman（原著）；Jiancong Zhu（中文翻译）」更新为「Haggai Roitman（原著）；Jiancong Zhu（原中文翻译）；Rhys Lin（中文修订）」；Title、Subject 的 Version 1.5／arXiv v4、Keywords、Creator、Producer 与不加密 PDF 1.7／A4 保持正确。README 与 LICENSE 的署名、许可及修订版措辞同步；英文 `%` 原始注释保留作历史底稿，不再作为当前中文正文。
- **完整重建与最终产物**：修正后执行 `python build.py --keep`（输出 `D:/agentic-ai-v15-en/work/build_disclaimer_revision.out`），退出码 **0**，四遍 XeLaTeX 为 **708 → 779 → 779 → 779**，页数仍 **779**。最终 `agentic-ai-guide-zh.pdf` 与 `book.pdf` 字节一致，均 **10,685,521 bytes**，MD5 **`3832f16da7dc80475866e3a19784eeb7`**，SHA-256 `5e3f326b485a4dcdb794e0eb43e7c61d8e3eeb7a369ba7ddc819bfc70c8bb97f`。此前的 `a759…`（独立复验前）、`e68e…`（复验后首次重建）及各自报告是历史审计证据；当前交付为本次 `3832…` / `v1.5-zh.2`。
- **日志与内容复测**：TeX 实际错误、undefined citation／reference、multiply defined、Missing character、Rerun 请求均为 **0**；仍仅既有两条微小 Overfull（0.111 pt 在 `book.tex` 输入 1216–1217，因前页署名内容增加数行而相对旧日志后移；0.87877 pt 仍在 `contents/part5.tex` 输入 7597）与两处粗体 `\texttt` 回退（日志行 1554–1555、1814–1815；输入行 187、4758），另有两条既有 tcolorbox `nobreak` 警告。BibTeX **0 error**，仅两条既有空字段警告，生成并使用 **707** 条（`book.bib` 725 条）。`pdffonts` **54** 个字体记录全部嵌入，其中 **48** 个有 Unicode 映射；`pypdf` 全 779 页拼接抽取 **1,254,924** 字符，U+FFFD **0**、含 `??` 页 **0**。书签仍 **1,236** 条（13／36／373／814），命名目标 **12,801**；测验行首「答：」仍 **138** 个，结构、分页与 p209/p665 等先前修复内容未回归。
- **p29 目视与文本验收**：新 PDF p29 已重新渲染查看，全部修订声明与链接排在同一页、无截断或溢出；`pypdf` 实证作者、原译者、修订者、GitHub Issues、CC BY-SA 4.0、v4 arXiv 标识与新仓库 URL 均可复制；旧占位符 `[first_name]`、原译者个人邮箱、旧「本书由作者核实／翻译声明」笼统归属不再出现在有效页面。p30 仍为「关于作者」。本次针对前言与元数据的主进程重建、目视和自动核验不等同于新的独立人工审定；独立只读复验已覆盖的技术正文未改动。

---

## v1.5-zh.1：发布前独立复验后的修复与重建（2026-12-28）——前序快照

> 以下为 `v1.5-zh.1` 的独立复验处置与重建记录，所载 MD5 `e68e…` 与「未加入 PDF Author」等状态已被上方 2026-12-29 的 `v1.5-zh.2` 免责声明／署名修订取代；保留原文作为历史审计轨迹。


- **范围与独立性**：主会话完成 Stage 1–4 的同步与验收后，用户另开全新只读 AI 会话，对当时交付（提交 `fe41220`、PDF MD5 `a759fe35c796b132ccf590eb6831c32e`）作风险导向的发布前独立复验。报告正文保留于 [`qa/v1.5-pre-release-independent-recheck.md`](v1.5-pre-release-independent-recheck.md)（入库仅清理 Markdown 行尾空白，不改结论）；它是复验时点的历史报告，所载旧哈希不再等于修订后的最终 PDF。独立复审未调用子代理或其他模型、未联网、未编辑、重建或提交；本节的复核、修订与重建由主会话负责。
- **独立复验结论**：总体判定为**可发布，但建议修正少量问题**；未发现阻塞发布的新增正文缺失、测验答案错误、构建失败或成品身份与声明不符。独立会话逐题核对了全部 Q118–Q137、逐段核对了结论新增内容，将第 9、14、20、31 章全文与 v4 语义对照，并按 v3→v4 变更量抽读高风险旧章；还独立复算了 PDF、日志、字体、书签、题量与标签。它确认了 4 项本地问题及 1 项上游不一致，均经主会话回查源码、提交历史与英文原文后处置如下。

| 独立复验发现 | 主会话复核与处置 | 状态 |
|---|---|---|
| GRPO 长度归一化旧勘误注与正文／记录不一致 | 最终中文已跟随 v4 对原句的自行改写“逐 Token 项取平均，使长回答不主导梯度”，与旧中文勘误的实质澄清相容，并非回退到 v1.4 错误原句。保留新版译文，移除 `contents/part3.tex` 中失效的 `% 勘误` 注；勘误记录把第三轮 P2-1 标为已被上游修订吸收而退役，并更正“原样保留”的声明。 | **已关闭** |
| 仅称“Q118–Q137 与结论无逐行英文注释”，披露范围过窄 | README、CLAUDE、本验收总览、同步报告统一为：第一轮新增的四章、若干新小节以及 Q118–Q137 与结论新增内容主要以纯中文加入，没有逐行英文来源脚手架；继承的双语段落仍保留注释。未伪造或删除注释，属形式披露而非漏译。 | **已关闭** |
| Q24 的约 2.1× 勘误记录过期，成品实际为约 5× | v4 已改用 Wu 等人的实测口径，中文正文已忠实更新为约 21% 训练时间、约 5×；`contents/part6.tex` 中失效的 Amdahl 勘误注已移除，`qa/source-errata.md` 第 5 项标为已被 v1.5 实测更新取代，不再声称约 2.1× 留在成品。 | **已关闭** |
| 第 9 章 LLM-as-Jev 预填前缀多一个 ASCII 撇号 | `contents/part2.tex` 的 `“Best answer: ['’` 已改为 `“Best answer: [”`；重建后 p209 的 pypdf 抽取为 `“Best answer: [”`，渲染页目视确认成品不再含多余撇号，与 v4 及 Q122 一致。 | **已关闭** |
| 上游观察：ROFT 的 SWE-bench Pro 数值在 v4 内部不一致 | v4 What’s New 写 26.8%，正文实验表写 29.0%；中文 p36 与 p284 分别忠实照译。已在 `qa/source-errata.md` 标为上游待核，不计作同步错误；没有一手论文或作者证据前不改任一数值。 | **记录为上游待核，非阻塞** |

- **实际源码修订**：`contents/part2.tex` 仅删除预填字符串中一个多余撇号；`contents/part3.tex` 仅移除一条失效的 GRPO 勘误注释；`contents/part6.tex` 仅移除一条失效的 Amdahl 勘误注释。其余改动均为文档与 QA 记录；未改英文原文、书目或其他技术正文，也未把 2.1× 旧结论重新写回正文。
- **修订后的最终产物**：修正后重新执行 `python build.py --keep`（输出 `D:/agentic-ai-v15-en/work/build_post_independent_recheck.out`），退出码 **0**，四遍 XeLaTeX 页数 **708 → 779 → 779 → 779**。最终 `agentic-ai-guide-zh.pdf` 与 `book.pdf` 字节一致，均 **779 页、10,687,087 bytes**，MD5 **`e68e8b26a8c9f7fd821b93135d1cf60c`**，SHA-256 `2c550d2cf21294e603c6cfca3c7ad969cc8cc155ddc6063fe49fa7351474ac0a`。前一版本 `a759…` 的独立复验报告作为历史证据保留；旧 PDF 已被本次重建覆盖，不再作为读者交付物。
- **重建后的日志与结构复测**：TeX `!` 错误、undefined citation／reference、multiply defined、Missing character、Rerun 请求均为 **0**；仍仅两条既有微小 Overfull（0.111 pt、0.87877 pt）与两处粗体 `\texttt` 回退，另有两条既有 tcolorbox `nobreak` 警告。BibTeX **0 error**，仅两条既有空字段警告，生成并使用 **707** 条（`book.bib` 725 条）。`pdffonts` **54** 个字体记录全部嵌入，其中 **48** 个有 Unicode 映射；6 个无 ToUnicode 者为已嵌入数学符号字体。`pypdf` 全 779 页拼接抽取 **1,254,601** 字符，U+FFFD **0**、含 `??` 页 **0**。书签仍 **1,236** 条（13／36／373／814），命名目标 **12,801**；四个新章标签仍为第 9 章 p207、第 14 章 p288、第 20 章 p402、第 31 章 p618；p651–708 抽取到 **138** 个行首“答：”，题量不变。
- **成品抽查与边界**：新 PDF 的 p209 已渲染查看，修正为 `“Best answer: [”`；p310 的有效中文为 v4 新表述“对每条回答内的逐 token 项取平均，使长回答不主导梯度”，无旧勘误句；p665 的有效中文为“约 21% 的训练时间……约合 5× 加速”，无 `2.1` 残留。README、CLAUDE、勘误表、同步报告与本节口径一致。独立复审的范围是全部新增测验、结论新增内容、四个新章全文及旧章风险抽样，不是全书逐字校对或人工领域专家终审；ROFT 上游冲突保持公开待核。
- **最终结论**：独立复验确认的本地问题均已修复或记录退役，源码修订后完整重建成功，最终交付为根目录 `agentic-ai-guide-zh.pdf`（MD5 `e68e8b26a8c9f7fd821b93135d1cf60c`）。仅本地提交；未推送、未同步远端、未访问 GitHub。

---

## v1.5 同步阶段验收（Stage 4，独立复验前的前序快照）

> 以下为独立复验前的同步阶段自检记录，所载产物 MD5 `a759fe35c796b132ccf590eb6831c32e`、纯中文范围和“勘误均保留”等口径已被上方独立复验与修订取代；保留原文作为历史审计轨迹，不应当作当前状态。

- **验收对象**：本地分支 `sync-v1.5-zh`。最终验收所据源码为 `3280357`（`Complete Part VI and math appendix v1.5 alignment`）；其后的 `7e9b75b` 与本次 Stage 4 提交只记录 QA 或修改 Markdown／注释，不改变已验收的 LaTeX 源文与 PDF。
- **英文基准**：arXiv `2606.24937v4`（Version 1.5，2026-12-07），对照旧版 `2606.24937v3`（Version 1.4，2026-09-29）。
- **最终产物**：`agentic-ai-guide-zh.pdf` 与 `book.pdf`，均为 **779 页、10,687,084 bytes**，MD5 `a759fe35c796b132ccf590eb6831c32e`。
- **结论**：**计划内的 v1.5 增量同步与最终验收完成。** Stage 1 稳定构建、Stage 2 审阅首轮成果并定位差异、Stage 3 的 26 个单元逐章对齐、Stage 4 文档收口与产物验收均已执行；完整构建退出码 0，日志无错误、未定义引用、缺字或重复标签。
- **验收性质**：这是同步主进程的 AI 辅助逐章差异审计、静态计数、完整构建与重点页 PDF 抽取复核，**不是独立于同步流程的人工逐字校对或第二模型复验**。下文的通过是对已列检查范围负责，不等同于绝对无错保证。

### 1. 内容对齐范围与已知边界

| 范围 | 最终状态与证据 |
|---|---|
| 新增／重组章 | 第 9、14、20、31 章整章在库；最终 PDF 渲染为第 9 章 p207、第 14 章 p288、第 20 章 p402、第 31 章 p618，标题与 v4 一致 |
| 其余原有章节与前置内容 | 逐章按 v3→v4 增量核对并做必要补正；Preface、Introduction、GAS 运行示例另见单元 19–20，缩写、术语、参考文献与勘误按实际范围更新 |
| 测验、速查、结论、附录 | Part VI 与附录全部核对；补齐 Q93 的整段 MCP 规范限定、旧题更新与复习注释、速查表头、结论节引用与强调、附录秩界／Hessian 近似与引文／贝叶斯闭式解／章指针 |
| 最终数值 | 35 个编号章 + 附录 A；测验 **138** 题（原 118 + 新 20，顺序与 v4 相同）；`book.bib` **725** 条，最终 BibTeX 使用 **707** 条；最终 **779** 页 |

**明确保留的已知边界：**

1. **双语来源注释的既有形式差异。** 第一轮新增的 Q118–Q137 共 20 道 v1.5 新题，以及结论中新增的开放挑战／延伸阅读内容，最初以纯中文正文加入，没有逐行英文 `%` 脚手架。Stage 3 用独立提取的 v4 raw 逐题／逐段核对内容完整准确，保留中文正文，不虚构来源注释，也不把缺少注释误判为漏译。其余继承的双语段落继续保留英文来源注释。
2. **书目字段。** 新增条目由 v4 的 `book.bbl` 整理、反推，个别月名、arXiv note、丛书卷号或机构／期刊字段可能比原 `references.bib` 简化；`book.blg` 的两条空字段警告是已知基线。未声称已与未提供的原始 bib 源字段逐项等同。
3. **翻译性质。** 以原有中文译文复用为先，仅对差异或错误做必要修改；全书仍有 AI 辅助增量译文，未独立人工通读校对，欢迎读者反馈。

### 2. 文档、元数据与版本口径

- `README.md`：Pages badge 与正文均由旧 745 改为 **779**；质量声明改为逐章差异、自动检查与重点复核，明确未逐字人工独立校对；v1.5 状态更新为最终完成，并公开纯中文新增段落的注释形式差异；CI 触发说明与实际工作流对齐。
- `CLAUDE.md`：顶部由“同步进行中、尚有缺口”改为完成状态、验证边界与 779 页基线；记录新题／结论的来源注释例外；QA 文件索引区分当前验收与历史归档；Active branch 改为本地 `sync-v1.5-zh`，明确未获指示不推送／不同步／不访问 GitHub。
- `qa/terminology.md`：保留既有约定与 v1.5 专题词表，新增定稿复核；记录最终术语示例、附录本地化章号及不得无序全局替换的约束。
- `qa/source-errata.md`：更新复核日期与 v1.5 状态；确认原有 12 类勘误及 GRPO 长度归一化说明保留，没有因升级而撤回。
- `qa/v1.5-sync-report.md`：顶部标明最终状态、早期快照与最终证据的区别；追加 Stage 4，保留 26 个单元的核对记录与已知限制。`.github/workflows/build.yml` 仅修正过时的分支注释（`development` → `update-latest-zh`），不改行为。

**PDF 元数据与版本实测：**

| 项目 | 实际值 |
|---|---|
| 标题 | 智能体 AI 漫游指南：从基础到系统 |
| 作者 | Haggai Roitman（原著）；Jiancong Zhu（中文翻译） |
| Subject | The Hitchhiker's Guide to Agentic AI 中文版（对应英文 Version 1.5，arXiv:2606.24937v4） |
| 封面署名 | 标题页 p1 印有 Haggai Roitman、2026 与 `Version 1.5`；翻译声明保留原译者 Jiancong Zhu 及原中文项目出处，修订维护者 Rhys Lin 的署名见 README |
| 技术属性 | PDF 1.7、A4（595.28 × 841.89 pts）、未加密、779 页；Creator 为 hyperref，Producer 为 MiKTeX-dvipdfmx |

本次没有改动 `book.tex` 的元数据、标题页或正文，因为其版本标示和原著／原译者归属已正确；不将修订者写入 PDF 的 Author 字段是现有署名分工，不构成版本错误。

### 3. 最终构建、日志、字体与可复制性

- **权威构建**：从已提交源码执行 `python build.py --keep`（输出 `work/build_stage3_part6.out`），退出码 **0**；四遍 XeLaTeX 页数为 708 → 779 → 779 → 779。`book.pdf` 与 `agentic-ai-guide-zh.pdf` 字节相同，大小与 MD5 如上；构建产物与日志保持未跟踪。
- **LaTeX 日志**：`!` 错误 0、undefined citation／reference 0、multiply defined 0、Missing character 0、Rerun 请求 0。
- **仅有的两条 overfull**：0.111 pt，`book.tex` 输入 1214–1215 的缩略语 KTO 行；0.87877 pt，`contents/part5.tex` 输入 7597 的窄表格末行。均为既有基线，无新增或扩大。
- **仅有的两处字体回退**：粗体 `\texttt` 的 `TU/lmtt/bx/n` → `TU/lmtt/b/n`，输入行 187、4758；仅 Info 级、字形正常，属既有基线。
- **BibTeX**：`book.blg` 为 0 error，仅 `nvidia_oo_agents_2026` 的 institution 与 `watkins1989learning` 的 journal 两条空字段警告；`book.bbl` 生成 707 条，与 `\begin{thebibliography}{707}` 对应。
- **嵌入字体**：`pdffonts` 共 **54** 个字体记录，`emb` 全为 **yes**；其中 **48** 个有 ToUnicode（含所有 CJK 字体），6 个沿用数学符号字体的自定义编码而无 ToUnicode：`LMMathSymbols6/7/8/9/10-Regular` 与 `LMMathExtension10-Regular`。它们均已嵌入、非中文正文缺字；数学下标在 pypdf 纯文本中可能扁平化为行内形式，视觉公式及关键数值另行核对。
- **全文抽取**：`pypdf` 遍历 779 页共抽取 1,254,602 个字符，U+FFFD 为 **0**，含 `??` 的页面 **0**；p1、p3、p207、p288、p402、p618、p651、p710、p720、p774 等中文正文、标题与关键数字可复制。p650–779 另有 75 条可见文本定点检查，全部命中。

### 4. 章节、书签、测验与新章标签

- **章数**：LaTeX 有效源码共 36 个 `\chapter`：35 个编号章 + `数学基础`；`book.tex` 的 `\chapter*`（守护天使系统等前置项）不计入 35 章。顺序为 Part I 1–3、Part II 4–14、Part III 15、Part IV 16、Part V 17–32、Part VI 33–35、附录 A。
- **PDF 书签**：`pypdf` 读到 **1,236** 条，其中顶层 **13**（7 个前置项 + 第 I–VI 部分）、章级 **36**（35 章 + 附录 `数学基础`）、节级 **373**、子节级 **814**；无缺章或重复。命名目标 **12,801** 个。章节书签沿用既有样式，只显示章标题、不在标题中拼“第 N 章”；章首页则排印“第 N 章”。目录中的节编号与正文／页码映射正常。
- **最终页码图**：封面 p1；目录 p3 起；第 I 部分 p51；第 VI 部分 p650；**第 33 章测验 p651–709；第 34 章速查 p710–719；第 35 章总结与未来方向 p720–727；参考文献 p728–773；附录 A p774–779**。
- **新章标签**：四个 `\label` 由最终 `book.aux` 解析为 `ch:system-one-models` → 第 9 章 p207；`ch:synthetic-curricula` → 第 14 章 p288；`ch:context-semantics` → 第 20 章 p402；`ch:agent-runtimes-ops` → 第 31 章 p618。目标页码与书签、渲染页一致，全文无未定义引用。
- **题数**：`contents/part6.tex` 测验章有效 `questionbox` **138** 个；其他章节另有 13 个同款讨论框（开放问题／设计问题），不计入测验。最终 PDF p651–709 的抽取文本中有 **138** 个行首“答：”，与源码及 v4 的 118 + 20 一致；新增题组和 Q93 新限定已渲染核对。
- **参考文献**：最终 PDF 从 p728 的 [1] 到 p773 的 [707]，BibTeX 无错误；`book.bib` 的 725 个存储条目中 707 个被正文实际调用，未使用项不等于丢失。

### 5. 交付与后续

- 读者交付物为仓库根目录 `agentic-ai-guide-zh.pdf`；同时存在字节相同的 `book.pdf`。两者由上述 LaTeX 源码经四遍 XeLaTeX + BibTeX 生成，均为本地未跟踪构建产物。
- 本次仅本地提交，**未推送、未同步远端、未访问 GitHub、未改动 `main` 或历史 `update-latest-zh`**。后续如继续编辑，先重跑完整构建并对照上列基线与已知边界；讨论前端更新或升级上游时不要把当前记录外推为未核验范围。

---

# 历史归档：第八轮独立复验（v1.4，27f0588，2026-10-24）

> 以下为 v1.4 发布前的历史报告，保留原始正文。其中的 31 章、679 页、460 条参考文献、CI run 等只适用于当时提交 `27f0588`，不是当前 v1.5 状态。

- 审查对象：`update-latest-zh` 分支，HEAD `27f0588`（`docs(build): complete pre-release audit fixes`）
- 上轮报告：`f33ae2e`（`qa/independent-review.md` 第七轮，PDF 通过；剩余 README 页数、7 处结构引用、CLAUDE.md 事实错误等）
- 复验日期：2026-10-24
- 英文基准：arXiv `2606.24937v3`（Version 1.4，2026-09-29）
- 构建产物：`agentic-ai-guide-zh.pdf`，**679 页**，9,926,592 字节，MD5 `06381aca8a53605688ed37ce3ffe7875`；生成于 2026-10-24 10:07:42（+08）；源码最后修改 09:54:03，`build.py` 09:55:16，提交 10:09:02
- 审查范围：仅复核 `27f0588` 的收尾修改（9 个文件，+378/−11）；不重复此前已通过的全书翻译、技术勘误与版面验收
- 审查方式：只读仓库源码、PDF、日志、Git diff 与 CI 页面；另在临时目录对 `build.py` 做隔离行为测试。未修改源码、PDF 或其他文件，仅更新本报告

## 验收结论

**通过（发布验收）。** README 页数、7 处结构引用、目录编号间距、`build.py` 的 BibTeX 门禁与日志保留均已完成并验证；PDF 仍为 679 页，未发现新增内容、目录、引用或排版回归；CI run `40052969937` 为 success。

仍发现 **3 项新的 P3 文档一致性问题**（勘误文档指向实际未改、`qa/source-errata.md` 原第七轮记录（现第八轮）声称已改、两份 QA 文档的轮次编号彼此错位）及 1 项既有 P3 风格项；上述 3 项文档问题已在本轮同一发布收尾的文档清理中关闭（见文末注记），均不阻塞发布；另有若干 P4 维护项。

| 验收维度 | 结论 | 依据 |
|---|---|---|
| README 页数 | 通过 | `README.md:7/15` 均为 679，与 PDF 一致 |
| 7 处 `Section`/`Listing` 引用 | 通过 | 源码与 PDF 均无残留英文结构引用；p129/p191/p317/p327/p336/p337 已显示“第 X 节”“代码清单 16.13/16.14” |
| 目录编号间距 | 通过 | `book.tex:246–247` 加宽编号盒；p9 的 `11.10–11.12`、p25 的 `29.10–29.32`/`30.10–30.23` 与标题之间已有空隙 |
| `CLAUDE.md` 事实准确性 | 通过（文档清理后） | 字体回退、overfull 位置、CI/build 说明已修正；原 `CLAUDE.md:98` 的勘误文档指向已在本次清理中改为 `qa/source-errata.md` |
| `qa/source-errata.md` 事实准确性 | 通过（文档清理后） | 28.5 页码为 p568；原第七轮（现第八轮）记录中的过度声明已删除；两份文档轮次编号已按 `qa/source-errata.md` 的 QA 轮次对照表统一 |
| `build.py` BibTeX 门禁 | 通过 | 隔离测试：`There was 1 error` 触发退出；仅 warning 通过；缺 `book.blg` 退出 |
| `build.py` 日志保留/清理 | 通过 | 普通构建保留 `book.log`/`book.blg` 与 PDF，清理 `.aux/.toc/.out/.bbl` 等；`--keep` 保留全部；`--clean` 清空中间文件与 PDF |
| PDF 内容、目录、引用 | 通过 | 679 页；0 undefined / 0 multiply / 0 Missing character；目录页号与书签一致；图表 76/114/82、参考文献 460 条不变 |
| GitHub Actions | 通过 | run #2，push `27f0588`，success，3m20s；build 3m17s，release 0s（非标签）；产物 8.62 MB |
| 新增回归 | 无 | overfull 仍为既有 2 处；underfull 70 条、0 vbox；字体 54 个全部嵌入 |

---

## 一、README、结构引用与目录间距

### 1. README 页数（通过）

- `README.md:7` 的 Pages badge 已由 680 改为 679。
- `README.md:15` 正文“全书 31 章、6 个板块、679 页”已同步。
- 当前 PDF 为 679 页，三者一致。

### 2. 7 处结构引用（通过）

源码修改与 PDF 复核一致：

| PDF 页 | 源码 | 当前文本 |
|---|---|---|
| p129 | `contents/part1.tex:5303` | `（参见第 1.12.11 节）` |
| p191 | `contents/part2.tex:3170` | `它在第 6.9.8 节与其他 DPO 扩展…` |
| p317 | `contents/part5.tex:266` | `（参见第 16.4 节）` |
| p327 | `contents/part5.tex:999` | `智能体 RAG（第 16.7 节）…` |
| p336 | `contents/part5.tex:1655` | `（第 16.7 节）` 与 `代码清单 16.13` |
| p337 | `contents/part5.tex:1718` | `代码清单 16.14` |

- 对当前 PDF 全文扫描，`Section`、`Listing`、`Figure`、`Table`、`Appendix`、`Bibliography`、`Contents` 作为独立英文结构词的出现次数均为 **0**。
- 构建日志 0 undefined citation/reference；被引用的章节/清单编号均能解析。

### 3. 目录编号间距（通过）

- `book.tex:246–247` 将 `\l@section` / `\l@subsection` 的编号盒加宽为 3.0em / 4.2em。
- 渲染复核：
  - p9：`11.10 网络拓扑与通信模式`、`11.11 训练吞吐与模型 FLOPs 利用率`、`11.12 成本分析与云端部署` 均已有间隔；`11.10.1` 等子节编号也不再与标题粘连。
  - p25：`29.10 系统架构扩展题` 至 `29.32 图工程问题`、`30.10 智能体通信协议` 至 `30.23 关键智能体基准` 均已正常分隔。
- 目录仍为 p3–p26 共 24 页；抽查页号与书签目的地一致：11.10→228、11.11→229、11.12→230、29.10→603、29.32→630、28.5→568、附录 A→674。
- 加宽编号盒未新增 overfull；日志仍只有既有的 2 处 overfull。

---

## 二、`CLAUDE.md` 与 `qa/source-errata.md` 事实准确性

### 1. 已修正项（通过）

- `CLAUDE.md:47`：字体回退已改为“2 处 `TU/lmtt/bx/n → b/n` 属已知基线”；overfull 位置已改为“0.111 pt 在缩略语表 KTO 行、0.879 pt 在 `part5.tex` 窄表格单元”。两者与当前 `book.log` 一致。
- `CLAUDE.md:51`：CI 描述已补充 `TL2025-historic`、`make`、字体校验、日志门禁、分支与 BibTeX 失败策略，与实际工作流一致。
- `CLAUDE.md:34/97`：`book.log`/`book.blg` 保留策略与 `build.py` 实现一致。
- `qa/source-errata.md:66`：28.5 标题页码已由 p567 改为 **p568**，与重建的 680 页父版一致。

### 2. 未修正项（P3，已在文档清理中关闭）

- **`CLAUDE.md:98` 原写**：`Several source-inherited mathematical/technical errors are documented in qa/independent-review.md (Section 4).`
  - 实际情况：上游勘误记录在 **`qa/source-errata.md`**；本报告（以及第七轮报告）的第四节都不是勘误清单。本次清理已把该指向改为 `qa/source-errata.md`。
- **`qa/source-errata.md:78` 原声称**：原第七轮（现第八轮）“修正 `CLAUDE.md` 的字体回退、overfull 位置与**勘误文档指向**”。前两项属实，第三项与 `CLAUDE.md:98` 的实际内容不符，属记录过度声明。本次清理已删除该表述，并在第八轮记录中单独说明实际修复。

### 3. 轮次编号（已统一）

- 原问题：`qa/source-errata.md` 称 `f33ae2e` 为“第六轮”、`27f0588` 为“第七轮”；`qa/independent-review.md` 称 `f33ae2e` 为“第七轮”、`27f0588` 为“第八轮”，两份文档相差一轮。
- 处理：`qa/source-errata.md` 新增“QA 轮次对照”表，按提交/日期统一：第五轮 `377598d`、第六轮 `97f9430`、第七轮 `f33ae2e`、第八轮 `27f0588`；该文件对应节标题已改为“第七轮：排版与构建优化（f33ae2e）”和“第八轮：发布前收尾（27f0588）”。本报告标题同步标注“第八轮”。

### 4. 入库状态（通过）

- `27f0588` 已将 `CLAUDE.md` 与 `qa/independent-review.md` 纳入版本控制；本次更新前工作区为干净状态。
- `.gitignore` 仍正确忽略两个 PDF、`book.log`、`book.blg` 与中间文件；构建产物未被误纳入 Git。

---

## 三、`build.py` 行为验证

### 1. BibTeX 失败门禁（通过）

- `build.py:59–67` 新增 `check_bibtex_log()`：读取 `book.blg`，匹配 `There was/were N error`（N≥1）即打印日志并退出；`:87` 在 `bibtex` 之后、后续三次 XeLaTeX 之前调用。
- 隔离测试结果（临时目录，不触碰仓库）：
  - `There was 1 error in book.aux` → `SystemExit: BibTeX reported 1 error(s); see book.blg`。
  - `There were 2 warnings` → 正常通过。
  - 缺少 `book.blg` → `SystemExit: BibTeX did not produce book.blg`。
- `subprocess.run(..., check=True)` 仍保证 BibTeX 非零退出时构建失败；因此“非零退出”和“`.blg` 错误摘要”两条路径均是硬失败。

### 2. 日志保留与清理（通过）

- `build.py:95–100` 在普通构建结束时跳过 `AUDIT_LOGS = {book.log, book.blg}`，其余 `INTERMEDIATES` 删除。
- 隔离测试结果：
  - 普通构建后保留：`book.log`、`book.blg`、`book.pdf`、`agentic-ai-guide-zh.pdf`；`.aux/.toc/.out/.bbl/.fls` 均删除。
  - `--keep`：保留全部中间文件（含 `.aux/.toc`）。
  - `--clean`：删除中间文件、日志与两个 PDF。
- 当前仓库也符合该行为：`book.log`、`book.blg` 存在；`book.aux`、`book.toc`、`book.out`、`book.bbl` 均不存在；两个 PDF 存在且字节一致。这与 10:07 的构建使用普通 `build.py` 路径的行为一致。
- 说明：`build.py` 的门禁只覆盖 BibTeX；undefined reference / Missing character 的审计仍由人工 `grep book.log` 或 CI 完成。`CLAUDE.md` 未声称本地构建会自动做这一步，因此不算缺陷，仅列为 P4 可选增强。

---

## 四、PDF、目录、引用与日志

- PDF：679 页，A4；`book.pdf` 与 `agentic-ai-guide-zh.pdf` 字节一致（MD5 `06381aca…`）；标题/作者元数据正确；54 个字体全部嵌入；中文可正常提取，全文无 U+FFFD 替换字符；1 个数学扩展字体无 ToUnicode（既有，非 CJK 问题）。
- 日志：
  - 0 undefined citation/reference、0 multiply defined、0 Missing character、0 Rerun。
  - Overfull 仍为 2 处，尺寸与上一版一致：`0.111pt`（`book.tex:1250–1251`，缩略语表 KTO 行）与 `0.87877pt`（`contents/part5.tex:6896`，窄表格单元）。
  - `Underfull \hbox` 70 条、`Underfull \vbox` 0 条，与上一版相同；`TU/lmtt/bx/n → b/n` 字体回退 2 处，亦为既有基线。
  - `Text page 217 contains only floats` 1 条，对应图 11.5/11.6 满页，属既有现象。
- 目录与书签：
  - 书签 1144 条，总数与上一版一致；命名目标 11781 个；抽查书签页号与目录页号一致（见第一节）。
  - 目录编号盒加宽后未见标题溢出、点线错位或目录页数变化。
- 图表与参考文献：
  - 图 76、表 114、代码清单 82，编号集合与上一版完全一致，无重复/缺号。
  - 参考文献 [1]–[460] 连续，无缺号、无重复。
- 结论：本轮文本/目录改动未引入新的内容或排版回归。

---

## 五、GitHub Actions run `40052969937`

通过运行页（`https://github.com/vp113/agentic-ai-guide-zh-latest/actions/runs/40052969937`）核实：

- Workflow `Build Book`，run #2，event `push`，branch `update-latest-zh`，head SHA `27f0588`。
- 状态：**Success**；总时长 3m 20s，build job 3m 17s；release job 0s（非标签触发，按预期跳过）。
- 产物：`agentic-ai-guide-zh-pdf`，8.62 MB，SHA-256 `9e6b4fb67a2ff81ccb50e1150ac733401347d5f5a397627d246ecb67a5a4f6a3`。
- 告警：1 warning（`actions/checkout@v4`、`actions/upload-artifact@v4` 仍以 Node.js 20 为目标）+ 1 notice（`ubuntu-latest` 迁移 Ubuntu 26），与上一轮相同，非阻塞。
- 限制：运行页要求登录才能查看 step 日志；build job success 说明字体校验与日志门禁未失败；本地同提交构建（679 页、0 undefined）可独立佐证。
- CI 产物 8.62 MB 与本地 9.93 MB 的差异应主要来自 Linux Noto CJK 与 Windows Noto Serif SC 的字体度量/子集差异，不是内容差异。

---

## 六、剩余问题

| 编号 | 级别 | 问题 | 影响 | 建议 |
|---|---|---|---|---|
| 1 | P3（已关闭） | `CLAUDE.md:98` 原把上游勘误指向 `qa/independent-review.md`（Section 4） | 后续维护者会找错文档 | 已改为 `qa/source-errata.md` |
| 2 | P3（已关闭） | `qa/source-errata.md:78` 原声称已修正“勘误文档指向”，与实际不符 | 审计记录过度声明 | 已删除该表述，并在第八轮记录中说明实际修复 |
| 3 | P3（已关闭） | `qa/source-errata.md` 与 `qa/independent-review.md` 的轮次编号原相差一轮 | 历史记录易混淆 | 已按提交/日期统一，见 `qa/source-errata.md` 的 QA 轮次对照表 |
| 4 | P3（既有风格） | 目录章条目与书签仍为 `1 …`，未带 `第 N 章`；附录目录为 `A 数学基础` | 与章页/部分页标签不完全统一 | 如需完全统一再改 `\@chapter` 的 TOC/书签 |
| 5 | P4 | CI 注释写 `main/development`，实际分支为 `main/update-latest-zh` | 注释误导 | 同步注释 |
| 6 | P4 | CI Node.js 20 告警、`ubuntu-latest` 迁移 notice | 未来兼容性 | 后续升级 action/runner |
| 7 | P4 | `[H]` 表格不可跨页，后续增行可能溢出 | 维护风险 | 修改 p110 附近内容后复查 |
| 8 | P4 | 多个小节前的显式 `\newpage` 造成页底大片留白（如 p629 约 80%） | 观感与页数；既有设计 | 如需紧凑排版可评估改为 `\Needspace` |
| 9 | P4 | `build.py` 不自动审计 undefined/Missing character | 本地构建需人工 `grep` | 可选：与 CI 日志门禁对齐 |

---

## 七、发布建议

1. **PDF 可以发布**：本轮 PDF、README、结构引用、目录间距与 `build.py` 的修复均已生效；679 页内容、目录、引用、字体与日志无新增回归；CI 构建成功。文档侧 3 项 P3 已在本轮文档清理中关闭。
2. **发布前文档清理已完成**：`CLAUDE.md:98` 的勘误文档指向、`qa/source-errata.md` 的对应过度声明，以及两份 QA 文档的轮次编号均已修正；详见文末注记。
3. **无需重复**：全书 31 章结构、12 项源文勘误、前几轮已通过的翻译/术语/版面检查，本轮不再重复。

---

## 八、文档清理注记（同一发布收尾）

- `CLAUDE.md` 的上游勘误指向已改为 `qa/source-errata.md`。
- `qa/source-errata.md` 删除了原第七轮（现第八轮）记录中“已修正勘误文档指向”的过度声明；实际修正记录在本节对应的第八轮条目中。
- 两份文档的轮次编号按 `qa/source-errata.md` 的“QA 轮次对照”统一：第五轮 `377598d`、第六轮 `97f9430`、第七轮 `f33ae2e`、第八轮 `27f0588`；历史记录保留，未改写既有验收结论。

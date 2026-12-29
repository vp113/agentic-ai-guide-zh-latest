# 智能体 AI 漫游指南：从基础到系统（中文修订版）

> _The Hitchhiker's Guide to Agentic AI: From Foundations to Systems_ — 中文修订版

[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-blue.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![LaTeX](https://img.shields.io/badge/LaTeX-XeLaTeX-green.svg)](https://www.latex-project.org/)
[![Pages](https://img.shields.io/badge/Pages-779-orange.svg)](#)
[![English source](https://img.shields.io/badge/English%20source-v1.5-blueviolet.svg)](https://arxiv.org/abs/2606.24937)
[![Language](https://img.shields.io/badge/Language-中文-red.svg)](#)

本项目是 Haggai Roitman 所著《The Hitchhiker's Guide to Agentic AI: From Foundations to Systems》的**非官方中文修订版**。它基于 Jiancong Zhu（[@Chasing1020](https://github.com/Chasing1020)）的原中文译本，由 Rhys Lin（[@vp113](https://github.com/vp113)）对照英文原书增量修订并独立维护；不代表原作者或原译者对本修订版的认可或背书。

- **原著**：Haggai Roitman，*The Hitchhiker's Guide to Agentic AI: From Foundations to Systems*
- **原中文翻译**：Jiancong Zhu（@Chasing1020），[原中文项目](https://github.com/Chasing1020/agentic-ai-guide-zh)
- **修订与维护**：Rhys Lin（@vp113），[本项目仓库](https://github.com/vp113/agentic-ai-guide-zh-latest)

本修订版对应英文 **Version 1.5**（arXiv [`2606.24937v4`](https://arxiv.org/abs/2606.24937)，2026-12-07），全书 **35 个编号章、6 个板块、779 页**，并附数学基础附录。相比 v1.4 中文修订版，本版新增／重组第 9、14、20、31 章，测验扩充至 **138 题**，并更新其余章节、速查表、结论与附录。最新成品见 [Releases](https://github.com/vp113/agentic-ai-guide-zh-latest/releases/latest)。

> **质量与 AI 辅助**：翻译、修订和验收使用 AI 辅助，并经过逐章差异核对、完整构建、自动检查与独立只读复验；**未对全书逐字人工校对**，仍可能存在错误。第一轮新增的四章、若干新小节以及 Q118–Q137 和结论新增内容主要以纯中文加入，未逐行保留英文 `%` 来源对照；继承的双语段落保留英文注释，这属于形式差异，不是漏译。验证明细、已知限制与上游待核项见 [验收总览](qa/independent-review.md)、[独立复验报告](qa/v1.5-pre-release-independent-recheck.md) 与 [同步记录](qa/v1.5-sync-report.md)。PDF 第 29 页的免责声明与署名已明确区分原作、原中文译本与本独立修订版，列出原作者、原译者与修订维护者三方，并同步更新文档元数据中的修订者署名；最新版见 Releases。

---

## 📚 全书结构

### **Part I — Foundations｜基础（第 1–3 章）**

从 Transformer 内部如何处理一段文本，到让训练成为可能的 GPU 硬件与分布式系统，再到强化学习的第一原理。读完后能回答：“一段 Prompt 输入到 LLM 之后到底发生了什么？为什么训练一个 70B 模型至少需要多卡节点？为什么 RL 在文本生成里也成立？”

### **Part II — RL Methods for LLMs｜面向 LLM 的 RL 方法（第 4–14 章）**

本书占比较大的部分，也是训练与对齐的核心。覆盖 PPO、DPO、GRPO 及其变体（KTO、IPO、ORPO、SimPO、DAPO、GSPO 等），以及校准决策的 System One 模型、合成数据与自动化课程、奖励模型训练、SFT、大规模 RLHF 系统架构和智能体的轨迹级 RL。每个算法都配有数学推导、直觉解释和可在 [TRL](https://github.com/huggingface/trl) 中运行的代码模板。

### **Part III — Reasoning｜推理（第 15 章）**

重点不是单个算法，而是 RL 如何让思维链、自我验证、回溯这些推理行为涌现，以及测试时算力扩展如何改变“模型规模 → 能力”的关系，涉及 DeepSeek-R1、o1/o3、QwQ、PRM、MCTS 等。

### **Part IV — Evaluation｜评估（第 16 章）**

从 BLEU/perplexity 等传统指标，走到 LLM-as-Judge、多维偏好、ELO 排名、智能体 benchmark 与污染检测等现代评估体系。

### **Part V — Agentic AI｜智能体 AI（第 17–32 章）**

从一个训练好的模型出发，逐层加上 **知识层（RAG）→ 记忆层 → 运行时层（编排与 Harness）→ 循环与图工程 → 协作层（MCP、A2A、多智能体）→ 人机交互层（Agentic UI）**，并延伸到企业语义、持久化运行时与生产级 AgentOps。也涵盖 LangGraph、CrewAI、AutoGen/AG2、OpenAI Agents SDK、Pydantic AI 等主流框架。

### **Part VI — Assessment & Reference｜自测与参考（第 33–35 章）**

**138 道**测验题覆盖前面的主要主题，每题均附详细解答；快速参考章汇集关键公式、API 与失败模式诊断；最后一章总结全书并展望未来方向、监管环境与研究挑战。

### **Appendix A — Mathematical Background｜数学基础（附录 A）**

自包含的数学参考，覆盖线性代数、微积分与自动微分、概率与统计、信息论，并在正文中提供交叉引用。

---

## 🚀 构建

需要 **XeLaTeX** 与 **BibTeX**（MiKTeX 或 TeX Live）。中文字体会由 `book.tex` 自动选择 Noto、宋体／苹方或 Windows 系统字体，无需手动修改。

```powershell
# Windows
python build.py
```

```bash
# macOS / Linux
make dist          # 或 python3 build.py
```

构建后生成 `book.pdf` 与面向读者的 `agentic-ai-guide-zh.pdf`；`python build.py --clean` 可清理中间文件和 PDF。详细构建与验收约定见 [CLAUDE.md](CLAUDE.md)。

---

## 🌐 翻译策略

- **保留英文**：通用学术术语（Transformer、Token、Attention、Agent、Policy、Reward、Embedding、Prompt 等）、人名、机构名、模型名、数据集名与协议名（MCP、A2A）等。
- **首次出现给全称**：不常见缩写以「中文（English Full Name, ABBR）」形式给出，例如监督微调（Supervised Fine-Tuning, SFT）、组相对策略优化（Group Relative Policy Optimization, GRPO）。
- **不常见中文译名保留原文**：如灾难性遗忘（Catastrophic Forgetting）、对齐税（Alignment Tax）、序列打包（Sequence Packing）。
- **代码与源码结构不译**：代码本体、引用键、标签、数学环境与图形代码保留原样；代码内的说明性注释译为中文。术语与增量的详细约定见 [术语表](qa/terminology.md)。

---

## 🤝 反馈与贡献

- 翻译错误、修订版问题或术语不一致，请提交 [GitHub Issue](https://github.com/vp113/agentic-ai-guide-zh-latest/issues)；欢迎 Pull Request，并尽量注明章节、段落与原文位置。
- 本修订版由 @vp113 独立维护，请勿联系原作者或原译者；书内保留的历史联系方式不用于本修订版支持。
- 原作如有更新，欢迎参与增量同步与审阅。

---

## 📜 版权与许可

本修订版是 Haggai Roitman 原作的衍生作品，依据 **[Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/)** 发布。你可以出于任何目的（包括商业用途）复制、分享和改编本材料，但须遵守以下条件：

- **署名**：保留原作者 **Haggai Roitman**、原中文译者 **Jiancong Zhu（@Chasing1020）** 与修订维护者 **Rhys Lin（@vp113）** 的署名；提供许可证链接，并说明是否及如何修改。
- **注明修改**：本修订版相对原中文译本进行了内容增删、重新译校、技术勘误、术语统一与排版本变更；修改历史见 Git 提交记录。
- **相同方式共享**：如再分发或基于本材料创作衍生作品，必须以相同许可证发布，不得附加额外法律或技术限制。
- **无额外背书**：原作者与原译者未官方审定或背书本修订版；修订错误由维护者负责，不应归责于原作者或原译者。

原作著作权归 **Haggai Roitman** 所有；原中文翻译著作权归 **Jiancong Zhu** 所有；修订内容由 **Rhys Lin** 维护。完整法律文本见 [LICENSE](LICENSE)。

---

## 🙏 致谢

- **Haggai Roitman**：以 CC BY-SA 4.0 开放这本指南。
- **Jiancong Zhu（@Chasing1020）**：完成原中文翻译并开放修订基础。
- 原书引用的全部论文作者与开源社区，以及所有反馈和改进本修订版的读者。

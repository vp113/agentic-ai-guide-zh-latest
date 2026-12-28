# 智能体 AI 漫游指南：从基础到系统（中文修订版）

> _The Hitchhiker's Guide to Agentic AI: From Foundations to Systems_ — 中文修订版

[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-blue.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![LaTeX](https://img.shields.io/badge/LaTeX-XeLaTeX-green.svg)](https://www.latex-project.org/)
[![Pages](https://img.shields.io/badge/Pages-779-orange.svg)](#)
[![Version](https://img.shields.io/badge/English%20source-v1.5-blueviolet.svg)](#)
[![Language](https://img.shields.io/badge/Language-中文-red.svg)](#)

## 版本与署名

- **原著 / Original author**：Haggai Roitman，*The Hitchhiker's Guide to Agentic AI: From Foundations to Systems*
- **原中文翻译 / Original Chinese translation**：Jiancong Zhu（[@Chasing1020](https://github.com/Chasing1020)）
- **修订与维护 / Revision and maintenance**：Rhys Lin（[@vp113](https://github.com/vp113)）
- **项目仓库**：[vp113/agentic-ai-guide-zh-vp113](https://github.com/vp113/agentic-ai-guide-zh-vp113)
- **原中文项目**：[Chasing1020/agentic-ai-guide-zh](https://github.com/Chasing1020/agentic-ai-guide-zh)

本项目是 Rhys Lin（@vp113）基于原中文译本独立维护的**中文修订版**，不是官方版本，也不代表原作者 Haggai Roitman 或原译者 Jiancong Zhu 对本修订版的认可。原作者的著作权、原译者的署名与 CC BY-SA 4.0 许可继续保留。

本修订版依据 **CC BY-SA 4.0** 发布。

### 质量与 AI 辅助

本项目在翻译、勘误与开发过程中使用 AI 辅助。质量通过逐章对照英文 v1.5 源文、自动检查（构建日志、引用、字体与 PDF 抽取）以及重点页面复核控制；**未对全书 779 页逐字人工独立校对**，仍可能存在错误，欢迎通过 Issues 反馈。

> **本次修订对应英文原书 Version 1.5**，即 arXiv [`2606.24937v4`](https://arxiv.org/abs/2606.24937)（2026-12-07）。中文文本在原 v1.4 中文修订版基础上增量同步至 v1.5，并继续沿用原有术语、勘误与结构标签约定；原作者、原译者成果与署名完整保留。

> **v1.5 同步状态（2026-12-28，独立复验后定稿）**：计划内的逐章增量对齐已经完成。本次修订以 v1.4 中文修订稿为基础，对照英文 **Version 1.5** 的增删改补正正文、公式、表格、代码、引用与书目，保留仍然有效的中文勘误、术语与署名；新增／重组的第 9、14、20、31 章均已整章译入，测验扩充到 **138 题**，最终 PDF 为 **779 页**。同步经过逐章差异核对、静态检查、完整构建与重点页面复核，随后由一个全新只读 AI 会话进行发布前独立复验：逐题对照 v4 核对 Q118–Q137、逐段核对结论新增内容、全文核对四个新章，并抽读高风险旧章、独立复核成品。复验确认的本地问题均已处置：第 9 章预填前缀中多余的撇号已删除；两条被 v1.5 上游改写取代的旧勘误注已退役，勘误记录同步更正；双语来源注释的范围披露已改准确。复验总体判定为可发布，未发现阻塞性新增正文缺失、测验答案错误或构建失败；其报告与一项 ROFT 上游待核观察见 [`qa/v1.5-pre-release-independent-recheck.md`](qa/v1.5-pre-release-independent-recheck.md)，最终处置与重建产物见 [`qa/independent-review.md`](qa/independent-review.md) 顶部。**双语注释范围说明**：第一轮 v1.5 新增内容主要以纯中文加入，未逐行保留英文 `%` 来源对照；范围包括四个新增／重组章、若干既有章的新增小节，以及完全为纯中文的 Q118–Q137 与结论新增开放挑战／延伸阅读。继承的双语段落继续保留英文注释；这是已核验内容的编辑形式差异，不是漏译。

全书 35 章、6 个板块、779 页，并附数学基础附录，系统覆盖了从 Transformer 内部机制、GPU 训练系统、强化学习、对齐方法、推理模型，到智能体编排、图工程、多智能体协作、生产级 AgentOps 与 Agentic UI 的完整技术栈。v1.5 把校准决策训练重组为独立的第 9 章「System One 模型：决策智能」，新增第 14 章「合成数据引擎与自动化课程」、第 20 章「上下文工程与企业语义」和第 31 章「持久化 Agent 运行时与生产级 AgentOps」，并在架构、偏好优化、智能体训练、推理、记忆、Harness、循环工程、环境、MCP、多智能体、框架与评估等章节补充了多项新进展；测验题由 118 道扩充到 **138 道**。中文修订版面向希望快速建立"从底层硬件 → 训练算法 → 智能体系统"完整图景的中文读者。

---

## 📚 全书结构

### **Part I — Foundations｜基础（第 1--3 章）**

构建后续所有章节所依赖的底层知识，从 Transformer 内部如何处理一段文本，到让训练成为可能的 GPU 硬件与分布式系统，再到强化学习的第一原理。读完后能回答："一段 Prompt 输入到 LLM 之后到底发生了什么？为什么训练一个 70B 模型至少要一个 8 卡节点？为什么 RL 在文本生成里也成立？"

### **Part II — RL Methods for LLMs｜面向 LLM 的 RL 方法（第 4--14 章）**

本书占比较大的部分，也是训练与对齐的核心。覆盖 PPO、DPO、GRPO 及其各种变体（KTO、IPO、ORPO、SimPO、DAPO、GSPO 等），以及 reward 模型训练、SFT 最佳实践、大规模 RLHF 系统架构与智能体的轨迹级 RL。每个算法都配有数学推导、直觉解释和可直接在 [TRL](https://github.com/huggingface/trl) 中跑起来的代码模板。v1.5 新增的第 9 章从认知科学中的 System 1/System 2 出发，系统讲解校准问题、RLCR、Jev/RLCD、CLM、LLM-as-Jev 与决策模型重排；新增的第 14 章讨论面向智能体 RL 的合成数据引擎、程序化验证器、难度课程、自博弈与坍缩防护。

### **Part III — Reasoning｜推理（第 15 章）**

模型能力的最前沿——教 LLM "想清楚再回答"。重点不是单点算法，而是 RL 如何让思维链、自我验证、回溯这些"推理行为"自发涌现，以及测试时算力扩展（Test-Time Scaling）如何重写"模型规模 → 能力"的旧公式（DeepSeek-R1、o1/o3、QwQ、PRM、MCTS）。

### **Part IV — Evaluation｜评估（第 16 章）**

回答"上面这些东西到底有没有真的变好"。把 LLM 评估从 BLEU/perplexity 这种古典指标，推到 LLM-as-Judge、多维偏好、ELO 排名、智能体 benchmark 与污染检测这套现代体系。

### **Part V — Agentic AI｜智能体 AI（第 17--32 章）**

篇幅最大的部分，从一个训练好的模型出发，逐层加上 **知识层（RAG）→ 记忆层 → 运行时层（编排/Harness）→ 循环与图工程 → 协作层（MCP/A2A/多智能体）→ 人机交互层（Agentic UI）**，最终走到一个可被部署的自主系统。每章基本可以独立阅读，也涵盖了主流开发框架（LangGraph、CrewAI、AutoGen/AG2、OpenAI Agents SDK、Pydantic AI、NVIDIA OO Agents）的对比。v1.5 在第 19 章记忆与第 21 章 Harness 之间新增第 20 章「上下文工程与企业语义」，讨论受治理的指标、语义层、本体与知识图谱、共享世界模型及定义治理；在框架章与 Agentic UI 之间新增第 31 章「持久化 Agent 运行时与生产级 AgentOps」，覆盖持久化执行、重放、幂等副作用、混沌工程、发布工程、FinOps 与 SLO。第 23 章继续系统讲解图工程的类型化状态、条件边、扇出/扇入、子图、检查点与 LangGraph 参考实现。

### **Part VI — Assessment & Reference｜自测与参考（第 33--35 章）**

工具书性质的收尾。**138 道**测验题覆盖了前面所有主题，每题都配有详细解答；快速参考章整合关键公式、API 与失败模式诊断；最后一章展望未来方向与监管环境。建议在通读完前五部分后，把测验题当"考研真题"做一遍——很多概念在解答中才会被串起来。

### **Appendix A — Mathematical Background｜数学基础（附录 A）**

自包含的数学参考，覆盖线性代数、微积分与自动微分、概率与统计、信息论四个领域，并在全书中提供交叉引用。适合在阅读公式密集章节时随手查阅。

---

## 🚀 构建 PDF

需要 **XeLaTeX** 与 **BibTeX**（MiKTeX 或 TeX Live）。中文字体由 `book.tex` 自动选择，按以下顺序回退：

1. `Noto Serif CJK SC` / `Noto Sans CJK SC`（Linux、CI、部分 Windows/macOS）
2. `Noto Serif SC` / `Noto Sans SC`（Windows 常见）
3. 原项目使用的 `Songti SC` / `PingFang SC`（macOS）
4. `SimSun` / `Microsoft YaHei`（Windows 系统字体）

因此无需手动改字体；GitHub Actions 也直接使用同一份源码。

### Windows（PowerShell / CMD）

```powershell
python build.py
```

### macOS / Linux

```bash
make dist        # 等价于 xelatex -> bibtex -> xelatex ×3，并复制为可读文件名
# 或者：
python3 build.py
```

构建完成后得到：

- `book.pdf` —— 内部构建产物
- `agentic-ai-guide-zh.pdf` —— 面向读者的最终 PDF

清理中间文件：

```bash
python build.py --clean   # Windows / macOS / Linux
make distclean            # 有 make 的环境
```

> 首次使用 MiKTeX 时，若缺少宏包，请在 MiKTeX Console 中允许自动安装，或手动安装 `texlive-lang-chinese` 等对应包。仓库不会提交任何编译缓存或 PDF 构建产物。

---

## 🌐 翻译策略

- **保留英文**：通用学术术语（Transformer、Token、Attention、Agent、Policy、Reward、Embedding、Prompt 等）、人名（如 Haggai Roitman、Geoffrey Hinton）、机构名（OpenAI、Anthropic、DeepMind、IBM、Google）、模型名（GPT-4、Llama-3、DeepSeek-R1、Qwen、Claude、Mistral）、数据集名（ImageNet、MMLU、HumanEval、MATH、GAIA）、协议名（MCP、A2A）。
- **首次出现给全称**：不常见英文缩写以 `中文（English Full Name, ABBR）` 形式出现，例如：监督微调（Supervised Fine-Tuning, SFT）、组相对策略优化（Group Relative Policy Optimization, GRPO）、可验证奖励的强化学习（Reinforcement Learning from Verifiable Rewards, RLVR）。
- **不常见中文译名保留原文**：例如 灾难性遗忘（Catastrophic Forgetting）、对齐税（Alignment Tax）、序列打包（Sequence Packing）。
- **代码本体、`\cite{}`/`\ref{}`/数学环境、tikzpicture 不译**；代码内 `#` 开头的注释会翻译为中文。

---

## 🤝 贡献与反馈

- **修订版问题 / 翻译错误 / 表达不当**：请提交 [本仓库 GitHub Issue](https://github.com/vp113/agentic-ai-guide-zh-vp113/issues)。本修订版的反馈与支持仅由 @vp113 维护，请勿联系原作者或原译者。
- **关于书内联系方式**：PDF/LaTeX 前置翻译声明保留原译本的历史署名与联系方式；本修订版不通过该渠道提供支持，请统一使用上述 Issue。
- **改进建议**：欢迎 Pull Request；建议在 PR 描述里指明对应的章节、段落与原文位置。
- **术语统一**：如发现术语在不同章节翻译不一致，可在 Issue 中列出（这是最容易被人工漏掉的一类问题）。
- **新的章节翻译**：原作如有更新，欢迎认领章节并同步。

---

## 📦 自动构建与发布

仓库包含 GitHub Actions 工作流（`.github/workflows/build.yml`）：

- 每次 Pull Request、推送到 `main`／`update-latest-zh`、推送 `v*` 标签或手动触发时，自动编译 PDF 并上传为 workflow artifact（`agentic-ai-guide-zh-pdf`）。
- 推送 `v*` 标签（例如 `v1.4-zh.1`）时，自动创建 GitHub Release 并附上 `agentic-ai-guide-zh.pdf`，读者可直接下载。
- 构建使用 TeX Live 容器 + Noto CJK 字体，与本地 `make dist` 使用同一套源码和构建顺序。

---

## 📜 版权与许可

本中文修订版作为 Haggai Roitman 原作的衍生作品，依据 **[Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/)** 发布。

您可以自由地：

- ✅ **分享**（复制和再分发本材料于任何媒介或格式）
- ✅ **演绎**（修改、转换或基于本材料进行创作），用于任何目的（**包括商业用途**）

唯一前提是：

- **署名**：必须给出**原作者 Haggai Roitman**、**原中文翻译 Jiancong Zhu（@Chasing1020）** 与**修订维护 @vp113** 的署名，提供本许可证的链接，并指明是否做了修改。
- **相同方式共享**（ShareAlike）：如果您再分发或基于本材料创作新作品，必须以**相同的 CC BY-SA 4.0** 许可证发布。

📌 **关于原作权利**：原作《The Hitchhiker's Guide to Agentic AI: From Foundations to Systems》的全部版权归原作者 **Haggai Roitman** 所有；修订内容由 Rhys Lin（@vp113）负责。

完整许可证文本见 [LICENSE](LICENSE)。

---

## 🙏 致谢

- **Haggai Roitman** —— 以 CC BY-SA 4.0 开放了这本极有价值的指南。
- **Jiancong Zhu（@Chasing1020）** —— 原中文翻译。
- 原书所引用的全部论文作者与开源社区 —— 这本指南站立在他们的肩膀上。
- 所有提交 Issue / PR 改进本修订版的读者。

---

<p align="center">
  <i>"预测未来最好的方式，就是把它创造出来。"</i><br>
  — Alan Kay
</p>

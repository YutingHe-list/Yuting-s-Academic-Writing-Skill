# Yuting's Academic Writing Skill

[English](README.md) · **简体中文** · [TPQ 写作框架](#tpq-写作框架) · [快速开始](#快速开始) · [回答形式](#回答形式) · [示例提示](#示例提示)

**科技论文是议论文。** 构思一篇论文时，我先试着用一句话说清全文要论证什么，再问自己哪项实验或理论推导最能检验这一主张。

我把自己在机器学习、计算机视觉和医学影像研究中的论文写作经验整理成了这套 Skill。它以 **TPQ 写作框架** 为核心，帮助作者从研究问题出发，组织全文的论证和实验，支持中英文论文的构思、撰写、修改与审阅。

## TPQ 写作框架

论文的立意可以从任务需求（Task）、既有范式（Paradigm）或科学问题（Question）出发。这个选择决定了引言从哪里写起、方法如何推导、实验需要验证什么。

| 写作范式 | 立意从哪里来 | 论证如何展开 |
| --- | --- | --- |
| **T · 任务需求驱动型** | 在具体场景中，什么困难导致了哪种错误？ | [MGANet](skills/yuting-academic-writing-skill/references/cases-task.md#同一属性有两个层次--mganet) 从肾脏分割中的灰度分布入手。图像内相邻结构对比度低，需要按任务选窗。病例之间灰度分布不同，需要按病例调整多窗信息的融合方式。 |
| **P · 既有范式驱动型** | 既有范式依靠什么条件起作用？哪个环节限制了它？ | [BRBS](skills/yuting-academic-writing-skill/references/cases-paradigm.md#同一范式的三个并列属性--brbs) 追踪图像配准生成的标注如何用于分割训练，分别考察单个样本的真实性、整组样本的多样性和模型对标注误差的鲁棒性。 |
| **Q · 科学问题驱动型** | 哪种关系或机制需要解释？它在什么条件下成立？ | [VCR](skills/yuting-academic-writing-skill/references/cases-question.md#判别性与连续性--vcr) 研究表征如何兼顾判别性与连续性。沿同一结构观察特征能否连续变化，跨越语义边界时检验特征能否区分两侧。 |

### 如何把实验结果写成论据

**提问**

> MGANet 的平均 Dice 从 84.6% 提高到 87.9%。我能把这 3.3 个百分点的提升归因于个体化融合吗？

**回答**

这 3.3 个百分点反映的是完整方案相对原始单窗网络的提升。两组实验同时改变了选窗、窗口数量和融合方式。要讨论融合策略，应选取[消融实验中使用相同四个窗口的两组结果](skills/yuting-academic-writing-skill/references/cases-task.md#同一个结果怎样支持不同的判断)。这时两种融合策略的差距是 0.9 个百分点。

**论文中可以这样写**

> Given the same four input windows, patient-specific fusion achieves a mean Dice score of 87.9% across the four renal structures, compared with 87.0% for simple averaging (Table 2).

## 快速开始

在 Codex 中发送以下安装请求。

```text
$skill-installer 请从 https://github.com/YutingHe-list/Yuting-s-Academic-Writing-Skill/tree/main/skills/yuting-academic-writing-skill 安装这个 Skill。
```

如需只在一个项目中使用，请把整个 [`yuting-academic-writing-skill`](skills/yuting-academic-writing-skill/) 文件夹复制到项目根目录下的 `.agents/skills/` 中。保留文件夹内的 `SKILL.md`、`references/`、`agents/` 和 `assets/`。

安装后，可以附上研究笔记和初步结果，从立意开始讨论。

> $yuting-academic-writing-skill 请判断这项研究最适合围绕什么问题展开。用一句话概括论文的核心主张，指出最能支持它的证据，并检查是否缺少关键对照。先不写正文。

也可以直接阅读[中文指南](skills/yuting-academic-writing-skill/SKILL.md)、[英文指南](skills/yuting-academic-writing-skill/references/tpq-en.md)和[详细案例](skills/yuting-academic-writing-skill/references/)。详细案例以中文为主。其他安装方式见 [Codex 官方说明](https://developers.openai.com/codex/skills/)。

## 回答形式

直接说明当前需要解决的问题，Skill 会选择相应的[工作模式](skills/yuting-academic-writing-skill/SKILL.md#七种工作模式)。你也可以指定输出格式和语言。

| 工作模式 | 主要交付内容 |
| --- | --- |
| 研究讨论 | 核心判断、依据和推荐的研究表述或方案。 |
| 实验设计 | 待验证的主张、关键对照、观测指标和不同结果的含义。 |
| 结果分析 | 关键观察、证据支持的结论和仍待验证的解释。 |
| 论证规划 | 一句话概括主线，按章或段安排论点与论据。 |
| 正文起草 | 交付完整正文。若有重要取舍需要作者判断，在文后简述理由。 |
| 原稿修改 | [纯润色](skills/yuting-academic-writing-skill/references/revision.md#revision-模式的修改原则)只给改稿。科学含义、推理或论证顺序有变化时，在文后简述理由。大范围重组先讨论方案。 |
| 论文审阅 | 整体判断、按影响排列的问题和优先改法。 |

[输出详略](skills/yuting-academic-writing-skill/SKILL.md#三个输出详略层次)默认为**标准**。回答会说明影响论文的关键选择，只有反馈会改变后续工作时才提问。纯语言润色或按已定方案执行时适合**简洁**输出。需要比较方案、展开推导或详细审阅时适合**深入**输出。

## 示例提示

这套 Skill 将 [13 项写作原则](skills/yuting-academic-writing-skill/SKILL.md#十三项写作原则)用于全文和段落的论证，并用 [20 个英文学术语言专题](skills/yuting-academic-writing-skill/SKILL.md#英文学术语言)指导具体表达。附上相应的稿件或材料即可尝试。

**梳理创新点**

> 以下是我的方法和消融实验。请按每项设计回答的问题，判断哪些适合列为独立创新，哪些应当放在同一项创新下。

**检查段落论证**

> 请把引言每段的首句连起来读。读者能否看懂研究问题是怎样引出方法的？如果有推理跳跃，指出第一处并说明需要补什么依据。

**修改英文稿件**

> 请用英文修改这段话，保留科学含义、公式、引用和论断力度。纯语言修改直接给改稿。如果需要调整论证顺序，请在改稿后用中文简要说明原因。

## 许可证

[MIT License](LICENSE) · Copyright © 2026 Yuting He

# Yuting's Academic Writing Skill

*从凝练科学问题，到选择一个准确的动词。*

[English](README.md) · **简体中文** · [快速开始](#快速开始) · [TPQ](#tpq-写作框架) · [示例提示](#示例提示)

**科技论文是议论文。** 动笔前，我先问自己两个问题。全文要证明什么？哪些证据能够支持这一主张？小到一句话里谓语动词的选择，我也会回到这两个问题。

我把自己在机器学习、计算机视觉和医学影像研究中积累的论文写作方法整理成了这套 Skill，支持中英文论文的构思、撰写、修改和审阅。

## 快速开始

在 Codex 对话中发送下面的提示，即可请求安装。

```text
$skill-installer 请从 https://github.com/YutingHe-list/Yuting-s-Academic-Writing-Skill/tree/main/skills/yuting-academic-writing-skill 安装这个 Skill。
```

如需只在一个项目中使用，请把整个 [`yuting-academic-writing-skill`](skills/yuting-academic-writing-skill/) 文件夹复制到项目根目录下的 `.agents/skills/` 中。保留文件夹内的 `SKILL.md`、`references/`、`agents/` 和 `assets/`。

安装后，附上一段论文初稿，试试这个问题。

> $yuting-academic-writing-skill 请概括这段话的核心论点，指出哪句话提供了最有力的证据，再找出仍缺少依据的推论。

也可以直接阅读[中文指南](skills/yuting-academic-writing-skill/SKILL.md)、[英文指南](skills/yuting-academic-writing-skill/references/tpq-en.md)和[详细案例](skills/yuting-academic-writing-skill/references/)。详细案例以中文为主。其他安装方式见 [Codex 官方说明](https://developers.openai.com/codex/skills/)。

## TPQ 写作框架

**TPQ Writing Framework** 是这套 Skill 的核心写作方法论。TPQ 分别取自 **Task**（任务）、**Paradigm**（范式）和 **Question**（问题）。根据论文最需要证明的主张，我会选择从任务需求、既有范式的局限或待解的科学问题出发。这个选择决定了我怎样组织引言、方法、实验和结论。

### 同一项研究，三种写作范式

假设一个血管分割模型先预测掩膜，再对掩膜进行细化。只改动细化步骤后，在同一测试集上，平均 Dice 从 0.82 提高到 0.85。接下来，论文要证明什么？

| 写作范式 | 全文要回答的问题 | 需要什么证据 |
| --- | --- | --- |
| **T · 任务需求驱动型**（Task-Driven） | 最终的分割结果保留了更多细小血管分支吗？ | 按血管直径分组，比较各组中被检出的标注分支比例。 |
| **P · 既有范式驱动型**（Paradigm-Driven） | 原有细化步骤是否删掉了初始掩膜已检出的分支？ | 两种细化方法使用相同的初始掩膜，逐一检查各自保留、删除或找回了哪些分支。 |
| **Q · 科学问题驱动型**（Question-Driven） | 在重叠度相同的条件下，错误位置如何影响血管连通性？ | 固定假阳性和假阴性的体素数，比较漏分体素位于血管边缘和分叉处时的连通性。 |

### 为什么要推敲一个动词

现有结果支持下面的第一句话。第二句话对具体分支的保留情况作出了判断，仅凭平均 Dice 还无法证实这一点。

- With the new refinement step, mean Dice **increases** from 0.82 to 0.85.
- The new refinement step **preserves** more thin vessel branches.

如果要用 *preserves*（保留），我就得让两种方法处理相同的初始掩膜，比较它们在细化后分别保留了哪些细小血管分支。推敲这个动词，也就明确了论文还缺哪一组对照实验。

## 我怎样使用这套 Skill

这套 Skill 包含 13 项写作原则和 20 个英文学术语言专题。我在论文写作的不同阶段会关注不同的问题。

- **确定论文立意。** 提炼科学问题，判断哪些设计分别回答了独立的问题，哪些属于同一项创新。
- **组织段落论证。** 一段一个总论点，首句立论。把引用、例子或实验观察放在它所支持的推理环节。试删末句，若没有损失必要信息或中断推理，就删去。
- **推敲英文表达。** 选择一个能概括核心研究思想的动词。摘要、引言、方法和结论涉及同一操作时，有意识地复用这个动词及其同根词。遮住方法名和 *novel* 等修饰语，只读谓语与宾语，还能看出贡献吗？
- **核对实验证据。** 从结论回查支撑它的实验对照，区分已经观察到的现象和仍待验证的原因解释。

## 示例提示

使用 `$yuting-academic-writing-skill` 并附上研究笔记、稿件或实验结果。讨论和正文可以分别指定语言。

> 我的研究目标是保留细小血管分支。改动细化步骤后，平均 Dice 从 0.82 提高到 0.85。请用 TPQ 写作框架判断论文定位，写出一句现有证据支持的结论，再设计一组检验分支保留情况的对照实验。

> 请对照我的 Introduction 和 Method，逐项检查每个挑战由哪项设计回应，指出缺少动机的设计。先不改写正文。

> 请用英文润色这段话，用中文解释修改理由。保留公式、引用和每项论断的力度，重点说明为什么选择这个谓语动词。

## 许可证

[MIT License](LICENSE) · Copyright © 2026 Yuting He

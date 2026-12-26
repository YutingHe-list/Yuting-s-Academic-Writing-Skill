# Yuting's Academic Writing Skill

**English** · [简体中文](README.zh-CN.md) · [TPQ Writing Framework](#tpq-writing-framework) · [Quick start](#quick-start) · [What to expect](#what-to-expect) · [Example prompts](#example-prompts)

**A scientific paper is an argument.** Before I start a draft, I try to state the paper’s central claim in one sentence. Then I ask which experiment or theoretical result would test it most directly.

I built this skill from my experience writing papers in machine learning, computer vision, and medical imaging. It uses the **TPQ Writing Framework** to help authors develop an argument and design experiments around a research question. It supports planning, drafting, revising, and reviewing papers in English and Chinese.

## TPQ Writing Framework

I start with what a **Task** requires, where an existing **Paradigm** falls short, or which scientific **Question** remains open. That choice shapes how I open the introduction, motivate the method, and decide what the experiments need to establish.

| Approach | Starting point | How the argument develops |
| --- | --- | --- |
| **T · Task-Driven** | What makes a specific task difficult, and what errors result? | [MGANet](skills/yuting-academic-writing-skill/references/cases-task.md#同一属性有两个层次--mganet) addresses low contrast between adjacent renal structures by selecting intensity windows for the task. Because intensity distributions vary across patients, the model adapts how it combines these windows for each scan. |
| **P · Paradigm-Driven** | What makes an existing paradigm work, and where does it break down? | [BRBS](skills/yuting-academic-writing-skill/references/cases-paradigm.md#同一范式的三个并列属性--brbs) traces how image registration generates labels for segmentation training. It examines the realism of each sample, the diversity of the set, and the model’s robustness to labeling errors. |
| **Q · Question-Driven** | What relationship or mechanism needs explaining? Under what conditions does it hold? | [VCR](skills/yuting-academic-writing-skill/references/cases-question.md#判别性与连续性--vcr) asks how to reconcile discriminability and continuity in representation learning. Do features vary smoothly within a structure? Do they distinguish the two sides of a semantic boundary? |

### Turning a result into evidence

**Question**

> Mean Dice rises from 84.6% to 87.9% with MGANet. Can I attribute the gain of 3.3 percentage points to patient-specific fusion?

**Answer**

The full method outperforms the original single-window network by 3.3 percentage points. The comparison changes which windows the model uses, how many it uses, and how it combines them. To assess fusion, use [the two ablation results with the same four windows](skills/yuting-academic-writing-skill/references/cases-task.md#同一个结果怎样支持不同的判断). The gap between the two fusion strategies is 0.9 percentage points.

**Suggested wording**

> Given the same four input windows, patient-specific fusion achieves a mean Dice score of 87.9% across the four renal structures, compared with 87.0% for simple averaging (Table 2).

## Quick start

Send this installation request in Codex.

```text
$skill-installer Install the skill from https://github.com/YutingHe-list/Yuting-s-Academic-Writing-Skill/tree/main/skills/yuting-academic-writing-skill
```

For a project-specific installation, copy the entire [`yuting-academic-writing-skill`](skills/yuting-academic-writing-skill/) folder into `.agents/skills/` at the root of your project. Keep `SKILL.md`, `references/`, `agents/`, and `assets/` together.

To start with the central question, attach your research notes and preliminary results.

> $yuting-academic-writing-skill Which question should organize this paper? State the central claim in one sentence. Identify the strongest evidence for it and any missing comparison that could change the conclusion. Hold off on drafting.

The three paper examples above link to case notes in Chinese. You can read the [English guide](skills/yuting-academic-writing-skill/references/tpq-en.md) and [Chinese guide](skills/yuting-academic-writing-skill/SKILL.md) or [browse the case notes](skills/yuting-academic-writing-skill/references/). See [Codex skill setup](https://developers.openai.com/codex/skills/) for installation options.

## What to expect

Describe what you need. The skill selects one of [seven working modes](skills/yuting-academic-writing-skill/references/tpq-en.md#seven-working-modes). You can also specify the format and language of the response.

| Mode | What you receive |
| --- | --- |
| Research Discussion | A judgment, its basis, and a recommended way to frame the question. |
| Experiment Design | A claim to test, controls, measurements, and what different outcomes would mean. |
| Result Analysis | The key observation, the conclusion it supports, and any gaps in the explanation. |
| Argument Planning | A one-sentence argument and an outline connecting claims to evidence. |
| Drafting | The requested text, with a short note when a substantive choice needs your judgment. |
| Revision | [Language edits](skills/yuting-academic-writing-skill/references/revision.md#revision) return the revised text alone. Changes to meaning, reasoning, or the order of the argument come with a brief explanation. Major restructuring starts with a proposal. |
| Reviewing | An overall judgment, problems ranked by impact, and the first fix to make. |

[Standard](skills/yuting-academic-writing-skill/references/tpq-en.md#three-levels-of-detail) is the default. The answer explains important choices and asks for feedback only when it would change the work. **Concise** suits wording edits and agreed plans. **In-depth** suits a close comparison or a detailed review.

## Example prompts

The [13 writing principles](skills/yuting-academic-writing-skill/references/tpq-en.md#thirteen-principles) guide the argument across sections and within paragraphs. The [20 topics in academic English](skills/yuting-academic-writing-skill/references/tpq-en.md#english-prose) address how to express it. Try these prompts with your own material.

**Identify distinct contributions**

> Here are my method and ablation results. What problem does each design address? Which designs warrant separate contributions, and which belong under the same contribution?

**Check the argument**

> Read just the opening sentence of each paragraph in my Introduction. Can a reader follow the reasoning from the research problem to the proposed method? Point out the first gap, if any, and explain what would fill it.

**Revise a paragraph**

> Revise this paragraph in English. Preserve the scientific meaning, equations, citations, and strength of each claim. For wording edits, return just the revised paragraph. If you need to reorder the reasoning, briefly explain why in Chinese after the revision.

## License

[MIT License](LICENSE) · Copyright © 2026 Yuting He

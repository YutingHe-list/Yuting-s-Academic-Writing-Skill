# Yuting's Academic Writing Skill

*From framing a research question to choosing the right verb.*

**English** · [简体中文](README.zh-CN.md) · [Quick start](#quick-start) · [TPQ](#tpq-writing-framework) · [What to expect](#what-to-expect) · [Example prompts](#example-prompts)

**A scientific paper is an argument.** Before I write about a method, I ask what the paper needs to establish and what evidence would support that claim. I return to the same question when I choose the verb in a single sentence.

I built this skill from my experience writing papers in machine learning, computer vision, and medical imaging. It supports planning, drafting, revising, and reviewing papers in English and Chinese.

## Quick start

To install the skill in Codex, send this prompt in a Codex session.

```text
$skill-installer Install the skill from https://github.com/YutingHe-list/Yuting-s-Academic-Writing-Skill/tree/main/skills/yuting-academic-writing-skill
```

For a project-specific installation, copy the entire [`yuting-academic-writing-skill`](skills/yuting-academic-writing-skill/) folder into `.agents/skills/` at the root of your project. Keep `SKILL.md`, `references/`, `agents/`, and `assets/` together.

Try it with a paragraph from your draft.

> $yuting-academic-writing-skill Identify the central claim of this paragraph. Which sentence provides the strongest evidence for it? Flag any inference that still needs support.

You can also read the [English guide](skills/yuting-academic-writing-skill/references/tpq-en.md) or the [Chinese guide](skills/yuting-academic-writing-skill/SKILL.md) directly. The [detailed case notes](skills/yuting-academic-writing-skill/references/) are primarily in Chinese. See [Codex skill setup](https://developers.openai.com/codex/skills/) for installation options.

## TPQ Writing Framework

The **TPQ Writing Framework** is at the core of my approach. TPQ stands for **Task**, **Paradigm**, and **Question**. I start with what a task requires, where an existing paradigm falls short, or which scientific question remains open. That choice shapes the argument from the introduction through the method and experiments to the conclusion.

### One study, three ways to frame it

Suppose a vessel segmentation model predicts a mask and then refines it. Changing only the refinement step raises mean Dice from 0.82 to 0.85 on the same test set. What should the paper establish next?

| Approach | Central question | Evidence to seek |
| --- | --- | --- |
| **T · Task-Driven** | Does the final mask retain more thin branches? | Compare the fraction of reference branches recovered in each diameter range. |
| **P · Paradigm-Driven** | Does the original refinement step remove branches that the initial mask captured? | Give both refiners identical initial masks. Track which branches each retains, removes, or recovers. |
| **Q · Question-Driven** | At the same overlap, how does the location of an error affect vessel connectivity? | Hold the number of false positives and false negatives fixed. Compare connectivity when missed voxels lie at vessel margins or branch junctions. |

### Why the verb matters

The result supports the first sentence below. The second makes a claim about individual branches that the aggregate score alone cannot establish.

- With the new refinement step, mean Dice **increases** from 0.82 to 0.85.
- The new refinement step **preserves** more thin vessel branches.

To justify *preserves*, I need to give both methods the same initial masks and compare which thin branches each retains. Choosing the verb helps me identify the missing comparison.

## How I use the skill

The skill covers 13 writing principles and 20 topics in English academic prose. I use them at different stages of a manuscript.

- **Frame the paper.** Identify the research question and decide which designs answer distinct questions and which belong to the same innovation.
- **Develop the argument.** State one central claim in each paragraph's opening sentence. Place a citation, example, or experimental observation where it supports a specific inference. Cut the last sentence if removing it leaves the information and reasoning intact.
- **Refine the language.** Choose a verb that captures the core idea. Reuse it or its derivatives in the abstract, introduction, method, and conclusion when they describe the same operation. Hide the method name and words like *novel*. Do the verb and object still identify the contribution?
- **Review the evidence.** Trace each conclusion back to the comparison that supports it. Separate observations from explanations that still need testing.

## What to expect

Describe the result you need in your own words. The skill selects one of [seven working modes](skills/yuting-academic-writing-skill/references/tpq-en.md#seven-working-modes) and adjusts the detail to the decision at hand. You can also specify the format or ask for just the text.

| Mode | What you receive |
| --- | --- |
| Research Discussion | A judgment, its basis, and a recommended way to frame the question. |
| Experiment Design | A claim to test, controls, measurements, and what different outcomes would mean. |
| Result Analysis | The key observation, the conclusion it supports, and any gaps in the explanation. |
| Argument Planning | A one-sentence argument and an outline connecting claims to evidence. |
| Drafting | A complete draft followed by a brief explanation of consequential new choices. |
| Revision | A clean revision with any necessary notes after the text. Major restructuring starts with a proposal. |
| Reviewing | An overall judgment, problems ranked by impact, and the first fix to make. |

[Standard](skills/yuting-academic-writing-skill/references/tpq-en.md#three-levels-of-detail) is the default. The answer explains important choices and asks for feedback only when it would change the work. **Concise** suits wording edits and agreed plans. **In-depth** suits a close comparison or a detailed review.

For example, if I ask what the Dice result supports, I get the observation and its limits. If I ask how to test branch retention, I get a comparison I can run.

## Example prompts

Use `$yuting-academic-writing-skill` with your notes, draft, or results. Specify the language of the feedback and the manuscript separately if they differ.

> My study aims to retain thin vessel branches. Changing the refinement step raises mean Dice from 0.82 to 0.85. Use the TPQ Writing Framework to identify the strongest framing, state one supported claim, and propose a test of branch retention.

> Compare my Introduction and Method. Which design addresses each challenge? Flag any design whose motivation is missing. Do not rewrite the paper yet.

> Revise this paragraph in English and explain the edits in Chinese. Preserve the equations, citations, and strength of each claim. Explain why you chose the main verb.

## License

[MIT License](LICENSE) · Copyright © 2026 Yuting He

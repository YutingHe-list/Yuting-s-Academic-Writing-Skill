# Caption 写作技巧

**只加粗短标题。** 图注和表注都先用简短、具体的词组点出对象或比较内容。短标题单独成项，不计入论述句。紧接着用常规字重写第一个完整句，直接概括本图或本表的论点。不要把完整的长论点句当作加粗标题，也不要让标题后的第一句只重复图名。

写 LaTeX 时仅把短标题置于 `\textbf{...}` 内，论点句写在右花括号后。保留目标模板生成的图表编号与标签。核对原稿时保留原貌，给出改写时再应用这一技巧。

## 各章的首句与详略

| 位置 | 短标题后第一句回答什么 | 按需补充什么 |
| --- | --- | --- |
| [引言配图](figures.md#引言配图的写作技巧) | 什么现象构成挑战，或什么关系带来启发？ | 解释关键反差、成立条件及其与问题的联系。BRBS 图 2 可将同一环节的局限与改进对读。 |
| [方法配图](figures.md#方法配图的写作技巧) | 哪项设计通过什么关键操作实现什么功能？ | 交代输入输出、操作依赖和分支分工。BRBS 图 5 讲清怎样沿变换路径采样即可，完整的 Inspiration 留在引言。 |
| [实验图表](figures.md#实验图表的写作技巧) | 在什么条件下，比较谁得到什么发现？设置表说明分组依据和比较目的。 | 只补复核发现所需的参照、标记、控制条件与统计口径。如 GEMINI 表 2 须区分指标无法计算和设置无法实施。正文再论证发现支持什么判断、原因何在。 |

**以论点组织子图。** 同一判断的证据可合写。MGANet 图 2 先交代 (a) 的低对比度，再合说 (b) 与 (d) 的选窗问题，最后用 (c) 对照合适窗口下的细节。子图编号帮助定位，讲解顺序由论证决定。若图中信息已足够，短标题和一句论点就能完成图注。

## 改写示例

以下示范依据原图改写，不能当作作者原句或新稿结果。

- 引言，MGANet 图 2。**Window selection in renal CTA.** Windowing over the narrow intensity range of renal structures reveals details that are hard to see in the original CTA image (a). Windows outside this range obscure these structures (b, d), whereas a window covering it preserves fine detail (c).
- 方法，BRBS 图 5。**Sampling along transformation paths.** S3P generates new combinations of anatomy and appearance by sampling spatial and style transformations separately.
- 实验，VCR 图 11。**Distribution of dense features.** In the PCA projections, COVER shows smoother spatial transitions and tighter same-class clusters than the other methods. Colors indicate image position in (a) and class in (b).

**检查。** 遮住短标题，首个完整句能否独立表达判断？遮住论文正文，仅凭图表和 Caption 能否看懂关键关系并找到判断依据？再核对分图字母、颜色、比较基准和正文中的说法。

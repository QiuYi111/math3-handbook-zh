---
title: 补充阅读
---

## 历史

很久以来，随机变量被看作是一个其取值依赖于偶然性的量，它通过分布来描述：一个值与概率的表格，或一个密度曲线。人们从未追问这个量在哪个集合上是函数。1933年，安德雷·柯尔莫哥洛夫将其定义为样本空间上的函数，其中每个集合$\{X < x\}$都表示一个事件@kolmogorov1933。仅凭这一条件，此前关于表格和密度的所有实践便成为测度论的一部分。柯尔莫哥洛夫将分布函数写作严格不等式的形式$F(x) = \mathbb{P}(X < x)$，因此他的$F$从左连续；@pit:rv-less-or-equal由此而来。

@fig:rv-cantor的函数来源于点集的研究。乔治·康托尔于1884年描述了中三分之一集，作为完美集且在任何区间内都不稠密的一个例子，同时给出了一个在每个被移除的区间上恒定的连续函数@cantor1884。亨利·勒贝格在1904年的积分讲座@lebesgue1904中使用了这类函数，以说明连续递增函数不必是其导数的积分。用本章的语言来说，连续分布函数未必具有密度。

威廉·费勒的第一卷在1968年第三版中特意保持离散样本空间[@feller1968]。它展示了概率质量函数和求和在出现积分之前能走多远，而许多内容@sec:rv-discrete也遵循这一风格。帕特里克·比灵斯利在1995年提供了完整的测度论处理，包含唯一性定理和一般变量变换[@billingsley1995]。

## 它去了哪里

第四章定义期望：先把它定义为对概率质量函数的求和，再把它定义为关于密度的积分。第五章和第六章逐一研究@ex:rv-pmf-examples和@ex:rv-density-examples的具名分布。第七章把若干个随机变量放在同一个概率空间中，研究它们的联合分布和独立性。第十三章把@thm:quantile-transform的分位数变换作为第一种模拟方法，并用@sec:rv-quantiles与$D_n$的距离来检验采样器。在N6中，@thm:rv-uniqueness得到证明，并且密度成为某个测度关于另一个测度的导数。

## 进一步阅读

查尔斯·格里宁斯泰恩与劳丽·斯内尔（1997）在不同章节中分别讲述离散分布和连续分布，并附有许多程序@grinstead1997，第1章和第2章。约瑟夫·布利茨斯坦与杰西卡·韩（2019）以许多故事和图表来介绍随机变量及其分布@blitzstein2019，第3章和第5章。乔治·格雷姆特与大卫·斯蒂扎克（2020）在本章水平上给出了测度论定义@grimmett2020，第2章。

## 兰兰

在Mathlib中，随机变量是一个函数`X : Ω → ℝ`，满足性质`Measurable X`，如@def:random-variable所示。它的分布是像测度`MeasureTheory.Measure.map X P`，而`MeasureTheory.Measure.map_apply`用于计算它在可测集上的值，如@def:distribution所示。命题`ProbabilityTheory.HasLaw X μ P`说明$X$具有分布$\mu$，即本章所述的$X \sim \mu$。

概率测度`μ : Measure ℝ`的分布函数是`ProbabilityTheory.cdf μ`。Mathlib把它构造为一个`StieltjesFunction`，即一个非减、右连续的函数；而@thm:cdf-properties的其他部分是`ProbabilityTheory.cdf_nonneg`、`ProbabilityTheory.cdf_le_one`、`ProbabilityTheory.tendsto_cdf_atBot`和`ProbabilityTheory.tendsto_cdf_atTop`。定理`MeasureTheory.Measure.cdf_eq_iff`是@thm:cdf-determines-distribution，其证明依据`MeasureTheory.Measure.ext_of_Iic`，这是@thm:rv-uniqueness的一种形式。@exr:rv-lean-cdf-limits使用了极限。密度是`MeasureTheory.HasPDF`和`MeasureTheory.pdf`，是针对取值集合上的通用测度定义的，因此比@def:density更一般。

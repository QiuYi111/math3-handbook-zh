---
title: 补充阅读
---

## 历史

1909年，Émile Borel 提出这样的问题：随机选取一个数，它的各位数字具有给定性质的概率是多少 [@borel1909]？他把$[0, 1]$中一点的二进制数字视为独立抛掷公平硬币的结果，并证明了几乎每个数都是正规的。这就是第1.1节的二进制数字模型。他的可数可加性，即他标题中的“可列概率”，是超出早期有限博弈论的一步。

Andrey Kolmogorov 于1933年给出公理 [@kolmogorov1933]。概率是σ-代数上总质量为$1$的测度，随机变量是可测函数，期望是勒贝格积分。他的书还从相容的有限维分布出发，在序列空间上构造概率，这就是第3章陈述的扩张定理。

随机变量的σ-代数与@thm:pspace-doob-dynkin的分解来自条件期望理论。Joseph Doob 在1953年的著作 [@doob1953] 中使用了这一分解，他在书中基于 Kolmogorov 的公理构造了条件期望和鞅。该引理得名于 Doob 和 Eugene Dynkin。

康托尔集出现在 Georg Cantor 1884年的论文中 [@cantor1884]，文中还有一个在每个被移除区间上为常数的连续函数。Henri Lebesgue 在1904年 [@lebesgue1904] 用这类函数证明：连续递增函数不必是其导数的积分。测度分解为绝对连续部分与奇异部分，正是这一例子的普遍形式。@thm:pspace-lebesgue-decomposition-law的证明，连同和式$\nu + \gamma$，采用了 John von Neumann 证明 Radon-Nikodym 定理时的一个思想。Giuseppe Vitali 1905年的集合 [@vitali1905] 正是事件取σ-代数而非所有子集族的原因，正如@exr:pspace-flip-vitali对抛硬币情形所示。

## 后续内容

第二章将P1的期望转化为N6的积分，并证明了随机变量的收敛定理。第三章通过如$\sigma(X)$所示的σ-代数来定义独立性，构造乘积空间，并证明了序列尾部事件的柯尔莫哥洛夫0-1律。第四章在@prop:pspace-quantile-sample所表示的空间上，证明了具有有限均值时的强大数定律。第九章定义了关于一个σ-代数的条件期望，多布-戴尼克引理将$\mathbb{E}[Y \mid \sigma(X)]$转化为$X$的函数。第十章利用如@ex:pspace-digits-information所示的σ-代数递增族来研究鞅。P4将随机函数视为路径空间中的随机元素，如@ex:pspace-random-function所示。

## 进一步阅读

里克·杜雷特（2019）在其第一章中构建了概率空间与随机变量，采用了相同的测度论基础（@durrett2019，第一章）。大卫·威廉姆斯（1991）以简洁生动的风格介绍了二进制数字模型以及多布-戴尼克引理（@williams1991，第一章至第三章）。帕特里克·比林斯利（1995）完整证明了博雷尔正规数、康托函数以及勒贝格分解（@billingsley1995，第1节、第14节和第31节）。

## 兰兰

在Mathlib中，随机元素是一个可测函数`X : Ω → E`，其分布是像测度`MeasureTheory.Measure.map X P`，如@def:pspace-law所示。引理`MeasureTheory.Measure.map_apply`计算它在可测集上的值。@def:pspace-generated的σ-代数$\sigma(X)$是`MeasurableSpace.comap X inferInstance`，而`comap_measurable`说明$X$关于它是可测的。准则`measurable_generateFrom`是@prop:pspace-measurable-generator。定理`MeasureTheory.ext_of_generate_finite`是@thm:pspace-law-unique，而`MeasureTheory.Measure.ext_of_Iic`是它在半直线上的形式。

多布-戴恩克引理是`Measurable.exists_eq_measurable_comp`，在标准博雷尔空间中的取值情形为`StandardBorelSpace`，而`MeasureTheory.StronglyMeasurable.exists_eq_measurable_comp`是其对强可测函数的形式。@exr:pspace-lean使用了第一种形式。@prop:pspace-complete的完备化是`MeasureTheory.Measure.completion`，而`MeasureTheory.Measure.IsComplete`说明一个测度是完备的。

Mathlib 提供了关于测度 $\mu$ 相对于 $\nu$ 的两部分勒贝格分解：`MeasureTheory.Measure.haveLebesgueDecomposition_add` 将 $\mu$ 写成 `μ.singularPart ν + ν.withDensity (μ.rnDeriv ν)`，其中奇异部分为 `MeasureTheory.Measure.singularPart`，且满足关系 `MeasureTheory.Measure.MutuallySingular`。关于 @thm:pspace-lebesgue-decomposition-law 的三部分形式（原子被分离出来）在 Mathlib 中不存在。定义在 $\mathbb{R}$ 上的概率分布函数为 `ProbabilityTheory.cdf`。

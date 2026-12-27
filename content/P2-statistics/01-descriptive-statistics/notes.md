---
title: 补充阅读
---

## 历史

本章的两个数据集比相关理论更早出现。拉迪斯拉斯·冯·博尔蒂克茨于 1898 年在其一本关于小数定律的书中，发表了普鲁士军队中士兵被马踢致死的数据 [@bortkiewicz1898]。W. S. 戈塞特于 1908 年在其发现$t$统计量分布律的论文中发表了睡眠数据 [@student1908]。本卷第 2 章将再次讨论他提出的问题。

经验分布函数的定理都出自同一本期刊的同一卷。1933 年，《意大利保险学会学报》刊登了三篇几乎同名的论文。安德烈·柯尔莫哥洛夫求出了连续的$F$的$\sqrt{n} D_n$的极限分布 [@kolmogorov1933b]。瓦列里·格利文科证明了对于连续的$F$，$D_n \to 0$几乎必然成立 [@glivenko1933]。弗朗切斯科·保罗·坎泰利把这一结果推广到任意$F$[@cantelli1933]。

## 后续内容

第 2 章给出正态样本中样本均值以及$S_n^2$的精确分布。第 3 章讨论哪些汇总统计量是参数的良好估计量，以及为什么$S_n^2$要除以$n - 1$。第 8 章用秩构建检验，秩就是去掉了数值的顺序统计量。第 9 章在每个公式中把$F$替换为$F_n$，这就是@prop:desc-ecdf-quantile的代入法则，并从$F_n$中重抽样。第 10 章在散点图中拟合一条直线。

课程 P7《数理统计》讨论经验过程 $\sqrt{n}(F_n - F)$ 及其极限，并讲解本卷中定理的一般形式。P17《贝叶斯非参数》给 $F$ 本身指定先验分布。稳健估计理论一般地研究崩溃点和单个数值的影响，而 @exr:desc-breakdown 是其中的第一个习题 [@huber1981]。

## 进一步阅读

约翰·图基 1977 年的书是一本篇幅很长的课程，讲如何手绘数据，包括茎叶图、箱线图和光滑化方法 [@tukey1977]。伯纳德·西尔弗曼的书至今仍是关于核估计的最好的简明教科书 [@silverman1986]。彼得·胡伯（1981 年）是关于抵抗极端值的估计的经典著作 [@huber1981]。

## Lean 形式化

在 Mathlib 中，一个概率测度在 $\mathbb{R}$ 上的分布函数是 `ProbabilityTheory.cdf`，具有 `ProbabilityTheory.monotone_cdf`、`ProbabilityTheory.tendsto_cdf_atBot` 和 `ProbabilityTheory.tendsto_cdf_atTop`。`MeasureTheory.Measure.eq_of_cdf` 表明分布函数决定了概率分布。@thm:desc-ecdf-pointwise 是将 `ProbabilityTheory.strong_law_ae_real` 应用于指示函数 $\mathbf{1}\{X_i \le x\}$，这些指示函数是独立同分布且有界的。@prop:desc-order-statistic-cdf 中的计数服从二项分布，Mathlib 将二项分布表示为 `PMF.binomial`，以及作为测度 `ProbabilityTheory.binomial`。Mathlib 没有样本的经验分布函数：`MeasureTheory.empiricalMeasure` 在 `Mathlib/Dynamics/Ergodic/EmpiricalMeasure.lean` 中是映射轨道的经验测度。Lean 编写者可以将 $F_n$ 定义为指示函数的平均值，并必须证明 @thm:desc-glivenko-cantelli、@prop:desc-mean-minimizes 和 @prop:desc-order-statistic-cdf 作为新的结果。

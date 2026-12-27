---
title: 秩检验与排列检验
---

兰兰有8株豆子植物。她随机挑选了4株进行新肥料处理。三周后，处理组植物的高度（单位：厘米）为31、32、30、28，未处理组为24、22、25、29。处理组平均高5.25厘米。肥料是导致这一差异的原因，还是处理组恰好获得了更高的植株？

一个$t$检验会得出一个模型：两个方差相等的正态样本。八个数值无法证实这样的模型。萨拉自己的随机选择给出了不同的结果。如果肥料不起作用，那么两组植物的高度应完全相同，而她的抽样使8个高度的每一种$\binom{8}{4} = 70$分割都是等可能的。@fig:perm-opening计算了每种分割的均值差。在70种分割中，仅有2种的差值达到或超过5.25，因此出现她这种极端结果的概率是$\frac{2}{70} = 0.029$。整个计算过程中没有引入任何正态分布规律。

::: figure fig:perm-opening {fig=p2-perm-opening width=0.82}
(a) 萨拉的 8 个身高，处理过的植株涂实，其余留空。(b) 把这 8 个身高分成两组、每组 4 个的全部 70 种分法所得均值之差的直方图。差值达到 5.25 或更大的两种分法（实际观测到的一种和另一种）用深色表示。
:::

本章构建这类检验方法。其显著性水平对所有连续分布均成立，且需满足一个假设：在假设下数据具有某种对称性。本章首先介绍可交换变量及其秩的均匀分布，然后给出经典的秩检验方法，包括符号检验、符号秩检验和秩和检验，以及它们在零假设下的精确分布和估计量。排列检验保留原始数据值，我们证明其精确检验和蒙特卡洛版本均保持显著性水平。随后介绍多组比较及独立性检验，包括整个分布的柯尔莫哥洛夫-斯米尔诺夫检验，以及当数据服从正态分布时这些检验所消耗的代价的度量。

## 目标

学完本章后，你可以：

- 解释可交换性，并证明：来自连续分布的独立同分布样本，其秩服从均匀分布；
- 进行符号检验、符号秩检验和秩和检验，使用精确的零假设分布和正态近似，并计算与之对应的置信区间和 Hodges-Lehmann 估计；
- 进行精确检验和蒙特卡洛排列检验，并证明它们具有其显著性水平；
- 使用Kruskal-Wallis检验、Spearman和Kendall的秩相关，以及Kolmogorov-Smirnov检验；
- 通过渐近相对效率和模拟功效比较检验方法；
- 用 Go 语言通过动态规划计算精确的零假设分布。

## 先决条件

从 P1 中你需要二项分布和超几何分布（@def:binomial、@def:hypergeometric、@prop:normal-approximation-binomial），生成函数（@def:pgf、@thm:pgf-sum-independent），分位数函数（@def:quantile-function），蒙特卡洛估计（@def:monte-carlo-estimator、@thm:monte-carlo-error）以及柯尔莫哥洛夫-斯米尔诺夫距离（@prop:sim-ks-free）。从第 1 章中你需要顺序统计量、经验分布函数和 Glivenko-Cantelli 定理（@def:desc-order-statistics、@def:desc-ecdf、@thm:desc-glivenko-cantelli）。从第 2 章中你需要 Slutsky 定理（@thm:sdist-slutsky），从第 5 章中你需要覆盖概率和 Welch 区间（@def:cint-coverage、@prop:cint-welch），从第 9 章中你需要参数自助法和蒙特卡洛检验的显著性水平（@def:boot-parametric、@prop:boot-test-level）。从第 6 章中你需要假设检验的语言：假设、检验统计量、p 值、显著性水平和功效（@def:hyt-hypotheses、@def:hyt-test、@def:hyt-p-value、@def:hyt-size、@def:hyt-power-function），随机化检验（@def:hyt-randomized）以及$t$检验（@prop:hyt-t-test、@prop:hyt-two-sample）。

---
title: 经典连续分布
---

一家商店将每个价格四舍五入到最接近的分。一辆公交车在随机时刻到达。一项民意调查询问有多少选民支持一项新法律。在每种情况下，结果都是一个实数，且没有任何单一数值具有正的概率。第三章用密度（@def:density）描述了这类结果。本章研究@fig:cl-laws中的六种密度，它们描述了此类情况。

::: figure fig:cl-laws {fig=p1-continuous-laws width=1}
六个经典密度函数。 (a) 在 $[-\frac12, \frac12]$ 上的均匀分布。 (b) 参数为 1 的指数分布。 (c) 标准正态分布。 (d) $\operatorname{Gamma}(3, 1)$。 (e) $\operatorname{Beta}(2, 5)$。 (f)柯西分布（彩色）与标准正态分布（虚线）对比。
:::

这六个分布彼此相关。均匀分布是其他所有分布的源泉，因为分位数变换可以把均匀分布的数变成服从任意给定分布的随机数（@thm:quantile-transform）。指数分布是第五章中几何分布的极限，和几何分布一样，它也具有无记忆性。伽马分布是负二项分布的极限。正态分布是误差分布，卡方分布和柯西分布则由正态分布的平方和商得到。

正态分布占据最大篇幅。其分布函数$\Phi$没有初等表达式，因此程序利用辛普森法则计算它。最后一节展示计算机如何从每种分布中抽取样本。

## 目标

学完本章后，你可以：

- 识别均匀分布、指数分布、正态分布、伽马分布、贝塔分布、卡方分布和柯西分布，并计算它们的均值和方差；
- 证明指数分布没有记忆性，且正态变量的仿射函数仍是正态的；
- 用数值积分计算$\Phi$，并参考其表格；
- 使用均匀随机数从每种分布中抽取样本。

## 先决条件

第一章需要区间上的均匀概率（@def:uniform-interval）。第二章需要独立事件补集的规则（@prop:cp-independent-complements）。第三章需要密度、分布函数、单调函数的密度和分位数变换（@def:density、@thm:cdf-properties、@thm:density-transform、@thm:quantile-transform）。第四章需要带密度的随机变量的期望、无意识统计学家法则、方差和尾公式（@def:expectation-density、@thm:lotus、@prop:variance-formula、@prop:tail-formula）。第五章需要几何分布及其无记忆性（@def:geometric、@thm:geometric-memoryless、@prop:dl-slots-limit）。微积分课程需要广义积分、高斯积分（@thm:gaussian-integral）、伽马函数（@def:gamma-function）和辛普森法则（@def:simpson-rule、@thm:simpson-error）。

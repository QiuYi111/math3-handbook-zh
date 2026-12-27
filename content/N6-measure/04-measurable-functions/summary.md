---
title: 本章小结
---

- 可测映射把可测集拉回为可测集（@def:mfn-measurable）。对于实值函数，只需检验集合$\{f > t\}$（@prop:mfn-test-sets）。连续函数和单调函数是博雷尔可测的（@prop:mfn-continuous-borel），可测映射的复合仍是可测的（@prop:mfn-composition）。
- 在广义实数轴$\overline{\mathbb{R}}$上（@def:mfn-extended-reals），可测函数的和、积、最大值和商都是可测的（@thm:mfn-operations）；可测函数列的上确界、下确界、上极限、下极限以及逐点极限也都是可测的（@thm:mfn-limits）。
- 简单函数有标准形式$\sum a_i \mathbf{1}_{A_i}$，其中取值互不相同，定义域两两不相交（@def:mfn-simple）。每个可测函数$f \ge 0$都是阶梯函数$\varphi_n = s_n \circ f$的递增极限；当$f$有界时，这个极限一致成立（@thm:mfn-simple-approx，@alg:mfn-staircase）。
- 对于一个完备测度，若在零测集上改变函数值或几乎处处取极限，则该函数仍为可测函数（@prop:mfn-ae-change）。每一个勒贝格可测函数几乎处处等于一个博雷尔可测函数（@prop:mfn-borel-version）。
- 在有限测度空间中，几乎处处收敛是几乎一致收敛（@thm:mfn-egorov，@alg:mfn-egorov）。滑动的鼓包示例说明，有限测度这一条件必不可少。
- $\mathbb{R}$上的勒贝格可测函数在一个闭集上连续，该闭集的补集测度很小；并且该函数在这个闭集上与$\mathbb{R}$上的某个连续函数一致（@thm:mfn-lusin）。
- 一个可测映射$T$将测度$\mu$映射到像测度$T_*\mu(B) = \mu(T^{-1}(B))$（@def:mfn-image，@prop:mfn-image-measure）。平方映射将勒贝格测度在$[0, 1]$上映射到密度为$\frac{1}{2\sqrt y}$的测度，而分位数映射将其映射到$\mathbb{R}$上的任意分布。分布函数$\lambda_f(t) = \mu\{|f| > t\}$单调递减且从右连续（@prop:mfn-distribution-function）。
- 一个随机变量是可测函数，其分布是它的像测度（@sec:mfn-link-p1）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\overline{\mathbb{R}}$ | 广义实数轴$[-\infty, \infty]$ | @sec:mfn-operations |
| $T_*\mu$ | $\mu$在可测映射$T$下的像测度 | @sec:mfn-image |

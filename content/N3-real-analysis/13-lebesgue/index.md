---
title: 零测集、勒贝格准则与第一种勒贝格积分
---

哪些有界函数有黎曼积分？N1 已在特殊情形给出答案：连续函数、单调函数、托马斯函数。狄利克雷函数在有理数处取$1$，在无理数处取$0$，它没有黎曼积分。差别在于函数不连续点集的大小。$[0, 1]$中的有理数构成无限稠密集，但它们可以放进一些开区间，这些区间的长度之和小于任意$\varepsilon > 0$（@fig:leb-opening）。具有这种性质的集合称为测度为零的集合。

::: figure fig:leb-opening {fig=n3-leb-opening width=0.85}
把$[0, 1]$中最前面的有理数列为$q_1 = 0$、$q_2 = 1$、$q_3 = \frac12$、$q_4 = \frac13$、$q_5 = \frac23$、$q_6 = \frac14$等，在每个$q_k$周围取一个长度为$\varepsilon / 2^{k}$的开区间，这里$\varepsilon = \frac12$。这些区间覆盖了$[0, 1]$中的所有有理数，它们的长度之和为$\varepsilon$。
:::

亨利·勒贝格于1902年证明：$[a, b]$上的有界函数黎曼可积，当且仅当其不连续点集测度为零。N1 曾陈述这一准则但未证明（@rem:ri-lebesgue）。本章用函数的振幅和$[a, b]$的紧致性来证明它。该准则能同时处理 N1 的全部例子，也揭示了黎曼积分的局限。存在没有区间的闭集，其指示函数不可积。存在关于距离$\int |\varphi - \psi|$的阶梯函数柯西序列，却没有黎曼可积的极限。

本章后半部分构造一个更大的积分。我们采用弗里吉什·里斯的方法：阶梯函数的递增序列定义上函数，上函数之差是勒贝格可积函数。我们只需要“测度为零”这一个大小概念。每个黎曼可积函数都是勒贝格可积的，且积分相同。本章最后陈述收敛定理，并给出测度与积分卷的编写计划。

## 目标

学完本章后，你可以：

- 判断一个实数集是否测度为零，并证明一个区间不是零测集；
- 计算函数在一点处的振荡，并用它来描述连续点。
- 证明黎曼可积的勒贝格准则，并用它判断哪些函数可积；
- 描述胖康托集，并说明为什么它的指示函数不是黎曼可积的；
- 陈述几乎处处成立的性质，并解释为什么阶梯函数关于距离$\int |\varphi - \psi|$不完备；
- 用里斯的方法从阶梯函数定义勒贝格积分，并证明它推广了黎曼积分。

## 先决条件

从 N1 你需要划分、上和与下和、黎曼积分（@def:ri-partition、@def:lower-sum、@def:upper-sum、@def:refinement、@lem:ri-refinement、@def:riemann-integrable）、黎曼判据（@thm:riemann-criterion），以及区间上的振幅（@lem:ri-oscillation）。你还需要小网距的黎曼和（@thm:riemann-sums-converge）、托马斯函数（@prop:cont-thomae）和单调函数的间断点（@prop:monotone-discontinuities-countable）。从前面各章你需要海涅-博雷尔定理（@thm:cpt-heine-borel）、勒贝格数引理（@thm:cpt-lebesgue-number）和康托集（@def:cpt-cantor-set、@thm:cpt-cantor-set）。你还需要$F_\sigma$集（@def:baire-f-sigma、@thm:baire-continuity-points），以及$C[0, 1]$上不完备的$L^1$距离（@prop:cmpl-l1-incomplete）。

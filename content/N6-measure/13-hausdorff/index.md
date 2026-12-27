---
title: 豪斯多夫测度与维数
---

勒贝格测度给出的康托尔集和平面上的圆测度都是 $0$。但这些集合都不是空的：圆有长度，康托尔集的点比任何可数集都多。我们怎样度量这样“细”的集合呢？先用小集合覆盖它，再把各集合直径的幂加起来。@fig:haus-opening 对曲线、康托尔集和正方形做了这件事。每个集合都有一个幂，使这些和不无限增大，也不趋于 $0$，这个幂就是它的维数。

::: figure fig:haus-opening {fig=n6-haus-opening width=0.95}
用小的集合覆盖三个集合。左图：单位圆的一个四分之一，用直径为 $2 \sin(\pi/48)$ 的 $12$ 个圆盘覆盖，$\sum d_j \approx 1.570$ 约为弧长 $\pi/2$。中图：康托尔集的各阶段 $C_0, \dots, C_3$，以及 $C_3$ 的 $8$ 个区间，其中 $\sum d_j^{\,s} = 1$ 对应 $s = \log 2/\log 3$。右图：用直径为 $\sqrt2/4$ 的 $16$ 个圆盘覆盖单位正方形，此时 $\sum d_j^{\,2} = 2$。
:::

这些和需要一个在任意度量空间中都适用的测度，因此我们从卡拉泰奥多里关于度量外测度的判别法（@sec:haus-metric-outer）开始。豪斯多夫测度$\mathcal{H}^s$由此得出（@sec:haus-measure），豪斯多夫维数也随之得出（@sec:haus-dimension）。对于自相似集，其维数是某个方程的根（@sec:haus-self-similar）。盒计数维数更容易计算，而且计算机可以根据点来估计它（@sec:haus-box）。最后一节回顾体积（@sec:haus-next）。

## 目标

学完本章后，你可以：

- 定义豪斯多夫测度，并说明其博雷尔集是可测的。
- 将$\mathcal{H}^s$与计数测度及勒贝格测度进行比较，并说明出现的常数。
- 求可数集、开集、曲线及自相似集的豪斯多夫维数；
- 用质量分布原理证明下界；
- 由集合的点计算其盒维数。

## 先决条件

从第3章你需要外测度、卡拉泰奥多里定理、勒贝格测度的唯一性以及康托测度$\mu_c$（@def:omeas-outer-measure、@thm:omeas-caratheodory、@thm:omeas-translation-unique、@prop:omeas-cantor-measure）。从N3你需要度量空间、康托集、迭代函数系统及其吸引子（@def:cpt-cantor-set、@def:cmap-ifs、@thm:cmap-hutchinson）。

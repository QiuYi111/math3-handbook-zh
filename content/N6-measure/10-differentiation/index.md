---
title: 极大函数与勒贝格微分定理
---

对函数$f$在点$x$附近的小窗口内取平均值。对于连续函数$f$，当窗口缩小趋近于零时，平均值趋于$f(x)$。第一章曾指出，对每个可积函数$f$，这在几乎所有点$x$（@rem:riem-milestone）成立。本章证明这一点。图@fig:ldiff-opening给出分段常值函数的平均值，以及这些平均值中最大的一个，也就是控制证明的极大函数。

::: figure fig:ldiff-opening {fig=n6-ldiff-opening width=0.95}
左图：分段常值函数$f$，在$[0, 1)$上$f = 1$，在$[1, 1.5]$上$f = 2$，其余处$f = 0$（墨色）；以及它在窗口$(x - r, x + r)$上的平均值$A_r f$，对应$r = 0.3$（灰色）和$r = 0.05$（强调色）。右图：极大函数$Mf$，即所有这些平均值中最大的一个（强调色），以及$f$（墨色）。远离台阶处，$Mf(x)$按$\frac{1}{|x|}$的速度衰减，且不可积。
:::

我们在$\mathbb{R}^n$（@sec:ldiff-averages）中对球取平均。Vitali 的一个覆盖引理可从有限族中选出互不相交的球（@sec:ldiff-vitali-lemma）。它给出 Hardy-Littlewood 极大不等式（@sec:ldiff-maximal），由此可得勒贝格微分定理和密度定理（@sec:ldiff-theorem）。球可以换成收缩性质良好的集合，例如二进区间（@sec:ldiff-nicely）。在一维情形下，该定理给出关于勒贝格积分和绝对连续函数的微积分基本定理（@sec:ldiff-ftc）。最后，每个递增函数都几乎处处可微（@sec:ldiff-monotone）。

## 目标

学完本章后，你可以：

- 计算球上的平均值和最大函数，并解释为何$Mf$不可积。
- 证明 Vitali 覆盖引理和极大不等式，并用它们证明微分定理；
- 求函数的勒贝格点以及集合的密度点；
- 对收缩性质良好的集合以及近似恒等做平均；
- 证明绝对连续函数的微积分基本定理。
- 证明单调函数和有界变差函数几乎处处可导。

## 预备知识

从第 3 章需要预测度的延拓、正则性、勒贝格-斯蒂尔杰斯测度以及$\mathbb{R}^n$上的勒贝格测度（@thm:omeas-extension，@thm:omeas-regularity，@thm:omeas-stieltjes，@prop:omeas-dilation）。从第 5 到第 7 章需要马尔可夫不等式、积分的绝对连续性、控制收敛定理和托内利定理（@prop:lint-markov，@thm:lint-absolute-continuity，@thm:mct-dominated，@thm:fub-tonelli）。从第 8 章需要稠密类和软化函数（@thm:lsp-dense，@def:lsp-mollifier），从第 9 章需要 Radon-Nikodym 定理和勒贝格分解（@thm:radn-radon-nikodym，@thm:radn-lebesgue-decomposition）。从 N3 需要有界变差函数和康托函数（@thm:bv-jordan，@prop:bv-cantor-function）。

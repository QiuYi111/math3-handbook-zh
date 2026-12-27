---
title: 大筛法
---

取一个100项的和$S(\alpha) = \sum_{n \le 100} a_n \, e(n\alpha)$，其中$e(x) = e^{2\pi i x}$。@fig:anls-opening显示了它在$a_n = \Lambda(n)$时的绝对值。峰值出现在分母较小的分数处。我们用$q \le 10$和$\gcd(a, q) = 1$标出了32个分数$\frac aq$。

::: figure fig:anls-opening {fig=t3-anls-opening width=0.98}
当$0 \le \alpha \le 1$时，$\sum_{n \le 100} \Lambda(n) e(n\alpha)$的绝对值。圆点标出分母不超过10的32个分数。峰值处的数就是对应的分数。
:::

在某一点上，含有$N$项的和可以达到平凡界允许的最大值。本章探讨在许多点上这个和可能达到的最大值。答案是一个不等式。系数$a_n$是任意的，只有点之间的距离起作用。由此我们可对短区间内的素数以及孪生素数进行估计。它还能同时控制所有模$q \le Q$下的原始特征。

## 目标

学完本章后，你可以：

- 用常数$N + \frac1\delta$证明大筛不等式，并将一个界从矩阵移到其转置矩阵。
- 将不等式转化为筛法，且对区间内的素数及孪生素数进行估计；
- 陈述特征情形的不等式及其取最大值的双线性形式，并加以证明；
- 求狄利克雷多项式的均方值以及$\zeta(\frac12 + it)$的均方值，并对给定的点计算最佳常数。

## 预备知识

第一章使用均值定理（@thm:ands-mean-value）和梅滕斯第二公式（@thm:ands-mertens）。第二章给出$\zeta(s)$（@lem:anzf-approximation）的有限和，第四章介绍特征与高斯和（@thm:anch-gauss-sum）。第十章第三节需要二次型的最大值（@prop:rayleigh-quotient-extremum）以及余切的级数展开（@prop:ent-cotangent）。第十章第四节需要中国剩余定理（@thm:zn-crt-map）。

如前所述，$\lVert x \rVert$ 是实数 $x$ 到最近整数的距离。求和 $\sum^*_{a \bmod q}$ 遍历与 $q$ 互素的模 $q$ 的剩余类，$\sum^*_{\chi \bmod q}$ 遍历模 $q$ 的本原特征。

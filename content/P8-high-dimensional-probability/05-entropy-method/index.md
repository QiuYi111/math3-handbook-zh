---
title: 对数-索博列夫不等式与赫尔布斯特的熵方法
---

取$n$个独立标准正态变量，只保留其中最大的一个。当$n = 10^6$时，这个数的标准差为$0.25$，是单个变量标准差的一半。在@fig:lsi-maximum中，$n$个变量中最大值的方差随$n$增大而缓慢下降。

::: figure fig:lsi-maximum {fig=p8-lsi-maximum width=0.8 panels=1}
$n$个独立$N(0, 1)$变量中最大值的方差（实线，点在$10$的幂次处），以及@thm:lsi-poincare中的上界$1$（虚线）。$n$的刻度为对数刻度。
:::

最大值是$1$-Lipschitz 的，@thm:cms-gauss指出，高斯空间中所有$1$-Lipschitz 函数的波动都有界。该证明把一个高斯向量变成它的一个副本，因此需要高斯分布的对称性。其指数中的常数也不是最优。

本章介绍另一种方法。它考察只改变一个坐标时函数变化多少，再把这些变化加起来。该方法适用于所有乘积分布。在高斯空间中，它给出最优常数，并且既不用旋转，也不用等周不等式。

## 目标

学完本章后，你可以：

- 用函数在单个坐标上的变化来控制独立变量函数的方差；
- 计算随机变量的熵，并运用其对偶公式；
- 用相对熵、总变差和运输成本来比较两个分布；
- 证明立方体上的对数 Sobolev 不等式，并用中心极限定理推广到高斯空间；
- 用 Herbst 的论证把熵的不等式转化为尾部界；
- 为自界函数证明泊松型尾部界；
- 针对给定函数，在第3至第5章的方法中选择合适的一种。

## 先决条件

第1章：@eq:sgv-h，@eq:sgv-h-lower。第3章：@lem:cms-smoothing。P1：@thm:chernoff-bound，@lem:lln-hoeffding-lemma，@thm:mgf-moments，@def:total-variation，@def:coupling。P3：@def:wconv-weak，@thm:lind-multivariate，@def:ldev-relative-entropy。N6：@thm:fub-tonelli，@thm:fub-fubini，@thm:mct-dominated，@thm:mct-fatou，@thm:lsp-holder，@thm:radn-radon-nikodym。A1：@thm:spectral-real。

本章中，$X = (X_1, \ldots, X_n)$具有独立坐标，$X_i$取值于可测空间$S_i$。$\varepsilon_i$是独立随机符号，$\varepsilon = (\varepsilon_1, \ldots, \varepsilon_n)$，$g$是标准高斯向量。约定$0 \log 0 = 0$，$\log$是自然对数。

程序位于`examples/P8/entropy/`。

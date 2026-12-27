---
title: 单调收敛定理与控制收敛定理
---

第五章给出了积分。本章探讨积分的极限是否等于极限的积分。考察$[0, \infty)$上的三个函数序列，如@fig:mct-opening所示。凸起$\mathbf{1}_{[n, n + 1]}$向右移动。尖峰$n \mathbf{1}_{(0, 1/n)}$变得更高、更窄。平台$\frac1n \mathbf{1}_{[0, n]}$变得更宽、更低。在每个点，每个序列都趋于$0$，但每个函数的积分都是$1$。所以在极限中，(质量)全部丢失。

::: figure fig:mct-opening {fig=n6-mct-opening width=0.95}
丢失“质量”的三种方式，每种都按$n = 1, 2, 4$画出。左图：移动的凸起$\mathbf{1}_{[n, n + 1]}$。中图：尖峰$n \mathbf{1}_{(0, 1/n)}$。右图：铺开的平台$\frac1n \mathbf{1}_{[0, n]}$。每个函数的面积都是$1$，每个序列在每一点都趋于$0$。
:::

本章的定理说明了这种情况在什么条件下不会发生。若函数递增，则不会丢失质量（@sec:mct-monotone）。对函数$f_n \ge 0$，(质量)只能丢失，不会增加（@sec:mct-fatou）。若所有函数都位于一个可积函数之下，则不会丢失质量（@sec:mct-dominated）。有了这三个定理，我们可以对积分求导（@sec:mct-parameter），在有限测度空间上把控制条件换成较弱的一致可积条件（@sec:mct-uniform-integrability），并逐项积分级数（@sec:mct-series）。最后一节将它们用于P1中的期望（@sec:mct-link-p1）。

## 目标

学完本章后，你可以：

- 说出每个定理排除了三种丢失“质量”方式中的哪一种，并求出一个序列的最小控制函数；
- 证明单调收敛定理、Fatou引理和控制收敛定理，并在几乎处处成立的条件下使用它们；
- 逐项积分函数级数，并由密度构造测度；
- 在导数的控制函数存在时，对含参数的积分求导；
- 检验一族函数的一致可积性，并使用Vitali收敛定理；
- 通过对一列示性函数的和积分，证明Borel和Cantelli的第一个引理。

## 先决条件

从第二章需要测度（@def:salg-measure）。从第四章需要可测函数、它们的极限以及它们的阶梯函数（@def:mfn-measurable、@thm:mfn-limits、@thm:mfn-simple-approx）。从第五章需要非负函数$f \ge 0$的积分、其主要引理及其可加性（@def:lint-nonnegative、@thm:lint-simple-increasing、@thm:lint-additive）。需要可积函数（@def:lint-integrable、@def:lint-integral），以及零测集不改变积分、可积函数几乎处处有限这两个事实（@prop:lint-zero-ae、@prop:lint-finite-ae）。还用到@prop:lint-markov、@thm:lint-absolute-continuity、@prop:lint-counting、@thm:lint-improper和@prop:lint-sinc。从N1需要伽马函数（@def:gamma-function）和中值定理（@thm:mean-value）。

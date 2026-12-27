---
title: 收敛与可和性：狄利克雷核与费耶尔核
---

方波在$(0, \pi)$上为$1$，在$(-\pi, 0)$上为$-1$。其傅里叶级数为$\frac{4}{\pi} \big( \sin\theta + \frac13 \sin 3\theta + \frac15 \sin 5\theta + \cdots \big)$。在$\theta = 0$处，每一项都是$0$，所以级数给出$0$，即跳跃两侧的平均值。@fig:fejr-opening表明，$S_9$先升过$1$，达到$1.18233$，然后才稳定下来。增加更多项会使这个峰值向跳跃点移动，但不会把它降低。

::: figure fig:fejr-opening {fig=n8-fejr-opening width=0.95}
方波及其部分和$S_9$在$[-\pi, \pi]$上的图像。在跳跃处，部分和取平均值$0$。其最大值为$1.18233$，在$\theta = \pi/10$处取到，高于波形的水平$1$。
:::

第 1 章把部分和$S_N f$写成$f$与狄利克雷核$D_N$的卷积。它的平均值为$1$，但会变号；其绝对值的平均值按$\log N$的速度增长。因此，某些连续函数的部分和会发散。改用取部分和平均值的做法时，用到的是费耶尔核，它非负。这些平均值对每个连续函数都收敛，而且不会超调。

## 目标

学完本章后，你可以：

- 用狄利克雷核写出$S_N f$，并估计其勒贝格常数；
- 通过局部化原理、迪尼判别法和狄利克雷-乔丹判别法判断在某点的收敛性；
- 证明好核使连续函数一致收敛，并在$L^p$中收敛；
- 证明费耶尔定理，并推得三角多项式在$C(\mathbb{T})$中是稠密的。
- 用阿贝尔方法求傅里叶级数，并将其与圆盘上的狄利克雷问题联系起来。
- 计算吉布斯现象的超调量：当跳跃从$-1$到$1$时，超调量为$\frac{2}{\pi} \operatorname{Si}(\pi) = 1.17898$；
- 构造一个在某一点处傅里叶级数发散的连续函数。

## 先决条件

第 1 章需要：傅里叶系数$\hat f(n)$、部分和$S_N f$、圆上的卷积以及黎曼-勒贝格引理。N3 需要：狄利克雷核以及第 9.6 节的勒贝格常数（@eq:baire-dirichlet-kernel、@prop:baire-lebesgue-constants）、有界变差函数（@thm:bv-jordan）和魏尔斯特拉斯定理（@lem:sw-landau-kernel、@cor:sw-trigonometric）。N5 需要：泊松核以及圆盘上的狄利克雷问题（@def:harm-poisson-kernel、@thm:harm-dirichlet-disc）。N6 需要：$L^p$空间、勒贝格点和极大不等式（@def:ldiff-lebesgue-point、@thm:ldiff-maximal-inequality）。第 2.8 节用到 N7 中的巴拿赫-斯坦豪斯定理（@thm:omap-banach-steinhaus）。

$\mathbb{T}$上的函数是$\mathbb{R}$上周期为$2\pi$的函数。在圆上的积分是在$[-\pi, \pi]$上取的；$\lVert f \rVert_p$是关于测度$d\theta / 2\pi$的范数。标量是复数。

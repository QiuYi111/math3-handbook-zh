---
title: 乘积测度与Fubini-Tonelli定理
---

如何求平面中一个区域的面积？用竖直线切割它，量出每条切线的长度，再把这些长度加起来。@fig:fub-opening对带有一个偏离中心的圆孔的圆盘做了这件事。在$x$处切线的长度$m(E_x)$是$x$的函数，而$E$的面积就是这个函数的积分。用水平线切割必须得到相同的面积。N2已对矩形上的黎曼积分证明了这一点（@thm:fubini-box）。本章对任意两个σ-有限测度证明这一点，并说明何时可以交换两个积分的次序。

::: figure fig:fub-opening {fig=n6-fub-opening width=0.95}
左图：$E$，即单位圆盘去掉以$(0.25, 0)$为圆心、半径为$0.7$的开圆盘。它在$x' = -0.7$处的竖直截线是一个区间，在$x = 0.4$处的截线是两个区间，分别在圆孔的上方和下方。右图：$x$处截线的长度$m(E_x)$，其中$-1 \le x \le 1$。这个图形下方的面积就是$E$的面积，即$\pi (1 - 0.49) = 0.51 \pi \approx 1.602$。
:::

首先说明乘积$X \times Y$中哪些集合可以测，并证明它们的截集可测（@sec:fub-rectangles）。然后，截集的长度在$X \times Y$上给出一个测度，即乘积测度（@sec:fub-product-measure）。Tonelli定理对$f \ge 0$的函数交换两个积分的次序（@sec:fub-tonelli），Fubini定理对可积的$f$做同样的事（@sec:fub-fubini）。三个例子说明这些条件都是必要的（@sec:fub-counterexamples）。应用包括层饼公式、卷积以及$e^{-x^2}$的积分（@sec:fub-uses）。最后两节为P1给出它的无穷独立随机变量序列和大数定律（@sec:fub-link-p1，@sec:fub-strong-law）。

## 目标

学完本章后，你可以：

- 求集合和函数的截面，并证明它们是可测的；
- 构造两个σ-有限测度的积测度，并说明其唯一性。
- 用托内利定理对$f \ge 0$改变积分次序，用福比尼定理对可积的$f$改变积分次序；
- 给出两个迭代积分不同的例子，并说明哪个条件不成立；
- 使用分层公式和卷积；
- 从一个均匀分布数的二进制数字中构造独立的随机变量，并证明大数定律。

## 先决条件

第二章需要σ-有限测度、π-λ定理以及测度的唯一性（@def:salg-measure、@thm:salg-pi-lambda、@prop:salg-sigma-finite-uniqueness）。第三章需要在$\mathbb{R}^n$上的勒贝格测度以及分位数（@thm:omeas-translation-unique、@prop:omeas-quantile）。第四至第六章需要可测函数及其阶梯函数（@thm:mfn-simple-approx）、积分（@def:lint-nonnegative、@def:lint-integral）、单调收敛定理（@thm:mct-monotone）以及博雷尔-坎特利第一引理（@prop:mct-borel-cantelli）。P1部分需要独立随机变量以及切比雪夫不等式（@def:independent-random-variables、@thm:chebyshev-inequality）。

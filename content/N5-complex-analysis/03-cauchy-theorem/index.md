---
title: 曲线上的积分与柯西定理
---

复变函数可以沿平面上的曲线积分。函数$1/z$沿以$0$为圆心的圆周的积分是$2\pi i$，而函数$z^2$沿同一圆周的积分是$0$。柯西定理解释了这一差别。如果一条闭合曲线能在函数全纯的区域内收缩为一点，那么全纯函数沿该曲线的积分为$0$；而$1/z$在$0$处没有定义。图@fig:cint-opening显示了一条闭合曲线和三个点。函数$1/(z - a)$沿该曲线的积分除以$2\pi i$，等于曲线绕$a$的绕数，并带方向的正负号。

::: figure fig:cint-opening {fig=n5-cint-opening width=0.55}
八字图 $\gamma(t) = \frac32 \sin t + \frac{i}{2} \sin 2t$、$0 \le t \le 2\pi$和三个点。它绕$a_1 = -0.75$逆时针一圈，绕$a_2 = 0.75$顺时针一圈，不绕$a_3 = 1 + i$。数字$\frac{1}{2\pi i} \oint_\gamma \frac{dz}{z - a_k}$是$1$、$-1$和$0$，表示曲线关于这三个点的索引。
:::

本章按证明的先后顺序建立理论。先是曲线及沿曲线的积分，即N2第12章的一对线积分。有原函数的函数沿每条闭合曲线的积分为$0$。古尔萨定理表明，全纯函数沿每个三角形的边界的积分是$0$。由三角形到圆盘和星形区域，其上每个全纯函数都有原函数。这是柯西定理的第一种形式。

接着有两个概念，用来刻画曲线在一个区域中的位置。闭合曲线关于一点的指标是N2第12章中的绕数，用围道积分表示。同伦在区域内把一条闭合曲线变形为另一条。同伦的曲线积分相等；在单连通区域上，每个全纯函数都有原函数，如果它没有零点，还有对数。

本章附有两个程序。一个程序用梯形法则计算圆上的积分，另一个程序计算多边形关于某一点的索引。

## 目标

学完本章后，你可以：

- 由定义或原函数计算围道积分，并用长度估计给出界；
- 用细分法证明三角形上的古尔萨定理，以及圆盘和星形区域上的柯西定理。
- 计算闭合曲线关于一点的索引，并利用同伦将积分曲线移动；
- 求在单连通区域上全纯函数的原函数、对数和平方根；
- 用梯形法则计算圆上的围道积分，并估计误差。

## 先决条件

从 N2 需要分段光滑曲线与线积分（@def:piecewise-smooth-curve，@def:line-integral-vector，@thm:line-integral-reparametrization）、梯度定理与星形集（@thm:gradient-theorem，@def:star-shaped）、绕数（@def:winding-number，@thm:winding-integer）以及格林定理（@thm:green-general）。从 N3 需要康托尔交集定理（@thm:cmpl-cantor-intersection）、紧集与一致连续性（@thm:mcont-extreme-value，@thm:mcont-heine-cantor）、勒贝格数引理（@thm:cpt-lebesgue-number）以及开集的连通分支（@thm:mcon-components）。从第1章需要复导数、全纯函数以及柯西-黎曼方程（@def:hol-holomorphic，@thm:hol-cauchy-riemann）。从第2章需要幂级数与复指数函数（@thm:cps-holomorphic，@thm:cps-exp-periodic），以及对数（@def:cps-branch-log）。

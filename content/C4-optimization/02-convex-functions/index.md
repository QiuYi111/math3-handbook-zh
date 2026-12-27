---
title: 凸函数
---

三个村庄在一条直路上，分别位于 1、2 和 6 公里处。他们想在路边挖一口井，井应挖在哪里，才能使三个村庄到井的距离之和最小？当井位于$x$处时，距离之和为
$$ f(x) = \lvert x - 1 \rvert + \lvert x - 2 \rvert + \lvert x - 6 \rvert . $$ {#eq:cvxf-wells}
@fig:cvxf-opening的图像是一条折线，转折点位于1、2和6处，其四段的斜率分别为$-3$、$-1$、$1$和$3$。斜率从左到右仅递增，因此图像仅向上弯曲：$f$是凸函数。最小值出现在转折点$x = 2$，即中间村庄，其值为$f(2) = 5$。

::: figure fig:cvxf-opening {fig=c4-cvxf-opening width=0.8}
距离之和@eq:cvxf-wells，其上方区域被染色。经过$(2, 5)$的五条直线，斜率分别为$-1$、$-\frac12$、$0$、$\frac12$和$1$，位于图形下方。水平线表明$f \ge 5$。
:::

在最小值点$f$处不可导，因此测试$f'(x) = 0$不适用。位于图像下方的直线取而代之。两段在$2$处的斜率分别为$-1$和$1$，所以所有经过$(2, 5)$且斜率介于$-1$与$1$之间的直线都位于图像之下。水平线是其中一种，它证明了$f(x) \ge 5$对所有$x$成立。按照@sec:cvxf-subgradients的说法，$0$是$f$在$2$处的一个次梯度，这表明$2$是一个极小值点。

本章研究定义在$\mathbb{R}^n$上的凸函数。@sec:cvxf-definition通过上图（即图形上方的区域）将凸函数与第一章的凸集联系起来，而@sec:cvxf-operations和@sec:cvxf-first-order给出了证明凸性的方法。@sec:cvxf-strong-smooth用两个常数$\mu$和$L$刻画函数的弯曲程度，这两个常数控制第六章梯度法的速度。@sec:cvxf-subgradients研究具有尖点的函数，@sec:cvxf-conjugate通过位于函数图像下方的直线来描述凸函数，@sec:cvxf-quasiconvex研究其等值集为凸集的函数。

程序存于`examples/C4/convfn/`。每个图形由`figs/C4/`中的程序绘制，该程序会检验其数值。

## 目标

学完本章后，你能够：

- 根据定义、上图、和与最大值及复合的规则，或根据海森矩阵证明一个函数是凸函数；
- 求强凸且光滑函数中的常数$\mu$和$L$，并使用下降引理；
- 计算次梯度和次导数，并通过$0 \in \partial f(x)$检验一点是否为最小值。
- 计算标准函数的共轭，并使用 Fenchel–Young 不等式；
- 在网格上以线性时间计算一个共轭。
- 判断一个函数是否是拟凸或对数凹。

## 先决条件

从 N1 需要一元凸函数和 Jensen 不等式（@def:convex-function，@prop:jensen-finite）。从 N2 需要梯度与 Hessian 矩阵（@def:gradient，@def:hessian）、中值不等式（@thm:mean-value-inequality）和 Fermat 法则（@thm:fermat-rn）。还需要多元凸函数及其判别法与极小值（@def:convex-function-rn，@prop:ext-convex-tangent，@prop:ext-convex-hessian，@thm:convex-critical-global），以及强制函数极小值的存在性（@prop:ext-coercive-min）。从 N3 需要 Lipschitz 映射（@def:mcont-lipschitz）。从 A1 需要半正定矩阵（@def:positive-semidefinite）、Rayleigh 商（@thm:rayleigh）、奇异值分解（@thm:svd）和条件数（@def:condition-number）。从 A2 需要 Courant–Fischer 定理（@thm:man-courant-fischer）。从第1章需要凸组合和多面体（@lem:cvxs-combinations，@prop:cvxs-intersection-halfspaces）、投影以及分离超平面和支撑超平面（@thm:cvxs-projection，@eq:cvxs-obtuse，@thm:cvxs-separation，@thm:cvxs-supporting）。

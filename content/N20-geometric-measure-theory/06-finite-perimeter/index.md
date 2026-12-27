---
title: 周长有限的集合
---

图片中黑色像素的集合、液体占据的区域和晶体的内部，都有体积和表面。每个可测集都有体积。本章也给每个可测集配上表面。@fig:fper-opening表明这需要小心：圆盘和它在屏幕上的图像几乎是同一个集合，但两者边界的长度不同。

::: figure fig:fper-opening {fig=n20-fper-opening width=0.95}
一个半径为$1$的圆盘，以及圆心落在圆盘内、网格边长分别为$h = \frac14$和$h = \frac18$的像素。$2\pi = 6.283$是圆盘的边界长度。两种像素集合的边界长度都是$8$。
:::

周长定义为向量场的上确界。这个定义在取极限时性质良好，因此可以找到周长最小的集合。之后，德乔治的结构定理告诉我们，周长实际上就是面积。

## 目标

学完本章后，你可以：

- 根据定义计算集合的周长，并用其边界的面积计算；
- 证明：极限的周长至多等于周长序列的下极限；
- 用光滑集合逼近周长有限的集合，并求周长有界集合的极限；
- 使用有界变差函数的共面积公式；
- 用球内部分的周长来限制它的体积；
- 求集合的约化边界、密度为$\frac12$的点以及本质边界；
- 证明：在约化边界的点附近，集合看起来像半球空间；
- 使用适用于无光滑边界的区域的高斯-格林公式；
- 证明最小周长集合存在，并计算网格上的一个例子。

## 先决条件

从 N6：Tonelli 定理（@thm:fub-tonelli），收敛定理（@thm:mct-fatou，@thm:mct-dominated），密度点（@thm:ldiff-density，@thm:ldiff-lebesgue-differentiation），以及 Cantor 测度（@prop:omeas-cantor-measure）。从 N11：软化函数与弱导数（@prop:esb-constant），Lipschitz 区域（@def:esb-lipschitz-domain，@lem:esb-one-chart），Rellich 和 Kondrachov 定理（@thm:esm-rellich-kondrachov），以及$p = 1$的 Sobolev 和 Poincaré 不等式（@cor:esm-sobolev-poincare，@prop:esm-isoperimetric）。从 N3：Cantor 函数（@prop:bv-cantor-function），隐函数定理（@thm:bder-implicit-function），以及 Stone 和 Weierstrass 定理（@thm:sw-stone-weierstrass）。从 G4：Sard 定理（@thm:pou-sard）。

从第 1 章：向量测度、其全变差及其弱星极限（@sec:hcov-vector-measures），Radon 测度的 Lebesgue 点（@cor:hcov-lebesgue-points），以及密度（@thm:hcov-density-comparison，@cor:hcov-density-bounds）。从第 3 章：图形的面积（@prop:arco-surfaces），Lipschitz 函数的水平集（@prop:arco-level-sets），以及极坐标（@eq:arco-polar）。从第 4 章：可求长集合（@def:rcfb-rectifiable），近似切平面（@def:rcfb-tangent-plane），以及平坦放大蕴含可求长性的定理（@thm:rcfb-measure）。

测度 $\mathcal{H}^{n-1}$ 按 @def:hcov-hausdorff 归一化，当$n = 1$时，它数点的个数。我们用 $|A|$ 表示勒贝格测度，用 $A \Delta B$ 表示对称差，用 $1_A$ 表示在 $A$ 上取 $1$、在其他点取 $0$ 的函数。$B(x, r)$ 是开球，$\overline{B}(x, r)$ 是闭球。单位球的体积是 $\omega_n$，$\mu \llcorner A$ 是测度 $\mu$ 在 $A$ 上的限制。软化子 $\rho_\varepsilon$ 是光滑的偶函数，满足 $\rho_\varepsilon \ge 0$，积分为 $1$，支集在 $\overline{B}(0, \varepsilon)$ 中。若一个集合的周长是某类集合中最小的，则称它为 *最小周长集合*。

---
title: 凸集与分离
---

一个农场用两种食物喂养动物。每千克第一种食物含 2、1、1 个单位的营养$N_1$、$N_2$和$N_3$，每千克第二种食物含 1、1、3 个单位。每头动物每天至少需要 4、3、6 个单位。用$x$千克第一种食物和$y$千克第二种食物时，饮食满足需要，当且仅当下列不等式成立：
$$ 2x + y \ge 4 , \qquad x + y \ge 3 , \qquad x + 3y \ge 6 , \qquad x \ge 0 , \quad y \ge 0 . $$ {#eq:cvxs-diet}
每个不等式定义一个半平面，@fig:cvxs-opening画出了这五个半平面围成的区域。它有四个角，并向右上方无限延伸。

::: figure fig:cvxs-opening {fig=c4-cvxs-opening width=0.8}
满足@eq:cvxs-diet的饮食：着色区域，位于每条直线的正确一侧，角点为$(0, 4)$、$(1, 2)$、$(\frac32, \frac32)$和$(6, 0)$。虚线$3x + 2y = 7$只在该区域上的$(1, 2)$处与它接触，这是两种食物每千克分别花 3 和 2 时的最省饮食。
:::

设两种食物每千克分别花 3 和 2。最省饮食就是使$3x + 2y$在该区域上取最小值的饮食。随着$c$增大，平行线$3x + 2y = c$扫过平面；最先碰到区域的直线是$3x + 2y = 7$，并且只在角点$(1, 2)$处碰到它。为什么没有哪种饮食的成本低于 7？前两项需求之和是$3x + 2y \ge 7$。所以每个需求各配一个乘子$(1, 1, 0)$，就证明了 7 是最小值。

整本书都是从这个图发展来的。该区域是凸集：只要它包含两种饮食，就包含这两种饮食的任何混合。最小值出现在一个角点，即一个极点处。最优性的证明是把约束条件用非负乘子相加，而直线$3x + 2y = 7$把该区域和成本更低的点分开。本章讲这些说法背后的几何，它们在$\mathbb{R}^n$中展开：凸集、凸包、锥与对偶锥、闭凸集中的最近点、超平面分离、关于线性不等式组无解的 Farkas 引理，以及多面体的极点。第 3 章和第 4 章把这些乘子发展为最优性与对偶理论，第 5 章则把角点变成单纯形法。

程序存于`examples/C4/convex/`。每个图形由`figs/C4/`中的程序绘制，该程序会检验其数值。

## 学习目标

学完本章，你将能够：

- 判断一个集合是否为凸集；
- 在$\mathbb{R}^n$中，把凸包中的一点写成至多$n + 1$个点的凸组合（Carathéodory 定理）；
- 求一个锥的对偶锥，并证明象限锥、二阶锥和半正定矩阵锥都是自对偶的；
- 计算到盒子、球、半空间和标准单纯形的投影，并用钝角准则检验候选点；
- 把一个点和闭凸集分开，并在边界点处找出支撑超平面；
- 证明 Farkas 引理，并找出一个线性系统无解的证书；
- 由起作用约束找出多面体的极点，并数出立方体、交叉多面体和单纯形的顶点数和面数。

## 预备知识

从 N2 中需要：欧几里得范数（@def:euclidean-norm）和其他范数（@def:rn-norm）、超平面（@def:hyperplane）、点到超平面的距离（@prop:rn-distance-hyperplane）。还需要开集与闭集、内部、闭包与边界（@def:open-set、@def:closed-set、@def:interior、@def:closure、@def:boundary）。最后需要紧集（@def:compact-rn），以及 Heine–Borel 定理（@thm:heine-borel）、Bolzano–Weierstrass 定理（@thm:bolzano-weierstrass-rn）和极值定理（@thm:extreme-value-rn），还有@sec:top-connected中的凸集。从 N3 中需要：完备度量空间（@def:cmpl-complete）和 Lipschitz 映射（@def:mcont-lipschitz）。从 A1 中需要：内积（@def:inner-product）、到子空间的正交投影（@def:orthogonal-projection、@thm:best-approximation）、半正定矩阵（@def:positive-semidefinite）和谱定理（@thm:spectral-real）。从 A2 中需要：线性泛函和对偶空间（@def:dual-functional、@def:dual-space），以及过 0 的超平面是它们的核（@prop:dual-hyperplane）。

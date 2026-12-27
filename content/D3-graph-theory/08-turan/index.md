---
title: 曼特尔定理与图兰定理
---

一个有$n$个顶点的图，如果它不含三角形，最多能有多少条边？把顶点分成两半，让一半中的每个顶点都与另一半中的每个顶点相连。这样的图有$n^2/4$条边且不含三角形，曼特尔在 1907 年证明了没有图能比它更好。图兰把同样的问题中的三角形换成$K_{r+1}$。答案是@fig:tur-opening图及其类似结构：把顶点分成$r$个大小几乎相等的部分，不同部分的任意一对顶点之间都连边。

::: figure fig:tur-opening {fig=d3-tur-opening width=0.42}
Turán 图$T_3(9)$：三个部分各含三个顶点，不同部分之间的边共计 27 条。它不含$K_4$，而任何顶点数为九且边数更多的图都含有一个。
:::

这两个定理是极值图论的起点。对固定的图$H$，极值数$\operatorname{ex}(n, H)$是$n$个顶点且不含$H$的图中边的最大条数。本章用五种方法求出$\operatorname{ex}(n, K_{r+1})$，然后讨论当图接近极值图时会发生什么，以及其他图$H$的情形。答案取决于图$H$的色数。若$\chi(H) \ge 3$，Erdős–Stone 定理给出$\operatorname{ex}(n, H)$，误差为$o(n^2)$。若$H$是二部图，极值数为$o(n^2)$，其真正的阶往往未知。

## 目标

学完本章，你能够：

- 用三种方法证明曼特尔定理，包括等号成立的情形，并数出超出界的三角形个数；
- 计算 Turán 图$T_r(n)$及其边数$t_r(n)$，并用归纳法和 Zykov 对称化证明 Turán 定理；
- 用随机顺序证明 Caro–Wei 界，并由此以及从 Motzkin–Straus 定理推出 Turán 定理；
- 证明：一个不含三角形且最小度数大于 $2n/5$ 的图是二部图。
- 用双重计数对 $\operatorname{ex}(n, K_{s,t})$ 进行上界估计，并从射影平面构造出不含 4-圈的图；
- 陈述 Erdős-Stone 定理，并用它求出 $\operatorname{ex}(n, H)$ 精确到 $o(n^2)$。

## 先决条件

在 D1 中，你需要知道什么是子图、团和独立集，以及 $\omega(G)$ 和 $\alpha(G)$ 的含义（@def:col-clique-independent）；还要知道图的补图（@def:complement-graph）、完全二部图（@def:graph-complete-bipartite），以及用奇圈判别二部图的检验法（@thm:bipartite-odd-cycle）。你还需要知道随机变量的期望、期望的线性性，以及一阶矩原理（@thm:linearity-expectation-finite，@prop:dp-first-moment）。在 A1 中，你需要知道柯西-施瓦茨不等式（@thm:cauchy-schwarz）、二次型（@def:quadratic-form）和域（@def:field）。第五章中多颜色的无三角形图（@cor:vcol-triangle-free），可作为与稳定性定理对照的例子。

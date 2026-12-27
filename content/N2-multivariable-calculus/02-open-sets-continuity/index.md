---
title: 开集、极限与连续性
---

天气图用经度和纬度两个变量表示气压。预报员查看某一点附近的地图：如果一个城市的气压高，周围城市的气压也高。这就是连续性；为此需要平面中“点附近”的概念。在直线上，这个概念是区间$(a - r, a + r)$。在$\mathbb{R}^n$中，这个概念是球，即到中心距离小于$r$的点组成的集合。@fig:top-open-closed画出了不带边缘的球、带边缘的球，以及既不开也不闭的集合。

::: figure fig:top-open-closed {fig=n2-open-closed width=0.95}
平面的三个集合。(a) 开圆盘$x^2 + y^2 < 1$：它的边缘用虚线画出，不属于该集合；盘内每一点周围都有一个小圆盘完全在这个集合内。(b) 闭圆盘$x^2 + y^2 \le 1$，包含边缘。(c) 只包含上半边边缘的圆盘：它既不是开集也不是闭集。
:::

本章把 N1 中直线上的拓扑推广到$\mathbb{R}^n$。球给出开集和闭集，由此得到集合的内部、闭包和边界。点列收敛，当且仅当每个坐标都收敛，所以 N1 中关于数列的大多数定理可以逐坐标推广。Bolzano-Weierstrass 定理在$\mathbb{R}^n$中成立，它给出紧集：由 Heine-Borel 定理，紧集就是闭且有界的集合。接下来是多元函数的极限和连续性，但要注意：函数可能沿通过某点的每条直线都趋于 0，却在该点没有极限。N1 中关于$[a, b]$上连续函数的两个定理，推广为紧集上的定理：连续函数在紧集上能取到最大值，并且是一致连续的。本章最后讲路径连通集，在这些集合上介值定理成立。

## 目标

学完本章后，你可以：

- 判断$\mathbb{R}^n$中的集合是开集、闭集、有界集还是紧集，并求它的内部、闭包和边界；
- 按$\mathbb{R}^n$中的坐标逐项计算数列的极限；
- 证明多元函数连续，或用两条趋近路径说明极限不存在；
- 在紧集上使用最值定理，在路径连通集上使用介值定理。

## 先决条件

第一章你需要欧几里得范数和距离（@def:euclidean-norm，@def:distance-rn），坐标的界限（@eq:rn-coordinate-bound），以及范数的等价性（@thm:norms-equivalent）。从N1你需要数列的极限（@def:sequence-limit）、子列和波尔查诺-魏尔斯特拉斯定理（@def:subsequence，@thm:bolzano-weierstrass）、嵌套区间（@prop:reals-nested-intervals）和柯西序列（@thm:cauchy-criterion）。你还需要连续性和序列判别法（@def:continuous-at，@thm:sequential-criterion），以及介值定理、最值定理和海涅-康托尔定理（@thm:intermediate-value，@thm:extreme-value，@thm:heine-cantor）。

---
title: 度量空间之间的连续映射
---

在N1中，一个定义在实数集上的函数$f$在$x$处连续，是指对于所有接近$x$的$x'$，$f(x')$都接近$f(x)$。“接近”只需用到距离，因此同一定义也适用于任意两个度量空间之间的映射。本章迈出这一步。一个映射在$x$处连续，是指每个以$f(x)$为中心的球都包含某个以$x$为中心的球的像，如@fig:mcont-opening所示。

::: figure fig:mcont-opening {fig=n3-mcont-opening width=1}
一个从度量空间$X$到度量空间$Y$的映射$f$，在点$x$处连续。虚线圆圈表示以$f(x)$为中心、半径为$\varepsilon$的球。左边的阴影区域是以$x$为中心、半径为$\delta$的球，其像为右边的阴影椭圆，该椭圆位于以$f(x)$为中心的球内部。
:::

新的例子是函数空间上的映射。在一点处求值和积分是从$C[a, b]$到$\mathbb{R}$的映射，它们是否连续取决于$C[a, b]$上的度量。本章接着证明，连续性只依赖于开集。这引出使两个空间的开集相匹配的映射，即同胚，以及它们保持的性质。

在紧空间中，连续映射的行为和在N1的闭区间$[a, b]$上一样。它们把紧集映为紧集，实值函数能取到最大值和最小值，并且连续是一致的。本章用连续模来度量一致连续性，并讨论利普希茨映射和赫尔德映射，对它们来说，连续模是步长的幂函数。本章最后讲一个函数，它由一个闭集上的$0$和另一个闭集上的$1$构成，利用到这两个集合的距离来构造。

## 目标

学完本章后，你可以：

- 证明度量空间之间的映射是连续的，可以用球、序列或开集的原像来证明；
- 在简单情形下判断两个度量空间是否同胚，并分清哪些是拓扑性质，哪些不是；
- 证明连续映射把紧集映为紧集，并用这一点来讨论最大值、最小值和逆映射；
- 证明紧度量空间上的海涅-康托尔定理，并判断一个映射是利普希茨连续还是赫尔德连续；
- 计算函数的连续模，既可以手算，也可以由采样数据计算；
- 构造一个连续函数，把两个不相交的闭集分开。

## 先决条件

从第1章，你需要了解度量空间、球、点到集合的距离、空间$C[a, b]$及其两种度量，以及乘积度量（@def:ms-metric-space、@def:ms-ball、@def:ms-distance-to-set、@prop:ms-distance-to-set-lipschitz、@prop:ms-l1-distance、@def:ms-product-metric）。从第2章，你需要了解开集和闭集、极限、闭包、等价度量和子空间（@def:mtop-open-set、@def:mtop-closed-set、@def:mtop-limit、@thm:mtop-closed-sequential、@def:mtop-closure、@def:mtop-equivalent-metrics、@prop:mtop-relatively-open）。从第4章，你需要了解紧集、序列紧性和勒贝格数（@def:cpt-compact、@thm:cpt-sequential-equivalence、@prop:cpt-closed-bounded、@prop:cpt-closed-subset、@thm:cpt-lebesgue-number）。从N1，你需要了解实函数的连续性与一致连续性、极值定理和介值定理（@def:continuous-at、@def:uniformly-continuous、@thm:extreme-value、@thm:heine-cantor、@thm:intermediate-value）。

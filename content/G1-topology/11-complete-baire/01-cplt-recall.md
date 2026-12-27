---
title: 完备性不是拓扑性质
---

一个度量空间在每条柯西列都收敛时称为完备的（@def:cmpl-complete）。由@thm:baire-category可知，在完备度量空间中，可数个稠密开集的交集仍是稠密的，因此每个完备度量空间都是巴拿赫空间。这两个结论都依赖于度量。下一个例子说明度量是重要的。

::: proposition prop:cplt-not-topological (完备性不是拓扑性质)
区间$(0, 1)$与直线$\mathbb{R}$，以通常的度量而言，是同胚的。直线是完备的，而区间不是。
:::

::: proof
映射$h(x) = \tan(\pi x - \pi/2)$是从$(0, 1)$连续且严格递增地映射到$\mathbb{R}$的，并且其反函数$y \mapsto 1/2 + \arctan(y)/\pi$是连续的。因此$h$是一个同胚。序列$1/n$在$n \ge 2$下是$(0, 1)$中的柯西序列，但它在$(0, 1)$中没有极限。
:::

这个同胚将度量$\mathbb{R}$映射到$(0, 1)$上的度量$\rho(x, y) = |h(x) - h(y)|$。该度量是完备的，因为$h$是从$((0, 1), \rho)$到$\mathbb{R}$的等距映射，且它赋予了$(0, 1)$通常的拓扑结构，因为$h$是同胚。在另一个方向上，$d(x, y) = |\arctan x - \arctan y|$是$\mathbb{R}$上的一个相容度量，但它不完备：序列$n$对$d$而言是柯西序列，却没有极限。因此，同一个拓扑可以具有完备和不完备的相容度量。

还有另一种方法可以得到$(0, 1)$上的完备度量。设$f(x) = 1/(x (1 - x))$，令$\Gamma \subseteq \mathbb{R}^2$为$f$的图像。集合$\Gamma$在$\mathbb{R}^2$中是闭集。其点满足$y \, x (1 - x) = 1$，且满足此条件的点的极限也满足它，且有$0 < x < 1$。因此$\Gamma$是完备的，投影$(x, y) \mapsto x$是从$\Gamma$到$(0, 1)$的同胚。$\Gamma$的度量给出了$|x - x'| + |f(x) - f(x')|$在$(0, 1)$上的完备度量（@fig:cplt-graph-metric）。第二节对每个开集都使用了相同的方法。

::: figure fig:cplt-graph-metric {fig=g1-cplt-graph-metric width=0.8}
区间$(0, 1)$是平面中$f(x) = 1/(x (1 - x))$的图形$\Gamma$，一个闭集。点$x_n = 2^{-n}$在轴上彼此靠近，但它们在$\Gamma$上的对应点却彼此远离。因此$(x_n)$不是$\Gamma$度量下的柯西序列。
:::

::: definition def:cplt-completely-metrizable (可度量化空间)
一个拓扑空间$X$是**完全可度量化的**，当它有一个与其相容的完备度量。
:::

::: lean def:cplt-completely-metrizable
:::

一个与完全度量空间同胚的空间是完全度量的，因此这是拓扑性质。每个完备度量空间都是完全度量的，$(0, 1)$也是如此。完全度量空间的闭子空间也是完全度量的，由@thm:cmpl-closed-subspace可知。空间$\mathbb{Q}$是可度量的，但不是完全度量的（@prop:cplt-rationals）。

Baire性质是拓扑性的。一个集合在$X$中是开且稠密的，与选取的相容度量无关。因此@thm:baire-category得出以下结论。

::: corollary cor:cplt-baire (完全可度量的空间是巴拿赫空间。)
在完全度量空间中，每个可数个稠密开集的交集都是稠密的。
:::

::: lean cor:cplt-baire
:::

::: check chk:cplt-recall
1. 度量$|x - y|$在$(0, \infty)$上是完备的吗？该空间是完全可度量化的吗？
2. 一个度量空间具有一个不完整的兼容度量。它仍可以是完全可度量化的吗？
3. 为什么图形$\Gamma$是闭合的？为什么图形$1/x$在$(0, 1)$上的表现不足以使$(0, 1)$在两端都变得完整？
:::

---
title: 开集
---

本章中$(X, d)$是度量空间，球是指@def:ms-ball的开球$B(x, r) = \{ y \in X : d(x, y) < r \}$。

::: definition def:mtop-open-set (开集)
一个集合$U \subseteq X$是$X$的**开集**，当对每个$x \in U$，都存在一个半径$r > 0$，使得$B(x, r) \subseteq U$成立。我们此时也说$U$是$X$中的**开集**。
:::

::: lean def:mtop-open-set
:::

半径可能依赖于点。在$\mathbb{R}$中，区间$(0, 1)$是开区间：对于$x \in (0, 1)$，半径$r = \min(x, 1 - x)$成立。区间$[0, 1)$不是开区间，因为每个以$0$为中心的邻域$(-r, r)$都包含负数。短语“对每个$x \in U$”也使空集成为开集，因为它没有需要检验的点。

::: proposition prop:mtop-ball-open (开球是开集)
对每一个$x \in X$和$r > 0$，球$B(x, r)$都是一个开集。
:::

::: proof
设 $y \in B(x, r)$，并令 $s = r - d(x, y)$，其为正数。对于 $z \in B(y, s)$，三角不等式给出
$$ d(x, z) \le d(x, y) + d(y, z) < d(x, y) + s = r , $$
所以 $z \in B(x, r)$。因此 $B(y, s) \subseteq B(x, r)$（@fig:mtop-ball-is-open）。
:::

::: lean prop:mtop-ball-open
:::

::: figure fig:mtop-ball-is-open {fig=n3-mtop-ball-is-open width=0.5}
球 $B(y, s)$ 与 $s = r - d(x, y)$ 在球 $B(x, r)$ 内部。小球的点 $z$ 到 $x$ 的距离小于 $d(x, y) + s = r$。
:::

该证明仅使用三角不等式，因此在每个度量空间中都成立。图示是平面的情形，但证明并不依赖于图示。

## 并集和交集

::: theorem thm:mtop-open-set-algebra (开放集合的并集与交集)
1. 空集与$X$都是开集。
2. 任意一族开集的并是开集。
3. 有限个开集的交集是开集。
:::

::: proof
对第 1 部分：空集没有点，并且$X$中的每个球都包含在$X$中。对第 2 部分：设$x$属于一族开集$U_i$的并。那么对某个$i$有$x \in U_i$，并且某个球$B(x, r)$包含在$U_i$中，所以它也包含在这个并中。对第 3 部分：设$x$属于$U_1 \cap \dots \cap U_n$。对每个$k$，都有一个$r_k > 0$满足$B(x, r_k) \subseteq U_k$。半径$r = \min(r_1, \dots, r_n)$为正，并且$B(x, r)$包含在每个$U_k$中。
:::

::: lean thm:mtop-open-set-algebra
:::

“有限”很重要，因为无穷多个半径的最小值可能是 0。在$\mathbb{R}$中，开区间$(-1/n, 1/n)$的交集是$\{0\}$，它不是开集。由第2部分可知，每一个开球的并集都是开集。反之，每一个开集$U$都可以表示为球的并集：对每个$x \in U$选取一个球$B(x, r_x) \subseteq U$，则$U$就是这些球的并集。

::: example ex:mtop-open-sets (几类度量下的开集)
1. 在$\mathbb{R}^2$与$d_2$中，半平面$\{ x \in \mathbb{R}^2 : x_1 > 0 \}$是开放的：以$x$为中心、半径为$x_1$的球位于其中。同样地，在$d_1$与$d_\infty$中也成立，因为以$x$为中心、半径为$x_1$的球也位于该半平面内。
2. 在离散度量中，$B(x, 1) = \{x\}$。因此，每个单点集都是开集，每个集合都是其所有点的并集，因而也是开集。
3. 在$\mathbb{Z}$上的3进距离中，3的倍数构成球$B(0, 1)$，其半径为@ex:ms-ball-gallery。因此它们构成一个开集。同样地，每个类$a + 3^k\mathbb{Z}$也是开集。
4. 在$\ell^\infty$中，设$U$为满足$|x_k| < 1$的每一个$k$的序列集合。每个单独条件$|x_k| < 1$对应一个开集，但$U$不是开集。序列$x$满足$x_k = 1 - 1/k$，属于$U$。对每个$r > 0$，序列$y = x + \tfrac{r}{2} (1, 1, 1, \dots)$属于$B(x, r)$，且对所有足够大的$k$有$y_k > 1$，因此$y \notin U$。集合$U$是无限多个开集的交集。
:::

::: check chk:mtop-open-sets
1. 证明集合$\{ (x_1, x_2) : x_1 x_2 > 0 \}$在平面上是开集，而集合$\{ (x_1, x_2) : x_1 x_2 \ge 0 \}$不是。
2. 集合$\mathbb{Q}$中的有理数在$\mathbb{R}$中是否开？在$\mathbb{R}$中以离散度量是否开？
3. 在$\ell^\infty$中，证明具有$\sup_k |x_k| < 1$的序列集合是开集。
:::

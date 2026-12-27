---
title: 细三角形
---

对于$r \geq 0$，集合$A$的$r$邻域是$N_r(A) = \{ p : d(p, A) \leq r \}$。顶点为$x, y, z$的测地三角形由三条测地线$[x, y]$、$[y, z]$和$[z, x]$组成，这三条是它的边。

::: definition def:hypg-slim (瘦三角形)
设$\delta \geq 0$。常数为$\delta$的**细三角形**是这样的测地三角形：每条边都位于另外两条边的并集的$\delta$邻域内。
:::

::: definition def:hypg-hyperbolic (双曲空间)
如果测地度量空间的所有测地三角形都是常数为$\delta$的细三角形，那么称它是$\delta$-双曲的。如果它对某个$\delta \geq 0$是$\delta$-双曲的，那么称它为**格罗莫夫双曲空间**。
:::

由@prop:hypg-plane可知，平面$\mathbb{H}^2$是双曲的，$\delta = \log(1 + \sqrt2)$。有界空间是双曲的，其常数是它的直径。欧几里得平面不是双曲的。

::: example ex:hypg-tree (树)
设$T$是一棵边长为$1$的树。两点之间有唯一一条不折返的路径，它就是唯一的测地线。在三角形中，路径$[x, y]$和$[x, z]$有共同的初始部分$[x, m]$。从$y$经$m$到$z$的路径不折返，因此它就是$[y, z]$。所以每条边位于另外两条边的并集中，且$T$是$0$-双曲的。
:::

::: example ex:hypg-lattice (网格不是双曲的)
取生成元为$(1, 0)$和$(0, 1)$的$\mathbb{Z}^2$的凯莱图，顶点为$(0, 0)$、$(2n, 0)$、$(0, 2n)$。设从$(2n, 0)$到$(0, 2n)$的边经过$(2n, 2n)$。它的长度是$4n$，也就是两端之间的距离，因此它是测地线。它上面的点$(n, 2n)$到竖直轴上的边的距离为$n$，到另一条边的距离为$2n$。因此没有$\delta$对所有$n$都成立。
:::

在一个$\delta$-双曲空间中，具有$n \geq 3$条测地边的多边形的每条边都位于其余边的并集的$(n - 2)\delta$邻域内。这可由归纳法得到：一条对角线截出一个三角形，其两边是这条边和它的一条邻边。对于四边形，常数是$2\delta$。

## 格罗莫夫积

从同一点$o$出发的两条测地线会一起走多久？在树中，这个答案有公式。

::: definition def:hypg-gromov-product (格罗莫夫积)
设$X$是度量空间，$o, y, z \in X$。**$y$与$z$在$o$处的格罗莫夫积**是
$$ (y \mid z)_o = \tfrac12 \bigl( d(o, y) + d(o, z) - d(y, z) \bigr) . $$
:::

由三角不等式$0 \leq (y \mid z)_o \leq \min(d(o, y), d(o, z))$，且$(o \mid z)_y + (y \mid z)_o = d(o, y)$。所以每个三角形都有一个三脚架，其端点间的三个距离与三角形相同：三条腿的长度为$(y \mid z)_o$、$(o \mid z)_y$和$(o \mid y)_z$（@fig:hypg-product）。在树中，这个三角形就是这个三脚架，而$(y \mid z)_o$是$[o, y]$与$[o, z]$的公共部分的长度。

::: figure fig:hypg-product {fig=g17-hypg-product width=1.0}
（a）圆盘模型中的一个三角形。三个标记点把边分成格罗莫夫积的长度。（b）端点间距离相同的三脚架。
:::

::: example ex:hypg-words (词的公共开头)
在自由群$F(a, b)$中，设$g = ab^2a$、$h = ab^{-1}a$和$k = ab^2b$，都是约化词。凯莱图是一棵树。所以$(g \mid h)_1 = 1$，其中公共开头$a$的长度等于$(g \mid k)_1 = 3$的长度，对$ab^2$也成立。作为检验，$g^{-1}k = a^{-1}b$给出$\frac12(4 + 4 - 2) = 3$。
:::

::: lemma lem:hypg-product (乘积与距离)
设$X$是$\delta$-双曲的，且$o, y, z \in X$。

1. $(y \mid z)_o \leq d(o, [y, z]) \leq (y \mid z)_o + 2\delta$.
2. 如果$p \in [o, y]$和$q \in [o, z]$到$o$的距离都是$t \leq (y \mid z)_o$，则$d(p, q) \leq 4\delta$。
:::

::: proof
1. 设$p \in [y, z]$。则$d(o, y) \leq d(o, p) + d(p, y)$且$d(o, z) \leq d(o, p) + d(p, z)$。两式相加得$(y \mid z)_o \leq d(o, p)$。边$[y, z]$是它到$[o, y]$距离不超过$\delta$的闭部分与到$[o, z]$距离不超过$\delta$的闭部分的并集。第一部分包含$y$，第二部分包含$z$，且$[y, z]$连通。所以存在$p \in [y, z]$以及点$u \in [o, y]$、$v \in [o, z]$，满足$d(p, u) \leq \delta$且$d(p, v) \leq \delta$。现在
$$ d(y, z) = d(y, p) + d(p, z) \leq d(y, u) + d(v, z) + 2\delta \leq d(o, y) + d(o, z) - 2d(o, p) + 4\delta , $$
因为$d(y, u) = d(o, y) - d(o, u)$，且$d(o, u) \geq d(o, p) - \delta$，$v$也一样。所以$d(o, p) \leq (y \mid z)_o + 2\delta$。

2. 同样地，某些$p_0 \in [o, y]$在$\delta$附近，且位于$q_0 \in [o, z]$的一个点以及$[y, z]$的一个点处。设$e_1 = d(o, p_0) + d(p_0, z) - d(o, z)$和$e_2 = d(y, p_0) + d(p_0, z) - d(y, z)$。二者都在$[0, 2\delta]$中，且$2(y \mid z)_o = 2d(o, p_0) - e_1 + e_2$。因此$\lvert d(o, p_0) - (y \mid z)_o \rvert \leq \delta$。

设 $t > d(o, p_0)$。则 $a = d(p, p_0) = t - d(o, p_0) \leq \delta$，且 $\lvert d(o, q_0) - t \rvert \leq \delta + a$。所以 $d(p, q) \leq d(p, p_0) + d(p_0, q_0) + d(q_0, q) \leq a + \delta + \delta + a \leq 4\delta$。

设$t \leq d(o, p_0)$。在三角形$o, p_0, q_0$中，点$p$到$[o, q_0]$上某点$u$或到$[p_0, q_0]$的距离不超过$\delta$。如果$u \in [o, q_0]$，那么$\lvert d(o, u) - t \rvert \leq \delta$且$d(p, q) \leq 2\delta$。如果$u \in [p_0, q_0]$，设$a = d(p, p_0)$和$b = d(p, q_0)$。则$a + b \leq 2\delta + d(p_0, q_0) \leq 3\delta$且$d(q_0, q) = \lvert d(o, q_0) - t \rvert \leq a + \delta$。所以$d(p, q) \leq b + a + \delta \leq 4\delta$。
:::

## 一个有四个点的条件

::: proposition prop:hypg-four-points (四点的条件)
设$X$为一个度量空间，且$\eta \geq 0$。考虑不等式
$$ (x \mid z)_o \geq \min\bigl( (x \mid y)_o, (y \mid z)_o \bigr) - \eta . $$ {#eq:hypg-four-points}

1. 如果$X$是$\delta$-双曲的，那么对所有$o, x, y, z \in X$，@eq:hypg-four-points以$\eta = 3\delta$成立。
2. 如果$X$是测地的，且对所有$o, x, y, z \in X$，@eq:hypg-four-points以$\eta$成立，那么$X$是$4\eta$-双曲的。
:::

::: proof
1. 由@lem:hypg-product，存在$p \in [x, z]$满足$d(o, p) \leq (x \mid z)_o + 2\delta$。它到$[x, y]$上某点$w$或到$[y, z]$的距离不超过$\delta$。于是$d(o, w) \leq (x \mid z)_o + 3\delta$，且由同一引理，$d(o, w)$至少为$(x \mid y)_o$或至少为$(y \mid z)_o$。

2. 设$p$位于三角形$x, y, z$的边$[x, y]$上。由于$(y \mid z)_x + (x \mid z)_y = d(x, y)$，得$d(x, p) \leq (y \mid z)_x$或$d(y, p) \leq (x \mid z)_y$。两种情形相同，故设$t = d(x, p) \leq (y \mid z)_x$。设$q \in [x, z]$到$x$的距离为$t$。则有$(p \mid y)_x = t$和$(z \mid q)_x = t$。我们两次使用$x$处的不等式：
$$ (y \mid q)_x \geq \min\bigl( (y \mid z)_x, t \bigr) - \eta = t - \eta , \qquad (p \mid q)_x \geq \min\bigl( t, (y \mid q)_x \bigr) - \eta \geq t - 2\eta . $$
但 $(p \mid q)_x = t - \frac12 d(p, q)$。所以 $d(p, q) \leq 4\eta$。
:::

这个条件具有无基点的形式。如果我们把@eq:hypg-four-points中的乘积定义代入，并重新命名这些点，就得到
$$ d(x, y) + d(z, t) \leq \max\bigl( d(x, z) + d(y, t), \; d(x, t) + d(y, z) \bigr) + 2\eta \qquad \text{for all } x, y, z, t . $$ {#eq:hypg-four-sums}
四个点有三种方式分成两对，从而得到三个距离和。所以最小的$\eta$等于最大和与第二大和之差的最大可能值的一半。在树中，两个最大的和总是相等。第4.9节计算有限度量空间的$\eta$。在本章中，“$\delta$-双曲”总是指细三角形，此时@eq:hypg-four-points以$3\delta$成立。

::: check chk:hypg-slim
1. 在$\mathbb{Z}^2$中计算$(g \mid h)_1$，当$g = (n, 0)$和$h = (0, n)$时，以及当$g = (n, n)$和$h = (n, 0)$时。
2. $\mathbb{Z}^2$中的四个点$(0, 0), (n, 0), (0, n), (n, n)$：@eq:hypg-four-sums的三个和是多少？它们需要多大的$\eta$？
3. 周长为$1$的圆是双曲的吗？把周长为$1, 2, 3, \dots$的圆在一个公共点连接起来，得到的是双曲空间吗？
:::

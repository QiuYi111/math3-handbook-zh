---
title: 初步应用
---

本节推出贝尔纲定理的三个推论。

## 没有孤立点的完备空间

::: proposition prop:baire-perfect-uncountable (没有孤立点的完备空间)
设$X$是非空完备度量空间，其中没有孤立点。则$X$不可数。
:::

::: proof
假设$X$可数，比如$X = \{ a_1, a_2, a_3, \dots \}$；若$X$有限，就取有限列表。每个集合$\{a_n\}$都无处稠密，因为$a_n$不是孤立点（@ex:baire-nowhere-dense，第6部分）。所以$X$是可数个无处稠密集的并，即在自身中是第一纲的。这与@cor:baire-category的第2部分矛盾。
:::

::: lean prop:baire-perfect-uncountable
:::

这是用纲的语言表达的@sec:cmpl-nested中的论证。取$X = \mathbb{R}$就再次证明了$\mathbb{R}$不可数。康托尔集在$\mathbb{R}$中是闭集，因此完备，而且没有孤立点。点$x$属于集合$C$，它的小数三进制数字是$0$和$2$（@prop:cpt-cantor-digits）。把第$n$个数字改一下，就得到集合$C$中的一点，它与$x$的距离为$2 \cdot 3^{-n}$。因此这个命题再次证明了$C$不可数。

## 有理数不是 G-δ 集

::: proposition prop:baire-rationals (有理数不是 G-δ 集)
集合$\mathbb{Q}$不是$\mathbb{R}$的$G_\delta$集。因此，无理数集不是$\mathbb{R}$的$F_\sigma$集。
:::

::: proof
假设$\mathbb{Q} = \bigcap_n U_n$，其中每个$U_n$在$\mathbb{R}$中是开集。每个$U_n$包含$\mathbb{Q}$，因此稠密。对每个有理数$q$，集合$V_q = \mathbb{R} \setminus \{q\}$是开集且稠密。所有$U_n$和所有$V_q$构成可数个开集，它们的交是
$$ \bigcap_n U_n \cap \bigcap_{q \in \mathbb{Q}} V_q = \mathbb{Q} \setminus \mathbb{Q} = \varnothing . $$
这与@thm:baire-category矛盾，因为$\mathbb{R}$完备。第二个结论取补集即得。
:::

::: lean prop:baire-rationals
:::

同样的证明表明，没有孤立点的非空完备空间的可数稠密子集绝不是$G_\delta$集。有理数是第一纲的$F_\sigma$集，无理数是余集型的$G_\delta$集。@sec:baire-meagre中的这两类集合表现不同。

## 连续点

设$f \colon X \to Y$是度量空间之间的映射。我们证明，使$f$连续的点集是$G_\delta$集。思路是在每一点处衡量$f$在它附近的变化有多大。这里只需用到变化小于$1/n$的点集。

::: theorem thm:baire-continuity-points (连续点集是 G-δ 集)
设$f \colon X \to Y$是两个度量空间之间的映射。对于$n \ge 1$，设$G_n$为满足某些$r > 0$的点$x \in X$的集合。
$$ d(f(y), f(z)) < \tfrac1n \qquad \text{for all } y, z \in B(x, r) . $$ {#eq:baire-small-variation}
则每个$G_n$都是开集，而$f$在$x$处连续恰好当$x \in \bigcap_n G_n$。特别地，$f$的连续点集是$X$的$G_\delta$集。
:::

::: proof
设$x \in G_n$，其中$r$如@eq:baire-small-variation所示，并设$x' \in B(x, r)$。由三角不等式，球$B(x', r - d(x, x'))$包含于$B(x, r)$，所以在点$x'$处@eq:baire-small-variation对半径$r - d(x, x')$成立。因此$B(x, r) \subseteq G_n$，且$G_n$是开集。

设$f$在$x$处连续，并设$n \ge 1$。存在$r > 0$，使得对$y \in B(x, r)$有$d(f(y), f(x)) < \tfrac{1}{2n}$。对$y, z \in B(x, r)$，三角不等式给出$d(f(y), f(z)) < \tfrac1n$。所以对每个$n$都有$x \in G_n$。

反过来，设$x \in \bigcap_n G_n$，并设$\varepsilon > 0$。取$n$满足$\tfrac1n < \varepsilon$，按@eq:baire-small-variation取$r$。由$z = x$可得，对$y \in B(x, r)$有$d(f(y), f(x)) < \varepsilon$。所以$f$在$x$处连续。
:::

::: lean thm:baire-continuity-points
:::

这个证明没有用到贝尔定理，结论在每个度量空间中都成立。取补集可得关于不连续点的结论：不连续点构成$F_\sigma$集，即闭集$X \setminus G_n$的并。

::: example ex:baire-continuity-sets (连续点集)
1. 狄利克雷函数$\mathbf{1}_{\mathbb{Q}}$在任何点都不连续（@prop:cont-dirichlet）。每个球中都既有有理点，又有无理点，取值分别为$1$和$0$。所以对每个$n \ge 1$有$G_n = \varnothing$，连续点集是$\varnothing$。
2. 设$\mathbf{1}_C$在康托尔集$C$上取值为$1$，其他点取值为$0$。它在开集$\mathbb{R} \setminus C$的每一点都连续，因为在该点附近函数值为$0$。它在$C$的点处不连续，因为以该点为中心的每个球都包含一个长度为$C$的空隙（@fig:baire-cantor-nowhere-dense）。所以它的不连续点集是闭集$C$。
3. 托梅函数$T$在既约分数$p/q$处取值为$1/q$，在无理点处取值为$0$。它恰好在无理点处连续（@prop:cont-thomae）。所以它的连续点集是无理数集这个$G_\delta$集。
:::

@fig:baire-thomae说明了为什么托梅函数在无理点$x$处连续。在区间$[0, 1]$上，它的图像只有有限个点位于直线$y = \tfrac18$之上。所以存在$x$附近的一个区间，其中没有这些点的横坐标，且在这个区间上$0 \le T < \tfrac18$。把$\tfrac18$换成任何$\varepsilon$，结论同样成立。

::: figure fig:baire-thomae {fig=n3-baire-thomae width=0.6}
托梅函数在$[0, 1]$上的图像：既约分数$q \le 30$对应点$(p/q, 1/q)$。只有$q \le 7$的$19$个点位于虚线$y = \tfrac18$上方，所以在每个无理点附近，函数值都低于$\tfrac18$。
:::

函数能否反过来，恰好在有理点处连续？定理和@prop:baire-rationals都说不能。

::: corollary cor:baire-no-rational-continuity (没有函数恰好在有理点处连续)
不存在映射$f \colon \mathbb{R} \to Y$（到任意度量空间$Y$）恰好在每个有理点连续、在每个无理点不连续。
:::

::: proof
对这样的映射，连续点集将是$\mathbb{Q}$。由@thm:baire-continuity-points，它是$G_\delta$集，而由@prop:baire-rationals，$\mathbb{Q}$不是。
:::

::: lean cor:baire-no-rational-continuity
:::

N1 把这个作为@exr:cont-thomae-volterra提出。维托·沃尔泰拉在1881年用另一种方法解决了它，那时贝尔定理还没有出现 [@oconnor2013v]。该定理给出了更多。如果$f \colon \mathbb{R} \to Y$在稠密集$D$的每一点都连续，那么它的连续点集$\bigcap_n G_n$是稠密的$G_\delta$集，因此是余集型的，并且不可数（@exr:baire-dense-g-delta）。

::: check chk:baire-first-uses
1. 集合$\{ 0 \} \cup \{ 1/n : n \ge 1 \}$配备$\mathbb{R}$的距离，是没有孤立点的完备空间吗？
2. 求函数$f(x) = 0$的@thm:baire-continuity-points的集合$G_1$和$G_2$，其中$x < 0$，以及$f(x) = 1$，其中$x \ge 0$。
3. 集合$\mathbb{Z}$是$\mathbb{R}$中的$G_\delta$集吗？
:::

---
title: 乘积
---

平面是连通的，每个$\mathbb{R}^n$也是连通的。原因在于乘积空间的一个性质，该性质对任意一族连通空间在@def:spq-product的乘积拓扑下均成立。

::: theorem thm:tcon-products (连通空间的乘积)
设$(X_i)_{i \in I}$为连通空间。则$\prod_i X_i$为连通空间。
:::

::: proof
如果某些$X_i$为空，那么乘积是空且连通的。否则令$X = \prod_i X_i$。

*两个因子。* 固定$b \in X_2$。对$x \in X_1$，集合$T_x = (X_1 \times \{ b \}) \cup (\{ x \} \times X_2)$是两个在$(x, b)$处相交的连通集的并。每个集合同胚于一个因子，因为映射$y \mapsto (x, y)$是嵌入。因此由@thm:tcon-union，$T_x$是连通的。所有集合$T_x$都包含直线$X_1 \times \{ b \}$，它们的并是$X_1 \times X_2$。因此$X_1 \times X_2$是连通的。由归纳法，每个有限乘积都是连通的。

*任意一族。* 固定一点$a \in X$。对有限集$F \subseteq I$，令$X_F$为所有满足如下条件的点$x \in X$组成的集合：对每个$i \notin F$，都有$x_i = a_i$。这是$\prod_{i \in F} X_i$的同胚副本，因此是连通的，并且包含$a$。由@thm:tcon-union，所有集合$X_F$的并$D$是连通的。基本开集$\prod_i U_i$只限制有限集$F$中的坐标，并且与$X_F$相交，因此也与$D$相交。所以$D$在$X$中稠密，由@thm:tcon-closure，$X = \overline{D}$是连通的。
:::

::: lean thm:tcon-products
:::

最后一步使用了积拓扑：基本开集仅限制有限多个坐标。在@def:spq-box中的盒拓扑中，这一点不成立，因此该定理也不成立。

::: proposition prop:tcon-box (盒拓扑)
带有盒拓扑的空间$\mathbb{R}^\omega$不连通。
:::

::: proof
设$U$为有界序列的集合，$V$为无界序列的集合。它们互不相交、非空且覆盖$\mathbb{R}^\omega$。对于$x \in \mathbb{R}^\omega$，盒子$B = \prod_n (x_n - 1, x_n + 1)$是开集。每个$y \in B$都有$\lvert y_n - x_n \rvert < 1$对所有$n$成立，因此$y$有界当且仅当$x$有界。所以$B \subseteq U$当$x \in U$，且$B \subseteq V$当$x \in V$，且$U$与$V$都是开集。
:::

在积拓扑中，相同的集合不是开集：关于$0$的基本开集包含无界序列，因为它让除有限多个坐标外的所有坐标都自由。

::: check chk:tcon-products
1. 证明西尔宾斯基空间与$[0, 1]$的乘积是连通的。
2. $X \times Y$在$X$连通且$Y$是有两个点的离散空间时是否连通？
3. 证明：从某一项起全为$0$的序列组成的集合，在带有积拓扑的$\mathbb{R}^\omega$中稠密，但在盒拓扑下不稠密。
:::

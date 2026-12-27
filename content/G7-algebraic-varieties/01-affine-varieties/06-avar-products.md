---
title: 乘积
---

平面是两条直线的乘积。对于代数簇$X \subseteq \mathbb{A}^n$和$Y \subseteq \mathbb{A}^m$，点对集合$X \times Y$位于$\mathbb{A}^{n + m}$中，且它本身也是一个代数簇。

## 乘积及其环

::: definition def:avar-product (代数簇的乘积)
设$X \subseteq \mathbb{A}^n$和$Y \subseteq \mathbb{A}^m$是仿射簇。**簇的乘积**$X \times Y$是满足$p \in X$和$q \in Y$的点$(p, q) \in \mathbb{A}^{n + m}$的集合，带$\mathbb{A}^{n + m}$的扎里斯基拓扑。
:::

::: lean def:avar-product
:::

设$x_1, \dots, x_n$是$\mathbb{A}^n$的坐标，$y_1, \dots, y_m$是$\mathbb{A}^m$的坐标。集合$X \times Y$在$\mathbb{A}^{n + m}$中是闭集：它是$I(X)$中的多项式看作$x_i$的函数，以及$I(Y)$中的多项式看作$y_j$的函数，这两者的零点集。到$X$和到$Y$的投影都是多项式映射。从代数簇$Z$到$X \times Y$的多项式映射，等同于一对多项式映射$Z \to X$和$Z \to Y$，因为它的坐标就是这两个映射的坐标。

哪些函数定义在$X \times Y$上？由$f \in k[X]$和$g \in k[Y]$可得函数$(p, q) \mapsto f(p)g(q)$。这样的函数之和构成所有多项式函数，因为$x_i$与$y_j$中的一个单项式等于$x_i$中的一个单项式乘以$y_j$中的一个单项式。这些和构成张量积。

::: proposition prop:avar-product-ring (乘积的坐标环) {lean="none: Mathlib has no coordinate ring of a product of affine varieties as sets of points, so the isomorphism with the tensor product has no statement there"}
设$X$和$Y$为仿射簇。存在一个$k$-代数同构
$$ \tau : k[X] \otimes_k k[Y] \to k[X \times Y] , \qquad \tau(f \otimes g)(p, q) = f(p)\,g(q) . $$ {#eq:avar-product-ring}
:::

::: proof
两个投影给出$k$-代数同态$k[X] \to k[X \times Y]$和$k[Y] \to k[X \times Y]$。由A6，@thm:tnsm-algebra可知，恰有一个$k$-代数同态$\tau$，把$f \otimes g$映为$f$和$g$的像的乘积。它是满射，因为$k[X \times Y]$由坐标函数$x_i = \tau(x_i \otimes 1)$和$y_j = \tau(1 \otimes y_j)$生成。$\tau$是单射这一点见@exr:avar-product-ring。
:::

因此$k[X] \otimes_k k[Y]$是一个函数环，且除了$0$之外没有幂零元。

## 不可约簇的乘积

::: theorem thm:avar-product (积不可约簇）{lean="none: Mathlib 中未包含仿射簇在 k^(n+m) 的扎里斯基拓扑下的积的不可约性}), which is not the product topology"}
设$X$和$Y$是不可约仿射簇。则$X \times Y$不可约。
:::

::: proof
乘积非空。设$X \times Y = Z_1 \cup Z_2$，其闭子集为$Z_1$和$Z_2$。

1. *$X$的每个副本都落在两个集合之一中。* 设$q \in Y$。映射$X \to X \times Y$，$p \mapsto (p, q)$，是多项式映射，所以连续。因此$X$是闭集$\{p : (p, q) \in Z_1\}$与$\{p : (p, q) \in Z_2\}$的并。由于$X$不可约，其中一个等于$X$。所以$X \times \{q\} \subseteq Z_1$或$X \times \{q\} \subseteq Z_2$。
2. 每种类型的点$q$构成一个闭集。对于$i = 1, 2$，令$Y_i = \{ q \in Y : X \times \{q\} \subseteq Z_i \}$。则
$$ Y_i = \bigcap_{p \in X} \{ q \in Y : (p, q) \in Z_i \} . $$
对于固定的$p$，映射$Y \to X \times Y$、$q \mapsto (p, q)$是连续的。因此，每个交集中的集合都是闭集，且$Y_i$是闭集。
3. 一类就够了。由第1步，$Y = Y_1 \cup Y_2$。因为$Y$不可约，所以对某个$i$有$Y = Y_i$。于是$X \times Y \subseteq Z_i$。
:::

::: corollary cor:avar-tensor-domain (整环的张量积) {lean="none: Mathlib does not have that the tensor product of two finitely generated domains over an algebraically closed field is a domain"}
设$A$和$B$是有限生成的$k$-代数，且为整环，其中$k$是代数闭域。则$A \otimes_k B$是整环。
:::

::: proof
如同@sec:avar-maps，有仿射簇$X$和$Y$的$A \cong k[X]$和$B \cong k[Y]$，由@thm:avar-dictionary可知它们是不可约的。由@prop:avar-product-ring和@thm:avar-product，$A \otimes_k B \cong k[X \times Y]$是整环。
:::

该推论在$\mathbb{R}$上不成立：环$\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$同构于$\mathbb{C} \times \mathbb{C}$（A6，@prop:tnsm-cc），因此它含有零因子。

如果$X$和$Y$可约，且分量分别为$X_i$和$Y_j$，则$X \times Y$是闭集$X_i \times Y_j$的并集。由该定理，这些闭集不可约，而且互不包含。所以它们是$X \times Y$的分量。

## 乘积的拓扑

两个拓扑空间的乘积上有乘积拓扑，其中满足$U$和$W$的开集的$U \times W$构成一个基（G1，@def:spq-product）。$X \times Y$上的扎里斯基拓扑包含这些集合，因为$U \times W$是投影下$U$与$W$的原像的交。所以它比乘积拓扑更细。对$\mathbb{A}^2 = \mathbb{A}^1 \times \mathbb{A}^1$来说，它严格更细。

$\mathbb{A}^1$的非空开集是去掉有限多个点的直线。所以乘积拓扑的一个基本开集$U \times W$是去掉有限多条竖直线和水平线的平面。对角线$\Delta = V(x - y) \subseteq \mathbb{A}^2$在扎里斯基拓扑中是闭集。如果它在乘积拓扑中是闭集，那么在$\Delta$外每个点的周围都有一个不含$\Delta$的集合$U \times W$。@fig:avar-product说明了会发生什么，@exr:avar-diagonal求出了乘积拓扑的所有闭集。

::: figure fig:avar-product {fig=g7-avar-product width=0.95}
左图：对角线$x = y$及其外的一点$p$。右图：乘积拓扑中包含$p$的一个基本开集，是去掉虚线部分的整个平面。它只漏掉对角线上的有限多个点（空心点）。
:::

对角线对每个代数簇$X \subseteq \mathbb{A}^n$都很有用。集合$\Delta_X = \{(p, p)\} \subseteq X \times X$是闭集，满足方程$x_i = y_i$。拓扑空间是 Hausdorff 的，当且仅当其对角线在乘积拓扑中是闭集（G1，@exr:spq-hausdorff-product）。这里$X$很少是 Hausdorff 的，但它的对角线在更细的拓扑中是闭集。

::: proposition prop:avar-agree (在稠密集上相等的映射) {lean="none: Mathlib has no polynomial maps between affine varieties as sets of points with the Zariski topology, so the closed set where two maps agree has no statement there"}
设$\varphi, \psi : X \to Y$为多项式映射。点集$p \in X$满足$\varphi(p) = \psi(p)$在$X$中是闭集。因此，若$\varphi$与$\psi$在$X$的一个稠密集上相等，则$\varphi = \psi$。
:::

::: proof
从$X$到$Y \times Y$的映射$p \mapsto (\varphi(p), \psi(p))$是多项式映射，该集合是闭集$\Delta_Y$的原像。一个稠密子集的闭包是$X$。
:::

::: check chk:avar-products
1. 求$V(xy) \times \mathbb{A}^1$的坐标环及其连通分支。
2. 设$Z \subseteq X$和$W \subseteq Y$为闭集。$Z \times W$在$X \times Y$的积拓扑中是闭集吗？
3. 多项式$x^2 - y^3$在$k[x, y]$中不可约。这说明$k[x, y]/(x^2 - y^3) \otimes_k k[z, w]/(z^2 - w^3)$是一个整环。
:::

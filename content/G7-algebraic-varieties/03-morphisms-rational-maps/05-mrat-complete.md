---
title: 射影簇是完备的
---

## 紧性的替代

在扎里斯基拓扑中，每个簇都按开覆盖意义紧致，甚至$\mathbb{A}^1$也如此。所以这一概念不能把$\mathbb{A}^1$与$\mathbb{P}^1$区分开。拓扑学对紧空间还有另一种刻画：$K$紧致，当且仅当对每个空间$Y$，投影$K \times Y \to Y$把闭集映成闭集。这一刻画适用于簇。

::: definition def:mrat-complete (完备簇) {lean="none: Mathlib has no product of quasi-projective varieties with its Zariski topology, which the definition of a complete variety needs"}
若对每个拟射影簇$Y$，投影$X \times Y \to Y$都把闭集映成闭集，就称拟射影簇$X$为**完备簇**。
:::

直线$\mathbb{A}^1$并不完整。双曲线$xy = 1$在$\mathbb{A}^1 \times \mathbb{A}^1$中是闭集，而它在$(x, y) \mapsto y$下的像$\mathbb{A}^1 \setminus \{ 0 \}$不是闭集。双曲线上位于$y = 0$处的点缺失了，因为它去了无穷远处。在$\mathbb{P}^1 \times \mathbb{A}^1$中，这个点存在（@fig:mrat-elimination）。方程变为$xy = x_0$，而在$y = 0$上它有解$[x_0 : x] = [0 : 1]$。

::: figure fig:mrat-elimination {fig=g7-mrat-elimination width=0.95}
直线上坐标为$y$的两个闭集，以及它们在直线上的像。左图是位于$\mathbb{C}$上方的抛物线$y = x^2 - 1$，对实数$x$画出，它到达直线上的每一个点。右图是$\mathbb{A}^1 \times \mathbb{A}^1$中的双曲线$xy = 1$，它没有到达点$0$。箭头指出缺失的点在哪里：在无穷远处。
:::

## 定理

::: theorem thm:mrat-complete (射影簇是完备的) {lean="none: Mathlib has no product of quasi-projective varieties and no elimination theory, which the main theorem of elimination needs"}
设$X$是射影簇，$Y$是拟射影簇。若$Z \subseteq X \times Y$是闭集，则它在投影$X \times Y \to Y$下的像在$Y$中是闭集。
:::

::: proof
*化简。* 设$X \subseteq \mathbb{P}^n$。则$X \times Y$在$\mathbb{P}^n \times Y$中是闭集，因此可以假设$X = \mathbb{P}^n$。$Y$的子集是闭集，当且仅当它与开覆盖中每个集合的交集都是闭集。所以由@prop:mrat-affine-basis可以假设$Y$是某个$\mathbb{A}^m$的闭子集。于是$Z$是$\mathbb{P}^n \times Y$中多项式
$$ F_1(x, y), \dots, F_r(x, y) , \qquad F_j \text{ homogeneous of degree } d_j \text{ in } x = (x_0, \dots, x_n) , $$
在$k[Y]$中的系数。这是@prop:mrat-product的第四部分，根据希尔伯特基定理，有限个方程就足够了。

*像外的一点。* 取$q \in Y$。这些型$F_1(x, q), \dots, F_r(x, q)$在$S = k[x_0, \dots, x_n]$中，在$\mathbb{P}^n$中有公共零点，当且仅当$q$在像中。由射影零点定理（@thm:pvar-nullstellensatz），$q$*不*在像中，当且仅当对某个$d$
$$ S_d \subseteq \bigl( F_1(x, q), \dots, F_r(x, q) \bigr) . $$ {#eq:mrat-all-forms}
对于$d \ge 0$，设$W_d \subseteq Y$为点集$q$，满足@eq:mrat-all-forms。图像的补集是所有$W_d$的并集。因此，只需证明每个$W_d$是开集。

*矩阵的秩。* 该理想在@eq:mrat-all-forms中次数为$d$的部分，由乘积$x^\alpha F_j(x, q)$张成，其中$x^\alpha$是次数为$d - d_j$的单项式。把这些乘积的系数写成矩阵$A_d(q)$的各行，每一列对应一个次数为$d$的单项式。矩阵的元素是$k[Y]$中的函数。点$q$属于$W_d$，当且仅当这些行张成$S_d$，也就是$A_d(q)$的秩为$N = \dim S_d$。这意味着$A_d(q)$的某个$N \times N$阶子式不为$0$。每个子式属于$k[Y]$，因此$W_d$是若干主开集的并集。
:::

::: example ex:mrat-rank-matrix (两个线性形式的矩阵)
设$X = \mathbb{P}^1$和$Y = \mathbb{A}^1$在坐标$y$下，且设$Z$由$F_1 = yx_0 - x_1$和$F_2 = x_0 - yx_1$给出。对于$d = 1$，矩阵的行是$F_1$和$F_2$在$x_0$和$x_1$处的系数：
$$ A_1(y) = \begin{pmatrix} y & -1 \\ 1 & -y \end{pmatrix} , \qquad \det A_1(y) = 1 - y^2 . $$
所以 $W_1$ 是开集 $y^2 \ne 1$。对于$y = \pm 1$，这些型有公共零点$[1 : y]$。因此$Z$的像是$\{ 1, -1 \}$，即行列式的零点集。
:::

该证明是一种消元法。像集是所有矩阵 $A_d$ 的所有 $N \times N$ 阶子式的公共零点集。当 $n = 1$ 且有两个形式 $F$ 和 $G$ 时，一个矩阵就够了。它就是 Sylvester 矩阵，其行列式是结式（@exr:mrat-resultant）。

## 后果

::: corollary cor:mrat-image (射影簇的像) {lean="none: Mathlib has no completeness of projective varieties, so the closed image of a projective variety has no statement there"}
设$X$是射影簇，$\varphi : X \to Y$是到拟射影簇的态射。则$\varphi(X)$在$Y$中是闭集。
:::

::: proof
$\varphi$的图形在$X \times Y$中被@prop:mrat-graph封闭，而$\varphi(X)$是其在$Y$中的像。
:::

::: corollary cor:mrat-constant (射影簇上的正则函数) {lean="none: Mathlib has no regular functions on projective varieties and no completeness theorem, so their constancy has no statement there"}
设$X$为一个射影簇，且$f \in \mathcal{O}_X(X)$。若$X$是不可约的，或仅是连通的，则$f$为常数。一般情况下，$f$在$X$的每个连通分支上为常数。
:::

::: proof
将 $f$ 视为一个态射 $X \to \mathbb{A}^1 \subseteq \mathbb{P}^1$。由 @cor:mrat-image 知，其像在 $\mathbb{P}^1$ 中是闭集，且不包含无穷远点。$\mathbb{P}^1$ 的闭子集除了 $\mathbb{P}^1$ 之外都是有限的，因此像集是有限的。若 $X$ 是连通的，则像也是连通的，故为一个点。不可约空间是连通的。对于最后一条陈述，将其应用于连通分量。每个连通分量是若干个有限个不可约分量的并集，因此在 $X$ 中是闭集且是射影的。
:::

::: corollary cor:mrat-affine-projective (仿射与射影) {lean="none: Mathlib has no completeness of projective varieties and no morphisms to affine varieties as sets of points, so this corollary has no statement there"}
从不可约射影簇到仿射簇的态射是常数。一个既是射影又是仿射的准射影簇是有限点集。
:::

::: proof
形态的坐标是正则函数，因此它们是常数，由@cor:mrat-constant可知。对于第二部分，将第一部分应用于仿射变种中每个不可约分量的包含关系。
:::

::: check chk:mrat-complete
1. 集合$\{ ([x_0 : x_1], y) : x_1y = x_0 \} \subseteq \mathbb{P}^1 \times \mathbb{A}^1$是闭集。它在$\mathbb{A}^1$中的像是什么？
2. 对于哪些$(a, b, c, e) \in \mathbb{A}^4$，线性形式$as + bt$和$cs + et$在$\mathbb{P}^1$中有一个公共零点？证明的矩阵$A_1$是什么？
3. 给出一个在射影变种$\{ [1 : 0], [0 : 1] \} \subseteq \mathbb{P}^1$上非常数的正则函数。
:::

---
title: 块三角矩阵
---

如果基从子空间的一个基开始，那么$T$的矩阵中会显示一个零块，对应不变子空间。本节中$V$的维数是$n$，$U$是维数为$m$的子空间，且$0 < m < n$。我们取$U$的一个基$u_1, \dots, u_m$，并把它扩充为$V$的基$\mathcal{B} = (u_1, \dots, u_m, w_1, \dots, w_{n-m})$。设$W = \operatorname{span}(w_1, \dots, w_{n-m})$，它是$U$的一个补空间。

::: theorem thm:inv-block-triangular (不变子空间与分块) {lean="none: Mathlib has block triangular matrices, but not the link between an invariant subspace and the blocks of the matrix in an adapted basis"}
1. $U$在$T$下不变，当且仅当
$$ [T]_{\mathcal{B}} = \begin{bmatrix} A & B \\ 0 & D \end{bmatrix} $$ {#eq:inv-block}
其中$A$的大小为$m \times m$，$D$的大小为$(n - m) \times (n - m)$，零块的大小为$(n - m) \times m$。那么$A$是$T|_U$在基$u_1, \dots, u_m$下的矩阵。
2. $U$和$W$都在$T$下不变，当且仅当还满足$B = 0$。此时$D$是$T|_W$在基$w_1, \dots, w_{n-m}$下的矩阵。
:::

::: proof
1. $[T]_{\mathcal{B}}$的第$j$列是第$j$个基向量的像的坐标（A1，@def:matrix-of-map）。基下的坐标是唯一的，所以一个向量属于$U$，当且仅当它的最后$n - m$个坐标都是$0$。因此，前$m$列的最后$n - m$个位置全为零，当且仅当每个$Tu_j$都属于$U$，而这成立当且仅当$U$不变。此时$Tu_j = a_{1j} u_1 + \dots + a_{mj} u_m$，它说明$A$的第$j$列是$T|_U(u_j)$的坐标。

2. 同样，最后$n - m$列的前$m$个位置全为零，当且仅当每个$Tw_j$都属于$W$。
:::

@fig:inv-block-shape展示了形状。有几个不变子空间和$V = V_1 \oplus \dots \oplus V_k$，相同的证明得到一个块对角矩阵，其中$T|_{V_j}$的矩阵作为第$j$块。开篇的例子是情形$\mathbb{R}^3 = (\text{plane}) \oplus (\text{line})$。

::: figure fig:inv-block-shape {fig=a2-inv-block-shape width=0.95}
(a) $T$在以$U$的一组基开头的基下的矩阵。前$m$列是$u_1, \dots, u_m$中向量的像，因此它们在第$A$块下方全为零。(b) 在平面中，$U$是特征向量组成的一条直线：$Tu$停留在$U$上，而$Tw = bu + dw$会离开$w$所在的直线。
:::

::: pitfall pit:inv-basis-order (基的排列顺序很重要)
只有当$U$的基排在前面时，零块才出现在左下角。如果它排在最后，零块就移到右上角。并且，左下角的零块并不能说明$W$怎样：补子空间$W$不变，当且仅当还满足$B = 0$。
:::

块$D$也有含义：它是商空间$V/U$上一个算子的矩阵（见第二章）。回想一下，$V/U$就是所有陪集$v + U$组成的空间，并且$v + U = v' + U$当且仅当$v - v'$属于$U$。

::: definition def:inv-quotient-operator (商算子)
设$U$在$T$下不变。**商算子**$T/U \colon V/U \to V/U$定义为$(T/U)(v + U) = Tv + U$。
:::

::: lean def:inv-quotient-operator
:::

这个公式与陪集中$v$的选取无关。如果$v + U = v' + U$，那么$v - v'$属于$U$，所以$Tv - Tv' = T(v - v')$属于$U$，并且$Tv + U = Tv' + U$。这里用到$U$不变。算子$T/U$是线性的，因为$T$是线性的。

::: proposition prop:inv-quotient-block (商空间的块) {lean="none: Mathlib has the quotient of an operator by an invariant subspace, but not its matrix as a block of the matrix of T"}
设$U$在$T$下不变，其中@eq:inv-block。陪集$w_1 + U, \dots, w_{n-m} + U$是$V/U$的一组基，$D$是$T/U$在这组基下的矩阵。
:::

::: proof
每一个$v$都是$u + c_1 w_1 + \dots + c_{n-m} w_{n-m}$与$u$在$U$中的组合，因此$v + U = c_1(w_1 + U) + \dots + c_{n-m}(w_{n-m} + U)$，且这些陪集张成空间。若$c_1(w_1 + U) + \dots + c_{n-m}(w_{n-m} + U) = 0 + U$，则$c_1 w_1 + \dots + c_{n-m} w_{n-m}$在$U$中，是$u_1, \dots, u_m$的线性组合。基$\mathcal{B}$是线性无关的，所以所有$c_l = 0$。矩阵的第$j$列给出$Tw_j = \sum_i b_{ij} u_i + \sum_l d_{lj} w_l$，因此$(T/U)(w_j + U) = \sum_l d_{lj} (w_l + U)$。
:::

因此，$A$描述的是$T$在$U$上的作用，而$D$描述的是忽略$U$中的部分后，$T$对其余部分的作用。分块矩阵的行列式等于这两部分行列式的乘积。

::: lemma lem:inv-block-det (分块三角矩阵的行列式)
设$A$为$m \times m$，$D$为$k \times k$。则
$$ \det \begin{bmatrix} A & B \\ 0 & D \end{bmatrix} = \det A \, \det D . $$
:::

::: proof
对$m$作归纳。把分块矩阵记作$M$，并沿它的第一列展开$\det M$（A1，@prop:cofactor-expansion）。这一列中只有前$m$个元素$a_{11}, \dots, a_{m1}$可能非零。去掉$M$的第$i \leq m$行和第$1$列，就得到一个分块矩阵，其中原来$A$的位置换成了$A_{i1}$，而$A_{i1}$是$A$去掉第$i$行和第$1$列后的结果。当$m = 1$时，它就是$D$，因此$\det M = a_{11} \det D$。当$m > 1$时，由归纳法，对每个$i$都有$\det D \det A_{i1}$，并且
$$ \det M = \sum_{i=1}^{m} (-1)^{i+1} a_{i1} \det A_{i1} \det D = \det A \, \det D . $$
该证明仅使用了元素的和与积，因此当元素是$x$的多项式时，引理也成立。
:::

::: lean lem:inv-block-det
:::

::: corollary cor:inv-charpoly-factors (特征多项式因式分解)
如果$U$在$T$下不变，则$T$的特征多项式是$T|_U$与$T/U$的特征多项式的乘积。
:::

::: proof
由@eq:inv-block，$xI - [T]_{\mathcal{B}}$是分块三角矩阵，对角块为$xI - A$和$xI - D$。应用@lem:inv-block-det，并对$D$使用@prop:inv-quotient-block。
:::

::: lean cor:inv-charpoly-factors
:::

$T$的特征值（及其代数重数）是$T|_U$的特征值与$T/U$的特征值的合并。在开头的例子中，平面$U$给出$x^2 - 2x + 2$，商空间是$1 \times 1$矩阵$[2]$。

::: example ex:inv-quotient-small (平面上的商空间)
设$T$在$\mathbb{R}^2$上具有矩阵$\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$，设$U$为特征向量$u = (1, 1)$所确定的直线，且$Tu = 3u$。取$w = (0, 1)$。则$Tw = (1, 2) = u + w$，所以在基$u, w$下
$$ [T]_{\mathcal{B}} = \begin{bmatrix} 3 & 1 \\ 0 & 1 \end{bmatrix} . $$
商算子把陪集$w + U$乘以$1$，特征多项式为$(x - 3)(x - 1)$。$w$所在的直线不变吗？不，因为$B = 1 \neq 0$不变。直线$(1, -1)$是一个不变补空间。
:::

::: check chk:inv-block-triangular
设 $A = \begin{bmatrix} 1 & 2 & 0 \\ 0 & 3 & 0 \\ 4 & 5 & 6 \end{bmatrix}$。平面 $\operatorname{span}(e_1, e_2)$、$\operatorname{span}(e_1, e_3)$ 和 $\operatorname{span}(e_2, e_3)$ 中哪些是 $A$ 的不变平面？利用答案求出 $A$ 的特征值。
:::

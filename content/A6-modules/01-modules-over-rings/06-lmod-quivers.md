---
title: 有向图的表示
---

一个$k[x]$-模就是带一个矩阵的向量空间。如果是在若干个空间之间用若干个矩阵相连，而且不加任何条件，那会怎样呢？有向图记录这种数据的形状，它的路径代数就是模对应这种数据的环。

## 有向图及其表示

一个**有向图**$Q$是一个有向图：它有一个有限的顶点集、一个有限的箭头集，并且对每个箭头$a$指定一个起点$s(a)$和一个终点$t(a)$。允许自环，也允许同一对顶点之间有多个箭头。以下三个有向图会反复出现：

- $A_2$：两个顶点 $1$ 和 $2$ 以及一条箭头 $1 \to 2$。
- 单环有向图：一个顶点和一条从该顶点指向自身的箭头。
- 克罗内克有向图：两个顶点和两条箭头$1 \to 2$。

::: definition def:lmod-quiver-representation (有向图的表示)
设$Q$是有向图，$k$是域。有向图$Q$在$k$上的一个**有向图的表示**，就是为每个顶点$i$选一个向量空间$V_i$，并为每条箭头$a$选一个线性映射$V_a : V_{s(a)} \to V_{t(a)}$。表示的态射$f : V \to W$就是为每个箭头$a$选线性映射$f_i : V_i \to W_i$，使得$f_{t(a)} V_a = W_a f_{s(a)}$。表示$V$的维数向量列出各数$\dim V_i$。
:::

::: lean def:lmod-quiver-representation
:::

当所有$V_i$都是有限维时，表示就是一列适当大小的矩阵，每条箭头对应一个。单环有向图的表示就是一个空间$V$和一个矩阵$A : V \to V$，也就是一个$k[x]$-模。态射就是一个矩阵$f$，满足$fA = Bf$，也就是$k[x]$-模的同态。克罗内克有向图的表示是一对矩阵$A, B : V_1 \to V_2$，不加任何条件。

直和按顶点逐个构成：$(V \oplus W)_i = V_i \oplus W_i$，箭头上的矩阵是分块对角矩阵。一个表示如果不是零表示，也不能写成两个非零表示的直和，就称为不可分解的。

## 只有一个箭头的有向图

$A_2$的表示是矩阵$A : V_1 \to V_2$。这里我们可以列出它们全部（@fig:lmod-quiver）。

::: proposition prop:lmod-two-vertex (单箭头的表示) {lean="none: this library has not stated the direct sum yet"}
$A_2$的每个有限维表示$A : V_1 \to V_2$都是三个不可分解表示的若干个副本的直和：
$$
S_1 = (k \to 0), \qquad S_2 = (0 \to k), \qquad P_1 = (k \xrightarrow{1} k).
$$
如果$A$的秩是$r$，则有$r$个$P_1$，$\dim V_1 - r$个$S_1$和$\dim V_2 - r$个$S_2$。
:::

::: proof
表示的同构$(f_1, f_2)$把$A$换成$f_2 A f_1^{-1}$，也就是在每个空间中换基。由 A1 的秩标准形，可以选基使得$A = \begin{pmatrix} I_r & 0 \\ 0 & 0 \end{pmatrix}$。取$V_1$的前$r$个基向量及其像，得到$r$个$P_1$。取$V_1$的其余基向量，它们映到$0$，给出$S_1$个副本。取$V_2$的其余基向量，它们不在像中，给出$S_2$个副本。表示$S_1$和$S_2$的总维数为$1$，所以它们不可分解。若把$P_1$分解成两个非零直和项，这两个直和项只能是$(k \to 0) \oplus (0 \to k)$，中间映射是$0$，但$P_1$的映射不是$0$。
:::

::: figure fig:lmod-quiver {fig=a6-lmod-quiver width=0.9}
有向图$A_2$和它的三个不可分解表示$S_1 = (k \to 0)$、$P_1 = (k \to k)$和$S_2 = (0 \to k)$。下图是秩为$2$的矩阵$\begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix} : k^3 \to k^2$，分解为$P_1 \oplus P_1 \oplus S_1$。
:::

副本数量仅取决于$r$和尺寸，因此分解在顺序上是唯一的；第九章证明了每个有限长度模的这种唯一性。

对于单环有向图，不可分解表示有无穷多个：由第四章，在代数闭域上它们是若尔当块$J_n(\lambda)$。对于克罗内克有向图，列表还要长，克罗内克在1890年对矩阵对给出了它；@exr:lmod-kronecker处理维数向量$(1, 1)$。Gabriel 在1972年证明，连通有向图只有有限多个不可分解表示，当且仅当它的底层图是 A、D 或 E 型 Dynkin 图 [@gabriel1972]。

## 路径代数

$Q$中的一条路径是箭头序列$a_1, \dots, a_m$，满足$t(a_j) = s(a_{j+1})$，按$a_m \cdots a_2 a_1$的写法像映射的复合。对每个顶点$i$，还有长度为$0$的路径$e_i$。

::: definition def:lmod-path-algebra (路径代数) {lean="none: Mathlib has paths in a quiver but no path algebra, the ring with the paths as a basis and concatenation as the product"}
**路径代数**$kQ$是以$Q$的路径为基的向量空间。两条路径$q$和$p$的乘积：若$p$的终点正是$q$的起点，则为路径$qp$（先$p$，再$q$）；否则为$0$。长度为$0$的路径之和$e_1 + \dots + e_n$是单位元。
:::

::: example ex:lmod-path-algebras (三个路径代数)
1. 对于$A_2$，路径有$e_1$、$e_2$和$a$。乘积为$e_i^2 = e_i$、$e_1e_2 = e_2e_1 = 0$、$ae_1 = e_2a = a$，其余乘积都是$0$。令$e_1 \mapsto E_{11}$、$e_2 \mapsto E_{22}$和$a \mapsto E_{21}$分别对应，就得到$kA_2$与下三角$2 \times 2$矩阵的同构，即$T_2(k)$的一个副本。
2. 对于循环箭图，路径为 $e, x, x^2, \dots$，和 $kQ = k[x]$。
3. 对于有一个顶点和两个自环$x$、$y$的有向图，路径是$x$和$y$组成的词，且$kQ$是自由代数$k\langle x, y\rangle$。它的模就是带两个不一定可交换矩阵的向量空间。@sec:lmod-concrete的$k[x, y]$-模就是模去由$xy - yx$生成的双边理想的商上的模。
:::

::: proposition prop:lmod-quiver-modules (表示是模) {lean="none: the proof rests on the path algebra, which is not in Lean yet"}
$Q$与左$kQ$-模的表示是相同的数据。对表示$V$赋予$M = \bigoplus_i V_i$，其中$e_i$作用为投影到$V_i$，箭头$a$在$V_{s(a)}$上作用为$V_a$，在另一部分$V_j$上作用为$0$。对模$M$赋予空间$V_i = e_iM$，令$V_a$为$a$在$e_{s(a)}M$上的作用。表示之间的态射是$kQ$-模的同态。
:::

::: proof
元素$e_i$是幂等元，满足$e_ie_j = 0$，对$i \neq j$的和为$1$，因此对每个模$M$有$M = \bigoplus e_iM$，由@thm:lmod-summands-idempotents的论证应用$n$次可得。由于$a = e_{t(a)}ae_{s(a)}$，箭头$a$将$e_{s(a)}M$映射到$e_{t(a)}M$，并消去其他$e_jM$。因此模对应于一个表示，且每条路径的作用由箭头的作用所决定，故两种构造互为逆过程。线性映射$f : M \to N$与所有$e_i$交换，当且仅当它是若干映射$f_i : e_iM \to e_iN$的列表，且它与箭头$a$交换，当且仅当$f_{t(a)}V_a = W_af_{s(a)}$。
:::

所以，对三角环$T_2(k)$的研究，就是研究两个空间之间的单个矩阵；而@prop:lmod-two-vertex列出了它的所有有限维模。箭图表示给出了许多其模可以画出来的环，它们将在全书中作为例子出现：第3章中的投射模，第9章中的长度，以及第12章中的根基。

::: check chk:lmod-quivers
1. 将$A_2$的表示$\begin{pmatrix} 1 & 2 \\ 2 & 4 \end{pmatrix} : k^2 \to k^2$分解为不可约成分。
2. 箭图$1 \to 2 \to 3$的$kQ$的维数是多少？
3. 哪一个$kA_2$-模是左理想$kA_2 e_1$？
:::

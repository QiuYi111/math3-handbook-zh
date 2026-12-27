---
title: 半标准表
---

一个划分有其图像，即@def:integer-partition的 Ferrers 图。若将格子填入数字，使得行内递增、列间严格递增，则得到一个表。这些填法是 D6 对称函数理论中的主要研究对象。本节用路径来计数它们。

## 表

设$\lambda = (\lambda_1, \dots, \lambda_k)$是一个满足$\lambda_1 \ge \dots \ge \lambda_k \ge 1$的划分。它的[杨图]{.idx}对每个$i$有一行$\lambda_i$个格子，左对齐，第1行在最上面。这就是D1的费尔默图，只是把点换成了格子。格子$(i, j)$是第$i$行中的第$j$个格子。

::: definition def:lgv-semistandard-tableau (半标准表)
设$\lambda$是一个有$k$个部分的划分，且$n \ge 1$。形状为$\lambda$、元素不超过$n$的**半标准表**，是把$\lambda$的杨图的格子用$\{1, \dots, n\}$中的数填成的填法$T$。每行的数弱递增，每列的数严格递增：$T(i, j) \le T(i, j + 1)$和$T(i, j) < T(i + 1, j)$。
:::

::: lean def:lgv-semistandard-tableau
:::

形状为$(2, 1)$、且$n = 2$时，有两个表：第一行取$1\,1$、第二行取$2$；或者第一行取$1\,2$、第二行取$2$。一列中的数互不相同，所以长度超过$n$的列填不满。当$k > n$时，没有表。

## 表与路径

这些路径来自各行。表$T$的第$i$行给出从$A_i = (1 - i, 1)$到$B_i = (\lambda_i - i + 1, n)$的格路$L_i$，其E步位于高度$T(i, 1), \dots, T(i, \lambda_i)$处，其余步骤都是N步。@fig:lgv-tableau-paths展示了一个形状为$(3, 2, 1)$的表的路径。

::: figure fig:lgv-tableau-paths {fig=d2-lgv-tableau-paths width=1.0}
各行依次为$1\,1\,3$、$2\,3$和$4$的表，形状为$(3, 2, 1)$，元素不超过4，其三条路径按行着色。第$i$行路径的E步位于第$i$行各元素的取值高度处。
:::

::: theorem thm:lgv-tableau-count (表与行列式) {lean="none: rests on LGV"}
设$\lambda$是一个有$k$个部分的划分，且$n \ge 1$。形状为$\lambda$、元素不超过$n$的半标准表的个数是
$$ \det \left( \binom{\lambda_j - j + i + n - 1}{n - 1} \right)_{i,j=1}^{k} , $$ {#eq:lgv-tableau-det}
其中对任意整数$m < n - 1$，都有$\binom{m}{n - 1} = 0$。
:::

::: proof
一条从$A_i$到$B_j$的路径包含$\lambda_j - j + i$步E和$n - 1$步N。因此，根据@eq:lgv-lattice-count，矩阵@eq:lgv-tableau-det是路径矩阵，当$\lambda_j - j + i < 0$时其值为0。

把$\{1, \dots, n\}$中的数填入每一行，若每行弱递增，则每行给出一条从$A_i$到$B_i$的路径；反过来，每条这样的路径也来自一行。现在考虑相邻的第$i$行和第$i + 1$行。路径$L_{i+1}$从$(-i, 1)$出发，路径$L_i$在它右边一格、同一高度处出发。路径$L_i$有$\lambda_i \ge \lambda_{i+1}$步E。所以@lem:lgv-side-by-side适用于$L = L_{i+1}$和$L' = L_i$，它们不相交当且仅当对$t = 1, \dots, \lambda_{i+1}$都有$T(i, t) < T(i + 1, t)$。这正是列的条件。所有路径都会经过从1到$n$的每个高度。所以，若每对相邻路径都不相交，则每个高度上这些路径从右到左依次为$L_1, L_2, \dots, L_k$，任意两条都不相交。因此，表与满足$\sigma = \mathrm{id}$的不相交族一一对应。

源点和汇点从右到左排列，因为$\lambda_i - i + 1 > \lambda_{i+1} - i$。在逆序$A_k, \dots, A_1$和$B_k, \dots, B_1$中，两个列表都按东南顺序排列。所以由@thm:lgv-noncrossing-count，这个族的个数等于路径矩阵在行和列都按逆序排列后的行列式。用同一个置换同时重排行和列，行列式不变。
:::

一行时，$k = 1$，公式给出$\binom{\lambda_1 + n - 1}{n - 1}$，即由$n$个字母组成、长度为$\lambda_1$的弱递增词的个数。对于形状$(3, 2, 1)$和$n = 4$，行列式为
$$ \det \begin{pmatrix} \binom{6}{3} & \binom{4}{3} & \binom{2}{3} \\ \binom{7}{3} & \binom{5}{3} & \binom{3}{3} \\ \binom{8}{3} & \binom{6}{3} & \binom{4}{3} \end{pmatrix} = \det \begin{pmatrix} 20 & 4 & 0 \\ 35 & 10 & 1 \\ 56 & 20 & 4 \end{pmatrix} = 64 . $$
测试`TestTableaux`把@eq:lgv-tableau-det跟小形状所有填法的计数作比较，@exr:lgv-shape-two-one则得出形状$(2, 1)$的公式$n(n^2 - 1)/3$。

## 展望：Schur 函数

对变量$x_1, \dots, x_n$，给高度$h$处的E步赋权$x_h$。于是表$T$的权重为$x^T = \prod_{\text{cells}} x_{T(i,j)}$，加权路径矩阵的元素为$h_{\lambda_j - j + i}(x_1, \dots, x_n)$。这里$h_m$是全部$m$次单项式之和，即所有恰有$m$步E的路径的权重之和。由@thm:lgv-lemma即得Jacobi-Trudi恒等式：形状$\lambda$的所有表的$x^T$之和等于$\det(h_{\lambda_i - i + j})$。这个和就是Schur函数$s_\lambda$。D6的第1章和第4章建立了这些函数的理论，Gessel和Viennot [@gessel1985] 给出了这个恒等式的证明。

::: check chk:lgv-tableaux
1. 列出形状为$(2, 1)$、元素不超过3的半标准表。把个数与$n = 3$时的$n(n^2 - 1)/3$作比较。
2. 画出表的三行路径，分别为$1\,2\,2$、$3\,3$和$4$，并验证它们不相交。
:::

---
title: 矩阵树定理
---

凯莱公式统计的是完全图的生成树。对于其他图，列出所有生成树很快就会变得太长：立方体图$Q_3$就有384棵。1847年，基尔霍夫发现可以用行列式来计数[@kirchhoff1847]。他研究的是导线网络中的电流，求解方程时用到了生成树。下一节用A1中的矩阵陈述他的定理。

## 树与行列式 {#sec:tree-matrix-tree-link link=A1}

本节使用A1中的行列式。设$G$是一个图，顶点为$1, \dots, n$。它的拉普拉斯矩阵是$L = D - A$，其中$A$是邻接矩阵，$D$是度数组成的对角矩阵。于是$L_{vv} = \deg v$，当$u$与$v$相邻时$L_{uv} = -1$，否则$L_{uv} = 0$。$L$的每一行之和都是0，因此$\det L = 0$。生成树的个数包含在更小的行列式中。

::: theorem thm:tree-matrix-tree (矩阵树定理) {lean="none: the matrix-tree theorem is not in Mathlib; Mathlib has the Laplacian `SimpleGraph.lapMatrix`, but not the Cauchy-Binet formula"}
设图$G$的顶点为$1, \dots, n$，拉普拉斯矩阵为$L$。设$L_v$是将顶点$v$对应的行和列从$L$中删除后得到的矩阵。则对每个顶点$v$，有$\tau(G) = \det L_v$。
:::

所以$L$的对角线上大小为$n - 1$的余子式都相等，这个值就是生成树的个数。如果$G$不连通，这个值就是0。这里不证明这个定理。两个简短的证明是：利用A1中的关联矩阵$B$，对$L = B^{\mathsf T} B$使用Cauchy-Binet公式；或者对边数作归纳。相关文献见本章注释。

对于完全图 $K_4$，每个顶点的度数为 3。删除顶点 4 的行和列：
$$ \det L_4 = \det \begin{bmatrix} 3 & -1 & -1 \\ -1 & 3 & -1 \\ -1 & -1 & 3 \end{bmatrix} = 16 = 4^{4-2} , $$
正如凯莱公式所说。对于从$K_4$中删去边$34$得到的图，取$v = 1$。顶点2、3、4的度数分别是3、2、2，且
$$ \det L_1 = \det \begin{bmatrix} 3 & -1 & -1 \\ -1 & 2 & 0 \\ -1 & 0 & 2 \end{bmatrix} = 12 - 2 - 2 = 8 , $$
这就是@ex:tree-count-small。对于圈$C_4$，约化后的矩阵对角线上是2，旁边是$-1$，其行列式为$4 = \tau(C_4)$。

一个大小为$n - 1$的矩阵，用消元法求行列式大约需要$n^3$步。所以这个定理能很快算出一个有一千个顶点的图的$\tau(G)$，而生成树的个数本身可能有几千位。

::: check chk:tree-matrix-tree
1. 写出路径 $(1, 2, 3)$ 的拉普拉斯矩阵，并求 $\det L_2$。
2. 星$K_{1,3}$对每个$v$的$\det L_v$是什么？
3. 设$G$为两个共用一个顶点的三角形的图形。使用@chk:tree-spanning来预测$\det L_v$。
:::

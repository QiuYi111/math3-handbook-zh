---
title: 本章小结
---

- 内积是对称的，对每个位置都是线性的，而且总是取正值。点积、加权内积以及积分$\int f g$都是内积。每种内积都能给出长度、距离和角度，并且满足柯西-施瓦茨不等式和三角不等式。
- 正交性依赖于内积。一个由非零向量构成的正交向量组是线性无关的（@thm:orthogonal-independent）。
- 在标准正交基下，$\mathbf{v}$的坐标就是内积$\langle \mathbf{v}, \mathbf{q}_i \rangle$，长度和内积都可以由坐标通过点积算出。矩阵$Q$的列是标准正交的，当且仅当$Q^{\mathsf T}Q = I$。
- 正交补$W^{\perp}$是一个子空间。对于一个矩阵，$N(A) = C(A^{\mathsf T})^{\perp}$和$N(A^{\mathsf T}) = C(A)^{\perp}$。在有限维空间$V = W \oplus W^{\perp}$中，$\dim W + \dim W^{\perp} = \dim V$和$(W^{\perp})^{\perp} = W$。
- $\mathbf{b}$在$W$上的正交投影$\mathbf{p}$属于$W$，而$\mathbf{b} - \mathbf{p}$属于$W^{\perp}$。对$W$的任一标准正交基，它是$\sum \langle \mathbf{b}, \mathbf{q}_i \rangle \mathbf{q}_i$；当$W = C(A)$时，它是$A\hat{\mathbf{x}}$，其中$A^{\mathsf T}A\hat{\mathbf{x}} = A^{\mathsf T}\mathbf{b}$。
- 投影是点$W$到$\mathbf{b}$（@thm:best-approximation）的最近点。投影矩阵$P = A(A^{\mathsf T}A)^{-1}A^{\mathsf T}$具有$P^2 = P = P^{\mathsf T}$。
- 格拉姆-施密特过程把线性无关的向量逐个变成标准正交向量，并保持张成空间不变。因此，每个有限维内积空间都有标准正交基。
- 列线性无关的矩阵可以唯一地分解为$A = QR$，其中$Q$的列是标准正交的，$R$是主对角线元素为正的上三角矩阵。
- 一个正交矩阵保持长度、内积和角度，具有$Q^{-1} = Q^{\mathsf T}$和$\det Q = \pm 1$。在平面中，它是一个旋转或一个反射。
- 兰兰反射$I - 2\mathbf{v}\mathbf{v}^{\mathsf T}/\mathbf{v}^{\mathsf T}\mathbf{v}$将$\mathbf{x}$映射至$\mp\lVert \mathbf{x} \rVert\mathbf{e}_1$。一系列这样的反射得到$A = QR$，其$Q$与最后几位数字正交，而当$A$的列接近线性相关时，Gram-Schmidt 方法会丧失正交性。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\langle \mathbf{u}, \mathbf{v} \rangle$ | $\mathbf{u}$与$\mathbf{v}$的内积 | @sec:inner-products |
| $W^{\perp}$ | 子空间 $W$ 的正交补 | @sec:complements |
| $P$ | 子空间上的投影矩阵 | @sec:projections |
| $Q$ | 列向量正交归一的矩阵 | @sec:gram-schmidt |
| $R$ | $A = QR$中的上三角因子 | @sec:gram-schmidt |
| $H$ | 豪斯霍尔德反射 | @sec:householder |

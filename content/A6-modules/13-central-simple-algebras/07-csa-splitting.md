---
title: 分裂域
---

在代数闭包上，每个中心单代数都变成矩阵环（@prop:csa-dimension-square）。较小的域也常常能做到这一点。本节为$\mathbb{H}$以及每个中心除代数找出这样的域。

## 定义

::: definition def:csa-splitting-field (代数的分裂域)
设$A$是$k$上的中心单代数，次数为$n$。若作为$K$上的代数有$A \otimes K \cong M_n(K)$，则域$K \supseteq k$分裂$A$。这样的域称为代数$A$的**分裂域**。
:::

::: lean def:csa-splitting-field
:::

由@prop:csa-dimension-square可知，代数闭包$\bar k$分裂每个$A$。域$k$分裂$A$当且仅当$A \cong M_n(k)$，也就是当且仅当$[A] = 1$在$\operatorname{Br}(k)$中。若$K$分裂$A$，且$L \supseteq K$是更大的域，则$L$分裂$A$，因为$A \otimes_k L \cong (A \otimes_k K) \otimes_K L \cong M_n(K) \otimes_K L \cong M_n(L)$。

## 复数上的四元数

本小节中，$\mathrm{i}$表示满足$\mathrm{i}^2 = -1$的复数，$i$ 和 $j$ 是四元数。

::: proposition prop:csa-h-tensor-c (复数上的四元数) {lean="none: the isomorphism needs explicit complex matrices and a dimension count, a long computation that is not in Lean yet"}
设
$$ I = \begin{bmatrix} \mathrm{i} & 0 \\ 0 & -\mathrm{i} \end{bmatrix}, \qquad J = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}, \qquad IJ = \begin{bmatrix} 0 & \mathrm{i} \\ \mathrm{i} & 0 \end{bmatrix} . $$
存在$\mathbb{C}$-代数同构$\mathbb{H} \otimes_{\mathbb{R}} \mathbb{C} \to M_2(\mathbb{C})$，其中$i \otimes 1 \mapsto I$，$j \otimes 1 \mapsto J$，$1 \otimes z \mapsto z \cdot 1$。因此$\mathbb{C}$分裂$\mathbb{H}$。
:::

::: proof
这里 $I^2 = J^2 = -1$，且 $JI = \begin{bmatrix} 0 & -\mathrm{i} \\ -\mathrm{i} & 0 \end{bmatrix} = -IJ$。因此由@lem:csa-quaternion-maps给出一个$\mathbb{R}$-代数同态$f : \mathbb{H} \to M_2(\mathbb{C})$，其中$f(i) = I$，$f(j) = J$。标量矩阵$g(z) = z \cdot 1$与每个$f(x)$可交换，所以@lem:csa-commuting给出$h : \mathbb{H} \otimes_{\mathbb{R}} \mathbb{C} \to M_2(\mathbb{C})$，且$h$是$\mathbb{C}$-线性的。由@thm:csa-tensor可知定义域是单代数，所以$h$是单射。两边的$\mathbb{R}$维数都是$8$。
:::

这些是@sec:rng-examples中的矩阵$\begin{bmatrix} z & w \\ -\bar w & \bar z \end{bmatrix}$。@fig:csa-splitting展示了基。

::: figure fig:csa-splitting {fig=a6-csa-splitting width=0.95}
基$1, i, j, ij$（属于$\mathbb{H}$）在$\mathbb{H} \otimes_{\mathbb{R}} \mathbb{C} \cong M_2(\mathbb{C})$下的像。这四个矩阵在$\mathbb{C}$上线性无关，因此它们是$M_2(\mathbb{C})$的一组基。每个矩阵的平方都是$\pm 1$，正如$(-1, -1)_{\mathbb{R}}$的表中所要求的那样。
:::

## 极大子域分裂

域$\mathbb{C}$是$\mathbb{H}$的极大子域。这就是一般情形。

::: proposition prop:csa-subfield-splits (极大子域会分裂) {lean="none: the proof rests on the double centralizer theorem, which is not in Lean yet"}
设$A$是$k$上的中心单代数，次数为$n$；又设$K \subseteq A$是满足$[K : k] = n$的子域。则$K$分裂$A$。特别地，中心除代数$D$的每个极大子域都分裂$D$。
:::

::: proof
让 $K$ 从右侧作用于 $A$，即 $x \cdot c = xc$。这把 $A$ 变成 $K$ 上的向量空间，维数为 $n^2/n = n$，所以 $\operatorname{End}_K(A) \cong M_n(K)$。对 $a \in A$ 和 $c \in K$，映射 $x \mapsto ax$ 和 $x \mapsto xc$ 都是 $K$-线性的，因为 $K$ 是可交换的；而且这两个映射彼此可交换。由@lem:csa-commuting可知，存在同态 $h : A \otimes K \to \operatorname{End}_K(A)$，满足 $h(a \otimes c)(x) = axc$，且它是$K$-线性的。由@thm:csa-tensor可知定义域是单代数，所以$h$是单射。两边的$k$维数都是$n^3$。最后一句由@prop:csa-maximal-subfield得出。
:::

例如，若$a$不是平方数，则$k(\sqrt a) \cong k + ki$分裂$(a, b)_k$。$\operatorname{Br}(k)$中的每个类都可由$k$的某个有限扩张域分裂，该域是其除代数的极大子域。在$\mathbb{Q}$的有限扩张上，还有更强的结论。根据阿尔伯特、布劳尔、哈塞与诺特[@brauerhassenoether1932]的定理，每个中心除代数都是循环代数。因此它有一个极大子域，这个极大子域是伽罗瓦扩张，且其伽罗瓦群为循环群。

::: check chk:csa-splitting
1. 举出$\mathbb{Q}$的一个次数为$2$的域，使其分裂$(-1, -1)_{\mathbb{Q}}$。
2. $\mathbb{R}$是否分裂$(2, 3)_{\mathbb{Q}}$？
3. 在@prop:csa-h-tensor-c的同构下，求$1 + i + j + ij$的矩阵。
:::

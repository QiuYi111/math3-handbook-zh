---
title: 实特征值与正交特征向量
---

回顾@def:eigenvalue：当$A\mathbf{x} = \lambda\mathbf{x}$对某个向量$\mathbf{x} \neq \mathbf{0}$成立时，$\lambda$是方阵$A$的特征值；特征值是特征多项式$\det(A - \lambda I)$的根。下面用两个例子说明，非对称矩阵可能出现什么问题。

旋转矩阵$\begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$把每个向量旋转$90^\circ$，所以没有实向量保持方向。它的特征多项式是$\lambda^2 + 1$，根为$i$和$-i$。矩阵$A = \begin{bmatrix} 2 & 1 \\ 0 & 1 \end{bmatrix}$有实特征值2和1，对应的特征向量是$(1, 0)$和$(-1, 1)$。这两个向量的夹角为$135^\circ$，所以它们张成的直线以$45^\circ$相交。

现在考虑对称矩阵 $S = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$。它的特征多项式是 $(2 - \lambda)^2 - 1 = (\lambda - 3)(\lambda - 1)$。特征值 3 对应的特征向量是 $(1, 1)$，特征值 1 对应的特征向量是 $(-1, 1)$。它们的点积是 $-1 + 1 = 0$：特征向量互相垂直。@fig:orthogonal-eigenvectors将这两种情况并列呈现。

::: figure fig:orthogonal-eigenvectors {fig=a1-orthogonal-eigenvectors width=0.95}
两个矩阵的特征向量直线。（a）对称矩阵$S$的特征向量直线$(1, 1)$和$(-1, 1)$互相垂直。（b）非对称矩阵$A$的特征向量直线$(1, 0)$和$(-1, 1)$以$45^\circ$相交。
:::

本例中的两个结论对每个实对称矩阵都成立。第一个结论的证明用到了复数，因为特征多项式的根事先可能是复数。

## 复向量

复数是形如$z = a + bi$的数，其中$a$、$b$为实数，且$i^2 = -1$。它的[共轭]{.idx}是$\bar z = a - bi$，而$\bar z z = a^2 + b^2 = |z|^2$是实数且不小于0，仅当$z = 0$时$|z|^2 = 0$。乘积的共轭等于共轭的乘积；$z$是实数当且仅当$\bar z = z$。

复向量$\mathbf{x} = (x_1, \dots, x_n)$的各分量都是复数，$\bar{\mathbf{x}}$是由这些分量取共轭得到的向量。于是
$$ \bar{\mathbf{x}}^{\mathsf T}\mathbf{x} = \bar x_1 x_1 + \dots + \bar x_n x_n = |x_1|^2 + \dots + |x_n|^2 , $$ {#eq:sym-complex-length}
当$\mathbf{x} \neq \mathbf{0}$时为正的实数。对于实向量，它就是长度的平方$\|\mathbf{x}\|^2$。消元法用于复数时与用于实数时相同，所以$\det(A - \lambda I)$的复根$\lambda$对应一个复特征向量$\mathbf{x} \neq \mathbf{0}$，它满足$A\mathbf{x} = \lambda \mathbf{x}$。

## 两个事实

::: theorem thm:symmetric-real-eigenvalues (对称矩阵的特征值与特征向量)
设$A$为一个实对称$n \times n$矩阵。

1. $A$的特征多项式的每个根都是实数，每个特征值都有一个实特征向量。
2. 属于两个不同特征值的特征向量是正交的：若$A\mathbf{x} = \lambda\mathbf{x}$和$A\mathbf{y} = \mu\mathbf{y}$满足$\lambda \neq \mu$，则$\mathbf{x} \cdot \mathbf{y} = 0$。
:::

::: proof
1. 设$\lambda$为一个根，复向量$\mathbf{x} \neq \mathbf{0}$满足$A\mathbf{x} = \lambda\mathbf{x}$。对每个分量取共轭。由于$A$是实数，$A\bar{\mathbf{x}} = \bar\lambda\bar{\mathbf{x}}$。现在用两种方法计算$\bar{\mathbf{x}}^{\mathsf T}A\mathbf{x}$。第一种，$\bar{\mathbf{x}}^{\mathsf T}(A\mathbf{x}) = \lambda\, \bar{\mathbf{x}}^{\mathsf T}\mathbf{x}$。第二种，利用$A^{\mathsf T} = A$，
$$ \bar{\mathbf{x}}^{\mathsf T}A\mathbf{x} = (A^{\mathsf T}\bar{\mathbf{x}})^{\mathsf T}\mathbf{x} = (A\bar{\mathbf{x}})^{\mathsf T}\mathbf{x} = \bar\lambda\, \bar{\mathbf{x}}^{\mathsf T}\mathbf{x} . $$
所以$(\lambda - \bar\lambda)\, \bar{\mathbf{x}}^{\mathsf T}\mathbf{x} = 0$。由@eq:sym-complex-length可知，第二个因子为正，所以$\bar\lambda = \lambda$，从而$\lambda$是实数。于是$A - \lambda I$是实奇异矩阵。用实数进行消元，可在其零空间中找到实向量$\mathbf{x} \neq \mathbf{0}$，这就是一个实特征向量。

2. 由@eq:transpose-dot和$A^{\mathsf T} = A$可知，
$$ \lambda\, (\mathbf{x} \cdot \mathbf{y}) = (A\mathbf{x}) \cdot \mathbf{y} = \mathbf{x} \cdot (A^{\mathsf T}\mathbf{y}) = \mathbf{x} \cdot (A\mathbf{y}) = \mu\, (\mathbf{x} \cdot \mathbf{y}) . $$
所以 $(\lambda - \mu)(\mathbf{x} \cdot \mathbf{y}) = 0$，而 $\lambda \neq \mu$得出 $\mathbf{x} \cdot \mathbf{y} = 0$。
:::

::: lean thm:symmetric-real-eigenvalues
:::

第2部分的证明只用了规则$(A\mathbf{x}) \cdot \mathbf{y} = \mathbf{x} \cdot (A\mathbf{y})$。用话说：对称矩阵可以从点积的一边移到另一边。本章的一切都来自这一条规则。

::: example ex:sym-three-eigen (3×3 对称矩阵的特征值)
设$A = \begin{bmatrix} 2 & 1 & 1 \\ 1 & 2 & 1 \\ 1 & 1 & 2 \end{bmatrix}$。每行加起来都是 4，所以$A(1, 1, 1) = 4(1, 1, 1)$，4 是特征值。矩阵$A - I$的所有元素都等于 1，所以它的秩为 1，它的零空间是平面$x_1 + x_2 + x_3 = 0$。因此 1 是特征值，该平面内的每个非零向量都是 1 的特征向量。特征多项式是$(4 - \lambda)(1 - \lambda)^2$，它的根都是实数，正如第 1 部分所说。该平面内的每个向量都与$(1, 1, 1)$正交，正如第 2 部分所说。
:::

这个例子中的特征值 1 是重根，定理没有说明同一个特征值的两个特征向量。向量$(1, -1, 0)$和$(1, 0, -1)$都在这个平面内，它们的点积是 1，所以它们不正交。下一节会说明，我们总能选出正交的特征向量。

::: pitfall pit:sym-real-not-symmetric
有实特征值，矩阵不一定是对称的。矩阵$\begin{bmatrix} 2 & 1 \\ 0 & 1 \end{bmatrix}$的特征值是实数 2 和 1，但它的特征向量不正交。对称矩阵的特征值一定是实数，但特征值是实数并不要求矩阵对称。@exr:sym-real-condition求出了所有具有实特征值的矩阵$\begin{bmatrix} 1 & a \\ b & 1 \end{bmatrix}$。
:::

::: check chk:sym-real
1. 求$\begin{bmatrix} 1 & 3 \\ 3 & 1 \end{bmatrix}$的特征值和特征向量，并验证特征向量正交。
2. 计算$\bar{\mathbf{x}}^{\mathsf T}\mathbf{x}$，其中$\mathbf{x} = (1 + i, 2i)$。
3. 一个对称的$3 \times 3$矩阵，对应$\lambda = 5$的特征向量是$(1, 2, 2)$，对应$\lambda = 2$的特征向量是$(2, a, -1)$。求$a$。
:::

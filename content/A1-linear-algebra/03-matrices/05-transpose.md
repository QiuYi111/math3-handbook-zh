---
title: 转置与对称矩阵
---

矩阵的行与列在乘积运算中扮演两个不同的角色。转置会交换这两个角色。

::: definition def:transpose (转置)
一个$m \times n$矩阵$A$的**转置**是一个$n \times m$矩阵$A^{\mathsf T}$，其元素满足
$$ (A^{\mathsf T})_{ij} = a_{ji} . $$
$A^{\mathsf T}$的第$i$行是$A$的第$i$列。
:::

例如，
$$ \begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \end{bmatrix}^{\mathsf T} = \begin{bmatrix} 1 & 4 \\ 2 & 5 \\ 3 & 6 \end{bmatrix}. $$
$\mathbb{R}^n$中的列向量$\mathbf{x}$的转置是一个$1 \times n$矩阵，即一行。用这种记法，点积就是矩阵乘积：$\mathbf{x}^{\mathsf T}\mathbf{y} = x_1y_1 + \dots + x_ny_n = \mathbf{x} \cdot \mathbf{y}$，其中$1 \times 1$矩阵被看作一个数。

::: proposition prop:transpose-rules (转置的运算规则)
在矩阵乘法和加法有定义的条件下，$(A^{\mathsf T})^{\mathsf T} = A$，$(A + B)^{\mathsf T} = A^{\mathsf T} + B^{\mathsf T}$，$(cA)^{\mathsf T} = cA^{\mathsf T}$，以及$I^{\mathsf T} = I$。
:::

每条法则都可以逐元素验证。乘法法则会交换两个因子的顺序，就像逆矩阵的乘法法则一样。

::: proposition prop:transpose-product (乘积的转置)
如果$A$是$m \times n$，且$B$是$n \times p$，那么$(AB)^{\mathsf T} = B^{\mathsf T} A^{\mathsf T}$。如果$A$可逆，那么$A^{\mathsf T}$也可逆，且$(A^{\mathsf T})^{-1} = (A^{-1})^{\mathsf T}$。
:::

::: proof
$(AB)^{\mathsf T}$的$(i, j)$位置元素是$AB$的$(j, i)$位置元素，即$\sum_k a_{jk}b_{ki}$。$B^{\mathsf T}A^{\mathsf T}$的$(i, j)$位置元素是$\sum_k (B^{\mathsf T})_{ik}(A^{\mathsf T})_{kj} = \sum_k b_{ki}a_{jk}$，是同一个和。对于第二条结论，将$AA^{-1} = I$转置得到$(A^{-1})^{\mathsf T}A^{\mathsf T} = I^{\mathsf T} = I$，然后用@thm:one-sided-inverse。
:::

::: lean prop:transpose-product
:::

第一条法则可以把矩阵从点积的一边移到另一边。当$\mathbf{x}$在$\mathbb{R}^n$中、$\mathbf{y}$在$\mathbb{R}^m$中时，
$$ (A\mathbf{x}) \cdot \mathbf{y} = (A\mathbf{x})^{\mathsf T}\mathbf{y} = \mathbf{x}^{\mathsf T}A^{\mathsf T}\mathbf{y} = \mathbf{x} \cdot (A^{\mathsf T}\mathbf{y}) . $$ {#eq:transpose-dot}
这个恒等式正是转置重要的原因。它在第10章中出现于投影部分，在第11章中出现于最小二乘部分。

## 对称矩阵与反对称矩阵

::: definition def:symmetric-matrix (对称矩阵)
方阵$A$在$A^{\mathsf T} = A$时称为**对称矩阵**，也就是说，对所有$i$和$j$，都有$a_{ij} = a_{ji}$。它在$A^{\mathsf T} = -A$时称为[反对称矩阵]{.idx}。
:::

对称矩阵沿对角线左右对称：
$$ \begin{bmatrix} 2 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -1 & 2 \end{bmatrix} \text{ is symmetric}, \qquad \begin{bmatrix} 0 & 3 \\ -3 & 0 \end{bmatrix} \text{ is skew-symmetric}. $$
反对称矩阵的对角线元素为零，因为$a_{ii} = -a_{ii}$。任何方阵都可以写成一个对称矩阵与一个反对称矩阵的和：
$$ A = \tfrac12 (A + A^{\mathsf T}) + \tfrac12 (A - A^{\mathsf T}) , $$
@exr:symmetric-split要求你证明这两部分是唯一的。

对称矩阵在许多地方都会出现。例如，城市之间的距离表、道路网络的邻接矩阵（见@sec:walks），以及多元函数的二阶导数。第12章会说明，对称矩阵有一组完整的互相垂直的方向，它只在这些方向上拉伸。

## 矩阵 A 的转置乘以 A

对任意$m \times n$矩阵$A$，$n \times n$矩阵$A^{\mathsf T}A$是对称的，因为由@prop:transpose-product可得$(A^{\mathsf T}A)^{\mathsf T} = A^{\mathsf T}(A^{\mathsf T})^{\mathsf T} = A^{\mathsf T}A$。它的$(i, j)$位置元素是$\mathbf{a}_i \cdot \mathbf{a}_j$，即$A$的第$i$列与第$j$列的点积。对角线上的元素是$\|\mathbf{a}_i\|^2$。由@eq:transpose-dot可得，
$$ \mathbf{x} \cdot (A^{\mathsf T}A\mathbf{x}) = (A\mathbf{x}) \cdot (A\mathbf{x}) = \|A\mathbf{x}\|^2 \ge 0 . $$
这个数仅当$A\mathbf{x} = \mathbf{0}$时为零。因此，$A^{\mathsf T}A$和$A$具有同一个齐次系统的解：$A^{\mathsf T}A\mathbf{x} = \mathbf{0}$给出$\|A\mathbf{x}\|^2 = 0$，所以$A\mathbf{x} = \mathbf{0}$。

::: example ex:gram (点积的矩阵)
设$A = \begin{bmatrix} 1 & 0 \\ 1 & 1 \\ 0 & 1 \end{bmatrix}$，其列向量为$\mathbf{a}_1 = (1, 1, 0)$和$\mathbf{a}_2 = (0, 1, 1)$。则
$$ A^{\mathsf T}A = \begin{bmatrix} \mathbf{a}_1 \cdot \mathbf{a}_1 & \mathbf{a}_1 \cdot \mathbf{a}_2 \\ \mathbf{a}_2 \cdot \mathbf{a}_1 & \mathbf{a}_2 \cdot \mathbf{a}_2 \end{bmatrix} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}, \qquad AA^{\mathsf T} = \begin{bmatrix} 1 & 1 & 0 \\ 1 & 2 & 1 \\ 0 & 1 & 1 \end{bmatrix}. $$
两者都对称，但大小不同。列之间的夹角为$\cos\theta = 1/(\sqrt2\sqrt2) = \tfrac12$，因此$\theta = 60^\circ$。
:::

::: pitfall pit:transpose-order
$(AB)^{\mathsf T}$等于$B^{\mathsf T}A^{\mathsf T}$，而不是$A^{\mathsf T}B^{\mathsf T}$。对于一个$2 \times 3$矩阵$A$和一个$3 \times 4$矩阵$B$，其乘积$A^{\mathsf T}B^{\mathsf T}$甚至没有定义。
:::

::: pitfall pit:symmetric-product
两个对称矩阵的乘积通常不对称。$(AB)^{\mathsf T} = B^{\mathsf T}A^{\mathsf T} = BA$，仅当$AB$且$A$与$B$可交换时成立。
:::

::: check chk:transpose
1. 写出$\begin{bmatrix} 1 & 0 & 2 \\ 3 & -1 & 4 \end{bmatrix}$的转置。
2. 证明对于每个方阵$A$，$A + A^{\mathsf T}$是对称的。
3. 对于$\mathbf{u} = (1, 2)$，计算$2 \times 2$矩阵$\mathbf{u}\mathbf{u}^{\mathsf T}$和数值$\mathbf{u}^{\mathsf T}\mathbf{u}$。
:::

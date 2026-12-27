---
title: 谱定理
---

正交矩阵（@def:orthogonal-matrix）是列向量两两正交且都是单位向量的方阵$Q$。于是$Q^{\mathsf T}Q = I$，所以$Q^{-1} = Q^{\mathsf T}$，并且$Q$保持长度和点积：$(Q\mathbf{x}) \cdot (Q\mathbf{y}) = \mathbf{x}^{\mathsf T}Q^{\mathsf T}Q\mathbf{y} = \mathbf{x} \cdot \mathbf{y}$。它的行向量也两两正交且都是单位向量，因为$Q^{\mathsf T}$是$Q$的逆矩阵，所以$QQ^{\mathsf T} = I$。

::: definition def:spectral-decomposition (谱分解)
方阵$A$的**谱分解**是一种分解
$$ A = Q\Lambda Q^{\mathsf T} $$
其中$Q$是正交矩阵，$\Lambda$是对角矩阵。$\Lambda$的对角元素$\lambda_1, \dots, \lambda_n$是$A$的特征值，$Q$的列$\mathbf{q}_1, \dots, \mathbf{q}_n$是正交归一的特征向量：$A\mathbf{q}_k = \lambda_k\mathbf{q}_k$。
:::

最后一句话可由$AQ = Q\Lambda Q^{\mathsf T}Q = Q\Lambda$推出：$AQ$的第$k$列是$A\mathbf{q}_k$，$Q\Lambda$的第$k$列是$\lambda_k\mathbf{q}_k$。反过来，把$n$个正交归一的特征向量作为$Q$的列，就得到$AQ = Q\Lambda$，从而$A = Q\Lambda Q^{\mathsf T}$。谱分解也是一种对角化$A = S\Lambda S^{-1}$，即第 8 章中的对角化，并且这里特征向量构成的矩阵是正交矩阵，所以它的逆矩阵就是它的转置。

## 定理

::: theorem thm:spectral-real (谱定理)
实方阵$A$有谱分解$A = Q\Lambda Q^{\mathsf T}$，其中$Q$是实正交矩阵、$\Lambda$是实对角矩阵，当且仅当$A$是对称矩阵。
:::

::: proof
若$A = Q\Lambda Q^{\mathsf T}$，则$A^{\mathsf T} = (Q^{\mathsf T})^{\mathsf T}\Lambda^{\mathsf T}Q^{\mathsf T} = Q\Lambda Q^{\mathsf T} = A$，因为对角矩阵等于其转置。

为了证明反方向，我们对矩阵的大小$n$作归纳。一个$1 \times 1$矩阵$[a]$是$[1][a][1]$。设$n \ge 2$，并假设每个大小为$n - 1$的实对称矩阵都有谱分解。设$A$是大小为$n$的实对称矩阵。

由代数基本定理，$A$的特征多项式有一个根，可能是复数。根据@thm:symmetric-real-eigenvalues，这个根$\lambda_1$是实数，并且有实特征向量。把它除以它的长度，得到单位特征向量$\mathbf{q}_1$。把$\mathbf{q}_1$扩充为$\mathbb{R}^n$的一组正交归一基$\mathbf{q}_1, \mathbf{w}_2, \dots, \mathbf{w}_n$：添加$n - 1$个向量使它们构成一组基，再作@thm:gram-schmidt中的 Gram-Schmidt 过程，该过程会保持$\mathbf{q}_1$为第一个向量。设$Q_1$是以这些向量为列的正交矩阵，并考虑$B = Q_1^{\mathsf T}AQ_1$。

$B$的第一列是$Q_1^{\mathsf T}A\mathbf{q}_1 = \lambda_1 Q_1^{\mathsf T}\mathbf{q}_1 = \lambda_1\mathbf{e}_1$，因为$Q_1^{\mathsf T}$的行是$Q_1$的正交归一列向量。矩阵$B$是对称的：$B^{\mathsf T} = Q_1^{\mathsf T}A^{\mathsf T}Q_1 = B$。所以它的第一行也是$\lambda_1\mathbf{e}_1^{\mathsf T}$，并且
$$ Q_1^{\mathsf T}AQ_1 = \begin{bmatrix} \lambda_1 & \mathbf{0}^{\mathsf T} \\ \mathbf{0} & C \end{bmatrix} $$
其中$C$是大小为$n - 1$的实对称矩阵。由归纳假设$C = Q_2\Lambda_2Q_2^{\mathsf T}$。令
$$ Q = Q_1\begin{bmatrix} 1 & \mathbf{0}^{\mathsf T} \\ \mathbf{0} & Q_2 \end{bmatrix}, \qquad \Lambda = \begin{bmatrix} \lambda_1 & \mathbf{0}^{\mathsf T} \\ \mathbf{0} & \Lambda_2 \end{bmatrix} . $$
块矩阵具有正交列，且正交矩阵的乘积仍是正交矩阵，因为$(Q_1P)^{\mathsf T}(Q_1P) = P^{\mathsf T}Q_1^{\mathsf T}Q_1P = I$。将块相乘得到$Q^{\mathsf T}AQ = \Lambda$，所以$A = Q\Lambda Q^{\mathsf T}$。
:::

::: lean thm:spectral-real
:::

这个证明先找出一个特征向量，把它分离出来，再在与其正交的空间上重复。对称性完成了两项工作：一是使特征值成为实数；二是使$B$的第一行在第一个元素之后都为零，于是大小为$n - 1$的问题再次成为对称问题。

这里有三个结论。每个对称矩阵都可以对角化，即使某个特征值是重根。如果一个特征值是特征多项式的$m$重根，它在$\Lambda$的对角线上出现$m$次，所以在$Q$的列中有$m$个属于它的正交归一特征向量。并且，由@thm:symmetric-real-eigenvalues，不同特征值的特征空间两两正交。要手算$Q$，可对每个特征空间取一组正交归一基；如果特征空间的维数达到 2 或更大，就用 Gram-Schmidt 过程。

::: example ex:sym-three-spectral (一个具有重特征值的谱分解)
继续 @ex:sym-three-eigen。特征值 4 给出 $\mathbf{q}_1 = (1, 1, 1)/\sqrt3$。特征值 1 的特征子空间是平面 $x_1 + x_2 + x_3 = 0$。从 $\mathbf{w} = (1, -1, 0)$ 开始，取 $\mathbf{q}_2 = (1, -1, 0)/\sqrt2$。平面内另一个与 $\mathbf{q}_2$ 垂直的向量满足 $x_1 + x_2 + x_3 = 0$ 和 $x_1 - x_2 = 0$，例如 $(1, 1, -2)$，因此 $\mathbf{q}_3 = (1, 1, -2)/\sqrt6$。然后
$$ A = \begin{bmatrix} \tfrac{1}{\sqrt3} & \tfrac{1}{\sqrt2} & \tfrac{1}{\sqrt6} \\ \tfrac{1}{\sqrt3} & -\tfrac{1}{\sqrt2} & \tfrac{1}{\sqrt6} \\ \tfrac{1}{\sqrt3} & 0 & -\tfrac{2}{\sqrt6} \end{bmatrix} \begin{bmatrix} 4 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} \tfrac{1}{\sqrt3} & \tfrac{1}{\sqrt3} & \tfrac{1}{\sqrt3} \\ \tfrac{1}{\sqrt2} & -\tfrac{1}{\sqrt2} & 0 \\ \tfrac{1}{\sqrt6} & \tfrac{1}{\sqrt6} & -\tfrac{2}{\sqrt6} \end{bmatrix} . $$
平面内的任何其他正交单位向量对同样适用，因此$Q$在此处不唯一。对于具有$n$个不同特征值的矩阵，$Q$在列的顺序及其符号方面不唯一。
:::

::: pitfall pit:sym-repeated
对于重根特征值，通过消元法求得的特征向量一般不正交：@ex:sym-three-eigen找到$(1, -1, 0)$和$(1, 0, -1)$，其点积为1。在将向量填入$Q$之前，需在每个特征子空间内进行正交化。来自不同特征子空间的向量无需处理；它们已经正交。
:::

## 投影的和

按列乘以行展开 $Q\Lambda Q^{\mathsf T}$。矩阵 $Q\Lambda$的第 $k$列是 $\lambda_k\mathbf{q}_k$，矩阵 $Q^{\mathsf T}$的第 $k$行是 $\mathbf{q}_k^{\mathsf T}$。

::: proposition prop:spectral-sum (谱和)
若$A = Q\Lambda Q^{\mathsf T}$，其中$Q$的列为$\mathbf{q}_1, \dots, \mathbf{q}_n$，则
$$ A = \lambda_1\mathbf{q}_1\mathbf{q}_1^{\mathsf T} + \lambda_2\mathbf{q}_2\mathbf{q}_2^{\mathsf T} + \dots + \lambda_n\mathbf{q}_n\mathbf{q}_n^{\mathsf T} , \qquad A\mathbf{x} = \sum_{k=1}^n \lambda_k\, (\mathbf{q}_k \cdot \mathbf{x})\, \mathbf{q}_k . $$ {#eq:spectral-sum}
每个$P_k = \mathbf{q}_k\mathbf{q}_k^{\mathsf T}$都是对称的，秩为 1，对$j \neq k$满足$P_k^2 = P_k$和$P_jP_k = 0$，并且$P_1 + \dots + P_n = I$。
:::

::: proof
一个列向量为$\mathbf{c}_k$的$n \times n$矩阵与一个行向量为$\mathbf{r}_k^{\mathsf T}$的$n \times n$矩阵的乘积是$\sum_k \mathbf{c}_k\mathbf{r}_k^{\mathsf T}$，这是由第 3 章中矩阵乘积的“列乘行”形式得到的。取$\mathbf{c}_k = \lambda_k\mathbf{q}_k$和$\mathbf{r}_k = \mathbf{q}_k$，就得到第一个公式。将它用于$\mathbf{x}$，并取$\mathbf{q}_k^{\mathsf T}\mathbf{x} = \mathbf{q}_k \cdot \mathbf{x}$，就得到第二个公式。接着，$P_jP_k = \mathbf{q}_j(\mathbf{q}_j^{\mathsf T}\mathbf{q}_k)\mathbf{q}_k^{\mathsf T}$，而$\mathbf{q}_j^{\mathsf T}\mathbf{q}_k$在$j = k$时为 1，否则为 0。所有$P_k$的和是$QIQ^{\mathsf T} = I$。
:::

矩阵$P_k$把$\mathbf{x}$变为$(\mathbf{q}_k \cdot \mathbf{x})\mathbf{q}_k$，这就是第 1 章中$\mathbf{x}$在$\mathbf{q}_k$所在直线上的正交投影。所以@eq:spectral-sum说明了$A$如何起作用：把$\mathbf{x}$分解为沿各特征向量直线的分量，把每个分量乘上它的特征值，再相加。@fig:spectral-rank-one对@fig:symmetric-opening中的矩阵$S$演示了这一过程。

::: figure fig:spectral-rank-one {fig=a1-spectral-rank-one width=0.95}
由谱和公式，$S\mathbf{x}$，其中$S = 4\mathbf{q}_1\mathbf{q}_1^{\mathsf T} + 2\mathbf{q}_2\mathbf{q}_2^{\mathsf T}$，$\mathbf{x} = (1, 0)$。(a)$\mathbf{x}$在两条特征向量直线上的分量$\mathbf{p}_1 = (\tfrac12, \tfrac12)$和$\mathbf{p}_2 = (\tfrac12, -\tfrac12)$。(b) 它们分别被拉伸为$4\mathbf{p}_1 = (2, 2)$和$2\mathbf{p}_2 = (1, -1)$。(c) 它们的和是$S\mathbf{x} = (3, 1)$。
:::

谱和使计算$A$的函数变得容易。由于$P_jP_k = 0$和$P_k^2 = P_k$，
$$ A^2 = \sum_k \lambda_k^2 P_k , \qquad A^m = Q\Lambda^mQ^{\mathsf T} = \sum_k \lambda_k^m P_k , $$
若没有特征值为 0，则$A^{-1} = \sum_k \lambda_k^{-1}P_k$。当所有特征值均非负时，矩阵$\sum_k \sqrt{\lambda_k}\, P_k$是对称的，其平方为$A$。@exr:sym-square-root表明，它正是唯一具有非负特征值的平方根。

该定理还给出了@sec:rayleigh中用到的一个事实。对称矩阵所有元素的平方和等于$A^{\mathsf T}A = A^2 = Q\Lambda^2Q^{\mathsf T}$的对角元素之和。$Q\Lambda^2Q^{\mathsf T}$的第$i$个对角元素是$\sum_k q_{ik}^2\lambda_k^2$，对$i$求和得$\sum_k \lambda_k^2$，因为$Q$的每个列向量的长度都是 1。所以
$$ \sum_{i,j} a_{ij}^2 = \lambda_1^2 + \lambda_2^2 + \dots + \lambda_n^2 . $$ {#eq:sym-sum-squares}

::: check chk:sym-spectral
1. 求$\begin{bmatrix} 1 & 3 \\ 3 & 1 \end{bmatrix}$的谱分解。
2. 将$\begin{bmatrix} 2 & 0 \\ 0 & 5 \end{bmatrix}$表示为谱和。投影$P_1$和$P_2$是什么？
3. 一个对称矩阵的特征值为 2 和 $-1$，对应的单位特征向量为 $\mathbf{q}_1 = (3, 4)/5$ 和 $\mathbf{q}_2 = (-4, 3)/5$。求该矩阵。
:::

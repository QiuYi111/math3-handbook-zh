---
title: 双线性型
---

## 二次型及其矩阵

::: definition def:form-bilinear (双线性型)
设$V$是域$F$上的向量空间。$V$上的**双线性型**是一个映射$B : V \times V \to F$，当另一个分量固定时，它对每个分量都是线性的：
$$ B(au + bu', v) = aB(u, v) + bB(u', v), \qquad B(u, av + bv') = aB(u, v) + bB(u, v') . $$
它对所有$u$和$v$，当$B(u, v) = B(v, u)$时是对称的，当$B(u, v) = -B(v, u)$时是反对称的。
:::

::: lean def:form-bilinear
:::

这里有四个例子。

- 点积$B(x, y) = x_1y_1 + \dots + x_ny_n$在$F^n$上是对称的。
- $B(x, y) = x_1y_1 + x_2y_2 + x_3y_3 - x_4y_4$是$\mathbb{R}^4$上的对称形式，且$B(x, x)$可以为负。物理用它来度量空间和时间的间隔。
- 有符号面积$B(u, v) = u_1v_2 - u_2v_1$在$F^2$上是反对称的，且对每个$v$都有$B(v, v) = 0$。
- 关于$n \times n$矩阵，$B(X, Y) = \operatorname{tr}(XY)$是对称的。

Hermite 内积不是双线性的，因为它在第一个分量上是共轭线性的。@sec:form-hermitian讨论这类形式。

::: definition def:form-matrix (双线性型的矩阵)
设$v_1, \dots, v_n$是$V$的一组基。**型的矩阵**，即$B$在这组基下的矩阵，是$n \times n$矩阵$A$，其元素为$a_{ij} = B(v_i, v_j)$。
:::

::: lean def:form-matrix
:::

如果$x$和$y$是$u$和$v$的坐标向量，那么双线性性质给出
$$ B(u, v) = \sum_{i,j} x_iy_jB(v_i, v_j) = x^{\mathsf T}Ay . $$ {#eq:form-matrix}
于是域$F$上的每个$n \times n$矩阵$A$都在$F^n$上定义了一个双线性型，而$V$上的每个双线性型在给定基下也恰好来自一个矩阵。该型是对称的当且仅当$A^{\mathsf T} = A$，是反对称的当且仅当$A^{\mathsf T} = -A$。标准基下有符号面积的矩阵是$\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$。

## 基变换

设$w_1, \dots, w_n$是另一组基，且$w_j = \sum_i p_{ij}v_i$。因此$P$的列是新基向量在旧基下的坐标。于是
$$ B(w_i, w_j) = (Pe_i)^{\mathsf T}A(Pe_j) = (P^{\mathsf T}AP)_{ij} . $$
新矩阵是$P^{\mathsf T}AP$。对线性算子，规则是$P^{-1}AP$，所以双线性型和算子是不同对象，尽管两者都有方阵。

::: definition def:form-congruent (合同矩阵)
域$F$上的两个$n \times n$矩阵$A$和$A'$是**合同矩阵**，当存在可逆矩阵$P$使得$A' = P^{\mathsf T}AP$。
:::

::: lean def:form-congruent
:::

合同是等价关系，两个矩阵合同当且仅当它们是同一个双线性型在两组基下的矩阵。合同矩阵有相同的秩，因为$P$和$P^{\mathsf T}$可逆。行列式可以改变：$\det(P^{\mathsf T}AP) = (\det P)^2\det A$。所以它乘以$F$中的一个非零平方。在$\mathbb{R}$上其符号不变，在$\mathbb{C}$上它不提供信息。

当$P$是正交矩阵时，$P^{\mathsf T} = P^{-1}$，合同也就是相似。这就是 A1 的情形，其中主轴来自一个正交的$P$。一般地，$A$的特征值不是该型的合同不变量。例如，$\operatorname{diag}(1, 1)$和$\operatorname{diag}(4, 9)$与$P = \operatorname{diag}(2, 3)$合同。

@fig:form-congruence展示了同一个型的两种基表示。

::: figure fig:form-congruence {fig=a2-form-congruence width=0.95}
型$Q(x) = 2x_1^2 + 2x_1x_2 + x_2^2$及其水平曲线$Q = 1$（彩色）。左：标准基，矩阵为$\begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$。右：基$w_1 = (1, 0)$、$w_2 = (-\frac12, 1)$，其矩阵为$\operatorname{diag}(2, \frac12)$。向量$w_1$和$w_2$不垂直，但$B(w_1, w_2) = 0$。它们位于椭圆的两条共轭直径的端点：一条直径端点处的切线与另一条直径平行。
:::

## 根型与非退化型

双线性型给出一个线性映射$\beta : V \to V^*$，到第 3 章的对偶空间，其中$\beta(u) = B(u, \cdot)$。在对偶基下，其矩阵是$A^{\mathsf T}$。

::: definition def:form-nondegenerate (非退化形式)
对称或反对称型$B$的**根**是子空间$\operatorname{rad} B$，它由满足对$V$中每个$v$都有$B(u, v) = 0$的向量$u$组成。该型**非退化**当且仅当$\operatorname{rad} B = 0$。
:::

::: lean def:form-nondegenerate
:::

根是$\beta$的核，在坐标下也是$A$的零空间。所以对有限维$V$，以下条件等价：$B$非退化，$\beta : V \to V^*$是同构，且$\det A \neq 0$。点积是非退化的。$F^2$上的型$x_1y_1$是退化的，其根由$(0, 1)$张成。型的秩是$A$的秩，即$n - \dim \operatorname{rad} B$。

非退化型为每个子空间$W$定义了正交空间$W^\perp = \{ v : B(w, v) = 0 \text{ for all } w \text{ in } W \}$，且$\dim W + \dim W^\perp = \dim V$（@exr:form-perp-dim）。但$W \cap W^\perp$可以不为零。对于$x^2 - y^2$，过$(1, 1)$的直线与自身正交。满足$B(v, v) = 0$的向量$v \neq 0$称为[各向同性向量]{.idx}。@fig:form-opening中的灰线由各向同性向量组成。

::: check chk:form-bilinear
求$B(x, y) = x_1y_2 + x_2y_1 + 3x_2y_2$在$\mathbb{R}^2$上的矩阵。$B$是对称的吗？它是非退化的吗？在基$(1, 0)$、$(1, 1)$下，求其矩阵。
:::

---
title: 正规方程
---

在@ex:lsq-opening中，我们利用平面$C(A)$的一个法向量求出了残差。对于@eq:lsq-four-points中的四个点，列空间是$\mathbb{R}^4$中的一个平面，它的正交补也是一个平面，所以没有单独一个法向量可用。我们需要一种对任意$A$都适用的方法。残差必须与$A$的每一列都正交，这些条件就是关于$\hat{\mathbf{x}}$的$n$个线性方程。

## 这些方程

$A$的各列是$A^{\mathsf T}$的各行。所以对$\mathbb{R}^m$中的向量$\mathbf{r}$，$A^{\mathsf T}\mathbf{r}$的第$j$个分量是第$j$列与$\mathbf{r}$的点积$\mathbf{a}_j \cdot \mathbf{r}$。因此，$\mathbf{r}$与每一列都正交，从而与$C(A)$整体正交，当且仅当$A^{\mathsf T}\mathbf{r} = \mathbf{0}$。这就是@prop:fundamental-orthogonality的$C(A)^{\perp} = N(A^{\mathsf T})$。

::: theorem thm:normal-equations (正规方程)
设$A$为一个$m \times n$矩阵，$\mathbf{b}$是$\mathbb{R}^m$维的向量。向量$\hat{\mathbf{x}}$为$\mathbb{R}^n$维，当且仅当它是$A\mathbf{x} = \mathbf{b}$的最小二乘解。
$$ A^{\mathsf T}A\,\hat{\mathbf{x}} = A^{\mathsf T}\mathbf{b} . $$ {#eq:lsq-normal-equations}
:::

::: proof
由@prop:lsq-projection可知，$\hat{\mathbf{x}}$是最小二乘解，当且仅当$A\hat{\mathbf{x}}$是$\mathbf{b}$在$C(A)$上的正交投影$\mathbf{p}$。向量$A\hat{\mathbf{x}}$总属于$C(A)$。所以由@def:orthogonal-projection以及投影的唯一性，$A\hat{\mathbf{x}} = \mathbf{p}$当且仅当$\mathbf{b} - A\hat{\mathbf{x}}$属于$C(A)^{\perp}$。由上面的注记，这当且仅当$A^{\mathsf T}(\mathbf{b} - A\hat{\mathbf{x}}) = \mathbf{0}$，也就是@eq:lsq-normal-equations。
:::

::: lean thm:normal-equations
:::

::: definition def:normal-equations (正则方程)
对$m \times n$矩阵$A$和$\mathbb{R}^m$中的向量$\mathbf{b}$，$n \times n$方程组$A^{\mathsf T}A\mathbf{x} = A^{\mathsf T}\mathbf{b}$是$A\mathbf{x} = \mathbf{b}$的**正规方程组**。
:::

这个名称表示残差与列空间正交，也就是残差垂直。同样的方程在@eq:orth-normal-equations中出现过，用来求投影的系数。要从$A\mathbf{x} = \mathbf{b}$得到这些方程，在两边左乘$A^{\mathsf T}$。新方程组是方阵。下面@thm:least-squares-unique表明它总有解，即使$A\mathbf{x} = \mathbf{b}$无解。

::: example ex:lsq-normal-opening (再次来看开头的例子)
对于$A$，其列分别为$(1, 1, 0)$和$(0, 1, 1)$以及$\mathbf{b} = (1, 0, 0)$，
$$ A^{\mathsf T}A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}, \qquad A^{\mathsf T}\mathbf{b} = \begin{bmatrix} 1 \\ 0 \end{bmatrix} . $$
系统 $2x_1 + x_2 = 1$、$x_1 + 2x_2 = 0$得 $x_1 = -2x_2$，然后 $-3x_2 = 1$，因此 $\hat{\mathbf{x}} = (\tfrac23, -\tfrac13)$，如 @ex:lsq-opening所示。残差 $\mathbf{r} = (\tfrac13, -\tfrac13, \tfrac13)$满足 $A^{\mathsf T}\mathbf{r} = (\tfrac13 - \tfrac13, -\tfrac13 + \tfrac13) = \mathbf{0}$。
:::

::: example ex:lsq-normal-line (四个点)
对于@eq:lsq-four-points中的四个点，
$$ A^{\mathsf T}A = \begin{bmatrix} 4 & 6 \\ 6 & 14 \end{bmatrix}, \qquad A^{\mathsf T}\mathbf{b} = \begin{bmatrix} 1 + 2 + 2 + 4 \\ 0 + 2 + 4 + 12 \end{bmatrix} = \begin{bmatrix} 9 \\ 18 \end{bmatrix} . $$
$A^{\mathsf T}A$的元素是$4$个点，$\sum t_i = 6$和$\sum t_i^2 = 14$。将第二式$6c + 14d = 18$减去$\tfrac32$倍的第一式$4c + 6d = 9$，得到$5d = 4.5$。因此$d = 0.9$和$c = (9 - 5.4)/4 = 0.9$，最佳直线是$y = 0.9 + 0.9t$。@sec:fitting画出它。
:::

也可以用微积分得到正规方程。平方和$E(\mathbf{x}) = \lVert \mathbf{b} - A\mathbf{x} \rVert^2$是关于$x_1, \dots, x_n$的二次多项式，在它取最小值时，每个偏导数都为 0。对$x_j$的导数是$-2\,\mathbf{a}_j \cdot (\mathbf{b} - A\mathbf{x})$，所以条件又是$A^{\mathsf T}(\mathbf{b} - A\mathbf{x}) = \mathbf{0}$。微积分表明这些条件是必要的。而@thm:best-approximation的几何性质说明得更多：每个解都给出最小值，而不仅仅是驻点。

## 当解是唯一的时

正规方程可能有多个解，如@ex:lsq-not-unique所示。是否如此只取决于$A$的列。

::: theorem thm:ata-invertible ($A^{\mathsf T}A$的秩)
设$A$是$m \times n$矩阵。则$N(A^{\mathsf T}A) = N(A)$，且$\operatorname{rank}(A^{\mathsf T}A) = \operatorname{rank} A$。$n \times n$矩阵$A^{\mathsf T}A$可逆，当且仅当$A$的列线性无关。
:::

::: proof
如果$A\mathbf{x} = \mathbf{0}$，那么$A^{\mathsf T}A\mathbf{x} = \mathbf{0}$。如果$A^{\mathsf T}A\mathbf{x} = \mathbf{0}$，那么
$$ 0 = \mathbf{x}^{\mathsf T}A^{\mathsf T}A\mathbf{x} = (A\mathbf{x})^{\mathsf T}(A\mathbf{x}) = \lVert A\mathbf{x} \rVert^2 , $$
所以 $A\mathbf{x} = \mathbf{0}$。因此 $N(A^{\mathsf T}A) = N(A)$，如 @prop:orth-gram-invertible所示。两个矩阵都有 $n$列，所以由 @thm:rank-nullity可知，它们的秩为 $n$减去相同的零度。方阵 $A^{\mathsf T}A$可逆当且仅当它的零空间是 $\{\mathbf{0}\}$，即当 $N(A) = \{\mathbf{0}\}$，并且由 @prop:independence-test可知，这说明矩阵 $A$的列向量线性无关。
:::

::: theorem thm:least-squares-unique (最小二乘解的集合)
设$A$为一个$m \times n$矩阵，$\mathbf{b}$是$\mathbb{R}^m$的向量。正规方程总是有解。若$\hat{\mathbf{x}}$是一个解，则所有最小二乘解的集合是$\hat{\mathbf{x}} + N(A)$。如果$A$的列向量线性无关，则最小二乘解是唯一的：
$$ \hat{\mathbf{x}} = (A^{\mathsf T}A)^{-1}A^{\mathsf T}\mathbf{b}, \qquad A\hat{\mathbf{x}} = A(A^{\mathsf T}A)^{-1}A^{\mathsf T}\mathbf{b} = \mathbf{p} . $$
:::

::: proof
由@prop:lsq-projection可知，最小二乘解存在，且由@thm:normal-equations可知，它满足正规方程。现在设$\hat{\mathbf{x}}$为一个解。向量$\mathbf{x}$是另一个解当且仅当$A^{\mathsf T}A(\mathbf{x} - \hat{\mathbf{x}}) = \mathbf{0}$，即当且仅当$\mathbf{x} - \hat{\mathbf{x}}$位于$N(A^{\mathsf T}A) = N(A)$中，由@thm:ata-invertible得证。若列向量线性无关，则$N(A) = \{\mathbf{0}\}$成立，且$A^{\mathsf T}A$可逆，从而得到该公式。最后一项等于@eq:orth-projection-matrix。
:::

矩阵$P = A(A^{\mathsf T}A)^{-1}A^{\mathsf T}$是@prop:orth-projection-matrix的投影矩阵。该定理指出，最小二乘拟合$A\hat{\mathbf{x}}$为$P\mathbf{b}$，残差为$(I - P)\mathbf{b}$。

::: example ex:lsq-normal-dependent (相关列)
在@ex:lsq-not-unique中，列是$(1, 1)$、$(1, 1)$和$\mathbf{b} = (1, 3)$。正规方程是
$$ \begin{bmatrix} 2 & 2 \\ 2 & 2 \end{bmatrix}\mathbf{x} = \begin{bmatrix} 4 \\ 4 \end{bmatrix} , $$
这些解是$(2, 0) + s(-1, 1)$，其中$s$任意。由定理可知，零空间$N(A)$是经过$(-1, 1)$的直线。在这些解中，长度最短的解是$(1, 1)$，因为它与$(-1, 1)$正交。第 13 章用奇异值分解，对任意$A$求出这个最短解。
:::

::: example ex:lsq-through-origin (过原点的一条直线)
把$y = d\,t$拟合到点$(t_1, y_1), \dots, (t_m, y_m)$上，其中不是所有$t_i$都等于$0$。这里$A$是单列矩阵$\mathbf{t} = (t_1, \dots, t_m)$，正规方程是$1 \times 1$方程组$(\mathbf{t} \cdot \mathbf{t})\,d = \mathbf{t} \cdot \mathbf{y}$。所以
$$ \hat d = \frac{\mathbf{t} \cdot \mathbf{y}}{\mathbf{t} \cdot \mathbf{t}} = \frac{t_1 y_1 + \dots + t_m y_m}{t_1^2 + \dots + t_m^2} , $$
$\mathbf{y}$在过$\mathbf{t}$的直线上的投影系数。对于@eq:lsq-four-points中的四个点，$\hat d = 18/14 = 9/7$。
:::

## 平行六面体的体积

矩阵$A^{\mathsf T}A$保存了列向量的点积$\mathbf{a}_i \cdot \mathbf{a}_j$，因此它知道这些向量的长度和夹角。它还知道它们所张成的平行六面体的体积。在第七章中，$|\det A|$测量了由$n$个$\mathbb{R}^n$（@thm:det-volume）构成的向量所张成的体积。对于$n$个位于$\mathbb{R}^m$中的向量，若$m > n$则不存在平方矩阵，但$A^{\mathsf T}A$是平方矩阵。

以$\mathbf{a}_1, \dots, \mathbf{a}_n$为棱的平行多面体的$n$维体积等于底乘高，反复如此。它的 1 维体积是长度$\lVert \mathbf{a}_1 \rVert$。每增加一条棱$\mathbf{a}_k$，体积就乘以它的高，即$\mathbf{a}_k$中正交于$\mathbf{a}_1, \dots, \mathbf{a}_{k-1}$的那一部分$\mathbf{v}_k$的长度。在 Gram-Schmidt 过程中，这些长度就是$R$的对角元$r_{kk} = \lVert \mathbf{v}_k \rVert$（@thm:gram-schmidt）。所以体积是$r_{11} r_{22} \cdots r_{nn}$。

::: proposition prop:lsq-gram-determinant (体积来自 $A^{\mathsf T}A$)
设$A$为一个$m \times n$矩阵，其列向量$\mathbf{a}_1, \dots, \mathbf{a}_n$线性无关。则$\det(A^{\mathsf T}A) > 0$，且$\sqrt{\det(A^{\mathsf T}A)}$是边长为$\mathbf{a}_1, \dots, \mathbf{a}_n$的平行otope的$n$维体积$r_{11} \cdots r_{nn}$。当$m = n$时，它为$|\det A|$。
:::

::: proof
将$A = QR$写成@thm:qr的形式。$Q$的列向量是正交归一的，所以$Q^{\mathsf T}Q = I$和
$$ A^{\mathsf T}A = R^{\mathsf T}Q^{\mathsf T}QR = R^{\mathsf T}R . $$
由@thm:det-product和@prop:det-transpose得$\det(A^{\mathsf T}A) = (\det R)^2$。矩阵$R$是上三角矩阵，因此$\det R = r_{11} \cdots r_{nn} > 0$。当$m = n$时，$\det(A^{\mathsf T}A) = \det(A^{\mathsf T})\det A = (\det A)^2$。
:::

对于两个向量，行列式是$\lVert \mathbf{a}_1 \rVert^2 \lVert \mathbf{a}_2 \rVert^2 - (\mathbf{a}_1 \cdot \mathbf{a}_2)^2 = \lVert \mathbf{a}_1 \rVert^2 \lVert \mathbf{a}_2 \rVert^2 \sin^2\theta$，底边的平方$\lVert \mathbf{a}_1 \rVert$乘以高$\lVert \mathbf{a}_2 \rVert \sin\theta$。

::: example ex:lsq-area (开口平面的面积)
对于列向量$(1, 1, 0)$和$(0, 1, 1)$，以及$\det(A^{\mathsf T}A) = 2 \cdot 2 - 1 \cdot 1 = 3$。它们张成的平行四边形面积为$\sqrt3$。第一章中的叉积结果一致：$(1, 1, 0) \times (0, 1, 1) = (1, -1, 1)$的长度为$\sqrt3$。叉积仅在$\mathbb{R}^3$中成立，而$\sqrt{\det(A^{\mathsf T}A)}$在每一个$\mathbb{R}^m$中都成立。
:::

::: pitfall pit:lsq-no-inverse
不要在$A$不是方阵时写$(A^{\mathsf T}A)^{-1} = A^{-1}(A^{\mathsf T})^{-1}$。非方阵没有逆矩阵，而规则$(BC)^{-1} = C^{-1}B^{-1}$需要方阵可逆因子。如果强行应用该规则，会得到$\hat{\mathbf{x}} = A^{-1}\mathbf{b}$，这毫无意义。当$A$是方阵且可逆时，该规则成立，此时$\hat{\mathbf{x}} = A^{-1}\mathbf{b}$是普通解，残差为$\mathbf{0}$。
:::

::: pitfall pit:lsq-normal-accuracy
正规方程在精确算术中是正确的，但计算机在形成$A^{\mathsf T}A$时可能会丢失一半有效数字。@sec:least-squares-qr说明了这一现象以及QR分解如何避免它。
:::

::: check chk:normal-equations
1. 写出 $x_1 = 1$、$x_2 = 1$、$x_1 + x_2 = 0$ 的正规方程，并求解它们。
2. 证明对于每个矩阵$A$，$A^{\mathsf T}A$具有对称性。
3. 一个$5 \times 3$矩阵$A$的秩为2。$A\mathbf{x} = \mathbf{b}$的最小二乘解集合的维数是多少？
4. 求平行四边形在$\mathbb{R}^4$中，以边$(1, 1, 1, 1)$和$(1, 0, 0, 1)$为邻边的面积。
:::

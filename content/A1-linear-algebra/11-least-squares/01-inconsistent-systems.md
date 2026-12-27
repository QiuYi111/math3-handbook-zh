---
title: 当 Ax = b 没有解时
---

一个学生三次测量桌子的长度，读数分别为5.1、4.9和5.3分米。未知长度$x$必须满足三个方程$x = 5.1$、$x = 4.9$和$x = 5.3$，没有任何一个数值同时满足这三个方程。然而，这位学生心中有一个不错的答案：平均值$5.1$。本节说明了平均值在何种意义上是最佳答案，并且这一思想可推广到任何系统$A\mathbf{x} = \mathbf{b}$。

## 方程太多

平面内的四个点$(0, 1)$、$(1, 2)$、$(2, 2)$和$(3, 4)$几乎共线。一条通过这四个点的直线$y = c + dt$将满足关于两个未知数$c$和$d$的四个方程：
$$ \begin{aligned} c &= 1 \\ c + d &= 2 \\ c + 2d &= 2 \\ c + 3d &= 4 \end{aligned} \qquad\text{or}\qquad \begin{bmatrix} 1 & 0 \\ 1 & 1 \\ 1 & 2 \\ 1 & 3 \end{bmatrix} \begin{bmatrix} c \\ d \end{bmatrix} = \begin{bmatrix} 1 \\ 2 \\ 2 \\ 4 \end{bmatrix} . $$ {#eq:lsq-four-points}
前两个方程给出$c = 1$和$d = 1$，而第三个方程要求$1 + 2 = 2$，这是错的。因此该方程组无解：向量$\mathbf{b} = (1, 2, 2, 4)$不在$4 \times 2$矩阵的列空间里。这种情况很常见。行多于列的矩阵，其列空间在$\mathbb{R}^m$中至多是$n$维的，其中$m > n$。带有微小误差的测量数据向量$\mathbf{b}$几乎不会落在这个列空间里。

即使没有解，我们仍可以寻找一个$\mathbf{x}$，使$A\mathbf{x}$尽可能接近$\mathbf{b}$。“接近”需要一种衡量差距的方法，我们采用第1章中的长度。

::: definition def:residual (残差)
设$A$为一个$m \times n$矩阵，$\mathbf{b}$是$\mathbb{R}^m$的向量，$\mathbf{x}$是$\mathbb{R}^n$的向量。$\mathbf{x}$的**残差**是向量$\mathbf{r} = \mathbf{b} - A\mathbf{x}$，其元素为$\mathbb{R}^m$。
:::

::: definition def:least-squares-solution (最小二乘解)
$\mathbb{R}^n$中的向量$\hat{\mathbf{x}}$是$A\mathbf{x} = \mathbf{b}$的**最小二乘解**，当且仅当它的残差长度最短：
$$ \lVert \mathbf{b} - A\hat{\mathbf{x}} \rVert \le \lVert \mathbf{b} - A\mathbf{x} \rVert \qquad\text{for every } \mathbf{x} \text{ in } \mathbb{R}^n . $$
:::

这个名字来自长度的平方。残差的第$i$个分量是第$i$个方程的误差$r_i = b_i - (A\mathbf{x})_i$，而$\lVert \mathbf{r} \rVert^2 = r_1^2 + \dots + r_m^2$。因此，最小二乘解使误差的平方和最小。长度和长度的平方在同一个$\mathbf{x}$处取到最小值。

::: example ex:lsq-mean (三个测量值)
对于桌子的例子，$A$是列$(1, 1, 1)$，且$\mathbf{b} = (5.1, 4.9, 5.3)$。平方误差之和为
$$ (5.1 - x)^2 + (4.9 - x)^2 + (5.3 - x)^2 = 3(x - 5.1)^2 + 0.08 . $$
为验证这一点，把每一项写成$((b_i - 5.1) - (x - 5.1))^2$并展开。交叉项是$-2(x - 5.1)$乘以$(0 + (-0.2) + 0.2) = 0$，其余是平方项$0^2 + 0.2^2 + 0.2^2 = 0.08$。当$x = 5.1$时，总和最小，即取平均值的时候。最小总和为$0.08$，残差为$(0, -0.2, 0.2)$。
:::

同样的计算适用于任何$m$个数$b_1, \dots, b_m$：$x = b_1, \dots, x = b_m$的最小二乘解是它们的平均值。@exr:lsq-mean-minimizes要求你证明这一点。

::: example ex:lsq-not-unique (一个非唯一解)
设$A$有两列相同，分别为$(1, 1)$和$(1, 1)$，并设$\mathbf{b} = (1, 3)$。则$A\mathbf{x} = (x_1 + x_2)(1, 1)$，而平方误差$(1 - s)^2 + (3 - s)^2$在$s = x_1 + x_2$时最小，即$s = 2$。每个满足$x_1 + x_2 = 2$的$\mathbf{x}$都是最小二乘解，例如$(2, 0)$、$(1, 1)$和$(0, 2)$。它们的残差都是$(-1, 1)$。
:::

::: example ex:lsq-other-measures (其他测量差距的方法)
最小二乘法是多种选择之一。

1. 绝对值之和$|r_1| + \dots + |r_m|$给出了最小绝对偏差法。对于数值$1$、$2$和$9$，它选取中位数$2$，而最小二乘法选取平均数$4$。大值$9$对平均数的拉扯远大于对中位数的拉扯。
2. 最大的误差$\max |r_i|$对应最小最大拟合。对于$1$、$2$和$9$，它选取$5$，即范围的中间值。
3. 这两个都不是内积的长度，因此第10章的几何学不适用，最佳$\mathbf{x}$并非来自线性方程。
:::

最小二乘法在科学中应用最广，原因就在第三点：长度的平方来自点积，因此最佳$\mathbf{x}$由投影给出，而投影是线性方程组的解。

## 几何图示

当$\mathbf{x}$遍历$\mathbb{R}^n$时，向量$A\mathbf{x}$遍历列空间$C(A)$。因此，最小二乘解使$A\hat{\mathbf{x}}$成为$C(A)$上距离$\mathbf{b}$最近的点。第10章找到了这个点。

::: proposition prop:lsq-projection (最小二乘法与投影)
设$\mathbf{p}$是$\mathbf{b}$在$C(A)$上的正交投影。向量$\hat{\mathbf{x}}$是$A\mathbf{x} = \mathbf{b}$的最小二乘解，当且仅当$A\hat{\mathbf{x}} = \mathbf{p}$。最小二乘解总是存在的，而且它们的残差都是$\mathbf{b} - \mathbf{p}$，并位于$C(A)^{\perp}$中。
:::

::: proof
列空间是$\mathbb{R}^m$的一个有限维子空间，因此由@cor:orth-basis-exists可知它有一个正交归一基，且由@prop:orth-projection-formula可知投影$\mathbf{p}$存在。由于$\mathbf{p}$位于$C(A)$中，故存在$\hat{\mathbf{x}}$使得$A\hat{\mathbf{x}} = \mathbf{p}$成立。由@thm:best-approximation可知，对每个$\mathbf{w} \neq \mathbf{p}$∈$C(A)$，有$\lVert \mathbf{b} - \mathbf{w} \rVert > \lVert \mathbf{b} - \mathbf{p} \rVert$。结合$\mathbf{w} = A\mathbf{x}$，这说明两点：若$A\hat{\mathbf{x}} = \mathbf{p}$，则$\hat{\mathbf{x}}$是最小二乘解；若$A\hat{\mathbf{x}} \neq \mathbf{p}$，则$\hat{\mathbf{x}}$的残差长于一个具有$A\mathbf{x} = \mathbf{p}$的向量$\mathbf{x}$的残差，因此$\hat{\mathbf{x}}$不是最小二乘解。残差$\mathbf{b} - \mathbf{p}$位于$C(A)^{\perp}$中，由@def:orthogonal-projection可知。
:::

::: lean prop:lsq-projection
:::

如果$\mathbf{b}$位于$C(A)$中，则$\mathbf{p} = \mathbf{b}$成立，最小二乘解就是普通解，残差为$\mathbf{0}$。因此，当存在唯一解时，最小二乘法不会改变答案。它仅在无解时提供答案。

::: example ex:lsq-opening (开篇的例子)
对于矩阵@fig:least-squares-opening的第$\mathbf{a}_1 = (1, 1, 0)$、$\mathbf{a}_2 = (0, 1, 1)$、$\mathbf{b} = (1, 0, 0)$列，平面$C(A)$的法向量是$\mathbf{n} = (1, -1, 1)$，因为$\mathbf{n} \cdot \mathbf{a}_1 = \mathbf{n} \cdot \mathbf{a}_2 = 0$。所以$C(A)^{\perp}$是经过点$\mathbf{n}$的直线，残差是向量$\mathbf{b}$在该直线上的投影。
$$ \mathbf{b} - \mathbf{p} = \frac{\mathbf{b} \cdot \mathbf{n}}{\mathbf{n} \cdot \mathbf{n}}\,\mathbf{n} = \tfrac13(1, -1, 1), \qquad \mathbf{p} = (1, 0, 0) - \tfrac13(1, -1, 1) = (\tfrac23, \tfrac13, -\tfrac13) . $$
然后 $\hat x_1\mathbf{a}_1 + \hat x_2\mathbf{a}_2 = (\hat x_1, \hat x_1 + \hat x_2, \hat x_2) = \mathbf{p}$ 得到 $\hat x_1 = \tfrac23$ 和 $\hat x_2 = -\tfrac13$。最小二乘误差是 $\lVert \mathbf{b} - \mathbf{p} \rVert^2 = \tfrac13$。
:::

这条通过法向量的路径仅在$C(A)^{\perp}$是已知的直线时才成立。@sec:normal-equations提供了一条始终有效的路径。

::: pitfall pit:lsq-scaling
将一个方程乘以一个数，不会改变有解的方程组的解，但会改变最小二乘解。方程组$x = 1$、$x = 3$的最小二乘解是$2$。把第二个方程写成$2x = 6$：和$(1 - x)^2 + (6 - 2x)^2$在$x = 2.6$处取最小值，因为在该点它的导数$-2(1 - x) - 4(6 - 2x) = 10x - 26$为 0。这时第二个方程的分量变成原来的四倍。像@exr:lsq-weighted那样，有目的地选择每个方程的比例。
:::

::: pitfall pit:lsq-vertical
对于直线$y = c + dt$，误差$r_i = y_i - (c + dt_i)$是点到直线的竖直间距，不是点到直线的距离。把$t$看成$y$的函数来拟合时，用的是水平间距，会得到另一条直线，除非所有点都在同一条直线上。
:::

::: check chk:inconsistent-systems
1. 求$x = 1$、$x = 2$、$x = 6$的最小二乘解，以及最小平方误差和。
2. 证明：点$(0, 0)$、$(1, 1)$和$(2, 1)$对应的方程组$c + dt_i = y_i$无解。
3. 如果$\mathbf{b}$与$A$的每一列都正交，那么$A\mathbf{x} = \mathbf{b}$的最小二乘解是什么？
:::

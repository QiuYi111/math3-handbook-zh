---
title: 正态向量的正交映射
---

标准正态向量$\mathbf{Z}$在$\mathbb{R}^n$中的密度为
$$ \prod_{i=1}^n \frac{1}{\sqrt{2\pi}} e^{-z_i^2/2} = (2\pi)^{-n/2} e^{-\lVert \mathbf{z} \rVert^2 / 2} . $$
它只通过点$\mathbf{z}$的长度依赖于该点。因此该分布没有特定方向：空间的旋转不会改变它。本节将这一观察转化为一种工具。在任意一组标准正交基下，标准正态向量的坐标仍相互独立，且都服从标准正态分布。这是后两节所有结果背后的事实。

## 旋转保持标准正态分布

::: proposition prop:sdist-orthogonal-invariance (正交不变性)
设$\mathbf{Z}$是$\mathbb{R}^n$中的标准正态向量，设$Q$是正交的$n \times n$矩阵，则$Q\mathbf{Z}$是标准正态向量。更一般地，若$\mathbf{X} \sim \mathcal{N}_n(\boldsymbol{\mu}, \sigma^2 I)$，则$Q\mathbf{X} \sim \mathcal{N}_n(Q\boldsymbol{\mu}, \sigma^2 I)$。
:::

::: proof
由@thm:sdist-mvn-affine可知，$Q\mathbf{X}$服从均值为$Q\boldsymbol{\mu}$、协方差矩阵为$Q(\sigma^2 I)Q^{\mathsf T} = \sigma^2 QQ^{\mathsf T} = \sigma^2 I$的正态分布，因为$Q$是正交的（@def:orthogonal-matrix）。第一个结论属于情形$\boldsymbol{\mu} = \mathbf{0}$，$\sigma = 1$。
:::

::: lean prop:sdist-orthogonal-invariance
:::

该命题需要形如$\sigma^2 I$的协方差矩阵。对于另一个$\Sigma$，$Q\mathbf{X}$的协方差矩阵$Q\Sigma Q^{\mathsf T}$一般不是$\Sigma$，而且旋转会使@fig:sdist-mvn-contours的椭圆轴发生转动。

设$\mathbf{u}_1, \ldots, \mathbf{u}_n$是$\mathbb{R}^n$（@def:orthonormal）的一个标准正交基。$\mathbf{Z}$在此基下的坐标是数$\mathbf{u}_i^{\mathsf T}\mathbf{Z}$，它们是$Q\mathbf{Z}$的分量，其中$Q$是行由$\mathbf{u}_i^{\mathsf T}$构成的矩阵。此$Q$是正交的，因此该命题给出：

$$ \text{the coordinates } \mathbf{u}_1^{\mathsf T}\mathbf{Z}, \ldots, \mathbf{u}_n^{\mathsf T}\mathbf{Z} \text{ are independent and } \mathcal{N}(0, 1) . $$ {#eq:sdist-coordinates}

::: example ex:sdist-sum-difference (两个测量值的和与差)
兰兰两次测量一个长度。她的两个读数$X_1$和$X_2$是独立且$\mathcal{N}(\mu, \sigma^2)$的。取标准正交基$\mathbf{u}_1 = \frac{1}{\sqrt 2}(1, 1)^{\mathsf T}$、$\mathbf{u}_2 = \frac{1}{\sqrt 2}(1, -1)^{\mathsf T}$，坐标轴旋转了$45^\circ$，并把其中一个反向。由@prop:sdist-orthogonal-invariance可知，这两个坐标
$$ \frac{X_1 + X_2}{\sqrt 2} \sim \mathcal{N}(\sqrt 2 \, \mu, \sigma^2) , \qquad \frac{X_1 - X_2}{\sqrt 2} \sim \mathcal{N}(0, \sigma^2) $$
彼此独立。因此，$\overline{X} = \frac{X_1 + X_2}{2}$的期望值与$X_1 - X_2$独立，也与$S^2 = \frac{(X_1 - X_2)^2}{2}$独立，而$\frac{S^2}{\sigma^2}$是标准正态变量的平方。这是$n = 2$情形的@sec:sdist-normal-sample。
:::

## 正交子空间上的投影

@eq:sdist-coordinates的坐标可以分组。设$L_1, \ldots, L_m$是$\mathbb{R}^n$的子空间，且这些子空间两两正交，并且共同张成$\mathbb{R}^n$，从而得到$\mathbb{R}^n = L_1 \oplus \cdots \oplus L_m$。设$P_j$为投影到$L_j$（@prop:orth-projection-matrix）上的投影矩阵。该矩阵是对称的，满足$P_j^2 = P_j$，且$P_iP_j = 0$对于$i \ne j$成立，因为$P_j$的像与$L_i$正交。一个向量可分解为$\mathbf{z} = P_1\mathbf{z} + \cdots + P_m\mathbf{z}$，包含正交部分。

::: corollary cor:sdist-independent-projections (对正交子空间的投影是相互独立的。)
设$\mathbf{Z}$是$\mathbb{R}^n$中的标准正态向量，设$P_1, \ldots, P_m$是投影到成对正交子空间$L_1, \ldots, L_m$的投影矩阵。则向量$P_1\mathbf{Z}, \ldots, P_m\mathbf{Z}$相互独立，且$P_j\mathbf{Z} \sim \mathcal{N}_n(\mathbf{0}, P_j)$。
:::

::: proof
将向量叠成一个长度为$mn$的向量$B\mathbf{Z}$，其中$B$是把各块$P_1, \ldots, P_m$逐个叠放得到的$mn \times n$矩阵。由@thm:sdist-mvn-affine可知，$B\mathbf{Z}$服从正态分布，其协方差矩阵为$BB^{\mathsf T}$，其中块$(i, j)$为$P_iP_j^{\mathsf T} = P_iP_j$。当$i \ne j$时，该块为 0，因此由@thm:sdist-mvn-independence可知，各块$P_j\mathbf{Z}$相互独立。块$(j, j)$为$P_j^2 = P_j$。
:::

::: lean cor:sdist-independent-projections
:::

对于正态数据，互不相关的数据部分携带独立信息。对于均值为$\mu\mathbf{1}$的样本，其在$\mathbf{1} = (1, \ldots, 1)^{\mathsf T}$方向上的投影满足$\overline{X}$，而在与其正交的补空间上的投影则包含偏差$X_i - \overline{X}$。@sec:sdist-normal-sample正是利用了这种分解。

## 赫尔默特矩阵

以$\mathbf{1}$方向为起点的标准正交基使这一分解变得具体。大地测量学家弗里德里希·罗伯特·赫尔默特于1876年使用了下面这种基，来求正态误差的样本方差的分布[@helmert1876]。

::: definition def:sdist-helmert-matrix (赫尔默特矩阵)
阶数为$n \ge 2$的**赫尔默特矩阵**是$n \times n$矩阵$H$，其第一行为$\frac{1}{\sqrt n}(1, 1, \ldots, 1)$；对$k = 1, \ldots, n - 1$，第$k + 1$行为
$$ \mathbf{h}_{k+1}^{\mathsf T} = \frac{1}{\sqrt{k(k + 1)}} (\underbrace{1, \ldots, 1}_{k}, -k, 0, \ldots, 0) . $$
:::

::: lean def:sdist-helmert-matrix
:::

该矩阵是正交的。第$k + 1$行的平方长度为$\frac{k + k^2}{k(k + 1)} = 1$，且其各元素之和为 0，因此它与第一行正交。当$k < l$时，第$l + 1$行在前$k + 1$个位置上取相同值，而这些位置正是第$k + 1$行非零元素所在的位置，因此这两行正交。对于$n = 4$：
$$ H = \begin{pmatrix} \frac12 & \frac12 & \frac12 & \frac12 \\ \frac{1}{\sqrt 2} & -\frac{1}{\sqrt 2} & 0 & 0 \\ \frac{1}{\sqrt 6} & \frac{1}{\sqrt 6} & -\frac{2}{\sqrt 6} & 0 \\ \frac{1}{\sqrt{12}} & \frac{1}{\sqrt{12}} & \frac{1}{\sqrt{12}} & -\frac{3}{\sqrt{12}} \end{pmatrix} . $$

设$\mathbf{Y} = H\mathbf{x}$，其中$\mathbf{x}$为数据向量。第一个坐标是$Y_1 = \frac{1}{\sqrt n}\sum_i x_i = \sqrt n \, \overline{x}$。坐标$Y_{k+1}$把$x_{k+1}$与$x_1, \ldots, x_k$的均值作比较：它是$\overline{x}_k - x_{k+1}$的倍数。正交矩阵保持长度（@prop:orthogonal-matrix），所以$\sum_i Y_i^2 = \sum_i x_i^2$，并且
$$ Y_2^2 + \cdots + Y_n^2 = \sum_{i=1}^n x_i^2 - n\overline{x}^2 = \sum_{i=1}^n (x_i - \overline{x})^2 . $$ {#eq:sdist-helmert-split}
平方偏差之和是$n - 1$个坐标的平方之和，其中不包含$\overline{x}$。@fig:sdist-helmert展示了$n = 3$时的几何关系。

::: figure fig:sdist-helmert {fig=p2-sdist-helmert width=0.8}
数据向量$\mathbf{x} = (1, 2, 6)^{\mathsf T}$位于$\mathbb{R}^3$中，它在直线$\mathbf{1}$上的投影为$\overline{x}\mathbf{1} = (3, 3, 3)^{\mathsf T}$，残差$\mathbf{x} - \overline{x}\mathbf{1} = (-2, -1, 3)^{\mathsf T}$与$\mathbf{1}$正交。平方长度满足$41 = 27 + 14$，$14$是平方偏差之和，即$2S^2$。残差位于平面$x_1 + x_2 + x_3 = 0$内，图中以浅色圆盘表示。
:::

将$H$应用于正态样本$\mathbf{X} \sim \mathcal{N}_n(\mu\mathbf{1}, \sigma^2 I)$。由@prop:sdist-orthogonal-invariance得$\mathbf{Y} = H\mathbf{X} \sim \mathcal{N}_n(H\mu\mathbf{1}, \sigma^2 I)$。$H$的第$2, \ldots, n$行与$\mathbf{1}$正交，因此$H\mathbf{1} = \sqrt n \, \mathbf{e}_1$。故$Y_1, \ldots, Y_n$相互独立，$Y_1 \sim \mathcal{N}(\sqrt n \, \mu, \sigma^2)$，且$Y_2, \ldots, Y_n$服从$\mathcal{N}(0, \sigma^2)$。利用@eq:sdist-helmert-split，这就是赫尔默特对@sec:sdist-normal-sample（@exr:sdist-normal-sample-helmert）的证明。

::: check chk:sdist-orthogonal
1. 设$Z_1, Z_2$为相互独立的标准正态变量。求$(0.6Z_1 + 0.8Z_2, \, 0.8Z_1 - 0.6Z_2)$的分布。
2. 计算四阶赫尔默特矩阵的$H\mathbf{x}$，以及$\mathbf{x} = (2, 4, 4, 6)^{\mathsf T}$，并验证@eq:sdist-helmert-split。
3. 设$\mathbf{X} \sim \mathcal{N}_2(\mathbf{0}, \Sigma)$，其中$\Sigma$是对角元素为1和4的对角矩阵。当旋转$Q$的角度为$90^\circ$时，$Q\mathbf{X}$的分布与$\mathbf{X}$的分布相同吗？
:::

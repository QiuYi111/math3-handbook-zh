---
title: n维高斯积分
---

正态分布的概率密度具有$e^{-q(\mathbf{x})}$的形式，其中$q$是二次型。要使它成为一个密度，必须除以$e^{-q}$在$\mathbb{R}^n$上的积分。本节通过线性变量替换来计算这个积分。同样的思路——选取坐标使二次型成为平方和——在A1中以对称矩阵的对角形式出现过。

## 标准情形

在$\mathbb{R}^n$上对非负函数的不正常积分，是立方体$Q_a = [-a, a]^n$上的积分的极限，如@sec:mult-improper所示。任何其他填满$\mathbb{R}^n$的递增乔丹可测集族，只要一族中的每个集合都包含在另一族的某个集合中，就给出相同的极限。证明与平面中正方形和圆盘的情形相同。

在立方体$Q_a$上，函数$e^{-\lVert \mathbf{x} \rVert^2} = e^{-x_1^2} \cdots e^{-x_n^2}$可以写成乘积，因此由菲比尼定理（@cor:mult-iterated）
$$ \int_{Q_a} e^{-\lVert \mathbf{x} \rVert^2} \, d\mathbf{x} = \Big( \int_{-a}^a e^{-t^2} \, dt \Big)^n \to \pi^{n/2} , $$
由@prop:gaussian-integral-polar可知。所以
$$ \int_{\mathbb{R}^n} e^{-\lVert \mathbf{x} \rVert^2} \, d\mathbf{x} = \pi^{n/2} . $$ {#eq:cov-gauss-standard}

## 正定二次型

设$A$是一个对称的$n \times n$矩阵。若对每个$\mathbf{x} \ne \mathbf{0}$都有$\mathbf{x} \cdot A\mathbf{x} > 0$，则二次型$\mathbf{x} \cdot A\mathbf{x}$是正定的。根据 A1 中的谱定理（@thm:spectral-real），$A = Q \Lambda Q^{\mathsf{T}}$，其中$Q$是正交矩阵，$\Lambda$是对角矩阵，其特征值为$\lambda_1, \dots, \lambda_n$。该二次型正定，当且仅当所有$\lambda_i > 0$，此时$\det A = \lambda_1 \cdots \lambda_n > 0$。

::: proposition prop:gaussian-integral-rn ($\mathbb{R}^n$中的高斯积分) {lean="none: this library has only the case where the matrix is a positive multiple of the identity, not of each positive definite matrix"}
设$A$为对称正定$n \times n$矩阵，则
$$ \int_{\mathbb{R}^n} e^{-\mathbf{x} \cdot A\mathbf{x}} \, d\mathbf{x} = \frac{\pi^{n/2}}{\sqrt{\det A}} . $$ {#eq:cov-gauss-rn}
:::

::: proof
设$\Lambda^{-1/2}$为对角矩阵，其对角元为$1/\sqrt{\lambda_i}$，并设$B = Q \Lambda^{-1/2}$。则
$$ B^{\mathsf{T}} A B = \Lambda^{-1/2} Q^{\mathsf{T}} Q \Lambda Q^{\mathsf{T}} Q \Lambda^{-1/2} = \Lambda^{-1/2} \Lambda \Lambda^{-1/2} = I , $$
所以当$\mathbf{x} = B\mathbf{u}$时，得到$\mathbf{x} \cdot A\mathbf{x} = \mathbf{u} \cdot B^{\mathsf{T}} A B \mathbf{u} = \lVert \mathbf{u} \rVert^2$。$Q$的行列式是$\pm 1$，因此$|\det B| = 1/\sqrt{\lambda_1 \cdots \lambda_n} = 1/\sqrt{\det A}$。由@thm:linear-change-volume，
$$ \int_{B(Q_a)} e^{-\mathbf{x} \cdot A\mathbf{x}} \, d\mathbf{x} = \frac{1}{\sqrt{\det A}} \int_{Q_a} e^{-\lVert \mathbf{u} \rVert^2} \, d\mathbf{u} . $$
平行六面体$B(Q_a)$随$a$增大，并填满$\mathbb{R}^n$。每个平行六面体都位于某个立方体$Q_b$内，而每个立方体$Q_b$又位于某个$B(Q_a)$内，因为$B$和$B^{-1}$的长度变化最多分别不超过因子$\lVert B \rVert$和$\lVert B^{-1} \rVert$。所以当$a \to \infty$时，左边趋于$\mathbb{R}^n$上的积分，右边由@eq:cov-gauss-standard趋于$\pi^{n/2} / \sqrt{\det A}$。
:::

@fig:cov-ellipse-area展示了$n = 2$的变量替换。$\mathbf{x} \cdot A\mathbf{x}$的等高线是椭圆，其主轴沿$A$的特征向量方向。映射$B$将圆映射到这些椭圆上，因子$1/\sqrt{\det A}$是椭圆$\mathbf{x} \cdot A\mathbf{x} \le 1$的面积除以$\pi$。

::: figure fig:cov-ellipse-area {fig=n2-ellipse-area width=0.85}
该形式为$x^2 + xy + y^2 = \mathbf{x} \cdot A\mathbf{x}$，其中$A = \begin{bmatrix} 1 & 1/2 \\ 1/2 & 1 \end{bmatrix}$。（a）$\lVert \mathbf{u} \rVert = 0.5, 1, 1.5$是$\mathbf{u}$平面中的圆。（b）它们在$B = Q\Lambda^{-1/2}$下的像就是水平曲线$x^2 + xy + y^2 = 0.25, 1, 2.25$。沿$(1, 1)$方向的特征值为$\frac32$，沿$(1, -1)$方向的特征值为$\frac12$，所以椭圆沿$(1, -1)$方向较长。阴影椭圆$x^2 + xy + y^2 \le 1$的面积是$\pi/\sqrt{\det A} = 2\pi/\sqrt3 \approx 3.628$。
:::

::: example ex:cov-gauss-2d (平面上的一个高斯函数)
对于$q(x, y) = x^2 + xy + y^2$，其矩阵为$A = \begin{bmatrix} 1 & 1/2 \\ 1/2 & 1 \end{bmatrix}$，且$\det A = \frac34$。所以
$$ \iint_{\mathbb{R}^2} e^{-(x^2 + xy + y^2)} \, dA = \frac{\pi}{\sqrt{3/4}} = \frac{2\pi}{\sqrt3} \approx 3.6276 . $$
不用特征向量也可以验证：配方得$x^2 + xy + y^2 = (x + y/2)^2 + \frac34 y^2$。对$x$的内层积分对每个$y$都是$\sqrt\pi$，外层积分是$\int e^{-3y^2/4} \, dy = \sqrt{4\pi/3}$。两者的乘积是$\pi \cdot 2/\sqrt3$。
:::

## 正态分布

设$\Sigma$是一个对称正定矩阵，$\boldsymbol{\mu}$是$\mathbb{R}^n$中的向量。对@eq:cov-gauss-rn取$A = \frac12 \Sigma^{-1}$，此时$\det A = 2^{-n} / \det\Sigma$，再把中心平移到$\boldsymbol{\mu}$，这不改变积分。结果是
$$ \int_{\mathbb{R}^n} \exp\Big( -\frac12 (\mathbf{x} - \boldsymbol{\mu}) \cdot \Sigma^{-1} (\mathbf{x} - \boldsymbol{\mu}) \Big) \, d\mathbf{x} = (2\pi)^{n/2} \sqrt{\det\Sigma} . $$
所以这个函数
$$ \frac{1}{(2\pi)^{n/2} \sqrt{\det\Sigma}} \exp\Big( -\frac12 (\mathbf{x} - \boldsymbol{\mu}) \cdot \Sigma^{-1} (\mathbf{x} - \boldsymbol{\mu}) \Big) $$
它的积分是 1。它是$\mathbb{R}^n$上均值为$\boldsymbol{\mu}$、协方差矩阵为$\Sigma$的正态分布的密度。当$n = 1$且$\Sigma = (\sigma^2)$时，它是 P1 的密度函数$\frac{1}{\sigma\sqrt{2\pi}} e^{-(x - \mu)^2 / (2\sigma^2)}$。因子$\sqrt{\det\Sigma}$是把标准正态向量变成这个向量的线性映射的体积因子。

::: pitfall pit:cov-gauss-positive
该公式需要一个正定的$A$。如果某个特征值为0或负数，则被积函数沿特征向量方向不会趋于0，积分将发散。例如，$x^2 + 3xy + y^2$的矩阵为$\det A = 1 - \frac94 < 0$，而@eq:cov-gauss-rn会取负数的平方根。沿直线$y = -x$，该形式为$-x^2$，被积函数会增长。
:::

::: check chk:cov-gaussian
1. 计算 $\iint_{\mathbb{R}^2} e^{-(2x^2 + 3y^2)} \, dA$。
2. 若$\int_{\mathbb{R}^3} e^{-(x^2 + y^2 + z^2 + 2xy)} \, d\mathbf{x}$有限，就计算它；否则说明它为何不是有限的。
:::

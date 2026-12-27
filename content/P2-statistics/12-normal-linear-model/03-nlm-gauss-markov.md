---
title: 高斯-马尔可夫定理
---

@ex:nlm-slopes找到三个无偏的斜率估计量，其中最小二乘法的方差最小。本节证明**高斯-马尔可夫定理**：对任何设计矩阵和任何系数的线性函数，没有哪个线性无偏估计量能比最小二乘估计量更好。该证明是勾股定理的一个应用。

## 定理

如同@sec:nlm-linear-unbiased，误差满足$E\boldsymbol{\varepsilon} = \mathbf{0}$和$\operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2 I_n$，且不必服从正态分布。设计矩阵$X$的秩为$p$，且$\hat{\boldsymbol{\beta}} = (X^{\mathsf T}X)^{-1}X^{\mathsf T}\mathbf{Y}$。

::: theorem thm:nlm-gauss-markov (高斯-马尔可夫定理)
假设$\mathbf{Y} = X\boldsymbol{\beta} + \boldsymbol{\varepsilon}$，并已知$\operatorname{rank} X = p$、$E\boldsymbol{\varepsilon} = \mathbf{0}$和$\operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2 I_n$。

1. 对每个$\mathbf{a} \in \mathbb{R}^p$，估计量$\mathbf{a}^{\mathsf T}\hat{\boldsymbol{\beta}}$是$\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$的最佳线性无偏估计量。$\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$的任何其他线性无偏估计量，其方差都严格更大。
2. 若$C$是$p \times n$矩阵且满足$CX = I_p$，则$\tilde{\boldsymbol{\beta}} = C\mathbf{Y}$是$\boldsymbol{\beta}$的无偏估计，且$\operatorname{Cov}\tilde{\boldsymbol{\beta}} - \operatorname{Cov}\hat{\boldsymbol{\beta}}$为半正定矩阵。
:::

::: proof
1. 设$\mathbf{c}_* = X(X^{\mathsf T}X)^{-1}\mathbf{a}$。则$\mathbf{c}_*^{\mathsf T}\mathbf{Y} = \mathbf{a}^{\mathsf T}\hat{\boldsymbol{\beta}}$，且$X^{\mathsf T}\mathbf{c}_* = \mathbf{a}$，所以由@eq:nlm-unbiased可知此估计量是无偏的。设$\mathbf{c}^{\mathsf T}\mathbf{Y}$是$\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$的任意线性无偏估计量，令$\mathbf{d} = \mathbf{c} - \mathbf{c}_*$。则$X^{\mathsf T}\mathbf{d} = \mathbf{a} - \mathbf{a} = \mathbf{0}$，所以$\mathbf{d}$与$X$的每一列都正交。向量$\mathbf{c}_*$是$X$各列的线性组合，因此$\mathbf{c}_*^{\mathsf T}\mathbf{d} = 0$且
$$ \operatorname{Var}\mathbf{c}^{\mathsf T}\mathbf{Y} = \sigma^2\lVert \mathbf{c}_* + \mathbf{d} \rVert^2 = \sigma^2\lVert \mathbf{c}_* \rVert^2 + \sigma^2\lVert \mathbf{d} \rVert^2 \ge \operatorname{Var}\mathbf{a}^{\mathsf T}\hat{\boldsymbol{\beta}} . $$
等号成立当且仅当 $\mathbf{d} = \mathbf{0}$，即 $\mathbf{c} = \mathbf{c}_*$。
2. 均值是$E\,C\mathbf{Y} = CX\boldsymbol{\beta} = \boldsymbol{\beta}$。设$A = (X^{\mathsf T}X)^{-1}X^{\mathsf T}$，$D = C - A$。则$DX = CX - AX = I_p - I_p = 0$。所以$AD^{\mathsf T} = (X^{\mathsf T}X)^{-1}(DX)^{\mathsf T} = 0$，$DA^{\mathsf T} = 0$。因此
$$ \operatorname{Cov}\tilde{\boldsymbol{\beta}} = \sigma^2 CC^{\mathsf T} = \sigma^2(A + D)(A + D)^{\mathsf T} = \sigma^2 AA^{\mathsf T} + \sigma^2 DD^{\mathsf T} = \operatorname{Cov}\hat{\boldsymbol{\beta}} + \sigma^2 DD^{\mathsf T} . $$
矩阵$DD^{\mathsf T}$是半正定的，因为$\mathbf{u}^{\mathsf T}DD^{\mathsf T}\mathbf{u} = \lVert D^{\mathsf T}\mathbf{u} \rVert^2 \ge 0$。
:::

::: lean thm:nlm-gauss-markov
:::

两部分说的是同一件事。第二部分给出$\mathbf{a}^{\mathsf T}(\operatorname{Cov}\tilde{\boldsymbol{\beta}} - \operatorname{Cov}\hat{\boldsymbol{\beta}})\mathbf{a} \ge 0$，这正是估计量$\mathbf{a}^{\mathsf T}C\mathbf{Y}$的第一部分。反过来，对每个$\mathbf{a}$都成立第一部分，由@def:positive-semidefinite可推出第二部分。矩阵形式有更多用途：它说明$\operatorname{Cov}\tilde{\boldsymbol{\beta}}$的迹，即各坐标方差之和，至少不小于最小二乘估计的迹。它还说明：对每个$\hat{\boldsymbol{\beta}}$，形如$\{\mathbf{b} : \mathbf{b}^{\mathsf T}\Sigma^{-1}\mathbf{b} \le k\}$的椭球都包含在对应$\tilde{\boldsymbol{\beta}}$的椭球之内（@exr:nlm-ellipsoid-order）。

向量$\mathbf{c}_*$是$X^{\mathsf T}\mathbf{c} = \mathbf{a}$的最短解。这些解构成$X$列空间的正交补的一个平移，而最短解是其中唯一落在列空间里的解。这就是@ex:nlm-weighted-means在任意维数下的情形。

::: example ex:nlm-endpoint (端点直线法与最小二乘法)
对弹簧数据，过两端点作一条直线：斜率$\tilde\beta_1 = \frac{Y_5 - Y_1}{4}$，截距$\tilde\beta_0 = \bar{Y} - 3\tilde\beta_1$，使直线经过$(3, \bar Y)$。两者都是线性的，且无偏。直接计算可得
$$ \operatorname{Cov}\tilde{\boldsymbol{\beta}} = \sigma^2 \begin{pmatrix} 1.325 & -0.375 \\ -0.375 & 0.125 \end{pmatrix} , \qquad \operatorname{Cov}\hat{\boldsymbol{\beta}} = \sigma^2 \begin{pmatrix} 1.1 & -0.3 \\ -0.3 & 0.1 \end{pmatrix} . $$
差是$0.025\,\sigma^2 \begin{pmatrix} 9 & -3 \\ -3 & 1 \end{pmatrix}$，它是秩为 1 的半正定矩阵。它在方向$\mathbf{a} = (1, 3)$上为零：在$x = 3$处，两个估计量对均值响应$\beta_0 + 3\beta_1$的估计都是$\bar Y$，所以它们在那里一致。
:::

@fig:nlm-gauss-markov用模拟展示了矩阵形式。两个点云的中心相同，因为两种估计量都是无偏的。除了一个方向外，最小二乘的点云在各个方向上都更窄。

::: figure fig:nlm-gauss-markov {fig=p2-nlm-gauss-markov width=1}
用300组模拟的五次弹簧读数，比较端点线估计$(\tilde\beta_0, \tilde\beta_1)$和最小二乘估计$(\hat\beta_0, \hat\beta_1)$，其中$\boldsymbol{\beta} = (1.3, 0.9)$、$\sigma = 0.8$，误差服从正态分布（种子 12）。曲线是各自正态分布包含95%数据的椭圆。最小二乘椭圆在另一个椭圆内部，并在两点处与之相切；在这两点，@ex:nlm-endpoint的方向$(1, 3)$使两者方差相等。
:::

## 该定理没有说明的内容

该定理只把最小二乘法与线性无偏估计量作比较。有两类对手不在这一类里。

有偏估计量可能有更小的均方误差。岭回归（@thm:ols-ridge-mse）把$\hat{\boldsymbol{\beta}}$向$\mathbf{0}$收缩，带来偏差；当$X$的各列接近线性相关时，它减少的方差比偏差的平方还多。这与定理并不矛盾，因为岭回归不是无偏的。

当误差不服从正态分布时，非线性估计量可能有更小的方差。如果误差有重尾，$Y_i$的中位数比均值更能估计对称分布的中心，能抵抗离群点的拟合也胜过最小二乘法。P7《数理统计》讨论了这类拟合及其大样本理论。

当误差服从正态分布时，第二个缺口合上了。由@sec:nlm-model可知，数对$(\hat{\boldsymbol{\beta}}, \operatorname{RSS})$是充分完备统计量。估计量$\mathbf{a}^{\mathsf T}\hat{\boldsymbol{\beta}}$是这个数对的无偏函数，所以由Lehmann–Scheffé定理（@thm:pest-lehmann-scheffe）可知，它在$\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$的所有无偏估计量（不论是否线性）中方差最小。同理，$s^2$是$\sigma^2$的最佳无偏估计量。

::: pitfall pit:nlm-best-in-class (最佳线性无偏估计并不等于最佳估计)
BLUE 中的 best 只指一个很小的类别。当误差有重尾时，最小二乘法的表现可能远不如能抵抗离群点的拟合；当各列接近线性相关时，岭回归的均方误差可能小得多。该定理说明了为什么在误差接近正态分布且设计矩阵条件良好时应使用最小二乘法。它并没有证明最小二乘法适合每一个数据集。
:::

## 名称由来

高斯在其关于观测组合的论文中给出了这个定理，该论文于1821年和1823年分部分发表[@gauss1995]。这是他第二次论证最小二乘法。第一次在1809年，假设误差服从正态分布，求出最可能的值；第二次不需要误差的分布规律，只需要误差的方差。1934年，Jerzy Neyman 称该结果为Markoff（马尔科夫）定理，因为他认为俄国学者的工作被忽视了[@neyman1934; @miller2026g]。Robin Plackett 在1949年指出，马尔科夫并没有超出高斯的研究[@plackett1949]。20世纪50年代的几本书出版后，“高斯-马尔科夫”这一折中名称成为标准叫法[@miller2026g]。

::: check chk:nlm-gauss-markov
1. 在@ex:nlm-endpoint中，求$\tilde\beta_0 + 3\tilde\beta_1$和$\hat\beta_0 + 3\hat\beta_1$的方差。
2. 哪个定理的条件对岭估计量不成立？
3. 为什么第1部分的证明需要$\operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2 I_n$而不仅仅需要$E\boldsymbol{\varepsilon} = \mathbf{0}$？
:::

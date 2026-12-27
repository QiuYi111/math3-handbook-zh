---
title: 共线性与岭回归
---

当两个自变量彼此联动时，数据无法分离它们的影响。拟合依然良好，但系数变得不稳定：数据发生微小变化时，一个系数上升，另一个则下降。本节将衡量这一问题，并提供一种解决方案——一种带有偏差的估计量，其误差更小。

## 共线列

设计矩阵的列接近线性相关时，称为**多重共线性**。@def:ols-linear-model的秩条件仍然成立，但$X^{\mathsf T}X$接近奇异，它的逆（即$\hat{\boldsymbol{\beta}}$的协方差矩阵，只差因子$\sigma^2$）有很大的元素。用 A1 的语言说，$X$的最小奇异值很小，最大奇异值与最小奇异值之比，即@def:condition-number的条件数，很大。

@fig:ols-collinear展示了其效果。在两个子图中，模型均以$Y = 1 + x_1 + x_2 + \varepsilon$与$n = 20$和$\sigma = 1$进行拟合，每个点是一组模拟数据的配对$(\hat\beta_1, \hat\beta_2)$。当两列之间的相关性为$0.97$时，数据点呈沿直线$\hat\beta_1 + \hat\beta_2 = 2$的细长椭圆分布。两个系数的和能够被良好确定，但单个系数则不能。$\hat\beta_1$的方差约为具有相关性$0.32$的列的方差的十一倍。

::: figure fig:ols-collinear {fig=p2-ols-collinear width=0.8}
估计值$(\hat\beta_1, \hat\beta_2)$来自200个模拟数据集，图中给出了两种设计下这些估计值所服从的正态分布的95%椭圆。(a) 各列的相关为$0.32$。(b) 各列的相关为$0.97$，椭圆沿直线$\hat\beta_1 + \hat\beta_2 = 2$延伸。
:::

## 方差膨胀

共线性会使一个系数的方差增加多少？将$X$的列$j$对其他列（含截距项）作回归，设$R_j^2$为该拟合的$R^2$。令$S_{jj} = \sum_i (x_{ij} - \bar x_j)^2$。

::: proposition prop:ols-vif (方差膨胀)
在带截距列的@def:ols-linear-model模型中，对除截距外的每个回归变量$j$，
$$ \operatorname{Var}\hat\beta_j = \frac{\sigma^2}{S_{jj}(1 - R_j^2)} . $$
:::

::: proof
设$X_{-j}$为$X$去掉列$\mathbf{x}_j$后的结果，设$H_{-j}$为其帽子矩阵，设$\mathbf{u} = (I - H_{-j})\mathbf{x}_j$为$\mathbf{x}_j$对其他列的回归残差。则有$\mathbf{u} \ne \mathbf{0}$，因为$X$的秩为$p$，且$\mathbf{u}$位于$C(X)$中并垂直于$C(X_{-j})$。记作$X\hat{\boldsymbol{\beta}} = X_{-j}\boldsymbol{\gamma} + \hat\beta_j\mathbf{x}_j$。由于$\mathbf{e}$垂直于$C(X)$，故有$\mathbf{u}^{\mathsf T}\mathbf{Y} = \mathbf{u}^{\mathsf T}X\hat{\boldsymbol{\beta}} = \hat\beta_j\mathbf{u}^{\mathsf T}\mathbf{x}_j = \hat\beta_j\lVert\mathbf{u}\rVert^2$。因此$\hat\beta_j = \frac{\mathbf{u}^{\mathsf T}\mathbf{Y}}{\lVert\mathbf{u}\rVert^2}$，且$\operatorname{Var}\hat\beta_j = \frac{\sigma^2}{\lVert\mathbf{u}\rVert^2}$。最后$\lVert\mathbf{u}\rVert^2$是$\mathbf{x}_j$对$X_{-j}$的回归残差平方和，由@prop:ols-r2-decomposition可知其等于$S_{jj}(1 - R_j^2)$。
:::

::: lean prop:ols-vif
:::

如果列$j$中心化后与其他列正交，则$R_j^2$等于0，方差为$\frac{\sigma^2}{S_{jj}}$，就像直线拟合一样。这个因子
$$ \operatorname{VIF}_j = \frac{1}{1 - R_j^2} $$
就是回归变量$j$的**方差膨胀因子**。其值为10，表示共线性使方差乘以10，标准误约乘以$3.2$。在@fig:ols-collinear中，（b）图里$R_1^2 = 0.97^2$，因此该因子约为20。

在数据范围内的预测中，共线性没有害处。要分别估计各个系数，则$x_1$和$x_2$不一起变动的数据行会有帮助。另一种选择是接受较小的偏差。

## 岭回归

::: definition def:ols-ridge (岭估计量)
设$\lambda > 0$。**岭回归**估计量为
$$ \hat{\boldsymbol{\beta}}_\lambda = (X^{\mathsf T}X + \lambda I_p)^{-1}X^{\mathsf T}\mathbf{Y} . $$
它是$\lVert\mathbf{Y} - X\mathbf{b}\rVert^2 + \lambda\lVert\mathbf{b}\rVert^2$的唯一极小值点。
:::

::: lean def:ols-ridge
:::

矩阵$X^{\mathsf T}X + \lambda I$是正定的，因此即使$X$的秩较小，它也是可逆的。惩罚项$\lambda\lVert\mathbf{b}\rVert^2$会将系数拉向0。该惩罚项依赖于各列的单位，因此在实际应用中，我们对$\mathbf{Y}$及其列进行中心化，将每一列缩放至相同长度，并将截距项排除在惩罚之外。阿瑟·霍尔和罗伯特·肯纳德于1970年提出这一方法[@hoerl1970]。

奇异值分解展示了惩罚项的作用。设 $X = UDV^{\mathsf T}$ 与 $U$ 的大小为 $n \times p$，其列向量为 $\mathbf{u}_j$，$V$ 与列向量 $\mathbf{v}_j$ 正交，且 $D = \operatorname{diag}(d_1, \dots, d_p)$ 满足 $d_1 \ge \dots \ge d_p > 0$（@thm:svd）。

::: proposition prop:ols-ridge-svd (奇异坐标下的岭回归)
利用这种分解，
$$ \hat{\boldsymbol{\beta}} = \sum_{j=1}^p \frac{\mathbf{u}_j^{\mathsf T}\mathbf{Y}}{d_j}\,\mathbf{v}_j , \qquad \hat{\boldsymbol{\beta}}_\lambda = \sum_{j=1}^p \frac{d_j^2}{d_j^2 + \lambda} \cdot \frac{\mathbf{u}_j^{\mathsf T}\mathbf{Y}}{d_j}\,\mathbf{v}_j . $$
:::

::: proof
这里$X^{\mathsf T}X = VD^2V^{\mathsf T}$，且$X^{\mathsf T}X + \lambda I = V(D^2 + \lambda I)V^{\mathsf T}$，所以$(X^{\mathsf T}X + \lambda I)^{-1}X^{\mathsf T}\mathbf{Y} = V(D^2 + \lambda I)^{-1}DU^{\mathsf T}\mathbf{Y}$。逐列来看。令$\lambda = 0$对应$\hat{\boldsymbol{\beta}}$。
:::

::: lean prop:ols-ridge-svd
:::

因此，岭回归把 $\hat{\boldsymbol{\beta}}$ 沿 $\mathbf{v}_j$ 方向的分量乘以系数 $\frac{d_j^2}{d_j^2 + \lambda}$。当 $d_j$ 较大时该系数接近 1，较小时接近 0。小奇异值对应的方向是数据信息少的方向，也是 $\hat{\boldsymbol{\beta}}$ 方差大的方向，所以岭回归对小奇异值方向的噪声收缩得最多。

## 对偏差与方差的权衡

收缩值得以引入偏差为代价吗？用总均方误差$E\lVert\mathbf{T} - \boldsymbol{\beta}\rVert^2$来衡量$\boldsymbol{\beta}$的估计量$\mathbf{T}$，即它各分量的均方误差之和（@def:pest-mse）。对于$\hat{\boldsymbol{\beta}}$，其值为$\sigma^2\operatorname{tr}(X^{\mathsf T}X)^{-1} = \sigma^2\sum_j d_j^{-2}$，当某个$d_j$很小时，该值很大。

::: theorem thm:ols-ridge-mse (岭回归可以优于最小二乘法)
在@def:ols-linear-model的模型中，设$\boldsymbol{\theta} = V^{\mathsf T}\boldsymbol{\beta}$。岭估计量的总均方误差为
$$ M(\lambda) = E\lVert\hat{\boldsymbol{\beta}}_\lambda - \boldsymbol{\beta}\rVert^2 = \sum_{j=1}^p \frac{\sigma^2 d_j^2 + \lambda^2\theta_j^2}{(d_j^2 + \lambda)^2} , \qquad \lambda \ge 0 . $$
存在一个$\lambda_0 > 0$，使得对所有$0 < \lambda < \lambda_0$都有$M(\lambda) < M(0) = E\lVert\hat{\boldsymbol{\beta}} - \boldsymbol{\beta}\rVert^2$。
:::

::: proof
矩阵$V$是正交的，所以$\lVert\hat{\boldsymbol{\beta}}_\lambda - \boldsymbol{\beta}\rVert^2 = \sum_j (\mathbf{v}_j^{\mathsf T}\hat{\boldsymbol{\beta}}_\lambda - \theta_j)^2$。由@prop:ols-ridge-svd得$\mathbf{v}_j^{\mathsf T}\hat{\boldsymbol{\beta}}_\lambda = \frac{d_j}{d_j^2 + \lambda}\mathbf{u}_j^{\mathsf T}\mathbf{Y}$。由于$\mathbf{u}_j^{\mathsf T}X\boldsymbol{\beta} = d_j\theta_j$，数$\mathbf{u}_j^{\mathsf T}\mathbf{Y}$的均值为$d_j\theta_j$，方差为$\sigma^2$。所以分量$j$的方差为$\frac{\sigma^2 d_j^2}{(d_j^2 + \lambda)^2}$，偏差为$\frac{d_j^2\theta_j}{d_j^2 + \lambda} - \theta_j = -\frac{\lambda\theta_j}{d_j^2 + \lambda}$。把方差与偏差平方相加（@thm:pest-bias-variance），再对$j$求和。函数$M$在$[0, \infty)$上可导。方差项在$\lambda = 0$处的导数为$-\frac{2\sigma^2}{d_j^4}$，偏差项的导数为0，因为它含有因子$\lambda^2$。所以$M'(0) = -2\sigma^2\sum_j d_j^{-4} < 0$，并且$M$在某个区间$(0, \lambda_0)$上小于$M(0)$。
:::

::: lean thm:ols-ridge-mse
:::

该定理指出，对于每一个$\boldsymbol{\beta}$和$\sigma^2$，某些岭估计量均优于最小二乘法，但最佳$\lambda$取决于它们。@fig:ols-ridge-path展示了一个包含三个自变量的情形，其中两个自变量具有相关性$0.97$。最小二乘法的总均方误差为$1.11$，而接近$\lambda = 5$的最佳岭估计量的均方误差为$0.10$。在实践中，我们从数据中选择$\lambda$，例如通过交叉验证（@sec:ols-model-choice）。岭回归并不违背第12章高斯-马尔可夫定理，该定理仅比较无偏估计量。

::: figure fig:ols-ridge-path {fig=p2-ols-ridge-path width=0.8}
含三个标准化回归变量的模拟设计的岭回归，其中两个强相关，$\boldsymbol{\beta} = (1, 1, 1)$，$\sigma = 1$。(a) 一组数据的岭估计值随$\log_{10}\lambda$的变化。左端是最小二乘估计值；随着$\lambda$增大，三个估计值都收缩到0。(b) 精确的总均方误差及其两部分。
:::

::: pitfall pit:ols-ridge-scale (岭回归依赖于单位)
最小二乘法以厘米为单位和以米为单位得到的拟合值相同。岭回归则不同：以米为单位测量的列其系数是厘米单位下的100倍，且惩罚项会因此产生不同影响。在拟合前对各列进行中心化和标准化，拟合后以原始单位报告系数。
:::

::: check chk:ols-ridge
1. 一个回归变量有$R_j^2 = 0.9$。它的方差膨胀因子是多少？
2. 当$\lambda \to \infty$时，$\hat{\boldsymbol{\beta}}_\lambda$是什么？当$\lambda \to 0$时呢？
3. 在奇异坐标下，某个方向有$d_j = 0.1$和$\lambda = 1$。岭回归把$\hat{\boldsymbol{\beta}}$的该分量乘以哪个因子？
:::

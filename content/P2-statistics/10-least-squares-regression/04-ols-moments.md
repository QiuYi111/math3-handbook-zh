---
title: 估计量的均值与协方差
---

重复兰兰的实验，使用相同的载荷，读数发生变化，因此拟合线也发生变化。@fig:ols-sampling展示了三十次同一模型的拟合结果。这些线条围绕真实直线波动，两端的波动比中间更大。本节计算$\hat{\boldsymbol{\beta}}$的均值和协方差矩阵，并求出$\sigma^2$的一个无偏估计量。

## 均值与协方差

我们对随机向量$\mathbf{Z}$和固定矩阵$A$使用两条规则：$E(A\mathbf{Z}) = A\,E\mathbf{Z}$和$\operatorname{Cov}(A\mathbf{Z}) = A \operatorname{Cov}(\mathbf{Z}) A^{\mathsf T}$。这两条规则都源于均值的线性性质，逐项成立。

::: theorem thm:ols-moments (最小二乘估计量的均值与协方差)
在@def:ols-linear-model模型中，
$$ E\hat{\boldsymbol{\beta}} = \boldsymbol{\beta} , \qquad \operatorname{Cov}\hat{\boldsymbol{\beta}} = \sigma^2 (X^{\mathsf T}X)^{-1} . $$
此外，$E\mathbf{e} = \mathbf{0}$且$\operatorname{Cov}\mathbf{e} = \sigma^2(I - H)$，所以$\operatorname{Var} e_i = \sigma^2(1 - h_{ii})$，其中$h_{ii}$是$H$的$(i, i)$元素。
:::

::: proof
设 $A = (X^{\mathsf T}X)^{-1}X^{\mathsf T}$。则 $AX = I_p$，所以
$$ \hat{\boldsymbol{\beta}} = A(X\boldsymbol{\beta} + \boldsymbol{\varepsilon}) = \boldsymbol{\beta} + A\boldsymbol{\varepsilon} . $$
因此 $E\hat{\boldsymbol{\beta}} = \boldsymbol{\beta} + A\,E\boldsymbol{\varepsilon} = \boldsymbol{\beta}$，且
$$ \operatorname{Cov}\hat{\boldsymbol{\beta}} = A(\sigma^2 I)A^{\mathsf T} = \sigma^2 (X^{\mathsf T}X)^{-1}X^{\mathsf T}X(X^{\mathsf T}X)^{-1} = \sigma^2(X^{\mathsf T}X)^{-1} . $$
对于残差，$(I - H)X = 0$给出$\mathbf{e} = (I - H)\mathbf{Y} = (I - H)\boldsymbol{\varepsilon}$。因此由@prop:ols-hat-properties可得$E\mathbf{e} = \mathbf{0}$和$\operatorname{Cov}\mathbf{e} = \sigma^2(I - H)(I - H)^{\mathsf T} = \sigma^2(I - H)$。
:::

::: lean thm:ols-moments
:::

所以$\hat{\boldsymbol{\beta}}$是$\boldsymbol{\beta}$的无偏估计量（@def:pest-bias）。协方差矩阵通过$(X^{\mathsf T}X)^{-1}$依赖于设计，并通过$\sigma^2$依赖于噪声。各残差的方差不相等：一个点的$h_{ii}$越大，它的残差方差就越小。@sec:ols-diagnostics会再次讨论这一点。

## 方差的一个无偏估计量

方差$\sigma^2$是$\varepsilon_i^2$的平均值。误差无法观测，因此我们使用残差。残差的平方平均值更小，因为拟合会使直线趋向于数据点。

::: proposition prop:ols-rss-expectation (残差平方和的平均值)
在@def:ols-linear-model模型中，$E\operatorname{RSS} = (n - p)\sigma^2$。所以
$$ s^2 = \frac{\operatorname{RSS}}{n - p} $$
是$\sigma^2$的无偏估计量。
:::

::: proof
由@thm:ols-moments的证明，$\mathbf{e} = (I - H)\boldsymbol{\varepsilon}$。由于$I - H$是对称幂等矩阵，所以$\operatorname{RSS} = \boldsymbol{\varepsilon}^{\mathsf T}(I - H)\boldsymbol{\varepsilon} = \sum_{i,j} (I - H)_{ij} \varepsilon_i \varepsilon_j$。而$E\varepsilon_i\varepsilon_j = \sigma^2$在$i = j$时为 σ²，否则为 0。所以
$$ E\operatorname{RSS} = \sigma^2 \sum_i (I - H)_{ii} = \sigma^2 \operatorname{tr}(I - H) = (n - p)\sigma^2 , $$
由@prop:ols-hat-properties。
:::

::: lean prop:ols-rss-expectation
:::

除数$n - p$表示拟合用去$p$个维度后，留给残差的维度数。当$p = 1$且$X = \mathbf{1}$时，拟合值都是$\bar Y$，而$s^2$是以$n - 1$为除数的样本方差。它的平方根$s$用来估计$\sigma$，我们称之为残差标准误。$\hat\beta_j$的标准误是$\operatorname{se}_j = s\sqrt{c_{jj}}$，其中$c_{jj}$是$(X^{\mathsf T}X)^{-1}$的$(j, j)$元素。

## 简单回归

对于一条直线，$X^{\mathsf T}X$的逆具有闭式解，公式展示了设计如何影响估计结果。

::: proposition prop:ols-simple-formulas (简单回归的公式)
设$X$的行是$(1, x_i)$，具有$S_{xx} = \sum_i (x_i - \bar x)^2 > 0$。则
$$ (X^{\mathsf T}X)^{-1} = \begin{bmatrix} \frac1n + \frac{\bar x^2}{S_{xx}} & -\frac{\bar x}{S_{xx}} \\ -\frac{\bar x}{S_{xx}} & \frac{1}{S_{xx}} \end{bmatrix} , \qquad h_{ii} = \frac1n + \frac{(x_i - \bar x)^2}{S_{xx}} . $$
特别地，$\operatorname{Var}\hat\beta_1 = \frac{\sigma^2}{S_{xx}}$，$\operatorname{Var}\hat\beta_0 = \sigma^2\big(\frac1n + \frac{\bar x^2}{S_{xx}}\big)$，$\operatorname{Cov}(\hat\beta_0, \hat\beta_1) = -\frac{\sigma^2\bar x}{S_{xx}}$。
:::

::: proof
这里$X^{\mathsf T}X$的元素为$n$、$\sum x_i = n\bar x$和$\sum x_i^2 = S_{xx} + n\bar x^2$。它的行列式是$n(S_{xx} + n\bar x^2) - n^2\bar x^2 = nS_{xx}$，而$2 \times 2$矩阵的逆给出公式。然后$h_{ii} = (1, x_i)(X^{\mathsf T}X)^{-1}(1, x_i)^{\mathsf T} = \frac1n + \frac{\bar x^2 - 2x_i\bar x + x_i^2}{S_{xx}}$。方差由@thm:ols-moments得出。
:::

::: lean prop:ols-simple-formulas
:::

斜率的方差随$S_{xx}$增大而减小。要准确估计斜率，应把$x_i$分布得更开。当$\bar x > 0$时，截距与斜率负相关：过陡的直线必须从过低处起步，才能经过均值点。如果把$x_i$中心化，使$\bar x = 0$，则两个估计量不相关。

::: example ex:ols-spring-se (弹簧的标准误)
在@ex:ols-spring中，$n = 5$，$p = 2$，$\operatorname{RSS} = 1.9$，所以$s^2 = \frac{1.9}{3} = 0.6333$和$s = 0.796$。取$S_{xx} = 10$和$\bar x = 3$时，
$$ \operatorname{se}(\hat\beta_1) = \sqrt{\frac{0.6333}{10}} = 0.252 , \qquad \operatorname{se}(\hat\beta_0) = \sqrt{0.6333\Big(\frac15 + \frac{9}{10}\Big)} = 0.835 . $$
两个估计量的相关系数为$\frac{-0.3}{\sqrt{1.1 \cdot 0.1}} = -0.905$。帽子值是$h_{ii} = 0.2 + \frac{(x_i - 3)^2}{10} = 0.6, 0.3, 0.2, 0.3, 0.6$。
:::

::: figure fig:ols-sampling {fig=p2-ols-sampling width=0.8}
来自模型$Y = 1 + 0.5x + \varepsilon$的三十个数据集，其中$x = 1, \dots, 10$，$\sigma = 1$。(a) 三十条拟合直线和真实直线。它们在均值点附近相交，在两端散开。(b) 三十对$(\hat\beta_0, \hat\beta_1)$，以及以概率$0.95$包含这样一对的椭圆。两个估计量的相关系数为$-0.886$。
:::

::: pitfall pit:ols-moment-conditions (公式需要对误差的条件限制。)
均值$E\hat{\boldsymbol{\beta}} = \boldsymbol{\beta}$只需$E\boldsymbol{\varepsilon} = \mathbf{0}$。协方差$\sigma^2(X^{\mathsf T}X)^{-1}$还需方差相等且互不相关。随时间收集的数据往往相关，误差也往往随均值增大。此时估计量仍无偏，但本节的标准误是错的，且常常偏小。
:::

::: check chk:ols-moments
1. 在$X = \mathbf{1}$的模型中，$\hat\beta_0$是什么？它的方差是多少？$s^2$是什么？
2. 明可以在0到10公斤之间，以10个负载测量斜率。哪种负载选择使$\operatorname{Var}\hat\beta_1$最小？
3. 为什么@fig:ols-sampling的拟合线在$x = 5.5$附近最接近？
:::

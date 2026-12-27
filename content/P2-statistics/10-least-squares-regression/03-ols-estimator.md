---
title: 最小二乘估计量
---

@sec:ols-line中的最小二乘直线让一个平方和最小。同样的想法对每个设计矩阵都适用。用矩阵形式表示，平方和是向量的长度平方，最小值是一个正交投影，如 A1 中所述。本节写出估计量，给投影的矩阵命名，并列出它的性质。

## 估计量

::: definition def:ols-estimator (最小二乘估计量)
在@def:ols-linear-model模型中，$\boldsymbol{\beta}$的**最小二乘估计量**是向量$\hat{\boldsymbol{\beta}}$，它使
$$ S(\mathbf{b}) = \lVert \mathbf{Y} - X\mathbf{b} \rVert^2 = \sum_{i=1}^n (Y_i - \mathbf{x}_i^{\mathsf T}\mathbf{b})^2 , \qquad \mathbf{b} \in \mathbb{R}^p . $$
:::

::: lean def:ols-estimator
:::

定义要求一个最小值。下面的定理说明它存在、是唯一的，并且如何计算它。

::: theorem thm:ols-estimator-formula (最小二乘估计量)
设$X$为一个$n \times p$矩阵，其秩为$p$。对每一个$\mathbf{Y}$，函数$S$恰好有一个最小值，位于
$$ \hat{\boldsymbol{\beta}} = (X^{\mathsf T}X)^{-1}X^{\mathsf T}\mathbf{Y} . $$ {#eq:ols-estimator}
向量$X\hat{\boldsymbol{\beta}}$是$\mathbf{Y}$在列空间$C(X)$上的正交投影，且为$X^{\mathsf T}(\mathbf{Y} - X\hat{\boldsymbol{\beta}}) = \mathbf{0}$。
:::

::: proof
矩阵$X^{\mathsf T}X$由@thm:ata-invertible可知是可逆的，因此$\hat{\boldsymbol{\beta}}$有定义。它满足正规方程$X^{\mathsf T}X\hat{\boldsymbol{\beta}} = X^{\mathsf T}\mathbf{Y}$，所以$X^{\mathsf T}(\mathbf{Y} - X\hat{\boldsymbol{\beta}}) = \mathbf{0}$。令$\mathbf{b} \in \mathbb{R}^p$。写出$\mathbf{Y} - X\mathbf{b} = (\mathbf{Y} - X\hat{\boldsymbol{\beta}}) + X(\hat{\boldsymbol{\beta}} - \mathbf{b})$。平方长度的交叉项是
$$ 2(\hat{\boldsymbol{\beta}} - \mathbf{b})^{\mathsf T}X^{\mathsf T}(\mathbf{Y} - X\hat{\boldsymbol{\beta}}) = 0 , $$
所以
$$ S(\mathbf{b}) = S(\hat{\boldsymbol{\beta}}) + \lVert X(\hat{\boldsymbol{\beta}} - \mathbf{b}) \rVert^2 \ge S(\hat{\boldsymbol{\beta}}) . $$
当且仅当 $X(\hat{\boldsymbol{\beta}} - \mathbf{b}) = \mathbf{0}$时成立。由于 $X$的列向量线性无关，这意味着 $\mathbf{b} = \hat{\boldsymbol{\beta}}$。向量 $\mathbf{Y} - X\hat{\boldsymbol{\beta}}$与 $X$的每一列都正交，因此 $X\hat{\boldsymbol{\beta}}$是 $\mathbf{Y}$在 $C(X)$上的正交投影（@prop:lsq-projection）。
:::

::: lean thm:ols-estimator-formula
:::

在观测数据$\mathbf{y}$上，估计量$\hat{\boldsymbol{\beta}} = (X^{\mathsf T}X)^{-1}X^{\mathsf T}\mathbf{y}$是$X\mathbf{b} = \mathbf{y}$在A1（@thm:least-squares-unique）意义下的最小二乘解。这里的新观点在于：在看到数据之前，$\hat{\boldsymbol{\beta}}$是一个随机向量，是$\boldsymbol{\beta}$的估计量，我们可以研究它的分布。该定义不使用概率：最小二乘估计量对任何数据都成立。模型体现在@sec:ols-moments中，它赋予了估计量相应的性质。

在简单模型中，@eq:ols-estimator得出@eq:ols-line。第12章说明，当误差服从正态分布时，最小二乘估计量也是$\boldsymbol{\beta}$（@def:mle-mle）的最大似然估计量。

## 帽子矩阵

::: definition def:ols-hat-matrix (帽子矩阵)
**帽子矩阵**是秩为$p$的设计矩阵$X$对应的$n \times n$矩阵。
$$ H = X(X^{\mathsf T}X)^{-1}X^{\mathsf T} . $$
:::

::: lean def:ols-hat-matrix
:::

这个名字来自公式$\hat{\mathbf{Y}} = H\mathbf{Y}$：矩阵$H$将帽子戴在$\mathbf{Y}$上。它是正交投影到$C(X)$上的矩阵，并且仅依赖于该子空间（@prop:orth-projection-matrix）。

::: definition def:ols-fitted-residual (拟合值与残差)
**拟合值**是$\hat{\mathbf{Y}} = X\hat{\boldsymbol{\beta}} = H\mathbf{Y}$的各分量。残差是$\mathbf{e} = \mathbf{Y} - \hat{\mathbf{Y}} = (I - H)\mathbf{Y}$的各分量。残差平方和是$\operatorname{RSS} = \lVert \mathbf{e} \rVert^2 = \sum_i e_i^2$。
:::

::: lean def:ols-fitted-residual
:::

残差 $e_i$ 并不是误差 $\varepsilon_i$。误差是到真实直线的距离，无法观测。残差是到拟合直线的距离，由数据计算得出。

::: proposition prop:ols-hat-properties (帽子矩阵的性质)
设$X$为一个$n \times p$矩阵，其秩为$p$。设$H$为它的帽子矩阵。则

1. $H^{\mathsf T} = H$ 和 $H^2 = H$；
2. $HX = X$ 和 $(I - H)X = 0$；
3. $\operatorname{tr} H = p$ 和 $\operatorname{tr}(I - H) = n - p$；
4. $X^{\mathsf T}\mathbf{e} = \mathbf{0}$ 和 $\hat{\mathbf{Y}}^{\mathsf T}\mathbf{e} = 0$；如果 $X$ 存在截距项，则残差之和为 0。
:::

::: proof
矩阵$X^{\mathsf T}X$是对称的，因此它的逆矩阵也是对称的，且$H^{\mathsf T} = X(X^{\mathsf T}X)^{-1}X^{\mathsf T} = H$。接下来，
$$ H^2 = X(X^{\mathsf T}X)^{-1}(X^{\mathsf T}X)(X^{\mathsf T}X)^{-1}X^{\mathsf T} = H , \qquad HX = X(X^{\mathsf T}X)^{-1}X^{\mathsf T}X = X . $$
对于迹，$\operatorname{tr}(AB) = \operatorname{tr}(BA)$给出$\operatorname{tr} H = \operatorname{tr}\big((X^{\mathsf T}X)^{-1}X^{\mathsf T}X\big) = \operatorname{tr} I_p = p$和$\operatorname{tr}(I - H) = n - p$。最后$X^{\mathsf T}\mathbf{e} = X^{\mathsf T}(I - H)\mathbf{Y} = \big((I - H)X\big)^{\mathsf T}\mathbf{Y} = \mathbf{0}$，和$\hat{\mathbf{Y}}^{\mathsf T}\mathbf{e} = \hat{\boldsymbol{\beta}}^{\mathsf T}X^{\mathsf T}\mathbf{e} = 0$。如果$X$的第一列是$\mathbf{1}$，则$X^{\mathsf T}\mathbf{e}$的第一个元素是$\sum_i e_i = 0$。
:::

::: lean prop:ols-hat-properties
:::

数据向量分裂为两个正交部分，$\mathbf{Y} = \hat{\mathbf{Y}} + \mathbf{e}$，其中$\hat{\mathbf{Y}}$位于$C(X)$内，而$\mathbf{e}$与之正交。根据勾股定理，
$$ \lVert \mathbf{Y} \rVert^2 = \lVert \hat{\mathbf{Y}} \rVert^2 + \lVert \mathbf{e} \rVert^2 . $$ {#eq:ols-pythagoras}
$H$的秩是$p$，即$C(X)$的维数；$I - H$的秩是$n - p$。这两个数在@sec:ols-inference中再次作为自由度出现。

::: example ex:ols-three-points (空间中的三个点)
取$n = 3$，以及列$\mathbf{1} = (1, 1, 1)$和$\mathbf{x} = (1, 2, 3)$，再取$\mathbf{y} = (1, 3, 2)$。然后
$$ X^{\mathsf T}X = \begin{bmatrix} 3 & 6 \\ 6 & 14 \end{bmatrix} , \qquad (X^{\mathsf T}X)^{-1} = \frac16 \begin{bmatrix} 14 & -6 \\ -6 & 3 \end{bmatrix} , \qquad X^{\mathsf T}\mathbf{y} = \begin{bmatrix} 6 \\ 13 \end{bmatrix} , $$
所以$\hat{\boldsymbol{\beta}} = \frac16 (84 - 78, \, -36 + 39) = (1, 0.5)$。拟合值是$\hat{\mathbf{y}} = (1.5, 2, 2.5)$，残差是$\mathbf{e} = (-0.5, 1, -0.5)$。残差之和为 0，且$\mathbf{e} \cdot \mathbf{x} = -0.5 + 2 - 1.5 = 0$。平方长度满足$14 = 12.5 + 1.5$，正如@eq:ols-pythagoras所述。$H$的对角线元素是$(\frac56, \frac13, \frac56)$，它们的和是$2 = p$。
:::

@fig:ols-geometry在$\mathbb{R}^3$中画出这个例子。$X$的列向量张成一个平面。拟合向量是$\mathbf{y}$到该平面的垂足，残差是垂线。

::: figure fig:ols-geometry {fig=p2-ols-geometry width=0.8}
最小二乘法在$\mathbb{R}^3$中用于@ex:ols-three-points。平面是$X$的列空间，由$\mathbf{1}$和$\mathbf{x}$张成。拟合向量$\hat{\mathbf{y}} = H\mathbf{y}$位于该平面内，残差$\mathbf{e}$与该平面垂直。
:::

::: pitfall pit:ols-inverse (不必计算逆矩阵)
公式@eq:ols-estimator用于证明。程序中若先算出$X^{\mathsf T}X$再求它的逆，会多损失约两倍于必要的有效数字。@sec:ols-computing解释了原因，并给出一种更好的方法。
:::

::: check chk:ols-estimator
1. 对@ex:ols-spring中的弹簧，计算$X^{\mathsf T}X$和$X^{\mathsf T}\mathbf{y}$，并验证@eq:ols-estimator给出$(1.3, 0.9)$。
2. 为什么是$(I - H)^2 = I - H$？
3. 设计矩阵有 20 行和 4 列。$\operatorname{tr} H$是多少？$H$的对角线元素的平均值是多少？
:::

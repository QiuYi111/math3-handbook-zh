---
title: 线性模型
---

只有一条直线和一个输入，对大多数数据来说不够用。鱼的重量取决于它的长度和年龄；公寓的价格取决于面积、楼层和所在区域。矩阵可以同时处理这些情况。本节的模型包括直线、多项式、分组及其组合，本章其余部分用同一套公式处理它们。

## 矩阵形式的模型

::: definition def:ols-linear-model (线性回归模型)
设$X$是已知的$n \times p$矩阵，秩为$p$，且$p < n$。**线性回归模型**说，随机向量$\mathbf{Y}$（$\mathbb{R}^n$）满足
$$ \mathbf{Y} = X\boldsymbol{\beta} + \boldsymbol{\varepsilon} , \qquad E\boldsymbol{\varepsilon} = \mathbf{0} , \qquad \operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2 I_n , $$
其中$\boldsymbol{\beta} \in \mathbb{R}^p$和$\sigma^2 > 0$是未知参数。当附加$\boldsymbol{\varepsilon} \sim \mathcal{N}_n(\mathbf{0}, \sigma^2 I_n)$时，模型的误差服从正态分布。
:::

::: lean def:ols-linear-model
:::

条件$\operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2 I_n$是“方差相等且互不相关”的矩阵形式（见协方差矩阵）。模型的第$i$行是$Y_i = \mathbf{x}_i^{\mathsf T}\boldsymbol{\beta} + \varepsilon_i$，其中$\mathbf{x}_i^{\mathsf T}$是$X$的第$i$行。所以$Y_i$的均值是第$i$行各数的线性组合，而且每一行用的权重$\beta_1, \dots, \beta_p$都相同。

::: definition def:ols-design-matrix (设计矩阵)
@def:ols-linear-model中的矩阵$X$称为**设计矩阵**。它的列是回归变量，它的行$\mathbf{x}_1^{\mathsf T}, \dots, \mathbf{x}_n^{\mathsf T}$描述$n$个观测。全1列是截距列，它的系数是截距。
:::

::: lean def:ols-design-matrix
:::

对于@sec:ols-line的简单模型，$p = 2$，设计矩阵的行是$(1, x_i)$。这时条件$\operatorname{rank} X = p$说明$x_i$不全相等。一般地，它说明没有哪一列是其他列的线性组合。没有这个条件，两个不同的向量$\boldsymbol{\beta}$会给出相同的均值$X\boldsymbol{\beta}$，数据就无法区分它们。

“线性”指的不是回归变量，而是参数。$X$的列可以是输入的任意已知函数：$x^2$、$\ln x$、$\sin x$，或两个输入的乘积。模型是线性的，因为均值关于$\boldsymbol{\beta}$是线性的。

## 多项式项

只弯一次的曲线，常常可以用抛物线拟合。设计矩阵增加第三列，每一行是$(1, x_i, x_i^2)$，模型为$Y_i = \beta_0 + \beta_1 x_i + \beta_2 x_i^2 + \varepsilon_i$。

::: example ex:ols-anscombe-two (直线拟合不了的曲线)
安斯康姆 [@anscombe1973] 的四个数据集中，第二个的$x = 4, 5, \dots, 14$按某种顺序排列，$y$值组成一条光滑的拱形曲线。最小二乘直线为$y = 3.00 + 0.500x$，它的误差中间为正，两端为负。最小二乘抛物线为
$$ y = -5.9957 + 2.7808x - 0.12671x^2 , $$
它的误差大小都小于$0.003$。这些数据点落在这条抛物线上，“精确到小数点后两位”是对数据的描述。
:::

@fig:ols-residual-plot展示了怎样找到这样的曲线。把拟合的误差对$x$作图，得到残差图。如果模型正确，误差围绕0散布，没有规律。图中有拱形，说明均值不是一条直线，加上平方项就能去掉这个拱形。

::: figure fig:ols-residual-plot {fig=p2-ols-residual-plot width=0.8}
安斯康姆第二组数据。(a) 数据点，附最小二乘直线和最小二乘抛物线。(b) 直线的误差组成拱形。(c) 抛物线的误差都很接近 0。
:::

## 指示列与交互作用

一个回归变量可以标记一个组。**指示回归变量**是一列，组内的观测取1，其他观测取0。它的系数，是在其他回归变量固定不变时，该组的均值与其他组的均值之差。

::: example ex:ols-indicator (两组作为回归分析)
安娜种了六株幼苗：三株不施肥，高4、5、6厘米；三株施肥，高7、8、9厘米。对施肥的幼苗设$d_i = 1$，否则设$d_i = 0$，然后拟合$Y_i = \beta_0 + \beta_1 d_i + \varepsilon_i$。在总共$n = 6$株中，有$n_1 = 3$株施肥，
$$ X^{\mathsf T}X = \begin{bmatrix} 6 & 3 \\ 3 & 3 \end{bmatrix} , \qquad X^{\mathsf T}\mathbf{y} = \begin{bmatrix} 39 \\ 24 \end{bmatrix} , $$
正规方程给出$\hat\beta_0 = 5$和$\hat\beta_1 = 3$。截距是未施肥料植物的平均值，斜率是两个平均值之差。包含一个指示变量的回归用于比较两个组。
:::

组数更多时，除一个参照组外，每组用一个指示变量。这样每个系数就是一个组与参照组之差。第11章将进一步展开这种方差分析的看法。

一个交互项使一个自变量的影响依赖于另一个自变量。对于输入$x$和$d$，模型
$$ Y_i = \beta_0 + \beta_1 x_i + \beta_2 d_i + \beta_3 x_i d_i + \varepsilon_i $$
它有一列$x_i d_i$。在组$d = 0$中，直线是$\beta_0 + \beta_1 x$；在组$d = 1$中，直线是$(\beta_0 + \beta_2) + (\beta_1 + \beta_3)x$。所以$\beta_3$是两个斜率之差。这样拟合模型，得到的直线与把各组分别拟合相同，但$\sigma^2$只用两个组共同估计一个值。

::: example ex:ols-interaction (两条斜率不同的直线)
健二在两种土壤中测量植物在温度$x = 15, 20, 25$°C下的生长，每种土壤中每个温度各有一株。设计矩阵有六行。土壤$d = 0$的三行是$(1, x, 0, 0)$，土壤$d = 1$的三行是$(1, x, 1, x)$。它的秩是4，因为前两列和后两列各自都让一条直线经过三个不同的点。
:::

::: pitfall pit:ols-dummy-trap (多了一个指示变量)
有截距和$k$组时，不要用$k$个指示变量。每行恰有一个指示变量等于1，所以$k$个指示变量列相加就是截距列。于是$X$的秩小于$p$，系数无法确定。用$k - 1$个指示变量，或者去掉截距。
:::

::: check chk:ols-model
1. 对模型$Y_i = \beta_0 + \beta_1 x_i + \beta_2 x_i^2 + \varepsilon_i$，取$x = -1, 0, 1, 2$，写出它的设计矩阵。它的秩是多少？
2. 在@ex:ols-indicator中，六株植物的拟合值是多少？
3. 模型$Y_i = \beta_0 e^{\beta_1 x_i} + \varepsilon_i$是线性回归模型吗？模型$Y_i = \beta_0 + \beta_1 e^{x_i} + \varepsilon_i$是吗？
:::

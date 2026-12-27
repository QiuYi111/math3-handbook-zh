---
title: 诊断
---

最后两节的公式在模型正确时成立。数据能告诉我们模型何时出错，但只有我们主动去查看才行。本节先从四组数据入手，它们数值相同，图像却不同；随后构建工具，找出拟合所依赖的点。

## 四组数据，各配一条直线

安斯康姆构造了四组数据，每组十一点 [@anscombe1973]。在全部四组中，$x$的均值为 9，$y$的均值为$7.50$，相关系数为$0.816$，最小二乘直线为$y = 3.00 + 0.500x$，且$R^2 = 0.67$（保留两位小数）。@fig:ols-anscombe表明这四组数据没有其他共同之处。

::: figure fig:ols-anscombe {fig=p2-ols-anscombe width=1}
安斯康姆的四组数据及其共同的最小二乘直线$y = 3.00 + 0.500x$。（a）一条直线周围的点云。（b）一条光滑曲线。（c）一条直线，有一个点远离它，已用圆圈标出。（d）十个点取$x$的同一个值，另有一个点在右侧远处，已用圆圈标出。
:::

第一组符合模型。第二组需要平方项，正如@ex:ols-anscombe-two所示。在第三组中，十个点恰好落在一条斜率较小的直线上，另有一个点把拟合拉高。第四组的斜率由一个点决定：去掉这个点，十个$x$的值都相等，斜率就无法估计。在做任何区间分析之前，先画出数据，并画出残差对拟合值的图。

## 帽子值

拟合值$\hat Y_i = \sum_j h_{ij}Y_j$是响应值的加权和。$Y_i$的权重衡量了点$i$对拟合结果的拉引程度。

::: definition def:ols-hat-value (帽子值)
观测$i$的**帽子值**是帽子矩阵$H$的第$h_{ii}$个对角元素。
:::

::: lean def:ols-hat-value
:::

许多书和程序把$h_{ii}$叫做该点的杠杆值。由于$h_{ii} = \frac{\partial \hat Y_i}{\partial Y_i}$，$Y_i$每变化 1，拟合值就移动$h_{ii}$。帽子值只取决于$X$，与响应值无关。

::: proposition prop:ols-hat-value-bounds (帽子值的上下界)
设$X$为带截距列、秩为$p$的$n \times p$矩阵。则
$$ \frac1n \le h_{ii} \le 1 \quad \text{for each } i , \qquad \sum_{i=1}^n h_{ii} = p . $$
:::

::: proof
和为$\operatorname{tr} H = p$，由@prop:ols-hat-properties得。由于$H$是对称且幂等的，故有$h_{ii} = (H^2)_{ii} = \sum_j h_{ij}^2 \ge h_{ii}^2$，因此$0 \le h_{ii} \le 1$。将同样的论证应用于对称幂等矩阵$H - \frac1n\mathbf{1}\mathbf{1}^{\mathsf T}$，可得$h_{ii} \ge \frac1n$（@exr:ols-line-hat-values）。
:::

::: lean prop:ols-hat-value-bounds
:::

帽子值的平均值为$\frac pn$。常用的经验法则是，若$h_{ii} > \frac{2p}{n}$，就标记该点为可疑点。对于直线，由@prop:ols-simple-formulas得$h_{ii} = \frac1n + \frac{(x_i - \bar x)^2}{S_{xx}}$，因此帽子值大意味着$x_i$离其他点远。在安斯康姆第四组数据中，十个帽子值都是$0.1$，位于$x = 19$的点的帽子值为$h_{ii} = 1$：不论它的$y$值是多少，直线都经过它。

帽子值大是警告，不是错误。@fig:ols-hat-value在第一组数据中加一个点，$h = 0.68$，分别放在两个高度上。点在直线上时，它证实了拟合，并使斜率更精确；点在直线外时，它把拟合拉向自己。

::: figure fig:ols-hat-value {fig=p2-ols-hat-value width=0.8}
第一组数据加上第十二个点，该点位于$x = 24$，帽子值为$0.68$。虚线是不加点时的拟合，实线是加点后的拟合。（a）点在虚线上，两种拟合一致。（b）点在虚线下方，拟合转向$y = 6.26 + 0.109x$。
:::

## 标准化残差

由@thm:ols-moments，$\operatorname{Var} e_i = \sigma^2(1 - h_{ii})$。帽子值大的点，残差小，因为拟合会跟着这些点走。为了在同一尺度上比较残差，把每个残差除以其估计标准差。观测$i$的**标准化残差**为
$$ r_i = \frac{e_i}{s\sqrt{1 - h_{ii}}} . $$
在模型下，大多数$r_i$落在$-2$与$2$之间。在安斯康姆第三组中，点$(13, 12.74)$有$h_{ii} = 0.236$和$r_i = 3.00$。

## Cook距离

去掉某个点后拟合变化很大，这个点就重要。设$\hat{\boldsymbol{\beta}}_{(i)}$为去掉观测$i$后数据的最小二乘估计。

::: definition def:ols-cooks-distance (Cook距离)
观测$i$的**库克距离**是
$$ D_i = \frac{\lVert X\hat{\boldsymbol{\beta}} - X\hat{\boldsymbol{\beta}}_{(i)} \rVert^2}{p s^2} . $$
:::

::: lean def:ols-cooks-distance
:::

它衡量删除该点时所有拟合值移动了多远，以$s^2$为单位。R. Dennis Cook 于 1977 年提出它，用来衡量每个点对估计的贡献[@cook1977]。这个定义需要$n$次拟合。下面的引理把它们减为一次。

::: lemma lem:ols-delete-one (删除一个观测值)
假设$X$去掉第$i$行后仍具有秩$p$。则$h_{ii} < 1$，
$$ \hat{\boldsymbol{\beta}} - \hat{\boldsymbol{\beta}}_{(i)} = \frac{(X^{\mathsf T}X)^{-1}\mathbf{x}_i e_i}{1 - h_{ii}} , \qquad Y_i - \mathbf{x}_i^{\mathsf T}\hat{\boldsymbol{\beta}}_{(i)} = \frac{e_i}{1 - h_{ii}} . $$
:::

::: proof
设$\hat y_{(i)} = \mathbf{x}_i^{\mathsf T}\hat{\boldsymbol{\beta}}_{(i)}$，设$\mathbf{y}^*$为把$Y_i$换成$\hat y_{(i)}$后的数据向量。$\mathbf{y}^*$的平方和是$\sum_{j \ne i}(Y_j - \mathbf{x}_j^{\mathsf T}\mathbf{b})^2 + (\hat y_{(i)} - \mathbf{x}_i^{\mathsf T}\mathbf{b})^2$。在$\mathbf{b} = \hat{\boldsymbol{\beta}}_{(i)}$处，第一个和取最小值，最后一项为 0。所以$\hat{\boldsymbol{\beta}}_{(i)}$是$\mathbf{y}^*$的最小二乘估计，并且
$$ \hat{\boldsymbol{\beta}} - \hat{\boldsymbol{\beta}}_{(i)} = (X^{\mathsf T}X)^{-1}X^{\mathsf T}(\mathbf{Y} - \mathbf{y}^*) = (X^{\mathsf T}X)^{-1}\mathbf{x}_i(Y_i - \hat y_{(i)}) . $$
左乘$\mathbf{x}_i^{\mathsf T}$得$\hat Y_i - \hat y_{(i)} = h_{ii}(Y_i - \hat y_{(i)})$。于是$Y_i - \hat y_{(i)} = e_i + (\hat Y_i - \hat y_{(i)}) = e_i + h_{ii}(Y_i - \hat y_{(i)})$，所以$(1 - h_{ii})(Y_i - \hat y_{(i)}) = e_i$。若$h_{ii} = 1$，则由@prop:ols-hat-value-bounds的证明，$h_{ij} = 0$对$j \ne i$成立，且$H\mathbf{u} = \mathbf{u}$对第$i$行的单位向量$\mathbf{u}$成立。于是$\mathbf{u} \in C(X)$，而$X$去掉第$i$行后的列线性相关，与假设矛盾。故$h_{ii} < 1$，可以作除法。
:::

::: lean lem:ols-delete-one
:::

将第一个公式代入定义中。由于 $\mathbf{x}_i^{\mathsf T}(X^{\mathsf T}X)^{-1}X^{\mathsf T}X(X^{\mathsf T}X)^{-1}\mathbf{x}_i = h_{ii}$，
$$ D_i = \frac{e_i^2 h_{ii}}{p s^2 (1 - h_{ii})^2} = \frac{r_i^2}{p} \cdot \frac{h_{ii}}{1 - h_{ii}} . $$ {#eq:ols-cook-formula}
点的标准化残差大或帽子值大时，其距离就大。常用的经验法则是，若$D_i > 1$，就认为距离大。

::: example ex:ols-spring-diagnostics (弹簧例子的诊断)
对于弹簧数据，$s = 0.796$，帽子值为$0.6, 0.3, 0.2, 0.3, 0.6$。标准化残差为$-0.40, -0.15, 1.41, -1.35, 0.40$，由@eq:ols-cook-formula得到库克距离$0.12, 0.005, 0.25, 0.39, 0.12$。第三个点的残差最大，但第四个点的距离更大，因为它的帽子值更大。没有哪个点特别突出。
:::

@fig:ols-cooks比较安斯康姆的第一组和第三组数据。第一组中最大距离是$0.49$。第三组中，点$(13, 12.74)$有$D = 1.39$，其余点都低于$0.31$。第四组中，位于$x = 19$的点有$h_{ii} = 1$，它的距离没有定义：去掉它后直线不存在。

::: figure fig:ols-cooks {fig=p2-ols-cooks width=0.8}
安斯康姆第一组和第三组的库克距离，横轴是数据中点的编号。（a）没有点特别突出。（b）第 3 个点在$(13, 12.74)$处，$D = 1.39$。
:::

## R 平方的分解

设$\operatorname{TSS} = \sum_i (Y_i - \bar Y)^2$为总平方和，$\operatorname{ESS} = \sum_i (\hat Y_i - \bar Y)^2$为拟合解释的平方和。

::: proposition prop:ols-r2-decomposition (平方和的分解)
如果$X$有截距列，则$\operatorname{TSS} = \operatorname{ESS} + \operatorname{RSS}$。所以
$$ R^2 = \frac{\operatorname{ESS}}{\operatorname{TSS}} = 1 - \frac{\operatorname{RSS}}{\operatorname{TSS}} $$
落在$[0, 1]$内。对于直线，$R^2 = r^2$，即$x$与$y$的相关系数的平方。
:::

::: proof
记作$\mathbf{Y} - \bar Y\mathbf{1} = (\hat{\mathbf{Y}} - \bar Y\mathbf{1}) + \mathbf{e}$。第一个向量位于$C(X)$中，因为$\mathbf{1}$如此，而由@prop:ols-hat-properties可知$\mathbf{e}$与$C(X)$正交。由勾股定理即得该恒等式。对于一条直线，$\hat Y_i - \bar Y = \hat\beta_1(x_i - \bar x)$，因此$\operatorname{ESS} = \hat\beta_1^2 S_{xx} = \frac{S_{xy}^2}{S_{xx}}$，并且$\frac{\operatorname{ESS}}{\operatorname{TSS}} = \frac{S_{xy}^2}{S_{xx}S_{yy}} = r^2$。
:::

::: lean prop:ols-r2-decomposition
:::

对于弹簧，$\operatorname{TSS} = 10$和$\operatorname{RSS} = 1.9$，所以$R^2 = 0.81 = 0.9^2$：该拟合解释了伸长量变化的81%。

::: pitfall pit:ols-r-squared (R 平方高并不能证明模型)
安斯康姆的四组数据都有$R^2 = 0.67$，但只有一组符合模型。用直线拟合一条曲线，可以做到$R^2 = 0.99$，而残差呈明显的拱形。此外，增加一列时，$R^2$永不下降（@exr:ols-add-column），所以按这个指标，模型越大总是越好。@sec:ols-model-choice给出了更好的模型比较方法。
:::

::: check chk:ols-diagnostics
1. 一个设计有$n = 30$行和$p = 3$列，其中有一个帽子值为$0.45$。按经验法则，它算大吗？
2. 在$p = 2$的模型中，一个点有$r_i = 2$和$h_{ii} = 0.5$。求$D_i$。
3. 为什么$R^2$在$y$对$x$的回归中与在$x$对$y$的回归中相同？
:::

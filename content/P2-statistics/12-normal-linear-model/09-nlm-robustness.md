---
title: 当假设不成立时
---

正态线性模型对误差作三个假设：均值为零、协方差为$\sigma^2 I_n$，以及服从正态分布。实际误差很少恰好服从正态分布，方差也常常不相等。本节按所需假设把本章的结果分类，并给出一种修正方差不等的方法。

## 不假设正态性

高斯-马尔可夫定理以及@thm:ols-moments的矩只需要前两个假设。因此，即使不假设正态性，$\hat{\boldsymbol{\beta}}$仍然无偏，协方差仍为$\sigma^2(X^{\mathsf T}X)^{-1}$，仍是最佳线性无偏估计，$s^2$也仍然无偏。失效的是精确分布：$\frac{\operatorname{RSS}}{\sigma^2}$不再服从$\chi^2(n - p)$，$\hat{\boldsymbol{\beta}}$不再服从正态分布，$F$统计量也不再服从$F(q, n - p)$。

对于大样本，精确分布会在极限下重新出现。估计量$\hat{\boldsymbol{\beta}} - \boldsymbol{\beta} = G X^{\mathsf T}\boldsymbol{\varepsilon}$是独立误差的加权和，只要没有哪一个权重占主导，中心极限定理就使它接近正态分布。权重的大小由帽子值$h_{ii}$来度量。

::: proposition prop:nlm-large-sample (大样本下的F检验) {lean="none: needs the central limit theorem for triangular arrays in several dimensions; Mathlib does not have it"}
设误差相互独立且同分布，均值为 0，方差有限 $\sigma^2$，设计随 $n$变化，使得 $\max_i h_{ii} \to 0$当 $n \to \infty$时成立，其中 $p$和 $C$固定。在 $H_0 : C\boldsymbol{\beta} = \mathbf{0}$条件下，统计量 $qF$依分布收敛于 $\chi^2(q)$，水平为 $\alpha$的 $F$检验的拒绝概率趋于 $\alpha$。
:::

这里不给出证明。证明用Lindeberg中心极限定理处理加权和$\mathbf{a}^{\mathsf T}X^{\mathsf T}\boldsymbol{\varepsilon}$，用大数定律处理$s^2$。《数理统计（数学）P7》给出了证明。帽子值的条件不可缺少。如果某个观测的帽子值始终接近1，它的误差在估计中就有很大的权重。无论$n$多大，估计量的分布都接近该误差的分布。

由于$qF(q, m)$在$m \to \infty$时趋近于$\chi^2(q)$，因此$F$点与卡方点在大样本下一致。$F$检验在正态性下是精确的，无正态性时也近似成立，因此无论何种情况都是稳妥的选择。

## 方差不等

现在假设误差项相互独立，均值为 0，方差为 $\sigma_1^2, \dots, \sigma_n^2$，且可能不同。这称为异方差性。通过 @eq:nlm-ols-wrong-cov与$\sigma^2V = \operatorname{diag}(\sigma_i^2)$，$\hat{\boldsymbol{\beta}}$的协方差为
$$ \operatorname{Cov}\hat{\boldsymbol{\beta}} = G\Big(\sum_{i=1}^n \sigma_i^2\mathbf{x}_i\mathbf{x}_i^{\mathsf T}\Big)G , \qquad G = (X^{\mathsf T}X)^{-1} . $$ {#eq:nlm-sandwich-true}
经典估计$s^2G$假设所有$\sigma_i^2$相等，它可能偏小，也可能偏大。如果方差已知，就可以用@thm:nlm-aitken。方差未知时，我们仍可以估计@eq:nlm-sandwich-true。这个公式是中间一项的两边都乘上矩阵$G$，下面估计量的名称由此而来。

::: proposition prop:nlm-sandwich (三明治估计量)
设误差项相互独立，均值为 0，方差为 $\sigma_i^2$，残差为 $\mathbf{e} = (I - H)\mathbf{Y}$。

1. $E\,e_i^2 = (1 - h_{ii})^2\sigma_i^2 + \sum_{j \ne i} h_{ij}^2\sigma_j^2$。如果所有$\sigma_j^2 = \sigma^2$，上式就是$(1 - h_{ii})\sigma^2$。
2. @eq:nlm-sandwich-true的**三明治估计量**$\hat V = G\big(\sum_i e_i^2\mathbf{x}_i\mathbf{x}_i^{\mathsf T}\big)G$满足
$$ E\hat V = G\Big(\sum_{i=1}^n E(e_i^2)\,\mathbf{x}_i\mathbf{x}_i^{\mathsf T}\Big)G . $$
:::

::: proof
1. 由于$(I - H)X = 0$，$\mathbf{e} = (I - H)\boldsymbol{\varepsilon}$，所以$e_i = \sum_j(\delta_{ij} - h_{ij})\varepsilon_j$，其中$\delta_{ij}$在$i = j$时为1，否则为0。$\varepsilon_j$相互独立且均值为0，因此$E\,e_i^2 = \sum_j(\delta_{ij} - h_{ij})^2\sigma_j^2$，这就是该公式。当方差相等时，结果为$\sigma^2(1 - 2h_{ii} + \sum_j h_{ij}^2) = \sigma^2(1 - h_{ii})$，因为$\sum_j h_{ij}^2 = (H^2)_{ii} = h_{ii}$。
2. 矩阵$\hat V$是数$e_i^2$的线性组合，系数矩阵固定。对每一项取平均。
:::

::: lean prop:nlm-sandwich
:::

当所有$h_{ij}$都很小时，$E\,e_i^2$接近$\sigma_i^2$，$\hat V$在平均意义下接近真值。在方差不等但有界的条件下，由@prop:nlm-large-sample，对大$n$而言，无论方差怎样分布，区间$\hat\beta_j \pm z_{\alpha/2}\sqrt{\hat V_{jj}}$的覆盖概率都接近$1 - \alpha$。哈尔伯特·怀特于1980年证明了这类结果，并据此给出一个检验方差是否相等的检验[@white1980]。

::: example ex:nlm-spring-sandwich (弹簧数据的三明治标准误)
弹簧残差为$\mathbf{e} = (-0.2, -0.1, 1.0, -0.9, 0.2)$，帽子值为$0.6, 0.3, 0.2, 0.3, 0.6$。中间矩阵为$\sum_i e_i^2\mathbf{x}_i\mathbf{x}_i^{\mathsf T} = \begin{pmatrix} 1.9 & 6.5 \\ 6.5 & 23.04 \end{pmatrix}$，于是
$$ \hat V = \begin{pmatrix} 0.0826 & -0.0302 \\ -0.0302 & 0.0114 \end{pmatrix} . $$
三明治标准误是$0.287$和$0.107$，而经典标准误是$0.835$和$0.252$。这里前者小得多，因为两个较大的残差位于$x = 3$和$x = 4$，靠近中间，对斜率影响很小。两个端点的帽子值为$0.6$，它们的残差平均缩小为原来的$1 - h_{ii} = 0.4$。
:::

@fig:nlm-sandwich展示了事情的两个方面。方差不相等时，经典区间在任何样本量下都是错的，增加数据也无济于事。三明治区间在大样本下是正确的，但在小样本下偏短，如例所示。

::: figure fig:nlm-sandwich {fig=p2-nlm-sandwich width=1}
在方差不等时，斜率的名义95%$t$区间覆盖率随样本量变化的情况。每个$n$做了4000次模拟（随机种子为3）。设计取$x_i = \frac{i - 0.5}{n}$在$(0, 1)$上，均值为$1 + 2x$，误差标准差为$0.1 + 2x^2$，并在右端最大。经典区间对每个$n$都保持在89%左右。三明治区间在$n = 10$时更差，随$n$增大趋近95%。
:::

::: pitfall pit:nlm-sandwich-small-n (三明治标准误在小样本中偏小)
根据@prop:nlm-sandwich的第1部分，帽子值较大的点上，残差会被缩小，所以三明治估计量偏低。当$n = 10$或 20 时，这种偏低较大，置信区间的实际覆盖率低于宣称的覆盖率。程序提供了修正方法：把$e_i^2$除以$1 - h_{ii}$，或把$\hat V$乘以$\frac{n}{n - p}$。小样本中应使用其中一种。但若某个帽子值接近 1，则任何一种修正都不可信。
:::

::: check chk:nlm-robustness
1. 本章哪些结论无需假设误差服从正态分布，哪些需要？
2. 一个包含$n = 100$行的设计有一个帽子值$0.9$。@prop:nlm-large-sample能否保护$F$检验？
3. 在@ex:nlm-spring-sandwich中，计算$E\,e_1^2$时假设方差相等。
:::

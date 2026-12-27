---
title: 线性无偏估计量
---

最小二乘法是估计$\boldsymbol{\beta}$的一种方法。还有许多其他方法：连接两个端点的直线、穿过两个组均值的直线、斜率的中位数。要说最小二乘法最好，必须先确定竞争对手的范围和质量标准。本节的竞争对手是线性无偏估计量，标准是方差。

## 估计量的类别

本节和下一节只用到@def:nlm-normal-linear-model的前两个条件：$E\boldsymbol{\varepsilon} = \mathbf{0}$和$\operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2 I_n$。误差不必服从正态分布。我们只估计一个线性函数$\theta = \mathbf{a}^{\mathsf T}\boldsymbol{\beta}$，例如某个系数、两个系数之差，或者新数据行处的均值响应$\mathbf{x}_0^{\mathsf T}\boldsymbol{\beta}$。

::: definition def:nlm-linear-unbiased (线性无偏估计量的定义)
若$\theta = \mathbf{a}^{\mathsf T}\boldsymbol{\beta}$的一个估计量具有形式$\mathbf{c}^{\mathsf T}\mathbf{Y}$，其中$\mathbf{c} \in \mathbb{R}^n$为固定向量，则称它为线性估计量。若它还对每个$\boldsymbol{\beta} \in \mathbb{R}^p$满足$E\,\mathbf{c}^{\mathsf T}\mathbf{Y} = \mathbf{a}^{\mathsf T}\boldsymbol{\beta}$，则称它为**线性无偏估计量**。
:::

::: lean def:nlm-linear-unbiased
:::

其均值为 $E\,\mathbf{c}^{\mathsf T}\mathbf{Y} = \mathbf{c}^{\mathsf T}X\boldsymbol{\beta}$。当两个线性函数一致时，它对每个 $\boldsymbol{\beta}$ 都等于 $\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$，即
$$ X^{\mathsf T}\mathbf{c} = \mathbf{a} . $$ {#eq:nlm-unbiased}
方差是 $\operatorname{Var}\mathbf{c}^{\mathsf T}\mathbf{Y} = \mathbf{c}^{\mathsf T}(\sigma^2 I_n)\mathbf{c} = \sigma^2\lVert \mathbf{c} \rVert^2$。因此，比较线性无偏估计量是一个几何问题：在满足 @eq:nlm-unbiased 的向量 $\mathbf{c}$ 中，找出最短的一个。

::: definition def:nlm-blue (最佳线性无偏估计量)
若对每个$\theta$的线性无偏估计量$\mathbf{c}^{\mathsf T}\mathbf{Y}$，以及$\boldsymbol{\beta}$和$\sigma^2$的每个取值，都满足$\operatorname{Var}\mathbf{c}_*^{\mathsf T}\mathbf{Y} \le \operatorname{Var}\mathbf{c}^{\mathsf T}\mathbf{Y}$，则称$\theta$的线性无偏估计量$\mathbf{c}_*^{\mathsf T}\mathbf{Y}$为**最佳线性无偏估计量**。
:::

::: lean def:nlm-blue
:::

简称 BLUE。由于这一类中的估计量都是无偏的，所以方差最小的估计量在类中均方误差也最小。

::: example ex:nlm-weighted-means (五次读数的加权平均值)
取 $X = \mathbf{1}$，使得 $Y_i$具有共同的均值 $\mu$，且 $\theta = \mu$。条件 @eq:nlm-unbiased说明 $\sum_i c_i = 1$：每一个权重之和为1的加权平均是无偏的。写出 $\mathbf{c} = \frac{1}{n}\mathbf{1} + \mathbf{d}$，其中 $\sum_i d_i = 0$。向量 $\mathbf{1}$ 和 $\mathbf{d}$ 互相正交，所以
$$ \operatorname{Var}\mathbf{c}^{\mathsf T}\mathbf{Y} = \sigma^2\Big(\frac{1}{n} + \lVert \mathbf{d} \rVert^2\Big) . $$
当$n = 5$时，全部五个读数的均值方差为$0.2\sigma^2$，三个读数的均值方差为$\frac{1}{3}\sigma^2$，两个读数的均值方差为$0.5\sigma^2$，单个读数的方差为$\sigma^2$。等权重最好；其他任何选择都会多付出 $\sigma^2\lVert\mathbf{d}\rVert^2$。
:::

每个线性模型都是同样的情形，@sec:nlm-gauss-markov证明了这一点。最优向量$\mathbf{c}$位于$X$的列空间中；其他任何无偏估计量$\mathbf{c}$都多出一个正交部分，这只会使方差增大。

::: example ex:nlm-slopes (弹簧斜率的三个估计量)
对于弹簧，取$x_i = i$，其中$i = 1, \dots, 5$。下面是斜率$\beta_1$的三个线性无偏估计量。连接端点的直线给出$\frac{Y_5 - Y_1}{4}$，其中$\mathbf{c} = \frac{1}{4}(-1, 0, 0, 0, 1)$，方差为$\frac{2}{16}\sigma^2 = 0.125\sigma^2$。连接前两点的均值与后两点的均值的直线给出$\frac{(Y_4 + Y_5) - (Y_1 + Y_2)}{6}$，方差为$\frac{4}{36}\sigma^2 = 0.111\sigma^2$。最小二乘法给出$\frac{\sigma^2}{S_{xx}} = 0.1\sigma^2$。每个$\mathbf{c}$都满足$\sum_i c_i = 0$和$\sum_i c_i x_i = 1$，即@eq:nlm-unbiased，其中$\mathbf{a} = (0, 1)$。
:::

## 可估函数

当$X$的秩为$p$时，每个线性函数$\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$都有线性无偏估计量，例如$\mathbf{a}^{\mathsf T}\hat{\boldsymbol{\beta}}$。有些设计写出的系数比数据能区分的更多。仅在本小节，设$X$的秩为$r < p$。

::: definition def:nlm-estimable (可估函数的定义)
如果线性函数$\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$至少有一个线性无偏估计量，就称它为**可估函数**。
:::

::: lean def:nlm-estimable
:::

::: proposition prop:nlm-estimable (哪些函数是可估的)
设$X$为任意秩的$n \times p$矩阵。

1. 函数$\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$是可估的，当且仅当$\mathbf{a}$位于$X$的行空间中。
2. 如果$\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$可估，则$\mathbf{a}^{\mathsf T}\mathbf{b}$对正规方程$X^{\mathsf T}X\mathbf{b} = X^{\mathsf T}\mathbf{y}$的每个解$\mathbf{b}$都取相同的值。
:::

::: proof
1. 由@eq:nlm-unbiased，无偏的$\mathbf{c}$存在，当且仅当对某个$\mathbf{c}$有$\mathbf{a} = X^{\mathsf T}\mathbf{c}$，即$\mathbf{a}$是$X$各行的线性组合。
2. 写出 $\mathbf{a} = X^{\mathsf T}\mathbf{c}$。然后写出 $\mathbf{a}^{\mathsf T}\mathbf{b} = \mathbf{c}^{\mathsf T}X\mathbf{b}$。每一个正规方程的解 $\mathbf{b}$ 都给出相同的向量 $X\mathbf{b}$，它是 $\mathbf{y}$ 在列空间（@prop:lsq-projection）上的正交投影。因此 $\mathbf{a}^{\mathsf T}\mathbf{b}$ 与 $\mathbf{b}$ 的选择无关。
:::

::: lean prop:nlm-estimable
:::

::: example ex:nlm-two-groups (系数过多的两组数据)
两组观测数据记为$Y_{ij} = \mu + \alpha_i + \varepsilon_{ij}$，其中$i = 1, 2$。$X$的行分别对应第1组的$(1, 1, 0)$和第2组的$(1, 0, 1)$，所以$p = 3$和$r = 2$。组均值$\mu + \alpha_1$和$\mu + \alpha_2$可估，它们的差$\alpha_1 - \alpha_2$也可估，其中$\mathbf{a} = (0, 1, -1) = (1, 1, 0) - (1, 0, 1)$。函数$\mu$不可估：$s(1, 1, 0) + t(1, 0, 1) = (1, 0, 0)$迫使$s = t = 0$，进而得到$s + t = 1$，产生矛盾。数据对$\mu$能说的，对$\alpha_1$和$\alpha_2$也都能说。
:::

::: pitfall pit:nlm-not-estimable (不可估系数的软件输出)
若设计矩阵的秩为$r < p$，各程序会各自设法让它满秩。有的程序去掉最后一个指示变量列，有的程序加入约束$\sum_i \alpha_i = 0$。于是，各程序报告的“$\alpha_1$的估计值”各不相同。只有可估函数（如各组均值之差）在任何一种选择下都有相同的估计值。在弄清程序用了哪个约束之前，不要解读系数。
:::

从现在起，$X$再次具有秩$p$，除非有陈述另有说明。

::: check chk:nlm-linear-unbiased
1. 当$X = \mathbf{1}$和$n = 3$成立时，$\frac{Y_1 + 2Y_2 + Y_3}{4}$是否是$\mu$的线性无偏估计量？求其方差。
2. 在@ex:nlm-slopes中，验证$\mathbf{c} = \frac{1}{6}(-1, -1, 0, 1, 1)$满足@eq:nlm-unbiased。
3. 在@ex:nlm-two-groups中，$2\mu + \alpha_1 + \alpha_2$可估吗？
:::

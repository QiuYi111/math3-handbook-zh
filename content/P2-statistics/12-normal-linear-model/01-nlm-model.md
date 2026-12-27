---
title: 正态线性模型
---

第10章只在最后用到正态误差，用来求$t$统计量的分布。本章从一开始就把正态分布放进模型。这样模型就有密度函数，可以写出似然函数，本章的每个估计量和检验对任何样本量都有精确分布。

## 模型

::: definition def:nlm-normal-linear-model (正态线性模型)
设$X$ 为已知的$n \times p$ 矩阵，秩为$p$，且$p < n$。**正态线性模型**说的是
$$ \mathbf{Y} = X\boldsymbol{\beta} + \boldsymbol{\varepsilon} , \qquad \boldsymbol{\varepsilon} \sim \mathcal{N}_n(\mathbf{0}, \sigma^2 I_n) , $$
其中未知参数为$\boldsymbol{\beta} \in \mathbb{R}^p$和$\sigma^2 > 0$。等价地，$\mathbf{Y} \sim \mathcal{N}_n(X\boldsymbol{\beta}, \sigma^2 I_n)$。
:::

::: lean def:nlm-normal-linear-model
:::

这是带有正态误差的@def:ols-linear-model的线性回归模型。设计矩阵$X$是固定的。当自变量是随机的，比如在调查中时，我们基于其观测值进行条件分析，且本章的所有陈述在给定$X$的情况下均成立。

模型对误差有三条要求：均值为$\mathbf{0}$，协方差为$\sigma^2 I_n$，并且服从正态分布。其中只有前两条是@sec:nlm-gauss-markov中高斯-马尔可夫定理所需要的。正态分布是@sec:nlm-cochran和@sec:nlm-f-test的精确分布所必需的。@sec:nlm-robustness讨论的是第三个或第二个条件不成立时还剩下什么。

$\mathbf{Y}$在$\mathbf{y}$处的密度是
$$ f(\mathbf{y}; \boldsymbol{\beta}, \sigma^2) = (2\pi\sigma^2)^{-n/2} \exp\Big( -\frac{\lVert \mathbf{y} - X\boldsymbol{\beta} \rVert^2}{2\sigma^2} \Big) , $$
坐标彼此独立，方差为$\sigma^2$。指数中含有最小二乘法的平方和。这是高斯在1809年所使用的正态分布与最小二乘法之间的联系@gauss1809。

## 最大似然

设$\hat{\boldsymbol{\beta}} = (X^{\mathsf T}X)^{-1}X^{\mathsf T}\mathbf{y}$为最小二乘估计，$\operatorname{RSS} = \lVert \mathbf{y} - X\hat{\boldsymbol{\beta}} \rVert^2$。残差向量$\mathbf{y} - X\hat{\boldsymbol{\beta}}$与$X$的列向量正交（@thm:normal-equations）。因此，对每一个$\mathbf{b} \in \mathbb{R}^p$，勾股定理给出
$$ \lVert \mathbf{y} - X\mathbf{b} \rVert^2 = \operatorname{RSS} + (\hat{\boldsymbol{\beta}} - \mathbf{b})^{\mathsf T} X^{\mathsf T}X (\hat{\boldsymbol{\beta}} - \mathbf{b}) . $$ {#eq:nlm-split}
第二项是关于$\hat{\boldsymbol{\beta}} - \mathbf{b}$的二次型，其矩阵是正定矩阵$X^{\mathsf T}X$，只在$\mathbf{b} = \hat{\boldsymbol{\beta}}$处为零。这个恒等式还会在@sec:nlm-ellipsoids中用到，那时它的等值集变为椭球面。

::: proposition prop:nlm-mle (正态线性模型中的最大似然估计)
在@def:nlm-normal-linear-model的模型中，假设$\operatorname{RSS} > 0$。最大似然估计量为
$$ \hat{\boldsymbol{\beta}} = (X^{\mathsf T}X)^{-1}X^{\mathsf T}\mathbf{y} , \qquad \hat{\sigma}^2 = \frac{\operatorname{RSS}}{n} , $$
对数似然的最大值是 $-\frac{n}{2}\big(\ln(2\pi\hat{\sigma}^2) + 1\big)$。
:::

::: proof
对数似然函数是 $\ell(\mathbf{b}, s) = -\frac{n}{2}\ln(2\pi s) - \frac{1}{2s}\lVert \mathbf{y} - X\mathbf{b} \rVert^2$，其中 $s > 0$。对每个固定的 $s$，@eq:nlm-split 表明 $\ell$ 在 $\mathbf{b} = \hat{\boldsymbol{\beta}}$ 处取最大值，且该最大值与 $s$ 无关。因此，最大化轮廓似然 $\ell(\hat{\boldsymbol{\beta}}, s) = -\frac{n}{2}\ln(2\pi s) - \frac{\operatorname{RSS}}{2s}$，如 @def:mle-profile 所示。其导数 $-\frac{n}{2s} + \frac{\operatorname{RSS}}{2s^2}$ 在 $s < \frac{\operatorname{RSS}}{n}$ 时为正，之后为负。所以最大值在 $s = \frac{\operatorname{RSS}}{n}$ 处，对应的值为 $-\frac{n}{2}\ln(2\pi\hat{\sigma}^2) - \frac{n}{2}$。
:::

::: lean prop:nlm-mle
:::

$\boldsymbol{\beta}$ 的估计量与第10章相同：在正态误差下，最小二乘法就是最大似然法。$\sigma^2$ 的估计量不是 $s^2 = \frac{\operatorname{RSS}}{n - p}$，而是 $\hat{\sigma}^2 = \frac{\operatorname{RSS}}{n}$。由 @prop:ols-rss-expectation，$E\operatorname{RSS} = (n - p)\sigma^2$，所以
$$ E\hat{\sigma}^2 = \frac{n - p}{n}\sigma^2 . $$
偏倚是 $-\frac{p}{n}\sigma^2$。拟合沿着 $\mathbb{R}^n$ 的 $p$ 个方向跟随数据，残差则落在其余的 $n - p$ 个方向上，因此残差比误差小。

::: example ex:nlm-spring-mle (最大似然法下的弹簧)
对于@ex:ols-spring中的弹簧，载荷为$x = 1, \dots, 5$，长度为$y = 2, 3, 5, 4, 6$，最小二乘法得到$\hat{\boldsymbol{\beta}} = (1.3, 0.9)$和$\operatorname{RSS} = 1.9$。因此$\hat{\sigma}^2 = \frac{1.9}{5} = 0.38$，而$s^2 = \frac{1.9}{3} = 0.633$。对数似然的最大值为$-2.5\,(\ln(2\pi \cdot 0.38) + 1) = -4.676$。有五个数据点和两个系数时，$\sigma^2$的最大似然估计比无偏估计小$40$%。
:::

## 充分性

将密度函数指数中的@eq:nlm-split在$\mathbf{b} = \boldsymbol{\beta}$处展开：
$$ f(\mathbf{y}; \boldsymbol{\beta}, \sigma^2) = (2\pi\sigma^2)^{-n/2} \exp\Big( -\frac{\operatorname{RSS} + (\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})^{\mathsf T}X^{\mathsf T}X(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})}{2\sigma^2} \Big) . $$
数据仅通过$\hat{\boldsymbol{\beta}}$和$\operatorname{RSS}$进入。由因子分解定理（@thm:pest-factorization），统计量对$(\hat{\boldsymbol{\beta}}, \operatorname{RSS})$是$(\boldsymbol{\beta}, \sigma^2)$的充分统计量。该密度函数关于统计量$X^{\mathsf T}\mathbf{y}$和$\lVert \mathbf{y} \rVert^2$构成满秩指数族（@def:pest-exponential-family），因此该统计量对是完备的。@sec:nlm-gauss-markov利用这一点，将最小二乘法与所有无偏估计作比较，而不仅限于线性无偏估计。

@thm:ols-normal-inference给出了这两个统计量的规律：$\hat{\boldsymbol{\beta}} \sim \mathcal{N}_p(\boldsymbol{\beta}, \sigma^2(X^{\mathsf T}X)^{-1})$和$\frac{\operatorname{RSS}}{\sigma^2} \sim \chi^2(n - p)$，二者相互独立。证明使用了一个投影。$F$检验需要同时使用多个投影，而@sec:nlm-cochran提供了通用工具。

::: pitfall pit:nlm-mle-variance (当 p/n 较大时，最大似然方差过小。)
偏差因子 $\frac{n - p}{n}$ 只有在 $p$ 相对于 $n$ 较小时才接近 1。一个有 $n = 20$ 个观测值、含有 $p = 10$ 个系数的模型，满足 $E\hat{\sigma}^2 = \frac{\sigma^2}{2}$。此时用 $\hat{\sigma}^2$ 构造的每个区间都过短。区间和检验请使用 $s^2$。当 $p$ 以固定比例随 $n$ 增长时，$\hat{\sigma}^2$ 的偏差不会消失。
:::

::: check chk:nlm-model
1. 正态线性模型有$n = 12$、$p = 4$和$\operatorname{RSS} = 24$。求$\hat{\sigma}^2$和$s^2$。
2. 为什么$\boldsymbol{\beta}$的最大似然估计不依赖于$\sigma^2$？
3. 在@eq:nlm-split中，为什么交叉项$2(\mathbf{y} - X\hat{\boldsymbol{\beta}})^{\mathsf T}X(\hat{\boldsymbol{\beta}} - \mathbf{b})$为零？
:::

---
title: 正态误差下的推断
---

标准误表示估计值通常离真值有多远。要把它变成具有已知覆盖概率的区间，我们需要估计量的分布，而不仅是它的方差。误差为正态时，分布对每个$n$都是精确的。本节用第2章的投影定理证明这些分布，并构造三种区间。

## 估计量的分布

::: theorem thm:ols-normal-inference (正态线性模型中的推断)
假设模型@def:ols-linear-model的误差服从正态分布，设$c_{jj}$是矩阵$(X^{\mathsf T}X)^{-1}$的第$(j, j)$个元素。则

1. $\hat{\boldsymbol{\beta}} \sim \mathcal{N}_p\big(\boldsymbol{\beta}, \sigma^2(X^{\mathsf T}X)^{-1}\big)$;
2. $\frac{(n - p)s^2}{\sigma^2} = \frac{\operatorname{RSS}}{\sigma^2} \sim \chi^2(n - p)$;
3. $\hat{\boldsymbol{\beta}}$和$s^2$是独立的；
4. 对每一个$j$，$T_j = \frac{\hat\beta_j - \beta_j}{s\sqrt{c_{jj}}} \sim t(n - p)$。
:::

::: proof
设$\mathbf{Z} = \frac{\boldsymbol{\varepsilon}}{\sigma}$，它是$\mathbb{R}^n$中的标准正态向量。

1. 估计量$\hat{\boldsymbol{\beta}} = \boldsymbol{\beta} + A\boldsymbol{\varepsilon}$，其中$A = (X^{\mathsf T}X)^{-1}X^{\mathsf T}$，是正态向量的仿射变换。由@thm:sdist-mvn-affine可知，它是正态的，均值和协方差由@thm:ols-moments给出。
2. 帽子矩阵是到$C(X)$上的投影矩阵，该子空间维数为$p$，且$1 \le p < n$。由@prop:ols-rss-expectation的证明，$\frac{\operatorname{RSS}}{\sigma^2} = \lVert (I - H)\mathbf{Z} \rVert^2$。由@thm:sdist-projection-chi-squared（取$P = H$），它服从$\chi^2(n - p)$分布。
3. 由于$X^{\mathsf T}H = X^{\mathsf T}$，我们有$A = AH$，所以$\hat{\boldsymbol{\beta}} - \boldsymbol{\beta} = \sigma A H\mathbf{Z}$是$H\mathbf{Z}$的函数。另外$s^2$是$(I - H)\mathbf{Z}$的函数。同一定理指出$H\mathbf{Z}$和$(I - H)\mathbf{Z}$相互独立，因此它们的函数也相互独立。
4. 由第1部分，$U = \frac{\hat\beta_j - \beta_j}{\sigma\sqrt{c_{jj}}} \sim \mathcal{N}(0, 1)$。设$V = \frac{(n - p)s^2}{\sigma^2}$。则$T_j = \frac{U}{\sqrt{V/(n - p)}}$，其中$U$与$V$由第3部分相互独立，且由第2部分，$V \sim \chi^2(n - p)$。这就是@def:sdist-t所定义的$t$分布。
:::

::: lean thm:ols-normal-inference
:::

第4部分是正态样本中学生化均值的回归形式（@cor:sdist-t-normal-sample）。未知的$\sigma$被消去，代价是$t(n - p)$的尾部更重。

## 系数的区间与检验

设点$t_{k, \alpha/2}$满足$P(T > t_{k, \alpha/2}) = \frac\alpha2$，其中$T \sim t(k)$。第4部分给出$P\big(|T_j| \le t_{n-p, \alpha/2}\big) = 1 - \alpha$，解出$\beta_j$得到置信区间
$$ \hat\beta_j \pm t_{n-p, \alpha/2} \, \operatorname{se}_j , \qquad \operatorname{se}_j = s\sqrt{c_{jj}} , $$ {#eq:ols-coef-interval}
覆盖$\beta_j$的概率为$1 - \alpha$。

在其他回归变量给定的条件下，检验回归变量$j$是否有影响时，将$t_j = \frac{\hat\beta_j}{\operatorname{se}_j}$与$t_{n-p, \alpha/2}$比较。假设$\beta_j = 0$在水平$\alpha$下被拒绝，当且仅当0落在@eq:ols-coef-interval之外。回归程序会在每个系数旁输出$t_j$，以及$T \sim t(n - p)$下的p值$2P(T > |t_j|)$。第5章和第6章一般性地讨论区间和检验。

::: example ex:ols-spring-interval (弹簧是否过原点呈线性？)
对这根弹簧，$n - p = 3$，$t_{3, 0.025} = 3.182$。用@ex:ols-spring-se的标准误，斜率的95%区间为$0.9 \pm 3.182 \cdot 0.252 = [0.10, 1.70]$，截距的95%区间为$1.3 \pm 3.182 \cdot 0.835 = [-1.36, 3.96]$。截距的区间包含0，所以五次读数与胡克定律相符。斜率的区间较宽：五次读数太少了。
:::

## 平均响应与一个新的响应

在新的一行$\mathbf{x}_0$中，模型给出平均响应$\mu_0 = \mathbf{x}_0^{\mathsf T}\boldsymbol{\beta}$和一个新的观测值$Y_0 = \mu_0 + \varepsilon_0$。两者均由$\hat y_0 = \mathbf{x}_0^{\mathsf T}\hat{\boldsymbol{\beta}}$估计，但第二个需要更宽的区间。写出$q_0 = \mathbf{x}_0^{\mathsf T}(X^{\mathsf T}X)^{-1}\mathbf{x}_0$。

::: proposition prop:ols-mean-response (均值响应的区间)
在误差为正态的模型中，$\hat y_0 \sim \mathcal{N}(\mu_0, \sigma^2 q_0)$，且
$$ \frac{\hat y_0 - \mu_0}{s\sqrt{q_0}} \sim t(n - p) . $$
所以$\hat y_0 \pm t_{n-p, \alpha/2} \, s\sqrt{q_0}$以概率$1 - \alpha$覆盖$\mu_0$。
:::

::: proof
由@thm:sdist-mvn-affine，数$\hat y_0 = \mathbf{x}_0^{\mathsf T}\hat{\boldsymbol{\beta}}$是正态向量的线性函数，均值为$\mathbf{x}_0^{\mathsf T}\boldsymbol{\beta}$，方差为$\sigma^2\mathbf{x}_0^{\mathsf T}(X^{\mathsf T}X)^{-1}\mathbf{x}_0$。它与$s^2$独立，@thm:ols-normal-inference中第4部分的论证适用。
:::

::: lean prop:ols-mean-response
:::

::: proposition prop:ols-prediction-interval (新响应的区间)
设 $Y_0 = \mathbf{x}_0^{\mathsf T}\boldsymbol{\beta} + \varepsilon_0$，其中 $\varepsilon_0 \sim \mathcal{N}(0, \sigma^2)$与 $\boldsymbol{\varepsilon}$无关。则
$$ \frac{Y_0 - \hat y_0}{s\sqrt{1 + q_0}} \sim t(n - p) , $$
$\hat y_0 \pm t_{n-p, \alpha/2} \, s\sqrt{1 + q_0}$覆盖$Y_0$的概率为$1 - \alpha$。
:::

::: proof
差值$Y_0 - \hat y_0 = \varepsilon_0 - (\hat y_0 - \mu_0)$是两个均值为0的独立正态变量的和，因此服从正态分布，方差为$\sigma^2 + \sigma^2 q_0$。它与$s^2$相互独立，因为$\varepsilon_0$和$\hat{\boldsymbol{\beta}}$都相互独立。除以$\sigma\sqrt{1 + q_0}$，并如前所述进行论证。
:::

::: lean prop:ols-prediction-interval
:::

新响应的区间是预测区间。其中额外的1是新误差的方差。当$n$增大时，$q_0$趋于0，所以均值的区间收缩为一点，但预测区间的宽度至少为$\pm t_{n-p, \alpha/2} s$。对一条直线，由@prop:ols-simple-formulas，$q_0 = \frac1n + \frac{(x_0 - \bar x)^2}{S_{xx}}$：两个区间都在$\bar x$处最窄。

::: example ex:ols-anscombe-bands (安斯康姆第一组数据的带状区间)
安斯康姆的第一组数据有$n = 11$，$\bar x = 9$，$S_{xx} = 110$，直线$\hat y = 3.0001 + 0.5001x$，以及$s = 1.2366$。在$x_0 = 10$处，$\hat y_0 = 8.001$，$q_0 = \frac{1}{11} + \frac{1}{110} = 0.1$。取$t_{9, 0.025} = 2.262$，均值响应的95%区间为$8.001 \pm 2.262 \cdot 1.2366\sqrt{0.1} = 8.001 \pm 0.885$，预测区间为$8.001 \pm 2.262 \cdot 1.2366\sqrt{1.1} = 8.001 \pm 2.934$。斜率的标准误为$0.118$，区间为$[0.233, 0.767]$。
:::

@fig:ols-bands为每个$x_0$画出两个区间。内带关于直线，外带关于数据点。

::: figure fig:ols-bands {fig=p2-ols-bands width=0.8}
安斯康姆的第一组数据，附最小二乘直线、均值响应的95%带（内带）和新响应的95%带（外带）。两个带都在$\bar x = 9$处最窄。全部十一个点都落在外带内。
:::

::: pitfall pit:ols-extrapolation (区间无法防范错误的模型)
这些区间假设模型在$\mathbf{x}_0$处成立。在数据范围之外很远的地方，真实均值可能根本不是一条直线，任何公式都无法揭示这一点。$q_0$的公式会随着$x_0$远离$\bar x$而加宽带，但它只衡量$\hat{\boldsymbol{\beta}}$中的噪声，而不是模型的误差。
:::

::: pitfall pit:ols-normality (预测区间需要正态误差)
当$n$很大时，即使误差不是正态的，中心极限定理也使$\hat{\boldsymbol{\beta}}$接近正态，且区间@eq:ols-coef-interval仍接近准确。预测区间没有这种保护，因为它包含单个误差$\varepsilon_0$。误差偏斜时，它的两个尾部对每个$n$的概率都不对。
:::

::: check chk:ols-inference
1. 一个回归有$n = 25$和$p = 3$，得到$\hat\beta_2 = 1.8$和$\operatorname{se}_2 = 0.6$。求$t_2$以及自由度。
2. 为什么预测区间总是比均值响应的区间宽？
3. 在@thm:ols-normal-inference中，哪一部分需要$p < n$？
:::

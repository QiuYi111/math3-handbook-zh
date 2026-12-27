---
title: 自助法的思想
---

设$X_1, \dots, X_n$独立同分布于$F$，设$\hat\theta = s(X_1, \dots, X_n)$是一个统计量。它的抽样分布依赖于我们未知的$F$。它的标准误、偏倚以及$\hat\theta - \theta$的分位数都是$F$的泛函。自助法用各自的代入值来估计它们：把同一量当作数据来自$F_n$来计算（@fig:boot-two-worlds）。

::: figure fig:boot-two-worlds {fig=p2-boot-two-worlds width=0.68}
现实世界（上）与自助法世界（下）。在现实世界中，未知分布$F$产生样本和估计值$\hat\theta$。在自助法世界中，数据的经验分布$F_n$扮演$F$的角色。它产生自助样本和复制值$\hat\theta^*$，我们可以任意多地生成它们。
:::

## 自助样本与自助分布

从现在起，数据$x_1, \dots, x_n$固定不变。我们用$P^*$、$E^*$和$\operatorname{Var}^*$表示在给定数据时，从$F_n$中抽取一个值的概率、均值和方差。

::: definition def:boot-bootstrap-law (自助样本与自助分布)
**自助样本**是从$F_n$中独立同分布地抽取的样本$X_1^*, \dots, X_n^*$：每个$X_j^* = x_{J_j}$，其中$J_1, \dots, J_n$相互独立，且在$\{1, \dots, n\}$上均匀分布。值$\hat\theta^* = s(X_1^*, \dots, X_n^*)$是$\hat\theta$的一个自助复制值。它在$P^*$下的分布称为$\hat\theta$的**自助分布**。**自助法**用自助分布的某个性质来估计$\hat\theta$的抽样分布的同一性质。
:::

::: lean def:boot-bootstrap-law
:::

自助样本也称为重抽样样本。它由计数$M_i = \#\{j : J_j = i\}$决定，即$x_i$出现的次数。向量$(M_1, \dots, M_n)$服从多项分布，试验次数为$n$，概率为$\frac1n$。因此，计数为$m_1, \dots, m_n$的重抽样样本，其概率为
$$ \frac{n!}{m_1! \cdots m_n!} \cdot \frac{1}{n^n} . $$ {#eq:boot-multinomial}

::: theorem thm:boot-distinct-resamples (不同重抽样样本的数量)
若两个重抽样样本的计数$(m_1, \dots, m_n)$相同，则视为同一个。于是$n$个点共有$\binom{2n - 1}{n}$个不同的重抽样样本。
:::

::: proof
一个重抽样样本是整数向量$m_i \ge 0$，满足$m_1 + \dots + m_n = n$。把它写成一行$n$个星号和$n - 1$条竖线：$m_1$个星号，一条竖线，$m_2$个星号，一条竖线，依此类推。每个向量对应一行$2n - 1$个符号；每行有$n$个星号就对应一个向量。一行由它的$n$个星号在$2n - 1$个位置中的位置决定，所以共有$\binom{2n-1}{n}$行。
:::

::: lean thm:boot-distinct-resamples
:::

当$n = 3$时，有10个不同的重抽样样本；当$n = 10$时，有92378个；当$n = 20$时，约有$6.9 \cdot 10^{10}$个。最可能的重抽样样本是原数据，所有计数都为1，但它的概率也很小：$\frac{n!}{n^n}$，当$n = 10$时为$0.00036$。

::: example ex:boot-three-points (三个点的所有重采样)
取数据 1，2，6，其中$\bar x = 3$，$\hat\sigma^2 = \frac{4 + 1 + 9}{3} = \frac{14}{3}$。由@eq:boot-multinomial，重抽样样本 1，2，6 的概率为$\frac{3!}{27} = \frac{6}{27}$。计数按某种次序为 2，1，0 的重抽样样本，其概率为$\frac{3}{27}$；某个值出现三次的重抽样样本，其概率为$\frac{1}{27}$。@fig:boot-exact-n3给出这十个重抽样样本的均值。$\bar x^*$的自助分布均值为
$$ E^* \bar X^* = \tfrac{1}{27}\big( 1 + 2 + 6 \big) + \tfrac{3}{27}\big( \tfrac43 + \tfrac53 + \tfrac83 + \tfrac{10}{3} + \tfrac{13}{3} + \tfrac{14}{3} \big) + \tfrac{6}{27} \cdot 3 = 3 $$
方差为$\frac{14}{9} = \frac{\hat\sigma^2}{3}$。这不是偶然：$X_j^*$在$P^*$下独立同分布，均值为$\bar x$，方差为$\hat\sigma^2$，所以对每个数据集都有$E^* \bar X^* = \bar x$和$\operatorname{Var}^* \bar X^* = \frac{\hat\sigma^2}{n}$。
:::

::: figure fig:boot-exact-n3 {fig=p2-boot-exact-n3 width=0.68}
数据 1，2，6 的均值的精确自助分布。每根茎代表10个不同重抽样样本中的一个，按它的值标注，画在它的均值处，高度为$27 P^*$。
:::

因此，对均值而言，自助标准误为$\frac{\hat\sigma}{\sqrt n}$，即$\frac{\sigma}{\sqrt n}$的代入值（@prop:boot-plug-in-variance）。对中位数等统计量，没有现成公式，而且当$n$超过15左右时，重抽样样本太多，无法全部列出。

## 蒙特卡洛近似

我们用 P1（@def:monte-carlo-estimator）中的蒙特卡洛方法，从自助分布中抽样来近似它。计算机抽取$B$个独立的自助样本，并计算复制值$\hat\theta_1^*, \dots, \hat\theta_B^*$。它们的直方图近似自助分布，如@fig:boot-opening所示。本章的 Go 包用带种子的生成器抽取重抽样样本：

```go file=examples/P2/bootstrap/bootstrap.go region=resample
n := len(x)
xs := make([]float64, n)
for i := range xs {
    xs[i] = x[rng.IntN(n)]
}
return xs
```

函数`Replicates`调用它$B$次，并计算该统计量。结果包含两种误差。统计误差是自助分布与真实抽样分布之差，来自$F_n \ne F$，只能用更多数据来减小。蒙特卡洛误差是$B$个复制值与自助分布之差，来自$B < \infty$，增加计算量可将其减小。

::: proposition prop:boot-mc-error (两种误差)
固定$x \in \mathbb{R}$。设$G_n(x) = P^*(\hat\theta^* - \hat\theta \le x)$为$P(\hat\theta - \theta \le x)$的自助估计，$\hat G_B(x) = \frac1B \#\{b : \hat\theta_b^* - \hat\theta \le x\}$为它的蒙特卡洛估计。在给定数据的条件下，
$$ E\big(\hat G_B(x) \mid \text{data}\big) = G_n(x) , \qquad \operatorname{Var}\big(\hat G_B(x) \mid \text{data}\big) = \frac{G_n(x)(1 - G_n(x))}{B} \le \frac{1}{4B} . $$
对随机数据取方差和期望，得$\operatorname{Var} \hat G_B(x) = \operatorname{Var} G_n(x) + \frac1B E\big[G_n(x)(1 - G_n(x))\big]$。
:::

::: proof
给定数据时，指示变量$\mathbf{1}\{\hat\theta_b^* - \hat\theta \le x\}$是相互独立的伯努利变量，参数为$G_n(x)$。所以$B \hat G_B(x)$服从二项分布，试验次数为$B$，这给出条件均值和方差，且$p(1 - p) \le \frac14$。全方差公式（@thm:total-variance）给出
$$ \operatorname{Var} \hat G_B(x) = E\big[\operatorname{Var}(\hat G_B(x) \mid \text{data})\big] + \operatorname{Var}\big(E(\hat G_B(x) \mid \text{data})\big) , $$
即最后一个公式。
:::

::: lean prop:boot-mc-error
:::

第一项不依赖于$B$，第二项按$\frac1B$衰减。因此，一旦$B$相对$n$很大，再增加重抽样次数也无济于事：统计误差占主导。

::: pitfall pit:boot-no-new-data (重抽样不能产生新数据)
自助样本所含信息不超过原数据。$\hat\theta^*$的自助分布集中在$\hat\theta$附近，而不是$\theta$附近，所以复制值的均值并不是对$\theta$更好的估计。自助法估计的是误差$\hat\theta - \theta$的离散程度和形状，而不是$\theta$的值。
:::

::: check chk:boot-idea
1. 一个包含4个不同值的样本有多少个不同的重采样？重采样等于原始数据的概率是多少？
2. 一个10点重抽样样本的计数为$(2, 2, 1, 1, 1, 1, 1, 1, 0, 0)$。它的概率是多少？
3. 给定数据时，$B$必须多大，才能使$\hat G_B(x)$的蒙特卡洛标准差对每个$x$都不超过 0.005？
:::

---
title: 代入原则
---

大多数分布的参数可由其分布函数算出。$F$的均值是相对$F$的积分，中位数是$F$的分位数函数在 1/2 处的值，方差也是一个积分。若将$F$换成经验分布函数$F_n$，就得到该参数的估计值。本节把这一想法讲清楚，并说明由此得到的是熟悉的估计。

## 参数作为泛函

设$\mathcal{F}$是定义在$\mathbb{R}$上的一族分布函数，它包含所有经验分布函数。本章中，$F_n$是数据的经验分布函数（@def:desc-ecdf）。它是这样一个分布函数：它在每个数据点上放$\frac1n$的质量，在出现$k$次的数据点上放$\frac{k}{n}$的质量。

::: definition def:boot-functional (统计泛函)
一个**统计泛函**是映射 $T : \mathcal{F} \to \mathbb{R}$。当数据是来自 $F \in \mathcal{F}$的独立同分布样本时，数值 $\theta = T(F)$是$T$所描述的参数。
:::

::: lean def:boot-functional
:::

::: example ex:boot-functionals (四个泛函)
1. 平均值：$T(F) = \int x \, dF(x)$，遵循$\int |x| \, dF(x) < \infty$的法则。对于密度为$f$的分布，其平均值为$\int x f(x) \, dx$；对于在点$a_1, \dots, a_k$上具有质量$p_1, \dots, p_k$的分布，其平均值为$\sum_j a_j p_j$。
2. 方差：$T(F) = \int (x - \mu_F)^2 \, dF(x)$，其中$\mu_F$是$F$的平均值。
3. 中位数：$T(F) = F^{-1}(\frac12)$，即分位数函数在$\frac12$处的值（@def:quantile-function）。
4. 相关系数：设$\mathbb{R}^2$上的分布$F$有有限方差，则$T(F)$是两个坐标的相关系数。
:::

一个不依赖于$F$的参数无法从独立同分布数据中估计，因为数据不包含其他信息。因此，该定义涵盖了独立同分布模型中的所有参数。

## 插值估计

::: definition def:boot-plug-in (代入估计)
**代入原则**就是用$\hat\theta = T(F_n)$来估计$\theta = T(F)$，即把同一泛函作用于经验分布函数。数值$T(F_n)$就是$\theta$的代入估计。
:::

::: lean def:boot-plug-in
:::

对于均值，$T(F_n) = \sum_i x_i \cdot \frac1n = \bar x$。对于方差，$F_n$的均值是$\bar x$，所以
$$ T(F_n) = \frac1n \sum_{i=1}^n (x_i - \bar x)^2 = \hat\sigma_n^2 , $$
以 $n$ 为除数的方差为 @def:desc-sample-variance。对于中位数，$F_n^{-1}(\frac12)$ 是顺序为 $\frac12$ 的样本分位数，当 $n = 2m$ 或 $n = 2m - 1$ 时，其值为 $x_{(m)}$（@prop:desc-ecdf-quantile）。对于相关系数，配对的经验法则给出样本相关系数 $r$。

::: example ex:boot-sleep-plug-in (睡眠数据)
对睡眠数据，代入均值是$\bar x = 1.58$，代入方差是$\hat\sigma^2 = 1.3616$。样本方差是$s^2 = \frac{10}{9} \cdot 1.3616 = 1.5129$，故$s = 1.230$。代入中位数是$x_{(5)} = 1.3$，而通常的中位数$\frac12(x_{(5)} + x_{(6)})$也是 1.3，因为$x_{(5)} = x_{(6)} = 1.3$。
:::

偶数个样本的通常中位数是中间两数的均值，严格来说它不是代入估计。自助法不需要代入形式：它可以用任何统计量$\hat\theta = s(x_1, \dots, x_n)$。代入形式有助于看清它为何有效。

## 代入估计的偏差

插值估计常常有偏。最简单的情况是方差。

::: proposition prop:boot-plug-in-variance (代入方差)
设$X_1, \dots, X_n$独立同分布，方差为$\sigma^2$，$\hat\sigma_n^2 = T(F_n)$为代入方差。则
$$ E\, \hat\sigma_n^2 = \frac{n-1}{n} \sigma^2 , \qquad b(\sigma^2) = -\frac{\sigma^2}{n} . $$
$\bar X_n$的方差的代入估计$\frac{\sigma^2}{n}$是$\frac{\hat\sigma_n^2}{n}$。
:::

::: proof
由@def:desc-sample-variance、$\hat\sigma_n^2 = \frac{n-1}{n} S_n^2$和$E\, S_n^2 = \sigma^2$（第三章）。所以$E\, \hat\sigma_n^2 = \frac{n-1}{n} \sigma^2$成立，@def:pest-bias的偏倚为$\frac{n-1}{n}\sigma^2 - \sigma^2 = -\frac{\sigma^2}{n}$。$\bar X_n$的方差是泛函$F \mapsto \frac1n \operatorname{Var}_F(X)$，其代入值为$\frac1n \hat\sigma_n^2$。
:::

::: lean prop:boot-plug-in-variance
:::

偏倚的量级为$\frac1n$，$\hat\sigma_n^2$的标准误的量级为$\frac{1}{\sqrt n}$。因此，当$n$很大时，偏倚相比随机误差很小。这种模式在光滑泛函中很常见，第7节用它来消除偏倚。

## 代入原理为何有效

Glivenko-Cantelli 定理（@thm:desc-glivenko-cantelli）指出
$$ \sup_x |F_n(x) - F(x)| \to 0 \quad \text{almost surely.} $$
如果$T$是关于距离$\sup_x |G(x) - H(x)|$在$F$处连续的泛函，则$T(F_n) \to T(F)$几乎必然成立，且代入估计具有一致性（@def:pest-consistent）。当$F$在中位数附近连续且严格递增时，中位数就是这样一个泛函：此时$F_n^{-1}(\frac12) \to F^{-1}(\frac12)$。

::: pitfall pit:boot-plug-in-continuity (均值不是连续泛函。)
均值关于上确界距离不连续。将分布中质量为$\varepsilon$的部分移到点$\frac{1}{\varepsilon^2}$处：分布函数的变化最多为$\varepsilon$，但均值却改变约$\frac1\varepsilon$。由强大数定律，代入均值$\bar x$仍然具有一致性，但原因并非 Glivenko-Cantelli 定理。尾部少数很大的值可能使$\bar x$偏离很远，而$F_n$看不到这种风险。
:::

代入原理给出一个估计，但不说明它的准确度。准确度是$\hat\theta$（@def:sdist-sampling-distribution）的抽样分布的性质，而这一分布同样是$F$的函数。下一节把代入原理应用于它。

::: check chk:boot-plug-in
1. 求睡眠数据中$P(X > 1.5)$的代入估计。
2. 对于数据 1，2，6，求代入方差和样本方差。
3. $E X^2$的代入估计无偏吗？$(E X)^2$的代入估计无偏吗？
:::

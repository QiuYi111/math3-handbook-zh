---
title: 练习
---

::: exercise exr:boot-small-laws {level=1}
1. 对于@ex:boot-three-points中的数据 1，2，6，求重采样中最大值$X_{(3)}^*$和最小值$X_{(1)}^*$的自助分布。
2. 对于数据 3，7，求重采样样本的插值方差$\hat\sigma^{2*}$的自助分布，以及$\hat\sigma^2$的偏差的自助估计。
:::

::: exercise exr:boot-plug-in-data {level=1}
Mai 记录了 8 个早晨等公交车的时间（分钟）：3，5，5，6，8，9，12，16。

1. 求均值、方差和中位数的插值估计，以及样本方差$s^2$。
2. 求$P(X > 10)$的插值估计。
3. 求三阶中心矩$E(X - \mu)^3$的插值估计，以及偏度，即三阶中心矩除以$\sigma^3$。
:::

::: exercise exr:boot-percentile-given {level=1}
抽取睡眠数据的 20 个自助均值并排序。前十个为 0.97，0.98，1.09，1.17，1.20，1.34，1.37，1.44，1.50 和 1.73。后十个为 1.75，1.77，1.89，1.90，1.90，1.98，2.03，2.05，2.22 和 2.69。数据均值为 1.58。

1. 求90%分位数区间和90%基本区间，采用@alg:boot-percentile中的分位数约定。
2. 这 20 个值的标准差为 0.455。取$z_{0.05} = 1.645$，求 90% 正态区间。
3. 求 80% 分位数区间。为什么$B = 20$对 95% 区间来说太小？
:::

::: exercise exr:boot-count-resamples {level=2}
1. $n$个点的有序重采样有多少个？与@thm:boot-distinct-resamples为$n = 5$时的不同重采样数$\binom{2n-1}{n}$比较。
2. 利用@eq:boot-multinomial证明：在$n$个不同值的不同重采样中，数据本身（所有频数均为 1）的概率最大。
:::

::: exercise exr:boot-median-three {level=2}
仍取数据 1，2，6，中位数$\hat\theta = x_{(2)} = 2$。

1. 证明：重采样的中位数以概率$\frac{7}{27}$等于 1，以概率$\frac{7}{27}$等于 6，以概率$\frac{13}{27}$等于 2。
2. 求中位数的理想自助标准误和偏差的自助估计。
:::

::: exercise exr:boot-jackknife-linear {level=2}
设$g$为函数，且$\hat\theta = \frac1n \sum_{i=1}^n g(x_i)$。

1. 证明$\hat\theta$的 jackknife 偏差估计为 0。
2. 证明$v_J = \frac{S_g^2}{n}$，其中$S_g^2$是值$g(x_1), \dots, g(x_n)$的样本方差。
3. 利用第 2 部分，求$P(X > 10)$的插值估计量在@exr:boot-plug-in-data数据上的 jackknife 标准误。
:::

::: exercise exr:boot-jackknife-variance {level=2}
设$\hat\theta = \hat\sigma_n^2$，即@prop:boot-plug-in-variance的插值方差。

1. 证明$\sum_{j \ne i} (x_j - \bar x_{(i)})^2 = n\hat\sigma_n^2 - \frac{n}{n-1}(x_i - \bar x)^2$，其中$\bar x_{(i)}$是去掉$x_i$后的均值。由此推出$\hat\theta_{(i)} = \frac{n}{n-1}\hat\sigma_n^2 - \frac{n}{(n-1)^2}(x_i - \bar x)^2$。
2. 由此推出$\hat\theta_{(\cdot)} = \frac{n(n-2)}{(n-1)^2} \hat\sigma_n^2$，并且偏差校正估计$\hat\theta_J$恰好是$S_n^2$。
3. 在@chk:boot-jackknife的数据 1，2，6 上验证该结果。
:::

::: exercise exr:boot-percentile-monotone {level=2}
1. 睡眠数据均值的 95% 分位数区间是$[0.96, 2.42]$，来自@ex:boot-sleep-intervals。利用@prop:boot-percentile-invariance，由同样的重采样写出$e^{\mu}$的分位数区间。
2. 假设$\hat\theta = 0$，$q_{0.025}^* = -1$，$q_{0.975}^* = 3$。求$\theta$的基本区间，以及由重复值$e^{\hat\theta_b^*}$得到的$e^\theta$的基本区间。第二个区间是第一个区间在$u \mapsto e^u$下的像吗？
:::

::: exercise exr:boot-bias-correction {level=2}
1. 证明$\hat\sigma_n^2$的偏差的理想自助估计为$-\frac{\hat\sigma_n^2}{n}$。利用这一事实：在$P^*$下，重采样是独立同分布的，方差为$\hat\sigma_n^2$。
2. 证明校正偏倚的估计值$2\hat\theta - E^*\hat\theta^*$为$\hat\sigma_n^2 \big(1 + \frac1n\big)$，且它不是$S_n^2$。
3. 求修正估计量作为$\sigma^2$的估计量的偏倚，并与@exr:boot-jackknife-variance比较。
:::

::: exercise exr:boot-compute {level=2 compute=true}
使用包`examples/P2/bootstrap`通过模拟估计95%区间的覆盖概率。对于$R = 1000$个样本，以$B = 999$为参数调用`Percentile`和`BootstrapT`，并由百分位区间和估计值构造基本区间。用`rng.ExpFloat64`或`rng.Float64`从`math/rand/v2`中抽取样本。

1. 对于均值为1且方差为$n = 10$的指数分布样本，估计分位数区间、基本区间和bootstrap-t区间的覆盖概率。与@fig:boot-coverage比较。
2. 对于样本量$n = 11$的指数分布样本，其中位数的真实值为$\ln 2$。用统计量`Median`估计百分位区间和基本区间的覆盖概率。
:::

::: exercise exr:boot-max-general {level=3}
设$X_1, \dots, X_n$独立同分布于一个具有连续分布函数的分布，因此数据以概率1互不相同。

1. 证明对于所有这样的分布都有$P^*(X_{(n)}^* = X_{(n)}) \to 1 - e^{-1}$，如@thm:boot-max-fails所示。
2. 证明一次重采样的最大值等于$X_{(n)}$的概率为$1 - (1 - \frac1n)^n - (1 - \frac1n)^{n-1}$，并求它的极限。
:::

::: exercise exr:boot-jackknife-square {level=3}
设 $\hat\theta = \bar x^2$，为 $\mu^2$ 的一个估计值。

1. 证明$E\, \bar X_n^2 = \mu^2 + \frac{\sigma^2}{n}$，并由@thm:boot-jackknife-bias推得$\hat\theta_J$是无偏的。
2. 写出$\hat\theta_{(i)} = \big(\bar x + \frac{\bar x - x_i}{n-1}\big)^2$，并证明$\hat\theta_{(\cdot)} = \bar x^2 + \frac{S_n^2}{n(n-1)}$。
3. 由此推出$\hat\theta_J = \bar x^2 - \frac{S_n^2}{n}$，并直接验证其均值。
:::

::: exercise exr:boot-basic-coverage {level=3}
假设@thm:boot-mean-consistent中的条件成立，并设$q_p^*$为$\bar X_n^*$的自助分布的精确分位数，其中$B = \infty$。

1. 证明基本区间包含$\mu$当且仅当$q_{\alpha/2}^* - \bar X_n \le \bar X_n - \mu \le q_{1-\alpha/2}^* - \bar X_n$成立。
2. 利用该定理和中心极限定理证明：对$0 < p < 1$，$\sqrt n (q_p^* - \bar X_n) \to \sigma z_{1-p}$几乎必然成立。
3. 可得基本区间的覆盖概率趋于 $1 - \alpha$。同样的证明对百分位区间也成立吗？
:::

::: exercise exr:boot-mc-se {level=3}
根据数据，重复项$\hat\theta_1^*, \dots, \hat\theta_B^*$是独立同分布的，方差为$\sigma^2$，四阶中心矩为$\mu_4$。

1. 兰兰证明样本方差$V_B$在分布上满足$\sqrt B (V_B - \sigma^2) \to \mathcal{N}(0, \mu_4 - \sigma^4)$，当$B \to \infty$成立。利用样本方差关于分布均值的展开。
2. 用$h(v) = \sqrt v$应用 delta 方法，推出@eq:boot-se-mc，并证明对正态分布它给出$\frac{\sigma}{\sqrt{2B}}$。
3. 睡眠中位数的自助法具有 $\sigma = 0.229$ 和峰度 $\frac{\mu_4}{\sigma^4} = 20.9$。计算 $B = 200$ 的蒙特卡洛标准差，并与正态值进行比较。
:::

::: exercise exr:boot-efron-median {level=4 source=efron1979}
Efron 的自助法第一个例子是中位数［@efron1979，第3节］。设$n = 2m - 1$为奇数，数据$x_{(1)} < \dots < x_{(n)}$互不相同，$X_{(m)}^*$为一次重采样的中位数。

1. 证明对$l = 1, \dots, n$有$P^*(X_{(m)}^* > x_{(l)}) = P\big( \operatorname{Bin}(n, \frac ln) \le m - 1 \big)$。
2. 推出$P^*(X_{(m)}^* = x_{(l)})$的公式，并推出不进行重抽样时中位数的理想自助标准误。
3. 对于 Efron 的情形$n = 13$，计算$P^*(X_{(7)}^* = x_{(7)})$。
:::

::: exercise exr:boot-bickel-freedman {level=4 source=bickel1981}
Bickel 和 Freedman 证明，自助法对许多统计量都是渐近有效的，包括学生化均值，并给出了反例［@bickel1981］。为使证明简短，假设$E X_1^4 < \infty$和$\sigma^2 > 0$。

1. 设$S_n^{*2}$为一次重采样样本的方差。证明对几乎每个数据序列，$S_n^{*2} - \hat\sigma_n^2 \to 0$依$P^*$-概率趋于0。对给定数据使用切比雪夫不等式。
2. 把第一部分与@thm:boot-mean-consistent结合，在$P^*$下应用 Slutsky 引理，证明$\frac{\sqrt n (\bar X_n^* - \bar X_n)}{S_n^*}$的自助分布关于$x$一致地趋向于$\mathcal{N}(0, 1)$。
3. 由此得出：均值的 bootstrap-t 区间的渐近覆盖概率为$1 - \alpha$。
:::

::: exercise exr:boot-quenouille {level=4 source=quenouille1956}
Quenouille 的偏差校正把来自整个样本和更小样本的估计值结合起来［@quenouille1956］。@thm:boot-jackknife-bias消去了项$\frac ak$。现在假设对每个样本量$k$都有$E\, \hat\theta = \theta + \frac ak + \frac{b}{k^2} + \frac{c}{k^3}$。

1. 设$\hat\theta_{(\cdot\cdot)}$为统计量在$\binom n2$个去掉两个值的样本上的平均值。求权重$w_0, w_1, w_2$，使$w_0 \hat\theta + w_1 \hat\theta_{(\cdot)} + w_2 \hat\theta_{(\cdot\cdot)}$不含$a$和$b$中的项。
2. 证明权重为$\frac{n^2}{2}$、$-(n-1)^2$和$\frac{(n-2)^2}{2}$，并求出剩余的偏差。
:::

## 讨论

- 自助法的结果取决于随机种子。讨论：报告应写明哪些信息，读者才能信任自助标准误？
- 重抽样把样本当作总体。讨论一种样本量为1000却仍不能很好地代表其总体的情况，以及此时自助法告诉我们什么。
- 对光滑统计量，刀切法和自助法结论一致；对中位数，两者不一致。小组讨论：在还没看到结果时，两种方法给出不同答案，你会怎样选择？

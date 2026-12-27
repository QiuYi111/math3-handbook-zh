---
title: 练习
---

::: exercise exr:desc-apples {level=1}
兰从一棵树上摘了 8 个苹果并称重，单位为克：152，160，148，171，155，163，149，158。求均值、中位数、样本方差$s^2$、样本标准差$s$、按 S13 的规则求四分位数，以及四分位距。
:::

::: exercise exr:desc-sleep-box {level=1}
绘制睡眠数据@ex:desc-sleep-data的箱线图。给出五数概括、两个边界以及两条须线的端点。然后绘制@ex:desc-sleep-pairs中第一列的数据箱线图，并进行比较。
:::

::: exercise exr:desc-horse-ecdf {level=1}
对于@ex:desc-horse-kicks中的马蹄踢数据，求$F_{200}(0)$、$F_{200}(1.5)$和$F_{200}(3)$。求阶为$0.5$、$0.9$和$0.99$的样本分位数。
:::

::: exercise exr:desc-median-pairs {level=2}
本题给出@prop:desc-median-minimizes的另一种证明。

1. 证明对于$a \le b$，有$\lvert a - c \rvert + \lvert b - c \rvert \ge b - a$，当且仅当$a \le c \le b$时取等号。
2. 将$x_{(1)}$与$x_{(n)}$配对，将$x_{(2)}$与$x_{(n-1)}$配对，依此类推。利用第1部分对每一对求$\sum_i \lvert x_i - c \rvert$的最小值及其取得最小值的点集。
:::

::: exercise exr:desc-maximum {level=2}
设$X_1, \ldots, X_n$是速率为 1 的独立同分布等待时间，因此当$x \ge 0$时$F(x) = 1 - e^{-x}$。

1. 求$X_{(n)}$的分布函数，并求它在$n = 5$时的中位数。
2. 证明最小值$X_{(1)}$是速率为$n$的等待时间。
3. 证明对每个实数$x$，当$n \to \infty$时，$\mathbb{P}(X_{(n)} - \ln n \le x) \to \exp(-e^{-x})$。
:::

::: exercise exr:desc-ecdf-covariance {level=2}
设$X_1, \ldots, X_n$是来自$F$的独立同分布样本，且设$x \le y$。

1. 证明 $\operatorname{Cov}(F_n(x), F_n(y)) = \frac{F(x) (1 - F(y))}{n}$。
2. 当$F(x) = 0.2$且$F(y) = 0.8$时，求$F_n(x)$和$F_n(y)$的相关系数。
3. 用文字解释为什么$F_n$在两个相距很近的点处的误差强相关。
:::

::: exercise exr:desc-variance-of-s2 {level=2}
设$X_1, \ldots, X_n$是独立同分布样本，均值为$\mu$，方差为$\sigma^2$，四阶中心矩为$\mu_4 = \mathbb{E}[(X - \mu)^4] < \infty$。取$\mu = 0$，这不改变任何东西。

1. 写出$(n - 1) S_n^2 = \sum_i X_i^2 - n \overline{X}_n^2$，并证明$\mathbb{E}[(\sum_i X_i^2)^2] = n \mu_4 + n(n-1) \sigma^4$。
2. 用同样的方法求$\mathbb{E}[\overline{X}_n^4]$和$\mathbb{E}[\overline{X}_n^2 \sum_i X_i^2]$。
3. 由此推出$\operatorname{Var}(S_n^2) = \frac1n \bigl( \mu_4 - \frac{n-3}{n-1} \sigma^4 \bigr)$，并推出对于正态样本有$\operatorname{Var}(S_n^2) = \frac{2\sigma^4}{n - 1}$。
:::

::: exercise exr:desc-reaction-times {level=2}
汤姆测量了十次自己的反应时间，单位为毫秒：212，198，225，240，205，219，2000，231，208，222。有一次试验中，他的视线移开了。

1. 求均值、中位数，以及$\alpha = 0.1$和$\alpha = 0.2$处的截尾均值。
2. 求$s$和$1.4826 \cdot \operatorname{MAD}$。
3. 去掉数值 2000，求其余九个数值的同样的一些量。哪些量变化最小？
:::

::: exercise exr:desc-kde-moments {level=2}
设$\hat{f}_h$是数据$x_1, \ldots, x_n$用正态核得到的核估计。

1. 证明$\hat{f}_h$是$X^* + hZ$的密度，其中$X^*$是从数据中随机选出的一个值，$Z$服从标准正态分布，且$X^*$和$Z$相互独立。
2. 由此推出，密度为$\hat{f}_h$的分布均值为$\bar{x}$，方差为$\hat{\sigma}_n^2 + h^2$。
:::

::: exercise exr:desc-welford-run {level=2 compute=true}
本题使用程序包`examples/P2/describe`。

1. 绘制$10^5$个$10^9 + Z$的值，使用$Z$个标准正态分布并设定固定种子。使用`OnePass`计算方差，使用`TwoPass`计算方差，使用`Welford`计算方差。作为参考，将每个值减去$10^9$，并使用`TwoPass`。
2. 接近$10^{23}$的 float64 数之间相距$2^{24}$。用这一点解释`OnePass`的误差大小。
3. 在运行`OnePass`之前，先从每个值中减去第一个值$x_1$。解释为什么在精确算术中方差不变，并检验误差消失。
:::

::: exercise exr:desc-gc-continuous {level=3}
设$F$连续。

1. 证明点$t_j = F^{-1}(\frac{j}{k})$满足$F(t_j) = \frac{j}{k}$，并仅用$F_n(t_j)$写出@thm:desc-glivenko-cantelli的证明。
2. 设$F$在$q = F^{-1}(p)$处连续且严格递增，因此对每个$\delta > 0$有$F(q - \delta) < p < F(q + \delta)$。利用该定理证明，阶为$p$的样本分位数几乎必然收敛于$q$。
:::

::: exercise exr:desc-breakdown {level=3}
一个统计量的崩溃点是：改变$n$个值中最小比例的那一部分值，就能使该统计量任意偏离。求均值、中位数、截尾水平为$\alpha$的截尾均值、样本标准差、S13 的四分位距和 MAD 的崩溃点，表示为$n$的函数。哪些离散程度的度量可以通过改变大约一半的值变成 0？
:::

::: exercise exr:desc-glivenko-free {level=4 source=glivenko1933}
格利文科（Glivenko）于 1933 年证明了@thm:desc-glivenko-cantelli对连续$F$成立。本题沿着均匀分布情形的路线展开。设$G_n$是$n$个独立同分布的$(0, 1)$上均匀随机变量的经验分布函数。

1. 使用网格 $u_j = \frac{j}{k}$ 和 $G_n$ 的单调性来证明 $\sup_u \lvert G_n(u) - u \rvert \le \max_j \lvert G_n(u_j) - u_j \rvert + \frac1k$。
2. 推出$\sup_u \lvert G_n(u) - u \rvert \to 0$几乎必然成立。
3. 设$F$连续，且$U_i = F(X_i)$。证明$U_i$是独立同分布的均匀随机变量，并且在一个概率为 0 的事件之外，对每个$x$都有$F_n(x) = G_n(F(x))$，其中$G_n$现在属于$U_i$。由此得出$D_n \to 0$几乎必然成立。
:::

::: exercise exr:desc-cantelli-any {level=4 source=cantelli1933}
坎泰利（Cantelli）在同一年将该定理推广到任意$F$。以下是均匀情形的一条简短路线。设$U_1, U_2, \ldots$是$(0, 1)$上的独立同分布均匀随机变量，并设$X_i = F^{-1}(U_i)$，其分布函数为任意$F$。

1. 证明$X_1, X_2, \ldots$是来自$F$的独立同分布样本，并且$\{X_i \le x\} = \{U_i \le F(x)\}$。
2. 推出$F_n(x) = G_n(F(x))$，其中$G_n$是$U_i$的经验分布函数，且$D_n \le \sup_u \lvert G_n(u) - u \rvert$。
3. 由此得出，均匀分布的定理蕴含对任意$F$的定理。为什么这能证明来自$F$的任意独立同分布样本都有该定理，而不只是由均匀随机变量生成的样本？
:::

::: exercise exr:desc-dkw-consequences {level=4 source=massart1990}
使用@thm:desc-dkw，取马萨尔（Massart）常数。

1. 证明对每个$\varepsilon > 0$都有$\sum_n \mathbb{P}(D_n > \varepsilon) < \infty$，并由博雷尔-坎泰利第一引理@thm:borel-cantelli-first推出@thm:desc-glivenko-cantelli。
2. 证明 $\mathbb{E}[D_n] \le \sqrt{\frac{\pi}{2n}}$。
3. 证明对每个$t > 0$，有$\mathbb{P}(\sqrt{n} D_n > t) \le 2e^{-2t^2}$，所以$\sqrt{n} D_n$在概率上有界。
:::

## 谈谈它

- 有人说：“样本量很大时，平均数和中位数会一致，所以中位数没有用。”这句话什么时候成立，什么时候不成立？
- 箱线图标记的是超出界限的值，它为什么不标记超出平均数两个标准差的值呢？
- Glivenko-Cantelli 定理无需对 $F$ 作任何假设。对于只有 30 个数据值的科学家来说，这个定理不能告诉他们什么？
- 一个程序绘制了相同数据的10个区间直方图和50个区间的直方图，它们看起来不同。哪一个才是正确的？
- 当两个变量之间的相关系数为0.8时，是否应认为其中一个变量导致另一个变量？

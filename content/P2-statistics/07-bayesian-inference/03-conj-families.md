---
title: 共轭族
---

贝塔先验适用于二项数据，是因为似然$p^k(1-p)^{n-k}$与贝塔密度形式相同。本节为这一性质命名，并在其他模型中找到它。

::: definition def:conj-conjugate (共轭族)
设$\mathcal{P}$是模型$f(x \mid \theta)$中关于$\Theta$的一族先验。若对$\mathcal{P}$中每个先验和所有满足$m(x) > 0$的数据$x$，后验仍在$\mathcal{P}$中，则称该族对该模型是共轭的。这样的族中的成员称为**共轭先验**。
:::

::: lean def:conj-conjugate
:::

$\Theta$上所有分布的族对任何模型都是共轭的，所以这一定义只对参数较少的小族有用。这时，更新就是把旧参数和数据映射为新参数的映射。@thm:conj-beta-binomial说贝塔分布对二项数据是共轭的，映射为$(a, b) \mapsto (a + k, b + n - k)$。

## 速率的伽马先验

::: proposition prop:conj-gamma-poisson (泊松数据与指数数据的伽马先验)
设$\lambda \sim \operatorname{Gamma}(a, b)$具有形状$a$和速率$b$，且设$x_1, \dots, x_n$在给定$\lambda$的条件下相互独立，其和为$s = \sum_i x_i$。

1. 若$X_i \sim \operatorname{Poisson}(\lambda)$，则后验为$\operatorname{Gamma}(a + s, b + n)$。
2. 若$X_i \sim \operatorname{Exp}(\lambda)$，则后验为$\operatorname{Gamma}(a + n, b + s)$。
:::

::: proof
1. $\pi(\lambda \mid x) \propto \lambda^{a-1}e^{-b\lambda} \prod_i e^{-\lambda} \lambda^{x_i} \propto \lambda^{a+s-1}e^{-(b+n)\lambda}$，除了一个常数，这就是形状为$a + s$、速率为$b + n$的伽马密度。
2. $\pi(\lambda \mid x) \propto \lambda^{a-1}e^{-b\lambda} \prod_i \lambda e^{-\lambda x_i} = \lambda^{a+n-1}e^{-(b+s)\lambda}$.
:::

::: lean prop:conj-gamma-poisson
:::

对泊松数据，形状计数事件，速率计数暴露单位。后验均值为$\frac{a+s}{b+n} = w_n \bar x + (1 - w_n)\frac ab$，其中$w_n = \frac{n}{b+n}$，它又是先验均值和最大似然估计的加权平均。

::: example ex:conj-horse-kicks (马踢事件)
博特凯维奇统计了普鲁士军队200个军团年中因马踢导致的死亡情况：109个军团年没有死亡，65个有1人死亡，22个有2人死亡，3个有3人死亡，1个有4人死亡@bortkiewicz1898。也就是说，在$n = 200$个军团年中共有$s = 122$起死亡事件。采用先验$\operatorname{Gamma}(2, 2)$，其均值为每个军团年1人死亡，权重为2个军团年。后验分布为$\operatorname{Gamma}(124, 202)$，其均值为$0.614$，标准差为$\frac{\sqrt{124}}{202} = 0.055$。最大似然估计为$0.61$，先验使其改变了不到0.01（@fig:conj-gamma-poisson）。
:::

::: example ex:conj-bus (等候公交车)
兰兰记录了她车站10个公交车到站的间隔时间。这些间隔时间相加为$s = 85$分钟。她将这些间隔建模为相互独立的$\operatorname{Exp}(\lambda)$，其中$\lambda$表示每分钟到站的公交车数。她的先验是$\operatorname{Gamma}(2, 20)$，其均值为$0.1$，即每10分钟一辆公交车，权重为2个间隔，对应20分钟。@prop:conj-gamma-poisson的第2部分给出了后验分布$\operatorname{Gamma}(12, 105)$。其均值为$\frac{12}{105} = 0.114$辆/分钟，标准差为$\frac{\sqrt{12}}{105} = 0.033$。最大似然估计为$\frac{10}{85} = 0.118$。$\lambda$的95%等尾区间为$[0.059, 0.187]$，因此平均间隔时间$\frac1\lambda$以0.95的概率落在$[5.3, 16.9]$分钟内。
:::

此处两个参数的角色互换了。对于指数数据，形状参数统计观测次数，速率参数累加等待时间。在两种情况下，先验都像早期数据一样起作用：$b$个时间单位中有$a$个事件。

::: figure fig:conj-gamma-poisson {fig=p2-conj-gamma-poisson width=0.8}
每军团年因马踢死亡人数的速率$\lambda$。先验$\operatorname{Gamma}(2, 2)$（虚线，放大10倍以便看清）分布在$[0, 3]$上。后验$\operatorname{Gamma}(124, 202)$（实线）在0.614处形成狭窄的峰值，旁边是最大似然估计值0.61（垂直线）。
:::

## 方差已知的正态数据

::: theorem thm:conj-normal-normal (正态先验，正态数据)
设$\mu \sim \operatorname{N}(\mu_0, \tau_0^2)$，并设$X_1, \dots, X_n$在给定$\mu$的条件下相互独立，且服从$\operatorname{N}(\mu, \sigma^2)$，方差$\sigma^2$已知。给定数据（记为$\mu \sim \operatorname{N}(\mu_n, \tau_n^2)$），有
$$ \frac{1}{\tau_n^2} = \frac{1}{\tau_0^2} + \frac{n}{\sigma^2} , \qquad \mu_n = \tau_n^2 \Big( \frac{\mu_0}{\tau_0^2} + \frac{n \bar x}{\sigma^2} \Big) . $$
:::

::: proof
由于$\sum_i (x_i - \mu)^2 = \sum_i (x_i - \bar x)^2 + n(\bar x - \mu)^2$，似然与$\exp\big(-\frac{n(\mu - \bar x)^2}{2\sigma^2}\big)$成正比。因此
$$ \pi(\mu \mid x) \propto \exp\Big( -\frac{(\mu - \mu_0)^2}{2\tau_0^2} - \frac{n(\mu - \bar x)^2}{2\sigma^2} \Big) . $$
指数部分等于$-\frac12$乘以$\mu$的二次式，其二次项系数为$\frac{1}{\tau_0^2} + \frac{n}{\sigma^2} = \frac{1}{\tau_n^2}$，一次项系数为$-2\big(\frac{\mu_0}{\tau_0^2} + \frac{n\bar x}{\sigma^2}\big) = -\frac{2\mu_n}{\tau_n^2}$。配方后得到$-\frac{(\mu - \mu_n)^2}{2\tau_n^2}$加上一个常数。这是$\operatorname{N}(\mu_n, \tau_n^2)$密度的指数。
:::

::: lean thm:conj-normal-normal
:::

方差的倒数称为精度。该定理说明：精度相加。后验精度等于先验精度加上来自$\bar x$的精度$\frac{n}{\sigma^2}$。后验均值是$\mu_0$与$\bar x$以各自精度为权重的加权平均。

::: example ex:conj-rice (大米袋)
一台机器给大米装袋，每袋重量服从正态分布，标准差$\sigma = 4$克已知。Ana 对均值$\mu$的先验为$\operatorname{N}(1000, 3^2)$克。九袋大米的平均重量为$\bar x = 1004.2$克。两个精度分别为$\frac19 = 0.111$和$\frac{9}{16} = 0.5625$，精度之和为$0.674$。因此后验为$\tau_n^2 = 1.485$，其均值为$\tau_n = 1.22$克，标准差为$\mu_n = 0.165 \cdot 1000 + 0.835 \cdot 1004.2 = 1003.51$克（@fig:conj-normal-normal）。
:::

::: figure fig:conj-normal-normal {fig=p2-conj-normal-normal width=0.8}
Ana 的大米袋。先验$\operatorname{N}(1000, 9)$（虚线），来自九袋数据、关于$\mu$的似然，画成$\operatorname{N}(1004.2, \frac{16}{9})$密度（点线），以及后验$\operatorname{N}(1003.51, 1.485)$（实线）。后验比两者都窄，因为精度相加了。
:::

## 几个类别

对于分布在$m$个类别、概率为$p = (p_1, \dots, p_m)$的数据，计数$(n_1, \dots, n_m)$服从多项分布，似然为$\prod_j p_j^{n_j}$。单纯形$\{p_j \ge 0, \sum_j p_j = 1\}$上的狄利克雷分布$\operatorname{Dir}(a_1, \dots, a_m)$的密度与$\prod_j p_j^{a_j - 1}$成正比。与@thm:conj-beta-binomial相同的计算给出后验$\operatorname{Dir}(a_1 + n_1, \dots, a_m + n_m)$。当$m = 2$时，这就是贝塔-二项式这一对。

## 指数族

上面这些成对的分布都是同一个定理的实例。把模型写成自然形式的指数族（@def:pest-exponential-family），即$f(x \mid \eta) = h(x) \exp(\eta \cdot T(x) - A(\eta))$。

::: theorem thm:conj-expfam-conjugate (指数族的共轭先验)
对于$\nu \in \mathbb{R}^k$和$n_0 > 0$，若$c(\nu, n_0) = \int \exp(\eta \cdot \nu - n_0 A(\eta)) \, d\eta < \infty$，设
$$ \pi(\eta \mid \nu, n_0) = \frac{\exp(\eta \cdot \nu - n_0 A(\eta))}{c(\nu, n_0)} . $$
给定来自该模型的相互独立的数据$x_1, \dots, x_n$，后验为$\pi(\eta \mid \nu + \sum_i T(x_i), \, n_0 + n)$。因此这个分布族是共轭的。
:::

::: lean thm:conj-expfam-conjugate
:::

证明见@exr:conj-expfam。先验的作用相当于$n_0$个先前的观测，其充分统计量的总和为$\nu$。数据只通过$\sum_i T(x_i)$进入后验，而它是@prop:pest-expfam-sufficient的充分统计量。对于参数为$p$的伯努利模型，该定理给出的先验是贝塔分布（@exr:conj-expfam）。

::: pitfall pit:conj-parameter-change (一个密度依赖于参数)
参数改变时，先验密度也会改变。该定理为$\eta = \ln \frac{p}{1-p}$定义一个密度，而$p$对应的密度要多乘一个因子$\big|\frac{d\eta}{dp}\big| = \frac{1}{p(1-p)}$。在某个参数下平坦的先验，在另一个参数下不一定平坦（@exr:conj-flat-logit）。
:::

::: check chk:conj-families
1. 5小时内来了十五个电话，构成速率为每小时$\lambda$的泊松过程。找出由先验$\operatorname{Gamma}(3, 1)$得到的后验分布及其均值。
2. 在@thm:conj-normal-normal中，当$\tau_0 \to \infty$时，后验是什么？
:::

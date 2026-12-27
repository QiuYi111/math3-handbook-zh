---
title: 大样本
---

前几节的精确结果需要正态数据。样本大时，中心极限定理可以帮忙：只要方差有限，无论什么分布，$\frac{\sqrt n(\overline{X} - \mu)}{\sigma}$都接近$\mathcal{N}(0, 1)$。但$\sigma$未知，我们用$S$代替它。这时比值仍接近$\mathcal{N}(0, 1)$吗？**Slutsky定理**的回答是肯定的；delta方法把这一结论推广到$\overline{X}$的光滑函数。记$\xrightarrow{d}$为依分布收敛（@def:convergence-in-distribution），记$\xrightarrow{\mathbb{P}}$为依概率收敛（@def:convergence-in-probability）。

## Slutsky定理

::: theorem thm:sdist-slutsky (Slutsky定理)
设$X_n \xrightarrow{d} X$，$Y_n \xrightarrow{\mathbb{P}} c$，其中$c$是常数。则

1. $X_n + Y_n \xrightarrow{d} X + c$;
2. $Y_nX_n \xrightarrow{d} cX$;
3. 若$c \ne 0$，则$\frac{X_n}{Y_n} \xrightarrow{d} \frac Xc$。
:::

::: proof
设$F_n$和$F$分别是$X_n$和$X$的分布函数。分布函数最多只有可数个不连续点，所以每个区间内都有$F$的连续点。

第一部分。$X + c$的分布函数是$x \mapsto F(x - c)$。设$x - c$是$F$的连续点，再取$\varepsilon > 0$，使得$x - c \pm \varepsilon$也都是连续点。若$X_n + Y_n \le x$且$|Y_n - c| \le \varepsilon$，则$X_n \le x - c + \varepsilon$。所以
$$ \mathbb{P}(X_n + Y_n \le x) \le F_n(x - c + \varepsilon) + \mathbb{P}(|Y_n - c| > \varepsilon) . $$
类似地，$X_n \le x - c - \varepsilon$和$|Y_n - c| \le \varepsilon$推出$X_n + Y_n \le x$，所以
$$ \mathbb{P}(X_n + Y_n \le x) \ge F_n(x - c - \varepsilon) - \mathbb{P}(|Y_n - c| > \varepsilon) . $$
当$n \to \infty$时，在两端点处的概率$\mathbb{P}(|Y_n - c| > \varepsilon)$都趋于0；同时$F_n \to F$。量$\mathbb{P}(X_n + Y_n \le x)$的所有极限点都落在$[F(x - c - \varepsilon), F(x - c + \varepsilon)]$内。让$\varepsilon \to 0$取这些允许值，由$F$在$x - c$处的连续性，两端都趋于$F(x - c)$。

第二部分 首先我们证明 $X_n$ 在概率意义下有界。设 $\eta > 0$，并选取 $M > 0$，使其包含 $\pm M$ 个函数 $F$ 和 $F(-M) + 1 - F(M) < \eta$ 的连续点。则 $\mathbb{P}(|X_n| > M) \le F_n(-M) + 1 - F_n(M)$，它收敛于一个小于 $\eta$ 的数，因此对所有足够大的 $n$，都有 $2\eta$。现在写出 $Y_nX_n = cX_n + (Y_n - c)X_n$。对于 $\varepsilon > 0$，
$$ \mathbb{P}(|(Y_n - c)X_n| > \varepsilon) \le \mathbb{P}(|X_n| > M) + \mathbb{P}\Big(|Y_n - c| > \frac{\varepsilon}{M}\Big) < 3\eta $$
对充分大的$n$都有上述关系，所以$(Y_n - c)X_n \xrightarrow{\mathbb{P}} 0$。当$c > 0$时，由@prop:clt-affine得$cX_n \xrightarrow{d} cX$。当$c = 0$时这一点显然成立；当$c < 0$时，它可由$c > 0$的情形应用于$-X_n \xrightarrow{d} -X$得到。把第一部分中的$X_n$换成$cX_n$，常数0不变，就得到$Y_nX_n \xrightarrow{d} cX$。

第三部分：由于$y \mapsto \frac1y$在$c \ne 0$处连续，故有$\frac{1}{Y_n} \xrightarrow{\mathbb{P}} \frac1c$（@exr:sdist-slutsky-quotient）。将第二部分应用于$\frac{1}{Y_n}$和$X_n$。
:::

::: lean thm:sdist-slutsky
:::

该定理要求$Y_n$的极限是常数。若极限是随机变量，结论就不成立：设$Z$为标准正态随机变量，则$X_n = Z$和$Y_n = -Z$都依分布趋于$Z$，但$X_n + Y_n = 0$不依分布趋于$2Z$。叶夫根尼·斯卢茨基在1925年一篇关于随机序列极限的论文中发表了这一结果[@slutsky1925]。

## 任意分布的标准化均值

::: corollary cor:sdist-studentized-mean (学生化均值近似服从正态分布)
设$X_1, X_2, \ldots$独立同分布，均值为$\mu$，方差为$\sigma^2$，且$0 < \sigma^2 < \infty$。则
$$ \frac{\sqrt n(\overline{X}_n - \mu)}{S_n} \xrightarrow{d} \mathcal{N}(0, 1) . $$
:::

::: proof
由中心极限定理（@thm:clt），$Z_n = \frac{\sqrt n(\overline{X}_n - \mu)}{\sigma} \xrightarrow{d} Z$，其中$Z$为标准正态随机变量。接下来，把$S_n^2$中的平方展开：
$$ S_n^2 = \frac{n}{n - 1} \Big(\frac1n \sum_{i=1}^n X_i^2 - \overline{X}_n^2\Big) . $$
变量$X_i^2$独立同分布，均值为有限数$\sigma^2 + \mu^2$。由强大数定律（@thm:strong-law），$\frac1n\sum_i X_i^2 \to \sigma^2 + \mu^2$和$\overline{X}_n \to \mu$几乎必然成立。因此$S_n^2 \to \sigma^2$几乎必然成立，进而依概率成立（@prop:as-implies-probability）。由于$|\sqrt u - 1| \le |u - 1|$对$u \ge 0$成立，所以$\frac{S_n}{\sigma} \xrightarrow{\mathbb{P}} 1$也成立。@thm:sdist-slutsky的第3部分给出$\frac{Z_n}{S_n/\sigma} \xrightarrow{d} Z$，而这个比值就是标准化均值。
:::

::: lean cor:sdist-studentized-mean
:::

推论解释了为什么$t$区间和$t$检验对正态分布之外的许多分布都有效。当$n$很大时，$t(n - 1)$和$\mathcal{N}(0, 1)$的分位点很接近（@cor:sdist-t-limit），而且两者都能很好地刻画标准化均值。推论没有说明收敛速度。@fig:sdist-slutsky表明，对于偏态数据，收敛速度可能很慢。

::: figure fig:sdist-slutsky {fig=p2-sdist-slutsky width=1}
指数分布样本的标准化均值$\frac{\sqrt n(\overline{X} - \mu)}{S}$的分布函数，样本量为$n = 5, 20, 80$，每个样本量都基于40000个模拟样本；标准正态分布$\Phi$用虚线表示。该分布向左偏斜，因为样本均值小时，$S$也往往较小。与$\Phi$的最大距离分别为0.16、0.07和0.03。
:::

对于指数分布，在$n = 20$时，$\mathbb{P}(T \le -1.96)$约为0.09，而正态分布为0.025。左尾过重，原因如@fig:sdist-opening所示：$\overline{X}$和$S$一同变化，所以小的$\overline{X}$被小的$S$除。误差以$\frac{1}{\sqrt n}$的速度减小。

## delta 方法

通常，我们关心的是均值的函数。泊松过程的速率是$\frac1\mu$，其中$\mu$是平均等待时间；对于正值数据，常用对数变换。**delta方法**通过一阶泰勒展开，给出$g(\overline{X})$的近似分布。

::: proposition prop:sdist-delta-method (delta 方法)
设 $\sqrt n(Y_n - \theta) \xrightarrow{d} \mathcal{N}(0, \tau^2)$，且设 $g$在 $\theta$可导。则
$$ \sqrt n\big(g(Y_n) - g(\theta)\big) \xrightarrow{d} \mathcal{N}\big(0, g'(\theta)^2\tau^2\big) . $$
当$g'(\theta) = 0$时，极限为点 0。
:::

::: proof
定义$r(y) = \frac{g(y) - g(\theta)}{y - \theta} - g'(\theta)$，其中$y \ne \theta$且$r(\theta) = 0$。由于$g$在$\theta$处可导，$r$在$\theta$处连续，且对每个$y$
$$ g(y) - g(\theta) = \big(g'(\theta) + r(y)\big)(y - \theta) . $$
首先，$Y_n \xrightarrow{\mathbb{P}} \theta$。事实上，把@thm:sdist-slutsky证明第2部分的界用于$\sqrt n(Y_n - \theta)$，可得一个$M$，使得对所有充分大的$n$，有$\mathbb{P}(\sqrt n|Y_n - \theta| > M) < 2\eta$；并且一旦$\sqrt n\,\varepsilon \ge M$，就有$\mathbb{P}(|Y_n - \theta| > \varepsilon) \le \mathbb{P}(\sqrt n|Y_n - \theta| > M)$。其次，$r(Y_n) \xrightarrow{\mathbb{P}} 0$：对$\varepsilon > 0$，选取$\delta > 0$，使当$|y - \theta| < \delta$时，$|r(y)| < \varepsilon$成立；于是有$\mathbb{P}(|r(Y_n)| \ge \varepsilon) \le \mathbb{P}(|Y_n - \theta| \ge \delta) \to 0$。现在
$$ \sqrt n\big(g(Y_n) - g(\theta)\big) = \big(g'(\theta) + r(Y_n)\big) \cdot \sqrt n(Y_n - \theta) , $$
再利用@thm:sdist-slutsky的第2部分，其中的因子为$g'(\theta) + r(Y_n) \xrightarrow{\mathbb{P}} g'(\theta)$，便得到极限$g'(\theta)W$，其中$W \sim \mathcal{N}(0, \tau^2)$。由@thm:normal-affine，得$g'(\theta)W \sim \mathcal{N}(0, g'(\theta)^2\tau^2)$。
:::

::: lean prop:sdist-delta-method
:::

在$\theta$附近，$g$的图像接近它的切线；集中在$\theta$附近的窄分布只能看到图像的这一部分。切线是线性映射，它把正态分布变为正态分布，标准差乘以$|g'(\theta)|$。

::: example ex:sdist-rate (估计速率)
兰兰记录公交站相邻两班车的间隔时间。她把这些时间建模为独立同分布的指数随机变量，速率为$\lambda$，因此$\mu = \frac1\lambda$且$\sigma^2 = \frac{1}{\lambda^2}$。她给出的速率估计是$\frac{1}{\overline{X}}$。由中心极限定理$\sqrt n(\overline{X} - \mu) \xrightarrow{d} \mathcal{N}(0, \sigma^2)$，并结合$g(y) = \frac1y$，得$g'(\mu) = -\frac{1}{\mu^2} = -\lambda^2$。delta方法给出
$$ \sqrt n\Big(\frac{1}{\overline{X}} - \lambda\Big) \xrightarrow{d} \mathcal{N}\Big(0, \lambda^4 \cdot \frac{1}{\lambda^2}\Big) = \mathcal{N}(0, \lambda^2) . $$
当等待时间个数为$n = 50$、均值为4分钟时，估计为每分钟0.25支部，近似标准误为$\frac{0.25}{\sqrt{50}} \approx 0.035$。
:::

## 样本分位数

同样的想法给出大样本时样本分位数的分布。设$F$为分布的分布函数，$\xi_p = F^{-1}(p)$为它的$p$阶分位数（@def:quantile-function）。样本分位数$\hat\xi_p$是顺序统计量$X_{(\lceil np \rceil)}$（@def:desc-order-statistics）。

::: proposition prop:sdist-quantile-asymptotic (样本分位数近似服从正态分布) {lean="none: Mathlib has no limit law of the sample quantile; needs the central limit theorem for binomial laws whose parameter changes with n"}
设$X_1, X_2, \ldots$独立同分布，分布函数为$F$，且设$0 < p < 1$。又设$F$的密度函数$f$在$\xi_p$处连续且为正。则
$$ \sqrt n(\hat\xi_p - \xi_p) \xrightarrow{d} \mathcal{N}\Big(0, \frac{p(1 - p)}{f(\xi_p)^2}\Big) . $$
:::

我们不证明该命题 [@vandervaart1998, 推论21.5]。

对于正态样本的中位数，$f(\mu) = \frac{1}{\sigma\sqrt{2\pi}}$，其极限的方差为$\frac{\pi}{2}\sigma^2$，而均值的极限方差为$\sigma^2$：要达到相同精度，中位数约需1.57倍的观测数。对于重尾数据，情况可能反过来（@exr:sdist-median）。

::: check chk:sdist-large-samples
1. 设$X_n \xrightarrow{d} \mathcal{N}(0, 1)$，$Y_n \xrightarrow{\mathbb{P}} 3$。求$X_n + Y_n$和$Y_nX_n$的极限分布。
2. 对于均值为$\mu$的泊松分布，使用delta方法求$\sqrt n(\sqrt{\overline{X}} - \sqrt\mu)$的极限分布。方差有什么特殊之处？
3. 明的数据来自$[0, 1]$上的均匀分布。给出样本中位数的渐近方差，并与单个观测值的方差$\frac{1}{12}$比较；后者也是缩放后样本均值的渐近方差。
:::

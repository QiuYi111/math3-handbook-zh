---
title: 练习
---

::: exercise exr:conj-beta-data {level=1}
兰兰跟踪了25名服用一种新药的患者，其中7人报告头痛。她对比率$p$的先验是$\operatorname{Beta}(1, 4)$。求后验分布、它的均值和众数，并与最大似然估计比较。
:::

::: exercise exr:conj-weights {level=1}
先验$\operatorname{Beta}(6, 4)$与40次试验中的30次成功相遇。把后验均值写成先验均值与$\frac kn$的加权平均。多少次试验能使数据的权重达到 0.95？
:::

::: exercise exr:conj-gamma-rate {level=1}
汤姆统计了五小时内到达的邮件数：3、5、2、4 和 6。他把这些计数建模为每小时速率$\lambda$的泊松分布，并采用先验$\operatorname{Gamma}(4, 1)$。求后验分布、它的均值和标准差。
:::

::: exercise exr:conj-bus-more {level=1}
兰兰在@ex:conj-bus中再有5个间隔，总和为30分钟。更新她的后验$\operatorname{Gamma}(12, 105)$，并给出$\lambda$的新后验均值和标准差。检验结果是否与用到全部15个间隔、从先验$\operatorname{Gamma}(2, 20)$一次更新的结果相同。
:::

::: exercise exr:conj-normal-posterior {level=2}
萨拉用一台标准差为 2 mg 的正态误差天平称量一个样品。她对真实重量的先验是$\operatorname{N}(20, 1)$mg。四次读数的均值为 22.5 mg。

1. 求后验分布及95%可信区间。
2. 无论读数如何，读数要有多少次，后验标准差才至多为 0.2 mg？
:::

::: exercise exr:conj-equal-tailed {level=2}
1. 设$p \sim \operatorname{Beta}(a, b)$。证明$\frac{b\,p}{a(1 - p)}$服从分布$F(2a, 2b)$。（将$p = \frac{U}{U + V}$写成相互独立的$U \sim \operatorname{Gamma}(a, 1)$与$V \sim \operatorname{Gamma}(b, 1)$。）
2. 健二在10次试验中看到4次成功，采用均匀先验。利用第1部分以及点$F_{10, 14, 0.025} = 3.147$和$F_{14, 10, 0.025} = 3.550$，求95%等尾区间。
:::

::: exercise exr:conj-predictive-prob {level=2}
在@pit:conj-succession-zero中，30名患者没有出现副作用，后验分布为$\operatorname{Beta}(1, 31)$。求接下来10名患者也都无副作用的预测概率。将其与来自$\hat p = 0$的代入式答案比较。
:::

::: exercise exr:conj-odds {level=2}
$p$的后验分布是$\operatorname{Beta}(a, b)$，其中$b > 1$。

1. 证明 $E\big(\frac{p}{1-p} \bigm| x\big) = \frac{a}{b - 1}$。
2. 对于明的$\operatorname{Beta}(16, 8)$，将这个赔率的后验均值与把后验均值代入赔率后所得的值$\frac{E(p \mid x)}{1 - E(p \mid x)}$比较。
3. 由@ex:conj-odds的区间，求对数赔率$\ln\frac{p}{1-p}$的95%等尾区间。
:::

::: exercise exr:conj-median {level=2}
证明@prop:conj-posterior-median。（对于$a < c$，在$\theta \le a$、$a < \theta < c$和$\theta \ge c$三部分上比较$|\theta - c| - |\theta - a|$与$c - a$。）
:::

::: exercise exr:conj-jeffreys-poisson {level=2}
对于泊松模型，$I(\lambda) = \frac1\lambda$。求杰弗里斯先验，以及观测到计数$x_1, \dots, x_n$、总和为$s$之后的后验分布。证明对每一个$s$，该后验分布都是正常的，这与@pit:conj-improper-posterior的后验分布不同。
:::

::: exercise exr:conj-bus-predictive {level=2}
等待时间设为$\operatorname{Exp}(\lambda)$，$\lambda$的后验为$\operatorname{Gamma}(a, b)$，如@ex:conj-bus所示。

1. 证明下一个等待时间的预测密度为$\frac{a b^a}{(b + t)^{a+1}}$，其中$t > 0$。
2. 证明当$a > 1$时，它的均值为$\frac{b}{a - 1}$。
3. 对于兰兰的后验分布$\operatorname{Gamma}(12, 105)$，将这个均值与$\frac{1}{E(\lambda \mid x)}$比较，也与样本均值间隔$8.5$分钟比较。
:::

::: exercise exr:conj-expfam {level=3}
1. 证明 @thm:conj-expfam-conjugate。
2. 对于满足$\eta = \ln\frac{p}{1-p}$和$A(\eta) = \ln(1 + e^\eta)$的伯努利模型，在先验$\pi(\eta \mid \nu, n_0)$中把变量从$\eta$换到$p$，并证明$p \sim \operatorname{Beta}(\nu, n_0 - \nu)$。对哪些$(\nu, n_0)$它是正常的？
:::

::: exercise exr:conj-normal-gamma-proof {level=3}
证明@thm:conj-normal-gamma的第1部分。（使用$\kappa_0(\mu - \mu_0)^2 + n(\mu - \bar x)^2 = \kappa_n(\mu - \mu_n)^2 + \frac{\kappa_0 n}{\kappa_n}(\bar x - \mu_0)^2$。）
:::

::: exercise exr:conj-concentration {level=3}
对泊松($\lambda_0$)数据和$\operatorname{Gamma}(a, b)$先验，陈述并证明@prop:conj-concentration的类似结论。
:::

::: exercise exr:conj-flat-logit {level=3}
1. 设 $p \sim \operatorname{Unif}(0, 1)$。证明 $\eta = \ln\frac{p}{1-p}$在区间 $\mathbb{R}$上的密度为 $\frac{e^\eta}{(1 + e^\eta)^2}$。此先验分布是平坦的吗？
2. 设 $p \sim \operatorname{Beta}(\frac12, \frac12)$。求 $\eta$的密度，并用 $I(\eta) = \frac{e^\eta}{(1 + e^\eta)^2}$验证 @prop:conj-jeffreys-invariant。
:::

::: exercise exr:conj-unbiased-bayes {level=3}
设$\delta(X) = E(\theta \mid X)$，且$E\theta^2 < \infty$，并假设$\delta$无偏：$E(\delta(X) \mid \theta) = \theta$。用两种方法计算$E(\delta(X)\theta)$：分别给定$X$和给定$\theta$应用塔式法则，并证明贝叶斯风险$E(\delta(X) - \theta)^2$为 0。
:::

::: exercise exr:conj-bayes-essay {level=4 source=bayes1763}
在贝叶斯的文章中，一个球$W$被投掷到水平桌面上，其沿一边的位置$p$在$[0, 1]$上服从均匀分布。然后又投掷第二个球$n$次，每次投掷落在$W$左侧的概率为$p$，且相互独立。

1. 设$K$为落在左侧的投掷次数。证明$P(K = k) = \frac{1}{n+1}$，其中$k = 0, \dots, n$。
2. 已知$K = k$，证明位置$p$服从分布$\operatorname{Beta}(k + 1, n - k + 1)$。
3. 贝叶斯从相反方向论证：如果在任何投掷之前，每个$k$都等可能，那么均匀先验就是正确的。证明：对每个$n$和$k$都满足$P(K = k) = \frac{1}{n+1}$的先验，其所有矩都与均匀分布的矩相等，并由此得出它是均匀分布。
:::

::: exercise exr:conj-jeffreys-essay {level=4 source=jeffreys1946}
杰弗里斯把这一规则推广到多个参数，使用$\pi(\theta) \propto \sqrt{\det I(\theta)}$。

1. 对于$\operatorname{N}(\mu, \sigma^2)$，两个参数都未知，证明$\det I(\mu, \sigma) = \frac{2}{\sigma^4}$，因此该规则给出$\pi(\mu, \sigma) \propto \frac{1}{\sigma^2}$。
2. 证明这个先验给出$\frac{\mu - \bar x}{\sqrt{q}/n} \sim t(n)$，其中$q = \sum_i(x_i - \bar x)^2$。将该区间与先验$\frac1\sigma$在@cor:conj-flat-t中给出的$t$区间比较。
:::

::: exercise exr:conj-lindley {level=4 source=lindley1957}
在@ex:conj-lindley的设定下，设$k = \frac n2 + \frac z2 \sqrt n$，其中$z$为固定值。

1. 利用二项分布概率$\binom nk 2^{-n}$的正态近似，证明$B_{01} \approx \sqrt{\frac{2n}{\pi}} e^{-z^2/2}$。
2. 对于$z = 1.96$，求使$B_{01} \approx 1$成立的$n$。解释为什么固定 p 值在更小的样本中意味着更强的证据。
:::

::: exercise exr:conj-compute-hpd {level=3 compute=true}
（计算）

1. 设$\pi$为连续密度，设$C = \{\theta : \pi(\theta) \ge c\}$的概率为$1 - \alpha$。证明每个满足$P(\theta \in D) \ge 1 - \alpha$的集合$D$的长度至少为$C$的长度。（比较$\pi$在$C \setminus D$上和$D \setminus C$上的值。）
2. 编写@alg:conj-hpd。求$\operatorname{Beta}(3, 11)$和$\operatorname{Gamma}(124, 202)$的 90% 与 95% HPD 区间，并与等尾区间比较。检验两端点的密度是否相等。
:::

## 谈谈它

- 两位先验不同的医生看到同一项试验。他们的后验何时应当一致？不一致时应当报告什么？
- 可信区间和置信区间在睡眠数据中给出相同的数值。论文在使用时是否重要？
- 监管机构是否应接受使用有信息先验的药物试验？

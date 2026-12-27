---
title: 答案与解法
---

## 自我检测

::: answer chk:conj-posterior
1. 它不含$p$，所以它在分子与$m(x)$之间约掉。
2. $\frac{0.01 \cdot 0.9}{0.01 \cdot 0.9 + 0.99 \cdot 0.05} = \frac{0.009}{0.0585} = 0.154$.
:::

::: answer chk:conj-beta-binomial
1. $\operatorname{Beta}(11, 5)$，其均值为$\frac{11}{16} = 0.6875$，$w_{10} = \frac{10}{20} = 0.5$。
2. 似然$p^k(1-p)^{n-k}$只依赖于计数。
:::

::: answer chk:conj-families
1. $\operatorname{Gamma}(3 + 15, 1 + 5) = \operatorname{Gamma}(18, 6)$，均值为每小时 3 次呼叫。
2. $\operatorname{N}(\bar x, \frac{\sigma^2}{n})$: 先验精度趋于 0。
:::

::: answer chk:conj-summaries
1. 长度$w(u)$关于$u = \frac\alpha2$对称，且只有一个极小值，因此极小值出现在$\frac\alpha2$。
2. 并非总是如此。如果水平线$c$同时截取两个峰值，该集合是两个区间的并集。
:::

::: answer chk:conj-decision
1. 后验方差。
2. 后验均值 $\frac{124}{202} = 0.614$。
:::

::: answer chk:conj-predictive
1. $\frac{\mathrm{B}(26, 8)}{\mathrm{B}(16, 8)} = \prod_{i=0}^{9} \frac{16 + i}{24 + i} = 0.035$，比$0.7^{10} = 0.028$略大。
2. 新观测值本身带有噪声$\sigma^2$，而$\mu$是不确定的，这使方差额外增加$\tau_n^2$。
:::

::: answer chk:conj-priors
1. 它是不当的，因为$\int_{\mathbb{R}} 1 \, d\mu = \infty$。但当$n \ge 1$时，它的后验$\operatorname{N}(\bar x, \frac{\sigma^2}{n})$是正当的。
2. $\pi_J(\lambda) \propto \frac1\lambda$.
:::

::: answer chk:conj-normal-gamma
1. $\mu_n \to \bar x$且$\kappa_n \to n$：先验均值失去权重。
2. 给定$\tau$时，$\mu$服从正态分布，但$\tau$不确定。正态分布与伽马先验的混合分布具有更重的尾部。
:::

::: answer chk:conj-large-samples
1. $v_n$的界是代数推导。极限$m_n \to p_0$需要强大数律。
2. 对每个 $k$，都有$\int_0^1 \binom nk p^k(1-p)^{n-k}\,dp = \binom nk \mathrm{B}(k + 1, n - k + 1) = \frac{1}{n+1}$，这由 @prop:cl-beta-function 得到。
:::

## 练习题

::: solution exr:conj-beta-data
后验分布是$\operatorname{Beta}(1 + 7, 4 + 18) = \operatorname{Beta}(8, 22)$。其均值为$\frac{8}{30} = 0.267$，众数为$\frac{7}{28} = 0.25$。最大似然估计是$\frac{7}{25} = 0.28$。均值为 0.2 的先验分布把这两个统计量都向下拉。
:::

::: solution exr:conj-weights
后验分布是$\operatorname{Beta}(36, 14)$，其均值为$\frac{36}{50} = 0.72 = 0.8 \cdot 0.75 + 0.2 \cdot 0.6$。数据的权重是$\frac{n}{n + 10}$，当$n = 190$时它等于 0.95。
:::

::: solution exr:conj-gamma-rate
这里$s = 20$且$n = 5$，所以后验分布是$\operatorname{Gamma}(24, 6)$，均值为每小时 4 封邮件，标准差为$\frac{\sqrt{24}}{6} = 0.82$。
:::

::: solution exr:conj-bus-more
由@prop:conj-gamma-poisson的第 2 部分，新的后验分布为$\operatorname{Gamma}(12 + 5, 105 + 30) = \operatorname{Gamma}(17, 135)$。其均值为每分钟$\frac{17}{135} = 0.126$辆公交车，标准差为$\frac{\sqrt{17}}{135} = 0.031$。若改用全部 15 个间隔的先验，总和为$85 + 30 = 115$，后验分布是$\operatorname{Gamma}(2 + 15, 20 + 115) = \operatorname{Gamma}(17, 135)$，是同一个分布。
:::

::: solution exr:conj-normal-posterior
1. 先验精度是 1，数据精度是$\frac{4}{4} = 1$。所以$\tau_n^2 = 0.5$，且均值为$\mu_n = \frac{20 + 22.5}{2} = 21.25$毫克。95% 区间是$21.25 \pm 1.96 \sqrt{0.5} = [19.86, 22.64]$毫克。
2. 后验方差$\frac{1}{1 + n/4}$与观测值无关。当$1 + \frac n4 \ge 25$时，它至多为$0.04$，因此对$n \ge 96$成立。
:::

::: solution exr:conj-equal-tailed
1. 由$p = \frac{U}{U+V}$，得$\frac{p}{1-p} = \frac UV$。由于$2U \sim \chi^2(2a)$且$2V \sim \chi^2(2b)$，$\frac{bp}{a(1-p)} = \frac{2U/(2a)}{2V/(2b)}$服从$F(2a, 2b)$。
2. 后验分布是$\operatorname{Beta}(5, 7)$，且$X = \frac{7p}{5(1-p)} \sim F(10, 14)$。其 0.025 分位数是$\frac{1}{F_{14, 10, 0.025}} = 0.2817$，0.975 分位数是$3.147$。由于$p = \frac{5X}{7 + 5X}$是$X$的增函数，该区间为$[0.168, 0.692]$。
:::

::: solution exr:conj-predictive-prob
由@prop:conj-beta-binomial-predictive，取$m = 10$和$j = 0$，概率为$\frac{\mathrm{B}(1, 41)}{\mathrm{B}(1, 31)} = \frac{1/41}{1/31} = \frac{31}{41} = 0.756$。代入估计值得到的答案是 1，它忽略了$p$的不确定性。
:::

::: solution exr:conj-odds
1. $E\big(\frac{p}{1-p}\big) = \frac{1}{\mathrm{B}(a, b)} \int_0^1 p^{a}(1-p)^{b-2} \, dp = \frac{\mathrm{B}(a + 1, b - 1)}{\mathrm{B}(a, b)} = \frac{a}{b-1}$，这里用到了$\mathrm{B}(a, b) = \frac{\Gamma(a)\Gamma(b)}{\Gamma(a+b)}$和$\Gamma(z + 1) = z\Gamma(z)$。由于$b - 1 > 0$，该积分是有限的。
2. $\frac{16}{7} = 2.29$，而对照值是$\frac{0.667}{0.333} = 2.00$。凸函数的后验均值大于后验均值的函数值。
3. 对数是增函数，所以区间是$[\ln 0.890, \ln 5.11] = [-0.117, 1.630]$。
:::

::: solution exr:conj-median
设$a < c$，$g(\theta) = |\theta - c| - |\theta - a|$。则当$\theta \le a$时$g = c - a$，当$a < \theta < c$时$g \ge -(c - a)$，当$\theta \ge c$时$g = -(c - a)$。所以$g(\theta) \ge (c - a)\big(\mathbb{1}\{\theta \le a\} - \mathbb{1}\{\theta > a\}\big)$，且
$$ \rho(c \mid x) - \rho(a \mid x) \ge (c - a)\big(2P(\theta \le a \mid x) - 1\big) . $$
如果$a$是后验中位数，$P(\theta \le a \mid x) \ge \frac12$，且右侧至少为0。所以$\rho(c) \ge \rho(a)$成立于$c > a$。情况$c < a$与顺序相反的情形相同，使用$P(\theta \ge a \mid x) \ge \frac12$。
:::

::: solution exr:conj-jeffreys-poisson
$\pi_J(\lambda) \propto \lambda^{-1/2}$，一个非正常先验。后验与$\lambda^{s - 1/2}e^{-n\lambda}$成正比，服从$\operatorname{Gamma}(s + \frac12, n)$分布。其密度在每一个$s \ge 0$处均为正，因此即使当$s = 0$时也是正常的。
:::

::: solution exr:conj-bus-predictive
1. 预测生存函数是 $P(Y > t \mid x) = \big(\frac{b}{b+t}\big)^a$，由 @sec:conj-predictive的积分得到。其导数符号取反为 $\frac{a b^a}{(b+t)^{a+1}}$。
2. $E(Y \mid x) = \int_0^\infty P(Y > t \mid x) \, dt = \int_0^\infty \big(\frac{b}{b+t}\big)^a dt = \frac{b}{a - 1}$对于$a > 1$。另一种方法：$E(Y \mid x) = E\big(E(Y \mid \lambda) \mid x\big) = E(\lambda^{-1} \mid x) = \frac{b}{a-1}$。
3. $\frac{105}{11} = 9.55$分钟，而$\frac{105}{12} = 8.75$和$8.5$分别是另外两种结果。由于$\frac1\lambda$是凸函数，由詹森不等式可得$E(\lambda^{-1}) > \frac{1}{E\lambda}$，所以预测均值是三者中最大的。
:::

::: solution exr:conj-expfam
1. 似然为$\prod_i h(x_i) \cdot \exp\big(\eta \cdot \sum_i T(x_i) - nA(\eta)\big)$。乘以先验后，它在$\eta$方向上与$\exp\big(\eta \cdot (\nu + \sum_i T(x_i)) - (n_0 + n)A(\eta)\big)$成正比。由于$m(x) > 0$，后验是正常的，并且具有所述的形式。
2. $e^{\eta\nu}(1 + e^\eta)^{-n_0} = p^\nu(1-p)^{n_0 - \nu}$，因为$e^\eta = \frac{p}{1-p}$且$1 + e^\eta = \frac{1}{1-p}$。由于$\frac{d\eta}{dp} = \frac{1}{p(1-p)}$，$p$的密度与$p^{\nu - 1}(1-p)^{n_0 - \nu - 1}$成正比。当$0 < \nu < n_0$时，该后验是正常的。
:::

::: solution exr:conj-normal-gamma-proof
先验与似然之积成正比。
$$ \tau^{a_0 + n/2 - 1} e^{-b_0\tau} \cdot \tau^{1/2} \exp\Big(-\frac\tau2\big(\kappa_0(\mu - \mu_0)^2 + n(\mu - \bar x)^2 + q\big)\Big) . $$
由提示中的恒等式，括号内的式子为$\kappa_n(\mu - \mu_n)^2 + 2(b_n - b_0)$。因此该表达式是$\tau^{a_n - 1}e^{-b_n\tau} \cdot \tau^{1/2}e^{-\kappa_n\tau(\mu - \mu_n)^2/2}$，即$\operatorname{NG}(\mu_n, \kappa_n, a_n, b_n)$的形式。该恒等式可通过把两边展开成关于$\mu$的二次式并比较系数来得到。
:::

::: solution exr:conj-concentration
断言：当$S_n = X_1 + \dots + X_n$时，以概率1有$P(|\lambda - \lambda_0| > \varepsilon \mid S_n) \to 0$。后验分布$\operatorname{Gamma}(a + S_n, b + n)$由强大数定律得到均值$m_n = \frac{a + S_n}{b + n} \to \lambda_0$，方差$v_n = \frac{a + S_n}{(b+n)^2} = \frac{m_n}{b + n} \to 0$。对后验应用切比雪夫不等式，可得到界$\frac{v_n + (m_n - \lambda_0)^2}{\varepsilon^2} \to 0$。
:::

::: solution exr:conj-flat-logit
1. $p = \frac{e^\eta}{1 + e^\eta}$且$\frac{dp}{d\eta} = p(1-p) = \frac{e^\eta}{(1 + e^\eta)^2}$。这是$\eta$的密度。它在0处有峰值，并在两端趋于0，因此它不是平坦的。
2. 密度是$\frac{p^{-1/2}(1-p)^{-1/2}}{\pi} \, p(1-p) = \frac{\sqrt{p(1-p)}}{\pi} = \frac{1}{\pi}\frac{e^{\eta/2}}{1 + e^\eta}$。这等于$\frac1\pi\sqrt{I(\eta)}$，正如命题所述。
:::

::: solution exr:conj-unbiased-bayes
以$X$为条件：$E(\delta\theta) = E(\delta E(\theta \mid X)) = E\delta^2$。以$\theta$为条件：$E(\delta\theta) = E(\theta E(\delta \mid \theta)) = E\theta^2$。所以$E(\delta - \theta)^2 = E\delta^2 - 2E(\delta\theta) + E\theta^2 = 0$。
:::

::: hint exr:conj-bayes-essay
1. $P(K = k) = \int_0^1 \binom nk p^k(1-p)^{n-k}\,dp = \binom nk \mathrm{B}(k+1, n-k+1)$.
2. 使用@thm:conj-beta-binomial与$a = b = 1$。
3. 对每个$n$，$P(K = n) = E p^n$，因此先验的矩为$\frac{1}{n+1}$。$[0, 1]$上的分布由其矩唯一确定，因为多项式能在$[0, 1]$上一致逼近任意连续函数。
:::

::: hint exr:conj-jeffreys-essay
1. 信息矩阵是对角矩阵，其对角线元素为$\frac{1}{\sigma^2}$和$\frac{2}{\sigma^2}$。
2. 在$\tau = \sigma^{-2}$情形下，先验是$\tau^{-1/2}$。于是$a_n = \frac n2$、$b_n = \frac q2$、$\kappa_n = n$在@thm:conj-normal-gamma中成立。该区间用$t_{n, \alpha/2}\frac{\sqrt q}{n}$代替$t_{n-1, \alpha/2}\frac{\sqrt q}{\sqrt{n(n-1)}}$，所以略短一些，其覆盖概率低于所声明的水平。
:::

::: hint exr:conj-lindley
1. $\binom nk 2^{-n} \approx \frac{1}{\sqrt{2\pi n/4}}e^{-z^2/2}$，和 $B_{01} = (n+1)\binom nk 2^{-n}$。
2. $\sqrt{\frac{2n}{\pi}} = e^{1.96^2/2} = 6.82$给出$n \approx 73$。当$n$较大时，同一个$z$更有利于$M_0$。
:::

::: hint exr:conj-compute-hpd
1. 在$C \setminus D$上密度至少为$c$，在$D \setminus C$上密度小于$c$。由于$P(D) \ge P(C)$，$D \setminus C$的概率质量不小于$C \setminus D$，因此前者的长度也不小于后者。
2. 使用包`bayes`中的分位数函数。对于$\operatorname{Beta}(3, 11)$，在95%时你应得到$[0.032, 0.421]$。
:::

---
title: 预测
---

我们往往更关心接下来的观测值，而非$\theta$。明希望知道他接下来10粒种子中有多少会发芽。给定$\theta$时，模型可以给出答案。由于$\theta$是不确定的，需在后验分布上对模型取平均值。

::: definition def:conj-predictive (后验预测定律)
设$Y$为一个新的观测值，给定$\theta$时独立于$X$，其质量或密度函数为$g(y \mid \theta)$。$Y$的**后验预测分布**的质量或密度函数为
$$ p(y \mid x) = \int_\Theta g(y \mid \theta) \, \pi(\theta \mid x) \, d\theta . $$
:::

::: lean def:conj-predictive
:::

这是在$(\theta, X, Y)$的联合分布下，给定$X = x$时$Y$的分布。继承法则（@prop:conj-rule-of-succession）是单次伯努利试验的情形。

::: proposition prop:conj-beta-binomial-predictive (贝塔-二项分布)
设后验分布为$\operatorname{Beta}(a, b)$，并设给定$p$时$Y$服从分布$\operatorname{Bin}(m, p)$。那么对于$j = 0, \dots, m$，
$$ P(Y = j \mid x) = \binom{m}{j} \frac{\mathrm{B}(a + j, b + m - j)}{\mathrm{B}(a, b)} . $$
这是**beta-binomial分布** $\operatorname{BetaBin}(m, a, b)$。它的均值为 $\frac{ma}{a+b}$，方差为 $m \frac{ab}{(a+b)^2} \frac{a + b + m}{a + b + 1}$。
:::

::: proof
根据定义，
$$ P(Y = j \mid x) = \int_0^1 \binom mj p^j (1-p)^{m-j} \frac{p^{a-1}(1-p)^{b-1}}{\mathrm{B}(a, b)} \, dp = \binom mj \frac{\mathrm{B}(a + j, b + m - j)}{\mathrm{B}(a, b)} , $$
因为$p^{a+j-1}(1-p)^{b+m-j-1}$的积分是$\mathrm{B}(a + j, b + m - j)$。给定$p$时，$Y$的均值为$mp$，方差为$mp(1-p)$。由塔式法则得$E(Y \mid x) = m E(p \mid x) = \frac{ma}{a+b}$。由全方差公式得$\operatorname{Var}(Y \mid x) = m E(p(1-p) \mid x) + m^2 \operatorname{Var}(p \mid x)$。代入$E(p(1-p)) = \frac{ab}{(a+b)(a+b+1)}$和$\operatorname{Var} p = \frac{ab}{(a+b)^2(a+b+1)}$，即得所述的方差。
:::

::: lean prop:conj-beta-binomial-predictive
:::

与具有$p = \frac{a}{a+b}$的二项分布相比，这个方差多了一个因子$\frac{a+b+m}{a+b+1} > 1$。额外的离散性来自对$p$的不确定性。当$a + b \to \infty$且均值固定时，该因子趋于1，预测分布也趋于二项分布。

::: example ex:conj-next-seeds (接下来的十粒种子)
以后验分布$\operatorname{Beta}(16, 8)$为依据，10粒新种子中发芽的粒数$Y$服从分布$\operatorname{BetaBin}(10, 16, 8)$，其均值为$6.67$，方差为$3.02$。在最大似然估计下，二项分布$\operatorname{Bin}(10, 0.7)$的方差为$2.10$。在预测分布下，发芽数至少为8的概率是$0.339$，在二项分布下是$0.383$。预测分布把更多的概率放在两端（@fig:conj-predictive）。
:::

::: figure fig:conj-predictive {fig=p2-conj-predictive width=0.8}
10粒新种子的发芽数。深色条：预测分布$\operatorname{BetaBin}(10, 16, 8)$。浅色条：代入估计值的二项分布$\operatorname{Bin}(10, 0.7)$。预测分布更宽，0到4的条更高，7和8的条更低。
:::

## 正态预测

在@thm:conj-normal-normal中，设新值为$Y = \mu + \varepsilon$，其中$\varepsilon \sim \operatorname{N}(0, \sigma^2)$与$\mu$以及数据无关。给定数据$\mu \sim \operatorname{N}(\mu_n, \tau_n^2)$，且两个独立正态变量的和仍是正态变量。所以
$$ Y \mid x \sim \operatorname{N}(\mu_n, \, \sigma^2 + \tau_n^2) . $$
两个方差相加：$\sigma^2$为新值的噪声方差，$\tau_n^2$为对$\mu$不确定性的方差。对于安娜接下来一袋大米（@ex:conj-rice），预测标准差为$\sqrt{16 + 1.485} = 4.18$克，$1003.51 \pm 8.20$克的区间以0.95的概率包含下一袋大米。这是一个贝叶斯预测区间。随着$n \to \infty$、$\tau_n^2 \to 0$，该区间趋于$\mu \pm 1.96\sigma$。

## 指数预测

对于兰兰的公交车（@ex:conj-bus），设$Y$为下一个间隔。已知$\lambda$，有$P(Y > t \mid \lambda) = e^{-\lambda t}$。再对后验分布$\operatorname{Gamma}(a, b)$取平均：
$$ P(Y > t \mid x) = \int_0^\infty e^{-\lambda t} \frac{b^a}{\Gamma(a)} \lambda^{a-1} e^{-b\lambda} \, d\lambda = \Big(\frac{b}{b + t}\Big)^a . $$
取$a = 12$和$b = 105$，等待超过15分钟的概率是$\big(\frac{105}{120}\big)^{12} = 0.201$。代入估计值的分布$\operatorname{Exp}(0.118)$给出$e^{-15 \cdot 10/85} = 0.171$。预测分布的尾部更重，就像种子的问题一样：对$\lambda$的不确定性让长时间等待更可能（@fig:conj-bus）。尾部像$t$的幂函数那样衰减，而不是像指数函数那样衰减，所以代入估计值的分布最严重地低估了长时间等待的概率。

::: figure fig:conj-bus {fig=p2-conj-bus width=0.8}
兰兰下一辆公交车的等待时间超过$t$分钟的概率$P(Y > t)$，纵轴为对数刻度。预测分布$\big(\frac{105}{105 + t}\big)^{12}$（实线）偏离代入估计值的分布$e^{-10t/85}$（虚线，一条直线）。在$t = 15$处，两个概率分别是$0.201$和$0.171$；在$t = 60$处分别是$0.0044$和$0.0009$。
:::

## 通过预测来检验模型

预测分布也检验模型。如果数据看起来不像预测分布产生的典型数据，模型或先验就有问题。对于马踢致死的例子，用@prop:conj-beta-binomial-predictive中同样的计算（用伽马积分），得到一组军团年中死亡人数的预测分布：$P(Y = j \mid x) = \frac{\Gamma(a + j)}{\Gamma(a) \, j!} \big(\frac{b}{b+1}\big)^a \big(\frac{1}{b+1}\big)^j$，其中$a = 124$、$b = 202$，是负二项分布。在后验分布$\operatorname{Gamma}(124, 202)$下，200个军团年中，死亡人数为$j$的军团年的平均个数如下：

| $j$ | 0 | 1 | 2 | 3 | 4 | 5 或更多 |
| --- | --- | --- | --- | --- | --- | --- |
| 观察到的 | 109 | 65 | 22 | 3 | 1 | 0 |
| 预测值 | 108.4 | 66.2 | 20.4 | 4.2 | 0.7 | 0.1 |

两者很接近，泊松模型通过了这项检验。对差距做拟合优度检验属于@sec:hyt-chi-squared的内容。注意，拟合和检验用的是同一批数据，所以这项检验比较宽松：它能发现严重的不符，发现不了小的偏离。

::: check chk:conj-predictive
1. 所有明赫接下来10粒种子发芽的预测概率是多少？与$0.7^{10}$比较。
2. 为什么正态模型中的预测方差大于$\sigma^2$？
:::

---
title: 损失与贝叶斯估计
---

哪一个单一数值能概括后验分布？答案取决于错误的代价。损失函数说明这种代价，最佳估计是期望损失最小的那个。

::: definition def:conj-loss (损失与风险)
**损失函数**是一个函数 $L(\theta, a) \ge 0$，它给出当参数为 $\theta$ 时估计值 $a$ 的代价。平方损失是 $(\theta - a)^2$，绝对损失是 $|\theta - a|$。对于估计量 $\delta$，其风险是 $R(\theta, \delta) = E_\theta L(\theta, \delta(X))$。给定数据时，$a$ 的后验期望损失是 $\rho(a \mid x) = E(L(\theta, a) \mid x)$。
:::

::: lean def:conj-loss
:::

对于平方损失，风险是@def:pest-mse的均方误差。风险是$\theta$的函数，通常两个估计量的风险会相交。先验将风险化为一个数值。

::: definition def:conj-bayes-estimator (贝叶斯风险与贝叶斯估计量)
估计量 $\delta$ 在先验 $\pi$ 下的**贝叶斯风险**是
$$ r(\pi, \delta) = \int_\Theta R(\theta, \delta) \, \pi(\theta) \, d\theta = E\, L(\theta, \delta(X)) , $$
其中第二个平均是关于$(\theta, X)$的联合分布取的。在所有估计量中使$r(\pi, \delta)$最小的估计量，是$\pi$和$L$的**贝叶斯估计量**。
:::

::: lean def:conj-bayes-estimator
:::

::: theorem thm:conj-posterior-mean-optimal (后验均值是平方损失下的贝叶斯估计量。)
设 $E(\theta^2) < \infty$。

1. 对于每一个$x$，$\rho(a \mid x) = E((\theta - a)^2 \mid x)$在$a = E(\theta \mid x)$处取得最小值，其最小值为后验方差。
2. 估计量$\delta^*(x) = E(\theta \mid x)$是平方损失下的贝叶斯估计量：$r(\pi, \delta^*) \le r(\pi, \delta)$对每一个具有有限贝叶斯风险的估计量$\delta$成立。
:::

::: proof
1. 写$m = E(\theta \mid x)$。然后写$\theta - a = (\theta - m) + (m - a)$，再写$E(\theta - m \mid x) = 0$，所以
$$ E((\theta - a)^2 \mid x) = \operatorname{Var}(\theta \mid x) + (m - a)^2 . $$
右边在$a = m$处最小。

2. 由塔式法则（@thm:tower-rule），得$r(\pi, \delta) = E\big(E((\theta - \delta(X))^2 \mid X)\big) = E \rho(\delta(X) \mid X)$。由第1部分可知，对每一个$x$有$\rho(\delta(x) \mid x) \ge \rho(\delta^*(x) \mid x)$。对$X$取平均值。
:::

::: lean thm:conj-posterior-mean-optimal
:::

这个证明给出一个通用方法。要最小化贝叶斯风险，只需对每个$x$分别最小化后验期望损失。同样的方法还能得到其他损失下的其他估计量。

::: proposition prop:conj-posterior-median (绝对损失的后验中位数)
若$E|\theta| < \infty$，则$\rho(a \mid x) = E(|\theta - a| \mid x)$在$a$为后验分布的中位数时取最小值。因此，后验中位数是绝对损失下的贝叶斯估计量。
:::

::: lean prop:conj-posterior-median
:::

证明是 @exr:conj-median。当 $|\theta - a| > \varepsilon$ 时损失为 $L(\theta, a) = 1$，否则损失为 0；当 $\varepsilon \to 0$ 时，贝叶斯估计趋于后验众数。因此，@sec:conj-summaries 的三种概括分别是三种损失下的答案。

::: example ex:conj-loss (两个损失对应一个偏斜的后验分布)
对于健司的后验分布$\operatorname{Beta}(3, 11)$，期望平方损失在均值$0.214$处为$0.01122$，在中位数$0.200$处为$0.01142$。期望绝对损失在中位数处为$0.08428$，在均值处为$0.08497$。每个估计在各自的损失下最优（@fig:conj-loss）。
:::

::: figure fig:conj-loss {fig=p2-conj-loss width=0.8}
$\operatorname{Beta}(3, 11)$的后验期望损失，它是猜测值$a$的函数。（a）平方损失是一条抛物线，其最小值在后验均值0.214处。（b）绝对损失是一条平滑的凸曲线，其最小值在后验中位数0.200处。另一个概括统计量在每条曲线上用一个点标出。
:::

## 贝叶斯估计量是有偏的

@thm:conj-beta-binomial的后验均值是$\delta(K) = \frac{a + K}{a + b + n}$。它在$p$下的均值为$\frac{a + np}{a + b + n}$，因此其偏差（@def:pest-bias）为$\frac{a - (a + b)p}{a + b + n}$。偏差仅在$p = \frac{a}{a+b}$处为0。这在一般情况下成立：平方损失下具有有限贝叶斯风险的贝叶斯估计量，只有当其贝叶斯风险为0（@exr:conj-unbiased-bayes）时才是无偏的。

偏差是换取较小方差的代价。取$a = b = 2$且$n = 20$时，$\delta$的均方误差为$\frac{20p(1-p) + (2 - 4p)^2}{576}$。与$\frac{p(1-p)}{20}$（即$\hat p = \frac{K}{20}$的均方误差）相比：

| $p$ | 0.5 | 0.7 | 0.9 |
| --- | --- | --- | --- |
| 贝叶斯估计量 | 0.0087 | 0.0084 | 0.0076 |
| $\hat p$ | 0.0125 | 0.0105 | 0.0045 |

当$p$靠近先验均值时，贝叶斯估计量更好；靠近两端时更差。其贝叶斯风险为$\frac{20 \cdot 0.2 + 16 \cdot 0.05}{576} = 0.0083$，小于$\hat p$的贝叶斯风险$\frac{0.2}{20} = 0.01$，正如@thm:conj-posterior-mean-optimal所述。这里，在$\operatorname{Beta}(2, 2)$下，$0.2 = E\,p(1-p)$和$0.05 = \operatorname{Var} p$。

::: pitfall pit:conj-bayes-risk-average (贝叶斯风险是一个平均值)
贝叶斯估计量在其先验下平均风险最小，但并不是在每一个$\theta$处风险都最小。如果先验错误，该估计量在真实值处可能比$\hat p$更差，正如上面$p = 0.9$的情形。
:::

::: check chk:conj-decision
1. 在平方损失下，贝叶斯估计的后验期望损失是什么？
2. 对于后验分布$\operatorname{Gamma}(124, 202)$，哪一个估计值能最小化期望平方损失？
:::

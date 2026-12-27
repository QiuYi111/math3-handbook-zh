---
title: 极小极大规则
---

第三种方法只看最大的风险 $\sup_\theta R(\theta, \delta)$，不需要先验。一个**极小极大规则**是使最大风险尽可能小的规则 $\delta$：对每个规则 $\delta'$（无论是否随机化），都有 $\sup_\theta R(\theta, \delta) \le \sup_\theta R(\theta, \delta')$。先验给每个规则的最大风险一个下界，因为均值不超过最大值：
$$ \sup_{\theta \in \Theta} R(\theta, \delta') \ge \int_\Theta R(\theta, \delta') \, \pi(d\theta) = r(\pi, \delta') \ge r(\pi) \qquad \text{for each rule } \delta' \text{ and each prior } \pi . $$ {#eq:dcsn-prior-bound}
使用 @sec:dcsn-bayes 中关于 $\Theta$ 和 $L$ 的假设。

## 一个先验

最好的下界来自使 $r(\pi)$ 最大的先验。若对每个先验 $\pi'$，条件 $r(\pi') \le r(\pi)$ 成立，则先验 $\pi$ 是**最不利先验**。

::: theorem thm:dcsn-minimax (一个最小最大意义下的贝叶斯规则) {lean="none: Mathlib has the inequality ProbabilityTheory.iSup_bayesRisk_le_minimaxRisk, but no minimax rules"}
设 $\delta_\pi$ 是先验 $\pi$ 的贝叶斯规则，且对所有 $\theta \in \Theta$，$R(\theta, \delta_\pi) \le r(\pi, \delta_\pi)$ 成立。

1. 规则 $\delta_\pi$ 是极小极大的，$\pi$ 是最不利的。
2. 若关于 $\pi$ 的每个贝叶斯规则在每个 $P_\theta$ 的零测集之外与 $\delta_\pi$ 一致，则在这种集合之外，$\delta_\pi$ 是唯一的极小极大规则。
:::

::: proof
由假设 $\sup_\theta R(\theta, \delta_\pi) \le r(\pi)$，且由 @eq:dcsn-prior-bound，每条规则的最大风险至少为 $r(\pi)$。所以 $\delta_\pi$ 是极小极大的。对另一个先验 $\pi'$，我们有 $r(\pi') \le r(\pi', \delta_\pi) \le \sup_\theta R(\theta, \delta_\pi) \le r(\pi)$。

设 $\delta'$ 也是极小极大的。则 $r(\pi, \delta') \le \sup_\theta R(\theta, \delta') \le r(\pi)$，所以 $\delta'$ 是 $\pi$ 的贝叶斯规则，于是第2部分成立。
:::

特别地，当 $\delta_\pi$ 的风险为常数时，假设成立。

::: proposition prop:dcsn-binomial-minimax (比例的极小极大估计) {lean="none: Mathlib has no minimax estimators for binomial data"}
设$X$为二项分布，有$n \ge 1$次试验，成功概率为$p \in [0, 1]$。对于平方损失，当$A = \mathbb{R}$或$A = [0, 1]$时，
$$ \delta_n(X) = \frac{X + \frac12 \sqrt n}{n + \sqrt n} $$ {#eq:dcsn-binomial-rule}
具有常数风险$\frac{1}{4(\sqrt n + 1)^2}$。它是唯一的最小最大规则，且$\operatorname{Beta}(\frac12 \sqrt n, \frac12 \sqrt n)$是最不利情形。
:::

::: proof
由@thm:conj-beta-binomial可知，先验$\operatorname{Beta}(a, a)$在$a = \frac12 \sqrt n$下的后验分布为$\operatorname{Beta}(a + X, a + n - X)$，其均值为$\frac{a + X}{2a + n} = \delta_n(X)$。因此$\delta_n$是平方损失下的贝叶斯决策规则。$\delta_n - p$的分子为$(X - np) + \sqrt n (\frac12 - p)$。所以
$$ R(p, \delta_n) = \frac{n \, p(1 - p) + n \, (\frac12 - p)^2}{(n + \sqrt n)^2} = \frac{\frac14 n}{n (\sqrt n + 1)^2} = \frac{1}{4 (\sqrt n + 1)^2} . $$
它的贝叶斯风险是同一个数，所以 @thm:dcsn-minimax 适用。每个 $x \in \{0, \ldots, n\}$ 在 $M$ 下都有正概率，所以对每个 $x$，贝叶斯规则都是唯一的，且 $\delta_n$ 是唯一的极小极大规则。
:::

这证明了 P2 对 $n = 10$ 的陈述。@fig:dcsn-beta-priors 展示了最不利先验。随着 $n$ 增大，它们越来越接近 $p = \frac12$。

::: figure fig:dcsn-beta-priors {fig=p7-dcsn-beta-priors width=0.75}
比例问题在 $n = 4$、$16$ 和 $100$ 次抛掷后最不利先验 $\operatorname{Beta}(\frac12 \sqrt n, \frac12 \sqrt n)$ 的密度。对 $n = 4$，先验是均匀的。对 $n = 100$，它是 $\operatorname{Beta}(5, 5)$。
:::

极小极大规则在实践中可能是个糟糕的选择。对 $n = 100$，常数风险是 $0.002066$，只比 $X/n$ 的最大风险 $0.0025$ 略小。代价是 $\delta_n$ 在区间 $(0.29, 0.71)$ 之外的所有 $p$ 上风险都更大。

该规则适用于 $[0, 1]$ 中的所有数据。

::: corollary cor:dcsn-bounded-laws (单位区间上未知分布的均值) {lean="none: Mathlib has no minimax estimators for binomial data"}
设 $Y_1, \ldots, Y_n$ 是来自 $[0, 1]$ 上未知分布 $Q$ 的样本，且设 $S = Y_1 + \cdots + Y_n$。对平方损失，当 $A = \mathbb{R}$ 或 $A = [0, 1]$ 时，规则 $\delta_n(S)$ 是 $Q$ 的均值在 $[0, 1]$ 上所有分布 $Q$ 组成的类中的极小极大估计。
:::

::: proof
这里的参数是分布$Q$。证明只需对$\{0, 1\}$上的分布设定先验。设$p$为$Q$的均值。由于$0 \le Y_1 \le 1$，我们有$Y_1^2 \le Y_1$，所以$\operatorname{Var} Y_1 \le p - p^2$，并且当且仅当$\{0, 1\}$上的分布具有均值$p$时取等号。$\delta_n(S) - p$的分子是$(S - np) + \sqrt n (\frac12 - p)$，且
$$ E \, (\delta_n(S) - p)^2 = \frac{n \operatorname{Var} Y_1 + n (\frac12 - p)^2}{(n + \sqrt n)^2} \le \frac{1}{4 (\sqrt n + 1)^2} . $$
另一方面，$\{0, 1\}$上的分布属于这一类。对这些分布而言，数据是$n$次单次投掷，$S$是充分统计量，且由@prop:dcsn-sufficient-rules，每条规则的风险函数都等于某条仅使用$S$的规则的风险函数。由@prop:dcsn-binomial-minimax，其最大风险至少为$\frac{1}{4(\sqrt n + 1)^2}$，在这些分布上已经超过了这一值。
:::

## 一连串先验

对于$\mathbb{R}$中的参数，通常不存在最不利先验，但一系列先验可以起到同样的作用。

::: theorem thm:dcsn-minimax-limit (由一系列先验得到的最小最大规则) {lean="none: Mathlib has the inequality ProbabilityTheory.iSup_bayesRisk_le_minimaxRisk, but no minimax rules"}
设$\delta$为一条规则，设$\pi_1, \pi_2, \ldots$为先验分布，满足$\lim_j r(\pi_j) = \sup_\theta R(\theta, \delta)$。则$\delta$是最小最大规则。
:::

::: proof
对每条规则$\delta'$和每个$j$，由@eq:dcsn-prior-bound可得$\sup_\theta R(\theta, \delta') \ge r(\pi_j)$。令$j \to \infty$。
:::

::: proposition prop:dcsn-mean-minimax (正态数据的平均值) {lean="none: Mathlib has no minimax estimators for the normal mean"}
设$X_1, \ldots, X_n$是来自$N(\theta, \sigma^2 \mathbf{1}_d)$的样本，其中$\theta \in \mathbb{R}^d$，且$\sigma^2 > 0$已知。对损失$\lvert a - \theta \rvert^2$，均值$\bar X$在任意维数$d$下都是最小最大估计。对所有$\theta$，其风险为$d \sigma^2/n$。
:::

::: proof
$\bar X - \theta$的每个坐标的方差为$\sigma^2/n$，由此得到风险。对$\tau > 0$，设$\pi_\tau$为先验$N(0, \tau^2 \mathbf{1}_d)$。则在$i = 1, \ldots, d$下，$\vartheta$的第$i$个坐标与数据的第$i$个坐标相互独立。由@thm:conj-normal-normal可知，对任意数据，第$i$个坐标的后验分布的方差为$\big( \frac{1}{\tau^2} + \frac{n}{\sigma^2} \big)^{-1}$。后验均值是贝叶斯规则，其贝叶斯风险是各后验方差之和。
$$ r(\pi_\tau) = d \, \Big( \frac{1}{\tau^2} + \frac{n}{\sigma^2} \Big)^{-1} . $$ {#eq:dcsn-normal-bayes-risk}
当$\tau \to \infty$时，该值趋于$d \sigma^2/n$，即$\bar X$的风险。现在使用@thm:dcsn-minimax-limit。
:::

对于$d \ge 3$和这种损失，均值不是唯一的最小最大规则，且它不是可容许的（@sec:dcsn-stein）。

::: check chk:dcsn-minimax
1. 已知$p$位于$[0, \frac14]$中。这时$X/n$的最大风险是否仍为$\frac{1}{4n}$？根据我们的证明，$\delta_n$是否仍是最小最大规则？
2. 设$\pi$是一个贝叶斯规则，其全部先验质量集中在两点上，风险为$0.3$，在其他地方的风险至多为$0.3$。由此能得出什么结论？
3. 计算规则$c \bar X$对实数$c$∈@prop:dcsn-mean-minimax的风险。对于哪些$c$，该规则是最小最大规则？
:::

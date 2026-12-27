---
title: 贝叶斯规则
---

选择规则的第二种方法是风险的加权平均。设$\Theta$为欧几里得空间中的一个博雷尔子集，损失$L$在$\Theta \times A$上可测，且$P_\theta(B)$对每个可测的$B \subseteq \mathcal{X}$在$\theta$上可测。对于先验$\pi$，即定义在$\Theta$上的概率测度，规则$\delta$的贝叶斯风险为
$$ r(\pi, \delta) = \int_\Theta R(\theta, \delta) \, \pi(d\theta) , \qquad r(\pi) = \inf_\delta r(\pi, \delta) , $$ {#eq:dcsn-bayes-risk}
其中下确界是针对所有规则（包括确定性规则或随机规则）取的。$\pi$的**贝叶斯规则**是规则$\delta$，满足$r(\pi, \delta) = r(\pi) < \infty$。

## 最小化后验损失的规则

设$\vartheta$为随机参数，分布为$\pi$；在给定$\vartheta = \theta$时，$X$的分布为$P_\theta$。记$M$为该试验中$X$的分布，即$M(B) = \int P_\theta(B) \, \pi(d\theta)$。由@lem:smod-regular-vector，存在$\vartheta$在给定$X$时的正则条件分布，对每个$x$是$\Theta$上的概率测度$\Pi(d\theta \mid x)$。这就是后验分布。若分布$P_\theta$关于某σ-有限测度$\mu$有密度$p_\theta$，且$(\theta, x) \mapsto p_\theta(x)$可测，则
$$ \Pi(d\theta \mid x) = \frac{p_\theta(x) \, \pi(d\theta)}{m(x)} , \qquad m(x) = \int_\Theta p_\theta(x) \, \pi(d\theta) , $$ {#eq:dcsn-posterior}
对$M$几乎处处成立，对几乎处处的$x$。事实上，$m$是$M$的密度，所以$0 < m(X) < \infty$几乎必然成立，而 Tonelli 定理给出$\mathbb{P}(\vartheta \in D, X \in B) = \int_B \Pi(D \mid x) \, M(dx)$。动作$a$的后验损失为
$$ \rho(a \mid x) = \int_\Theta L(\theta, a) \, \Pi(d\theta \mid x) . $$ {#eq:dcsn-posterior-loss}

::: theorem thm:dcsn-bayes (贝叶斯规则最小化后验损失。) {lean="none: Mathlib has ProbabilityTheory.IsBayesEstimator for nonrandomized estimators, but not the converse"}
设某个规则对$\pi$有有限的贝叶斯风险。设$\delta_\pi$为决策规则，即从$\mathcal{X}$到$A$的可测映射，满足
$$ \rho(\delta_\pi(x) \mid x) = \inf_{a \in A} \rho(a \mid x) \qquad \text{for } M\text{-almost every } x . $$ {#eq:dcsn-minimizer}
则$\delta_\pi$是$\pi$的贝叶斯规则。规则$\delta$是$\pi$的贝叶斯规则，当且仅当对$M$几乎处处的$x$，$\delta(x, \cdot)$的全部质量都集中在$\rho(\cdot \mid x)$取得最小值的点$a$上。
:::

::: proof
设$\delta$为任意规则。各项均非负，因此由 Tonelli 定理和@thm:cexp-disintegration可得
$$ r(\pi, \delta) = \mathbb{E} \int_A L(\vartheta, a) \, \delta(X, da) = \int_{\mathcal{X}} \int_A \rho(a \mid x) \, \delta(x, da) \, M(dx) . $$ {#eq:dcsn-bayes-exchange}
设 $\rho^*(x) = \rho(\delta_\pi(x) \mid x)$。对几乎每一个 $x$，内层积分至少为 $\rho^*(x)$，而对规则 $\delta_\pi$，它等于 $\rho^*(x)$。因此 $r(\pi, \delta) \ge r(\pi, \delta_\pi)$，且由假设可知右边是有限的。这表明 $\delta_\pi$ 是一个贝叶斯规则。

差值 $r(\pi, \delta) - r(\pi, \delta_\pi)$ 是 $\int_A (\rho(a \mid x) - \rho^*(x)) \, \delta(x, da) \ge 0$ 的积分。当这一函数对 $M$-几乎处处 $x$ 为 $0$ 时，它恰好等于 $0$。这就是最后一句话中的条件。
:::

该定理假设存在一个可测的最小化解。对于有限集 $A$，这样的解确实存在：在列表中取使 $\rho(a \mid x)$ 最小的第一个动作。

::: example ex:dcsn-three-losses (均值、中位数、切点)
*平方损失。* 设 $A = \mathbb{R}^k \supseteq \Theta$ 和 $L(\theta, a) = \lvert a - \theta \rvert^2$。若某个规则具有有限的贝叶斯风险，则由 @eq:dcsn-bayes-exchange 可知，对几乎每一个 $x$ 以及某个 $a$，$\rho(a \mid x) < \infty$ 成立。因此后验分布具有有限的二阶矩和均值 $\bar\theta(x)$，并且
$$ \rho(a \mid x) = \lvert a - \bar\theta(x) \rvert^2 + \rho(\bar\theta(x) \mid x) . $$ {#eq:dcsn-posterior-mean}
后验均值是唯一的最小化点。所有贝叶斯规则在 $M$ 几乎处处与 $x$ 一致。

*绝对损失。* 对 $A = \mathbb{R}$ 和 $L(\theta, a) = \lvert a - \theta \rvert$，后验分布的每个中位数都是最小化点（@prop:conj-posterior-median）。最小的中位数是 $x$ 的可测函数。

*一个检验。* 设 $c_0, c_1 > 0$。当 $\theta \in \Theta_0$ 时，拒绝 $\Theta_0$ 的损失为 $c_0$；其他错误决策的损失为 $c_1$。于是 $\rho(1 \mid x) = c_0 \, \Pi(\Theta_0 \mid x)$ 和 $\rho(0 \mid x) = c_1 (1 - \Pi(\Theta_0 \mid x))$。贝叶斯规则在 $\Pi(\Theta_0 \mid x) < \frac{c_1}{c_0 + c_1}$ 时拒绝，在相反严格不等式成立时不拒绝；相等时任意。
:::

@fig:dcsn-posterior-loss 展示了 $2$ 次正面出现在 $10$ 次抛掷中且先验均匀分布在 $p$ 上的硬币的三种决策。后验分布为 $\operatorname{Beta}(3, 9)$，均值为 $0.25$，中位数为 $0.236$。

::: figure fig:dcsn-posterior-loss {fig=p7-dcsn-posterior-loss width=1.0 panels=2}
(a) 均匀先验下，在 $10$ 次抛掷中出现 $2$ 次正面后 $p$ 的后验密度。竖实线为均值，竖虚线为中位数。$\frac12$ 右侧的阴影面积为假设 $p \ge \frac12$ 的后验概率 $0.033$。方差相等的检验拒绝该假设。(b) 估计 $a$ 的后验损失：平方损失（实线）在均值处最小，绝对损失（虚线）在中位数处最小。
:::

## 什么时候一个贝叶斯规则是可采纳的？

比贝叶斯规则更好的规则，其贝叶斯风险不比它大，所以也是贝叶斯规则。两种情形可以排除这种情况。

::: proposition prop:dcsn-bayes-admissible (可采纳的贝叶斯规则) {lean="none: Mathlib has no admissible rules"}
设$\delta_\pi$是先验$\pi$的贝叶斯规则。

1. 假设每个贝叶斯规则$\delta$对$\pi$在$\delta(x, \cdot) = \delta_\pi(x, \cdot)$上对所有$x$成立，且在某个测度为零的集合外成立，该集合在每一个$P_\theta$$\theta \in \Theta$下都是零测集，则$\delta_\pi$是可采纳的。
2. 假设 $\delta_\pi$ 的风险函数有限，且每个风险函数有限的规则都有连续的风险函数；又对 $\Theta$ 的每个非空开子集 $U$，$\pi(U) > 0$ 成立。则 $\delta_\pi$ 是可采纳的。
:::

::: proof
设 $\delta$ 优于 $\delta_\pi$。则 $r(\pi, \delta) \le r(\pi, \delta_\pi) = r(\pi)$，所以 $\delta$ 是贝叶斯规则。在第1部分中，两个规则在每个 $P_\theta$ 的零测集之外一致，所以它们有相同的风险函数，$\delta$ 并不更优。在第2部分中，两个风险函数都有限，因而连续。在某个 $\theta_0$ 处，差值 $R(\theta_0, \delta_\pi) - R(\theta_0, \delta)$ 为 $2\varepsilon > 0$，所以在 $\Theta$ 中 $\theta_0$ 周围的开集 $U$ 上，它至少为 $\varepsilon$。它处处非负。因此 $r(\pi, \delta_\pi) - r(\pi, \delta) \ge \varepsilon \, \pi(U) > 0$，这与 $\delta_\pi$ 是贝叶斯规则矛盾。
:::

在第1部分中，仅要求贝叶斯规则在 $M$-零集之外唯一是不够的。设硬币的先验仅在 $p = 0$ 处有质量。在 $M$ 下，正面的概率为 $0$，所以出现正面后的后验分布不确定。如果 $M$ 的零集对每个 $P_\theta$ 都是零集，则两个条件相同。这对正态分布及每个先验都成立。对二项数据，只要先验在 $(0, 1)$ 内有质量，就对每个这样的先验成立。所以在平方损失下，先验 $\operatorname{Beta}(a, b)$ 的后验均值 $\frac{a + X}{a + b + n}$ 都是可采纳的。

## 质量无穷的测度

公式 @eq:dcsn-posterior 对某些非概率测度也有意义。设 $\pi$ 是 $\Theta$ 上的 σ-有限测度，满足 $\pi(\Theta) = \infty$，且在每个 $P_\theta$ 的零测集之外，对所有 $x$，有 $0 < m(x) < \infty$。则 @eq:dcsn-posterior 在这些 $x$ 上定义一个概率。关于 $\pi$ 的 **广义贝叶斯规则** 是在模型的零测集之外，使 @eq:dcsn-posterior-loss 对该概率的后验损失最小的规则。对 $X$ 具有分布 $N(\theta, 1)$ 且 $\pi$ 是 $\mathbb{R}$ 上的勒贝格测度时，得到 $m(x) = 1$，后验分布为 $N(x, 1)$。所以在平方损失下，$X$ 是广义贝叶斯规则。

这种规则的贝叶斯风险可能无穷大，所以 @prop:dcsn-bayes-admissible 不适用。事实上 $X$ 在维度 $1$ 中可采纳（@sec:dcsn-admissibility），在维度 $3$ 中不可采纳（@sec:dcsn-stein）。

::: check chk:dcsn-bayes
1. 一枚硬币出现正面的概率为 $\frac13$ 或 $\frac23$，每种情况的先验质量都是 $\frac12$。一次抛掷出现正面。求后验分布，并求平方损失和 $c_0 = c_1$ 的检验各自的贝叶斯规则。
2. 设 $\Theta = \{0, 1\}$，且先验在 $0$ 处的质量为 $1$。若 $P_0$ 和 $P_1$ 有相同的零集，描述平方损失下的所有贝叶斯规则。它们可采纳吗？
3. 若后验分布是 $N(\bar\theta, v)$，在绝对损失下得到哪个贝叶斯规则？对损失 $\lvert a - \theta \rvert^2 + 5$ 又是哪个？
:::

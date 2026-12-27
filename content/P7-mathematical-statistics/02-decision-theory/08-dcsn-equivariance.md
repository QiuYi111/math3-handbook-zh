---
title: 对称
---

如果把刻度的零点移动$3$厘米，所有测得的长度都增加$3$，估计值也应增加$3$。在满足这一条件的规则中，有一个是最好的。

## 不变估计量

令$\mathbf{1} = (1, \ldots, 1) \in \mathbb{R}^n$。设$f$是$\mathbb{R}^n$上的概率密度。在位置族中，数据为$X = \theta \mathbf{1} + \varepsilon$，其中$\theta \in \mathbb{R}$，且$\varepsilon$具有已知密度$f$。$\varepsilon$的坐标可能相关。$P_\theta$的密度为$f(x - \theta \mathbf{1})$。损失为$(a - \theta)^2$。

**等变估计量**是可测的$\delta \colon \mathbb{R}^n \to \mathbb{R}$，对所有$x \in \mathbb{R}^n$和$c \in \mathbb{R}$满足$\delta(x + c \mathbf{1}) = \delta(x) + c$。均值、中位数和每个坐标都是等变的。对这种规则，$\delta(X) - \theta = \delta(\varepsilon)$，所以对每个$\theta$，风险都是数$E_0 \, \delta(X)^2$。

::: theorem thm:dcsn-pitman (皮特曼) {lean="none: Mathlib has no equivariant estimators"}
假设某个等变估计量$\delta_0$的风险有限。令$N$为所有$x$的集合，其中$\int f(x - \theta \mathbf{1}) \, d\theta$为$0$，或$\int (1 + \theta^2) f(x - \theta \mathbf{1}) \, d\theta$无穷大。则对所有$\theta$，$P_\theta(N) = 0$。规则
$$ \delta_P(x) = \frac{\int \theta \, f(x - \theta \mathbf{1}) \, d\theta}{\int f(x - \theta \mathbf{1}) \, d\theta} \ \text{ for } x \notin N , \qquad \delta_P(x) = x_n \ \text{ for } x \in N , $$ {#eq:dcsn-pitman}
是等变的，并且在所有等变估计量中风险最小。其他具有这一风险的估计量，在关于每个$P_\theta$均为零测度的集合之外与$\delta_P$一致。
:::

::: proof
*所有等变规则。* 令$D(x) = (x_1 - x_n, \ldots, x_{n - 1} - x_n)$为差值向量。若$\delta$是等变的，则$\delta_0 - \delta$在平移$c\mathbf{1}$下不变。平移$-x_n$表明它是$D(x)$的函数。因此，等变规则为$\delta_0 - v(D)$，其中可测函数为$v$。

*最好的$v$。* 风险是$E_0 (\delta_0(X) - v(D))^2$。对$v(D) = E_0(\delta_0(X) \mid D)$来说，到@prop:cexp-best-predictor时风险最小，且仅对这一个$v$成立，至多相差一个零集。

*它的公式。* 线性映射 $x \mapsto (D(x), x_n)$ 的行列式为 $1$。因此，在 $P_0$ 作用下，配对 $(D, X_n)$ 在 $(u, t)$ 处的密度为 $f(y + t \mathbf{1})$，其中满足 $y = (u, 0)$。同时，$\delta_0(y + t \mathbf{1}) = \delta_0(y) + t$ 成立。有限风险意味着对于几乎每一个 $u$，有 $\int (\delta_0(y) + t)^2 f(y + t \mathbf{1}) \, dt < \infty$，且在 $D$ 意义下的几乎每一个 $u$，积分 $f(y + t \mathbf{1})$ 为正且有限。对于这些 $u$，数值 $v(u) - \delta_0(y)$ 是 $\int t \, f(y + t \mathbf{1}) \, dt$ 与 $\int f(y + t \mathbf{1}) \, dt$ 的商。令 $x = y + x_n \mathbf{1}$，代入 $t = x_n - \theta$。则有 $y + t \mathbf{1} = x - \theta \mathbf{1}$，且
$$ \delta_0(x) - v(D(x)) = x_n - \frac{\int (x_n - \theta) \, f(x - \theta \mathbf{1}) \, d\theta}{\int f(x - \theta \mathbf{1}) \, d\theta} = \delta_P(x) . $$

*集合$N$。* 它在平移下不变，所以可以用$D$来描述，最后一步说明$P_0(N) = 0$。因此$P_\theta(N) = P_0(N) = 0$。代换$\theta \mapsto \theta + c$使@eq:dcsn-pitman中的商在$N$以外关于平移等变，且$x_n$也是等变的。对唯一性中的零集，同样的平移论证成立，因为两个等变规则的差只依赖于$D$。
:::

规则$\delta_P$是**皮特曼估计量**[@pitman1939]。它是勒贝格测度的广义贝叶斯规则，对平移不变（@fig:dcsn-shifts）。

::: figure fig:dcsn-shifts {fig=p7-dcsn-shifts width=0.8}
五个数值（位于下轴上的点）及其独立误差的似然度 $\theta \mapsto f(x - \theta \mathbf{1})$，其概率密度为 $\frac12 e^{-\lvert t \rvert}$。这些数值经由 $5$平移后的新值及其似然度。曲线随数据移动，其质心也随之移动，即皮特曼估计（垂直线所示）。
:::

::: example ex:dcsn-pitman-two (正态误差与均匀误差)
对独立误差服从分布$N(0, 1)$的情形，$f(x - \theta \mathbf{1})$在$\theta$中是$e^{-n (\theta - \bar x)^2/2}$的常数倍。因此$\delta_P = \bar X$。

对独立误差且在$(-\frac12, \frac12)$上均匀分布的情形，若$\max_i x_i - \frac12 < \theta < \min_i x_i + \frac12$成立，则$f(x - \theta \mathbf{1})$为$1$，否则为$0$。因此$\delta_P$是*中程数*$\frac12 (\min_i X_i + \max_i X_i)$。它的风险为$\frac{1}{2(n + 1)(n + 2)}$，均值的风险为$\frac{1}{12 n}$。当$n = 5$时，这两个风险分别是$\frac{1}{84} = 0.0119$和$\frac{1}{60} = 0.0167$。
:::

## 最好的不变规则是最小最大准则

::: proposition prop:dcsn-pitman-minimax (有界支撑的误差) {lean="none: Mathlib has no equivariant estimators"}
设$f = 0$在$[-b, b]^n$之外对某个$b > 0$成立。那么$\delta_P$在所有规则中是最小最大准则。
:::

::: proof
规则$X_n$的风险至多为$b^2$，所以@thm:dcsn-pitman适用。设$R_0$是$\delta_P$的常数风险。对$M > 2b$，设$\pi_M$为$[-M, M]$上的均匀先验，$\delta_M$为其后验均值。若$\lvert x_n \rvert \le M - b$，则需要$\lvert x_n - \theta \rvert \le b$来保证$f(x - \theta \mathbf{1}) > 0$，所以$\lvert \theta \rvert \le M$。对这样的$x \notin N$，先验密度在似然为正处是常数，且$\delta_M(x) = \delta_P(x)$。若$\lvert \theta \rvert \le M - 2b$，则在$P_\theta$下$\lvert X_n \rvert \le M - b$几乎必然成立。因此
$$ R_0 \ge r(\pi_M) = \frac{1}{2M} \int_{-M}^{M} R(\theta, \delta_M) \, d\theta \ge \frac{1}{2M} \int_{-M + 2b}^{M - 2b} R_0 \, d\theta = \Big( 1 - \frac{2b}{M} \Big) R_0 . $$ {#eq:dcsn-pitman-bound}
所以当$M \to \infty$时，$r(\pi_M) \to R_0$，而@thm:dcsn-minimax-limit证明了这一结论。
:::

对每个存在不变估计量具有有限风险的$f$，这一点同样成立（陈述见@lehmann1998）。对于检验，Hunt–Stein 定理有同样的思想，见第 4.7 节。

最佳等变规则未必是可采纳的。对于$\mathbb{R}^3$中有平移的正态数据，并以平方误差为损失，它是均值，而@thm:dcsn-james-stein用一个不等变的规则改进了它。

::: check chk:dcsn-equivariance
1. 下列规则中哪些是等变的：最大值、$\frac{1}{n + 1} \sum_i X_i$、截尾均值、规则$\bar X + 1$？
2. 设$n = 1$，并设$\varepsilon$有有限的二阶矩。$\delta_P$是什么？
3. 设$\varepsilon$的密度满足$\int \lvert t \rvert f(t) \, dt = \infty$和$n = 1$。@thm:dcsn-pitman的哪个假设不成立？
:::

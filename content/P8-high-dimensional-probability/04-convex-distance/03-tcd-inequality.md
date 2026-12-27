---
title: 塔拉格兰不等式
---

本节定理对任意概率的集合，给出凸距离的指数矩的上界。

::: theorem thm:tcd-talagrand (塔拉格兰不等式) {lean="none: not in Mathlib; the induction needs measures on sections"}
设$X = (X_1, \ldots, X_n)$的各坐标相互独立，取值于闭集$S_i \subseteq \mathbb{R}^d$，且$A \subseteq S$非空且紧致。则
$$ \mathbb{P}(A) \; \mathbb{E} \exp\Big( \frac{d_T(X, A)^2}4 \Big) \le 1 . $$ {#eq:tcd-talagrand}
:::

这就是**凸距离不等式**。由马尔可夫不等式，对$t \ge 0$可得$\mathbb{P}(A) \, \mathbb{P}(d_T(X, A) \ge t) \le e^{-t^2/4}$。

均值需要一个可测函数。为此我们取一个紧集$A$。

::: lemma lem:tcd-measurable (紧集) {lean="none: it uses the convex distance"}
设$A \subseteq S$非空且紧致。则对每个$a \ge 0$，$\{ x \in S : d_T(x, A) \le a \}$是闭集。特别地，$x \mapsto d_T(x, A)$是博雷尔函数。
:::

取极限只能使坐标变得相等，不能使相等的坐标变得不同。所以$d_T$在取极限时可能向下跳，但不会向上跳。例如，$[0, 1]$中的$A = \{0\}$，取点$\frac1k \to 0$。@exr:tcd-measurable给出了这些步骤。

## 数值上的一个不等式

::: lemma lem:tcd-exponent (最优权重) {lean="none: a new tie, planned for this chapter"}
对每个$r \in (0, 1]$，存在一个$\lambda \in [0, 1]$，使得
$$ r^{-\lambda} e^{(1 - \lambda)^2/4} \le 2 - r . $$ {#eq:tcd-exponent}
对于$r \le e^{-1/2}$我们可以取$\lambda = 0$，对于$r \ge e^{-1/2}$我们可以取$\lambda = 1 + 2 \log r$。
:::

这两种选择是左端取最小值的位置。@exr:tcd-exponent证明了引理，@fig:tcd-exponent说明了两端有多接近。

::: figure fig:tcd-exponent {fig=p8-tcd-exponent width=0.62}
$r^{-\lambda} e^{(1-\lambda)^2/4}$在$\lambda \in [0, 1]$（实线）上的最小值，以及直线$2 - r$（虚线）。对$r \le e^{-1/2} = 0.607$（细线），最小值为$e^{1/4} = 1.284$。两条曲线在$r = 1$（圆点）处相切。
:::

## 证明

证明是对$n$的归纳。在最后一个坐标$\omega$处切开集合$A \subseteq S' \times S_{n+1}$。截面$A_\omega$可以很小。集合$A$到$S'$的投影$B$更大，但要在最后一个坐标上多改变一次。我们对$A_\omega$使用权重$\lambda$，对$B$使用权重$1 - \lambda$。@fig:tcd-induction展示了这些集合。

::: figure fig:tcd-induction {fig=p8-tcd-induction width=0.72}
乘积空间$S' \times S_{n+1}$中的紧集$A$（阴影），它在高度$\omega$处的截面$A_\omega$（粗线），以及在$S'$上的投影$B$（粗线，位于轴上、虚线下方）。水平细线是高度$\omega$。从$(x, \omega)$出发，可以在高度$\omega$处移动到$A_\omega$，也可以改变最后一个坐标，移动到$B$上方的$A$中的某一点。
:::

::: proof (@thm:tcd-talagrand的证明)
若$\mathbb{P}(A) = 0$，则无需证明，因为$d_T^2 \le n$。设$\mathbb{P}(A) > 0$。

*一个坐标。* 对于 $n = 1$，唯一的价格是 $\alpha_1 = 1$，因此 $d_T(x, A)$ 在 $A$ 和 $1$ 上为 $0$，而在 $p = \mathbb{P}(A)$ 和 $e^{1/4} \le 2$ 上则不同。
$$ p \; \mathbb{E} \, e^{d_T(X, A)^2/4} = p \big( p + (1 - p) e^{1/4} \big) \le p (2 - p) \le 1 . $$

*在多一个坐标的产品空间中的距离。* 假设该定理对$n$个坐标成立。设$S' = S_1 \times \cdots \times S_n$，且设$A \subseteq S' \times S_{n+1}$为紧集。对于$\omega \in S_{n+1}$，定义
$$ A_\omega = \{ y \in S' : (y, \omega) \in A \} , \qquad B = \{ y \in S' : (y, \omega') \in A \text{ for some } \omega' \in S_{n+1} \} . $$
两个集合都是紧集，$B$非空，且$A_\omega \subseteq B$。我们断言，对$x \in S'$、$\omega \in S_{n+1}$和$0 \le \lambda \le 1$，有
$$ d_T((x, \omega), A)^2 \le (1 - \lambda)^2 + \lambda \, d_T(x, A_\omega)^2 + (1 - \lambda) \, d_T(x, B)^2 , $$ {#eq:tcd-step}
满足$A_\omega \ne \emptyset$时成立。若$A_\omega = \emptyset$，则对$\lambda = 0$去掉中间一项后，该断言就是@eq:tcd-step。

设$u \in V(x, A_\omega)$和$w \in V(x, B)$分别是到$0$最近的点。由$(x, \omega)$和$(y, \omega)$构成的模式若满足$y \in A_\omega$，则为$(h(x, y), 0)$，因此$(u, 0) \in V((x, \omega), A)$。对每个$y \in B$，存在$\omega'$使$(y, \omega') \in A$，且模式为$(h(x, y), \mathbf{1}_{\omega \ne \omega'})$。按$w$的权重取平均，得到某个$s \in [0, 1]$下的$(w, s) \in V((x, \omega), A)$。凸包是凸的，所以它包含$\lambda (u, 0) + (1 - \lambda)(w, s)$。由@prop:tcd-hull和$\lvert \cdot \rvert^2$的凸性，
$$ d_T((x, \omega), A)^2 \le \lvert \lambda u + (1 - \lambda) w \rvert^2 + (1 - \lambda)^2 s^2 \le \lambda \lvert u \rvert^2 + (1 - \lambda) \lvert w \rvert^2 + (1 - \lambda)^2 . $$
这就是要证明的断言，而对于$A_\omega = \emptyset$，我们只用到了$(w, s)$。

*对前几个坐标取均值。* 设$X'$为$X$的前$n$个坐标，记其分布为$\mathbb{P}'$。固定$\omega$，并令$q = \mathbb{P}'(B)$和$p(\omega) = \mathbb{P}'(A_\omega)$。由@thm:fub-tonelli，函数$p$是可测的，且$\mathbb{P}(A) = \mathbb{E} \, p(X_{n+1}) \le q$，所以$q > 0$。我们证明
$$ I(\omega) := \mathbb{E} \exp\Big( \frac{d_T((X', \omega), A)^2}4 \Big) \le \frac1q \Big( 2 - \frac{p(\omega)}q \Big) . $$ {#eq:tcd-section}
若$p(\omega) = 0$，则由@eq:tcd-step，取$\lambda = 0$，再加上对$B$的假设，得到$I(\omega) \le e^{1/4}/q \le 2/q$。设$p(\omega) > 0$，且$0 < \lambda < 1$。由@eq:tcd-step和Hölder不等式（@thm:lsp-holder），取指数$\frac1\lambda$和$\frac1{1-\lambda}$，
$$ I(\omega) \le e^{(1-\lambda)^2/4} \Big( \mathbb{E} \, e^{d_T(X', A_\omega)^2/4} \Big)^\lambda \Big( \mathbb{E} \, e^{d_T(X', B)^2/4} \Big)^{1-\lambda} \le e^{(1-\lambda)^2/4} \, p(\omega)^{-\lambda} \, q^{-(1-\lambda)} . $$
对$\lambda = 0$和$\lambda = 1$，同样的界无需Hölder不等式即成立。右端为$\frac1q r^{-\lambda} e^{(1-\lambda)^2/4}$，其中$r = p(\omega)/q \in (0, 1]$。现在@lem:tcd-exponent给出@eq:tcd-section。

*对最后一个坐标取均值。* 变量$X_{n+1}$与$X'$相互独立。由@thm:fub-tonelli，$I(X_{n+1})$的均值就是定理中的均值。令$r = \mathbb{P}(A)/q$。则
$$ \mathbb{P}(A) \, \mathbb{E} \exp\Big( \frac{d_T(X, A)^2}4 \Big) \le \frac{\mathbb{P}(A)}q \Big( 2 - \frac{\mathbb{P}(A)}q \Big) = r(2 - r) \le 1 . $$
:::

## 所有博雷尔集

不等式的另一种形式避免了所有关于可测距离的问题。

::: corollary cor:tcd-borel (两个相距的集合) {lean="none: rests on thm:tcd-talagrand"}
设$A, B \subseteq S$为博雷尔集，设$A \ne \emptyset$，且设$t \ge 0$。若对每个$x \in B$都有$d_T(x, A) \ge t$，则
$$ \mathbb{P}(A) \, \mathbb{P}(B) \le e^{-t^2/4} . $$ {#eq:tcd-borel}
:::

::: proof
设$\mathbb{P}(A) > 0$，且设$0 < \delta < \mathbb{P}(A)$。$X$的分布是$\mathbb{R}^{nd}$上的博雷尔测度，总质量为$1$，所以由@thm:rmk-regular，存在紧集$K \subseteq A$使$\mathbb{P}(K) \ge \mathbb{P}(A) - \delta$。对$x \in B$，有$d_T(x, K) \ge d_T(x, A) \ge t$。因此@thm:tcd-talagrand和马尔可夫不等式给出$\mathbb{P}(K) \, \mathbb{P}(B) \le e^{-t^2/4}$。令$\delta \to 0$。
:::

当$\mathbb{P}(A) = \frac12$时，这就是$\mathbb{P}(B) \le 2e^{-t^2/4}$，对$t \ge 4.61$而言低于$1$%。

::: remark rem:tcd-general (其他乘积)
塔拉格兰证明了@eq:tcd-talagrand，其中把闭集$S_i$换成任意概率空间，并把$A$换成乘积中的每个可测集［@talagrand1995，第4.1节］。在那里$d_T(\cdot, A)$不必可测，均值换成上积分。
:::

::: check chk:tcd-inequality
1. 证明在哪里用到了坐标独立的假设？
2. 为什么证明不对每个$\omega$取$\lambda = 1$，也不取$\lambda = 0$？
:::

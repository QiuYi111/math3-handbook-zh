---
title: 同伦不变性与庞加莱引理
---

在去心平面中，一个绕原点一圈的闭合曲线可以连续移动到单位圆上，且不穿过原点。$1$形式的闭合积分在此移动过程中保持不变，因为这些曲线之间形成一个带状区域，斯托克斯定理适用于该带状区域（@exr:df-annulus）。@fig:drc-homotopy展示了两条这样的曲线以及它们之间的带状区域。本节证明一般命题：光滑同伦映射在德拉姆上同调上诱导相同的映射。

::: figure fig:drc-homotopy {fig=g4-drc-homotopy width=1.0}
去心平面中的同伦。(a) 单位圆，以及另一条绕原点一圈的闭曲线，二者由光滑同伦$H(\cdot, t)$连接，图中有$t$的五个时刻。(b) 柱面$S^1 \times [0, 1]$，$H$定义在其上，图中画出了它的两个边界圆。闭$1$-形式$H^*\omega$在柱面上是闭形式，斯托克斯定理给出两个圆上相同的积分。
:::

## 同伦算子

设$M$是一个流形，设$i_t \colon M \to M \times \mathbb{R}$是映射$i_t(p) = (p, t)$。设$\partial_t$是$M \times \mathbb{R}$上沿$\mathbb{R}$因子的向量场。其流为$\theta_s(p, t) = (p, t + s)$，且$i_{t+s} = \theta_s \circ i_t$。

::: definition def:drc-homotopy-operator (同伦算子) {lean="none: this library has no homotopy operator yet"}
**同伦算子**$M$定义为线性映射$K \colon \Omega^k(M \times \mathbb{R}) \to \Omega^{k-1}(M)$（其中$k \ge 1$），由下式给出：
$$ K\omega = \int_0^1 i_t^* \big( i_{\partial_t} \omega \big) \, dt . $$ {#eq:drc-homotopy-operator}
对于$k = 0$，我们令$K\omega = 0$。
:::

积分是逐点进行的：在$p \in M$处，对切向量$v_1, \dots, v_{k-1}$，$K\omega$的值为$\int_0^1 \omega_{(p, t)}(\partial_t, v_1, \dots, v_{k-1}) \, dt$。被积函数关于$(p, t)$光滑，所以$K\omega$是光滑形式。在$M$的局部坐标$x$下，写出$\omega = \sum_I a_I \, dx^I + \sum_J b_J \, dt \wedge dx^J$。则$K\omega = \sum_J \big( \int_0^1 b_J(x, t) \, dt \big) dx^J$。

::: lemma lem:drc-homotopy-formula (同伦公式) {lean="none: the statement uses the exterior derivative on a manifold, which this library has not defined yet"}
对$M \times \mathbb{R}$上的每个$k$-形式$\omega$，
$$ i_1^*\omega - i_0^*\omega = d(K\omega) + K(d\omega) . $$ {#eq:drc-homotopy-formula}
:::

::: proof
由$i_{t+s} = \theta_s \circ i_t$得$i_{t+s}^*\omega = i_t^*(\theta_s^*\omega)$。在$s = 0$处求导。$\theta_s^*\omega$在$s = 0$处的导数是李导数$\mathcal{L}_{\partial_t}\omega$（@def:tlie-lie-derivative），所以$\frac{d}{dt} i_t^*\omega = i_t^*(\mathcal{L}_{\partial_t}\omega)$。卡当公式@eq:dfm-cartan给出
$$ \frac{d}{dt} i_t^*\omega = i_t^* \, d(i_{\partial_t}\omega) + i_t^* \, i_{\partial_t}(d\omega) = d\big( i_t^* i_{\partial_t}\omega \big) + i_t^* i_{\partial_t}(d\omega) . $$
从$t = 0$到$t = 1$积分。由逐点应用的微积分基本定理，左边的积分为$i_1^*\omega - i_0^*\omega$。右边，$d$可与对$t$的积分交换次序，因为在坐标下$d$只对$x$中的系数求导，所以可在积分号下求导。这给出@eq:drc-homotopy-formula。
:::

## 同伦不变性

回想一下：从$F$到$G$的光滑同伦是光滑映射$H \colon M \times \mathbb{R} \to N$，满足$H \circ i_0 = F$和$H \circ i_1 = G$（@def:pou-smooth-homotopy）。

::: theorem thm:drc-homotopy-invariance (同伦不变性) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
设$F, G \colon M \to N$光滑同伦。则对每个$k$，$F^* = G^*$作为映射$H^k(N) \to H^k(M)$成立。
:::

::: proof
设$H$是从$F$到$G$的光滑同伦，$\omega$是$N$上的闭$k$-形式。则$H^*\omega$是$M \times \mathbb{R}$上的闭形式。由@eq:drc-homotopy-formula，
$$ G^*\omega - F^*\omega = i_1^* H^*\omega - i_0^* H^*\omega = d\big( K H^*\omega \big) + K\big( H^* d\omega \big) = d\big( K H^*\omega \big) . $$
所以$G^*\omega$和$F^*\omega$上同调。
:::

该定理是**de Rham上同调的同伦不变性**。若存在一个光滑映射$F \colon M \to N$，使得存在另一个光滑映射$G \colon N \to M$，且$G \circ F$与$\mathrm{id}_M$在光滑意义下同伦，$F \circ G$与$\mathrm{id}_N$在光滑意义下同伦，则$F^* \circ G^* = \mathrm{id}$与$G^* \circ F^* = \mathrm{id}$相等，因此$F^*$在每一维上都是同构。同伦等价的流形具有同构的de Rham上同调群，即使它们的维度不同。

::: example ex:drc-punctured (去心空间)
设$\iota \colon S^{n-1} \to \mathbb{R}^n \setminus \{0\}$为包含映射，$r(x) = x/|x|$。则$r \circ \iota = \mathrm{id}$，且由$H(x, t) = (1 - h(t)) \, x/|x| + h(t) \, x$知$\iota \circ r$与恒等映射光滑同伦，其中$h$是@eq:pou-step中的光滑阶梯函数。这个同伦永远不等于$0$，因为$h(t) \in [0, 1]$使它成为$x$的正倍数。所以
$$ H^k(\mathbb{R}^n \setminus \{0\}) \cong H^k(S^{n-1}) \quad \text{for each } k . $$ {#eq:drc-punctured}
当$n = 2$时，$H^1(\mathbb{R}^2 \setminus \{0\}) \cong H^1(S^1) \cong \mathbb{R}$，由角度形式的类张成。环域$1 < |x| < 2$的@exr:df-annulus由相同的同伦给出，因此与它相同。
:::

## 庞加莱引理

如果对每个$x \in U$和每个$t \in [0, 1]$都有$tx \in U$，则称集合$U \subseteq \mathbb{R}^n$关于$0$是星形的。以$0$为中心的球、包含$0$的凸集、顶点为$0$的锥都是星形的。环域不是星形的。@fig:drc-star画出了同伦算子进行积分的射线。

::: figure fig:drc-star {fig=g4-drc-star width=1.0}
庞加莱引理。(a) $\mathbb{R}^2$中一个不是凸集的星形开集，图中画出了从中心$0$到若干点的线段。闭$1$-形式的原函数$f(x) = \int_0^1 \omega_{tx}(x) \, dt$沿这些线段积分。(b) 环域不是星形的：从$0$到某点的线段不在集合中，环域上的角度形式没有原函数。
:::

::: theorem thm:drc-poincare-lemma (庞加莱引理) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
设$U \subseteq \mathbb{R}^n$是关于$0$的星形开集。则$H^0(U) \cong \mathbb{R}$，且对$k \ge 1$有$H^k(U) = 0$。
:::

::: proof
设$h$是@eq:pou-step中的光滑阶梯函数，满足：当$t \le 0$时$h(t) = 0$，当$t \ge 1$时$h(t) = 1$，且取值在$[0, 1]$中。映射$H(x, t) = h(t) \, x$把$U \times \mathbb{R}$映入$U$，因为$U$是星形的。它是从常值映射$c(x) = 0$到恒等映射的光滑同伦。映射$c$经过单点流形$\{0\}$分解，而单点没有正次数的形式。所以对每个满足$k \ge 1$的$k$-形式$\omega$，有$c^*\omega = 0$。由@thm:drc-homotopy-invariance，$U$上每个满足$k \ge 1$的闭$k$-形式$\omega$都满足$[\omega] = \mathrm{id}^*[\omega] = c^*[\omega] = 0$。在次数$0$时，$U$是连通的，因为它是经过$0$的线段的并，于是可用@prop:drc-h0。
:::

这个证明给出了显式的原函数$\omega = d(KH^*\omega)$。对闭$1$-形式$\omega = \sum_i a_i \, dx^i$，有$H^*\omega = \sum_i a_i(h(t)x) \big( h(t) \, dx^i + h'(t) \, x^i \, dt \big)$，作代换$s = h(t)$得
$$ KH^*\omega = \int_0^1 \sum_{i=1}^n a_i(h(t) x) \, x^i \, h'(t) \, dt = \int_0^1 \sum_{i=1}^n a_i(s x) \, x^i \, ds . $$ {#eq:drc-ray-primitive}
这是$\omega$沿从$0$到$x$的线段的线积分。在每个次数$k$上作同样的代换，就把$KH^*\omega$变成 N2 中的锥算子。所以@thm:drc-poincare-lemma证明了 N2 的@thm:poincare-lemma-forms，而 N2 只是陈述了它，没有给出证明。流形的每一点都有一个到某个球的坐标卡，所以每个正次数的闭形式在每一点附近都是恰当的。de Rham 群衡量的是局部原函数无法粘合的程度。

::: check chk:drc-homotopy
1. 求每个$k$对应的$H^k(\mathbb{R}^n)$，以及开球的$H^k$。
2. 证明$\mathbb{R}^3 \setminus \{0\}$和$S^2$有相同的 de Rham 群。哪个形式在$\mathbb{R}^3 \setminus \{0\}$上限制为$S^2$的面积形式？
3. 计算 $K$ 在 $2$-形式 $\omega = t \, dt \wedge dx$ 上于 $\mathbb{R} \times \mathbb{R}$ 的值，其中 $M = \mathbb{R}$ 和坐标 $x$。
:::

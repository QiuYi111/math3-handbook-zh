---
title: 完备场
---

球面上的旋转可以一直进行下去，而$x^2 \, \partial/\partial x$的曲线会终止。这种差别是场本身的性质。

::: definition def:vff-complete (完备场)
$M$上的光滑向量场$X$称为**完备向量场**，是指它的每条最大积分曲线都在整个$\mathbb{R}$上有定义，也就是说，$\mathcal{D} = \mathbb{R} \times M$。
:::

::: lean def:vff-complete
:::

@sec:vff-fields中的场$S^1$、$S^2$、$T^2$和$S^3$都是完备的，因为我们已经找到了它们在$\mathbb{R}$上的曲线。但$\mathbb{R}$上的场$x^2 \, \partial/\partial x$不完备；$(0, 1)$上的$\partial/\partial x$也不完备，而同一个公式在$\mathbb{R}$上却给出完备的场。可见，场是否完备，既取决于公式，也取决于流形。

## 具有紧支集的场

场$X$的支集是使$X_p \ne 0$的点集的闭包。

::: lemma lem:vff-uniform-time (一致的时间) {lean="none: the statement uses the maximal flow of a vector field, which this library has not defined yet"}
设$K \subseteq M$是紧集。存在$\varepsilon > 0$，使得$(-\varepsilon, \varepsilon) \times K \subseteq \mathcal{D}$成立。
:::

::: proof
由@thm:vff-fundamental-flows可知，$\mathcal{D}$是开集，且包含$\{0\} \times K$。因此每个$p \in K$在$\mathcal{D}$中都有一个邻域$(-\varepsilon_p, \varepsilon_p) \times U_p$。有限多个$U_p$覆盖了$K$。令$\varepsilon$为这些$\varepsilon_p$中的最小值。
:::

::: theorem thm:vff-compact-complete (紧支集带来完备性) {lean="none: this library has not stated it yet"}
具有紧支集的光滑向量场是完备的。特别地，每一个紧致流形上的光滑向量场都是完备的。
:::

::: proof
设$K$为$X$的支集，从@lem:vff-uniform-time中取$\varepsilon$。对于满足$p \notin K$的点，有$X_p = 0$，而停在$p$的常值曲线是$\mathbb{R}$上的积分曲线。因此$(-\varepsilon, \varepsilon) \times M \subseteq \mathcal{D}$：每一条最大积分曲线都在其起点的某个邻域内定义在时间区间$|t| < \varepsilon$上。

假设$J_p = (a, b)$，且$b < \infty$。取$s \in J_p$满足$s > b - \varepsilon$，并令$q = \theta_s(p)$。由@lem:vff-group-law可知$J_q = J_p - s$，其右端点为$b - s < \varepsilon$。但$J_q \supseteq (-\varepsilon, \varepsilon)$。这是矛盾，所以$b = \infty$。同理可得$a = -\infty$。
:::

证明还告诉我们更多。如果一条最大积分曲线在有限处终止，那么它在靠近该端点时不可能停留在某个紧集内。

::: proposition prop:vff-escape (逃逸引理) {lean="none: this library has not stated it yet"}
设$\gamma \colon J \to M$是光滑场$X$的一条最大积分曲线，并设$b = \sup J < \infty$。那么对每个紧集$K \subseteq M$，存在$t_0 \in J$，使得当$t_0 < t < b$时，有$\gamma(t) \notin K$。
:::

::: proof
取 $\varepsilon$ 减去 $K$ 得 @lem:vff-uniform-time。若 $\gamma(s) \in K$ 对某个 $s \in J$ 成立且满足 $s > b - \varepsilon$，则经过 $q = \gamma(s)$ 的曲线在 $|t| < \varepsilon$ 上有定义。由 @lem:vff-group-law、$J - s = J_q \supseteq (-\varepsilon, \varepsilon)$，可知 $J \supseteq (s - \varepsilon, s + \varepsilon)$。由于 $s + \varepsilon > b = \sup J$，这为假。因此，任何 $t_0 \in J$ 满足 $t_0 > b - \varepsilon$ 均可成立。
:::

对于$x^2 \, \partial/\partial x$而言，逃逸在@fig:vff-escape中可见：经过$x_0 > 0$的曲线在时间$1/x_0$之前离开每个区间$[-R, R]$。在$(0, 1)$上，场$\partial/\partial x$也发生逃逸，趋向于缺失的终点$1$。紧致流形上的曲线无处可逃，这又是@thm:vff-compact-complete的一个证明。

该定理的应用不仅限于紧致流形。将任意场$X$乘以一个光滑且具有紧支集的函数$\beta$。所得场$\beta X$是完备的，且在$\beta = 1$处附近，其曲线就是$X$的曲线。借助@lem:tgt-bump的截断函数，许多关于流的局部问题可以转化为关于完备流的问题。

## 一参数群

完备场的流是一个光滑映射$\theta \colon \mathbb{R} \times M \to M$，满足
$$ \theta_0 = \mathrm{id}_M , \qquad \theta_s \circ \theta_t = \theta_{s + t} \quad \text{for all } s, t \in \mathbb{R} . $$ {#eq:vff-one-parameter}
每一个$\theta_t$都是$M$的一个微分同胚，其逆映射为$\theta_{-t}$。具有性质@eq:vff-one-parameter的光滑映射$\theta \colon \mathbb{R} \times M \to M$称为$M$上的一个**一参数微分同胚群**。因此，$t \mapsto \theta_t$是从加法群$\mathbb{R}$到$M$上微分同胚群的同态。

::: proposition prop:vff-one-parameter (一参数群就是流) {lean="none: this library has not stated it yet"}
设$\theta$是$M$上的一参数微分同胚群。定义$X_p = \frac{d}{dt}\big|_{t = 0} \theta_t(p)$，即曲线$t \mapsto \theta_t(p)$在$0$处的速度。那么$X$是光滑的完备向量场，并且$\theta$是它的流。
:::

::: proof
在坐标图中，$X_p$的分量是光滑映射$\theta$在坐标下对$t$在$t = 0$处取的偏导数，所以这些分量作为$p$的函数是光滑的。固定$p$和$t$，由@eq:vff-one-parameter得$\theta_{t + s}(p) = \theta_s(\theta_t(p))$。对$s$在$s = 0$处求导，左边得到曲线$t \mapsto \theta_t(p)$在$t$处的速度，右边得到$X_{\theta_t(p)}$。因此这条曲线是$X$在$\mathbb{R}$上从$p$出发的积分曲线。它还是最大的，并且就是$\gamma_p$。
:::

因此，完备场与微分同胚的一参数群是同一回事。李把场$X$称为该群的无穷小变换。@ex:vff-sphere-flow的旋转$R_t$构成一个$S^2$的一参数群，对应的场是$Z$。$T^2$上的克罗内克流，是角度平移$(t, \alpha t)$构成的群。在$S^{2n - 1}$上，场@eq:vff-odd-field的流在复坐标下是一参数群$\theta_t(z) = e^{it} z$。

::: check chk:vff-complete
1. $\mathbb{R}$上的场$(1 + x^2) \, \partial/\partial x$完备吗？求过$0$的曲线。
2. $x \, \partial/\partial x$在$\mathbb{R}$上是否完备？在$(0, \infty)$上是否完备？在$(0, 1)$上是否完备？
3. 证明$\theta_t(x) = e^t x$是$\mathbb{R}$上的一参数群，并求出它的场。
:::

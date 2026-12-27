---
title: 离开每一个紧集
---

极大区间$(\omega_-, \omega_+)$结束只有两种可能。要么解趋于无穷，像$1/(1 - t)$在$t = 1$处那样；要么图像撞到$U$的边界，像$y' = -t/y$在（半平面$y > 0$上的）解到达$y = 0$时那样。本节证明没有第三种可能。极大解不能在$U$的内部停下：它的图像会离开$U$中的每一个紧集，而且不再回来。

## 定理

设紧集$K \subseteq U$、$\delta > 0$。记$K_\delta$为所有这样的点$(s, \mathbf{y})$：$|s - t| \le \delta$且$\lVert \mathbf{y} - \mathbf{x} \rVert \le \delta$，其中$(t, \mathbf{x}) \in K$取某个值。函数$(t, \mathbf{x}) \mapsto \max(|t|, \lVert \mathbf{x} \rVert)$是$\mathbb{R} \times \mathbb{R}^n$上的一个范数，而$K_\delta$是到$K$的距离不超过$\delta$的点的集合。集合$U$的补集是闭集，且与$K$不相交，因此它到$K$的距离为正（@cor:mcont-nearest-point）。所以对足够小的$\delta > 0$，$K_\delta \subseteq U$。集合$K_\delta$闭且有界，所以是紧集。

::: theorem thm:exu-blowup (最大解会离开每一个紧集)
设$\mathbf{f}$在$U$上连续，且关于$\mathbf{x}$局部利普希茨；设$\mathbf{x}$是$(\omega_-, \omega_+)$上的极大解。则对每个紧集$K \subseteq U$，存在$t_K < \omega_+$，使得对一切$t \in (t_K, \omega_+)$都有$(t, \mathbf{x}(t)) \notin K$。在$\omega_-$处结论同样成立。
:::

::: proof
若$\omega_+ = \infty$，取$t_K$大于$K$中各点的时间。令$\omega_+ < \infty$。取$\delta > 0$满足$K_\delta \subseteq U$，设$M > 0$为$\lVert \mathbf{f} \rVert$在$K_\delta$上的一个界，再令$h = \min(\delta, \delta/M)$。

对每个点$(s, \boldsymbol{\xi}) \in K$，盒子$[s - \delta, s + \delta] \times \bar B(\boldsymbol{\xi}, \delta)$都含于$K_\delta$。所以@thm:exu-picard-lindelof在取$a = r = \delta$和界$M$时，给出经过$(s, \boldsymbol{\xi})$、定义在$[s - h, s + h]$上的一个解。$h$的长度对$K$中的所有点都相同。

假设结论不成立。那么有些时间$t$可以任意接近$\omega_+$，且满足$(t, \mathbf{x}(t)) \in K$。取其中一个满足$t > \omega_+ - h$的。经过$\mathbf{y}$、定义在$[t - h, t + h]$上的解在$(t, \mathbf{x}(t))$处与$\mathbf{x}$相通，且在$t$处取值相同。由@lem:exu-gluing，把它们拼接可得$(\omega_-, \omega_+) \cup [t, t + h]$上的一个解，且$t + h > \omega_+$。这与$\mathbf{x}$的极大性矛盾。$\omega_-$端同理，只需把解换到$[s - h, s]$上。
:::

证明还给出了比结论更多的信息：若一个解在时刻$K$处于$t$中，那么它至少能延续到$t + h$，其中$h$只依赖于$K$。@fig:exu-maximal展示了两种离开方式：（a）图定义域是半平面，图像撞到其边界；（b）图定义域是整个平面，解趋于无穷。

::: figure fig:exu-maximal {fig=n4-exu-maximal panels=2 cols=2 width=1.0}
(a) $y' = -t/y$在$y > 0$上满足$y(0) = 2$的最大解$y = \sqrt{4 - t^2}$，其最大存在区间为$(-2, 2)$。它离开紧致矩形$K$（虚线），进入定义域的边界$y = 0$，那里右端项没有定义。(b) $y' = 1 + y^2$在$(-\pi/2, \pi/2)$上满足$y(0) = 0$的最大解$y = \tan t$。它通过趋于无穷而离开平面上的每个紧集，并具有渐近线$t = \pm\pi/2$（虚线）。
:::

## 条带上的爆破

当$U$是条带$J \times \mathbb{R}^n$时，解在有限时间内可能到达的唯一边界是无穷远。

::: corollary cor:exu-blowup-strip (条带上的爆破)
设 $U = (\alpha, \beta) \times \mathbb{R}^n$，其中 $-\infty \le \alpha < \beta \le \infty$，并设 $\mathbf{x}$ 是在 $(\omega_-, \omega_+)$ 上的最大解。若 $\omega_+ < \beta$，则当 $t \to \omega_+$ 时 $\lVert \mathbf{x}(t) \rVert \to \infty$。若 $\omega_- > \alpha$，则当 $t \to \omega_-$ 时 $\lVert \mathbf{x}(t) \rVert \to \infty$。
:::

::: proof
设 $\omega_+ < \beta$，$t_0 \in (\omega_-, \omega_+)$，并设 $R > 0$。集合 $K = [t_0, \omega_+] \times \bar B(\mathbf{0}, R)$ 是紧集。由于 $\alpha < t_0$ 和 $\omega_+ < \beta$，它位于 $U$ 中。由 @thm:exu-blowup，当 $t$ 接近 $\omega_+$ 时，$(t, \mathbf{x}(t)) \notin K$。对于这样的 $t$，该时间落在 $[t_0, \omega_+]$ 中，因此 $\lVert \mathbf{x}(t) \rVert > R$。
:::

所以解不仅会变得无界，它的范数还趋于无穷大。当 $\omega_+ < \infty$ 且 $t \to \omega_+$ 时 $\lVert \mathbf{x}(t) \rVert \to \infty$，我们说解在有限时间内爆破，并称这为**有限时间爆破**。对于满足 $y(0) = c > 0$ 的 $y' = y^2$，爆破时间是 $1/c$。初始值越大，爆破越早，如 @fig:exu-opening 所示。

::: example ex:exu-cubic-damping (过去的爆破)
方程 $x' = -x^3$ 在 $U = \mathbb{R}^2$ 上的解为 $x = x_0/\sqrt{1 + 2x_0^2 t}$，满足 $x(0) = x_0 \ne 0$。最大区间是 $(-1/(2x_0^2), \infty)$。时间向前推进时，解衰减到 $0$；向后回溯时，解在 $t = -1/(2x_0^2)$ 处发散。第一章的相线只能看到衰减：它只显示指向 $0$ 的箭头，看不到解到达那里所需的时间。
:::

::: example ex:exu-riccati-blowup (贯穿全章的示例发生爆破)
我们来证明第一章中的结论：从反漏斗经由 $\beta(t) = \sqrt{t + 1}$ 离开的 $y' = y^2 - t$ 的解，会在有限时间内趋于无穷。

首先，到达点 $(t_1, b)$ 且满足 $b \ge 1$、 $b^2 \ge 2t_1 + 4$ 的解，会在 $t_1 + 2/b$ 之前爆破。当 $y \ge b$ 且 $t_1 \le t \le t_1 + 2/b$ 时，我们有 $t \le t_1 + 2 \le b^2/2 \le y^2/2$，所以 $y' \ge y^2/2 > 0$。因此 $y$ 在这个区间上递增，并且始终大于 $b$，于是 $(1/y)' = -y'/y^2 \le -\tfrac12$。接着 $1/y(t) \le 1/b - (t - t_1)/2$，而右端在 $t_1 + 2/b$ 处为 $0$。正解不可能到达这个时刻，所以 $\omega_+ \le t_1 + 2/b$；再由 @cor:exu-blowup-strip 得 $y \to \infty$。

现在设一个解在时刻 $t_0$ 向上穿过 $\beta$。由 @prop:foe-fences 可知它始终位于 $\beta$ 之上，因此对 $t \ge t_0$ 有 $y \ge \sqrt{t + 1}$ 且 $y' = y^2 - t \ge 1$。若 $\omega_+ < \infty$，由 @cor:exu-blowup-strip 即得结论。否则对所有 $t \ge t_0$ 都有 $y(t) \ge t - t_0$；当 $t$ 足够大时，这给出 $y(t) \ge 1$ 和 $y(t)^2 \ge (t - t_0)^2 \ge 2t + 4$。由第一部分，解会爆破，所以两种情形下都有 $\omega_+ < \infty$。
:::

## 整体存在性

该定理将全局存在性问题转化为一个有界性问题。若一个解在条带区域内保持有界，则它不会离开紧集，因此只要条带存在，该解就存在。最简单的有界条件是对$\mathbf{f}$施加增长限制。

::: proposition prop:exu-linear-growth (线性增长的向量场)
设$\mathbf{f}$在$\mathbf{x}$上关于$U = (\alpha, \beta) \times \mathbb{R}^n$连续且局部利普希茨连续，且存在定义在$(\alpha, \beta)$上的连续函数$a, b \ge 0$，
$$ \lVert \mathbf{f}(t, \mathbf{x}) \rVert \le a(t) + b(t) \lVert \mathbf{x} \rVert \qquad \text{for all } (t, \mathbf{x}) \in U . $$ {#eq:exu-linear-growth}
那么每一个最大解都在整个$(\alpha, \beta)$上存在。
:::

::: proof
设 $\mathbf{x}$ 是在 $(\omega_-, \omega_+)$ 上的最大解，满足 $\mathbf{x}(t_0) = \mathbf{x}_0$，并假设 $\omega_+ < \beta$。在紧区间 $[t_0, \omega_+]$ 上，函数 $a$ 和 $b$ 的最大值分别为 $A$ 和 $B$。当 $t_0 \le t < \omega_+$ 时，积分方程给出
$$ \lVert \mathbf{x}(t) \rVert \le \lVert \mathbf{x}_0 \rVert + \int_{t_0}^t \big( A + B \lVert \mathbf{x}(s) \rVert \big) \, ds \le \lVert \mathbf{x}_0 \rVert + A(\omega_+ - t_0) + B \int_{t_0}^t \lVert \mathbf{x}(s) \rVert \, ds . $$
对于每一个$c \in (t_0, \omega_+)$，在$[t_0, c]$上应用格罗滕瓦尔不等式得到$\lVert \mathbf{x}(t) \rVert \le \big( \lVert \mathbf{x}_0 \rVert + A(\omega_+ - t_0) \big) e^{B(\omega_+ - t_0)}$。该界与$c$无关，因此$\mathbf{x}$在$[t_0, \omega_+)$上有界。这与@cor:exu-blowup-strip矛盾。终点$\omega_-$相同。
:::

线性系统 $\mathbf{x}' = A(t)\mathbf{x} + \mathbf{b}(t)$ 满足 @eq:exu-linear-growth，其中 $a = \lVert \mathbf{b} \rVert$，$b = \lVert A \rVert$，因此它们的解在系数的整个区间上存在。导数 $D_{\mathbf{x}}\mathbf{f}$ 有界的向量场也如此，例如单摆，因为此时 $\lVert \mathbf{f}(t, \mathbf{x}) \rVert \le \lVert \mathbf{f}(t, \mathbf{0}) \rVert + L \lVert \mathbf{x} \rVert$。增长快于线性时，解可能爆破，也可能不爆破：时间向前推进时，$x' = x^2$ 爆破而 $x' = -x^3$ 不爆破。由方程本身导出的界，例如守恒能量，往往比 $\mathbf{f}$ 上的界更有效。@sec:exu-time-change 给出了一个例子。

::: check chk:exu-blowup
1. $x' = x \cos x + \sin t$的每一个解是否在整个$\mathbb{R}$上都存在？
2. 求满足 $y(0) = 1$ 的 $y' = y^3$ 的解的最大区间，并求 $y$ 在右端点处的极限。
3. 在条带 $\mathbb{R} \times \mathbb{R}^n$ 上的最大解在 $[0, \omega_+)$ 上有界。关于 $\omega_+$，你能说什么？
:::

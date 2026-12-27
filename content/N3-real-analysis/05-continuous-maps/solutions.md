---
title: 答案与解法
---

## 自测

::: answer chk:mcont-continuity
1. 映射$(x, y) \mapsto x$和$(x, y) \mapsto y$由@ex:mcont-coordinates可知是连续的，因此乘积$x^2 y$和$xy$由@prop:mcont-composition可知是连续的。正弦函数在$\mathbb{R}$上连续，所以$\sin(xy)$是连续映射的复合，差值也是连续的。
2. 取 $x_n = -1/n$。则 $x_n \to 0$ 且 $f(x_n) = 0$，而 $f(0) = 1$。$\mathbb{Z}$ 中每个点在 $\mathbb{Z}$ 中都是孤立的，因此 $\mathbb{Z}$ 上的每个映射都是连续的，特别地，$f$ 的限制也是连续的。
3. 对每个$t$，我们有$f(t) \le g(t) + d_\infty(f, g) \le \max g + d_\infty(f, g)$，所以$\max f \le \max g + d_\infty(f, g)$。将$f$和$g$互换，得到$|\max f - \max g| \le d_\infty(f, g)$，且$\delta = \varepsilon$成立。
:::

::: answer chk:mcont-open-preimage
1. 这个集合是$\{ 1 \}$在$x + y + z$下的原像与$[0, \infty)$在三个坐标下的原像的交集。由@thm:mcont-open-preimage可知这四个集合是闭集，它们的交集也是闭集。
2. 取$f = \sin$和$F = \{ 0 \}$。原像是$\pi$的倍数组成的集合，该集合无界。
3. 是的，两者都成立。由@ex:mcont-integral可知，积分$I$在$d_1$和$d_\infty$下都连续，且该集合是开集$(0, \infty)$的原像。
:::

::: answer chk:mcont-homeomorphisms
1. 映射$x \mapsto 1/x$是从$(0, 1)$到$(1, \infty)$的连续双射，且它等于自身的反函数。指数映射将$\mathbb{R}$映到$(0, \infty)$上，其连续反函数为$\log$。
2. 映射$f(x) = x^3$连续且递增，并将$\mathbb{R}$映到$\mathbb{R}$上。其反函数，即立方根，由@thm:continuous-inverse可知是连续的。函数$d(x, y) = |f(x) - f(y)|$是一个度量，因为$f$是单射，且$f$是从$(\mathbb{R}, d)$到$(\mathbb{R}, |x - y|)$的等距映射。因此，$d$-开集是通常开集在$f$下的原像。由于$f$对通常度量而言是同胚，这些就是通常的开集。
3. 同胚是双射，因此与有限空间同胚的空间是有限的，与可数空间同胚的空间是可数的。每个球都是有限集这一性质不是拓扑性质。空间$\mathbb{Z}$和$\{ 1/n : n \ge 1 \}$中只有孤立点，因此其中每个集合都是开集，且它们之间的每个双射都是同胚。在$\mathbb{Z}$中，每个球都是有限的，而第二个空间中的球$B(1, 1)$包含其所有点。
:::

::: answer chk:mcont-compact
1. 由柯西-施瓦茨不等式可知，在圆盘上有$|x + y| \le \sqrt 2 \sqrt{x^2 + y^2} \le \sqrt 2$。因此最大值为$\sqrt 2$，在$(1/\sqrt 2, 1/\sqrt 2)$处取得；最小值为$-\sqrt 2$，在$(-1/\sqrt 2, -1/\sqrt 2)$处取得。
2. 由@thm:mcont-extreme-value可知，$f$有最小值$c = f(p)$，且$c > 0$。在$(0, 1]$上这不成立：$f(x) = x$为正，下确界为$0$。
3. 设$(t_n)$是$[0, 2\pi)$中的一个序列。它的一个子序列对通常度量收敛于某个$t \in [0, 2\pi]$。若$t < 2\pi$，则它对$d$也收敛于$t$，因为$d(s, t) \le |s - t|$。若$t = 2\pi$，则沿该子序列有$d(t_n, 0) = 2\pi - t_n \to 0$。所以该空间是序列紧的。映射$f$是到$S$的双射，且$|f(s) - f(t)| \le d(s, t)$，因为弦长不超过弧长。由@thm:mcont-compact-bijection可知它是同胚。
:::

::: answer chk:mcont-uniform
1. 对于$x, y \ge 1$，有$|1/x - 1/y| = |x - y|/(xy) \le |x - y|$，所以$L = 1$是利普希茨常数，且$f$一致连续。
2. 对于$|x|$，由反三角不等式得$\big||x| - |y|\big| \le |x - y|$，当且仅当$x, y \ge 0$时取等号，所以$\omega(\delta) = \delta$。对于正弦函数，$\sin x - \sin y = 2 \cos\tfrac{x + y}{2} \sin\tfrac{x - y}{2}$。对于$|x - y| \le \delta \le \pi$，其绝对值至多为$2 \sin(\delta/2)$，在$x = \delta/2$、$y = -\delta/2$处取等号。所以$\omega(\delta) = 2 \sin(\delta/2)$。
3. 选择$\delta$对应$\varepsilon = 1$。有限个点$p_1, \dots, p_N$使得$(0, 1)$中的每一个点都在$(0, 1)$的$\delta$范围内。那么$|f(x)| \le \max_k |f(p_k)| + 1$对所有$x$成立。
:::

::: answer chk:mcont-urysohn
1. 这里$d(x, A) = |x|$，且$d(x, B) = |x - 1|$。所以$g(x) = -x/(1 - 2x)$在$(-\infty, 0]$上，$g(x) = x$在$[0, 1]$上，且$g(x) = x/(2x - 1)$在$[1, \infty)$上。
2. 函数$|\sin(\pi x)|$是连续的，它的零点是整数。
3. 函数$f(x, y) = \min(1, |xy|)$连续：在$x$轴上取值为$0$，在双曲线上取值为$1$。这样的$f$不一致连续：点$(n, 0)$和$(n, 1/n)$之间的距离为$1/n$，而$f$在这两点的取值分别为$0$和$1$。
:::

## 练习题

::: solution exr:mcont-epsilon-delta
1. 设$d_\infty((x, y), (a, b)) < \delta$，且$\delta \le 1$。则$|y| \le |b| + 1$，且$|xy - ab| \le |x - a|\, |y| + |a|\, |y - b| < \delta (|a| + |b| + 1)$。所以取$\delta = \min(1, \varepsilon / (|a| + |b| + 1))$即可。
2. 设$|x - a| < \delta \le a/2$。则$x > a/2$，且当$\delta \le a^2\varepsilon/2$时，$|1/x - 1/a| = |x - a|/(xa) < 2\delta/a^2 \le \varepsilon$。
3. 我们有$x \le u + |x - u| \le \max(u, v) + d_\infty$，同理$y \le \max(u, v) + d_\infty$，其中$d_\infty = d_\infty((x, y), (u, v))$。所以$\max(x, y) \le \max(u, v) + d_\infty$，由对称性得$|\max(x, y) - \max(u, v)| \le d_\infty$。
:::

::: solution exr:mcont-evaluation-lipschitz
1. $|f(0) + f(1) - g(0) - g(1)| \le |f(0) - g(0)| + |f(1) - g(1)| \le 2 d_\infty(f, g)$。对于$f = 1$和$g = 0$，两边都是$2$，因此不存在更小的常数。
2. 这是@chk:mcont-continuity的第三部分。
3. $\big|\int f^2 - \int g^2\big| \le \int |f - g|\, |f + g| \le d_\infty(f, g) (d_\infty(f, 0) + d_\infty(g, 0))$。固定$f$，且$d_\infty(f, g) < 1$时，最后一个因子至多为$2 d_\infty(f, 0) + 1$，由此可知在$f$处连续。对于常数$c$和$c + h$，函数值之差为$2ch + h^2$，且当$c$增大时，比值$(2ch + h^2)/h = 2c + h$无界。
:::

::: solution exr:mcont-half-line
1. 映射$x \mapsto x/(1 - x)$在$(0, 1)$上连续且单调递增，两端的极限分别为$0$和$+\infty$。解$y = x/(1 - x)$可得反函数$y \mapsto y/(1 + y)$，该反函数在$(0, \infty)$上连续。
2. 映射$x \mapsto \log(x/(1 - x))$是若干同胚$(0, 1) \to (0, \infty) \to \mathbb{R}$的复合。
3. 映射$x \mapsto x/(1 - |x|)$，其中$|x| = d_2(x, 0)$，在开圆盘上连续。它将从$0$出发的每条射线映到自身，并把长度为$1$的线段拉伸为整条射线，如@ex:mcont-line-homeomorphism所示。逆映射$y \mapsto y/(1 + |y|)$在$\mathbb{R}^2$上连续。
:::

::: solution exr:mcont-distance-continuous
1. 由三角不等式，$d(x, y) \le d(x, x') + d(x', y') + d(y', y)$，所以$d(x, y) - d(x', y') \le d(x, x') + d(y, y')$。将带撇的点与不带撇的点互换，就得到另一种符号下的结论。
2. 若$x_n \to x$和$y_n \to y$，则$d_1((x_n, y_n), (x, y)) \to 0$，且第一部分得出$|d(x_n, y_n) - d(x, y)| \to 0$。
3. 对角线是连续函数$d$在$X \times X$上的零点集，因此由@thm:mcont-open-preimage可知它是闭集。
:::

::: solution exr:mcont-lipschitz-uniform
1. $d(g(f(x)), g(f(y))) \le L_2\, d(f(x), f(y)) \le L_2 L_1\, d(x, y)$.
2. 设$d(f(x), f(y)) \le C d(x, y)^\alpha$，其中$C > 0$。对$\varepsilon > 0$，令$\delta = (\varepsilon/C)^{1/\alpha}$。则当$d(x, y) < \delta$时，可得$d(f(x), f(y)) < C\delta^\alpha = \varepsilon$。
3. 对于$h \ne 0$，有$|f(x + h) - f(x)|/|h| \le C |h|^{\alpha - 1}$，它趋于$0$。因此在每一点$f'(x) = 0$成立，且由中值定理（@thm:mean-value），$f$是常数。
4. 设$D$为距离的上界。对于$\beta < \alpha$，有$d(x, y)^\alpha = d(x, y)^\beta d(x, y)^{\alpha - \beta} \le D^{\alpha - \beta} d(x, y)^\beta$。因此常数$C D^{\alpha - \beta}$以指数$\beta$成立。
:::

::: solution exr:mcont-square-not-uniform
1. 点$n$和$n + 1/n$的距离为$1/n$，且$(n + 1/n)^2 - n^2 = 2 + 1/n^2 > 2$。因此没有$\delta$能满足$\varepsilon = 2$。
2. 对于$[-R, R]$中的$|x - y| = s$，有$|x^2 - y^2| = s\, |x + y| \le s(2R - s)$，等号在$x = R$、$y = R - s$时成立。函数$s(2R - s)$在$s = R$之前递增。因此当$\delta \le R$时$\omega(\delta) = 2R\delta - \delta^2$，当$\delta \ge R$时$\omega(\delta) = R^2$。当$\delta \to 0$时，它趋于$0$。
3. 点$x_n = 1/(2\pi n + \pi/2)$和$y_n = 1/(2\pi n)$彼此接近，而$\sin(1/x_n) - \sin(1/y_n) = 1$。函数$x \sin(1/x)$可延拓为$[0, 1]$上的连续函数，在$0$处取值为$0$，因为$|x \sin(1/x)| \le x$。在紧集$[0, 1]$上，它由@thm:mcont-heine-cantor知一致连续，其限制也一致连续。
4. 由@ex:mcont-powers，在$[0, \infty)$上有$|\sqrt x - \sqrt y| \le |x - y|^{1/2}$，所以$\sqrt x$是以$\tfrac12$为指数的霍尔德连续函数，且一致连续。由@ex:mcont-sqrt-modulus可知，它不是利普希茨函数。
:::

::: solution exr:mcont-closed-graph
1. 设$X \times Y$中的$(x_n, f(x_n)) \to (x, y)$。则$x_n \to x$，所以由连续性得$f(x_n) \to f(x)$，也得$f(x_n) \to y$。极限唯一，故$y = f(x)$，且$(x, y)$在图像上。由@thm:mtop-closed-sequential可知，图像是闭集。
2. 图像由双曲线$xy = 1$和点$(0, 0)$组成。两者都是闭集，因为双曲线是$xy$的等值集。该函数在$0$处不连续，因为$f(1/n) = n$。
3. 设$x_n \to x$。由$Y$的紧致性，$f(x_n)$有子列，该子列再有子列收敛于某个$y$。沿此子列，$(x_n, f(x_n)) \to (x, y)$成立，因此$(x, y)$在闭图像中，且$y = f(x)$成立。若一个序列的每个子列都有子列收敛于$f(x)$，则该序列收敛于$f(x)$。否则存在某个$\varepsilon$和某个子列，使该子列与$f(x)$的距离始终至少为$\varepsilon$。由@prop:mcont-sequential知，$f$连续。
:::

::: solution exr:mcont-pasting
1. 设$F$在$Y$中闭合。则$f^{-1}(F) = (A \cap f^{-1}(F)) \cup (B \cap f^{-1}(F))$。第一个集合在$A$中闭合，因此它是$A \cap C$一个闭集$C$的$X$，且由于$A$是闭合的，它在$X$中也闭合。第二个集合的情况同样成立。两个闭集的并集是闭集。
2. 当$A$和$B$是开集时，同样的论证适用于@thm:mcont-open-preimage中的（2）和开集。
3. 设$A = (-\infty, 0]$和$B = (0, \infty)$，设$f = 0$在$A$上，$f = 1$在$B$上。这些限制是常数，因此是连续的，而$f$在$0$处不连续。
4. 两个公式在$1$处一致，且$[0, 1]$与$[1, 2]$是闭区间。第一部分适用。
:::

::: solution exr:mcont-lean
第一个陈述结合了恒等函数和常数的连续性。第二个和第三个是 Mathlib 的引理。最后一个将连续性改写为`Metric.continuous_iff`：

```lean
example {X : Type*} [MetricSpace X] (p : X) : Continuous fun x : X => dist x p :=
  continuous_id.dist continuous_const

example {X : Type*} [MetricSpace X] : Continuous fun q : X × X => dist q.1 q.2 :=
  continuous_dist

example {X Y : Type*} [MetricSpace X] [MetricSpace Y] {f : X → Y} {K : NNReal}
    (hf : LipschitzWith K f) : Continuous f :=
  hf.continuous

example {X Y : Type*} [MetricSpace X] [MetricSpace Y] {f : X → Y} (hf : Continuous f) :
    ∀ b, ∀ ε > 0, ∃ δ > 0, ∀ a, dist a b < δ → dist (f a) (f b) < ε :=
  Metric.continuous_iff.mp hf
```
:::

::: solution exr:mcont-closed-map
1. 设$F$在紧空间$K$中是闭集。则$F$是紧的（@prop:cpt-closed-subset），所以$f(F)$是紧的（@thm:mcont-compact-image）且闭（@prop:cpt-closed-bounded）。
2. 对于双射$f$及其逆映射$g$，原像$g^{-1}(F)$等于$f(F)$。若$f$是闭集，则闭集在$g$下的原像都是闭集，所以$g$连续。结合第1部分可得@thm:mcont-compact-bijection。
3. 集合$[\pi, 2\pi)$是$[0, 2\pi)$中的闭集，因为它是$[0, 2\pi)$与闭集$[\pi, 2\pi]$的交集。它的像是圆的下半部分，不含点$(1, 0)$。该点是$f(2\pi - 1/n)$的极限点，所以像不是闭集。
4. 双曲线$xy = 1$是闭合的，其投影是$\mathbb{R} \setminus \{ 0 \}$，这不是闭合的。设$K$是紧集，$F$是$\mathbb{R} \times K$中的闭集，且$x_n \to x$包含$(x_n, k_n) \in F$。$(k_n)$的一个子列收敛于某个$k \in K$。沿该子列有$(x_n, k_n) \to (x, k)$，因此$(x, k) \in F$和$x$位于$F$的投影中。
:::

::: solution exr:mcont-heine-cantor-lebesgue
1. 由@thm:mcont-open-preimage知，每个$U_x$都是开集，且包含$x$。
2. 设 $d(y, z) < \delta$。球 $B(y, \delta)$包含 $z$，且位于某个 $U_x$内。因此，$f(y)$和$f(z)$都在 $B(f(x), \varepsilon/2)$内，且 $d(f(y), f(z)) < \varepsilon$。
3. 空间$(0, 1]$不紧致，且第1部分中关于$1/x$的覆盖没有勒贝格数。在$0$附近，集合$U_x$比任何给定的正数$\delta$都小。
:::

::: solution exr:mcont-circle-interval
1. 由于$h$是满射，存在点$a, b \in S$满足$h(a) = 0$和$h(b) = 1$。这些点都不是$p$，并把圆周分成两段弧，其中一段不含$p$。令$\gamma$沿这段弧从$a$到$b$，对应适当的角度$t \mapsto (\cos(\theta_0 + t\theta), \sin(\theta_0 + t\theta))$。
2. 函数$h \circ \gamma$在$[0, 1]$上连续，在$0$处的取值为$0$，在$1$处的取值为$1$。由@thm:intermediate-value，它在某点$t$处的取值为$\tfrac12$。则$h(\gamma(t)) = h(p)$，因为$h$是单射，所以$\gamma(t) = p$。这与弧的选取矛盾。
3. 设$h \colon \mathbb{R}^2 \to \mathbb{R}$是同胚，$p$是一个点，且$c = h(p)$。取$a$和$b$，使$h(a) < c < h(b)$。从$a$到$b$的路径由一段或两段组成，且不经过$p$。沿此路径对$h$用介值定理，得到路径上一点，其值为$c$，即该点为$p$，矛盾。
4. 区间$[0, 1]$是紧致的，而$[0, 1)$不是，因此@prop:mcont-topological适用。设$h \colon [0, 1) \to (0, 1)$是同胚，且$c = h(0)$。$(0, 1)$中有一些点在$c$的两侧，它们分别是$h(a)$和$h(b)$，其中$a, b > 0$。连接$a$与$b$的线段不经过$0$，在其上对$h$用介值定理，与第2部分一样得到矛盾。
:::

::: solution exr:mcont-totally-bounded-image
1. 设$\varepsilon > 0$，由一致连续找$\delta$，对应$\varepsilon$。设$\{ a_1, \dots, a_n \}$是$A$的$\delta$-网，其点取自$A$（@prop:cpt-net-inside）。对$x \in A$，某个$a_i$满足$d(x, a_i) < \delta$，所以$d(f(x), f(a_i)) < \varepsilon$。因此点集$f(a_i)$构成$f(A)$的有限$\varepsilon$-网。
2. 函数$1/x$将紧致集$(0, 1]$映射到$[1, \infty)$，该集合无界。
3. $\mathbb{R}^m$中的有界集由@prop:cpt-rm-totally-bounded知是完全有界的。由第1部分，它的像完全有界，因此有界。
4. 集合$(0, 1)$在$[0, 1]$中稠密，且$\mathbb{R}$完备。由@thm:cmpl-extension，$f$可延拓为$[0, 1]$上的连续函数，且延拓后是一致连续的。
:::

::: solution exr:mcont-distance-compact-closed
1. 由@exr:mcont-distance-continuous和@prop:cpt-product-two，函数$(a, b) \mapsto d(a, b)$在紧空间$K \times L$上连续。由@thm:mcont-extreme-value，它有最小值。
2. 设$r = d(K, F)$，设$F'$为$b \in F$中满足$d(b, K) \le r + 1$的点集。它闭合，因为是$F$与一个闭集的交集，且非空。它有界，因为$K$有界。所以由@thm:cpt-heine-borel及$d(K, F') = r$可知，$F'$是紧集。第一部分给出了这些点。
3. 点$x_n = (1 + 1/n) e^{(n)}$当$m \ne n$时满足$d_2(x_m, x_n) > \sqrt 2$。因此$F = \{ x_n \}$中不同点的序列不会收敛，故$F$是闭集。距离$d_2(0, x_n) = 1 + 1/n$的下确界是$1$，但$F$中没有任何点能达到它。
:::

::: solution exr:mcont-tietze
1. 设$A_- = \{ x \in A : u(x) \le -c/3 \}$和$A_+ = \{ x \in A : u(x) \ge c/3 \}$。它们在$A$中是闭集，因而在$X$中也是闭集，因为$A$是闭集，且两者不相交。若两者都非空，设$g$是@prop:mcont-urysohn上适用于它们的函数，并令$v = (c/3)(2g - 1)$。在$A_-$上，有$v = -c/3$和$u \in [-c, -c/3]$。在$A_+$上，有$v = c/3$和$u \in [c/3, c]$。在$A$的其他地方，两者都落在$[-c/3, c/3]$中。每种情形都有$|u - v| \le 2c/3$。若只有$A_+$为空，取$v = -c/3$；若只有$A_-$为空，取$v = c/3$；若两者都为空，取$v = 0$。
2. 对$u_0 = f$取$c = 1$，应用第1部分，得到$v_1$。误差$u_1 = f - v_1$在$A$上的取值在$[-\tfrac23, \tfrac23]$中。对$u_1$取$c = \tfrac23$，应用第1部分，依此类推。在第$n$步，误差$u_{n-1}$的界为$(\tfrac23)^{n-1}$，$v_n$的界为$\tfrac13 (\tfrac23)^{n-1}$。
3. 该级数在每一点上收敛，可与几何级数比较，且$|F| \le \sum_n \tfrac13 (\tfrac23)^{n-1} = 1$。在$A$上，误差界$(\tfrac23)^n$趋近于$0$，因此$F = f$。令$S_N = v_1 + \dots + v_N$。则$|F - S_N| \le (\tfrac23)^N$在$X$上成立。已知$x$和$\varepsilon > 0$，选取$N$满足$(\tfrac23)^N < \varepsilon/3$，然后以$|S_N(y) - S_N(x)| < \varepsilon/3$代替$\delta$适用于$d(x, y) < \delta$。于是$|F(y) - F(x)| < \varepsilon$。
4. 设$\varphi(y) = y/(1 + |y|)$，是从$\mathbb{R}$到$(-1, 1)$的同胚。第3部分将$\varphi \circ f$延拓为一个连续的$F \colon X \to [-1, 1]$。集合$D$是$|F| = 1$闭且与$A$不相交的部分。若$D$为空集，则取$G = F$。否则，令$g$为定义在@prop:mcont-urysohn上的函数，在$A$上取值为$g = 0$，在$D$上取值为$g = 1$，并令$G = (1 - g) F$。则$G = F$在$A$上成立，且$|G| < 1$处处成立。函数$\varphi^{-1} \circ G$在$X$上连续，并延拓了$f$。
:::

::: solution exr:mcont-hilbert-curve
1. 设 $m \ge n$ 和 $t \in [0, 1]$。选取 $k$ 满足 $t \in I_{n,k}$。区间 $I_{n,k}$ 是 $4^{m-n}$ 个区间 $I_{m,j}$ 的并集，且 $t$ 在其中之一。由嵌套性可知，$Q_{m,j} \subseteq Q_{n,k}$。因此 $h_m(t)$ 和 $h_n(t)$ 均在 $Q_{n,k}$ 内，其直径为 $\sqrt 2 \cdot 2^{-n}$。
2. 由第1部分，的坐标$h_n$构成柯西序列，关于$d_\infty$在$C[0, 1]$中，它是完备的（@cor:cmpl-continuous-functions）。因此$h_n \to h$一致收敛，且$h$连续。对于$t \in I_{n,k}$，点$h_m(t)$满足$m \ge n$位于闭集$Q_{n,k}$中，它们的极限也如此。
3. 图像$h([0, 1])$由@thm:mcont-compact-image可知是紧致的，因此是闭集。它满足每一个$Q_{n,k}$，根据第2部分。每个$Q$上的点都属于某个$Q_{n,k}$，对于每一个$n$，因此它位于图像的$\sqrt 2 \cdot 2^{-n}$附近。所以图像既是稠密又是闭集，因而等于$Q$。
4. 若$|s - t| \le 4^{-n}$，则$s$和$t$位于同一区间$I_{n,k}$或两个连续的区间内。它们的像位于一个正方形或两个共用一边的正方形内，这两个正方形构成一个直径为$\sqrt 5 \cdot 2^{-n}$的矩形。给定$s \ne t$，选取$n$满足$4^{-n-1} < |s - t| \le 4^{-n}$。则$2^{-n} < 2|s - t|^{1/2}$，因此$d_2(h(s), h(t)) \le 2\sqrt 5\, |s - t|^{1/2}$。
5. 如果$h$是单射的，则它是由@thm:mcont-compact-bijection可知从$[0, 1]$到$Q$的同胚。设$p = h(\tfrac12)$。一条一个或两个线段组成的路径在$Q$中从$h(0)$到$h(1)$，避开$p$。其在$h^{-1}$下的像是一个从$0$到$1$的连续实值函数，且永不取值为$\tfrac12$。这与介值定理矛盾。
:::

::: solution exr:mcont-modulus-compute
1. 包 `examples/N3/modulus` 实现了这一点。它的检验在 $k/1024$ 步骤上对 $k = 1, 2, 4, \dots, 1024$ 到 $10^{-15}$ 的 $\omega(\delta) = \sqrt{\delta}$ 进行了恢复。在具有 $600$ 个点的随机游走中，滑动窗口和所有配对的检查在 $0$ 到 $1000$ 的七步内得到相同的结果。
2. 函数$f$是凸函数，因此$f(x + \delta) - f(x)$随$x$增大。它的最负值出现在$x = 0$，此时为$\delta \log \delta$。其最大值出现在$x = 1 - \delta$，约为$\delta$。所以$\omega(\delta) = \delta \log(1/\delta)$在这些步长下成立，程序计算出结果为五位有效数字：$0.34657, 0.25993, 0.17329, 0.10830, \dots, 0.00677$。拟合的斜率为$0.72$。该函数不是利普希茨连续的，因为$\omega(\delta)/\delta = \log(1/\delta)$无界。它在指数$\tfrac12$下是霍尔德连续的，因为$\delta^{1/2} \log(1/\delta)$在$(0, 1]$上有界。事实上，它在所有小于$1$的指数下都是霍尔德连续的，且当步长缩小至零时，拟合斜率趋近于$1$。
3. 相同步长处的值为$3.04, 2.18, 1.62, 1.17, 0.82, 0.56, 0.38, 0.25, 0.17$，拟合斜率为$0.52$。每将步长减半，模长约除以$\sqrt 2$。当项数无穷时，该和为霍尔德连续，连续指数为$\tfrac12$且不超过此值，且在任何点上不可导。
:::

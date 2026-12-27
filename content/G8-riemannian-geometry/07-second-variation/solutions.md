---
title: 答案与解法
---

## 自我检测

::: answer chk:svar-opening
1. 对于$L = 2$，结果是$\frac12 (\frac{\pi^2}{4} - 1) = 0.7337$；对于$L = 2\pi$，结果是$\frac{\pi}{2} (\frac14 - 1) = -1.1781$。
2. 同样的计算给出$\frac{\varepsilon^2 L}{4} \big( \frac{4\pi^2}{L^2} - 1 \big)$。推的作用使$L > 2\pi$的弧变短。
3. 长度是$\int_0^L \sqrt{1 + u'^2} \, dt = L + \frac{\varepsilon^2 \pi^2}{4L} + O(\varepsilon^4)$。没有负项。
:::

::: answer chk:svar-second
1. 这里 $R = 0$ 和 $I(V, V) = \int_0^L \frac{\pi^2}{L^2} \cos^2 \frac{\pi t}{L} \, dt = \frac{\pi^2}{2L}$, 以及 $\ell = 1$。
2. 我们有 $V^\perp = 0$，因此长度的二阶变分是 $0$。对于能量而言是 $I(V, V) = \ell^2 \int_a^b \varphi'^2 \, dt$，其中 $\ell$是速度。
3. 圆$A$是完全测地的，而$V$在末端$b$处为$0$。因此末端项为$0$，二阶变分是$\int_0^b \big( \frac{\pi^2}{4b^2} \sin^2 \frac{\pi t}{2b} - \cos^2 \frac{\pi t}{2b} \big) dt = \frac{b}{2} \big( \frac{\pi^2}{4b^2} - 1 \big)$。当位于$b > \frac{\pi}{2}$时，该值为负，即位于$A$极点之后。
:::

::: answer chk:svar-jacobi
1. $w = tE$ 和 $J = tE$。所以 $I(V, V) = \int_0^1 4t^2 \, dt = \frac43$ 和 $I(J, J) = 1$。
2. 不对。第一个共轭点位于长度$\frac{\pi}{2} = 1.5708 < 1.6$（@ex:jac-cpn）处，因此@thm:svar-jacobi成立。
3. 是的，就像在圆柱面上一样。不：没有共轭点（@prop:jac-nonpositive），所以根据@prop:svar-near，它是在附近曲线中最短的。
:::

::: answer chk:svar-index
1. 它在$0$中位于$\mathbb{R}^n$。在$S^2 \times \mathbb{R}$中，共轭点位于$\pi$、$2\pi$和$3\pi < 10$。每个点的重数为$1$，因为$\mathbb{R}$的方向给出无零点的场$tE$。所以索引是$3$。
2. 唯一的内共轭点位于$\pi$，因此索引为$3$。终点与自身具有重数$3$，这是零空间的维数。
3. 在$t_*$左边的步骤中，结合$t_* = b$：$t_*$处的索引与之前相同。$t_*$处的零空间仅适用于$t > t_*$。
:::

::: answer chk:svar-cut
1. 对每个$\xi$，都有$c(\xi) = \infty$；并且$\operatorname{Cut}(p) = \emptyset$，因为所有测地线都是最短的。
2. 从$0$到$(\frac12, 0)$和到$(-\frac12, 0)$的两条线段。它们合起来就是一个圆$x_2 = 0$，即长度为$1$的闭测地线。
3. $p$的每个割点都沿每条最短测地线与$p$共轭，因此假设不成立。最短测地线也不止两条。
:::

::: answer chk:svar-bonnet-myers
1. 由$3k = 12$得$k = 4$，和$\operatorname{diam} M \le \frac{\pi}{2}$。
2. 对于$n = 1$我们有$\operatorname{Ric} = 0$，所以@eq:svar-ric-bound对每个$k$成立。但$\mathbb{R}$是完备的且不紧致的。
3. 没有$k > 0$与@eq:svar-ric-bound，因为$\operatorname{Ric}(v, v) = 0$在$v$方向上为$\mathbb{R}$。
:::

::: answer chk:svar-sharp
1. 这里 $\operatorname{Ric} = \frac14 g$ 和 $n = 4$，所以 $k = \frac{1}{12}$。界是 $\pi \sqrt{12} = 10.883$，直径是 $2\pi \sqrt2 = 8.886$。
2. 在单位向量上，$\operatorname{Ric}$的最小值是$1$，在因子$S^2$上。由于$n = 5$，$k$的最大可能值是$\frac14$。
3. 这个群是可交换的，因此它的中心是整个环面，而环面是无限的。
:::

::: answer chk:svar-synge
1. 我们有$K = 0$，所以$I(E, E) = 0$。所有平行闭曲线长度相同。
2. 在$S^n$上，它是恒等映射：$\mathbb{R}^{n+1}$中垂直于圆所在平面的常向量都是平行场。$\mathbb{R}P^n$上最短的闭测地线提升为从$x$到$-x$的半圆。在$-x$处的向量$e$与在$x$处的向量$-e$的像相同。因此$Q = -1$。
3. 不，由@thm:svar-frankel可知，若这些曲面紧致且嵌入，并且$M$连通，则$2 + 2 \ge 4$。
:::

::: answer chk:svar-computing
1. 该场从$0$线性升到$1$，再回落到$0$。因此$\int |V'|^2 \, dt = \frac{4}{L}$和$\int |V|^2 \, dt = \frac{L}{3}$。从而对$L > 2\sqrt3 = 3.4641$有$I(V, V) = \frac{4}{L} - \frac{L}{3} < 0$。真正的极限是$\pi$。
2. 所有从$p$出发的测地线在长度$\pi$之后都汇聚于$-p$。因此对所有$\beta$都有$F(\alpha, \pi) = F(\beta, \pi)$。该解并非孤立的，在$\beta$方向上的导数在$0$处为零。牛顿法的方程没有唯一解。
3. 起点离较短的测地线很远。牛顿法可能失败，也可能找到另一条并不更短的测地线。这时程序会认为没有更短的测地线，从而把$c$估得过大。
:::

## 练习题

::: solution exr:svar-length-four
由@eq:svar-sphere-length可知，变化为$\big( \frac{\pi^2}{16} - 1 \big) \varepsilon^2 = -0.383150 \cdot 0.01 = -0.003832$。精确的变化为$3.996175 - 4 = -0.003825$。差值$7 \cdot 10^{-6}$的量级为$\varepsilon^4 = 10^{-4}$，乘以一个很小的常数。
:::

::: solution exr:svar-sphere-radius
所有截面曲率都是$\frac{1}{r^2}$，因此$\operatorname{Ric}(v, v) = \frac{n-1}{r^2} |v|^2$和$k = \frac{1}{r^2}$。上界是$\pi r$。这是两个对径点之间的距离，所以等于直径。
:::

::: solution exr:svar-index-seven
这里$n - 1 = 3$。内部的共轭点在$\pi$和$2\pi$处，因为$2\pi < 7 < 3\pi$。所以指标是$6$。指标至少为$10$时，内部需要有四个共轭点，因此$L > 4\pi = 12.566$。此时指标至少为$12$。当$3\pi < L \le 4\pi$时，指标为$9$。
:::

::: solution exr:svar-which
群$\pi_1(S^1 \times S^3) \cong \mathbb{Z}$和$\pi_1(T^3) \cong \mathbb{Z}^3$都是无限的。因此根据@cor:svar-betti，这两个紧致流形上不存在这样的度量。$S^2 \times S^2$上取圆度量的乘积，满足$\operatorname{Ric} = g$（@ex:rcur-einstein-product）。
:::

::: solution exr:svar-surface
1. 场$V$垂直于$\gamma'$、$\ell = 1$，且端点固定。我们有$V' = f'E$和$\langle R_\gamma V, V \rangle = f^2 K$，因为$E, \gamma'$是切平面的正交基。所以@eq:svar-length得出该结论。
2. 赤道上的雅可比场满足$J(0) = 0$的是$\sin\frac{t}{c} \, E$（@ex:jac-spheroid）的倍数。第一个共轭点位于长度$c\pi$处。因此，当长度小于$c\pi$（@prop:svar-near）时，该弧是附近曲线中的最短弧；当长度大于$c\pi$（@thm:svar-jacobi）时，则不是最短弧。

    当$c < 1$时，半个赤道的长度为$\pi > c\pi$，所以它不是最短的。当$c \ge 1$时，它是最短的。事实上，从椭球到球面的映射$(x, y, z) \mapsto (x, y, \frac{z}{c})$不会使任何曲线变长。因此，赤道上两个对径点之间的距离至少等于它们在球面上的距离$\pi$。所以答案是$c < 1$。
:::

::: solution exr:svar-cut-examples
*圆柱体。*取长为$2\pi$和$p = (0, 0)$的圆，夹角为$\theta$，高为$h$。从$p$到$(\theta, h)$的距离，在条件$|\theta| \le \pi$下为$\sqrt{\theta^2 + h^2}$。测地线$t(\cos\beta, \sin\beta)$恰好当$t|\cos\beta| \le \pi$时为最短。所以$\operatorname{Cut}(p)$是与$p$相对的$\theta = \pi$边，并在两个竖直方向上为$c = \infty$。其余部分是带状区域$(-\pi, \pi) \times \mathbb{R}$，它微分同胚于$\mathbb{R}^2$。

*射影平面。*测地线是大圆的像。对于球面上与$x$的夹角为$t \le \pi$的点，其像之间的距离为$\min(t, \pi - t)$。因此每个方向上都有$c = \frac{\pi}{2}$。割迹是垂直于$x$的大圆的像，是一条射影直线。其余部分是开半球的像，是一个开圆盘。
:::

::: solution exr:svar-cut-symmetric
设$\ell = c(\xi)$、$\gamma = \gamma_\xi$和$q = \gamma(\ell)$，并设$\sigma(t) = \gamma(\ell - t)$为$q$的反测地线。测地线$\gamma$是从$p$到$q$的最短路径，因此$\sigma$是从$q$到$p$的最短路径。所以它的割距离至少为$\ell$。由@thm:svar-cut-characterization的第一部分可知，有两种情况。

- $q$与$p$沿$\gamma$共轭。则$p$与$q$沿$\sigma$（@exr:jac-conjugate-symmetric）共轭。
- 存在第二条从$p$到$q$的最短测地线。将它反向，就得到一条从$q$到$p$、长度为$\ell$的测地线，它与$\sigma$不同。

在两种情况下，将定理第2部分应用于$q$，可知沿$\sigma$的割距离最多为$\ell$。因此它等于$\ell$，而$p = \sigma(\ell)$是割点。
:::

::: solution exr:svar-quotients
设$M = S^n/\Gamma$，其度量使$\pi \colon S^n \to M$成为局部等距。它具有$K = 1$，因此$\operatorname{diam} M \le \pi$。由于$M$是紧致的，存在$x, y \in S^n$满足$d(\pi(x), \pi(y)) = \operatorname{diam} M$。对每个$\tau \in \Gamma$，从$x$到$\tau y$的最短曲线的投影长度都相同。所以$d(x, \tau y) \ge \operatorname{diam} M$。

假设$\operatorname{diam} M = \pi$。则$d(x, \tau y) = \pi$，所以对每个$\tau \in \Gamma$都有$\tau y = -x$。当$\tau = 1$时，这就是$y = -x$。因此对所有$\tau$都有$\tau y = y$，且$\Gamma$只有一个元素。这是矛盾。故$\operatorname{diam} M < \pi$。
:::

::: solution exr:svar-two-closed
设$\alpha$和$\beta$为闭测地线，且它们的像互不相交。这些像都是紧集，因此存在一对$p = \alpha(u)$、$q = \beta(v)$，使它们的距离达到最小值$\ell > 0$。设$\gamma \colon [0, \ell] \to M$是从$p$到$q$的单位速度最短测地线（@thm:hori-hopf-rinow）。

设$A$为$\alpha$在$u$附近一小段的像，$B$为$\beta$在$v$附近一小段的像。它们是嵌入曲线，且是测地线。从$A$到$B$的任何曲线长度都不小于$\ell$。因此$\gamma$与两者都垂直（@cor:rgeo-perpendicular）。设$E$为沿$\gamma$的平行单位场，满足$E \perp \gamma'$。维数为$2$，所以$E(0)$与$A$相切，$E(\ell)$与$B$相切。因此对小的$s$，曲线$c_s(t) = \exp(sE(t))$从$A$到$B$。如同@thm:svar-frankel的证明中那样，长度的一阶变分为$0$，二阶变分为$-\int_0^\ell K \, dt < 0$。因此对小的$s \ne 0$，$c_s$比$\ell$短。这是矛盾。
:::

::: solution exr:svar-ricci-decay
假设$M$不是紧致的。由@prop:hori-ray可知，存在一条从$p$出发的射线$\gamma$，即一条满足$d(\gamma(s), \gamma(t)) = |s - t|$的单位速度测地线。因此点$\gamma(t)$到点$p$的距离为$t$。

选择$\alpha > 0$使$\alpha^2 + \frac14 < c$。设$a = r_0$，$b = a e^{\pi/\alpha}$和$f(t) = \sqrt{t} \sin(\alpha \log\frac{t}{a})$。则$f(a) = f(b) = 0$。函数$f$是$\sqrt{a}$乘以$\sqrt{t/a} \, e^{i\alpha \log(t/a)} = (t/a)^\mu$的虚部，其中$\mu = \frac12 + i\alpha$，且$\mu(\mu - 1) = -(\alpha^2 + \frac14)$。所以
$$ f'' = -\Big( \alpha^2 + \frac14 \Big) \frac{f}{t^2} . $$
设$E_2, \dots, E_n$是沿$\gamma$的平行场，构成$\gamma'(t)^\perp$的一组正交归一基。在$[a, b]$上分部积分得
$$ \sum_{i=2}^{n} I(fE_i, fE_i) = \int_a^b \big( (n-1) f'^2 - \operatorname{Ric}(\gamma', \gamma') f^2 \big) dt \le (n-1) \int_a^b \Big( \alpha^2 + \frac14 - c \Big) \frac{f^2}{t^2} \, dt < 0 . $$
所以某些$I(fE_i, fE_i)$为负数。由@cor:svar-minimum可知，$\gamma$不是从$\gamma(a)$到$\gamma(b)$的最短路径。这与$\gamma$是射线相矛盾。

*$\frac14$还不够。*@ex:svar-paraboloid的抛物面不是紧致的，且$n = 2$，所以$\operatorname{Ric} = Kg$。它的最低点$p$到离轴距离为$r$的点的距离为$s$。恰好当$2s \ge 1 + r^2$时，才有$s^2 K \ge \frac14$，即
$$ \operatorname{arsinh} r \ge 1 + r^2 - r\sqrt{1 + r^2} . $$
右边为$\sqrt{1 + r^2} \, (\sqrt{1 + r^2} - r) = \frac{\sqrt{1 + r^2}}{\sqrt{1 + r^2} + r} \le 1$。因此，在所有满足$r \ge \sinh 1$的点上，该习题的条件对$c = \frac14$成立。
:::

::: solution exr:svar-weinstein
假设$\varphi$没有不动点。函数$x \mapsto d(x, \varphi(x))$在紧集$M$上连续。因此它在某点$p$取得最小值$\ell > 0$。设$\gamma \colon [0, \ell] \to M$是从$p$到$\varphi(p)$的单位速度最短测地线。

*速度。*我们证明$d\varphi_p \gamma'(0) = \gamma'(\ell)$。设$x = \gamma(t)$满足$0 < t < \ell$。沿$\gamma$从$x$走到$\varphi(p)$，再沿$\varphi \circ \gamma$走到$\varphi(x)$。这条路径的长度为$(\ell - t) + t = \ell$。由于$d(x, \varphi(x)) \ge \ell$，它是最短曲线。因此它在$\varphi(p)$处没有拐角（@cor:rgeo-shortest-is-geodesic）。这就证明了结论。

*平行场。*设$P \colon T_pM \to T_{\varphi(p)}M$为沿$\gamma$的平行移动。映射$A = P^{-1} \circ d\varphi_p$是$T_pM$的正交映射。$P$和$d\varphi_p$都保持定向，因此$\det A = 1$。由第一步知$A\gamma'(0) = \gamma'(0)$。所以$A$将$\gamma'(0)^\perp$映到自身，行列式为$1$。这个空间维数为奇数$n - 1$。若$1$不是它上面的特征值，则比照@thm:svar-synge的证明，行列式应为$(-1)^{n-1} = -1$。因此存在单位向量$e \perp \gamma'(0)$满足$Ae = e$。满足$E(0) = e$的平行场$E$有$E(\ell) = Pe = d\varphi_p e$。

*较短的曲线。*设$c_s(t) = \exp(sE(t))$和$x_s = \exp_p(se)$。则$c_s$从$x_s$到$\exp(s \, d\varphi_p e) = \varphi(x_s)$。长度的一阶变分为$0$，因为$E \perp \gamma'$，且$Z = 0$。由@eq:svar-length得二阶变分为$-\int_0^\ell K(E, \gamma') \, dt < 0$。所以对小的$s \ne 0$，有$d(x_s, \varphi(x_s)) < \ell$。这是矛盾。

*Synge定理。*设$M$紧致、连通且定向，$K > 0$，$n$为偶数。其万有覆盖$\tilde{M}$带有@prop:rmet-covering-metric的度量，是紧致的，如同@cor:svar-finite-group的证明中那样。它由定向的提升而定向，且具有$K > 0$。覆盖变换$\tau$是$\tilde{M}$的等距。它保持定向，因为投影保持定向，且此定向在$\tau$下不变。所以$\tau$有不动点，因而$\tau = 1$。由@thm:covr-deck-group知$\pi_1(M)$是平凡的。
:::

::: solution exr:svar-minimal
设$A$和$B$为超曲面，假设$A \cap B = \emptyset$。如同@thm:svar-frankel的证明中那样，存在从$p \in A$到$q \in B$的单位速度最短测地线$\gamma \colon [0, \ell] \to M$，满足$\ell = d(A, B) > 0$。它与$A$和$B$都正交。所以$T_pA = \gamma'(0)^\perp$和$T_qB = \gamma'(\ell)^\perp$。设$E_2, \dots, E_n$为沿$\gamma$的平行场，构成$\gamma'(t)^\perp$的一组正交归一基。则所有$E_i(0)$都与$A$相切，所有$E_i(\ell)$都与$B$相切。

*变分。* 固定$i$。在$A$中取一条曲线，使其在$s = 0$处的速度为$E_i(0)$；再在$B$中取一条曲线，使其速度为$E_i(\ell)$。对很小的$s$，把它们写成$\exp_p(u(s))$和$\exp_q(w(s))$。设$P_t$是沿$\gamma$到$\gamma(t)$的平行移动，并设
$$ f(s, t) = \exp_{\gamma(t)} \Big( sE_i(t) + \Big(1 - \frac{t}{\ell}\Big) P_t\big( u(s) - sE_i(0) \big) + \frac{t}{\ell} P_t\big( w(s) - sE_i(\ell) \big) \Big) . $$
曲线$c_s = f(s, \cdot)$从$A$到$B$。向量$u(s) - sE_i(0)$和$w(s) - sE_i(\ell)$在$s = 0$处的导数为$0$，因此变分场是$E_i$。

*和。* 我们有 $L(c_s) \ge \ell = L(c_0)$。因此长度的二阶变分不是负值。由 @eq:svar-length 和 @eq:svar-ends 可得
$$ -\int_0^\ell K(E_i, \gamma') \, dt + \langle \mathrm{II}_B(E_i, E_i), \gamma' \rangle(\ell) - \langle \mathrm{II}_A(E_i, E_i), \gamma' \rangle(0) \ge 0 . $$
$\mathrm{II}_B(E_i, E_i)$对$i$求和，得到$B$在$q$处的平均曲率向量，即$0$。$A$在$p$处也是如此。因此对$i$求和得到$-\int_0^\ell \operatorname{Ric}(\gamma', \gamma') \, dt \ge 0$。这与$\operatorname{Ric} > 0$矛盾。
:::

::: solution exr:svar-cpn-index
由@ex:jac-cpn，存在法 Jacobi 场的一组基，满足$J(0) = 0$，且它们在每个时刻两两正交。其中一个的长度为$\frac12 |\sin 2t|$，另外两个的长度为$|\sin t|$。因此，一个线性组合在时刻$t > 0$为零，当且仅当组合中的每个场在该时刻都为零。

- 在$t = \frac{\pi}{2}, \frac{3\pi}{2}, \frac{5\pi}{2}, \dots$处只有第一个场消失。重数为$1$。
- 在$t = \pi, 2\pi, \dots$处三个场都消失。重数为$3$。

由@thm:svar-morse-index，长为$L$的测地线的指标为
$$ \#\{j \ge 1 : j\tfrac{\pi}{2} < L\} + 2 \cdot \#\{j \ge 1 : j\pi < L\} . $$
当$L = 2$时，只有$\frac{\pi}{2} = 1.571$在内部，指标为$1$。当$L = 4$时，位于$\frac{\pi}{2}$和$\pi = 3.142$的点在内部，而$\frac{3\pi}{2} = 4.712$不在。指标为$1 + 3 = 4$。该程序算出的数值与之相同。
:::

::: solution exr:svar-cut-topology
由@thm:svar-cut-domain知$c$为有限值，且由@lem:svar-cut-continuous知其连续。设$e$为$\exp_p$在$\bar\Omega_p$上的限制。

1. 映射$S_p \to M$、$\xi \mapsto \exp_p(c(\xi)\xi)$是连续的，其像为$\operatorname{Cut}(p)$。对于$n \ge 2$，球面$S_p$是连通的。所以$\operatorname{Cut}(p)$是连通的。
2. 对于$x = \exp_p(t\xi) \ne p$与$0 < t \le c(\xi)$及$0 \le s \le 1$，设
$$ H_s(x) = \exp_p\big( ((1 - s)t + s \, c(\xi)) \, \xi \big) . $$
这与$t\xi$的选择无关：若$x \notin \operatorname{Cut}(p)$，则存在唯一的$t\xi \in \bar\Omega_p$，其像为$x$。若$x \in \operatorname{Cut}(p)$，则有$t = c(\xi)$和$H_s(x) = x$。我们有$H_0(x) = x$和$H_1(x) \in \operatorname{Cut}(p)$。此外还有$H_s(x) \ne p$，因为向量的长度位于$(0, c(\xi)]$。

    *连续性。* 映射$1 \times e \colon [0, 1] \times \bar\Omega_p \to [0, 1] \times M$是从紧空间到豪斯多夫空间的连续映射。因此它是闭映射。$[0, 1] \times (M \setminus \{p\})$的原像是$[0, 1] \times (\bar\Omega_p \setminus \{0\})$，且在其上的限制也是闭的。因此，从$[0, 1] \times (M \setminus \{p\})$出发的映射若与$1 \times e$的复合连续，则它自身连续。对于$H$，这个复合是$(s, t\xi) \mapsto \exp_p(((1 - s)t + s \, c(\xi))\xi)$，它是连续的。
3. 由@thm:svar-cut-domain可知，$\bar\Omega_p$与闭球同胚，其边界球面为$\{c(\xi)\xi\}$。映射$e$把边界映到$\operatorname{Cut}(p)$的唯一一点，并且是从$\Omega_p$到其余部分的双射。因此它给出了从把边界粘成一点的球到$M$的连续双射。第一个空间是紧致的，而$M$是豪斯多夫空间，所以这是同胚。把边界粘成一点的球与$S^n$同胚。
:::

::: solution exr:svar-myers-ricci
1. 设$v$为单位向量，$v = e_1, \dots, e_n$为正交归一基。则$\operatorname{Ric}(v, v) = \sum_{i \ge 2} K(e_i, v) \ge (n - 1)k$。逆命题不成立：$S^2 \times S^2$满足$\operatorname{Ric} = g$，因此@eq:svar-ric-bound对$k = \frac13$成立。但当$K = 0$时，对每个因子中的向量都如此。
2. 对于$q \ne p$，存在一条从$p$到$q$的最短测地线$\gamma$。@thm:svar-bonnet-myers的证明仅在$\gamma$上使用了$\operatorname{Ric}$的界。所以$d(p, q) \le \frac{\pi}{\sqrt{k}}$。由三角不等式，两点间的距离至多为$\frac{2\pi}{\sqrt{k}}$。因此$M$有界，并且由@thm:hori-hopf-rinow可知它是紧致的。
3. 假设$M$不是紧致的。由@prop:hori-ray可知，存在一条从$p$出发的射线$\gamma$。该射线上任意两点之间的线段都是最短的。因此，由@thm:svar-jacobi可知，不存在满足$t > 0$的$\gamma(t)$与$p$共轭。故@prop:jac-radial的对称矩阵$U$对所有$t > 0$均存在。令$u = \operatorname{tr} U$。$R_\gamma$的迹为$\operatorname{Ric}(\gamma', \gamma')$，且由特征值的柯西-施瓦茨不等式得$\operatorname{tr} U^2 \ge \frac{u^2}{n - 1}$。因此，@eq:jac-radial的迹给出
$$ u' \le -\frac{u^2}{n - 1} - \operatorname{Ric}(\gamma', \gamma') . $$
由假设可知，对所有$t \ge t_1$存在一个$t_1 \ge 1$，其满足$\int_1^t \operatorname{Ric}(\gamma', \gamma') \, d\tau \ge 1 + u(1)$。我们从$1$积分到$t$。对于$t \ge t_1$
$$ -u(t) \ge -u(1) + \int_1^t \operatorname{Ric}(\gamma', \gamma') \, d\tau + \frac{1}{n - 1} \int_1^t u^2 \, d\tau \ge G(t) , \qquad G(t) = 1 + \frac{1}{n - 1} \int_{t_1}^t u^2 \, d\tau . $$
由于$G \ge 1$，我们得到$G' = \frac{u^2}{n - 1} \ge \frac{G^2}{n - 1}$。所以$\big( \frac{1}{G} \big)' \le -\frac{1}{n - 1}$和$\frac{1}{G(t)} \le 1 - \frac{t - t_1}{n - 1}$。对于$t = t_1 + n - 1$，右边是$0$，但$\frac{1}{G} > 0$。这是矛盾。
:::

::: solution exr:svar-negative-closed
1. *存在性。* 由@thm:hori-closed-geodesic可知，该类中包含一条闭测地线。

    *提升。* 设$\gamma_0$和$\gamma_1$是同一类中的两条闭测地线。我们将两者的周期都取为$1$，因此它们的速度是常数$\ell_0, \ell_1 > 0$。设$\pi \colon \tilde{M} \to M$为万有覆盖，赋以使其使$\pi$成为局部等距的度量。我们将从$\gamma_0$到$\gamma_1$的回路同伦提升为$[0, 1] \times \mathbb{R}$上的映射$\tilde{H}(s, u)$。对每个$s$，存在唯一的覆盖变换$\tau_s$，满足$\tilde{H}(s, u + 1) = \tau_s \tilde{H}(s, u)$。它连续地依赖于$s$，因此是常数，$\tau_s = \tau$。故提升$\tilde\gamma_i(u) = \tilde{H}(i, u)$满足$\tilde\gamma_i(u + 1) = \tau \tilde\gamma_i(u)$。

    *$\tilde{M}$中的测地线。* 由@cor:hori-covering-complete可知$\tilde{M}$是完备的。设$x \in \tilde{M}$。由@prop:jac-nonpositive和@thm:jac-conjugate-critical可知$\exp_x$是局部微分同胚。给$T_x\tilde{M}$赋以使其使$\exp_x$成为局部等距的度量。过$0$的直线对任意时刻都是测地线，因此由@thm:hori-hopf-rinow可知该度量是完备的。由@thm:hori-covering可知$\exp_x$是覆盖映射，又因$\tilde{M}$是单连通的，故它是微分同胚。因此，$[0, 1]$上任意两点$x, y$之间恰好有一条测地线相连。它光滑地依赖于$x$和$y$：从$T\tilde{M}$到$\tilde{M} \times \tilde{M}$的映射$(x, v) \mapsto (x, \exp_x v)$是双射，且其导数处处可逆。

    *能量。* 设$\sigma_u \colon [0, 1] \to \tilde{M}$为从$\tilde\gamma_0(u)$到$\tilde\gamma_1(u)$的测地线，且$V_u = \partial_u \sigma_u$、$e(u) = E(\sigma_u)$。等距映射$\tau$将$\sigma_u$映到$\sigma_{u+1}$，因此$e(u + 1) = e(u)$。我们在每个$u$处使用@eq:svar-energy。（其证明不需要$\ell > 0$，所以$\sigma_u$可以是常数。）曲线$u \mapsto \tilde\gamma_i(u)$是测地线，因此在端点处有$Z = 0$。故
$$ e''(u) = I(V_u, V_u) = \int_0^1 \big( |V_u'|^2 - \langle R_{\sigma_u} V_u, V_u \rangle \big) dt \ge 0 . $$
    凸的周期函数是常数。因此$e'' = 0$，且两项都为零：$V_u' = 0$，以及$\langle R_{\sigma_u} V_u, V_u \rangle = 0$。由于$K < 0$，第二式意味着在每一点$t$处，$V_u$与$\sigma_u'$线性相关。

    *结论。* 若 $e = 0$，则 $\tilde\gamma_0 = \tilde\gamma_1$。设 $e > 0$，取 $u = 0$。该场 $V_0$是平行的，且 $V_0(0) = \tilde\gamma_0'(0) \ne 0$。因此 $V_0 = \lambda \sigma_0'$具有常数 $\lambda \ne 0$。于是 $\sigma_0$与 $\tilde\gamma_0$在公共点处方向相同。所以 $\sigma_0(t) = \tilde\gamma_0(t/\lambda)$，且 $\sigma_0(1) = \tilde\gamma_0(a)$与 $a = \frac{1}{\lambda}$。此外 $\tilde\gamma_1'(0) = V_0(1) = \lambda \sigma_0'(1) = \tilde\gamma_0'(a)$。故 $\tilde\gamma_1(0) = \tilde\gamma_0(a)$与 $\tilde\gamma_1'(0) = \tilde\gamma_0'(a)$。两条测地线具有相同的初速度时彼此相等。所以 $\tilde\gamma_1(u) = \tilde\gamma_0(u + a)$对所有 $u$成立，且 $\gamma_1(u) = \gamma_0(u + a)$。
2. 对于满足$V(L) = V(0)$的正规场$V$，有$\langle R_\gamma V, V \rangle = K |\gamma'|^2 |V|^2 \le 0$。因此$I(V, V) \ge 0$，指数为$0$。
3. 设$\gamma$具有单位速度。设$N$为沿$\gamma$的单位法向量场，使得$\gamma', N$是正定向的基。由于$\gamma'$是平行的，且平行移动保持长度、角度和定向，因此$N$是平行的。它闭合：$N(L) = N(0)$。所以$I(N, N) = -\int_0^L K \, dt < 0$，且指数至少为$1$。
:::

::: solution exr:svar-ellipsoid-index
`TestIndexEllipsoid`在`examples/G8/variation`中如此进行。沿测地线的曲率以至多为$0.05$的步长计算，二分法在长度为$10^{-6}$的区间内停止。这些长度已四舍五入。

| 方向 | 第一共轭点 | 第一负特征值 | 差值 |
| --- | --- | --- | --- |
| $0$ | $4.66492$ | $4.66497$ | $5.6 \cdot 10^{-5}$ |
| $0.6283$ | $4.36958$ | $4.36965$ | $7.6 \cdot 10^{-5}$ |
| $1.2566$ | $3.26754$ | $3.26760$ | $6.0 \cdot 10^{-5}$ |
| $1.8850$ | $2.96663$ | $2.96667$ | $4.3 \cdot 10^{-5}$ |
| $2.5133$ | $3.67282$ | $3.67288$ | $5.2 \cdot 10^{-5}$ |
| $3.1416$ | $4.32354$ | $4.32359$ | $5.0 \cdot 10^{-5}$ |
| $3.7699$ | $4.13384$ | $4.13388$ | $4.0 \cdot 10^{-5}$ |
| $4.3982$ | $3.62371$ | $3.62374$ | $3.2 \cdot 10^{-5}$ |
| $5.0265$ | $3.48184$ | $3.48187$ | $3.1 \cdot 10^{-5}$ |
| $5.6549$ | $4.05263$ | $4.05268$ | $4.4 \cdot 10^{-5}$ |

在每个方向上，特征值都略晚于共轭点出现。若积分是精确的，这必然成立：在共轭点之前，$I$在$\mathcal{V}$上是正定的，在分段线性场中也是如此。差异来自分段数有限。
:::

::: solution exr:svar-lean
由$\pi < L\sqrt{k}$平方得$\pi^2 < L^2 k$，所以$\pi^2/L^2 < k$。其余是乘积的符号。

```lean
example (L k : ℝ) (hk : 0 < k) (hL : Real.pi / Real.sqrt k < L) :
    L * (Real.pi ^ 2 / L ^ 2 - k) / 2 < 0 := by
  have hs : 0 < Real.sqrt k := Real.sqrt_pos.2 hk
  have hL0 : 0 < L := lt_trans (div_pos Real.pi_pos hs) hL
  have h : Real.pi < L * Real.sqrt k := (div_lt_iff₀ hs).1 hL
  have h2 : Real.pi ^ 2 < k * L ^ 2 := by
    have h3 := pow_lt_pow_left₀ h Real.pi_pos.le two_ne_zero
    rw [mul_pow, Real.sq_sqrt hk.le] at h3
    linarith
  have h4 : Real.pi ^ 2 / L ^ 2 < k := (div_lt_iff₀ (by positivity)).2 h2
  have h5 : L * (Real.pi ^ 2 / L ^ 2 - k) < 0 := mul_neg_of_pos_of_neg hL0 (by linarith)
  linarith
```
:::

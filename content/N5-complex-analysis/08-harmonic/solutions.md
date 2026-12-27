---
title: 答案与解法
---

## 自我检测

::: answer chk:harm-conjugates
1. 函数$e^z = e^x \cos y + i e^x \sin y$是整函数，因此$v = e^x \sin y$是调和共轭函数。
2. 不对。$x^2 + y^2$的拉普拉斯是$4$，因此该函数不是调和函数，而解析函数的实部是调和的。
3. 设 $w = (z - 1)/(z + 1)$。实值 $w = t \le 0$ 给出 $z = (1 + t)/(1 - t) \in (-1, 1]$，且 $z = -1$ 不在该集合中。因此在 $\mathbb{C} \setminus [-1, 1]$ 上，值 $w$ 不在 $(-\infty, 0]$ 中，且 $\operatorname{Log} w$ 在此区域上是全纯的。其实部是给定的函数，而 $\operatorname{Arg} w$ 是一个调和共轭函数。
:::

::: answer chk:harm-mean-value
1. 在圆上 $u(re^{it}) = r^2 \cos 2t$，而 $\cos 2t$ 的平均值是 $0$。因此平均值为 $0 = u(0)$。
2. 由平均值性质 $u(0) = 3$。常数 $3$ 和 $u$ 在 $D(0, 1)$ 上解相同的狄利克雷问题，因此在 $D(0, 1)$ 上有 $u = 3$，依据 @cor:harm-uniqueness。
3. 这样的点是$u$的一个局部最大值，因此@thm:harm-maximum的第一部分使得$u$为常数。
:::

::: answer chk:harm-poisson
1. 由$r = 0.5$得$1 - r^2 = 0.75$。所以$P_{0.5}(0) = 0.75/0.25 = 3$，$P_{0.5}(\pi/2) = 0.75/1.25 = 0.6$和$P_{0.5}(\pi) = 0.75/2.25 = \frac{1}{3}$。
2. 常数$u = 1$是调和的，且@eq:harm-poisson得出$1 = \frac{1}{2\pi} \int_0^{2\pi} P_r(\theta - t) \, dt$。以周期$2\pi$计，这是第二部分。
3. 根据@thm:harm-maximum的第2部分，$u$在$\bar{\mathbb{D}}$上的最大值和最小值出现在圆上，因此它们位于$[0, 1]$中。根据泊松公式，$u(z)$是带有正权重$P_r(\theta - t)$的值$u(e^{it}) \in [0, 1]$的平均，其平均值为$1$。因此，$u(z) \in [0, 1]$。
:::

::: answer chk:harm-dirichlet
1. 写成 $\sin^2 \theta = \frac{1}{2} - \frac{1}{2} \cos 2\theta$。项 $\cos 2\theta$ 在圆上是 $\operatorname{Re} z^2$，因此 $u = \frac{1}{2} - \frac{1}{2}(x^2 - y^2)$。
2. 在圆上 $\cos 2\theta = \operatorname{Re} z^2$，且 $\sin \theta = \operatorname{Re}(-iz)$。因此 $f(z) = z^2 - iz$。
3. 在$r = 0$处，反正切是$0$，所以$u(0) = \frac{1}{2}$。在$z = ir$处，商$2r/(1 - r^2)$趋于$+\infty$，所以$u(ir) \to \frac{1}{2} + \frac{1}{2} = 1$。这是在$i$处的边界值。
:::

::: answer chk:harm-harnack
1. 这里 $a = 0$、$R = 1$ 和 $r = \frac{1}{2}$，所以 $\frac{R - r}{R + r} = \frac{1}{3}$。然后 @eq:harm-harnack 得到 $\frac{2}{3} \le u(1/2) \le 6$。
2. 当$z \to 0$时，值$\log |z|$趋于$-\infty$；当$z \to \infty$时，它趋于$+\infty$。该推论需要在整个$\mathbb{C}$上都有定义的调和函数，而$\log |z|$在$0$处未定义。
3. 不对。差值$u_1 - u_0 = x/2$在$x < 0$处为负。和在$\mathbb{D}$上局部一致收敛至$\operatorname{Re} \frac{1}{1 - z/2} = \operatorname{Re} \frac{2}{2 - z}$。
:::

::: answer chk:harm-reflection
1. 对于$\operatorname{Im} z < 0$我们得到$V(z) = -v(\bar z) = -2x(-y) = 2xy$。所以$V$是定义在整个$\mathbb{C}$上的多项式$2xy$。
2. @thm:harm-schwarz-reflection的第二部分，结合$U = \mathbb{D}$，将$f$延拓为在$\mathbb{D}$上的全纯$F$。$[-\frac{1}{2}, \frac{1}{2}]$上的零点在$\mathbb{D}$中有一个极限点，因此由恒等定理得$F = 0$。所以$f = 0$。
3. 起初我们不知道$V$在$I$的点上可导。两边的值被粘合在一起，仅能确定连续性。因此证明使用了@thm:harm-mean-value-converse，它要求连续性且仅此而已。
:::

::: answer chk:harm-physics
1. 导数$\Phi'(z) = 1 - 1/z^2$在$z = \pm 1$处为$0$，因此这些是驻点。在$z = 2$处速度为$|\Phi'(2)| = \frac{3}{4}$。
2. 这里 $\psi = \operatorname{Im} z^2 = 2xy$，因此流线是双曲线 $xy = c$。速度 $\overline{2z} = 2x - 2iy$在 $y$ 轴附近向下，在 $x$ 轴附近向外。这是流入一个角的流动，点 $0$ 是驻点。
3. 该公式得出$u = \frac{1}{\pi} \int_0^\infty \frac{y \, dt}{(x - t)^2 + y^2} = \frac{1}{\pi} \big( \frac{\pi}{2} + \arctan \frac{x}{y} \big)$。因此$u = \frac{1}{2} + \frac{1}{\pi} \arctan \frac{x}{y} = 1 - \frac{\arg z}{\pi}$，其中$\arg z \in (0, \pi)$。
:::

## 练习题

::: solution exr:harm-conjugates
1. 由于$x^2 - y^2 = \operatorname{Re} z^2$和$2xy = \operatorname{Im} z^2 = \operatorname{Re}(-iz^2)$，取$f = (1 - \frac{3i}{2}) z^2$。然后$v = \operatorname{Im} f = 2xy - \frac{3}{2}(x^2 - y^2)$。
2. 函数$e^{iz} = e^{-y}(\cos x + i \sin x)$的虚部为$u$。因此$u = \operatorname{Re}(-ie^{iz})$、$f = -ie^{iz}$和$v = -e^{-y} \cos x$。
3. 由于$\frac{i}{z} = \frac{i(x - iy)}{x^2 + y^2} = \frac{y + ix}{x^2 + y^2}$，对$\mathbb{C} \setminus \{0\}$取$f = i/z$。则$v = \frac{x}{x^2 + y^2}$。
:::

::: solution exr:harm-poisson-trig
恒等式$\cos^3 t = \frac{3}{4} \cos t + \frac{1}{4} \cos 3t$与@eq:harm-poisson-series得出$P[g] = \frac{3}{4} x + \frac{1}{4}(x^3 - 3xy^2)$，因为$\cos 3t$变为$\operatorname{Re} z^3$。$x^3 - 3xy^2$的拉普拉斯为$6x - 6x = 0$。恒等式$\sin t \cos t = \frac{1}{2} \sin 2t$给出$P[g] = \frac{1}{2} \operatorname{Im} z^2 = xy$，且$xy$是调和函数。
:::

::: solution exr:harm-mean-x2y2
在圆$x = \alpha + r \cos t$和$y = \beta + r \sin t$上。所以
$$ x^2 - y^2 = \alpha^2 - \beta^2 + 2r(\alpha \cos t - \beta \sin t) + r^2 \cos 2t . $$
函数$\cos t$、$\sin t$和$\cos 2t$在$[0, 2\pi]$上的平均值为$0$。因此，每个$r > 0$的平均值是$\alpha^2 - \beta^2 = u(a)$。
:::

::: solution exr:harm-abs-cos
由@eq:harm-poisson-series可知，每个$\cos 2kt$变为$r^{2k} \cos 2k\theta$，所以
$$ u(re^{i\theta}) = \frac{2}{\pi} + \frac{4}{\pi} \sum_{k \ge 1} \frac{(-1)^{k + 1}}{4k^2 - 1} r^{2k} \cos 2k\theta . $$
在$0$处得到$u(0) = 2/\pi \approx 0.637$，即$g$的平均值。在$z = 1/2$处，和为$\frac{1}{12} - \frac{1}{240} + \frac{1}{2240} - \frac{1}{16128} + \cdots \approx 0.07956$。所以$u(1/2) \approx 0.6366 + 1.2732 \cdot 0.07956 \approx 0.738$。
:::

::: solution exr:harm-unbounded
1. 函数$\operatorname{Im} z = y$在$\mathbb{R}$上是调和的，且值为$0$。又因为$-1/z = -\bar z/|z|^2$，所以$\operatorname{Im}(-1/z) = y/(x^2 + y^2)$。它是$\mathbb{H}$上全纯函数的虚部，在$\bar{\mathbb{H}} \setminus \{0\}$上连续，在$\mathbb{R} \setminus \{0\}$上值为$0$。取$u = 0$时，它们给出边界值$0$的三个解。
2. 取 $U = \mathbb{C}$，因此 $U^+ = \mathbb{H}$，$I = \mathbb{R}$。@thm:harm-schwarz-reflection的第1部分在 $\mathbb{C}$ 上给出一个调和的 $V$，并且在轴下方满足 $V(z) = -u(\bar z)$。它有界，因此由@cor:harm-liouville可知它为常数。它在$\mathbb{R}$上的值为$0$，所以 $u = 0$。
:::

::: solution exr:harm-half-plane
对于$z \in \mathbb{H}$，我们有$|z + i| \ge 1$，因此$f = \frac{i}{z + i}$在$\bar{\mathbb{H}}$的邻域上全纯，且 $|f| \le 1$。取$z = x + iy$，则
$$ \operatorname{Re} \frac{i}{z + i} = \frac{y + 1}{x^2 + (y + 1)^2} , $$
在 $y = 0$ 处，这就是 $g(x)$。函数 @prop:harm-half-plane 和 $\operatorname{Re} f$ 都有界，在 $\mathbb{H}$ 上调和，并且连续到 $\mathbb{R}$，取值为 $g$。由 @exr:harm-unbounded 的第2部分，它们的差为 $0$。因此 $u = \frac{y + 1}{x^2 + (y + 1)^2}$。
:::

::: solution exr:harm-source-vortex
1. 这里 $\Phi'(z) = 1/z$，因此 $v = \overline{1/z} = 1/\bar z = z/|z|^2$，且该公式在 $\mathbb{C} \setminus \{0\}$ 上成立。流函数 $\psi = \operatorname{Arg} z$ 在从 $0$ 出发的射线上取常值，因此流线是射线。在 $|z| = r$ 上，单位法向量是 $z/r$，且 $v \cdot (z/r) = |z|^2/(r^2 \cdot r) = 1/r$。通量为 $2\pi r \cdot \frac{1}{r} = 2\pi$。
2. 这里 $\Phi'(z) = -i/z$，所以 $v = \overline{-i/z} = i/\bar z = iz/|z|^2$。流函数 $\psi = -\log |z|$在圆周 $|z| = r$上为常数。圆的单位切向量，按正方向，是 $T = iz/r$，且 $v \cdot T = 1/r$。环量是 $2\pi r \cdot \frac{1}{r} = 2\pi$。
:::

::: solution exr:harm-step
在@eq:harm-poisson-series中，每个$\sin kt$变为$r^k \sin k\theta = \operatorname{Im} z^k$。所以
$$ P[g](z) = \frac{1}{2} + \frac{2}{\pi} \operatorname{Im} \sum_{k \text{ odd}} \frac{z^k}{k} = \frac{1}{2} + \frac{1}{\pi} \operatorname{Im} \operatorname{Log} \frac{1 + z}{1 - z} . $$
对数级数是$\operatorname{Log}(1 + z) = \sum_k (-1)^{k + 1} z^k/k$与$\operatorname{Log}(1 - z) = -\sum_k z^k/k$之差。商为
$$ \frac{1 + z}{1 - z} = \frac{(1 + z)(1 - \bar z)}{|1 - z|^2} = \frac{1 - r^2 + 2ir \sin\theta}{|1 - z|^2} . $$
它的实部为正，所以其辐角是 $\arctan \frac{2r \sin\theta}{1 - r^2}$。这得到 @eq:harm-step。
:::

::: solution exr:harm-schwarz-example
由@eq:harm-kernel、$P_{1/2}(t) = \frac{3/4}{5/4 - \cos t} = \frac{3}{5 - 4\cos t}$可知$g = \frac{1}{3} P_{1/2}$。其傅里叶级数为$g(t) = \frac{1}{3} \sum_n 2^{-|n|} e^{int}$。利用$\frac{e^{it} + z}{e^{it} - z} = 1 + 2 \sum_{n \ge 1} z^n e^{-int}$，@prop:harm-schwarz-formula的积分是
$$ f(z) = \frac{1}{3} \Big( 1 + 2 \sum_{n \ge 1} \frac{z^n}{2^n} \Big) = \frac{1}{3} \Big( 1 + \frac{2z}{2 - z} \Big) = \frac{2 + z}{3(2 - z)} . $$
第二种方法中，@eq:harm-kernel-complex的计算得到$\operatorname{Re} \frac{A + B}{A - B} = \frac{|A|^2 - |B|^2}{|A - B|^2}$。结合$A = 2$和$B = e^{it}$，可得$\frac{3}{5 - 4\cos t}$。因此在$\operatorname{Re} \frac{2 + z}{2 - z} = 3g$上成立，且得到相同的$f$。它在$D(0, 2)$上是全纯的，而$f(0) = \frac{1}{3}$是实数。
:::

::: solution exr:harm-poisson-proof
1. 这里 $|z^*| = 1/|z| > 1$。函数 $\zeta \mapsto f(\zeta)/(\zeta - z^*)$在区域 $D(0, \min(R, |z^*|))$上是全纯的，该区域包含闭单位圆盘。因此，该积分等于 $0$，依据 @thm:cint-cauchy-disc。
2. 我们有$z - z^* = (|z|^2 - 1)/\bar z$和$\zeta - z^* = (\zeta \bar z - 1)/\bar z$。所以差值是
$$ \frac{z - z^*}{(\zeta - z)(\zeta - z^*)} = \frac{1 - |z|^2}{(\zeta - z)(1 - \zeta \bar z)} . $$
对于$|\zeta| = 1$我们有$1 - \zeta \bar z = \zeta (\bar\zeta - \bar z)$，所以分母是$\zeta |\zeta - z|^2$。
3. 由柯西积分公式及第一部分，$f(z) = \frac{1}{2\pi i} \oint f(\zeta) \big( \frac{1}{\zeta - z} - \frac{1}{\zeta - z^*} \big) d\zeta$。代入$\zeta = e^{it}$，得$d\zeta = i\zeta \, dt$，并利用第二部分。由此得到$f$的公式；在$z = 0$处它表现为平均值性质。核是实函数，因此实部给出@eq:harm-poisson关于$u = \operatorname{Re} f$的表达式。一个调和$u$在$\bar{\mathbb{D}}$的邻域内是$\operatorname{Re} f$在圆盘$D(0, R)$上的函数，由@thm:harm-conjugate-exists得出。
:::

::: solution exr:harm-dirichlet-proof
1. 设 $|g| \le M$，设 $c_n$为 $g$的傅里叶系数，因此 $|c_n| \le M$。当 $|z| \le \rho < 1$ 时，级数 $\frac{e^{it} + z}{e^{it} - z} = 1 + 2 \sum_{n \ge 1} z^n e^{-int}$ 在 $t$ 上一致收敛。逐项积分，得到 $H[g](z) = c_0 + 2 \sum_{n \ge 1} c_n z^n$。该幂级数在 $\mathbb{D}$ 上收敛，因此 $H[g]$ 是全纯的，$P[g] = \operatorname{Re} H[g]$ 是调和的。
2. @thm:harm-dirichlet-disc的证明只在$\theta_0$附近用到$g$的连续性，在其他地方用到$g$的有界性。写出$P[g](z) - g(\theta_0) = \frac{1}{2\pi} \int P_r(\theta - t)(g(t) - g(\theta_0)) \, dt$。选取$\delta$，使当$|t - \theta_0| < \delta$时$|g(t) - g(\theta_0)| < \varepsilon$成立。这部分积分小于$\varepsilon$。当$|\theta - \theta_0| < \delta/2$时，其余部分至多为$2M \max_{\delta/2 \le |s| \le \pi} P_r(s)$，由@prop:harm-kernel-properties可知它趋于$0$。
3. 旋转圆盘，使 $\theta_0 = 0$。设 $s$ 是 @eq:harm-step 中的阶梯函数，在 $(-\pi, 0)$ 上取值 $s = 0$，在 $(0, \pi)$ 上取值 $s = 1$。令 $d = g(0^+) - g(0^-)$，$h = g - ds$。函数 $h$ 在 $0$ 处的两个单侧极限都是 $g(0^-)$，所以改动一个值之后，$h$ 在 $0$ 处连续。由第2部分，$P[h](r) \to g(0^-)$。由 @eq:harm-step，对每个 $r$ 都有 $P[s](r) = \frac{1}{2}$。因此 $P[g](r) = P[h](r) + \frac{d}{2} \to \frac{1}{2}(g(0^-) + g(0^+))$。
:::

::: solution exr:harm-harnack-proof
1. 由@eq:harm-harnack与$r = h$，
$$ -\frac{2h}{R + h} u(a) \le u(a + he) - u(a) \le \frac{2h}{R - h} u(a) . $$
除以 $h$，令 $h \to 0$。于是 $|\nabla u(a) \cdot e| \le \frac{2}{R} u(a)$。沿 $\nabla u(a)$ 的方向取 $e$。
2. 函数 $u = \operatorname{Re} \frac{1 + z}{1 - z} = \frac{1 - |z|^2}{|1 - z|^2}$ 在 $\mathbb{D}$ 上为正，且 $u(0) = 1$。由 $\frac{1 + z}{1 - z} = 1 + 2z + 2z^2 + \cdots$ 得 $u = 1 + 2x + \cdots$，所以当 $R = 1$ 时 $|\nabla u(0)| = 2 = \frac{2}{R} u(0)$。
3. 对于 $\mathbb{C}$ 上的正调和函数 $u$，第一部分在每个圆盘 $D(a, R)$ 上成立。所以对所有 $R > 0$ 有 $|\nabla u(a)| \le 2u(a)/R$，且 $\nabla u(a) = 0$。在 $\mathbb{C}$ 上梯度为 $0$ 的函数是常数。
:::

::: solution exr:harm-reflection-proof
1. 令 $g(z) = \overline{f(\bar z)}$。对 $W^*$ 中的 $z$ 和 $z + h$，
$$ \frac{g(z + h) - g(z)}{h} = \overline{\Big( \frac{f(\bar z + \bar h) - f(\bar z)}{\bar h} \Big)} \to \overline{f'(\bar z)} $$
当 $h \to 0$ 时。所以 $g$ 在 $W^*$ 上是全纯的，且 $g'(z) = \overline{f'(\bar z)}$。
2. 由第1部分，$F$ 在 $U^+$ 和 $U^-$ 上是全纯的。它在 $U$ 上连续，因为 $f$ 在 $I$ 上取实值，所以那里 $\overline{f(x)} = f(x)$。取 $I$ 中一点为中心的一个圆盘 $D \subseteq U$。由莫雷拉定理，只需对每个三角形 $T \subseteq D$ 证明 $\oint_{\partial T} F \, dz = 0$。用实轴把 $T$ 切开，分成位于一侧、且有一边或一个顶点落在 $I$ 上的三角形。设 $T$ 是轴上方的一个这样的三角形，$T_\varepsilon$ 是它满足 $\operatorname{Im} z \ge \varepsilon$ 的部分。则 $\oint_{\partial T_\varepsilon} F \, dz = 0$ 由凸集 $D \cap \mathbb{H}$ 上的 @thm:cint-cauchy-disc 得出。当 $\varepsilon \to 0$ 时，路径 $\partial T_\varepsilon$ 趋于 $\partial T$。$F$ 在 $T$ 上一致连续，所以这些积分趋于 $\oint_{\partial T} F \, dz$，而它因此等于 $0$。
:::

::: solution exr:harm-perron
我们给出证明的步骤。每一步仅使用本章所介绍的工具。

1. 设 $v$ 在 $U$ 上于某点取得最大值 $M$。集合 $\{v = M\}$ 在 $U$ 中是闭的。在其中的一点 $b$ 处，$v$ 在小圆上的平均值至少为 $M$，且 $v \le M$，所以 $v = M$ 在这些圆上成立。因此该集合也是开的，于是它就是 $U$。同样，若亚调和函数 $v$ 在每个边界点满足 $\limsup v \le 0$，则它在 $U$ 上满足 $v \le 0$。若 $w = \max(v_1, v_2)$ 满足 $w(a) = v_1(a)$，则 $v_1$ 的平均值至少为 $v_1(a)$，且 $w$ 的平均值至少等于 $v_1$ 的平均值。
2. 把新函数记作 $V$。由 @thm:harm-dirichlet-disc 知它是连续的。在 $D(a, r)$ 上，函数 $v - V$ 是亚调和的，边界值为 $0$，所以由第1部分知 $v \le V$。在 $D(a, r)$ 的点上，$V$ 的平均值性质取等号。在 $\bar D(a, r)$ 之外的点的附近，$V = v$。在圆上的点 $b$ 处，$V(b) = v(b)$ 不超过 $v$ 的平均值，而该平均值不超过 $V$ 的平均值。
3. 常数 $\min g$ 属于 $\mathcal{P}$，第1部分对每个 $v \in \mathcal{P}$ 给出 $v \le \max g$。所以 $u$ 是有限的。固定 $\bar D(a, r) \subseteq U$ 和 $b \in D(a, r)$。取 $v_n \in \mathcal{P}$ 使 $v_n(b) \to u(b)$ 成立。把 $v_n$ 换成 $\max(v_1, \dots, v_n)$，再换成第2部分中的函数。这样得到 $\mathcal{P}$ 中的一个递增函数列，它们在 $D(a, r)$ 上调和的且有上界。@thm:harm-harnack-principle 给出 $D(a, r)$ 上的调和极限 $W \le u$，满足 $W(b) = u(b)$。对另一点 $c$，同样取一个序列，它还取值为 $\max(v_n, w_n)$，其中 $w_n(c) \to u(c)$。新极限 $W'$ 满足 $W \le W' \le u$ 和 $W'(b) = W(b)$。所以 $W - W' \le 0$ 在 $b$ 处取得最大值 $0$，由 @thm:harm-maximum 的第1部分得 $W' = W$。于是 $u(c) = W(c)$，且 $u = W$ 在 $D(a, r)$ 上是调和的。
4. 设 $v \in \mathcal{P}$，$\varepsilon > 0$。函数 $v + \varepsilon \log |z|$ 在 $D'(0, 1)$ 上是亚调和的。它在圆上的上极限至多为 $0$，在 $0$ 处至多为 $-\infty$，因为 $v$ 在 $0$ 附近有上界。由第1部分，它至多为 $0$，所以 $v \le -\varepsilon \log |z|$。令 $\varepsilon \to 0$。则 $v \le 0$，而由 $0 \in \mathcal{P}$ 得 $u = 0$。狄利克雷问题的解会属于 $\mathcal{P}$，所以它至多为 $0$，不可能在 $0$ 处趋于 $1$。
:::

::: solution exr:harm-harnack-removable
1. 设 $|u| \le M$。由 @thm:harm-maximum 得 $|w| \le M$，所以 $|h| \le 2M$，且在 $|z| = \frac{1}{2}$ 上 $h = 0$。函数 $\phi = h + \varepsilon \log(2|z|)$ 在 $\delta < |z| < \frac{1}{2}$ 上是调和的。它在外圆上等于 $0$。在内圆上它至多为 $2M + \varepsilon \log(2\delta)$，当 $\delta$ 很小时此为负。由 @thm:harm-maximum，在环域上 $\phi \le 0$。每个满足 $0 < |z| < \frac{1}{2}$ 的 $z$ 都落在这样的环域中。
2. 当 $\varepsilon \to 0$ 时得 $h \le 0$。对 $-h$ 作同样的论证得 $h \ge 0$。所以在 $0 < |z| < \frac{1}{2}$ 上 $u = w$。令 $u(0) = w(0)$。则 $u$ 在 $0$ 附近调和，从而在 $D(0, 1)$ 上调和。
3. 调和延拓会在 $0$ 处连续，因此在 $0$ 附近有界。但 $\log |z| \to -\infty$ 当 $z \to 0$ 时。不成立的假设是有界性。
:::

::: solution exr:harm-compute
1. 精确值是 $0.7379180882$。程序在 $N = 16$ 时给出 $0.7330827781$，在 $N = 64$ 时给出 $0.7376114319$，在 $N = 256$ 时给出 $0.7378989140$。误差分别为 $4.8 \cdot 10^{-3}$、$3.1 \cdot 10^{-4}$ 和 $1.9 \cdot 10^{-5}$。每一步把 $N$ 乘以 $4$，并把误差除以 $16$，所以误差按 $N^{-2}$ 衰减。在 $N$ 个点上用梯形法则时，被积函数在 $N$ 的整数倍处的傅里叶系数会加到它的平均值上。对 $|\cos t|$，这些系数的大小为 $1/N^2$。对 $d$ 次三角多项式，这些系数的大小为 $r^{N - d}$，所以误差按几何级数衰减。
2. 节点 $(0.5, 0)$ 处的值在 $m = 20$ 时为 $0.731818$（1377 次扫描），在 $m = 40$ 时为 $0.734475$（4971 次扫描），在 $m = 80$ 时为 $0.736057$（18062 次扫描）。误差为 $6.1 \cdot 10^{-3}$、$3.4 \cdot 10^{-3}$ 和 $1.9 \cdot 10^{-3}$，所以按 $h$ 衰减。边界值放在圆附近的网格节点上，而不是圆上，这带来大小为 $h$ 的误差。用 $N = 256$ 计算泊松积分比最细的网格更精确，它只需 $256$ 项，而不是数百万次更新。
:::

::: solution exr:harm-lean
由`HarmonicOnNhd.sub`，两个假设给出一个调和差。对它用平均值性质，平均值变为$(u - w)(c)$，而这按定义就是$u(c) - w(c)$。

```lean
import Mathlib

open InnerProductSpace Metric

/-- The mean value property for one harmonic function. -/
example (u : ℂ → ℝ) (c : ℂ) (R : ℝ) (hu : HarmonicOnNhd u (closedBall c |R|)) :
    Real.circleAverage u c R = u c :=
  hu.circleAverage_eq

/-- The mean of a difference of two harmonic functions. -/
example (u w : ℂ → ℝ) (c : ℂ) (R : ℝ) (hu : HarmonicOnNhd u (closedBall c |R|))
    (hw : HarmonicOnNhd w (closedBall c |R|)) :
    Real.circleAverage (u - w) c R = u c - w c := by
  rw [(hu.sub hw).circleAverage_eq]
  rfl
```
:::

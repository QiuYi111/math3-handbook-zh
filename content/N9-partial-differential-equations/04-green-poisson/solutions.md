---
title: 答案与解法
---

## 自我检测

::: answer chk:pgn-opening
1. $n(n - 2)\omega_n = 4 \cdot 2 \cdot \frac{\pi^2}{2} = 4\pi^2$，所以 $\Phi(x) = \frac{1}{4\pi^2 |x|^2}$。
2. 小球的表面积量级为$\varepsilon^{n-1}$。在第2步中，被积函数的量级为$\Phi$，即$\varepsilon^{2-n}$（或$|\log\varepsilon|$），其乘积趋于$0$。在第4步中，它的量级为$\nabla\Phi$，即$\varepsilon^{1-n}$，乘积不趋于$0$。
3. 无论电荷位于球体何处，每个电荷都贡献自身的量。电通量为$2 - 1 = 1$。
:::

::: answer chk:pgn-representation
1. 由$v = 1$得$\int_U \Delta u \, dx = \int_{\partial U} \partial_\nu u \, dS$。所以$-\int_U f \, dx = \int_{\partial U} h \, dS$：在$U$中产生的热量通过边界散失。
2. 在球面上，$\Phi(y - x)$ 是常数$c$，且$\int \partial_\nu u \, dS = \int_{B(x, r)} \Delta u \, dy = 0$。此外 $-\partial_\nu\Phi = \frac{1}{n\omega_n r^{n-1}}$。因此由@eq:pgn-representation可知，$u(x)$ 是$u$在球面上的平均值。
3. $G_2 \ge G_1$。作为$y$的函数，$G_2 - G_1$是两个函数$h_x$的差。因此它在$U_1$上调和，在$\bar U_1$上连续。在$\partial U_1$上它等于$G_2 \ge 0$。最大值原理给出在$U_1$上$G_2 - G_1 \ge 0$。
:::

::: answer chk:pgn-half-space
1. 密度是$-P(x, y) = -\frac{2a}{4\pi|x - y|^3}$。它在平面中电荷正下方的点处大小最大，此时$|x - y| = a$。该点的密度为$-\frac{1}{2\pi a^2}$。
2. $\frac1\pi \int_{-x_2}^{x_2} \frac{x_2}{y^2 + x_2^2} \, dy = \frac2\pi \arctan 1 = \frac12$.
3. 设 $\varepsilon > 0$，选取$A$，使$|g(y)| \le \varepsilon$在$|y| \ge A$上成立。积分在$|y| \ge A$上的部分至多为$\varepsilon$，因为质量为$1$。对于$x = (0, x_n)$，有$P(x, y) \le \frac{2}{n\omega_n x_n^{n-1}}$。因此当$x_n \to \infty$时，积分在$|y| < A$上的部分趋于$0$。
:::

::: answer chk:pgn-ball
1. $\tilde x = (0, 0, 2)$，比例必须是$|x| = \frac12$。对于北极，距离分别是$\frac12$和$1$。对于$(1, 0, 0)$，距离分别是$\frac{\sqrt5}{2}$和$\sqrt5$。
2. 第4步中用到了它。它使核在所有不靠近$x_0$的点$y$处趋于$0$。第1步中也需要它，因为仅靠$|x - y|^{-n}$不是调和的。
3. 它是$x_1$。函数$x_1$是调和的，且在边界上取值为$y_1$，而且解是唯一的。
:::

::: answer chk:pgn-consequences
1. 由@eq:pgn-harnack（取$R = 2$和$\rho = 1$）可知，它介于$\frac29$和$6$之间。
2. 由@prop:pgn-reflection可知，$v$可延拓为在$\mathbb{R}^n$上的调和函数$V$，且满足$|V(x)| \le 1 + |x|$。由@cor:plp-liouville的第2部分可知，它是仿射函数。它在平面$x_n = 0$上是$0$，因此在$v = c \, x_n$中具有常数$c$，$|c| \le 1$。
3. $x_3$的凯尔文变换是$\frac{x_3}{|x|^3}$。它在$|x| = 1$处取正确的值，并趋于$0$。
:::

::: answer chk:pgn-perron
1. 在第1步中，取最大值使序列$v_k$递增。在第2步中，它给出$S_g$中的一个元素，该元素同时高于$V_k$和$w$。
2. 调和函数是仿射函数，次调和函数是凸函数。满足$v(0) \le g(0)$和$v(1) \le g(1)$的最大凸函数是弦$u_g(x) = (1 - x) g(0) + x \, g(1)$。
3. 球 $B(0, 1)$ 不与壳相交，且 $x_0$ 位于其边界上。因此 $a = 0$ 和 $R = 1$ 是一种选择。
:::

::: answer chk:pgn-irregular
1. 它又是$0$。由最大值原理，$u_g \le 0$。对于$\varepsilon > 0$，函数$\max\big( {-1}, -\varepsilon ( \frac{1}{|x|} - 1 ) \big)$在$0$处取值为$-1$，它属于$S_g$。对于$\varepsilon \to 0$，它在每个$x \in U$处趋于$0$。
2. 是的，是常数$0$。这个例子表明：在$U$上，每个$v \in S_g$至多为$0$，由连续性可知在点$0$处也如此。
3. 满足$0 \le t < 1$的点$t e_1$不是正则点：在这样的点附近，$U$的补集是线段的一部分，因此级数的所有后面各项都是$0$。端点$e_1$位于单位球面上。在$U$处存在一个外球，因此该点是正则点。
:::

::: answer chk:pgn-computing
1. 精确结果是 $1$。因此，该规则对于这个 $x$来说过于粗糙，因为它必须接近球体。关于这个 $x$ 和 $m$ 的所有结果都是无用的。
2. 在充电点$\Phi(x - s_j)$处，势为无穷大，因此$v$在$U$上不是调和函数，在$\bar U$上也不连续。于是最大值原理不适用于$v - u$。
3. 若对$\partial U$中的所有点取最大值，则中心处的误差至多为$2 \cdot 10^{-6}$。仅凭许多点上的最大值，只能说明这一点是可能的。
:::

::: answer chk:pgn-p4-link
1. 这个概率是调和函数：在$|x| = 1$上取$1$，在$|x| = 2$上取$0$。它就是$\frac{2}{|x|} - 1$。
2. 它是$\int G(x, y) \, dy$，因此在球上有$-\Delta u = 1$，在球面上有$u = 0$。由此得$u = \frac16 (1 - |x|^2)$，并且$u(0) = \frac16$。
:::

## 练习题

::: solution exr:pgn-harmonic
设当$i = j$时$\delta_{ij}$取$1$，否则取$0$。由$\partial_i \Phi = -\frac{1}{n\omega_n} x_i |x|^{-n}$和$\partial_j |x|^{-n} = -n x_j |x|^{-n-2}$得
$$ \partial_j \partial_i \Phi(x) = -\frac{1}{n\omega_n} \Big( \frac{\delta_{ij}}{|x|^n} - \frac{n x_i x_j}{|x|^{n+2}} \Big) . $$
令$j = i$并相加。$\delta_{ii}$之和为$n$，$x_i^2$之和为$|x|^2$。所以$\Delta\Phi = -\frac{1}{n\omega_n} \big( n|x|^{-n} - n|x|^{-n} \big) = 0$。
:::

::: solution exr:pgn-cube-flux
在球面上，$\nabla\Phi \cdot \frac{x}{r} = -\frac{1}{n\omega_n r^{n-1}}$，而面积为$n\omega_n r^{n-1}$。因此乘积为$-1$。

从立方体中挖去球$\bar B(0, \frac12)$。在其余部分，$\nabla\Phi$的散度为$0$。由散度定理，流出立方体的通量等于流出球面的通量，所以为$-1$。不改变$\Phi$的旋转和反射会互换这六个面。所以流出每个面的通量为$-\frac16$。
:::

::: solution exr:pgn-quarter-plane
1. 对于$y_2 = 0$，点$y$到$(a, b)$和$(a, -b)$的距离相等，到$(-a, b)$和$(-a, -b)$的距离也相等。因此商为$1$，对数为$0$。对于$y_1 = 0$，配对是$(a, b), (-a, b)$和$(a, -b), (-a, -b)$。
2. 极角$\theta$是象限上的调和函数，因为它是对数函数的虚部。在边$x_2 = 0$上它等于$0$，在边$x_1 = 0$上它等于$\frac\pi2$。所以$u = 1 - \frac{2\theta}{\pi}$有界，且取到了正确的值。在$(\sqrt3, 1)$处，角度为$\frac\pi6$，并且$u = \frac23$。
:::

::: solution exr:pgn-center
$K(0, y) = \frac{r^2}{n\omega_n r \cdot r^n} = \frac{1}{n\omega_n r^{n-1}}$就是用$1$除以球面的面积。因此，$x = 0$处的泊松公式就是平均值性质。若$x \ne 0$，则$|x - y|$依赖于$y$，$K(x, y)$也是如此。所以只有$x = 0$具有这一性质。
:::

::: solution exr:pgn-shell
如同@ex:pgn-uniform-ball，半径为$s$的薄壳增加$\frac{s^2}{\max(s, |x|)} \, ds$。在$\rho = |x|$中：

- 对于$\rho \le a$，$u = \int_a^b s \, ds = \frac{b^2 - a^2}{2}$。
- 对于$a \le \rho \le b$，$u = \int_a^\rho \frac{s^2}{\rho} \, ds + \int_\rho^b s \, ds = \frac{b^2}{2} - \frac{\rho^2}{6} - \frac{a^3}{3\rho}$。
- 对于$\rho \ge b$，$u = \int_a^b \frac{s^2}{\rho} \, ds = \frac{b^3 - a^3}{3\rho}$。

电势在空腔内恒定，因此该处的场强为$0$。在两个半径之间，场强为$-u' = \frac{\rho}{3} - \frac{a^3}{3\rho^2}$，且逐渐增大。在外侧区域，场强为$\frac{b^3 - a^3}{3\rho^2}$，且逐渐减小。因此，场强最强的位置在最外表面$\rho = b$。
:::

::: solution exr:pgn-symmetry
*第1部分.* 对每个$x$，函数$h_x$解一个狄利克雷问题，由@cor:plp-uniqueness可知解只有一个。

*第2部分.* 固定$x$，记作$v(y) = G(x, y)$。当$y \to x$时，$\Phi(y - x) \to \infty$，并且$h_x$有界，所以$v \to \infty$。于是对很小的$\varepsilon$，在$\bar B(x, \varepsilon) \setminus \{x\}$上有$v > 0$。在$U \setminus \bar B(x, \varepsilon)$上，函数$v$是调和函数。它在闭包上连续，在边界上等于$0$或取正值。由最大值原理得$v \ge 0$。

现在设$U$连通。那么$U \setminus \{x\}$也连通，因为$n \ge 2$。假设对$U$中某个$y \ne x$有$v(y) = 0$。那么调和函数$v \ge 0$在$y$处达到最小值。对$-v$应用@thm:plp-strong-maximum，可得在$U \setminus \{x\}$上$0$。但在$x$附近$v > 0$。

*第3部分.* 设$x \ne y$，并设$v = G(x, \cdot)$和$w = G(y, \cdot)$。取$\varepsilon$足够小，使以$x$和$y$为中心、半径为$\varepsilon$的闭球两两不相交，并且都包含在$U$中。设$V_\varepsilon$为从$U$中挖去这些球所得的区域。在$\bar V_\varepsilon$附近，两个函数都是$C^2$类的，并且在$V_\varepsilon$上是调和函数。在$\partial U$上，两者都取$0$。因此，第二个恒等式在$V_\varepsilon$上为
$$ 0 = \int_{\partial B(x, \varepsilon)} (v \, \partial_\nu w - w \, \partial_\nu v) \, dS + \int_{\partial B(y, \varepsilon)} (v \, \partial_\nu w - w \, \partial_\nu v) \, dS , $$
其中$\nu$指向球内。在$x$附近，函数$w$是$C^2$类的，并且$v = \Phi(\cdot - x) - h_x$。如同@thm:pgn-representation的证明中的第2步，当$\varepsilon \to 0$时，第一个积分趋于$-w(x)$。含$h_x$的那部分趋于$0$，因为其被积函数有界。在第二个球面上，$v$和$w$互换角色，积分趋于$+v(y)$。所以$v(y) = w(x)$，即$G(x, y) = G(y, x)$。
:::

::: solution exr:pgn-harnack-three
首先，设$u$在包含该闭球的某个开集上是调和函数。当$|x| = \frac12$且$|y| = 1$时，距离介于$\frac12$和$\frac32$之间。所以
$$ 4\pi K(x, y) = \frac{3/4}{|x - y|^3} \quad \text{lies between} \quad \frac{3/4}{27/8} = \frac29 \quad \text{and} \quad \frac{3/4}{1/8} = 6 . $$
乘以$u(y) \ge 0$，并在球面上取平均；对于因子$1$，这个平均值为$u(0)$。一般情形应用@prop:pgn-harnack，其证明用到更小的球和取极限。

设$u(x) = \frac{1 - |x|^2}{|x - e_1|^3}$，即$4\pi K(x, e_1)$。它是正的调和函数，满足$u(0) = 1$。在$\frac12 e_1$处等于$\frac{3/4}{1/8} = 6$，在$-\frac12 e_1$处等于$\frac{3/4}{27/8} = \frac29$。
:::

::: solution exr:pgn-half-ball
1. 设当$|y| = 1$且$y_n \ge 0$时$g(y) = u(y)$，当$y_n < 0$时$g(y) = -u(y^*)$。由于当$y_n = 0$时$u = 0$，$g$是连续的。设$V$是它的泊松积分。我们有$|x^* - y| = |x - y^*|$，并且反射不改变$dS$。所以
$$ V(x^*) = \int K(x^*, y) g(y) \, dS(y) = \int K(x, y^*) g(y) \, dS(y) = \int K(x, y) g(y^*) \, dS(y) = -V(x) . $$
   因此，当$x_n = 0$时$V = 0$。在$B^+$的边界上，函数$V$和$u$相等。由唯一性，在$B^+$上$V = u$，并且$V$就是所求的延拓。
2. 函数$V$在球上是调和函数，且当$x_n = 0$时$V = \partial_n V = 0$。我们来证明：在满足$x_n = 0$的点处，$V$的所有导数都是$0$。沿$e_1, \dots, e_{n-1}$方向对$V$和对$\partial_n V$求导，在那里都是$0$。凡含有至少两个因子$\partial_n$的导数，都可以通过反复使用$\partial_n^2 V = -(\partial_1^2 + \dots + \partial_{n-1}^2) V$化归为上述导数。因此，$V$在$0$处的泰勒级数为$0$。由@prop:plp-analytic及其后的注记可知，在球上$V = 0$。
:::

::: solution exr:pgn-half-ball-green
设$G$是球在$r = 1$时的格林函数@eq:pgn-ball-green。我们断言，对$x \in B^+$有$G^+(x, y) = G(x, y) - G(x^*, y)$。

作为$y$的函数，$G(x^*, y)$在$B^+$上是调和的，在$\bar B^+$上连续，因为它的极点$x^*$在平面下方。因此$G^+ = \Phi(y - x) - h(y)$，其中$h$在$\bar B^+$上连续，在$B^+$上是调和的。当$|y| = 1$时，两项都等于$0$。当$y_n = 0$时，有$y = y^*$。$G$的公式只含距离，所以$G(x^*, y) = G(x, y^*) = G(x, y)$。于是在$B^+$的整个边界上$G^+ = 0$，由唯一性可知它就是格林函数。

当$n = 3$时有四个电荷：$1$在$x$，$-\frac{1}{|x|}$在$\tilde x = \frac{x}{|x|^2}$，$-1$在$x^*$，以及$+\frac{1}{|x|}$在$\tilde x$的反射点。
:::

::: solution exr:pgn-kelvin
设$\rho = |x|$。则$J_{ij} = \partial_j \sigma_i = \rho^{-2} \big( \delta_{ij} - \frac{2 x_i x_j}{\rho^2} \big)$，其中当$i = j$时$\delta_{ij}$取$1$，否则取$0$。括号中的矩阵是反射矩阵，因此$J$对称，且$J J^{\mathsf T} = \rho^{-4} I$。径向拉普拉斯算子（@eq:plp-radial-laplacian）给出$\Delta \rho^{-2} = (-2)(n - 4) \rho^{-4}$。因此
$$ \Delta \sigma_i = x_i \, \Delta \rho^{-2} + 2 \, \partial_i \rho^{-2} = \big( {-2(n - 4)} - 4 \big) x_i \rho^{-4} = (4 - 2n) \, x_i \rho^{-4} . $$

设 $w(x) = u(\sigma(x))$，并设 $\nabla u$ 和 $\Delta u$ 为在 $\sigma(x)$ 处的值。链式法则给出
$$ \Delta w = \sum_{i, j} (J J^{\mathsf T})_{ij} \, \partial_i \partial_j u + \nabla u \cdot \Delta\sigma = \rho^{-4} \Delta u + (4 - 2n) \rho^{-4} \, x \cdot \nabla u , $$
$$ x \cdot \nabla w = (J x) \cdot \nabla u = -\rho^{-2} \, x \cdot \nabla u . $$
函数$\rho^{2-n}$是调和的，其梯度为$(2 - n) \rho^{-n} x$。所以
$$ \Delta(\rho^{2-n} w) = \rho^{2-n} \Delta w + 2 (2 - n) \rho^{-n} \, x \cdot \nabla w = \rho^{-n-2} \Delta u + \big( (4 - 2n) - 2(2 - n) \big) \rho^{-n-2} \, x \cdot \nabla u . $$
最后一个括号是$0$，这个括号是@eq:pgn-kelvin-laplacian。因子$\rho^{-n-2}$永远不为$0$，且$\sigma$把$U^\circ$映射到$U$上。因此，$\mathcal{K}u$是调和的当且仅当$u$是调和的。

最后可得$\sigma(\sigma(x)) = x$和$|\sigma(x)| = \frac1\rho$。所以$\mathcal{K}(\mathcal{K}u)(x) = \rho^{2-n} \cdot \rho^{n-2} \, u(x) = u(x)$。
:::

::: solution exr:pgn-half-space
*调和的。* 由@eq:pgn-gradient，对平面上的$y$有$P(x, y) = -2 \, \partial_n \Phi(x - y)$。调和函数的导数仍是调和的，因此$P$在$x$上是调和的。设$x$保持在闭球$\bar B \subset \mathbb{R}^n_+$内。在$x$中，$P$及其一阶和二阶导数的绝对值至多为$C (1 + |y|)^{-n}$，其中常数$C$依赖于$\bar B$。它在$\mathbb{R}^{n-1}$上可积，且$g$有界。由@thm:mct-parameter-derivative，可在积分号下两次求导，因此$\Delta u = 0$。

*有界。* 由@eq:pgn-half-space-mass，$P > 0$的积分为$1$。所以$|u| \le \sup|g|$。

*边界值。* 设$M = \sup |g|$，$y_0 \in \mathbb{R}^{n-1}$，$\varepsilon > 0$。选择$\delta$，使得当$|y - y_0| < \delta$时$|g(y) - g(y_0)| \le \varepsilon$。令$|x - (y_0, 0)| < \frac\delta2$。对于$|y - y_0| \ge \delta$，我们有$|x - y| \ge |y - y_0| - \frac\delta2 \ge \frac12 |y - y_0|$。所以
$$ |u(x) - g(y_0)| \le \varepsilon + 2M \cdot \frac{2 x_n}{n\omega_n} \int_{|y - y_0| \ge \delta} \frac{2^n \, dy}{|y - y_0|^n} . $$
最后一个积分是有限的，因为幂$n$大于维数$n - 1$。当$x_n \to 0$时，这个界趋于$\varepsilon$。

*唯一性。* 设$w$为两个有界解之差，且在平面上$w = 0$。由@prop:pgn-reflection取$W = \mathbb{R}^n$可知，它可延拓为$\mathbb{R}^n$上的调和函数，且延拓后仍有界。由@cor:plp-liouville，它是常数，且该常数为$0$。
:::

::: solution exr:pgn-exterior-ball
1. 这是@exr:plp-exterior的第二部分。
2. 设$v$解单位球内的狄利克雷问题，边界数据为$g$（@thm:pgn-dirichlet-ball）。令$u = \mathcal{K}v$，则当$|x| \ge 1$时$u(x) = \frac{1}{|x|} v\big( \frac{x}{|x|^2} \big)$。它在$|x| > 1$上调和，在$|x| \ge 1$上连续，且在$|x| = 1$处等于$g$。因为$|v| \le \max|g|$，它在无穷远处趋于$0$。
   对于$|y| = 1$，@eq:pgn-ratio得出$\big| \frac{x}{|x|^2} - y \big| = \frac{|x - y|}{|x|}$。所以
$$ u(x) = \frac{1}{|x|} \cdot \frac{1 - |x|^{-2}}{4\pi} \int \frac{|x|^3 g(y)}{|x - y|^3} \, dS(y) = \frac{|x|^2 - 1}{4\pi} \int_{|y| = 1} \frac{g(y)}{|x - y|^3} \, dS(y) . $$
3. $|x| \, u(x) = v\big( \frac{x}{|x|^2} \big) \to v(0)$是$g$在整个球面上的平均值。从远处看，这个球看起来像一个点电荷$4\pi v(0)$。
:::

::: solution exr:pgn-punctured-disc
1. 假设$u$是一个这样的函数，令$C = \max u$。对于$\varepsilon > 0$，函数$q(x) = \varepsilon \log \frac{1}{|x|}$在$0 < |x| < 1$和$0$上关于圆是调和的。对所有足够小的$s$，在$|x| = s$上有$q \ge C$。在$s < |x| < 1$上的最大值原理给出$u \le q$，因此$u \le q$对$0 < |x| < 1$成立。令$\varepsilon \to 0$。则$u \le 0$对$0 < |x| < 1$成立，且由连续性得$u(0) \le 0$。这与$u(0) = 1$矛盾。
2. 由@prop:plp-radial，解为$\frac{\log |x|}{\log \delta}$。当$\delta = 10^{-6}$且$|x| = \frac12$时，这个值为$\frac{\log 2}{6 \log 10} = 0.0502$。当$\delta \to 0$时，它趋于$0$，但很慢。
:::

::: solution exr:pgn-exterior-cone
1. 我们可以取 $\alpha < \pi$。设 $s = \frac12$ 和 $\beta = r^{1/2} \cos\frac\theta2$。这是 $\sqrt z$ 的实部，因此在射线 $\theta = \pi$ 之外是调和的。在 $U \cap B(0, \rho)$ 中有 $|\theta| \le \pi - \alpha$，且对 $\bar U \cap B(0, \rho)$ 上的所有点都成立，除了 $0$。在 $\cos\frac\theta2 \ge \cos\frac{\pi - \alpha}{2} > 0$ 处。所以 $\beta$ 是连续的，$0$ 在 $0$ 处，且在 $\bar U \cap \bar B(0, \frac\rho2)$ 上其余部分为正。它在 $0$ 附近是一个屏障，而 @lem:pgn-barrier 表明 $0$ 是正则的。
2. 旋转使得该线段为$\theta = \pi$，$0 \le r \le \rho$。取$s = \frac14$，$\beta = r^{1/4} \cos\frac\theta4$。它在射线$\theta = \pi$之外调和，因此在$U \cap B(0, \rho)$上调和。它是关于$\theta$的偶函数，所以从射线两侧的极限一致，且$\beta$在$\mathbb{R}^2$上连续。因为$\cos\frac\theta4 \ge \cos\frac\pi4 > 0$，它除$0$外为正。因此它在$0$附近是一个屏障。

在$\mathbb{R}^3$中此结论不成立：在@ex:pgn-spine中，$U$的补集包含一条以$0$为端点的线段，且$0$不是正则点。
:::

::: solution exr:pgn-green-essay
1. 由$y \in \partial U$且$t > 0$很小时，$G(x, y - t\nu) \ge 0 = G(x, y)$。所以$\partial_\nu G(x, y) \le 0$。在@eq:pgn-green-solution中取$u = 1$，并取$f = 0$和$g = 1$。这给出$1 = -\int_{\partial U} \partial_\nu G(x, y) \, dS(y)$，所以总电荷为$-1$。墙壁带的是恰好相反的电荷。
2. 当$\Gamma = 4\pi G$时，公式为$u(x) = -\frac{1}{4\pi} \int_{\partial U} u(y) \, \partial_\nu \Gamma(x, y) \, dS(y)$。由第1部分，值$u(x)$是边界值的平均值。在$y$处的权重等于：在$x$处放单位电荷时，被拉向$y$的电荷密度，取相反符号。所以只在$x$处放一个电荷做一次实验，就能对所有边界值给出$u(x)$。
3. 修正 $x$ 与 $0 < |x| < 1$。假设 $h_x$ 存在。令 $h$ 为 @def:pgn-green 在整个球内的函数。则 $w = h_x - h$ 在闭合球上连续，于 $0 < |y| < 1$ 内部及 $0$ 上的球面是调和的。对于 $\varepsilon > 0$，将 $\pm w$ 与 $\varepsilon (\frac{1}{|y|} - 1)$ 如 @ex:pgn-punctured-ball 所示进行比较。由此得到 $w = 0$，且由连续性在 $0$ 处也成立。因此 $h_x(0) = h(0) = \Phi(x) - G(x, 0)$，其中 $G$ 是球的格林函数，且 $G(x, 0) > 0$。但 @def:pgn-green 要求 $h_x(0) = \Phi(x)$。这是矛盾的。从物理角度看，一个点不会带电荷。
:::

::: solution exr:pgn-perron-1923
1. 函数$w$满足$w \ge g$、在$\partial U$上为超调和函数，当且仅当$-w$属于$S_{-g}$。因此$\bar u_g = \inf w = -\sup(-w) = -u_{-g}$。由@thm:pgn-perron，它是调和的。如果$v \in S_g$且$w$如上，那么$v - w$是次调和的，并且在$\partial U$上至多为$0$。因此，在$U$上有$v \le w$。对$v$取上确界，对$w$取下确界。
2. 由@thm:pgn-regular可知，该问题有解$h$。由@thm:pgn-perron、$h = u_g$及对$-g$适用的同一定理可得$-h = u_{-g}$。所以$\bar u_g = h = u_g$。
3. 存在$u_g = 0$，因此$\bar u_g \ge 0$。对于$\varepsilon > 0$，设$w = \min\big( 1, \varepsilon ( \frac{1}{|x|} - 1 ) \big)$满足$w(0) = 1$。它在闭球上连续，在$U$上为超调和函数，作为两个调和函数的最小值。在$\partial U$上它等于$g$。所以$0 \le \bar u_g \le w$，而$\varepsilon \to 0$给出$\bar u_g = 0$。

两种构造在此处一致，尽管共同的函数并不能解决该问题。
:::

::: solution exr:pgn-ellipsoid-square
设$q = 1 - x_1^2 - \frac{x_2^2}{0.64} - \frac{x_3^2}{0.36}$。它在$\partial U$上为$0$，且$\Delta q = -2 \big( 1 + \frac{1}{0.64} + \frac{1}{0.36} \big)$。函数$x_1^2 + c \, q$在$\frac1c = 1 + \frac{1}{0.64} + \frac{1}{0.36}$上调和，因此$c = 0.18725618$。这也就是球心处的值。

该程序给出这些误差，先给出边界上的，再给出内部的。

| $k$ | $s = 1.5$ | $s = 2$ | $s = 3$ | $s = 4$ |
| --- | --- | --- | --- | --- |
| $25$ | $8.0 \cdot 10^{-2}$, $6.0 \cdot 10^{-2}$ | $4.3 \cdot 10^{-2}$, $3.5 \cdot 10^{-2}$ | $1.8 \cdot 10^{-2}$, $1.5 \cdot 10^{-2}$ | $8.6 \cdot 10^{-3}$, $7.1 \cdot 10^{-3}$ |
| $50$ | $3.1 \cdot 10^{-2}$, $2.1 \cdot 10^{-2}$ | $1.2 \cdot 10^{-2}$, $9.4 \cdot 10^{-3}$ | $2.9 \cdot 10^{-3}$, $2.2 \cdot 10^{-3}$ | $8.8 \cdot 10^{-4}$, $6.7 \cdot 10^{-4}$ |
| $100$ | $1.2 \cdot 10^{-2}$, $7.5 \cdot 10^{-3}$ | $2.8 \cdot 10^{-3}$, $1.8 \cdot 10^{-3}$ | $2.5 \cdot 10^{-4}$, $1.3 \cdot 10^{-4}$ | $3.6 \cdot 10^{-5}$, $1.7 \cdot 10^{-5}$ |
| $200$ | $2.0 \cdot 10^{-3}$, $1.1 \cdot 10^{-3}$ | $1.9 \cdot 10^{-4}$, $1.0 \cdot 10^{-4}$ | $4.8 \cdot 10^{-6}$, $2.2 \cdot 10^{-6}$ | $2.3 \cdot 10^{-7}$, $1.0 \cdot 10^{-7}$ |

每种情况下，内部误差都小于边界误差，正如@eq:pgn-error-bound所说。对这些数据，较大的曲面更好。解是多项式，因此在整个空间上调和，远距离电荷的势更光滑。对$s = 2$和$k = 200$，程序在球心处给出$0.18725632$。
:::

::: solution exr:pgn-lean-radial
对所有实数$s$，在 Mathlib 中$s \mapsto s^{-1}$的导数为$-(s^2)^{-1}$，其中$0^{-1} = 0$。

```lean
import Mathlib.Analysis.Calculus.Deriv.Add
import Mathlib.Analysis.Calculus.Deriv.Inv
import Mathlib.Analysis.Calculus.Deriv.Pow
import Mathlib.Tactic.FieldSimp
import Mathlib.Tactic.Ring
import Mathlib.Tactic.Positivity

theorem one_div_radial {r : ℝ} (hr : 0 < r) :
    deriv (deriv fun s : ℝ => s⁻¹) r + 2 / r * deriv (fun s : ℝ => s⁻¹) r = 0 := by
  have h1 : (deriv fun s : ℝ => s⁻¹) = fun s => -(s ^ 2)⁻¹ := by
    funext s
    exact deriv_inv
  have h : HasDerivAt (fun s : ℝ => -(s ^ 2)⁻¹) (2 / r ^ 3) r := by
    have h2 := HasDerivAt.fun_inv (hasDerivAt_pow 2 r) (by positivity)
    refine HasDerivAt.congr_deriv (HasDerivAt.fun_neg h2) ?_
    norm_num
    field_simp
  rw [h1, h.deriv]
  field_simp
  ring
```

纸上可算得$w' = -\frac{1}{r^2}$和$w'' = \frac{2}{r^3}$，所以$w'' + \frac2r w' = \frac{2}{r^3} - \frac{2}{r^3} = 0$。
:::

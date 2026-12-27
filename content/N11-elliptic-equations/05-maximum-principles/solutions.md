---
title: 答案与解法
---

## 检验题的答案

::: answer chk:emx-opening
1. 由$m = u(x_0)$得$-\Delta u(x_0) \le 0$，所以@eq:emx-at-maximum的左边至多为$cm$。
2. 不对。在内点最大值处$u' = 0$且$u'' \le 0$，所以$-u'' + 5u' \ge 0$。但右边是$-1$。
3. $u = \sin x \sin y$：每个二阶导数贡献因子$-1$，所以$-\Delta u = 2u$。
:::

::: answer chk:emx-weak
1. 连续函数$w$在$\bar U$上有最大值，因为$\bar U$是紧的。此外，$\max_{\bar U} e^{k x_1}$必须是有限的。
2. 对于$c \ge 0$：$u \le \max u_+ = 2$且$u \ge -\max u_- = -3$。所以对这些数有$-3 \le u \le 2$，而$c = 0$给不出更好的结果。对介于$1$和$2$之间的边界值，情形$c \ge 0$只给出$0 \le u \le 2$，而$c = 0$给出$1 \le u \le 2$。
3. $u' = -4x^3$且$u'' = -12 x^2$。所以对$x \ne 0$有$-a u'' = 4 |x|^3$和$b u' = -4 |x|^3$。在$0$处，两项都是$0$。该算子不是一致椭圆的：当$x \to 0$时$a(x) \to 0$，所以不存在$a_0 > 0$。
4. $-\Delta u + cu = 0$，其中$c = u^2 \ge 0$。所以$\max_{\bar U} |u| = \max_{\partial U} |u|$。
:::

::: answer chk:emx-strong
1. 不等式$L_+ h < 0$需要$|x|$的下界，因为好的那一项是$-4k^2 a_0 |x|^2$。在中心处，$h$达到最大值，而在那里$L_+ h \ge 0$。
2. 这里$-\Delta u = -2 < 0$，所以$u$不是$c = 0$的上解。对$-\Delta u + cu \ge 0$我们需要$c \ge 2 / x_1^2$，而这个条件在直线附近无界。
3. $u = 1$在一个球里，$u = 0$在另一个球里。
4. $w = 1 - u \ge 0$满足$-\Delta w = -u (1 - u)(1 + u)$，所以$-\Delta w + u(1 + u) w = 0$，其中系数有界。由@cor:emx-positive得$w > 0$或$w = 0$在$U$中。同样的论证也适用于$1 + u$，因为$-u$也是解。
:::

::: answer chk:emx-negative
1. 对$\mu = \pi^2$，函数$w = \sin \pi x$在$U$中为正，并且满足$Lw = 0$。但$u = \sin \pi x$在两端满足$Lu \le 0$和$u \le 0$，在内部满足$u > 0$。
2. 对$n = 2$有$C_2^2 = \frac18$，且$\gamma = 1$。所以需要$|U| < 8$，即$r < \sqrt{8 / \pi} = 1.596$。真正的极限是$r = \sqrt{5.783} = 2.405$。
3. 这里$k = 1$，$100 ( e^d - 1 ) < 1$给出$d < \ln 1.01 = 0.00995$。用余弦可得$d < \frac{\pi}{10} = 0.314$。
:::

::: answer chk:emx-weak-solutions
1. 是的。函数$u_+$属于$H^1(U)$，在$\bar U$上连续，在$\partial U$上$0$。所以由@prop:esb-zero-boundary，它属于$H_0^1(U)$。
2. 在$c u v_k \ge 0$中：在$v_k > 0$处我们有$u > k \ge 0$。
3. 是的。由@cor:emx-solvability，$L$把$H_0^1(U)$一一映到$H^{-1}(U)$上，且存在有界逆算子。这个算子的转置是$L^*$，因为它的形式为$a^*(v, u) = a(u, v)$。所以$L^*$也具有同样的性质。
4. 取$\beta = -B$时，公式给出$u(0) = \frac{e^{-B} - 1 + B}{B^2} \approx \frac1B$。中心处的漂移把边界的冷带了进来。
:::

::: answer chk:emx-bernstein
1. 当$F = G = 0$时，右边是$\frac{2n + 16}{R^2} M^2 \to 0$。所以$\nabla u = 0$，且$u$为常数。这是利奥维尔定理。
2. 由@eq:emx-bochner$\Delta |\nabla u|^2 \ge -2 f'(u) |\nabla u|^2 \ge 0$。在$U$上用@thm:emx-weak，取$L = -\Delta$。
3. $\nabla u$的方程来自对$u$的方程求导，其中出现了$A$的导数。
:::

::: answer chk:emx-moving-planes
1. 对于$0.4 \le x_1 \le 1$。在$x_1 = 1$处值为$4 \cdot 0.4 \cdot 0.6 = 0.96$。
2. 在$\partial \Sigma_\lambda$的弯曲部分上。那里有$u(x) = 0$和$u(x^\lambda) > 0$，所以$w_\lambda$不为负，也不处处为零。
3. 设$m$为使$u$取得最大值的点。函数$u(2m - x)$满足同一方程，在$m$处取值和导数$0$都与它相同。由初值问题的唯一性，得$u(x) = u(2m - x)$。若$m > 0$，则在某个内点$u(2m - 1) = u(1) = 0$，这与$u > 0$矛盾。同样，$m < 0$也不可能，所以$m = 0$。上述论证只用到了$u'(m) = 0$。因此，$0$是$(-1, 1)$中唯一满足$u' = 0$的点，并且对$x > 0$有$u' < 0$。
4. 是的，如果$f(0) < 0$。在$(-\pi, \pi)$上，函数$u = 1 + \cos x$是$f(s) = s - 1$的解，且$u'(\pi) = 0$。若$f(0) \ge 0$，则$-\Delta u + cu = f(0) \ge 0$，其中有界函数为$c = -\frac{f(u) - f(0)}{u}$，并且由@cor:emx-positive得$\varphi'(R) < 0$。
:::

::: answer chk:emx-iteration
1. $f$在$[\frac12, 1]$上递减。所以从$u_{k-1} \le u_k$推不出$f(u_{k-1}) \le f(u_k)$。
2. $\underline u = 0$和$\bar u = 1$，由于$f(0) = 1 \ge 0$，$f(1) = 0$和$0 \le 1$在$\partial U$上。因此存在一个具有$0 \le u \le 1$的解。它不是$0$，因为$f(0) \ne 0$。
3. 恒等式变为$(\lambda_1 - \mu) \int u \varphi_1 \, dx = |\mu| \int u^2 \varphi_1 \, dx$。两边都是正的，这并不矛盾。对$\mu < 0$，当$u > 1$时$f(u) = |\mu| u (u - 1) > 0$，并且可以有取值很大的解。
4. 对$\mu' > \mu$有$-u'' = \mu u (1 - u) \le \mu' u (1 - u)$。以上解$1$作比较，可得$\mu'$有一个解至少为$u$。所以，只要正解唯一，湖水质越好，密度就处处不小于原来。
:::

::: answer chk:emx-computing
1. 各行是$16 \cdot (-1, 2, -1, 0, 0)$、$16 \cdot (0, -1, 2, -1, 0)$和$16 \cdot (0, 0, -1, 2, -1)$。对角线以外的符号正确，各行的和为$0$，并且可以从每一行向左走到相邻行，直到到达点$x = 0$。
2. $h \le \frac{1}{50}$，所以至少有$50$个区间。该层的宽度为$\frac{1}{100}$，小于$h$，所以网格中没有点落在其中。对$h = \frac1{50}$，格式在最后一个内点给出$0$，而该点的解约为$e^{-2} = 0.135$。符号选对了也保证不了精度。
3. 四个角。没有内点以角为邻点。
:::

## 练习题的解答

::: solution exr:emx-ellipse
设$u = s \big( 1 - \frac{x^2}{a^2} - \frac{y^2}{b^2} \big)$。则$-\Delta u = 2s \big( \frac{1}{a^2} + \frac1{b^2} \big)$，所以$s = \frac{a^2 b^2}{2 (a^2 + b^2)}$。由@cor:emx-comparison，这是唯一的解。其最大值为$s$，在中心处取得。当$a \to \infty$时，它趋于$\frac{b^2}2$，即条带$|y| < b$的最大值。
:::

::: solution exr:emx-signs
系数$c$分别为$3$、$-1$、$x_1$、$|x|^2$和$u^2$。在 1、4、5 中有$c \ge 0$；对$u$和$-u$，@thm:emx-weak给出$u = 0$。在 2、3 中只有$c \ge -1$。球夹在两个距离为$2$和$2 < \pi$的平面之间。对$\gamma = 1$和$a_0 = 1$再用一次@exr:emx-narrow，又得$u = 0$。
:::

::: solution exr:emx-not-unique
在正方形$(0, \pi \sqrt2)^2$中，函数$\sin \frac{x}{\sqrt2} \, \sin \frac{y}{\sqrt2}$在边界上为$0$，且$-\Delta u = (\frac12 + \frac12) u$。在$\mathbb{R}^3$中，设$u = \frac{\sin r}{r}$满足$r = |x|$。对径向函数$\Delta u = \frac1r (ru)''$，所以$-\Delta u = \frac{\sin r}{r} = u$。该函数在$0$处光滑，因为它的幂级数只含$r$的偶次幂。当$r = \pi$时它为$0$。所以，在球$B_\pi$中，函数$u$和$0$是两个解。
:::

::: solution exr:emx-two-domains
由@cor:emx-comparison得$u \ge 0$在$U$中成立。所以在$\partial V$上有$v = 0 \le u$，而在$V$中两个右端相等。因此$v \le u$在$V$中成立。在半径为$r$的圆盘中，解为$\frac14 (r^2 - |x|^2)$。半径为$1$的圆盘在正方形内，半径为$\sqrt2$的圆盘包含它。所以$\frac14 \le u(0) \le \frac12$。真实值约为$0.295$。
:::

::: solution exr:emx-narrow
*第 1 部分。* 设$\kappa = \sqrt{\gamma / a_0}$和$w = \cos \big( \kappa (x_1 - \frac d2) \big)$。在闭条带$\kappa |x_1 - \frac d2| \le \frac{\kappa d}2 < \frac\pi2$中有$w > 0$在$\bar U$上成立。我们有$Lw = (a_{11} \kappa^2 + c) w \ge (a_0 \kappa^2 - \gamma) w = 0$。用@prop:emx-supersolution。

*第二部分.* 对于$n = 1$，设$U = (0, \pi / \sqrt\gamma)$和$u = \sin \sqrt\gamma x$。对于$n \ge 2$，设$U = (0, d') \times (0, \ell)^{n-1}$满足$\pi / \sqrt\gamma < d' < d$，且$u = \sin \frac{\pi x_1}{d'} \prod_{j \ge 2} \sin \frac{\pi x_j}{\ell}$。则$u > 0$在$U$中，$u = 0$在$\partial U$上，且$Lu = \big( \frac{\pi^2}{d'^2} + \frac{(n-1) \pi^2}{\ell^2} - \gamma \big) u$。由于$\frac{\pi^2}{d'^2} < \gamma$，这至多为$0$，当$\ell$充分大时成立。
:::

::: solution exr:emx-strip
设$0 < \kappa < \frac\pi d$、$m = \kappa / \sqrt{n - 1}$和
$$ w(x) = \cos \big( \kappa (x_1 - \tfrac d2) \big) \prod_{j = 2}^n \cosh (m x_j) . $$
然后$\Delta w = ( -\kappa^2 + (n - 1) m^2 ) w = 0$。余弦在$\bar S$中至少为$\delta = \cos \frac{\kappa d}2 > 0$，所以$w \ge \delta \cosh (m \max_{j \ge 2} |x_j|)$。设$u \le M$和$\varepsilon > 0$。选取$\rho$，使$\varepsilon \delta \cosh (m \rho) \ge M$成立。在盒子$S \cap \{ |x_j| < \rho, \ j \ge 2 \}$中，函数$u - \varepsilon w$满足$-\Delta (u - \varepsilon w) \le 0$，且在边界上至多为$0$。因此$u \le \varepsilon w$在盒子中成立。这对所有充分大的$\rho$都成立，所以$u \le \varepsilon w$在$S$中成立。对每一点，令$\varepsilon \to 0$。

函数$\sin \frac{\pi x_1}d \, \cosh \frac{\pi x_2}d$是调和的，在$S$中为正，且在$\partial S$上为$0$。它无界。
:::

::: solution exr:emx-corner
*第一部分.* 对于$\nu = -(\cos \theta, \sin \theta)$且$0 < \theta < \frac\pi2$，商为$\frac{0 - u(-t\nu)}{t} = t \cos \theta \sin \theta \to 0$。

*第二部分.* 设$\alpha = \frac\pi\omega$。函数$u = -r^\alpha \sin \alpha \theta$在扇形区域内调和且为负，并在其两侧上为$0$。商为$t^{\alpha - 1} \sin \alpha \theta$。当$\alpha > 1$时它趋于$0$，当$\alpha = 1$时它趋于$\sin \theta > 0$，当$\alpha < 1$时它趋于$\infty$。所以极限为正恰好当$\omega \ge \pi$。这些就是在$0$处有内球的扇形区域。
:::

::: solution exr:emx-cubic
对于两个解 $u, v$，差值 $w = u - v$满足
$$ -\Delta w + (u^2 + uv + v^2) w = 0 , \qquad u^2 + uv + v^2 \ge 0 , $$
并且 $w = 0$ 在 $\partial U$ 上。由 @thm:emx-weak $w = 0$。该定理不要求 $c$ 有界。

设$C$为不等式右侧的常数。则$-\Delta C + C^3 = C^3 \ge f$且$C \ge g$。对于$w = u - C$，可得$-\Delta w + (u^2 + uC + C^2) w = f - C^3 \le 0$，且在$\partial U$上$w \le 0$。所以$u \le C$。对$-u$用同样的论证可得$u \ge -C$。

$u^3$项在每个点都带走热量；当$u = f^{1/3}$时，它等于$f$。所以平衡不需要墙壁。
:::

::: solution exr:emx-large-drift
*第一部分.* 在@eq:emx-exponential中取$a_0 = 1$和$k = 2\beta$，可得$L e^{k x_1} \le -k (k - \beta) e^{k x_1} = -2 \beta^2 e^{2 \beta x_1} \le -2 \beta^2 e^{-2 \beta R}$。所以$z = \frac{e^{2 \beta R}}{2 \beta^2} ( e^{2 \beta R} - e^{2 \beta x_1} )$满足$Lz \ge 1$，且在$\bar U$上满足$z \ge 0$。比较可得$|u| \le z \le \frac{e^{2\beta R}}{2 \beta^2} ( e^{2 \beta R} - e^{-2 \beta R} )$，这就是所求的界。

*第二部分.* 设$z = \frac{x_1 + R}{\beta_1}$。则$Lz = \frac{b_1}{\beta_1} \ge 1$且$z \ge 0$，所以$|u| \le z \le \frac{2R}{\beta_1}$。单向吹的风把热量带走；风越强，$u$越小。在@ex:emx-outward中，两侧的漂移都背离中心。在那里，漂移只是挡住墙壁的冷。
:::

::: solution exr:emx-touching
*第一部分.* 设$L_+ = L + c_-$。它的最后一个系数是$c + c_- = c_+ \ge 0$，且$L_+ u = Lu + c_- u \ge 0$。所以$L_+ (-u) \le 0$，且$-u$在$x_1$处取得最大值$M = 0$。对$c \ge 0$和$M \ge 0$的定理给出$u = 0$。

*第二部分.* 设 $w = v - u \ge 0$。沿从 $(u, \nabla u)$ 到 $(v, \nabla v)$ 的线段，微积分基本定理给出
$$ f(x, v, \nabla v) - f(x, u, \nabla u) = -c \, w - b \cdot \nabla w , $$
其中$c$和$b$是$-\partial_s f$和$-\nabla_p f$在该线段上的积分。它们在$U$中连续。因此$-\Delta w + b \cdot \nabla w + cw = 0$。假设$w(x_1) = 0$，并令$x_2 \in U$。连接$x_1$与$x_2$的一条曲线位于$U$内。该曲线的一个小邻域$V \Subset U$是开集且连通的，且$b$和$c$在$V$中有界。由第1部分$w = 0$在$V$中可知，故$w(x_2) = 0$。

*第三部分.* 在$u = v$和$u \le v$成立的点处，我们也具有$u' = v'$。因此$u$和$v$解同一个初值问题，皮卡-林德洛夫定理给出$u = v$。只需在一点处有$u = v$和$u' = v'$，而不需要阶数$u \le v$。对于$n \ge 2$这却是错误的：调和函数$x_1 x_2$和$0$在$0$处具有相同的值和相同的梯度。
:::

::: solution exr:emx-convex-direction
设$\bar \lambda = \sup_U x_1$，并对$0 < \lambda < \bar \lambda$设$\Sigma_\lambda = U \cap \{ x_1 > \lambda \}$。由凸性和对称性，沿方向$e_1$与$U$相交的直线，其交是一个区间$(-\ell, \ell)$。若$\lambda < x_1 < \ell$，则$-\ell < 2\lambda - x_1 < \ell$。所以对$x \in \Sigma_\lambda$有$x^\lambda \in U$，对$x \in \bar \Sigma_\lambda$有$x^\lambda \in \bar U$。$w_\lambda$的方程与前面相同。

*边界值。* 在平面 $w_\lambda = 0$上。点 $x \in \partial \Sigma_\lambda$满足 $x_1 > \lambda$，因此在 $\partial U$中，所以 $u(x) = 0$且 $w_\lambda(x) = u(x^\lambda) \ge 0$。这足以进行第二步。

*每个连通分支。* 设$V$是$\Sigma_\lambda$的一个连通分支，并假设$w_\lambda \ge 0$。取$x \in V$，沿方向$e_1$把它移到其区间的端点$y$，且$y_1 = \ell$。该路径留在$V$中，直到到达$y$。由于$-\ell < 2\lambda - \ell < \ell$，像$y^\lambda$位于$U$中，且$w_\lambda(y) = u(y^\lambda) > 0$。所以$w_\lambda$在$V$中不$0$，由@cor:emx-positive得$V$中$w_\lambda > 0$。平面上一点$x_0 \in U$是某个小半球的边界点，该半球位于某个连通分支中。这个半球包含以$x_0$为内球的球，并且如前$\partial_1 u(x_0) < 0$。

*移动平面。* 第2步和第3步只用到$\Sigma_\lambda$的体积、一个紧集$K$，以及$u$在$\bar U$上的一致连续性。这些不变。最后，对所有$\lambda \in (0, \bar \lambda)$有$w_\lambda \ge 0$。所以对$x_1 > 0$有$\partial_1 u < 0$，令$\lambda \to 0$得对$x_1 > 0$有$u(-x_1, x') \ge u(x)$。函数$u(-x_1, x')$满足同样的假设，所以等号成立。这里不能对所有方向做第4步。
:::

::: solution exr:emx-serrin
记$\lambda = \lambda^*$，$\Sigma = \Sigma_\lambda$，$T = \{ x_1 = \lambda \}$。

*第一部分.* 由连续性有$\bar \Sigma' \subset \bar U$，所以$w$在$\bar \Sigma$上有定义。它是调和的，因为在$x$和$x^\lambda$处满足$\Delta u = -1$。由@cor:emx-comparison得$u \ge 0$，由@cor:emx-positive得$U$中的$u > 0$。在$T$上$w = 0$，在$\partial \Sigma$的其余部分上$w = u(x^\lambda) \ge 0$。所以$w \ge 0$，由@cor:emx-positive可在每个连通分支上得到结论。

*第二部分.* 设$p \in \partial \Sigma \cap \partial U$，且$p_1 > \lambda$、$p^\lambda \in \partial U$。在$p$附近，帽位于一个$C^2$曲面的一侧，所以$p$是某个连通分支$V$的边界点，且在$V$中有内球。有$w(p) = 0$。在$p^\lambda$附近，集合$\Sigma'$在$U$中，并与$\partial U$相切，所以两边界在此处有相同的法向量。因此$u(x^\lambda)$在$p$处的外法向导数为$\partial_\nu u (p^\lambda) = -\kappa$，$u$在$p$处的外法向导数也为$-\kappa$。所以$\partial_\nu w(p) = 0$。若在$V$中$w > 0$，则与@cor:emx-positive矛盾。所以在$V$中$w = 0$。

*第三部分，导数。* 在$0$附近的$\partial U$上，$u$的梯度是$\kappa$乘以内法向量，所以
$$ \partial_n u = \frac{\kappa}{\sqrt{1 + |\nabla \psi|^2}} , \qquad \partial_i u = -\frac{\kappa \, \partial_i \psi}{\sqrt{1 + |\nabla \psi|^2}} \quad (i < n) \qquad \text{at } (x', \psi(x')) . $$
我们沿$x_j$（$j < n$）在$x' = 0$处求导，其中$\nabla \psi = 0$。得到$\partial_{nj} u(0) = 0$和$\partial_{ij} u(0) = -\kappa \, \partial_{ij} \psi(0)$。函数$w(x) = u(-x_1, x_2, \dots) - u(x)$关于$x_1$是奇函数。所以在$0$处，只有$j \ge 2$时的导数$\partial_1 w = -2 \partial_1 u = 0$和$\partial_{1j} w = -2 \partial_{1j} u$可能不等于$0$。对$j = n$，后一个是$0$。对$2 \le j < n$，它是$2 \kappa \, \partial_{1j} \psi(0)$。帽的像位于$U$，所以当$x_1 > 0$较小时$\psi(x_1, x_2, \dots) - \psi(-x_1, x_2, \dots) \ge 0$。由泰勒公式，左边为$2 x_1 \sum_{j = 2}^{n - 1} \partial_{1j} \psi(0) \, x_j + o(|x'|^2)$。$x_j$可正可负，所以$\partial_{1j} \psi(0) = 0$。因此$w(x) = o(|x|^2)$。

*第三部分，比较。* 设在$0$处的连通分支$V$中$w > 0$。对小的$r$，球$B_r(y)$（$y = r e_n$）位于$U$中，且只在$0$处与$\partial U$相切；其满足$x_1 > 0$的那一半位于$V$中。设$D$为半环：$x_1 > 0$、$\frac r2 < |x - y| < r$，且$h = x_1 \big( e^{-k|x-y|^2} - e^{-kr^2} \big)$。由于$y_1 = 0$，可得
$$ \Delta h = x_1 e^{-k|x - y|^2} \big( 4k^2 |x - y|^2 - 2kn - 4k \big) > 0 \quad \text{in } D $$
对于较大的 $k$。在半球面 $|x - y| = \frac r2$ 上，$x_1 \ge 0$，我们有 $w \ge \delta x_1$ 对于某个 $\delta > 0$ 成立：在满足 $x_1 = 0$ 的点上，这些点位于 $U$ 内，其导数 $\partial_1 w$ 由 @cor:emx-positive 得出为正，而在其他地方 $w > 0$。因此，对于较小的 $\varepsilon > 0$，在 $w \ge \varepsilon h$ 处成立。在 $\partial D$ 的其余部分，我们有 $h = 0 \le w$。通过比较 $w \ge \varepsilon h$ 在 $D$ 中成立。在 $x = (t, 0, \dots, 0, t)$ 处，我们有 $|x - y|^2 = r^2 - 2rt + 2t^2$，所以对于较小的 $t > 0$，有 $h(x) = t e^{-kr^2} ( e^{2krt - 2kt^2} - 1 ) \ge k r e^{-kr^2} t^2$。这与 $w = o(|x|^2)$ 相矛盾。因此，$w = 0$ 在 $V$ 中成立。

*第四部分.* 现在考虑帽状区域的某个分支$V$中的$w = 0$。在$\partial V$位于$T$之外的部分上，有$u(x^\lambda) = u(x) = 0$，因此$x^\lambda \in \partial U$。设$V'$为$V$在映射下的像，且$W = V \cup V' \cup (U \cap T \cap \partial V)$。这个集合是开集：在$U \cap T \cap \partial V$中任一点附近，一个小球有一半位于$V$内，另一半位于$V'$内。$W$的边界点属于$\partial U$，所以$W$在$U$中也是闭集。由于$U$连通，故$W = U$，并且$U$关于$T$对称。

方向$e_1$是任意的。因此，对于每一个方向$e$，集合$U$关于垂直于$e$的平面是对称的。该平面包含$U$的质心，我们称之为$0$。所以$U$在通过$0$的所有反射下保持不变，这些反射将围绕$0$的球面上的每个点映射到另一个点。由于$U$是开集且连通，它是一个球体$B_R$或一个环$\{ \rho < |x| < R \}$。在环状结构中，帽形区域的像会在平面到达$0$之前就离开$U$，即当$2\lambda - R < \rho$时。于是$\lambda^* > 0$，平面的对称性将不包含$0$。因此$U$是一个球体。
:::

::: solution exr:emx-logistic-unique
*第一部分.* 根据@prop:emx-logistic，每个这样的解都满足$0 < u < 1$。因此它位于次解$0$和超解$1$之间，并且对于$v = u_{\max}$，有$u \le v$。我们分别用$v$检验$u$的方程、用$u$检验$v$的方程。两式左边相等，所以
$$ 0 = \mu \int_U \big( u (1 - u) v - v (1 - v) u \big) \, dx = \mu \int_U u v (v - u) \, dx . $$
被积函数非负，且$uv > 0$。因此$u = v$。

*第二部分.* 由@eq:emx-logistic-test得$\int u^2 \varphi_1 = \big( 1 - \frac{\lambda_1}\mu \big) \int u \varphi_1$。根据柯西-施瓦茨不等式$\big( \int u \varphi_1 \big)^2 \le \int u^2 \varphi_1 \int \varphi_1$。两边除以$\int u \varphi_1 > 0$。当$\mu \to \lambda_1$时，$u_\mu$的加权平均值趋于$0$：种群连续地消失，而不是跳变式消失。
:::

::: solution exr:emx-cube
设$Q' = Q \cap \{ x_n > 0 \}$，设$z$为比较函数。我们有$|\varphi| \le M$、$|\Delta \varphi| \le F$和$\varphi = 0$成立于$x_n = 0$。此外
$$ -\Delta z = -\frac{M}{d^2} \big( 2 (n - 1) - 2 (n - 1) \big) + F = F . $$
在$Q'$的边界上：当$0 \le x_n \le d$时，有$x_n ( nd - (n - 1) x_n ) \ge 0$和$x_n (d - x_n) \ge 0$，所以$z \ge 0$。当$|x_i| = d$且$i < n$时，有$z \ge M$。当$x_n = d$时，括号中的值至少为$d^2$，所以$z \ge M$。因此$|\varphi| \le z$在$\partial Q'$上成立，并由@cor:emx-comparison可得它在$Q'$中成立。（如果$u$在$\bar Q$上不连续，就改用更小的立方体，再让它逐渐扩大。）当$x' = 0$且$x_n \to 0$时
$$ |\partial_n u(0)| = \lim \frac{|\varphi(0, x_n)|}{x_n} \le \lim \Big( \frac{M}{d^2} \big( nd - (n - 1) x_n \big) + \frac F2 (d - x_n) \Big) = \frac nd M + \frac d2 F . $$
:::

::: solution exr:emx-gidas
*第一部分.* 设$\lambda_0 = \frac{\rho + R}2$，且$\lambda_0 \le \lambda < R$。帽形区域$\Sigma_\lambda = \{ |x| < R, x_1 > \lambda \}$中的点$x$满足$x^\lambda_1 = 2\lambda - x_1 > 2 \lambda_0 - R = \rho$，因此$|x^\lambda| > \rho$。如同在球体$|x^\lambda| < |x| < R$中一样。所以帽形区域及其像都在$A$中。在曲面部分$u(x) = 0$和$x^\lambda \in A$上，除点$x = R e_1$外都成立；而$\lambda = \lambda_0$在该点成立。因此$w_\lambda \ge 0$在$\partial \Sigma_\lambda$上成立，但它并非处处为$0$。证明的第1至第3步对所有$\lambda > \lambda_0$都成立，并且由连续性可得$w_{\lambda_0} \ge 0$。第1步的结论给出：对于$A$中满足$x_1 = \lambda$的点，当$\lambda_0 \le \lambda < R$时，有$\partial_1 u < 0$。在$x = r e_1$处，这个结论给出的是径向导数，并且任一方向都可以选为$e_1$。

所以最大值为$|x| < \frac{\rho + R}2$。在@fig:emx-annulus(b)中，它有$1 < |x| < \frac32$。

*第二部分.* 对于$x \in \Sigma_\lambda$与$\lambda > 0$，我们有$|x^\lambda| < |x|$，因此$f(|x^\lambda|, s) \ge f(|x|, s)$。故
$$ -\Delta w_\lambda = f(|x^\lambda|, u(x^\lambda)) - f(|x|, u(x)) \ge f(|x|, u(x^\lambda)) - f(|x|, u(x)) = -c_\lambda w_\lambda $$
其中$|c_\lambda| \le \gamma$。因此$-\Delta w_\lambda + c_\lambda w_\lambda \ge 0$。小体积原理和@cor:emx-positive只需要这个不等式。边界值以及第2至第4步保持不变。
:::

::: solution exr:emx-sliding
第一部分：设 $D_\tau = (-a, a - \tau) \times \omega$。在 $D_\tau$ 中有 $-\Delta w_\tau + c_\tau w_\tau = 0$，其中 $|c_\tau| \le \gamma$ 是 $f$ 的利普希茨常数。现在考虑边界情况。对于 $x_1 = -a$ 和 $y \in \omega$，有 $w_\tau = u(-a + \tau, y) + 1 > 0$。对于 $x_1 = a - \tau$，有 $w_\tau = 1 - v(a - \tau, y) \ge 0$。对于 $y \in \partial \omega$，两个函数具有相同的边界值，因此 $w_\tau \ge 0$。函数 $w_\tau$ 在 $\bar D_\tau$ 上属于类 $C^2$。

当$\tau$接近$2a$时，$D_\tau$的体积较小，且由@prop:emx-small-volume可得$w_\tau \ge 0$。设$\tau^*$为所有满足如下条件的$\tau$的下确界：对于所有$\sigma \in [\tau, 2a)$，有$w_\sigma \ge 0$。并假设$\tau^* > 0$。由连续性得$w_{\tau^*} \ge 0$。它在$x_1 = -a$附近不为$0$，而$D_{\tau^*}$是连通的。因此由@cor:emx-positive得$w_{\tau^*} > 0$。选取紧集$K \subset D_{\tau^*}$，使其余部分的体积小于允许体积的一半。当$\tau < \tau^*$接近$\tau^*$时，在$K$上有$w_\tau > 0$，且$|D_\tau \setminus K|$小于允许体积。在$D_\tau \setminus K$的边界上有$w_\tau \ge 0$。因此，在$D_\tau$中$w_\tau \ge 0$成立。这与$\tau^*$的选取矛盾，所以$\tau^* = 0$。

*第二部分.* 当$\tau \to 0$时，第一部分给出$u \ge v$。交换$u$与$v$后可得$v \ge u$。所以$u = v$。进而$w_\tau = u(x + \tau e_1) - u(x) \ge 0$。由上面的论证，对于每个$\tau > 0$，它在$D_\tau$内为正。所以$u$在$x_1$上严格递增。
:::

::: solution exr:emx-first-mu
网格有$100$个区间时，程序给出$(0, 1)$上的$9.88$。该网格有$\lambda_1 = 40000 \sin^2 \frac{\pi}{200} = 9.869$，该区间有$\pi^2 = 9.870$。网格有$20 \times 20$个方格时，程序给出$19.72$。该网格有$\lambda_1 = 3200 \sin^2 \frac{\pi}{40} = 19.698$，该方格有$2 \pi^2 = 19.739$。

二分法的精度为$0.01$。当$\mu$略大于$\lambda_1$时，解接近$s \varphi_1$，且@eq:emx-logistic-test给出$s = \big( 1 - \frac{\lambda_1}\mu \big) \int \varphi_1^2 / \int \varphi_1^3$。当取$\varphi_1 = \sin \pi x$时，积分之比为$\frac{3\pi}8 = 1.178$。因此当$\mu - \lambda_1 < 0.0084$时，有$s < 0.001$。在正方形上，该比值为$1.178^2 = 1.388$，数值为$0.014$。答案比实际值大这些量。在$\lambda_1$附近迭代也较慢，因为每一步步长使迭代值的变化因子接近$1$。
:::

::: solution exr:emx-lean-maximum
在局部极大值处$u' = 0$。由于$u'' > 0$，该点也是局部极小值。因此$u$在该点附近为常数，且在该点处$u'' = 0$。

```lean
import Mathlib

theorem no_local_max (u : ℝ → ℝ) (hu : ContDiffOn ℝ 2 u (Set.Ioo 0 1))
    (h : ∀ x ∈ Set.Ioo (0 : ℝ) 1, -deriv (deriv u) x < 0) :
    ∀ x ∈ Set.Ioo (0 : ℝ) 1, ¬ IsLocalMax u x := by
  intro x hx hmax
  have hc : ContinuousAt u x := hu.continuousOn.continuousAt (isOpen_Ioo.mem_nhds hx)
  have hpos : 0 < deriv (deriv u) x := by linarith [h x hx]
  have hmin := isLocalMin_of_deriv_deriv_pos hpos hmax.deriv_eq_zero hc
  have heq : u =ᶠ[nhds x] fun _ => u x := by
    filter_upwards [hmax, hmin] with y h1 h2 using le_antisymm h1 h2
  have h0 : deriv (deriv u) x = 0 := by
    rw [heq.deriv.deriv_eq]
    simp
  linarith
```
:::

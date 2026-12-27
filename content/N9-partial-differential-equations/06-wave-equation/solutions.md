---
title: 答案与解法
---

## 自我检测

::: answer chk:pwv-opening
1. $c = \sqrt{\tau/\rho}$变为原来的两倍，周期$\frac{2L}{c}$变为原来的一半。
2. 前两个。对于$(x - ct)^3$，这是@eq:pwv-two-waves；对于$x^2 + c^2t^2$，两边都是$2c^2$。对于$\sin x \sin t$，我们有$u_{tt} = -u$和$c^2 u_{xx} = -c^2 u$，所以它只在$c = 1$时是解。
3. $u(x, t) = v(x, ct) = ct$，其中$h = c$。
:::

::: answer chk:pwv-dalembert
1. $\frac12 \big( (x + 2t)^2 + (x - 2t)^2 \big) = x^2 + 4t^2$ 和 $\frac14 \int_{x - 2t}^{x + 2t} y \, dy = \frac18 \big( (x + 2t)^2 - (x - 2t)^2 \big) = xt$。所以 $u = x^2 + 4t^2 + xt$。检验：$u_{tt} = 8 = 4u_{xx}$、$u(x, 0) = x^2$ 和 $u_t(x, 0) = x$。
2. 仅当$10 - t \in [-1, 1]$时$h = 0$成立，即$9 \le t \le 11$。对于$h \ne 0$，它只能同时移动，因为当$t \ge 11$时$h$的积分是常数。不过它可以停在不为$0$的高度。
3. 由@eq:pwv-stability，至多为$0.01 + 5 \cdot 0.02 = 0.11$。
:::

::: answer chk:pwv-reflection
1. $h(0) = 1 \ne 0$。另外两个成立，因为$g(0) = 0$且$g''(0) = 0$。如果对所有$t \ge 0$都有$u(0, t) = 0$，那么$u_t(0, 0) = 0$，而这必定是$h(0)$。
2. $\tilde g(\frac38) = \frac43 \cdot \frac58 = \frac56$ 和 $\tilde g(\frac18) = \frac12$。所以 $u = \frac12 \big( \frac56 + \frac12 \big) = \frac23$。
3. $t = \frac Lc$。那么区间$[x - L, x + L]$是奇函数$\tilde h$的一个完整周期，其积分为$0$。
:::

::: answer chk:pwv-spherical-means
1. $|x + rz|^2 = |x|^2 + 2r \, x \cdot z + r^2$的平均值是$M = |x|^2 + r^2$。于是$\Delta_x M = 2n$，并且$M_{rr} + \frac{n-1}{r} M_r = 2 + 2(n - 1) = 2n$。
2. 它是$\nabla w(x) \cdot z$对一切方向$z$的平均值，而$z$和$-z$处的值相互抵消。
3. $u(\cdot, t)$的平均值有界，即$r \to 0$。因此$F(r - t) = rM \to 0$当$r \to 0$时成立，且对每个$t \in [0, T]$都有$F(-t) = 0$。
:::

::: answer chk:pwv-kirchhoff
1. $M_h(x, t) = |x|^2 + t^2$，所以 $u = t|x|^2 + t^3$。然后 $u_{tt} = 6t = \Delta u$，$u(x, 0) = 0$ 和 $u_t(x, 0) = |x|^2$。
2. 由第一步，$\partial_t^2 N_g = \Delta_x N_g$。在$t = 0$处，函数$N_g(\cdot, 0)$对所有$x$都等于$0$，所以它的拉普拉斯为$0$。
3. 对于$t < 1$整个球位于球体内，且$u(0, t) = t$。对于$t > 1$它在外部，且$u(0, t) = 0$。函数在$x = 0$、$t = 1$处不连续，在其余所有点都连续。
:::

::: answer chk:pwv-poisson
1. 在极坐标中 $\frac{1}{2\pi} \int_0^t \frac{2\pi r}{\sqrt{t^2 - r^2}} \, dr = \big[ -\sqrt{t^2 - r^2} \, \big]_0^t = t$。
2. 仅当$5 < t < 9$时成立，由@prop:pwv-huygens的第1部分得。
3. 不。膜是$\mathbb{R}^2$中的问题。如果$h$不处处为$0$，那么由@eq:pwv-tail取$x = 0$可得：对所有$t > a$都有$u \ge \frac{I}{2\pi t} > 0$，其中$c = 1$。中心只在极限中回到$0$。
:::

::: answer chk:pwv-focus
1. $\frac{1}{2r} \int_{r-t}^{r+t} s^3 \, ds = \frac{(r + t)^4 - (r - t)^4}{8r} = \frac{8r^3t + 8rt^3}{8r} = r^2t + t^3$，如@chk:pwv-kirchhoff所示。
2. $u(0, t) = \gamma(t) + t\gamma'(t)$，以及$\gamma = 0$在$[4, \infty)$上。
3. 上界是$\frac15 (0 + 0 + 1) = 0.2$。值是$0.05$。（函数$h$在那里有一个跳跃，但上界可以取到$h_k$的极限，用一个稍大的球。）
:::

::: answer chk:pwv-sources
1. $M_1 = 1$，所以 $\int_0^t (t - s) \, ds = \frac{t^2}{2}$。另一种形式是 $\frac{1}{4\pi} \int_0^t \frac{4\pi r^2}{r} \, dr = \frac{t^2}{2}$。
2. $t - 500 \, \mathrm{s}$时刻的值，大约早$8$分钟。
3. 它是$u_t$的被积函数在右端点$s = t$处的值，即$N_t(x, 0, t) = f(x, t)$。对于$u_t$，端点处的值是$N(x, 0, t) = 0$。
:::

::: answer chk:pwv-leapfrog
1. 设点为$j = 0$。由@eq:pwv-leapfrog-start，行$U^1$在$j = \pm 1$处为$\frac12$，其余处为$0$。于是$U_j^2 = U_{j+1}^1 + U_{j-1}^1 - U_j^0$在$j = \pm 2$处为$\frac12$，在$j = 0$处为$\frac12 + \frac12 - 1 = 0$。行$U^3$在$j = \pm 3$处为$\frac12$。这是两个向两边分开的脉冲。
2. $q = (2 + \sqrt 3)^2 = 7 + 4\sqrt 3 = 13.93$.
3. 格式是线性的，所以误差本身也是该格式的解，满足$U^0 = 0$。由@prop:pwv-leapfrog的第2部分，经过$1000$步后它的范数至多为$1000 \cdot 10^{-16} = 10^{-13}$。
:::

## 练习题

::: solution exr:pwv-sine
$u = \frac12 \big( \sin(x + ct) + \sin(x - ct) \big) = \sin x \cos ct$。满足$m \in \mathbb{Z}$的点$x = m\pi$始终不动。
:::

::: solution exr:pwv-cosine
$u = \frac{1}{2c} \int_{x - ct}^{x + ct} \cos y \, dy = \frac{1}{2c} \big( \sin(x + ct) - \sin(x - ct) \big) = \frac1c \cos x \sin ct$.
:::

::: solution exr:pwv-domain
$(3, 2)$的依赖域是$[1, 5]$。三角形两边为$x = t$和$x = 6 - t$，所以对其中的每一点$[x - t, x + t] \subseteq [0, 6]$成立，因而$[0, 6]$上的数据已足够。点$(3, 3)$需要全部数据。如果$[4 - t, 4 + t]$与$[0, 1]$相交，即当$t \ge 3$时，$[0, 1]$上的数据可以改变$u(4, t)$。
:::

::: solution exr:pwv-spherical-waves
1. 对于在$\mathbb{R}^3$中的径向函数，有$\Delta u = u_{rr} + \frac2r u_r = \frac1r (ru)_{rr}$。由$ru = F(r - t)$可知，这等于$\frac1r F''(r - t) = u_{tt}$。
2. 如果$u(\cdot, t)$在$0$附近有界，那么当$r \to 0$时$F(r - t) = ru \to 0$。所以对每个$t$都有$F(-t) = 0$，且$F = 0$。只向外传播的波只需要在中心有源。
3. 不。在$\mathbb{R}^2$中，$\Delta u = u_{rr} + \frac1r u_r$，并且$u = \frac{F}{r}$
$$ u_{rr} + \frac1r u_r - u_{tt} = \Big( \frac{F''}{r} - \frac{2F'}{r^2} + \frac{2F}{r^3} \Big) + \Big( \frac{F'}{r^2} - \frac{F}{r^3} \Big) - \frac{F''}{r} = \frac{F}{r^3} - \frac{F'}{r^2} . $$
它对所有$r > 0$和$t$都等于$0$，当且仅当对所有$r > 0$和$s$都有$F(s) = rF'(s)$，所以$F = 0$。
:::

::: solution exr:pwv-parallelogram
设 $u(x, t) = U(\xi, \eta)$，并设 $\xi = x + ct$ 和 $\eta = x - ct$。则 $u_x = U_\xi + U_\eta$ 与 $u_t = c(U_\xi - U_\eta)$，所以 $u_{tt} - c^2 u_{xx} = -4c^2 U_{\xi\eta}$。该方程表示 $U_{\xi\eta} = 0$。

当$t$增加$\alpha$，且$x$增加$c\alpha$时，$\xi$增加$2c\alpha$，而$\eta$保持不变。当$t$增加$\beta$，且$x$减少$c\beta$时，$\eta$减少$2c\beta$，而$\xi$保持不变。因此，在新变量下，闭合平行四边形是一个矩形$R = [\xi_0, \xi_1] \times [\eta_1, \eta_0]$，具有$\xi_1 = \xi_0 + 2c\alpha$和$\eta_1 = \eta_0 - 2c\beta$。由基本定理两次应用得之。
$$ \int_R U_{\xi\eta} \, d\xi \, d\eta = U(\xi_1, \eta_0) - U(\xi_0, \eta_0) - U(\xi_1, \eta_1) + U(\xi_0, \eta_1) . $$
在旧变量中，这些是$(x + c\alpha, t + \alpha)$、$(x, t)$、顶角以及$(x - c\beta, t + \beta)$处的值。如果$u$满足这个方程，左边是$0$，这就是规则。

反之，设这条规则对所有这样的平行四边形都成立。那么$U_{\xi\eta}$在每个小矩形上的积分都是$0$。如果$U_{\xi\eta}$在某点不是$0$，由于它是连续的，它会在该点周围的小矩形内保持同一符号，从而积分不为$0$。所以$U_{\xi\eta} = 0$。
:::

::: solution exr:pwv-free-end
1. 由对所有$t \ge 0$都成立$u_x(0, t) = 0$，可得$g'(0) = u_x(0, 0) = 0$。设$g'(0) = 0$，并设$\tilde g$为其偶延拓。它属于$C^2$类：$\tilde g'$是$g'$的奇延拓，并且连续，因为$g'(0) = 0$；而$\tilde g''$是$g''$的偶延拓。设$u$为关于$\tilde g$和$h = 0$的达朗贝尔解。它关于$x$是偶函数，所以$u_x(0, t) = 0$。因此
$$ u = \tfrac12 \big( g(x + ct) + g(x - ct) \big) \ (x \ge ct) , \qquad u = \tfrac12 \big( g(ct + x) + g(ct - x) \big) \ (0 \le x \le ct) . $$
它是唯一的。如果$u$是解，那么它在$x$中的偶延拓在$\mathbb{R} \times [0, \infty)$上属于$C^2$类，因为$u_x$和$u_{xt}$在$x = 0$处为$0$。它是以$\tilde g$和$0$为数据的方程的解，因此@thm:pwv-dalembert适用。
2. 脉冲及其镜像具有相同的符号，并在$x = 0$处相加。末端上升至高度$2$。
:::

::: solution exr:pwv-right-wave
如果$u = G(x - ct)$，那么$g = G$且$h = -cG' = -cg'$。反之，设$h = -cg'$。那么由@eq:pwv-dalembert得$\frac12 \big( g(x + ct) + g(x - ct) \big) - \frac12 \big( g(x + ct) - g(x - ct) \big) = g(x - ct)$。因此条件是$h = -cg'$。
:::

::: solution exr:pwv-period
设$\tilde g$和$\tilde h$为周期是$2\pi$的奇延拓，并按同样的方式延拓$u$。由@prop:pwv-reflection，$u$由@eq:pwv-dalembert给出。由$\tilde g(y + 2\pi) = \tilde g(y)$和$\tilde g(-y) = -\tilde g(y)$可得
$$ \tilde g(x + t + \pi) = \tilde g(x + t - \pi) = -\tilde g(\pi - x - t) , \qquad \tilde g(x - t - \pi) = -\tilde g(\pi - x + t) . $$
在关于$[x - t - \pi, x + t + \pi]$的$\tilde h$的积分中作代换$y = \pi - y'$。新的区间是$[-x - t, 2\pi - x + t]$和$\tilde h(\pi - y') = -\tilde h(y' - \pi) = -\tilde h(y' + \pi)$。代入$y'' = y' + \pi$后，这等于$-\int_{\pi - x - t}^{3\pi - x + t} \tilde h$。由于一个完整周期的积分为$0$，可以把它舍去，剩下$-\int_{\pi - x - t}^{\pi - x + t} \tilde h$。因此$u(x, t + \pi) = -u(\pi - x, t)$。这一规则用两次，就得到$u(x, t + 2\pi) = u(x, t)$。解$\sin 2x \cos 2t$的周期为$\pi$。
:::

::: solution exr:pwv-duration
1. 由@prop:pwv-huygens代入$ct$代替$t$，$u = 0$用于$ct \le d - a$，并用于$ct \ge d + a$。该音介于$\frac{d - a}{c}$与$\frac{d + a}{c}$之间，且持续时间最多为$\frac{2a}{c}$。这与$d$无关。
2. 从$\frac{99}{340} = 0.291 \, \mathrm{s}$到$\frac{101}{340} = 0.297 \, \mathrm{s}$。持续时间为$\frac{2}{340} \, \mathrm{s}$，即$5.9$毫秒。
:::

::: solution exr:pwv-epd
1. 在积分号下，$M_r = \frac{1}{n\omega_n} \int_{S^{n-1}} \nabla w(x + rz) \cdot z \, d\sigma(z)$。向量场$z \mapsto \nabla w(x + rz)$在闭单位球$\bar B$上属于$C^1$类，其散度为$r \, \Delta w(x + rz)$。在球面上，$z$是向外的单位法向量。因此
$$ M_r = \frac{r}{n\omega_n} \int_{\bar B} \Delta w(x + rz) \, dz = \frac{r^{1-n}}{n\omega_n} \int_{B(x, r)} \Delta w \, dy , $$
以及极坐标形式下的$r^{n-1} M_r = \int_0^r s^{n-1} M_{\Delta w}(x, s) \, ds$。对$r$求导，得到$M_{rr} + \frac{n-1}{r} M_r = M_{\Delta w} = \Delta_x M$。当$w = u(\cdot, t)$时，这等于$M_{\Delta u}$，而由$u_{tt} = \Delta u$得$M_{\Delta u} = M_{u_{tt}} = M_{tt}$。
2. 由第1部分，@eq:pwv-epd中第一个方程右边的式子，对每个在$x$中属于$C^2$类的函数$u$，都等于$M_{\Delta u}$。左边是$M_{u_{tt}}$。因此，$u_{tt} - \Delta u$在每个球面$\partial B(x, r)$上的平均值是$0$。当$r \to 0$时，由于该函数连续，这个平均值趋于$u_{tt}(x, t) - \Delta u(x, t)$。
:::

::: solution exr:pwv-decay
1. 设 $d = |x|$。若 $d = 0$，则 $S$在 $t \ge a$时为空集，在 $t < a$时为整个球面，其面积为 $4\pi t^2 \le 4\pi a^2$。设 $d > 0$，设 $\theta$为 $x$处 $y - x$与 $-x$之间的夹角。对于 $y \in \partial B(x, t)$，条件 $|y| < a$表示 $\cos\theta > \kappa$，且满足 $\kappa = \frac{d^2 + t^2 - a^2}{2dt}$。因此，$S$为空集，或为整个球面，或为一个帽状区域 $\theta < \theta_0$，其面积为 $0 < \theta_0 < \pi$。若为整个球面，则球体 $\bar B(x, t)$包含于 $\bar B(0, a)$，故 $t \le a$。帽状区域的面积为 $2\pi t^2 (1 - \cos\theta_0)$。

   设$\theta_0 \le \frac\pi2$。球冠的边缘是球面$\partial B(0, a)$上半径为$t \sin\theta_0$的圆，所以$t \sin\theta_0 \le a$。由于$0 \le \cos\theta_0 \le 1$，有$1 - \cos\theta_0 \le 1 - \cos^2\theta_0 = \sin^2\theta_0$。面积至多为$2\pi t^2 \sin^2\theta_0 \le 2\pi a^2$。设$\theta_0 > \frac\pi2$。那么球冠包含一个半径为$t$的圆，该圆位于$B(0, a)$中，所以$t \le a$。面积至多为$4\pi t^2 \le 4\pi a^2$。
2. 在@eq:pwv-kirchhoff-surface中，被积函数在$S$之外为$0$，因为当$|y| \ge a$时，$g$、$\nabla g$和$h$都是$0$。它至多为$A + tA_1 + tB$。当$t \ge a$时
$$ |u| \le \frac{4\pi a^2}{4\pi t^2} (A + tA_1 + tB) = \frac at \Big( \frac at A + aA_1 + aB \Big) \le \frac at (A + aA_1 + aB) . $$
对于$t < a$，平均值至多为$A + tA_1 + tB \le A + aA_1 + aB$，且$\frac at > 1$。
3. 当$r = |x| = t \ge \frac a2$时，含$\gamma = 0$的@eq:pwv-radial为$u = \frac{1}{2t} \int_0^{2t} s \, \eta(s) \, ds$，且$2t \ge a$。积分是正的，因为$\eta \ge 0$在$[0, a]$上连续，且不恒为$0$。
:::

::: solution exr:pwv-telegraph
1. 利用$u = e^{-t} v$可得$u_t = e^{-t}(v_t - v)$和$u_{tt} = e^{-t}(v_{tt} - 2v_t + v)$。因此$u_{tt} + 2u_t + u = e^{-t} v_{tt}$，方程变为$v_{tt} = v_{xx}$。数据为$v(x, 0) = g(x)$和$v_t(x, 0) = h(x) + g(x)$。故
$$ u(x, t) = e^{-t} \Big( \frac{g(x + t) + g(x - t)}{2} + \frac12 \int_{x - t}^{x + t} \big( g(y) + h(y) \big) \, dy \Big) . $$
2. 我们有$v = F(x + t) + G(x - t)$，其中$F = \frac12 (g + H)$、$G = \frac12 (g - H)$、$H(x) = \int_{-\infty}^x (g + h) \, dy$，直到一个常数从$F$移到$G$。当$x$很大时，$H$的值为$I = \int_{\mathbb{R}} (g + h) \, dy$。因此，$F$和$G$在有界区间之外都等于$0$，当且仅当$I = 0$。当$I \ne 0$时，水平线$\frac12 e^{-t} I$一直位于两列脉冲之间。两者都等于$\frac12 g$，当且仅当$H = 0$，即$h = -g$：$u = \frac12 e^{-t} \big( g(x + t) + g(x - t) \big)$。衰减使信号的幅度乘以因子$e^{-t}$，却不改变其形状，因为所有部分乘以的是同一个因子。放大器可以把它恢复。奥利弗·亥维赛发现，平衡电缆不会使信号失真。
:::

::: solution exr:pwv-five
1. $\frac1r \partial_r (r^3 M) = \frac1r (3r^2 M + r^3 M_r) = 3rM + r^2 M_r$。当$n = 5$时，@eq:pwv-epd给出$M_{tt} = M_{rr} + \frac4r M_r$。我们有$v_r = 3M + 5rM_r + r^2 M_{rr}$。由方程得$r^2 M_{rr} = r^2 M_{tt} - 4rM_r$，所以$v_r = 3M + rM_r + r^2 M_{tt}$，并且
$$ v_{rr} = 4M_r + rM_{rr} + 2rM_{tt} + r^2 M_{ttr} = 3rM_{tt} + r^2 M_{ttr} = v_{tt} , $$
因为 $rM_{rr} + 4M_r = rM_{tt}$。三阶导数存在，因为 $u \in C^3$。
2. 函数$v$在$\mathbb{R} \times [0, \infty)$上属于$C^2$类，且关于$r$是奇函数。它的数据为$v(r, 0) = \frac1r \partial_r (r^3 M_g) =: \varphi(r)$和$v_t(r, 0) = \frac1r \partial_r (r^3 M_h) =: \psi(r)$。由达朗贝尔公式得$v_r(0, t) = \frac12 \big( \varphi'(t) + \varphi'(-t) \big) + \frac12 \big( \psi(t) - \psi(-t) \big) = \varphi'(t) + \psi(t)$，因为$\varphi'$是偶函数而$\psi$是奇函数。并且$v_r(0, t) = 3M(0, t) = 3u(x, t)$。这就是@eq:pwv-five。
3. 这里出现$g$直到$2$阶的导数，以及$h$直到$1$阶的导数。出现的只有$\partial B(x, t)$上的平均值以及它们对$t$的导数。如果$g$和$h$在包含这个球面的开集上是$0$，那么$u(x, t) = 0$，因此惠更斯原理成立。当$h = |x|^2$时，$M_h = |x|^2 + t^2$，并且
$$ u = \frac{1}{3t} \, \partial_t \big( t^3|x|^2 + t^5 \big) = t|x|^2 + \frac53 t^3 . $$
于是$u_{tt} = 10t$且$\Delta u = 2 \cdot 5 \, t = 10t$。另外，当$t = 0$时，$u = 0$且$u_t = |x|^2$。
:::

::: solution exr:pwv-wall
1. 设$x^* = (x_1, x_2, -x_3)$。奇延拓为$\tilde g(x) = g(x) - g(x^*)$和$\tilde h(x) = h(x) - h(x^*)$，因为$B(p, a)$包含在$x_3 > 0$中。它们分别属于$C^3$类和$C^2$类。设$w$为$\mathbb{R}^3$上以@thm:pwv-kirchhoff给出的$g$和$h$为数据的解。那么$u(x, t) = w(x, t) - w(x^*, t)$的数据为$\tilde g$和$\tilde h$，它满足方程，且对$x = x^*$有$0$。当$x_3 \ge 0$时，数据为$g$和$h$。

   唯一性：设$u$为两个解之差，并一直延伸到墙上都属于$C^2$类。在墙上，$u$以及它沿墙方向的导数和对$t$的导数都为$0$。所以在那里$\partial_3^2 u = u_{tt} - u_{x_1x_1} - u_{x_2x_2} = 0$。如@prop:pwv-reflection的证明中那样，$x_3$中的奇延拓在$\mathbb{R}^3 \times [0, \infty)$上属于$C^2$类。它是以$0$为数据的方程的解，所以由@thm:pwv-kirchhoff得它$0$。
2. $u(x, t) = w(x, t) + w(x^*, t)$。它关于$x_3$是偶函数，所以在墙上$\partial u / \partial x_3 = 0$。对于$x_3 \ge 0$，数据仍然是$g$和$h$。
3. 回声是$\pm w(x^*, t)$，即来自镜像的波；它在$B(p^*, a)$之外为$0$。由@prop:pwv-huygens，声音位于$|x - p| - a < t < |x - p| + a$中，回声位于$|x - p^*| - a < t < |x - p^*| + a$中。因此，回声从$|x - p^*| - a$或更晚的时刻开始。如果$|x - p^*| - |x - p| > 2a$，那么两者之间一定有寂静。这是双曲面的一片中位于$p$一侧的区域，其焦点为$p$和$p^*$。它不是空集，因为在$x = p$处，差值为$2b > 2a$。
:::

::: solution exr:pwv-functions
1. 设 $u(x, t) = U(\xi, \eta)$ 如 @exr:pwv-parallelogram 所示。该规则指出，对所有 $\xi_0 < \xi_1$ 和 $\eta_1 < \eta_0$ 成立 $U(\xi_1, \eta_1) + U(\xi_0, \eta_0) = U(\xi_1, \eta_0) + U(\xi_0, \eta_1)$。如果交换 $\xi_0$ 与 $\xi_1$，或交换 $\eta_0$ 与 $\eta_1$，方程不变，且当其中两个相等时情况是平凡的。因此，该式对所有四个数成立。考虑 $\xi_0 = \eta_0 = 0$：$U(\xi, \eta) = U(\xi, 0) + U(0, \eta) - U(0, 0)$。引入 $F(\xi) = U(\xi, 0)$ 和 $G(\eta) = U(0, \eta) - U(0, 0)$。两者均为连续的。
2. 设$F_k(\xi) = k^2 \int_0^{1/k} \int_0^{1/k} F(\xi + y + z) \, dy \, dz$，并以相同方式构造$G_k$。如同@prop:pwv-generalized的证明中那样，它们属于$C^2$类，并在有界区间上一致收敛于$F$和$G$。因此，$u_k = F_k(x + ct) + G_k(x - ct)$是$C^2$类的解，并且在有界集上一致收敛于$u_k \to u$。
3. 该极限是连续的，因为在有界集上收敛是一致收敛。由@prop:pwv-parallelogram可知，每个$u_k$都满足该规则。该规则只涉及四个值，因此可以取极限。
4. 该规则，即光滑解的极限，为所有连续的$F$和$G$明确地赋予了$F(x + ct) + G(x - ct)$的意义。从这个意义上说，欧拉是对的：被拨动的弦是允许的，而这个公式可以描述它。达朗贝尔说得也对：在拐角处，函数没有二阶导数，因此方程本身在那里不成立。争议的焦点在于“解”的含义，而回答这个问题需要一个他们两人都没有的定义。
:::

::: solution exr:pwv-light-rays
1. 对于$y \ne x$，我们有$|\nabla\varrho| = 1$、$\Delta\varrho = \frac2\varrho$、$\nabla \frac1\varrho = -\frac{1}{\varrho^2} \nabla\varrho$和$\Delta \frac1\varrho = 0$。由链式法则得$\nabla [\varphi] = [\nabla\varphi] - [\varphi_t] \nabla\varrho$，同样地得$\operatorname{div} [\nabla u] = [\Delta u] - [\nabla u_t] \cdot \nabla\varrho$。这三项的散度分别为
$$ \begin{aligned} \operatorname{div} \Big( \frac1\varrho [\nabla u] \Big) &= -\frac{1}{\varrho^2} \nabla\varrho \cdot [\nabla u] + \frac1\varrho [\Delta u] - \frac1\varrho [\nabla u_t] \cdot \nabla\varrho , \\ -\operatorname{div} \Big( [u] \nabla \frac1\varrho \Big) &= \frac{1}{\varrho^2} \nabla\varrho \cdot [\nabla u] - \frac{1}{\varrho^2} [u_t] , \\ \operatorname{div} \Big( \frac1\varrho [u_t] \nabla\varrho \Big) &= -\frac{1}{\varrho^2} [u_t] + \frac1\varrho [\nabla u_t] \cdot \nabla\varrho - \frac1\varrho [u_{tt}] + \frac{2}{\varrho^2} [u_t] . \end{aligned} $$
和是 $\frac1\varrho [\Delta u - u_{tt}] = 0$。所有项在 $y \ne x$处连续，因为 $u \in C^2$。
2. 设$\varepsilon > 0$，且$\bar B(x, \varepsilon) \subseteq U$。由$U \setminus \bar B(x, \varepsilon)$中的散度定理，场$V$通过$\partial U$的通量，等于它通过$\partial B(x, \varepsilon)$的通量，其中法向量$\nabla\varrho$指向远离$x$的方向。在这个球面上
$$ V \cdot \nabla\varrho = \frac1\varepsilon [\nabla u] \cdot \nabla\varrho + \frac{1}{\varepsilon^2} [u] + \frac1\varepsilon [u_t] . $$
首项和末项至多为$\frac C\varepsilon$，而其面积为$4\pi\varepsilon^2$，因此它们所贡献的部分趋于$0$。中间项给出$4\pi$乘以球面上$u(y, t - \varepsilon)$的平均值，这个平均值趋于$4\pi u(x, t)$。通过$\partial U$的通量不依赖于$\varepsilon$，因此它是$4\pi u(x, t)$。
3. 对于$U = B(x, t)$，我们在$\partial U$上有$\varrho = t$，所以$[u] = u(y, 0) = g(y)$、$[u_t] = h(y)$、$[\partial_\nu u] = \nabla g \cdot \frac{y - x}{t}$、$\partial_\nu \varrho = 1$和$\partial_\nu \frac1\varrho = -\frac{1}{t^2}$。积分变为$\frac{1}{4\pi t^2} \int \big( \nabla g \cdot (y - x) + g + th \big) \, dS$。这就是基尔霍夫公式@eq:pwv-kirchhoff-surface。
:::

::: solution exr:pwv-order
1. $\lambda = \frac12$在$t = \frac34$处的误差为$1.73 \cdot 10^{-2}$、$4.47 \cdot 10^{-3}$、$1.12 \cdot 10^{-3}$和$2.81 \cdot 10^{-4}$。相邻项的商为$3.88$、$3.98$和$3.99$，因此阶数为$2$。对于$\lambda = 1$，所有误差都低于$10^{-14}$：这些是舍入误差，正如@prop:pwv-leapfrog第一部分所说。时间$t = 1$会给出错误的图像。在那里，两个波都有$\sin k\pi t = 0$，而速度的误差只在二阶上改变数值。
2. 这些商分别为$1.8678$、$1.8726$和$1.8742$。它们从下方增大，趋于$q = 1.8773$。初始状态包含$\theta$接近$\pi$的波，这些波的因子略小于$q$，因此它们相应地衰减得很慢。
:::

::: solution exr:pwv-lean
$F(x - t)$和$G(x + t)$作为$t$或$x$的函数的规则为`HasDerivAt.comp_const_sub`、`comp_const_add`、`comp_sub_const`和`comp_add_const`。我们先用这些规则求一阶导数（作为函数），再用一次求二阶导数。符号$-1$在$t$中出现两次，而`neg_neg`将它消去。

```lean
import Mathlib.Analysis.Calculus.Deriv.Shift
import Mathlib.Analysis.Calculus.Deriv.Add

theorem two_waves {F G : ℝ → ℝ} (hF : Differentiable ℝ F) (hG : Differentiable ℝ G)
    (hF' : Differentiable ℝ (deriv F)) (hG' : Differentiable ℝ (deriv G)) (x t : ℝ) :
    deriv (fun s => deriv (fun r => F (x - r) + G (x + r)) s) t =
      deriv (fun y => deriv (fun z => F (z - t) + G (z + t)) y) x := by
  have ht : (fun s => deriv (fun r => F (x - r) + G (x + r)) s) =
      fun s => -deriv F (x - s) + deriv G (x + s) := funext fun s =>
    (((hF (x - s)).hasDerivAt.comp_const_sub x s).add
      ((hG (x + s)).hasDerivAt.comp_const_add x s)).deriv
  have hx : (fun y => deriv (fun z => F (z - t) + G (z + t)) y) =
      fun y => deriv F (y - t) + deriv G (y + t) := funext fun y =>
    (((hF (y - t)).hasDerivAt.comp_sub_const y t).add
      ((hG (y + t)).hasDerivAt.comp_add_const y t)).deriv
  have h₁ := ((hF' (x - t)).hasDerivAt.comp_const_sub x t).neg.add
    ((hG' (x + t)).hasDerivAt.comp_const_add x t)
  have h₂ := ((hF' (x - t)).hasDerivAt.comp_sub_const x t).add
    ((hG' (x + t)).hasDerivAt.comp_add_const x t)
  rw [ht, hx]
  exact (h₁.deriv.trans (by rw [neg_neg])).trans h₂.deriv.symm
```
:::

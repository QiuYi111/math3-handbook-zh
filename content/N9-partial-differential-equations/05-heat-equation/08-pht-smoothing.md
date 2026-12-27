---
title: 平滑，以及时间的方向
---

## 解是光滑的

由@thm:pht-cauchy可知，解$K_t * g$在$t > 0$上是光滑的，即使$g$存在跃变。更进一步：在空间和时间的一个小区域内，每一个解都是光滑的，无论外部发生什么。

::: definition def:pht-smoothing (平滑效应) {lean="none: an informal name for the smoothness of solutions for t > 0, not a definition to state"}
一个演化方程具有**平滑效应**，如果其解在每个时刻 $t > 0$ 都具有所有阶的导数，即使其初始数据在 $t = 0$ 不是光滑的。
:::

输运方程没有这种效应：它只是把拐角平移过去，拐角的形状保持不变。

::: proposition prop:pht-interior (内部光滑性) {lean="none: Mathlib has no interior regularity for the heat equation with a cutoff and a heat kernel representation"}
设$U \subset \mathbb{R}^n$为开集，且$u$在$U \times (0, T]$上有连续导数$u_t$、$u_{x_i}$、$u_{x_i x_j}$，并且在其上满足$u_t = \Delta u$。

1. $u$在$U \times (0, T]$上具有所有阶的连续偏导数。
2. 对每个$t \in (0, T]$，函数$x \mapsto u(x, t)$在$U$上是解析的：在每一点的附近，它都等于其泰勒级数之和。
:::

::: proof
计划。第一步，将$u$乘以一个截断函数，并把乘积写成热核的积分。第二步，核的奇点始终不会遇到，因此可以求导。第三步，让$x$变为复数，并使用柯西估计。

第一步：固定$(x_0, t_0)$，其中$x_0 \in U$、$0 < t_0 \le T$。选择$r > 0$，使闭球$|x - x_0| \le 3r$包含于$U$，并令$t_1 = \frac{t_0}{4}$，$t_2 = \frac{t_0}{2}$。取光滑函数$\eta(y)$，它在$|y - x_0| \le 2r$处取$1$，在$|y - x_0| \ge 3r$处取$0$；再取$\theta(s)$，它在$s \le t_1$处取$0$，在$s \ge t_2$处取$1$。这样的函数存在。令$\varphi$为磨光核（@def:lsp-mollifier）。对$\eta$，取$\mathbf{1}_A * \varphi_{r/2}$，其中$A$是球$|y - x_0| \le \frac52 r$。对$\theta$，取一维情形下的$\mathbf{1}_I * \varphi_{t_0/8}$，其中$I = [\frac38 t_0, 2T]$，并将其用于$s \le T$。由@prop:lsp-mollify之后的说明，两者都是光滑的。令$\zeta(y, s) = \eta(y) \theta(s)$和$v = \zeta u$，其中当$\zeta = 0$时$v = 0$。则
$$ v_s - \Delta v = \zeta_s u - 2 \nabla\zeta \cdot \nabla u - u \Delta\zeta = F(y, s) , $$ {#eq:pht-cutoff}
因为$u_s = \Delta u$。函数$F$在$\mathbb{R}^n \times [0, T]$上连续，在$U \times (0, T]$的某个紧子集之外为$0$，因此有界。在$\zeta$为常数的区域上它也为$0$，特别是当$|y - x_0| < 2r$和$s > t_2$时。

固定$x$和$0 < t \le T$。对$0 \le s < t$，令$G(s) = \int K_{t-s}(x - y) v(y, s) \, dy$。积分区域是球$|y - x_0| \le 3r$，被积函数关于$s$有连续导数。因此由@thm:mct-parameter-derivative
$$ G'(s) = \int_{\mathbb{R}^n} \big( -\Delta K_{t-s}(x - y) \, v + K_{t-s}(x - y) \, v_s \big) \, dy = \int_{\mathbb{R}^n} K_{t-s}(x - y) F(y, s) \, dy . $$
在最后一步中，我们通过两次分部积分把拉普拉斯算子移到了$v$上；由于在球的边缘附近$v = 0$，所以没有边界项。现在$G(0) = 0$。当$s \to t$时，有界且一致连续的函数$v$满足界@eq:pht-near-far，由此得到$G(s) \to v(x, t)$。函数$G'$有界于$\sup |F|$。所以
$$ v(x, t) = \int_0^t \int_{\mathbb{R}^n} K_{t-s}(x - y) F(y, s) \, dy \, ds . $$ {#eq:pht-representation}

第二步。令$K(z, \tau) = K_\tau(z)$对$\tau > 0$，令$K(z, \tau) = 0$对$\tau \le 0$。这个函数在去掉原点的$\mathbb{R}^n \times \mathbb{R}$上是光滑的。只需要说明满足$(z, 0)$且$z \ne 0$的点的情形。在这样的点附近，关于$\tau > 0$的每个导数都是有限个项$q(z) \tau^{-l} e^{-|z|^2/(4\tau)}$的和，其中$q$是多项式，$l$是指数；当$\tau \to 0$时（@lem:tay-exp-small），这些项趋于$0$。

现在令$|x - x_0| < r$和$\frac34 t_0 < t \le T$。若$F(y, s) \ne 0$，则$|y - x_0| \ge 2r$或$s \le t_2$。所以
$$ |x - y| \ge r \qquad \text{or} \qquad t - s \ge \tfrac14 t_0 . $$ {#eq:pht-gap}
点$(x - y, t - s)$始终落在一个不含原点的紧集内。在这个紧集上，$K$的所有导数都有界。因此对$v(x, t) = \int_0^T \int_{\mathbb{R}^n} K(x - y, t - s) F(y, s) \, dy \, ds$可以任意多次在积分号下求导，且所得结果连续。对这些$(x, t)$，有$v = u$。这证明了第1部分。

第三步。令$t = t_0$，并把$x$换成一个点$z = x + ix' \in \mathbb{C}^n$，满足$|x - x_0| < r$和$|x'| < \frac r2$。在核中，把$|x - y|^2$换成$\sum_j (z_j - y_j)^2$，其实部为$|x - y|^2 - |x'|^2$。由@eq:pht-gap，分两种情况。若$|x - y| \ge r$，实部至少为$\frac34 r^2$；结合$\tau = t_0 - s$，核不超过$(4\pi\tau)^{-n/2} e^{-3r^2/(16\tau)}$，而它对$\tau > 0$有界。若$\tau \ge \frac14 t_0$，则它不超过$(\pi t_0)^{-n/2} e^{r^2/(4t_0)}$。所以在$(y, s)$上的积分对所有这些$z$都收敛。它是一个有界函数$V(z)$，记为$|V| \le C$，关于$z$连续，并且关于每个$z_j$全纯（@prop:cif-integral-holomorphic）。当$z$为实数时，它等于$u(z, t_0)$。

令$\rho > 0$，满足$\rho\sqrt n < \frac r2$。对满足$|x - x_0| < \frac r2$的实数$x$，所有满足$|z_j - x_j| \le \rho$的$z$都可以取。柯西估计（@thm:cif-estimates）逐个变量使用，得到
$$ |D^\alpha u(x, t_0)| \le C \, \alpha! \, \rho^{-|\alpha|} $$ {#eq:pht-analytic-bound}
对每个多重指标$\alpha$。由$x_0$处的泰勒公式（@thm:taylor-higher-order-rn），在$x_0 + h$处，阶数小于$m$的各阶项之后的余项至多为$C\rho^{-m} \sum_{|\alpha| = m} |h^\alpha| \le C\big( \frac{n|h|}{\rho} \big)^m$。当$|h| < \frac\rho n$时，它随着$m \to \infty$趋于$0$。这就是第2部分。
:::

当$t$时，解虽然光滑，但一般来说不是解析的。在蒂霍诺夫的例子中，$u(0, t) = \varphi(t)$在$t = 0$处的泰勒级数为$0$，而当$t > 0$时它不为$0$。

对于有界数据，$|\partial_{x_i} K_t|$的积分是$\frac{1}{\sqrt{\pi t}}$（@eq:pht-kernel-gradient），因此@thm:pht-cauchy的解满足
$$ |u_{x_i}(x, t)| \le \frac{\sup |g|}{\sqrt{\pi t}} . $$ {#eq:pht-gradient}

## 时间不能倒流

假设我们知道时刻$T$的温度$h$，并求过去的状态。我们要找$\mathbb{R}^n \times (0, T]$上的解，满足$u(\cdot, T) = h$。由@prop:pht-interior的第 2 部分，$h$必定解析。因此，如果$h$有角点，或在某个开集上为$0$但并非处处如此，那么在任何时间区间上都不存在过去状态，无论区间多短。

如果存在过去，那么$h$中的小误差就可能在其中造成巨大的误差。

::: example ex:pht-backward (时间反方向上的误差)
在时刻$t = \frac12$，真实温度为$e^{-1/2} \cos x$。温度计显示$e^{-1/2} \cos x + 0.001 \cos 4x$。这两个函数都有过去，因为$e^{-\omega^2 t} \cos \omega x$是一个解。第一个函数来自$t = 0$时的$\cos x$，第二个来自$\cos x + 0.001 \, e^{8} \cos 4x = \cos x + 2.98 \cos 4x$。时间向后经过半个单位，误差增长了$e^8 = 2981$倍。@fig:pht-backward显示了这两个函数。
:::

::: figure fig:pht-backward {fig=n9-pht-backward width=0.95}
(a) 在$t = \frac12$处的两个温度$e^{-1/2} \cos x$和$e^{-1/2} \cos x + 0.001 \cos 4x$。这两条曲线无法分辨。(b) 它们各自来自$t = 0$处的温度：$\cos x$（细线）和$\cos x + 2.98 \cos 4x$（粗线）。
:::

所以反向问题在任何只看有限个导数的范数下都不是适定的。在正方向上，方程会忘掉短波，没人能从不准的数据中把它们找回来。作变换$t \to -t$，就得到另一个方程$u_t = -\Delta u$。热方程知道时间的方向。

在有界区域上，如果在边界处取值为$0$，那么只要过去存在，它至少是唯一的。第八章用能量法证明了这一点，见[@evans2010，第2.3节]。

::: check chk:pht-smoothing
1. 在$\mathbb{R} \times (0, 1]$上是否存在满足$u_t = u_{xx}$且满足$u(x, 1) = |x|$的解？满足$u(x, 1) = x^2$的解呢？
2. 在@prop:pht-interior的证明中，为何$F(y, s) = 0$适用于$|y - x_0| < 2r$和$s > t_2$？
3. 在时刻$t = 0.1$出现误差$\varepsilon \cos 10x$。它在时刻$t = 0$时有多大？
:::

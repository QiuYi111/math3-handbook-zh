---
title: 答案与解法
---

## 自测

::: answer chk:pht-opening
1. 经过$9$小时。时间随着距离的平方增长。
2. 当$u = x$和$u = x^2 + 2t$时，两边的值分别是$0$和$2$。由$x = t^{1/2} \cdot \frac{x}{\sqrt t}$得$\alpha = -\frac12$，由$x^2 + 2t = t \big( \frac{x^2}{t} + 2 \big)$得$\alpha = -1$。
3. $K_1(0) = (4\pi)^{-1/2} = 0.2821$它按因子$\sqrt{100} = 10$减小。
:::

::: answer chk:pht-cauchy
1. $u(x, t) = 3 + e^{-4t} \cos 2x$，由线性性质及@ex:pht-gaussian。
2. 这里 a = $a = \frac18$，所以当$0 < t < T_a = 2$时成立。
3. @eq:pht-envelope中的界含有因子$(4\pi\tau_0)^{-n/2}$，而$p(z, \frac1t)$仅在$\frac1t \le \frac{1}{\tau_0}$时有界。
4. $u(x, t) = \int_{-\infty}^x K_t(z) \, dz = \frac12 \big( 1 + \operatorname{erf}\big( \frac{x}{\sqrt{4t}} \big) \big)$. 对固定的 $x$，它趋近于 $\frac12$。
:::

::: answer chk:pht-duhamel
1. $e^{-s} \cos x$在时刻$s$开始，变为$e^{-(t-s)} e^{-s} \cos x = e^{-t} \cos x$。所以$u = t e^{-t} \cos x$。检验：$u_t = e^{-t} \cos x - u$和$u_{xx} = -u$。
2. 步骤2中需要$h_{x_i}$和$h_{x_i x_j}$的界，它们保证可以在积分号下求导。步骤3中需要可积的界，步骤4中需要被截去部分的大小估计。
3. 只有第一个，$h(x, t, t - \varepsilon) = 1$。这里$h = 1$和$\Delta h = 0$。
:::

::: answer chk:pht-half-line
1. $\frac{x}{\sqrt{4kt}} = \frac{0.1}{\sqrt{4 \cdot 10^{-6} \cdot 10^4}} = 0.5$温度是$20 \cdot 0.5205 = 10.4$度。
2. 取平方，得$T_0^2$。温度减半，时间变为四分之一，即$24$百万年。
3. 长度与周期的平方根成正比，$35 \, \mathrm{m}$是$3.5 \, \mathrm{m}$的$10$倍。所以周期是$100$年。
:::

::: answer chk:pht-maximum
1. 最大值是$1$，在$(0, 0)$处取得，该点在底边上。最小值是$-2$，在$(\pm 1, 1)$处取得，这些点在两条侧边上。
2. 是的。对每个$T' < T$，定理在$\overline{U_{T'}}$上成立，所以当$t < T$时$u \le \max_{\Gamma_T} u$。由连续性，在$t = T$处也成立。
3. 设$w = \frac{x(1-x)}{2}$。则$w_t = 0 = w_{xx} + 1$，且$w \ge 0 = u$在$\Gamma_T$上成立。由@cor:pht-uniqueness-bounded的第3部分得$u \le w$。
:::

::: answer chk:pht-growth
1. 设 $\sigma = S - t$，则 $\Phi_S = \sigma^{-1/2} e^{x^2/(4\sigma)}$。于是 $\partial_t \Phi_S = \big( \frac{1}{2\sigma} + \frac{x^2}{4\sigma^2} \big) \Phi_S$。另外 $\partial_x \Phi_S = \frac{x}{2\sigma} \Phi_S$，且 $\partial_x^2 \Phi_S = \big( \frac{1}{2\sigma} + \frac{x^2}{4\sigma^2} \big) \Phi_S$。
2. 下界$u \ge -Ae^{a|x|^2}$，也就是把$-u$的估计取负。它成立是因为$u$有界。
3. 是的。选取$a > 0$，使$4aT < 1$。存在数$A$，使$|x| \le Ae^{ax^2}$对所有$x$成立。这样$u$和初值都满足这个界，于是@cor:pht-well-posed适用。
:::

::: answer chk:pht-tychonoff
1. 这里$\varphi' = 2t$、$\varphi'' = 2$以及后面的导数是$0$。所以$u = t^2 + tx^2 + \frac{x^4}{12}$，且$u_t = 2t + x^2 = u_{xx}$。
2. 这是步骤1中关于$t = 0$附近的一致收敛性。含$\frac8t$的第一个界只给出$t \ge \tau_0 > 0$时的一致收敛。
3. $u_x$的所有项都含有$x$的奇次幂，所以$v(0, t) = 0$。但$v$不是$0$。否则对所有$x$都有$u(x, t) = \varphi(t)$，从而$u_{xx} = 0$不等于$u_t = \varphi'(t)$。
:::

::: answer chk:pht-smoothing
1. 对于$|x|$不行，因为它在$0$处不解析（@prop:pht-interior）。对于$x^2$可以：$u = x^2 + 2(t - 1)$。
2. 那里 $\zeta = 1$ 在一个开集上，所以 $\zeta_s$、$\nabla\zeta$ 和 $\Delta\zeta$ 是 $0$。
3. 它是$\varepsilon e^{100 \cdot 0.1} = \varepsilon e^{10}$，约为$22000 \, \varepsilon$。
:::

::: answer chk:pht-schemes
1. 因为$\tau \le 5 \cdot 10^{-5}$。所以至少需要$20000$步。
2. 当$\lambda = \frac12$时，取值是$0, \frac12, 0, \frac12, 0$。当$\lambda = 1$时，取值是$0, 1, -1, 1, 0$。
3. 如果最大的$W_i$在端点处，它就是$0$，由此得到@eq:pht-implicit-maximum第一个界中的$0$。对误差的处理用到了$E_0^k = E_N^k = 0$。
:::

::: answer chk:pht-p4-link
1. $\int_{-1}^1 K_{1/2}(x) \, dx = \operatorname{erf}\big( \frac{1}{\sqrt2} \big) = 0.683$.
2. $u(x, t) = \mathbb{E} \, g(x + B_t) = (K_{t/2} * g)(x)$.
3. 它是$(K_{t/2} * \cos)(0) = e^{-t/2}$。
:::

## 练习题

::: solution exr:pht-kernel-solves
两者都可以用$\big( \frac{x^2}{4t^2} - \frac{1}{2t} \big) K_t(x)$表示。对第二个，$\partial_x K_t = -\frac{x}{2t} K_t$，再求一次导数得$-\frac{1}{2t} K_t + \frac{x^2}{4t^2} K_t$。温度在$x^2 > 2t$处上升，也就是在均方根距离之外；在均方根距离之内则下降。
:::

::: solution exr:pht-polynomial
它们是$x^2 + 2t$、$x^3 + 6xt$和$x^4 + 12x^2 t + 12t^2$。对最后一个，$u_t = 12x^2 + 24t = u_{xx}$。设$T > 0$，选取$a > 0$使$4aT < 1$。多项式$q$对所有$x$和$0 \le t \le T$都满足$|q(x, t)| \le Be^{ax^2}$，其中$B$是一个数。所以初值满足该推论的条件，$q$属于$\mathcal{E}_T$，而解在该集合中唯一。这对每个$T$都成立。
:::

::: solution exr:pht-gaussian-width
取$c = -1$和$n = 3$，得$u = (1 + 4t)^{-3/2} e^{-|x|^2/(1 + 4t)}$。最大值是$(1 + 4t)^{-3/2} = \frac18$，在$1 + 4t = 4$时取得，所以出现在$t = \frac34$。函数$e^{-|x|^2/q}$在$\mathbb{R}^3$上的积分是$(\pi q)^{3/2}$，所以$u$的积分在任何时刻都是$\pi^{3/2}$。
:::

::: solution exr:pht-half-time
我们需要$\frac{1}{2\sqrt t} = 0.47694$，所以$t = \frac{1}{4 \cdot 0.47694^2} = 1.099$。对于层$|x| < b$，函数$u(bx, b^2 t)$是第一个问题的解，所以时间是$1.099 \, b^2$。
:::

::: solution exr:pht-semigroup
我们有：
$$ -\frac{|x - y|^2}{4s} - \frac{|y|^2}{4t} = -\frac{s + t}{4st} \Big| y - \frac{t}{s + t} x \Big|^2 - \frac{|x|^2}{4(s + t)} . $$
确实，含$|y|^2$的项和含$x \cdot y$的项相同，而$|x|^2$时我们需要$\frac{1}{4s} = \frac{t}{4s(s + t)} + \frac{1}{4(s + t)}$，这成立。第一个指数函数在$y$上的积分是$\big( \frac{4\pi st}{s + t} \big)^{n/2}$。连同因子$(4\pi s)^{-n/2} (4\pi t)^{-n/2}$，得到$(4\pi(s + t))^{-n/2}$。所以卷积是$K_{s+t}(x)$。
:::

::: solution exr:pht-decay
1. 对所有$z$都有$K_t(z) \le (4\pi t)^{-n/2}$，且$|u| \le \int K_t(x - y) |g(y)| \, dy$。
2. 由@thm:fub-tonelli，函数$K_t(x - y) g(y)$在$\mathbb{R}^n \times \mathbb{R}^n$上可积，因为$\iint K_t(x - y) |g(y)| \, dx \, dy = \int |g|$。所以@thm:fub-fubini给出$\int u \, dx = \int g(y) \int K_t(x - y) \, dx \, dy = m$。
3. 设$\phi(z) = e^{-|z|^2/4}$。其梯度的长度是$\frac{|z|}{2} \phi(z) \le 1$，所以由中值定理得$|\phi(z) - \phi(z')| \le |z - z'|$。又$|\phi(z) - \phi(z')| \le 1$。由于$t^{n/2} K_t(z) = (4\pi)^{-n/2} \phi(z/\sqrt t)$，
$$ t^{n/2} |u(x, t) - mK_t(x)| \le (4\pi)^{-n/2} \int_{\mathbb{R}^n} \min\Big( 1, \frac{|y|}{\sqrt t} \Big) |g(y)| \, dy . $$
右边的值不依赖于$x$。其被积函数不超过$|g|$，且对每个$y$，当$t \to \infty$时它趋于$0$。由@thm:mct-dominated，积分趋于$0$。
:::

::: solution exr:pht-reaction
1. 设$v = e^{-ct} u$。则$v_t = e^{-ct}(u_t - cu) = v_{xx}$，且$v(\cdot, 0) = g$。所以$u = e^{ct} (K_t * g)$是解，而且是$\mathcal{E}_T$中唯一的解，因为$v$具有唯一性。
2. 当$\mu = c - \frac{\pi^2}{L^2}$时，该函数满足方程。它增长当且仅当$L > \frac{\pi}{\sqrt c}$。
:::

::: solution exr:pht-drift
如果 $v_t = v_{xx}$ 和 $u(x, t) = v(x + bt, t)$，那么 $u_t = bv_x + v_t = bu_x + u_{xx}$。因此得到 $u(x, t) = (K_t * g)(x + bt)$。对于 $g = e^{-x^2}$ 我们得到 $u = (1 + 4t)^{-1/2} e^{-(x + bt)^2/(1 + 4t)}$，其中最大值出现在 $x = -bt$。
:::

::: solution exr:pht-odd
1. 在$u(-x, t) = \int K_t(-x - y) g(y) \, dy$中作代换$y \to -y$，并利用$K_t$是偶函数。结果是$\int K_t(x - y) g(-y) \, dy$，它等于$-u(x, t)$或$u(x, t)$。
2. 设$g$在$(0, \infty)$上有界且可测，定义$u(x, t) = \int_0^\infty (K_t(x - y) + K_t(x + y)) g(y) \, dy$。这是用偶延拓$\tilde g$得到的$K_t * \tilde g$，所以@thm:pht-cauchy给出方程，并在$x_0 > 0$中使$g$连续的点处给出极限$g(x_0)$。由第1部分和光滑性，$u(\cdot, t)$是偶的光滑函数，所以$u_x(0, t) = 0$。
3. 偶延拓就是热层。所以$u(0, t) = \operatorname{erf}\big( \frac{1}{2\sqrt t} \big)$。
:::

::: solution exr:pht-explicit
1. 设$\lambda \le \frac12$，并设所有$U_j^k$都位于$[a, b]$中，且满足$a \le 0 \le b$。当$0 < j < N$时，值$U_j^{k+1}$是其中三个值的加权平均，权重为$\ge 0$且和为$1$，所以它也位于$[a, b]$中，两个端点值$0$也是如此。归纳可得第 1 部分。同样地，$\max_j |E_j^{k+1}| \le \max_j |E_j^k| + r$，归纳可得关于$kr$的界。
2. 设$u_j^k = u(jh, t_k)$。在$t$上用泰勒公式，得$\frac{u_j^{k+1} - u_j^k}{\tau} = u_t(jh, t_k) + \frac\tau2 u_{tt}(jh, \xi)$，其中时间$\xi$介于$t_k$和$t_{k+1}$之间。在$x$上对$u_{j+1}^k$和$u_{j-1}^k$用$4$阶泰勒公式，所得二阶差分与$u_{xx}(jh, t_k)$之差不超过$\frac{h^2}{12} M$。由于$u_t = u_{xx}$（在$t = 0$处由连续性成立），
$$ u_j^{k+1} = \lambda u_{j-1}^k + (1 - 2\lambda) u_j^k + \lambda u_{j+1}^k + \tau\varrho_j^k , \qquad |\varrho_j^k| \le M \Big( \frac\tau2 + \frac{h^2}{12} \Big) . $$
误差$E_j^k = U_j^k - u_j^k$在两端以及$k = 0$时都是$0$。因此用步骤1中取$r = \tau M \big( \frac\tau2 + \frac{h^2}{12} \big)$可得这个界，因为$k\tau = t_k$。
3. 若$U_j^k = q(-1)^j$，则$U_j^{k+1} = q(-1)^j(-\lambda + 1 - 2\lambda - \lambda) = (1 - 4\lambda) q (-1)^j$。当$\lambda > \frac12$时，有$1 - 4\lambda < -1$，所以幂次无界。
:::

::: solution exr:pht-ancient
设 $|u| \le M$。

1. 修正 $t \le 0$ 和 $\tau > 0$。函数 $(x, s) \mapsto u(x, t - \tau + s)$ 在 $0 \le s \le \tau$ 上是有界解，初始值为 $u(\cdot, t - \tau)$，而 $K_s * u(\cdot, t - \tau)$ 是另一个有界解。由 @thm:pht-growth 分别应用于差值及其负值，可知二者相等。取 $s = \tau$。
2. 对于实数 $x, x'$ 我们有
$$ |u(x, t) - u(x', t)| \le M \int_{\mathbb{R}} |K_\tau(x - y) - K_\tau(x' - y)| \, dy \le M |x - x'| \int_{\mathbb{R}} |K_\tau'(z)| \, dz = \frac{M|x - x'|}{\sqrt{\pi\tau}} . $$
第二步把差值写成 $K_\tau'$ 的积分，并交换积分次序。最后一步是 @eq:pht-kernel-gradient。现在令 $\tau \to \infty$，左边与 $\tau$ 无关。所以对每个 $t$，$u(\cdot, t)$ 都是常数。于是 $u_t = u_{xx} = 0$，且 $u$ 为常数。
3. $u = e^{x + t}$.
:::

::: solution exr:pht-periodic
将积分$\mathbb{R}$切分为长度为$1$的区间上的积分。由于$g$具有周期$1$，
$$ u(x, t) = \sum_{j \in \mathbb{Z}} \int_0^1 K_t(x - y + j) g(y) \, dy = \int_0^1 P(x - y) g(y) \, dy , \qquad P(z) = \sum_{j \in \mathbb{Z}} K_t(z + j) . $$
现在 $\int_{\mathbb{R}} K_t = \sum_j \int_0^1 K_t(z + j + s) \, ds$。差值 $|K_t(z + j) - K_t(z + j + s)|$最多为 $\int_{z+j}^{z+j+1} |K_t'|$，适用于 $0 \le s \le 1$。我们对 $j$求和：
$$ |P(z) - 1| \le \int_{\mathbb{R}} |K_t'| = 2K_t(0) = \frac{1}{\sqrt{\pi t}} . $$
所以 $|u - m| = \big| \int_0^1 (P(x - y) - 1) g(y) \, dy \big| \le \frac{1}{\sqrt{\pi t}} \max |g|$。

这个界限并不精确。函数$u(\cdot, s) - m$是周期性的，其平均值为$0$。如果我们从它开始，该界限说明在时间$\frac4\pi$之后，它的最大值至多减半。我们重复这一过程，发现$\max |u(\cdot, t) - m|$呈指数衰减。初始值$\cos 2\pi x$给出了真实的衰减速率$e^{-4\pi^2 t}$。
:::

::: solution exr:pht-mean-value
1. 令 $\sigma = -s$。条件 $(4\pi\sigma)^{-n/2} e^{-|y|^2/(4\sigma)} > r^{-n}$ 等价于 $|y|^2 < 2n\sigma \log\frac{r^2}{4\pi\sigma}$。所以只有当 $0 < \sigma < \frac{r^2}{4\pi}$ 时 $E(r)$ 才非空，且在时刻 $-\sigma$ 的截面是半径为 $\rho(\sigma)$ 的球，其中 $\rho(\sigma)^2 = 2n\sigma \log\frac{r^2}{4\pi\sigma} \to 0$ 作为 $\sigma \to 0$ 的极限。当 $r$ 很小时，$E(r)$ 的闭包位于 $u$ 光滑之处。
2. 因为$K_t$满足热方程，所以$k_s = -\Delta k$。因此$w_s + \Delta w = \frac{k_s}{k} + \frac{\Delta k}{k} - \frac{|\nabla k|^2}{k^2} = -|\nabla w|^2$。由$w = -\frac n2 \log(4\pi\sigma) - \frac{|y|^2}{4\sigma}$得到$\nabla w = -\frac{y}{2\sigma}$。
3. 函数 $\psi$ 在 $E(r)$ 内为正，在每一片的边界上满足 $0$，并且 $\nabla\psi = \nabla w$、$\psi_s = w_s$。在每一片中分部积分，先对 $\psi$，再对 $\frac{\psi^2}{2}$：
$$ \int u |\nabla w|^2 \, dy = -\int \psi (\nabla u \cdot \nabla w + u \Delta w) \, dy = \int \Big( \frac{\psi^2}{2} \Delta u + u \psi w_s + u \psi |\nabla w|^2 \Big) \, dy . $$
这里我们用了 $-\int \psi \nabla\psi \cdot \nabla u = \int \frac{\psi^2}{2} \Delta u$和第2部分。现在 $u\psi w_s = u \big( \frac{\psi^2}{2} \big)_s$。我们在 $s < -\varepsilon$ 上积分，并对 $s$ 分部积分，其中 $\frac{\psi^2}{2}$ 在 $E(r)$ 外延拓为 $0$，延拓后有连续导数。结果为 $-\iint u_s \frac{\psi^2}{2}$ 加上 $s = -\varepsilon$ 处的项 $\int u \frac{\psi^2}{2} \, dy$。在该处 $\psi \le \frac n2 \log\frac{r^2}{4\pi\varepsilon}$，而截面的体积是常数乘以 $\big( \varepsilon \log\frac{r^2}{4\pi\varepsilon} \big)^{n/2}$，所以这一项趋于 $0$。由于 $u_s = \Delta u$，含 $\frac{\psi^2}{2}$ 的项相消。所有积分都收敛：在截面上有 $|\nabla w|^2 \le \frac{n}{2\sigma} \log\frac{r^2}{4\pi\sigma}$，所以其积分至多是某个对数幂乘以 $\sigma^{n/2 - 1}$。
4. 设 $\psi_+ = \max(\psi, 0)$。由第3部分，$I(r) = \iint u |\nabla w|^2 \psi_+ \, dy \, ds$ 对所有满足 $s < 0$ 的 $(y, s)$ 成立。作为 $r$ 的函数，$\psi_+$ 等于 $0$ 或 $w + n\log r$，导数为 $0$ 或 $\frac nr$，除了集合 $\psi = 0$ 之外，而该集合的测度为 $0$。由控制收敛定理，$I'(r) = \frac nr \iint_{E(r)} u |\nabla w|^2 = \frac nr I(r)$。所以 $r^{-n} I(r)$ 是常数。

只需再令 $r \to 0$。设 $c$ 为 $r^{-n} I(r)$ 在 $u = 1$ 处的值。由于 $E(r)$ 收缩到原点，且 $u$ 在该处连续，$r^{-n} I(r) \to c \, u(0, 0)$，因此对所有充分小的 $r$ 都有 $r^{-n} I(r) = c \, u(0, 0)$。对于 $c$，我们使用 $\int_{|y| < \rho} |y|^2 \, dy = \frac{n\omega_n}{n + 2} \rho^{n+2}$ 和变量 $l = \log\frac{r^2}{4\pi\sigma}$，其中 $\rho^2 = 2n\sigma l$，$d\sigma = -\sigma \, dl$：
$$ c = r^{-n} \int \frac{1}{4\sigma^2} \, \frac{n\omega_n}{n + 2} (2n\sigma l)^{n/2 + 1} \, d\sigma = \frac{n\omega_n (2n)^{n/2+1}}{4(n + 2)(4\pi)^{n/2}} \int_0^\infty l^{n/2+1} e^{-nl/2} \, dl . $$
最后一个积分是 $\big( \frac2n \big)^{n/2+2} \Gamma\big( \frac n2 + 2 \big)$，且 $\Gamma\big( \frac n2 + 2 \big) = \frac{n + 2}{2} \Gamma\big( \frac n2 + 1 \big)$。所以 $c = \pi^{-n/2} \omega_n \Gamma\big( \frac n2 + 1 \big) = 1$。当 $|\nabla w|^2 = \frac{|y|^2}{4s^2}$ 时，这就是 @eq:pht-mean-value。
:::

::: solution exr:pht-slow
1. 将$\sqrt t \, y$代入$y$中的$\int K_t(y) g(y) \, dy$。由于$\sqrt t \, K_t(\sqrt t \, y) = K_1(y)$，这就是该命题。
2. 设 $y \ne 0$，且设 $p = \sqrt{\log(1 + ty^2)}$ 和 $q = \sqrt{\log(1 + t)}$。则
$$ p - q = \frac{1}{p + q} \log\frac{1 + ty^2}{1 + t} \to 0 \qquad (t \to \infty) , $$
由于对数趋于 $\log y^2$ 和 $p + q \to \infty$。因此，对于每个 $y \ne 0$，有 $g(\sqrt t \, y) - g(\sqrt t) \to 0$。被积函数 $K_1(y) \big( g(\sqrt t \, y) - g(\sqrt t) \big)$ 至多为 $2K_1(y)$，所以 @thm:mct-dominated 得到 $u(0, t) - g(\sqrt t) \to 0$。数值 $q$ 持续增长至 $\infty$，因此 $g(\sqrt t) = \cos q$ 在任意大的时间点上取值 $1$ 和 $-1$。故而 $u(0, t)$ 会不断接近 $1$ 和 $-1$。
3. 这些数据既不可积，也不具有周期性。
:::

::: solution exr:pht-widder
1. 固定 $t$，并令 $S \le T - t$。设 $\chi$ 连续，满足 $0 \le \chi \le 1$，在 $|y| \le R$ 上 $\chi = 1$，在 $|y| \ge R + 1$ 上 $\chi = 0$。设 $v(x, s) = \int K_s(x - y) \chi(y) u(y, t) \, dy$。数据 $\chi u(\cdot, t)$ 连续且至多为某个 $M$，所以 $v$ 是解，且对 $s \ge 0$ 连续。对于 $|x| \ge r > R + 1$ 和 $0 < s \le S$，@prop:pht-kernel 的第2部分给出 $v(x, s) \le M \int_{|z| \ge r - R - 1} K_s(z) \, dz \le \frac{2SM}{(r - R - 1)^2}$。当 $r$ 很大时，这至多为给定的 $\varepsilon > 0$。在 $(-r, r)$ 上的柱体中，解 $v - \varepsilon$ 在抛物边界上至多为 $u(x, t + s)$：在 $s = 0$ 处因为 $\chi \le 1$，在 $|x| = r$ 处因为 $u \ge 0$。由 @thm:pht-maximum，这在内部也成立。令 $r \to \infty$ 和 $\varepsilon \to 0$。所以 $v \le u(\cdot, t + \cdot)$。令 $R \to \infty$。由单调收敛定理，结论成立。
2. 设 $g = u(\cdot, 0)$。由第1部分，$\int K_T(y) g(y) \, dy \le u(0, T)$ 有限，所以 $G(y) = g(y) e^{-y^2/(4T)}$ 可积。@thm:pht-cauchy 的证明对 $a = \frac{1}{4T}$ 和界 $g = G e^{ay^2}$ 仍然适用，其中可积函数 $G$ 代替了常数 $A$。在第1步中，被积函数多出因子 $G(y)$。在第3步中，对 $|z| > \delta$ 和 $|x| \le R$ 的界为
$$ K_t(z) \, e^{|x - z|^2/(4T)} \le e^{R^2/(2T)} \, (4\pi t)^{-1/2} \, e^{-\delta^2/(8t)} \qquad \Big( t \le \frac T4 \Big) , $$
它趋于 $0$。所以 $K_t * g$ 是 $0 < t < T$ 的解，对 $t \ge 0$ 连续，初始值为 $g$。由第1部分，它至多为 $u$。所以差是 $[0, T)$ 上的解，满足 $\ge 0$，初始值为 $0$。
3. 函数 $u$ 连续，所以 $w$ 具有连续的导数 $w_t = u$。对 $\varepsilon > 0$，令 $w_\varepsilon(x, t) = \int_\varepsilon^t u \, ds$。可以在积分号下求导，所以 $\partial_x^2 w_\varepsilon = \int_\varepsilon^t u_s \, ds = u(x, t) - u(x, \varepsilon)$。于是取数 $\alpha_\varepsilon, \beta_\varepsilon$，有
$$ w_\varepsilon(x, t) = \alpha_\varepsilon + \beta_\varepsilon x + \int_0^x (x - y) \big( u(y, t) - u(y, \varepsilon) \big) \, dy . $$
令 $\varepsilon \to 0$。左边趋于 $w$，且 $u(y, \varepsilon) \to 0$ 在有界集上一致成立。所以 $\alpha_\varepsilon$ 和 $\beta_\varepsilon$ 也收敛，于是 $w = \alpha + \beta x + \int_0^x (x - y) u(y, t) \, dy$。所以 $w_{xx} = u = w_t \ge 0$，且 $w$ 关于 $x$ 是凸的。
4. 由凸性，$w(x, t) \le \frac12 \big( w(x + z, t) + w(x - z, t) \big)$。对 $0 \le z \le 1$ 取平均，得 $w(x, t) \le \frac12 \int_{x-1}^{x+1} w(y, t) \, dy$。在这个区间上 $K_s(y) \ge (4\pi s)^{-1/2} e^{-(|x| + 1)^2/(4s)}$。函数 $w$ 满足第1部分的假设。它对 $t$ 单调递增，因为 $w_t = u \ge 0$。所以当 $t \le T - s$ 时，
$$ w(x, t) \le \sqrt{\pi s} \, e^{(|x| + 1)^2/(4s)} \int_{\mathbb{R}} K_s(y) w(y, t) \, dy \le \sqrt{\pi s} \, e^{(|x| + 1)^2/(4s)} \, w(0, T) . $$
由于 $(|x| + 1)^2 \le 2x^2 + 2$，这是形如 @eq:pht-growth-solution 的界。由 @thm:pht-growth，在 $[0, T - s]$ 上 $w \le 0$。所以在那里有 $w = 0$，且 $u = w_t = 0$。数 $s > 0$ 是任意的，而 $u$ 连续，所以在 $[0, T]$ 上 $u = 0$。第2部分中的区间是 $[0, T)$。我们对每个 $T' < T$ 在 $[0, T']$ 上使用该结果。
5. 在每个 $T > 0$ 下，无论多小，它在 $\mathbb{R} \times (0, T]$ 中都取负值。
:::

::: solution exr:pht-tychonoff-1935
1. 在 $\operatorname{Re} z > 0$ 上，函数 $z^{-p}$ 取对数主支，是全纯的。函数 $(1 + w)^{-p}$ 在 $w = 0$ 处连续，取值为 $1$，所以存在 $\theta \in (0, 1)$，使得对 $|w| \le \theta$ 有 $\operatorname{Re} (1 + w)^{-p} \ge \frac12$。在圆 $|z - t| = \theta t$ 上，有 $z = t(1 + w)$ 和 $|e^{-1/z^p}| \le e^{-1/(2t^p)}$。柯西估计（@thm:cif-estimates）给出结论。
2. 令 $s = \frac1t$。$s^k e^{-s^p/2}$ 的最大值在 $s^p = \frac{2k}{p}$ 处取得，所以 $|\varphi_p^{(k)}| \le k! \, C_1^k \, k^{k/p}$，其中 $C_1$ 是常数。这也对 $t \le 0$ 成立，在那里所有导数都是 $0$。@thm:pht-tychonoff 的证明第1步中，各项界的比值为 $k^{1 + 1/p}/k^2$ 的量级。它们趋于 $0$，因为 $p > 1$。所以级数像前面一样收敛。如那里的第3部分，$|u| \le \exp\big( \frac{x^2 s}{\theta} - \frac{s^p}{2} \big)$。对 $x \ne 0$，令 $s = |x|^{2/(p-1)} \sigma$。指数为 $|x|^{2p/(p-1)} \big( \frac\sigma\theta - \frac{\sigma^p}{2} \big)$，括号在 $\sigma > 0$ 上有有限最大值 $C$。
3. 取 $p \ge 1 + \frac2\varepsilon$。则 $\frac{2p}{p-1} = 2 + \frac{2}{p-1} \le 2 + \varepsilon$。由于对 $q \le 2 + \varepsilon$ 有 $|x|^q \le 1 + |x|^{2+\varepsilon}$，第2部分的解属于该类，$0$ 也属于该类。两者的起始值都是 $0$。
4. 重复证明@thm:pht-growth中的步骤1，把球换成区间$U = (0, r)$，并使用$v = u - \mu\Phi_S$。在底部和$x = 0$处有$v \le 0$，而在$x = r$处，当$r$足够大时有$v \le 0$。因此$v \le 0$，且$\mu \to 0$给出对$t \le \frac{1}{8a}$成立的$u \le 0$。对$-u$也成立。然后按步骤继续进行。
:::

::: solution exr:pht-orders
1. $x(1 - x)$的正弦系数在$m$为奇数时为$\frac{8}{(m\pi)^3}$，在$m$为偶数时为$0$。网格点处的最大误差正是这些。

| $N$ | 显式，$\lambda = 0.4$ | 显式，$\lambda = \frac16$ | 隐式，$\lambda = 0.4$ | 隐式，$\tau = h$ |
|---|---|---|---|---|
| $16$ | $4.19 \cdot 10^{-4}$ | $2.11 \cdot 10^{-7}$ | $1.01 \cdot 10^{-3}$ | $2.36 \cdot 10^{-2}$ |
| $32$ | $1.04 \cdot 10^{-4}$ | $1.32 \cdot 10^{-8}$ | $2.53 \cdot 10^{-4}$ | $1.29 \cdot 10^{-2}$ |
| $64$ | $2.61 \cdot 10^{-5}$ | $8.22 \cdot 10^{-10}$ | $6.33 \cdot 10^{-5}$ | $6.79 \cdot 10^{-3}$ |
| $128$ | $6.51 \cdot 10^{-6}$ | $5.14 \cdot 10^{-11}$ | $1.58 \cdot 10^{-5}$ | $3.48 \cdot 10^{-3}$ |

以$2$为底的商的对数给出顺序$2$、$4$、$2$，随后是$1$。

2. 系数现在是$\frac{2}{m\pi} \big( \cos \frac{m\pi}{4} - \cos \frac{3m\pi}{4} \big)$。在跳跃点处取值为$1$时，$\lambda = 0.4$的误差为$2.33 \cdot 10^{-2}$（$N = 16$）和$3.18 \cdot 10^{-3}$（$N = 128$），阶数仅为$1$。网格起点的块太宽，约宽出$h$。在该处取值为$\frac12$时，误差为$2.30 \cdot 10^{-3}$和$3.59 \cdot 10^{-5}$，阶数又是$2$。对$\lambda = \frac16$，阶数也是$1$或$2$，而不再是$4$。包的测试`TestOrdersAtJump`重复了第二部分。
:::

::: solution exr:pht-lean-mass
Mathlib 声明了`integral_gaussian b : ∫ x : ℝ, Real.exp (-b * x ^ 2) = √(π / b)`。我们用到$b = \frac{1}{4t}$，并将常数因子提出积分之外。

```lean
import Mathlib.Analysis.SpecialFunctions.Gaussian.GaussianIntegral

open Real MeasureTheory

theorem heat_kernel_mass {t : ℝ} (ht : 0 < t) :
    ∫ x : ℝ, (√(4 * π * t))⁻¹ * exp (-(1 / (4 * t)) * x ^ 2) = 1 := by
  rw [integral_const_mul, integral_gaussian]
  have h : π / (1 / (4 * t)) = 4 * π * t := by field_simp
  rw [h]
  exact inv_mul_cancel₀ (by positivity)
```
:::

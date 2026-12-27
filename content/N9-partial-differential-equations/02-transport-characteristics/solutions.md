---
title: 答案与解法
---

## 自我检测

::: answer chk:pfo-opening
1. $u = \sin(x + 2t)$。速度是$-2$，所以波向左移动。
2. $u = e^{-t}(x - 3t)^2$。于是$u_t = -u - 6e^{-t}(x - 3t)$且$3u_x = 6e^{-t}(x - 3t)$，所以$u_t + 3u_x + u = 0$。
3. 烟在$x - bt < 0$时到达，也就是在$t = 3$之后。当$6 - 2t \le -1$时，读数不变，从$t = 3.5$开始如此。此处x=0，所以b=2，t=3。
:::

::: answer chk:pfo-flow
1. 流动是$\varphi_t(x, y) = (x + t, ye^{2t})$，所以$u = g(x - t, ye^{-2t})$。
2. 该函数在方向为$(2, 3)$的线上为常数。所以$u = f(3x - 2y)$与$f \in C^1(\mathbb{R})$。
3. $\omega(1) = 1$，所以角度是$\pi$。在时刻$\pi$位于$(1, 0)$的粒子，其起点是$(-1, 0)$，并且$u(1, 0, \pi) = -1$。
:::

::: answer chk:pfo-quasilinear
1. $x' = 1$，$y' = z$，$z' = -z$。所以$x = x_0 + s$，$z = z_0 e^{-s}$和$y = y_0 + z_0(1 - e^{-s})$。
2. 在$y = 1$上，切线是$(1, 0)$和$a = (1, x)$，其行列式为$x$。数据对$x \ne 0$是非特征的。在$y = x$上，切线是$(1, 1)$和$a = (x, x)$，因此在每一点都是特征的。
3. $x = \xi + s$，$y = s$，$z' = z^2$，$z(0) = 1$给出$u = \frac{1}{1 - y}$，其中$y < 1$。
:::

::: answer chk:pfo-breaking
1. 对于$\arctan$我们有$F' > 0$和$T = \infty$。对于$-\arctan$，$F' = -\frac{1}{1 + x^2}$的最小值是$-1$，所以$T = 1$。
2. 速度$F = (1 + x)^{-2}$为正，因此数值向右移动。它减小，因此较大的数值追上较小的数值，轮廓变得陡峭。
3. 这里$F' = -3x^2$的下确界是$-\infty$。所以$T = 0$，而@thm:pfo-breaking的第2部分排除了每一个$T' > 0$。
:::

::: answer chk:pfo-continuity
1. $\operatorname{div} b = 3$且$J_t = e^{3t}$。所以$\rho = e^{-3t} \rho_0(e^{-t}x)$。
2. 导数是 $\int \rho_t \, dx + \rho b \big|_{\varphi_t(\xi_1)}^{\varphi_t(\xi_2)} = \int \big( \rho_t + (\rho b)_x \big) dx = 0$。
3. 是的：$\partial_1 x_2 + \partial_2(-\sin x_1) = 0$。
:::

::: answer chk:pfo-population
1. 当$a \ge t$时，$u = g(a - t)$；当$a < t$时，$u = 0$。
2. $P' = u(0, t) - \mu P = (\beta_0 - \mu)P$，所以$P(t) = P(0)e^{(\beta_0 - \mu)t}$。
3. 一般不会。$R_0$加倍，但在速率不变的条件下，$r_0$从$\beta_0 - \mu$变为$2\beta_0 - \mu$。
:::

::: answer chk:pfo-generalized
1. 在满足$x \ne bt$的所有点处。
2. $\int_0^\infty \int \psi_t \, dx \, dt = -\int \psi(x, 0) \, dx$。任何满足$\int \psi(x, 0) \, dx \ne 0$的$\psi$都能说明这一点。
3. 对所有$x$和$t$都有$|g_k(x - bt) - g(x - bt)| \le \sup |g_k - g| \to 0$。
:::

::: answer chk:pfo-upwind
1. $\lambda = 20\tau \le 1$，所以 $0 < \tau \le 0.05$。
2. 一步之后$U_1 = \frac12$，两步之后$U_1 = \frac34$和$U_2 = \frac14$。$j \le 0$的值保持$1$，其余的保持$0$。
3. 对于$\lambda = 1$，该方案复制左邻点，风在每一步恰好覆盖一个单元格。若$b(x)$变化，则$\frac{b(x)\tau}{h} = 1$不能在每一个网格点上成立。
:::

## 解法

::: solution exr:pfo-gauss-shift
由@prop:pfo-constant，$u = e^{-(x - 3t)^2}$。在$t = 2$处取得最大值$1$，在$x = 6$处。
:::

::: solution exr:pfo-growth-line
从$(\xi, 0)$开始。然后是$x = \xi + s$、$y = 2s$和$z = \xi e^s$。因此，$s = \frac y2$、$\xi = x - \frac y2$和$u = (x - \frac y2)e^{y/2}$。检验：$u_x = e^{y/2}$和$2u_y = -e^{y/2} + u$，其和为$u$。数据是非特征性的，且每条特征线恰好与$y = 0$相交一次，所以解是唯一的。
:::

::: solution exr:pfo-linear-field
$x' = x$给出了曲线$(\xi e^t, t)$，这些曲线从竖直线$x = 0$向外展开。解为$u = g(xe^{-t})$，由@thm:pfo-transport得出。当$t \to \infty$时，它趋近于$g(0)$，因为$g$是连续的：靠近$0$的值会分布在整条线上。
:::

::: solution exr:pfo-tanh
$F' = -\cosh^{-2} x$在$-1$处取得最小值$0$。因此$T = 1$。由于$g(0) = 0$，解在$x = 0$处断裂。
:::

::: solution exr:pfo-hyperbolas
1. 特征$(x_0 e^s, y_0 e^{-s})$是双曲线$xy = \text{const}$的分支。在开放象限中，经过$(x, y)$的那条分支与对角线相交于$(\sqrt{xy}, \sqrt{xy})$。解在此线上为常数，因此$u(x, y) = xy$，这是一个解。
2. 两个函数的形式都是 $f(xy)$，其中 $f$属于类 $C^1$，即 $f(p) = p$和$f(p) = p + \min(p, 0)^2$。因此 $xu_x - yu_y = xyf' - xyf' = 0$。在对角线上，$p = x^2 \ge 0$和$f(p) = x^2$。具有 $xy < 0$的特征永远不会与对角线相交，因此数据在那里毫无意义。它们决定了 $u$，其中 $xy > 0$，如第1部分所述。
:::

::: solution exr:pfo-source
第一项$e^{-ct}g(x - bt)$属于$C^1$类，由乘积法则解出与$f = 0$的方程。对于第二项，将$f$通过$f(x, s) = f(x, 0)$扩展至$s < 0$。令$G(x, t, s) = e^{-c(t - s)} f(x - b(t - s), s)$。它连续，且具有连续的$\nabla_x G$阶导数。
$$ G_t = -cG - b \cdot \nabla_x G . $$
这里$s$是固定的，因此无需对$f$在最后一个变量上求导。令$V(x, t, r) = \int_0^r G(x, t, s) \, ds$。由@lem:li-differentiate-under在紧致盒状区域上的性质，函数$V$在$x$和$t$上的导数是$G$导数的积分，且这些导数是连续的。同时$V_r = G(x, t, r)$也是连续的。所以$V$属于类$C^1$，由链式法则可知$v(x, t) = V(x, t, t)$属于类$C^1$。
$$ v_t = G(x, t, t) + \int_0^t G_t \, ds = f(x, t) - cv - b \cdot \nabla v . $$
所以$v$解了@eq:pfo-source和$v(x, 0) = 0$，两个项的和具有初始值$g$。
:::

::: solution exr:pfo-quasilinear-line
系统 $x' = z$、$y' = 1$、$z' = 1$从点 $(\xi, \xi, \frac\xi2)$得出 $y = \xi + s$、$z = \frac\xi2 + s$和 $x = \xi + \frac{\xi s}{2} + \frac{s^2}{2}$。由 $s = y - \xi$得 $x = \xi + \frac{y(y - \xi)}{2}$，因此 $\xi = \frac{2x - y^2}{2 - y}$。然后
$$ u = y - \frac\xi2 = \frac{4y - y^2 - 2x}{2(2 - y)} . $$
在$y = x$处是$\frac{2x - x^2}{2(2 - x)} = \frac x2$。切线是$(1, 1)$，方向是$(\frac\xi2, 1)$。它们仅在$\xi = 2$处平行，于点$(2, 2)$。该公式给出$y < 2$的解，但在$y = 2$处无意义，因此$c = 2$。
:::

::: solution exr:pfo-only-zero
固定一个单位向量 $\omega$，令 $w(r) = r u(r\omega)$ 对应 $0 \le r \le 1$。则有 $w' = u + r\omega \cdot \nabla u(r\omega) = 0$。因此 $w(r) = w(0) = 0$，且 $u(r\omega) = 0$ 对应 $r > 0$。由连续性可知 $u(0) = 0$。不考虑中心时，相同的计算得到 $u = \frac{f(\omega)}{r}$，其中 $f$ 在圆上属于类 $C^1$。这些函数是度为 $-1$ 的齐次函数，如 @ex:pfo-euler 中的 $k = -1$ 所示。它们在 $0$ 附近无界，除非满足 $f = 0$。
:::

::: solution exr:pfo-square-integral
由@thm:pfo-transport，$u(x, t) = g(\varphi_{-t}(x))$。代入$x = \varphi_t(\xi)$，它是$C^1$双射，雅可比行列式为$J_t = 1$（见@eq:pfo-jacobian）：
$$ \int u(x, t)^2 \, dx = \int g(\xi)^2 J_t(\xi) \, d\xi = \int g(\xi)^2 \, d\xi . $$
这些积分是有限的，因为$g$具有连续性且支撑集紧致。同样的证明对每一个具有连续性且满足$h(0) = 0$的$h$也成立，因为此时$h \circ g$也具有紧致支撑。如果$h(0) \ne 0$，则在$\mathbb{R}^n$上的积分不收敛。
:::

::: solution exr:pfo-characteristic-data
设$e \ne 0$为垂直于$a$的向量，将点表示为$x = x_0 + sa + re$。在坐标$(s, r)$下，方程为$u_s + cu = 0$。其$C^1$个解为$u = e^{-cs}w(r)$，其中$w \in C^1(\mathbb{R})$任意。在$L$上，当$r = 0$时，得到$u = e^{-cs}w(0)$。若$g' + cg = 0$，则$g(s) = e^{-cs}g(0)$，且每一个$w$满足$w(0) = g(0)$都给出一个解，例如$w(r) = g(0) + \kappa r$对应每个$\kappa \in \mathbb{R}$。若$g' + cg \ne 0$在某处成立，则$g$不是$e^{-cs}$的倍数，因而无解。
:::

::: solution exr:pfo-cube-root
1. $\Phi_T' = 1 + Tg'$是$0$在$\xi_0$处。由于$g'$在此处取得最小值，因此$g''(\xi_0) = 0$，进而$\Phi_T''(\xi_0) = 0$。三阶导数为$Tg'''(\xi_0)$。我们有$\Phi_T' \ge 0$，且$0$仅在孤立点成立，所以$\Phi_T$严格递增。由于$g$有界，$\Phi_T$在两个方向上无界，且是一个双射。
2. 设 $x = \Phi_T(\xi)$ 和 $\eta = \xi - \xi_0$。则 $\Phi_T(\xi_0) = x^*$，且泰勒公式给出 $x - x^* = \frac16 Tg'''(\xi_0) \eta^3 (1 + o(1))$。$\Phi_T$的逆是连续的，所以 $\eta \to 0$ 当 $x \to x^*$时，且 $\eta = \big( \frac{6(x - x^*)}{Tg'''(\xi_0)} \big)^{1/3}(1 + o(1))$。现在 $u - g(\xi_0) = g(\xi) - g(\xi_0) = -\frac1T \eta (1 + o(1))$。
3. 对于这个突起，$\xi_0 = \frac{1}{\sqrt3}$，$x^* = \sqrt3$和$g'' = (6\xi^2 - 2)(1 + \xi^2)^{-3}$。在$\xi_0$处，第一个因子是$0$，所以$g'''(\xi_0) = 12\xi_0 (1 + \xi_0^2)^{-3} = \frac{12}{\sqrt3} \cdot \frac{27}{64} = \frac{81}{16\sqrt3}$。然后$Tg'''(\xi_0) = \frac{8}{3\sqrt3} \cdot \frac{81}{16\sqrt3} = \frac92$，和
$$ u(x, T) - \tfrac34 \approx -\tfrac{3\sqrt3}{8} \big( \tfrac43 (x - \sqrt3) \big)^{1/3} . $$
对于正弦函数，$\xi_0 = x^* = \pi$，$T = 1$和$g'''(\pi) = 1$。$g'$的极小值出现在孤立点$\pi + 2\pi k$。我们得到$u \approx -\big( 6(x - \pi) \big)^{1/3}$。在两种情况下，切线都是垂直的，如同立方根的情况。
:::

::: solution exr:pfo-two-transports
1. $v_t - cv_x = u_{tt} + cu_{xt} - cu_{tx} - c^2 u_{xx} = 0$，由@thm:schwarz得出。所以$v(x, t) = v_0(x + ct)$与$v_0 = v(\cdot, 0) = h + cg'$，属于类$C^1$。
2. 由@prop:pfo-source在阻尼$0$及源项$v$作用下，
$$ u(x, t) = g(x - ct) + \int_0^t v_0\big( x - c(t - s) + cs \big) \, ds = g(x - ct) + \frac{1}{2c} \int_{x - ct}^{x + ct} (h + cg') \, dy , $$
带有$y = x - ct + 2cs$的部分。带有$g'$的部分是$\frac12 \big( g(x + ct) - g(x - ct) \big)$，公式由此得出。
:::

::: solution exr:pfo-population
第三部分。设$\psi(r) = \int_0^A e^{-ra}\beta(a)S(a) \, da$。由于$\int \beta > 0$，且$\beta$分段连续，所以在某个区间$[\alpha, \alpha']$上有$\beta \ge \delta > 0$，其中$0 < \alpha < \alpha'$，并且$S > 0$。因此$\psi$严格递减。它连续，因为当$r$在有界区间内时，被积函数有界（@thm:mct-dominated）。当$r > 0$时，有$\psi(r) \le \frac{\sup \beta}{r} \to 0$且$r \to \infty$。当$r < 0$时，有$\psi(r) \ge \delta S(\alpha')(\alpha' - \alpha)e^{-r\alpha} \to \infty$且$r \to -\infty$。因此$\psi(r) = 1$恰有一个根$r_0$。由于$\psi(0) = R_0$且$\psi$递减，所以$r_0 > 0$当且仅当$R_0 > 1$，并且$r_0 = 0$当且仅当$R_0 = 1$。

第4部分：由第2部分和线性性可知，$v = u - c_1 e^{r_0 t}w_0$ 是 @eq:pfo-age 和 @eq:pfo-births、$v(a, 0) = g - c_1 w_0 \ge 0$ 的 $C^1$ 解。将 @eq:pfo-age-solution 代入 $v$ 得到 @eq:pfo-births。积分在 $a \ge t$ 上的部分仅包含 $v(a - t, 0) \ge 0$，所以
$$ D(t) \ge \int_0^t \beta(a)S(a)D(t - a) \, da . $$
设 $D^- = \max(-D, 0)$ 和 $K = \sup \beta$。由于 $D \ge -D^-$ 和 $S \le 1$，得 $D(t) \ge -K\int_0^t D^-(s) \, ds$，因而 $D^-(t) \le K\int_0^t D^-(s) \, ds$。由格罗滕沃尔不等式（@thm:dep-gronwall）知 $D^- = 0$。所以 $D \ge 0$，且 @eq:pfo-age-solution 给出 $v \ge 0$。上界对 $c_2 e^{r_0 t}w_0 - u$ 采用同样的论证。
:::

::: solution exr:pfo-spread
1. 由$k$和$\binom{k}{m} + \binom{k}{m-1} = \binom{k+1}{m}$归纳，得$U_j^k = \sum_m w_m U_{j-m}^0$。这里$U_{j-m}^0 = 1$恰好对应于$m \ge j$。第二个恒等式是$\big( \lambda e^s + 1 - \lambda \big)^k$的二项式定理乘以$e^{-k\lambda s}$。令$q = \lambda(1 - \lambda)$。括号内的表达式展开为
$$ p(s) = 1 + \tfrac{q}{2}s^2 + \tfrac{q(1 - 2\lambda)}{6}s^3 + \tfrac{q(1 - 3q)}{24}s^4 + \dots , $$
因为$\lambda(1 - \lambda)^4 + (1 - \lambda)\lambda^4 = q(1 - 3q)$。在左边，$\frac{s^2}{2}$和$\frac{s^4}{24}$的系数是两个和。在$p(s)^k$中，它们是$kq = \sigma^2$和
$$ kq(1 - 3q) + 24 \tbinom k2 \tfrac{q^2}{4} = 3k^2q^2 + kq(1 - 6q) \le 3\sigma^4 + \sigma^2 . $$
2. 对于$j > N$，差值是$\sum_{m \ge j} w_m$，对于$j \le N$，差值是$1 - \sum_{m \ge j} w_m = \sum_{m < j} w_m$。在对$j > N$的求和中，每个$w_m$与$m > N$出现$m - N$次。在对$j \le N$的求和中，每个$w_m$与$m < N$出现$N - m$次。
3. 设 $E_p = \sum_m |m - N|^p w_m$。由 Cauchy-Schwarz 不等式结合 $\sum w_m = 1$，可得 $E_1 \le E_2^{1/2} = \sigma$。误差至多为 $h\sigma = \sqrt{h^2 k\lambda(1 - \lambda)} = \sqrt{(1 - \lambda)bt_k h}$，因为 $k\lambda h = bt_k$。对于下界，使用指数为 $\frac32$ 和 $3$ 的 Hölder 不等式可得
$$ E_2 = \sum_m |m - N|^{2/3} |m - N|^{4/3} w_m \le E_1^{2/3} E_4^{1/3} . $$
所以 $E_1 \ge E_2^{3/2} E_4^{-1/2} \ge \sigma^3 (3\sigma^4 + \sigma^2)^{-1/2} \ge \frac\sigma2$ 对于 $\sigma \ge 1$。误差在固定时间下恰好为 $\sqrt h$。
:::

::: solution exr:pfo-lagrange1779
1. 由链式法则$PW_x + QW_y + RW_z = 0$，因为$W_x = G_1\varphi_x + G_2\psi_x$，以此类推。对$W(x, y, u) = 0$求导：$W_x + W_z u_x = 0$和$W_y + W_z u_y = 0$。所以
$$ W_z (Pu_x + Qu_y) = -PW_x - QW_y = RW_z , $$
我们除以$W_z \ne 0$。
2. 设 $\Phi(x, y) = \varphi(x, y, u(x, y))$。则 $P\Phi_x + Q\Phi_y = P\varphi_x + Q\varphi_y + (Pu_x + Qu_y)\varphi_z = 0$在点 $z = u(x, y)$处成立。对于 $\Psi(x, y) = \psi(x, y, u(x, y))$也成立相同的情况。因此，行向量为 $\nabla\Phi$ 和 $\nabla\Psi$ 的矩阵将向量 $(P, Q) \ne 0$ 映射到 $0$，其行列式为 $0$。
3. 对于$\varphi = \frac yx$：$x \cdot (-\frac{y}{x^2}) + y \cdot \frac1x = 0$。对于$\psi = z - xy$：$-xy - xy + 2xy = 0$。如果$\psi$是$f$的$\varphi$，那么
$$ u = xy + f\big( \tfrac yx \big) , \qquad f \in C^1(\mathbb{R}) , $$
第一部分结合$G(p, q) = q - f(p)$、$W_z = 1$可知，这是个解。反过来，设$u$是$x > 0$的$C^1$类解。沿射线$s \mapsto (xe^s, ye^s)$，函数$u - xy$为常数，如同第二部分所述。每条射线与直线$x = 1$相交于一点$(1, \frac yx)$。因此$u(x, y) - xy = f(\frac yx)$满足$f(p) = u(1, p) - p$，且属于$C^1$类。
:::

::: solution exr:pfo-courant1928
1. 取$h_k = \frac{bt}{k\lambda}$，则$\tau = \frac tk$成立，而$(0, t)$是$k$步后的格点，且$j = 0$成立。值$U_0^k$只依赖于$g(ih_k)$在$|i| \le k$时的取值，因此在$[-\frac{bt}{\lambda}, \frac{bt}{\lambda}]$上只依赖于$g$。由于$\lambda > 1$，点$-bt$在此区间之外。选取支集紧的$g \in C^\infty(\mathbb{R})$，使它在区间上满足$g(-bt) = 1$和$g = 0$。于是在区间上$U_0^k = 0$，但对所有$k$都有$u(0, t) = g(-bt) = 1$。
2. 由@prop:pfo-centered可知，数据$\cos\frac{j\pi}{2}$具有上确界$1$，经过$k$步后，上确界至少为$\frac{1}{\sqrt2}(1 + \lambda^2)^{k/2}$，在$k$中无界。
3. 设 $\varepsilon > 0$。函数 $g$ 的光滑化函数 $g_\varepsilon$ 属于$C^\infty$类。如果光滑核的支集足够小，它就满足$\sup|g - g_\varepsilon| \le \varepsilon$，因为$g$是一致连续的。它的二阶导数是有界函数$g$与光滑核的二阶导数的卷积。因此它有界，记其界为$M_\varepsilon$。设$V_j^k$ 为格式对$g_\varepsilon$取值的计算结果。该格式是线性的，由最大值原理得$|U_j^k - V_j^k| \le \varepsilon$。两个精确解之差也至多为$\varepsilon$。当$g_\varepsilon$取@eq:pfo-upwind-error时，
$$ \sup_j |U_j^k - u(jh, t_k)| \le 2\varepsilon + \tfrac12 bt_{\max} M_\varepsilon h . $$
对所有足够小的$h$，这都小于$3\varepsilon$。
:::

::: solution exr:pfo-order
文件 `examples/N9/transport` 中的函数`Errors`给出这些数值。前两列是 bump 的最大误差，后两列是 step 的误差总和。

| $h$ | 跳跃，$\lambda = 0.8$ | 跳跃，$\lambda = 0.5$ | 步伐，$\lambda = 0.8$ | 步伐，$\lambda = 0.5$ |
| --- | --- | --- | --- | --- |
| $1/20$ | 0.03775 | 0.08729 | 0.0784 | 0.1254 |
| $1/40$ | 0.01942 | 0.04656 | 0.0559 | 0.0889 |
| $1/80$ | 0.00985 | 0.02410 | 0.0397 | 0.0630 |
| $1/160$ | 0.00496 | 0.01227 | 0.0281 | 0.0446 |
| $1/320$ | 0.00249 | 0.00619 | 0.0199 | 0.0315 |

对于 bump，该因子趋于$2$，阶数为@thm:pfo-upwind的$1$阶。对于 step，它接近$\sqrt2 = 1.414$，阶数为@exr:pfo-spread的$\frac12$阶。柯朗数越小，误差越大，正如两个界中的因子$1 - \lambda$所预测的那样。
:::

::: solution exr:pfo-lean
$g$的可微性已足够，因为我们只需在一点使用链式法则。

```lean
import Mathlib.Analysis.Calculus.Deriv.Add
import Mathlib.Analysis.Calculus.Deriv.Comp
import Mathlib.Analysis.Calculus.Deriv.Mul

example (g : ℝ → ℝ) (b x t : ℝ) (hg : Differentiable ℝ g) :
    deriv (fun s => g (x - b * s)) t + b * deriv (fun y => g (y - b * t)) x = 0 := by
  have h := (hg (x - b * t)).hasDerivAt
  have h1 : HasDerivAt (fun s => g (x - b * s)) (deriv g (x - b * t) * (-(b * 1))) t :=
    h.comp t (((hasDerivAt_id t).const_mul b).const_sub x)
  have h2 : HasDerivAt (fun y => g (y - b * t)) (deriv g (x - b * t) * 1) x :=
    h.comp x ((hasDerivAt_id x).sub_const (b * t))
  rw [h1.deriv, h2.deriv]
  ring
```

该代码已用 Lean 4.36.0 和 Mathlib 验证。
:::

---
title: 答案与解法
---

## 自我检测

::: answer chk:pcs-opening
1. 满队时的值是$u = 1$，它的速度是$1 - 2u = -1$。信号向后传播，速度与汽车在空路上行驶的速度相同。
2. $g' = \frac14 \cos x$的最大值是$\frac14$。所以$T = \frac{1}{2 \cdot 1/4} = 2$。
3. 设$w(x, t) = v(x - ct, t) + c$。则$w_t = v_t - cv_x$，$ww_x = (v + c)v_x$。和为$v_t + vv_x = 0$。
:::

::: answer chk:pcs-integral
1. 对于$\frac12 u^2$，速度为$\frac{2 - 1}{2} = \frac12$。对于$u^3$，速度为$\frac{8 + 1}{2 + 1} = 3$。
2. 只有$s = b$，对所有$u_-$和$u_+$成立。跳跃随特征线移动，如@ex:pfo-jump所示。
3. 是的。速度$\frac12 = \frac{0 + 1}{2}$是正确的，数据也满足。下一节将说明，这不是我们想要的解。
:::

::: answer chk:pcs-nonunique
1. $f'(u) = e^u$，所以$\varphi(\xi) = \log \xi$。扇形波在$x \le t$时为$u = 0$，在$t \le x \le et$时为$u = \log \frac xt$，在$x \ge et$时为$u = 1$。
2. 所有跳跃，由于$f'(u_-) = s = f'(u_+) = b$。其特征线与跳跃方向平行。
3. 扇形波是连续的，并满足该方程。它的边缘速度为$c < \frac{1 + c}{2}$，所以跳跃位于它的右侧。跳跃的速度是$c$和$1$的平均值。数据满足，因为对$x \le 0$和$x \ge t$都有$u = g$。
:::

::: answer chk:pcs-entropy
1. $Q(u, 0) = \operatorname{sgn}(u) \cdot \frac12 u^2 = \frac12 u|u|$.
2. 它们全部成立。由@prop:pfo-integrated可知，它们几乎处处满足$u = g(x - bt)$。由@prop:lsp-translation应用于有界区间上的$g$，它们如@eq:pcs-data那样满足数据。于是$|u - k|$是满足数据$|g - k|$、$Q(u, k) = b|u - k|$的解。所以@eq:pcs-entropy成立且取等号。
3. 从$(0, 0)$到$(1, 0)$的弦是横轴，并且$k(1 - k) \ge 0$。速度为$0$。这是红灯前车队的前端。
:::

::: answer chk:pcs-contraction
1. 这里$M = 1$。由@eq:pcs-contraction可知，它们在三角形$|x| < 1 - t$中几乎处处相等，$0 < t < 1$。
2. 激波位于$\frac t2$和$d + \frac t2$。所以积分在所有时刻都是$d$，定理中的常数$1$是最优的。
3. 第一步中，$k = v(y, s)$取遍$v$的所有值。
:::

::: answer chk:pcs-lax-oleinik
1. $A = \frac{(x - y)^2}{2t} + \frac{y^2}{2}$的极小值点是$y = \frac{x}{1 + t}$。所以$u = \frac{x - y}{t} = \frac{x}{1 + t}$，且$u_x = \frac{1}{1 + t} < \frac1t$。这个$g$无界，但计算相同。
2. $G(y) = \min(y, 0)$。对于$y \ge 0$，若$x \ge 0$，则最佳值在$y = x$处为$0$。对于$y \le 0$，若$x \le t$，则最佳值在$y = x - t$处为$x - \frac t2$。所以$U = \min(0, x - \frac t2)$，且直线$x = \frac t2$上有两个极小值点。
3. $f$的凸性给出$r_\varepsilon \ge 0$。界@eq:pcs-one-sided用于$-r_\varepsilon \eta''(u_\varepsilon)(u_\varepsilon)_x\psi$这一项中的$(u_\varepsilon)_x \le \frac{1}{\theta t_0}$。当$u$满足时，这一项为正，不会造成问题。
:::

::: answer chk:pcs-riemann
1. $f(u) = u^4$在我们给出的意义下是严格凸的，因为$f' = 4u^3$严格递增。从$1$到$0$有一个速度为$1$的激波。从$0$到$1$有扇形波$u = (\frac{x}{4t})^{1/3}$，其中$0 \le x \le 4t$。
2. 由$\sqrt{2/t} = \frac12$得$t = 8$。
3. 激波位于$\sqrt{16} = 4$。当$0 < x < 4$时，值$\frac xt$来自$y = 0$；当$x > 4$和$x < 0$时，值来自$y = x$。$g$在$(0, 4)$上的所有值都丢失了，其中包括$g = 1$成立的整个区间。只剩下面积$1$。
:::

::: answer chk:pcs-burgers
1. 速度是$0$。我们需要$\varepsilon w' = \frac12 (w^2 - 4)$，所以$w(\xi) = -2\tanh \frac{\xi}{\varepsilon}$。事实上$\varepsilon w' = -2(1 - \tanh^2 \frac\xi\varepsilon) = \frac12 (w^2 - 4)$。
2. 设$E = e^{(t/4 - x/2)/\varepsilon}$。则$\phi_x = -\frac{E}{2\varepsilon}$，$u^\varepsilon = \frac{E}{1 + E} = \frac{1}{1 + e^{(x - t/2)/(2\varepsilon)}}$，即行波@eq:pcs-traveling。
3. 对于小的$r$，@eq:pcs-laplace-lower中不会出现$\kappa > 0$，因为在第二个极小值点处$A - A_0 = 0$。两个点都保留一部分权重。
:::

::: answer chk:pcs-godunov
1. $F(1, 1) = \frac12$，$F(1, 0) = \max(\frac12, 0) = \frac12$，$F(0, 0) = 0$。跳跃右侧的网格单元得到$0 - \frac12 (0 - \frac12) = \frac14$，其他值保持不变。该量增加了$\frac14 h = \frac12 \tau$，这正是应该增加的量。
2. $F(-1, 1) = f(0) = 0$，因为扇形波在$x = 0$处的值为$0$。$F(1, -1) = \frac12$，因为激波静止，且两侧通量都是$\frac12$。
3. 第一部分：如果数据在$0$和$1$之间，那么所有值也都在这个范围内。第二部分同样排除了在这些界之间振荡的情况。
:::

## 解法

::: solution exr:pcs-first-shock
数据下降，因此有速度为$\frac{3 + 1}{2} = 2$的激波：当$x < 2t$时$u = 3$，当$x > 2t$时$u = 1$。点$(1.9, 1)$位于$x = 2$的左侧，所以$u = 3$。
:::

::: solution exr:pcs-first-fan
数据上升，因此有扇形波：当$x \le 0$时$u = 0$，当$0 \le x \le 2t$时$u = \frac xt$，当$x \ge 2t$时$u = 2$。在$x = 1$处，当$t \le \frac12$时值为$2$，当$t \ge \frac12$时值为$\frac1t$。
:::

::: solution exr:pcs-queue
到达车辆的密度是$\alpha = \frac{30}{150} = 0.2$，以满队时的密度为单位。队尾的速度是$-0.2$，以空路上的车速为单位。这相当于以$12$公里/小时向后移动。一分钟后，车队长度为$\frac{12}{60} = 0.2$公里，共有$150 \cdot 0.2 = 30$辆车。

检验：车辆以$(1 - 0.2) \cdot 60 = 48$公里/小时到达，所以每小时有$30 \cdot 48 = 1440$辆车，或每分钟有$24$辆车通过一个点。在这$0.2$公里路段上，开始时已有$6$辆车。合计为$30$。
:::

::: solution exr:pcs-two-fluxes
对于凸通量$\frac12 u^2$，向上跳跃是不允许的，解是扇形波$u = \frac xt$，其中$0 \le x \le t$。对于凹通量，向上跳跃是激波。它的速度为$\frac{f(1) - f(0)}{1} = 0$，所以对所有时间都有$u = g$。当$x > 0$时，车辆排成一队，无法移动；在它们后面，道路是空的。
:::

::: solution exr:pcs-standing
设$\psi$如定义中所述。对每个$x \ne 0$，值$u(x, t) = g(x)$与$t$无关，因此$\int_0^\infty u\psi_t \, dt = -g(x)\psi(x, 0)$。这消去了与数据有关的积分。对于另一项，我们先对$x$积分：
$$ \iint f(u)\psi_x \, dx \, dt = \int_0^\infty \big( f(u_-)\psi(0, t) - f(u_+)\psi(0, t) \big) \, dt = \big( f(u_-) - f(u_+) \big) \int_0^\infty \psi(0, t) \, dt . $$
$0$ 对所有 $\psi$ 成立当且仅当 $f(u_-) = f(u_+)$。
:::

::: solution exr:pcs-other-law
守恒量是$\frac12 u^2$，其通量是$\frac13 u^3$。穿过跳跃的平衡条件是$s[\frac12 u^2] = [\frac13 u^3]$，所以
$$ s = \frac23 \cdot \frac{u_+^3 - u_-^3}{u_+^2 - u_-^2} = \frac23 \cdot \frac{u_-^2 + u_-u_+ + u_+^2}{u_- + u_+} \qquad (u_+ \ne -u_-) . $$
当$u_+ = -u_- \ne 0$时，不存在任何速度。在$1$和$0$时，这只是$\frac23$；对于 Burgers 方程，则是$\frac12$。
:::

::: solution exr:pcs-green-light
通量严格凹，跳跃下降，因此由@thm:pcs-riemann有扇形波。值$u$的速度是$1 - 2u = \frac xt$。所以当$x \le -t$时$u = 1$，当$-t \le x \le t$时$u = \frac12 (1 - \frac xt)$，当$x \ge t$时$u = 0$。

在$-d$处的汽车停着不动，直到$t = d$时，扇形波的边缘到达。这时它的速度是$1 - u$，所以
$$ x'(t) = \tfrac12 \Big( 1 + \frac{x}{t} \Big) , \qquad x(d) = -d . $$
设$x = ty$。则$ty' = \frac12 (1 - y)$，所以$1 - y = Ct^{-1/2}$。在$t = d$时有$y = -1$，所以$C = 2\sqrt d$和$x = t - 2\sqrt{dt}$。当$\sqrt t = 2\sqrt d$时，汽车通过信号灯，此时$t = 4d$。
:::

::: solution exr:pcs-join
激波是$x = \frac{u_1 + u_2}{2} t$和$x = d + \frac{u_2 + u_3}{2} t$。它们在$\frac{u_1 - u_3}{2} t = d$时相遇，所以
$$ t_* = \frac{2d}{u_1 - u_3} , \qquad x_* = \frac{(u_1 + u_2) \, d}{u_1 - u_3} . $$
时间与$u_2$无关，只与地点有关。在$t_*$之前，值处于$u_1$、$u_2$、$u_3$之间，位于冲击波之间。之后从$u_1$到$u_3$出现一次冲击波，即$x = x_* + \frac{u_1 + u_3}{2}(t - t_*)$。所有跳跃都向下，因此这是熵解。对于$u = 2, 1, 0$和$d = 1$，这是@ex:pcs-merge。
:::

::: solution exr:pcs-four-pieces
有三个跳跃。从$0$到$-a$的速度为$-\frac a2$，从$-a$到$a$的速度为$0$，从$a$到$0$的速度为$\frac a2$。这些是三条直线的速度。由@thm:pcs-rankine-hugoniot可知，在每条直线附近，积分方程对支集在$t > 0$上的检验函数成立，因而对所有支集足够小的检验函数也成立。每个检验函数都是这类函数的有限和。由$\int |u(x, t)| \, dx = a^2t \to 0$可知，数据条件成立。所以由@lem:pcs-start可知，$u$是积分意义下的解。在$x = \pm\frac{at}{2}$处的跳跃是下降的。在$x = 0$处的跳跃从$-a$上升到$a$，这是不允许的。由@cor:pcs-unique可知，熵解是$0$。
:::

::: solution exr:pcs-energy
1. 设 $|u| \le B$。对于固定的 $u$，我们有 $\int_{-B}^B |u - k| \, dk = \frac12 (u + B)^2 + \frac12 (B - u)^2 = u^2 + B^2$ 和
$$ \int_{-B}^B Q(u, k) \, dk = \int_{-B}^u \tfrac12 (u^2 - k^2) \, dk - \int_u^B \tfrac12 (u^2 - k^2) \, dk = \tfrac23 u^3 . $$
我们对@eq:pcs-entropy在$k$上从$-B$到$B$积分，并交换积分顺序。结果是$\iint \big( (u^2 + B^2)\psi_t + \frac23 u^3\psi_x \big) \ge 0$。常数$B^2$贡献$0$。除以$2$得到结论。
2. 设$\eta = \frac12 u^2$，并设$q = \frac13 u^3$。如同@ex:pcs-entropy-loss，单位时间的损失为$q(u_-) - q(u_+) - s\big( \eta(u_-) - \eta(u_+) \big)$，其中$s = \frac12 (u_- + u_+)$。这等于
$$ (u_- - u_+) \Big( \frac{u_-^2 + u_-u_+ + u_+^2}{3} - \frac{(u_- + u_+)^2}{4} \Big) = \frac{(u_- - u_+)^3}{12} . $$
在@ex:pcs-box中，当$t > 2$时，能量为$\int_0^{\sqrt{2t}} \frac{x^2}{2t^2} \, dx = \frac{(2t)^{3/2}}{6t^2} = \frac{\sqrt2}{3} t^{-1/2}$。它以速率$\frac{\sqrt2}{6} t^{-3/2}$下降。跃变是$\sqrt{2/t}$，且$\frac{1}{12} (2/t)^{3/2} = \frac{\sqrt2}{6} t^{-3/2}$。
:::

::: solution exr:pcs-decay-proof
设$t > 0$、$x \notin N_t$和$w = u(x, t)$。设$w > 0$。由@eq:pcs-one-sided可知，位于$N_t$外的每个$y < x$都满足$u(y, t) \ge w - \frac{x - y}{\theta t}$。当$x - \theta tw < y < x$时右边为正，且它在此区间上的积分为$\frac12 \theta tw^2$。所以
$$ \tfrac12 \theta tw^2 \le \int_{-\infty}^\infty |u(y, t)| \, dy . $$
若$w < 0$，我们对$x < y < x + \theta t|w|$使用$u(y, t) \le w + \frac{y - x}{\theta t}$，得到同样的结果。对几乎每个$t$，由$v = 0$和$h = 0$，@eq:pcs-l1把积分限制在$\int |g| \, dy$以内。这就证明了对几乎每个$t$，@eq:pcs-decay成立。

对于任何其他的$t$，我们取这样的时间$t_j \to t$。设$x \notin N_t$。我们需要满足$x_j \notin N_{t_j}$和$u(x_j, t_j) \to u(x, t)$的点$x_j \to x$。任何满足$x_j \to x$的$x_j \notin N_{t_j}$都可以。最小点$y(x_j, t_j)$有界（@thm:phj-hopf-lax），并且由$A$的连续性，它们的每个极限都是$(x, t)$的最小点。这样的点只有一个，因此$y(x_j, t_j) \to y(x, t)$，再由@eq:pcs-lax-oleinik得到结论。
:::

::: solution exr:pcs-cole-hopf-proof
第一步，热方程。设$\phi_0 = e^{-G/(2\varepsilon)}$。由于$|G(x)| \le B|x|$，对每个$a > 0$，存在数$A_1$，使得$|\phi_0(x)| \le e^{B|x|/(2\varepsilon)} \le A_1e^{ax^2}$成立。因此，由@thm:pht-cauchy，在$0 < t < T_a$上取初值$\phi_0$的热方程$v_t = v_{xx}$，有解$v$，且当$a \to 0$时$T_a \to \infty$。设$\phi(x, t) = v(x, \varepsilon t)$。则$\phi_t = \varepsilon\phi_{xx}$，且
$$ \phi(x, t) = \frac{1}{\sqrt{4\pi\varepsilon t}} \int_{-\infty}^\infty e^{-(x - y)^2/(4\varepsilon t)} e^{-G(y)/(2\varepsilon)} \, dy = \frac{1}{\sqrt{4\pi\varepsilon t}} \int_{-\infty}^\infty e^{-A(y; x, t)/(2\varepsilon)} \, dy . $$
它为正，且各阶导数都存在。在$x$方向上的导数可以在积分号下求。它带来因子$-\frac{x - y}{2\varepsilon t}$，所以$-2\varepsilon \frac{\phi_x}{\phi}$是@eq:pcs-cole-hopf-solution。

第二步，方程。设$U = -2\varepsilon \log \phi$。在@eq:pcs-cole-hopf之前的计算表明$U_t + \frac12 (U_x)^2 = \varepsilon U_{xx}$。我们对$x$求导。当$u^\varepsilon = U_x$时，这给出@eq:pcs-viscous-burgers。

第三步，平均值。函数$e^{-A(y; x, t)/(2\varepsilon)}$在$y$上局部利普希茨连续，且当$|y| \to \infty$时趋于$0$。对几乎每个$y$，它的导数是$\frac{1}{2\varepsilon} \big( \frac{x - y}{t} - g(y) \big) e^{-A/(2\varepsilon)}$。导数的积分为$0$。所以在@eq:pcs-cole-hopf-solution中，我们可以把$\frac{x - y}{t}$换成$g(y)$。因此，$u^\varepsilon(x, t)$是$g$的平均值，并且$|u^\varepsilon| \le B$。

第四步，初值。设$g$在$x_0$处连续。令$y = x + \sqrt t \, z$。则$A(y; x, t) = \frac{z^2}{2} + G(x + \sqrt t \, z)$，并把分子和分母同除以$e^{-G(x)/(2\varepsilon)}$。当$t \le 1$时，$z$的权重介于$e^{-(z^2/2 + B|z|)/(2\varepsilon)}$和$e^{-(z^2/2 - B|z|)/(2\varepsilon)}$之间。所以
$$ |u^\varepsilon(x, t) - g(x_0)| \le C \int_{-\infty}^\infty |g(x + \sqrt t \, z) - g(x_0)| \, e^{-(z^2/2 - B|z|)/(2\varepsilon)} \, dz , $$
其中$\frac1C$是下界的积分。当$(x, t) \to (x_0, 0)$时，对每个$z$，被积函数趋于$0$。它有可积的控制函数，所以由控制收敛定理，积分趋于$0$。
:::

::: solution exr:pcs-cubic
从$1$到$-1$的单个激波，速度为$1$，弦为$y = k$。当$-1 < k < 0$时，有$k^3 > k$，所以@eq:pcs-chord不成立。

从$1$到$w$的激波，速度为$1 + w + w^2$。若$2w^2 - w - 1 = 0$，则$f'(w) = 3w^2$，所以$w = -\frac12$，速度为$\frac34$。条件@eq:pcs-chord成立：当$k \le 1$时，$k^3 - \frac34 k - \frac14 = (k - 1)(k + \frac12)^2 \le 0$。从$-\frac12$到$-1$，通量是凹的，所以有$3u^2 = \frac xt$且$u < 0$的扇形。解为
$$ u = 1 \ \Big( \frac xt < \frac34 \Big) , \qquad u = -\sqrt{\frac{x}{3t}} \ \Big( \frac34 < \frac xt < 3 \Big) , \qquad u = -1 \ \Big( \frac xt > 3 \Big) . $$
在扇形中，$u$属于$C^1$类，且满足$u_t + 3u^2u_x = 0$。在$x = 3t$处它连续，跃变高度为$0$。所以@prop:pcs-entropy-jump在两条直线上都适用。初值被取到，因为当$x < 0$时$u = g$，且当$x > 3t$时也是如此。解是一个激波和一个扇形，它们相接。
:::

::: solution exr:pcs-l1-scheme
只需处理一步。设$\mu = \frac\tau h$，设$U'$和$V'$为从$U$和$V$一步之后的值。设$W_j = \max(U_j, V_j)$，其一步后的值为$W'$。由@prop:pcs-godunov的第一部分得$W_j' \ge U_j'$和$W_j' \ge V_j'$。因此$\max(U_j' - V_j', 0) \le W_j' - V_j'$。我们对$|j| \le J$求和。内层通量抵消：
$$ \sum_{|j| \le J} (W_j' - V_j') = \sum_{|j| \le J} (W_j - V_j) - \mu \big( F(W_J, W_{J+1}) - F(V_J, V_{J+1}) \big) + \mu \big( F(W_{-J-1}, W_{-J}) - F(V_{-J-1}, V_{-J}) \big) . $$
由于$|W_j - V_j| \le |U_j - V_j| \to 0$，且$F$在有界集上是利普希茨连续的，在$|j| \to \infty$下，最后两项当$J \to \infty$时趋于$0$。因为$W_j - V_j = \max(U_j - V_j, 0)$，
$$ \sum_j \max(U_j' - V_j', 0) \le \sum_j \max(U_j - V_j, 0) . $$
我们交换 $U$ 和 $V$，并将两个不等式相加。
:::

::: solution exr:pcs-lax1957
我们用函数$G(y) = \int_{-\infty}^y g \, dx$。它与@eq:pcs-action中的函数相差一个常数，所以最小点相同。当$y \le -R$时它为$0$，当$y \ge R$时等于$m = \int g \, dx$。另外，$\min G = -P$，且$Q = m + P$。值$y = \mp R$表明$P, Q \ge 0$。

1. 设$U$为初值$G$的霍普夫-拉克斯解。对固定的$t$，当$U(x, t) = 0$远在左侧、$U(x, t) = m$远在右侧时，因为那里$u = 0$，且唯一的极小点是$y = x$。这也可以由@eq:pcs-contraction中的锥体推出。所以$\int_{-\infty}^y u(x, t) \, dx = U(y, t)$。我们有$\min_y U(y, t) = \min_y \min_z \big( \frac{(y - z)^2}{2t} + G(z) \big) = \min G = -P$。$u(\cdot, t)$的积分$m$不变，所以$Q$也不变。

2. 设$x > R$和$x \notin N_t$。对$y \ge R$，$A$的最小值是$m$，在$y = x$处取到。对$y < -R$，其值大于在$y = -R$处的值。对$|y| \le R$，最小值介于$\frac{(x - R)^2}{2t} - P$和$\frac{(x + R)^2}{2t} - P$之间。我们与$m = Q - P$比较。若$x > \sqrt{2Qt} + R$，则$y(x, t) = x$且$u = 0 = N$成立。若$x < \sqrt{2Qt} - R$，则$|y(x, t)| \le R$，且$|u - N| = \frac{|y|}{t} \le \frac Rt$。在剩下的长度至多为$2R$的区间内，$u$是$0$或$\frac{x - y}{t}$，且$|y| \le R$，所以$|u|$和$|N|$至多为$\sqrt{2Q/t} + \frac{2R}{t}$。对$x < -R$，同样成立，只需把$P$换成相应的一项。对$|x| \le R$，有$|y(x, t)| \le R$，因为位于外面的每个$y$都比$[-R, R]$较近的一端更差。所以$|u| \le \frac{2R}{t}$且$|N| \le \frac Rt$。把各部分相加：
$$ \int |u - N| \, dx \le \frac Rt \big( \sqrt{2Qt} + \sqrt{2Pt} \big) + 2 \cdot 2R \cdot 2\Big( \sqrt{\frac{2\max(P, Q)}{t}} + \frac{2R}{t} \Big) + 2R \cdot \frac{3R}{t} \le \frac{C}{\sqrt t} . $$
$N$的两个三角形的面积是$P$和$Q$。所以当$t$很大时，只能看到这两个数，误差趋于$0$。

3. 设$f$严格凸，并假设经过变量替换后$f(0) = f'(0) = 0$，如@chk:pcs-opening第3部分那样。当$t$很大时，由@prop:pcs-decay，$u$很小，且$f(u)$接近$\frac12 f''(0)u^2$。所以可以预期$N = \frac{x}{f''(0)t}$介于$-\sqrt{2Pf''(0)t}$和$\sqrt{2Qf''(0)t}$之间。请与论文正文对照。
:::

::: solution exr:pcs-oleinik1957
1. 在@thm:pcs-lax-oleinik的证明第5步中，关于$u$只用了三个事实。它有界；对$t > 0$上的检验函数满足积分方程；对几乎所有点满足界@eq:pcs-one-sided。用$E$代替$\frac1\theta$后，平均值在$\psi$的支集上满足$(u_\varepsilon)_x \le \frac{E}{t_0}$，其余不变。因此$u$满足@eq:pcs-entropy。按假设它取到初值，所以它是熵解。由@cor:pcs-unique可知它是唯一的，且由@eq:pcs-lax-oleinik给出。
2. 要寻找的想法是用对偶法证明。对两个解$u$和$v$，写出$f(u) - f(v) = b(x, t)(u - v)$，其中$b = \int_0^1 f'(v + s(u - v)) \, ds$。若初值相同，积分方程给出$\iint (u - v)(\psi_t + b\psi_x) = 0$。若对每个检验函数$\chi$都能解线性输运方程$\psi_t + b\psi_x = \chi$，则$u = v$。函数$b$不连续，所以先作光滑化。单侧界说明$b_x$有上界。所以当$t$增大时，$b$的特征线不会散得太快，这就给出$\psi_x$的界。
:::

::: solution exr:pcs-order
程序`examples/N9/conservation/conservation.go`包含该格式和精确的平均值。误差为

| $h$ | $t = 1$处的误差 | 阶数 | $t = 4$处的误差 | 阶数 |
| --- | --- | --- | --- | --- |
| $1/20$ | $0.06024$ | | $0.06240$ | |
| $1/40$ | $0.03494$ | $0.79$ | $0.03638$ | $0.78$ |
| $1/80$ | $0.02000$ | $0.80$ | $0.02083$ | $0.80$ |
| $1/160$ | $0.01130$ | $0.82$ | $0.01175$ | $0.83$ |
| $1/320$ | $0.00631$ | $0.84$ | $0.00655$ | $0.84$ |

阶数取两个误差之比的以$2$为底的对数。它小于$1$，增长缓慢。在$t = 1$处，误差与$h\log\frac1h$之比从$0.40$降到$0.35$。所以误差的变化近似像$h\log\frac1h$。若解有激波而没有扇形，误差将与$h$成正比，因为格式把它保持在几个网格单元内。对数来自初值跳跃处扇形的起点，那里斜率$\frac1t$很大。在某个区间上从$0$连续增到$1$的初值，给出与$h$成正比的误差，尽管解有同样的两个角点。
:::

::: solution exr:pcs-lean
分子是$\frac12 (b - a)(b + a)$，我们约去$b - a \ne 0$。

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic.FieldSimp
import Mathlib.Tactic.Ring

theorem shock_speed (a b : ℝ) (h : a ≠ b) :
    (b ^ 2 / 2 - a ^ 2 / 2) / (b - a) = (a + b) / 2 := by
  have h' : b - a ≠ 0 := sub_ne_zero.mpr h.symm
  field_simp
  ring
```
:::

---
title: 答案与解法
---

## 自我检测

::: answer chk:itof-opening
1. 链式法则预测$B_t^3 = B_0^3 + 3 \int_0^t B_s^2 \, dB_s$。由$f(x) = x^3$和$f''(x) = 6x$，@eq:itof-one中多出$\frac12 \int_0^t 6 B_s \, ds = 3 \int_0^t B_s \, ds$。
2. 对$x \in C^1$，和$\sum_k f''(\xi_k) (\Delta x_k)^2$（其中$\xi_k$介于$x_{t_k}$与$x_{t_{k+1}}$之间）至多为$\max \lvert f'' \rvert \cdot \max_k \lvert \Delta x_k \rvert \cdot \sum_k \lvert \Delta x_k \rvert$，这里取$\lvert f'' \rvert$在$x$的取值范围上的最大值。最后一个和至多为$t \max \lvert x' \rvert$，且当网格$\max_k \lvert \Delta x_k \rvert \to 0$时趋于 0。
:::

::: answer chk:itof-product
1. 过程$e^t$具有有限变差，所以它与$B^2$的括号为$0$，并且$d(B_t^2 e^t) = e^t (2 B_t \, dB_t + dt) + B_t^2 e^t \, dt = 2 e^t B_t \, dB_t + e^t (1 + B_t^2) \, dt$。
2. 由$\langle M, A \rangle = 0$得$M_t A_t = M_0 A_0 + \int_0^t M_s \, dA_s + \int_0^t A_s \, dM_s$，这正是普通微积分中的分部积分：括号项为$0$，因为$A$具有有限变差。
:::

::: answer chk:itof-formula
1. 取$f = \cos$，得$d \cos(B_t) = -\sin(B_t) \, dB_t - \frac12 \cos(B_t) \, dt$。所以$\cos(B_t) + \frac12 \int_0^t \cos(B_s) \, ds = \cos(B_0) - \int_0^t \sin(B_s) \, dB_s$是局部鞅，有限变差过程是$\frac12 \int_0^t \cos(B_s) \, ds$。
2. 这里$\partial_1 f = x_2$，$\partial_2 f = x_1$，$\partial_{12} f = \partial_{21} f = 1$，$\partial_{11} f = \partial_{22} f = 0$。所以$d(B^1 B^2) = B^2 \, dB^1 + B^1 \, dB^2 + d\langle B^1, B^2 \rangle$，即@eq:itof-product；最后一项由表得$0$。
:::

::: answer chk:itof-time
1. 由@cor:itof-time，得$d e^{B_t + ct} = e^{B_t + ct} (dB_t + (c + \frac12) \, dt)$，所以$c = -\frac12$。
2. 是的：$\Delta h = 2 - 2 = 0$。均值为$\mathbb{E} (B^1_t)^2 - \mathbb{E} (B^2_t)^2 = t - t = 0$，与鞅$h(B_t) = 2 \int_0^t B^1 \, dB^1 - 2 \int_0^t B^2 \, dB^2$一致。
:::

::: answer chk:itof-exponential
1. $\langle X \rangle_t = 4t$，所以$\mathcal{E}(X)_t = \exp(2 (B_t - B_0) + t - 2t) = \exp(2 (B_t - B_0) - t)$，并且$d\mathcal{E}(X) = \mathcal{E}(X) (2 \, dB + dt)$。
2. 括号$\langle X + Y + \langle X, Y \rangle \rangle$等于$\langle X + Y \rangle = \langle X \rangle + 2 \langle X, Y \rangle + \langle Y \rangle$，因为$\langle X, Y \rangle$具有有限变差。所以$\mathcal{E}(X + Y + \langle X, Y \rangle)$的指数为$(X - X_0 - \frac12 \langle X \rangle) + (Y - Y_0 - \frac12 \langle Y \rangle)$，即两个指数之和。
:::

::: answer chk:itof-bessel
1. $\partial_i \lvert x \rvert = x_i / \lvert x \rvert$，$\partial_{ii} \lvert x \rvert = 1/\lvert x \rvert - x_i^2 / \lvert x \rvert^3$。对$i$求和得$d / \lvert x \rvert - 1/\lvert x \rvert = (d - 1)/\lvert x \rvert$，它的一半在$x = B$处就是漂移$(d - 1)/(2R)$。
2. 对于$d = 3$，$h(\rho) = 1/\rho$，所以$\mathbb{P}_x(S_1 < S_4) = (1/4 - 1/2)/(1/4 - 1) = 1/3$。
:::

::: answer chk:itof-moments
1. $\mathbb{E} \int_0^t B_s^{2n - 2} \, ds = \int_0^t m_{2n - 2}(s) \, ds < \infty$，所以被积函数属于$L^2$，且该积分是$\mathbb{H}^2$中一个从$0$出发的鞅在$t$处的取值（@cor:itoi-isometry）。
2. $m_8(t) = \frac{8 \cdot 7}{2} \int_0^t 15 s^3 \, ds = 28 \cdot \frac{15}{4} t^4 = 105 t^4$，并且$105 = 7!!$。
:::

## 练习题

::: solution exr:itof-cube
取$f(x) = x^3$，由@eq:itof-one得$B_t^3 = 3 \int_0^t B_s^2 \, dB_s + 3 \int_0^t B_s \, ds$。所以$B_t^3 - 3 \int_0^t B_s \, ds = 3 \int_0^t B_s^2 \, dB_s$是连续局部鞅；因为$\mathbb{E} \int_0^t B_s^4 \, ds = t^3 < \infty$，它还是鞅。两边除以$3$，该恒等式变为$\int_0^t B^2 \, dB - B_t^3/3 = -\int_0^t B_s \, ds$，即@exr:itoi-cube之差。
:::

::: solution exr:itof-tb
在@eq:itof-product中取$X_t = t$和$Y = B$。过程$t$连续且具有有限变差，所以$\langle t, B \rangle = 0$，且$t B_t = 0 \cdot B_0 + \int_0^t s \, dB_s + \int_0^t B_s \, ds$。关于$ds$的积分是@thm:bv-parts的斯蒂尔杰斯积分。将其移到另一边即得该恒等式。
:::

::: solution exr:itof-exp-b
取$f = \exp$，得$e^{B_t} = e^{B_0} + \int_0^t e^{B_s} \, dB_s + \frac12 \int_0^t e^{B_s} \, ds$。

对$f(t, x) = e^{x - t/2}$，$\partial_t f + \frac12 \partial_{xx} f = -\frac12 f + \frac12 f = 0$，所以由@cor:itof-time得$e^{B_t - t/2} = e^{B_0} + \int_0^t e^{B_s - s/2} \, dB_s$。用乘积法则，$e^{-t/2}$具有有限变差，括号项为$0$，故$d(e^{B_t} e^{-t/2}) = e^{-t/2} (e^{B_t} \, dB_t + \frac12 e^{B_t} \, dt) - \frac12 e^{B_t} e^{-t/2} \, dt = e^{B_t - t/2} \, dB_t$。
:::

::: solution exr:itof-independent
坐标满足$\langle B^1, B^2 \rangle = 0$（@ex:qvs-correlated），所以@eq:itof-product没有括号项。坐标$B^1_t$和$B^2_t$相互独立，方差为$t$，所以$\mathbb{E} (B^1_t B^2_t)^2 = \mathbb{E} (B^1_t)^2 \, \mathbb{E} (B^2_t)^2 = t^2$。由等距性质，这两个积分是$[0, t]$上$\mathbb{H}^2$中的鞅；由@eq:itoi-polarized，它们乘积的期望为$\mathbb{E} \int_0^t B^1_s B^2_s \, d\langle B^2, B^1 \rangle_s = 0$，因此
$$ \mathbb{E} (B^1_t B^2_t)^2 = \mathbb{E} \int_0^t (B^1_s)^2 \, ds + \mathbb{E} \int_0^t (B^2_s)^2 \, ds = \frac{t^2}{2} + \frac{t^2}{2} = t^2 . $$
:::

::: solution exr:itof-heat-exp
1. $\partial_t g = -\frac{\theta^2}{2} g$和$\partial_{xx} g = \theta^2 g$，所以$\partial_t g + \frac12 \partial_{xx} g = 0$。由@prop:itof-heat，$g(t, B_t)$是连续局部鞅，$\mathcal{E}(\theta B)_t = g(t, B_t) / g(0, B_0)$也是连续局部鞅。
2. $\partial_t f = \frac{\theta^2}{2} f$，$\partial_{xx} f = -\theta^2 f$，所以$f$满足@eq:itof-backward-heat。由@cor:itof-time，$f(t, B_t) = f(0, B_0) - \theta \int_0^t \sin(\theta B_s) \, e^{\theta^2 s/2} \, dB_s$。在$[0, T]$上被积函数以$\lvert \theta \rvert e^{\theta^2 T/2}$为界，所以由@cor:itoi-isometry，该积分对每个$T$都是$[0, T]$上的鞅。当$B_0 = 0$时，$f(t, B_t)$的期望为$f(0, 0) = 1$，所以$\mathbb{E} \cos(\theta B_t) = e^{-\theta^2 t/2}$。$B_t$的分布对称，所以$\mathbb{E} \sin(\theta B_t) = 0$，$\mathbb{E} e^{i \theta B_t} = e^{-\theta^2 t/2}$。
:::

::: solution exr:itof-hermite-four
1. $\partial_t H_4 = -6x^2 + 6t$和$\frac12 \partial_{xx} H_4 = 6x^2 - 6t$，所以和是$0$。由@cor:itof-time与$H_4(0, 0) = 0$和$\partial_x H_4 = 4x^3 - 12tx$，得$H_4(t, B_t) = \int_0^t (4 B_s^3 - 12 s B_s) \, dB_s$。
2. 对每个$n$，同样有$H_n(t, B_t) = \int_0^t \partial_x H_n(s, B_s) \, dB_s$，且$\partial_x H_n$是$s$和$x$的多项式。由@prop:itof-moments，$\mathbb{E} \int_0^t (\partial_x H_n(s, B_s))^2 \, ds$是有限个形如$c \int_0^t s^j m_{2i}(s) \, ds$的项之和，且每一项都有限。所以每个积分都是$[0, t]$上$\mathbb{H}^2$中的鞅。由等距性质，
$$ \mathbb{E} H_4(t, B_t)^2 = \int_0^t \mathbb{E} (4 B_s^3 - 12 s B_s)^2 \, ds = \int_0^t (16 \cdot 15 s^3 - 96 s \cdot 3 s^2 + 144 s^2 \cdot s) \, ds = \int_0^t 96 s^3 \, ds = 24 t^4 . $$
:::

::: solution exr:itof-even-moments
$e^{\theta B_t} = \sum_n \theta^n B_t^n / n!$的部分和被$e^{\lvert \theta \rvert \lvert B_t \rvert} \le e^{\theta B_t} + e^{-\theta B_t}$所限制，其平均值为$2 e^{\theta^2 t/2} < \infty$。由占优收敛性（@thm:mct-dominated），得$\mathbb{E} e^{\theta B_t} = \sum_n \theta^n m_n(t) / n!$。另一方面，$e^{\theta^2 t/2} = \sum_k \theta^{2k} t^k / (2^k k!)$。在$\mathbb{R}$上两个幂级数相等，则其系数相同，因此$m_{2k + 1}(t) = 0$和
$$ m_{2k}(t) = \frac{(2k)!}{2^k \, k!} \, t^k = (2k - 1)!! \, t^k , $$
因为 $(2k)! = (2 \cdot 4 \cdots 2k) \cdot (1 \cdot 3 \cdots (2k - 1)) = 2^k k! \, (2k - 1)!!$。
:::

::: solution exr:itof-exp-bounded
1. $Z_t = \exp(\int_0^t H \, dB - \frac12 \int_0^t H^2 \, ds)$，所以
$$ Z_t^2 = \exp \Bigl( \int_0^t 2H \, dB - \frac12 \int_0^t 4H^2 \, ds \Bigr) \exp \Bigl( \int_0^t H^2 \, ds \Bigr) = \mathcal{E}(2 H \cdot B)_t \, e^{\int_0^t H_s^2 \, ds} \le e^{c^2 t} \, \mathcal{E}(2 H \cdot B)_t . $$
过程$\mathcal{E}(2 H \cdot B)$由@thm:itof-exponential可知是正的连续局部鞅，因此是超鞅（@prop:qvs-supermartingale），其期望至多为$1$。所以$\mathbb{E} Z_t^2 \le e^{c^2 t}$。
2. 由@thm:itof-exponential得$Z = 1 + \int Z H \, dB$。由第1部分和Fubini定理得$\mathbb{E} \int_0^t Z_s^2 H_s^2 \, ds \le c^2 \int_0^t e^{c^2 s} \, ds < \infty$，因此$ZH$在$[0, t]$上属于$L^2$，且该积分由@cor:itoi-isometry可知是$[0, t]$上的鞅。由于$t$是任意的，故$Z$是鞅。
:::

::: solution exr:itof-squared-bessel
$R$是连续半鞅，其鞅部分为$W$，因此$\langle R \rangle = \langle W \rangle$且$\langle R \rangle_t = t$。对$f(x) = x^2$应用伊藤公式，或由@eq:itoi-square，可得
$$ dZ = 2R \, dR + d\langle R \rangle = 2R \, dW + (d - 1) \, dt + dt = 2 \sqrt{Z} \, dW + d \, dt , $$
因为$R = \sqrt Z$且$R > 0$，所以得@eq:itof-squared-bessel。
:::

::: solution exr:itof-bessel-mean
由@ex:itof-powers的第2部分得$R_t^2 = \lvert x \rvert^2 + 2 \sum_i \int_0^t B^i_s \, dB^i_s + dt$，因此$R_t^2 - dt$等于$\lvert x \rvert^2$加上一个连续局部鞅。每个被积函数满足$\mathbb{E} \int_0^t (B^i_s)^2 \, ds = \int_0^t (x_i^2 + s) \, ds < \infty$，所以由@cor:itoi-isometry可知，每个积分都是$[0, t]$上的鞅，其期望为$0$。故$\mathbb{E} R_t^2 = \lvert x \rvert^2 + dt$。当$d = 3$、$\lvert x \rvert = 1$、$t = 1$时，此式为$4$，而模拟值$4.0277$比它高$0.55$个标准误差。
:::

::: solution exr:itof-annulus-rd
对于$d = 2$、$h(\rho) = \ln \rho$和
$$ \mathbb{P}_x(S_a < S_b) = \frac{\ln b - \ln \lvert x \rvert}{\ln b - \ln a} ; $$
对于$d \ge 3$、$h(\rho) = \rho^{2 - d}$和
$$ \mathbb{P}_x(S_a < S_b) = \frac{\lvert x \rvert^{2 - d} - b^{2 - d}}{a^{2 - d} - b^{2 - d}} . $$
当$b$增大时，$S_b$增大到$\infty$，因为连续路径在每个$[0, T]$上有界。因此事件$\{S_a < S_b\}$增大到$\{S_a < \infty\}$，而$\mathbb{P}_x(S_a < \infty)$是这些公式的极限。对$d = 2$，极限是$1$：运动到达以$0$为中心的每个球面，同样也到达每个圆盘，这就是@prop:ctm-recurrence的常返。对$d \ge 3$，极限是$(a / \lvert x \rvert)^{d - 2} < 1$，即暂留。对$d = 3$、$a = 1/2$、$\lvert x \rvert = 1$，极限是$1/2$；@ex:itof-annulus中半径为$4$的外层球面把它降为$3/7$。
:::

::: solution exr:itof-log
函数$\ln \lvert x \rvert$属于$C^2$，且在$U = \mathbb{R}^2 \setminus \{0\}$上调和；由@prop:itof-polar知$B$始终留在$U$中。由@thm:itof-ito在$U$上得$\ln \lvert B_t \rvert = \ln \lvert x \rvert + \sum_i \int_0^t B^i_s \lvert B_s \rvert^{-2} \, dB^i_s$，它是连续局部鞅。

关于期望：依分布有$B_t = x + \sqrt t \, Z$，所以$\ln \lvert B_t \rvert - \frac12 \ln t$与$\ln \lvert Z + y \rvert$同分布，其中$y = x / \sqrt t \to 0$。关于$\lvert y \rvert \le 1$：$\mathbb{E} (\ln \lvert Z + y \rvert)^2$有界。当$\lvert Z + y \rvert \ge 1$时，$0 \le \ln \lvert Z + y \rvert \le \lvert Z \rvert + 1$；当$\lvert Z + y \rvert < 1$时，$Z + y$的密度至多为$1/(2\pi)$，所以这部分贡献至多为$\frac{1}{2\pi} \int_{\lvert u \rvert < 1} (\ln \lvert u \rvert)^2 \, du = \int_0^1 \rho (\ln \rho)^2 \, d\rho = \frac14$。$L^2$中有界的函数族一致可积，且几乎必然有$\ln \lvert Z + y \rvert \to \ln \lvert Z \rvert$，因为几乎必然有$Z \ne 0$。由@thm:mct-vitali，期望收敛。所以$\mathbb{E} \ln \lvert B_t \rvert = \frac12 \ln t + \mathbb{E} \ln \lvert Z \rvert + o(1)$趋于$\infty$，但鞅的期望应为常数。
:::

::: solution exr:itof-inverse-l2
设$p_t(y) = (2 \pi t)^{-3/2} e^{-\lvert y - x \rvert^2 / (2t)}$为$B_t$的密度。以$\lvert y \rvert = 1/2$为界把$\mathbb{E} N_t^2 = \int \lvert y \rvert^{-2} p_t(y) \, dy$分成两部分。当$\lvert y \rvert \ge 1/2$时，被积函数至多为$4 p_t(y)$，贡献至多为$4$。当$\lvert y \rvert < 1/2$时，$\lvert y - x \rvert \ge 1/2$，因此$p_t(y) \le (2\pi t)^{-3/2} e^{-1/(8t)}$。取$u = 1/t$，函数$(u / 2\pi)^{3/2} e^{-u/8}$在$u = 12$处最大，最大值为$0.589$。又$\int_{\lvert y \rvert < 1/2} \lvert y \rvert^{-2} \, dy = 4\pi \cdot \frac12 = 2\pi$。所以
$$ \mathbb{E} N_t^2 \le 4 + 0.589 \cdot 2\pi \le 7.71 \qquad (t > 0), $$
且$N_0 = 1$。$L^2$中有界的函数族一致可积。由@prop:itof-inverse-strict知，$N$是连续局部鞅，但不是鞅；其期望$2\Phi(1/\sqrt t) - 1$（@eq:qvs-inverse-norm-mean）降到$0$。
:::

::: solution exr:itof-exp-sup
首先，$Z_t \to 0$。过程$Y = \mathcal{E}(B/2)$（即$Y_t = e^{B_t/2 - t/8}$）由@prop:itof-exp-bm知是鞅，且$\sqrt{Z_t} = e^{-t/8} Y_t$。对$[n, n + 1]$应用Doob不等式（@prop:ctm-doob），
$$ \mathbb{P} \Bigl( \sup_{n \le t \le n + 1} \sqrt{Z_t} > \varepsilon \Bigr) \le \mathbb{P} \Bigl( \sup_{n \le t \le n + 1} Y_t > \varepsilon e^{n/8} \Bigr) \le \frac{\mathbb{E} Y_{n + 1}}{\varepsilon e^{n/8}} = \frac{e^{-n/8}}{\varepsilon} . $$
这些界限在 $n$ 上的和是有限的，因此由 Borel-Cantelli 引理可知，对所有足够大的 $n$，几乎必然成立 $\sup_{[n, n + 1]} Z \le \varepsilon^2$。由于 $\varepsilon > 0$ 是任意的，故 $Z_t \to 0$ 几乎必然成立。

令 $a \ge 1$ 和 $T_a = \inf \{ t : Z_t = a \}$；对于 $a = 1$、$T_a = 0$。停止过程 $Z^{T_a}$ 是一个取值于 $(0, a]$ 的鞅（@thm:ctm-optional-stopping），因此 $\mathbb{E} Z_{t \wedge T_a} = 1$。在 $t \to \infty$、$Z_{t \wedge T_a} \to a$ 上关于 $\{T_a < \infty\}$，以及在 $\to 0$、$\{T_a = \infty\}$ 上。由有界收敛性得 $1 = a \, \mathbb{P}(T_a < \infty)$。由于 $Z$ 是连续的且趋于 $0$，其上确界可达，因此 $\{\sup_t Z_t \ge a\} = \{T_a < \infty\}$ 且 $\mathbb{P}(\sup_t Z_t \ge a) = 1/a$。令 $a$ 递减至某一给定值，可得 $\mathbb{P}(\sup_t Z_t > a) = 1/a$ 也成立。
:::

::: solution exr:itof-taylor
设$0 = t_0 < \dots < t_n = t$的网度为$\delta \to 0$，记$\Delta_k = B_{t_{k+1}} - B_{t_k}$、$h_k = t_{k+1} - t_k$和$M = \sup \lvert f'' \rvert$。由泰勒公式，取$B_{t_k}$与$B_{t_{k+1}}$之间的中值$\xi_k$，得$f(B_t) - f(B_0) = S_1 + \frac12 (S_2 + S_3 + S_4)$，其中
$$ S_1 = \sum_k f'(B_{t_k}) \Delta_k , \quad S_2 = \sum_k f''(B_{t_k}) h_k , \quad S_3 = \sum_k f''(B_{t_k}) (\Delta_k^2 - h_k) , \quad S_4 = \sum_k (f''(\xi_k) - f''(B_{t_k})) \Delta_k^2 . $$
由@prop:itoi-riemann知，$S_1 \to \int_0^t f'(B) \, dB$依概率成立；对每条路径，$S_2 \to \int_0^t f''(B_s) \, ds$是连续函数的黎曼和。$S_3$中的项$Y_k$两两正交：对$j < k$，$\mathbb{E}[Y_j Y_k] = \mathbb{E}[Y_j f''(B_{t_k}) \mathbb{E}[\Delta_k^2 - h_k \mid \mathcal{F}_{t_k}]] = 0$。且$\mathbb{E} Y_k^2 \le M^2 \mathbb{E} (\Delta_k^2 - h_k)^2 = 2 M^2 h_k^2$。所以$\mathbb{E} S_3^2 \le 2 M^2 \sum_k h_k^2 \le 2 M^2 t \delta \to 0$。对$S_4$，令$K = \max_{s \le t} \lvert B_s \rvert$和$w(r) = \sup \{ \lvert f''(u) - f''(v) \rvert : \lvert u \rvert, \lvert v \rvert \le K, \lvert u - v \rvert \le r \}$，则$\lvert S_4 \rvert \le w(\max_k \lvert \Delta_k \rvert) \sum_k \Delta_k^2$。路径在$[0, t]$上一致连续，且$f''$在$[-K, K]$上，所以第一个因子对每条路径趋于$0$，并由@thm:brown-quadratic-variation知$\sum_k \Delta_k^2 \to t$依概率成立。所以$S_4 \to 0$依概率成立，右边的极限是@eq:itof-one。$f''$的有界性只用于$S_3$；局部化可以去掉这一条件，如@thm:itof-ito第2步那样。
:::

::: solution exr:itof-c1
设$\rho_n \ge 0$在$[-1/n, 1/n]$内光滑且具有积分$1$，并满足$f_n = f * \rho_n$。则$f_n \in C^\infty$、$f_n \to f$和$f_n' = f' * \rho_n \to f'$在紧集上一致成立，因为$f$和$f'$连续。由于$f'$绝对连续，故$f_n'' = f'' * \rho_n$，因此$\lvert f_n'' \rvert \le M = \sup \lvert f'' \rvert$。在每个$[-K, K]$上，对$L^1$中的$f_n'' \to f''$：用$L^1([-K-1, K+1])$中的连续函数$g$（即@thm:lsp-dense）逼近$f''$，利用$\lVert (f'' - g) * \rho_n \rVert_{L^1([-K, K])} \le \lVert f'' - g \rVert_{L^1([-K-1, K+1])}$和$g * \rho_n \to g$的一致性。由@prop:lsp-riesz-subsequence及在$K = 1, 2, \dots$上的对角线选取，可得一个子列（仍记为$f_n''$）在除勒贝格零测集$\mathcal{N}$外收敛至$f''$。

对$f_n$应用伊藤公式，得$f_n(B_t) = f_n(B_0) + \int_0^t f_n'(B) \, dB + \frac12 \int_0^t f_n''(B_s) \, ds$。左边趋于$f(B_t)$。被积函数$f_n'(B_s)$趋于$f'(B_s)$，且被连续适应过程$\sup \{ \lvert f'(y) \rvert : \lvert y \rvert \le \max_{r \le s} \lvert B_r \rvert + 1 \}$有界；由@thm:itoi-dominated，随机积分依概率收敛。对最后一项，当$s > 0$时，$B_s$有密度，所以由Fubini定理（@thm:fub-fubini）得$\mathbb{E} \int_0^t \mathbf{1}_{\mathcal{N}}(B_s) \, ds = \int_0^t \mathbb{P}(B_s \in \mathcal{N}) \, ds = 0$。因此几乎必然对几乎每个$s$有$f_n''(B_s) \to f''(B_s)$，且满足界$M$；由控制收敛（@thm:mct-dominated）得$\int_0^t f_n''(B_s) \, ds \to \int_0^t f''(B_s) \, ds$。同样的计算表明，$f''$的两个版本只在零测集上不同，它们给出的时间积分相同。

对$f(x) = x \lvert x \rvert / 2$，有$f'(x) = \lvert x \rvert$和$f'' = \operatorname{sgn}$，它们在$0$之外成立，所以
$$ \frac{B_t \lvert B_t \rvert}{2} = \frac{B_0 \lvert B_0 \rvert}{2} + \int_0^t \lvert B_s \rvert \, dB_s + \frac12 \int_0^t \operatorname{sgn}(B_s) \, ds . $$
对一般连续半鞅$X$，用Fubini定理的那一步不成立，因为$X$可能在零测集上停留正的时间；第9章用局部时处理这一点。
:::

::: solution exr:itof-moments-mc
兰兰对`examples/P6/itoformula`做`TestMomentsSizes`检验，使用`Moments`和种子$11$；同一条随机流的$n$次抽取，依次用于每个$n$。

| $n$ | $B_1^4$的平均值 | 标准误 | $\sqrt{96/n}$ | $B_1^6$的平均值 | 标准误 | $\sqrt{10170/n}$ |
| --- | --- | --- | --- | --- | --- | --- |
| $10^3$ | $2.9203$ | $0.2465$ | $0.3098$ | $12.7329$ | $1.6471$ | $3.1890$ |
| $10^4$ | $3.0357$ | $0.0908$ | $0.0980$ | $14.4258$ | $0.7991$ | $1.0085$ |
| $10^5$ | $2.9584$ | $0.0301$ | $0.0310$ | $14.5058$ | $0.3069$ | $0.3189$ |
| $10^6$ | $3.0044$ | $0.0098$ | $0.0098$ | $15.0263$ | $0.1021$ | $0.1008$ |

每缩小区间一次，标准误差约除以$\sqrt{10}$，且每个均值与$3$或$15$的距离都在$1.6$个预测标准误差以内。当$n$较小时，$B_1^6$的样本标准误差远低于预测值，在$n = 10^3$时约为其一半。$Z^6$的方差涉及$\mathbb{E} Z^{12} = 10395$，其中$77$%来自满足$\lvert Z \rvert > 3$的抽取，其概率为$0.0027$。$1000$的样本中约有三个这样的值，很容易漏掉最大的那些。所以对重尾量，小样本会低估自身的误差，由@prop:itof-moments得到的精确方差是更可靠的参考。
:::

::: solution exr:itof-discrete-product
证明对$n$进行归纳。当$n = 0$时，两边均为$0$。在归纳步骤中，和增加关于$k = n$的项，而$x_{n+1} y_{n+1} - x_n y_n = x_n \Delta y_n + y_n \Delta x_n + \Delta x_n \Delta y_n$是代数运算。这是@thm:itof-product背后的恒等式：最后一个和是变成$\langle X, Y \rangle$的项。

```lean
import Mathlib

open Finset

example (x y : ℕ → ℝ) (n : ℕ) :
    x n * y n - x 0 * y 0 =
      ∑ k ∈ range n, (x k * (y (k + 1) - y k) + y k * (x (k + 1) - x k)
        + (x (k + 1) - x k) * (y (k + 1) - y k)) := by
  induction n with
  | zero => simp
  | succ n ih =>
    rw [sum_range_succ, ← ih]
    ring
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::

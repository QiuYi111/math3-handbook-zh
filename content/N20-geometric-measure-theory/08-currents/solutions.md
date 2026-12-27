---
title: 答案与解法
---

## 自测

::: answer chk:curr-opening
1. 估计值是$k \cdot \pi \cdot \frac1k = \pi$。它不趋于$0$。和式不一定收敛到$0$：如果圆盘均匀地填满正方形的某个固定区域，那么 $\omega$ 上的极限是 $d\omega$ 的积分。
2. 盖子的面积等于从 $D$ 中剪去的孔的面积。
3. 一个半径为$k^{-2}$的圆，绕行$k^3$次。长度是$2\pi k$，用圆盘估计的结果是$k^3 \cdot \pi k^{-4} = \frac{\pi}{k}$。
:::

::: answer chk:curr-comass
1. 两者都是$5$，因为$2 = n - 1$。
2. 没有一个简单的单位 $2$-向量同时包含这两个平面。乘积 $\frac{1}{\sqrt2}(e_1 \wedge e_2 + e_3 \wedge e_4)$ 的长度为 $1$，取值为 $\sqrt2$，但它不是简单的。和 $e_1 \wedge e_2 + e_3 \wedge e_4$ 的质量范数为 $2$。
3. 两个命题中都是如此。$\Lambda_m L \, \xi$ 的长度由长度之积来估计，这需要 $\xi = u_1 \wedge \dots \wedge u_m$。然后第1部分把界推广到所有 $\xi$。
:::

::: answer chk:curr-currents
1. $(\partial [\![0, 1]\!]) \llcorner h = h(1) [\![1]\!] - h(0) [\![0]\!]$。对函数 $f$，@eq:curr-product-rule 的左边是 $\int_0^1 h f' \, dx$，右边是 $h(1) f(1) - h(0) f(0) - \int_0^1 h' f \, dx$。这就是分部积分。
2. $\mathbf{M}(T) = 1$，$\lVert T \rVert$ 是位于 $0$ 的原子测度，且 $\partial T(f) = \frac{\partial f}{\partial x}(0)$。边界具有无限质量，因为 $|f| \le 1$ 不能给出导数的界。
3. 向量场 $\vec{T}$ 只是 Borel 映射，最好的余向量可能逐点跳跃。上确界中的形式是光滑的。所以证明在紧集上取接近最好的常数余向量。
:::

::: answer chk:curr-pushforward
1. 上半圆从 $(1, 0)$ 到 $(-1, 0)$，下半圆则返回。像为 $[\![(1, 0), (-1, 0)]\!]$ 和 $[\![(-1, 0), (1, 0)]\!]$，其和为 $0$。也包含 $f_\#[\![D]\!] = 0$，因为 $2$ 形式的 $f^*$ 等于 $0$ 对于映射到一条直线的情况。所以是 $f_\#[\![S]\!] = \partial f_\#[\![D]\!] = 0$。
2. $T$、$Q$ 和 $\partial T$ 都改变符号。因此 @eq:curr-homotopy 的所有项都改变符号，而 $Q$ 取逆时针方向。
3. 对于半径为 $R$ 的圆及其圆心：$\frac{R}{2} \cdot 2 \pi R = \pi R^2$ 是面积，因此取等号。对于边长为 $2$ 的正方形：$R = \sqrt2$ 而 $\frac{\sqrt2}{2} \cdot 8 = 4 \sqrt2 > 4$。不取等号。
:::

::: answer chk:curr-normal
1. $u$ 在 $0$ 处跳跃 $1$，在 $1$ 处跳跃 $1$，在 $3$ 处跳跃 $-2$。因此边界为 $-[\![0]\!] - [\![1]\!] + 2 [\![3]\!]$，其质量为 $4$。
2. $T = 0$。由 @cor:curr-constancy 得 $T = c [\![\mathbb{R}^2]\!]$，且支集仅在 $c = 0$ 时紧致。
3. 是的。对于圆周$S$，电流$[\![S]\!]$是法向的，$\mathcal{H}^1(S) = 2\pi$有限，且$\lVert [\![S]\!] \rVert(S) = 2\pi > 0$。因此$\mathcal{H}^m(A) < \infty$不充分。
:::

::: answer chk:curr-integral
1. $E$是七条边的并集。$\theta = 3$位于从$p$到$q$的线段上，而$\theta = 1$位于其余六条边上。$\tau$是$q - p$、$r_i - q$和$p - r_i$的单位向量。
2. 对于单位圆，它具有质量$\pi$和边界$0$，是法向的。它不是整数值的，因为$\theta = \frac12$不是整数，并且$\theta$几乎处处唯一。
3. 在$y$上方两个点上的求和。它们的像的方向相反，所以结果为$1 - 1 = 0$。
:::

::: answer chk:curr-slicing
1. 对于$0 < r < 1$，$\langle T, f, r \rangle = [\![(r, 0), (0, r)]\!]$：外法向量是$\frac{1}{\sqrt2}(1, 1)$，边界沿逆时针方向。质量是$r \sqrt2$。由对称性，对于$1 < r < 2$，它是$(2 - r) \sqrt2$。积分是$\sqrt2$，且$L \, \mathbf{M}(T) = \sqrt2 \cdot 1$。等号成立。
2. $0$然后 $T \llcorner \{f \le r\} = T$，且两个项都是 $\partial T$。
3. 整个切片改变了符号，因为$\{f \le r\}$和$\{f > r\}$的两个电流之和为$\partial T - \partial T = 0$。
:::

::: answer chk:curr-flat-norm
1. $\partial [\![D]\!] = 0 + \partial [\![D]\!]$与$B = [\![D]\!]$时花费$\pi r^2$，而$B = 0$的花费是$2\pi r$。圆盘对于$r < 2$更好。
2. 平移的仿射同伦给出$T_j = \partial B_j$，至多差一个符号；对于单位圆，由@eq:curr-affine-homotopy得到$\mathbf{M}(B_j) \le \frac1j \cdot 2\pi$。两个圆只在两点相交，因此对每个$j$都有$\mathbf{M}(T_j) = 4\pi$，这就是极限。
3. $u(p) = 1$和$u(q) = -1$。所以$p$在$E_0$和$E_1$中，而$q$不在其中。
:::

::: answer chk:curr-computing
1. 正方形的花费是$1$，四条边的花费是$4$。沿边界的形式$w_e = \frac14$在正方形周围的和为$1$。在相邻的网格正方形周围，和的绝对值至多为$\frac14$。因此$\sum_e T_e w_e = 1$，最小花费是$1$。
2. 网格链$B$是电流$B$，而$T - \partial B$是电流$A$。花费是$\mathbf{M}(A) + \mathbf{M}(B)$，且$\mathbf{F}(T)$是对更多配对取的下确界。
3. 从外部到$s$的弧在两个方向上都可延伸，增益为$0$。因此$p(s) \ge p(\text{outside})$和$p(\text{outside}) \ge p(s)$，以及$B_s = p(\text{outside}) - p(s) = 0$。
:::

## 练习题

::: solution exr:curr-triple-segment
$\partial T = 3 [\![q]\!] - 3 [\![p]\!]$、$\mathbf{M}(T) = 3 \cdot 2 = 6$和$\mathbf{M}(\partial T) = 6$。设$r$为线段外的一点。电流$2 [\![p, q]\!] + [\![p, r]\!] + [\![r, q]\!]$有相同的边界，其质量是$4 + |p - r| + |r - q| > 6$。没有具有此边界的电流$R$的质量小于$6$。设$e = \frac{q - p}{2}$和$f(x) = x \cdot e$，若$R$具有紧支撑，则将其在远处截断。则$R(df) = \partial R(f) = 3 (f(q) - f(p)) = 6$和$|df| = 1$。
:::

::: solution exr:curr-boundary-twice
对于$m \ge 2$和$\omega \in \mathcal{D}^{m-2}(U)$，我们有$\partial \partial T(\omega) = \partial T(d\omega) = T(dd\omega) = 0$。对于$m \le 1$，电流$\partial \partial T$按定义是$0$。设$V = U \setminus \operatorname{supp} T$，并设$\omega \in \mathcal{D}^{m-1}(U)$的支撑在$V$中。则$d\omega$的支撑也在$V$中，所以$\partial T(\omega) = T(d\omega) = 0$。因此$V$位于$\partial T$在其上为零的最大开集中，且$\operatorname{supp} \partial T \subset \operatorname{supp} T$。
:::

::: solution exr:curr-half-discs
$D^+$的边界是上半圆，逆时针方向，以及从$(-1, 0)$到$(1, 0)$的直径。$D^-$的边界是下半圆和从$(1, 0)$到$(-1, 0)$的直径。因此$\mathbf{M}(T^+) = \mathbf{M}(T^-) = \pi + 2$。在和中，两条直径相互抵消：$T^+ + T^- = [\![S]\!]$，质量为$2\pi$。在差中，直径的重数为$2$，且两个半圆不重叠。因此$\mathbf{M}(T^+ - T^-) = \pi + \pi + 2 \cdot 2 = 2\pi + 4$。
:::

::: solution exr:curr-comass-one-form
当$m = 1$时，余质量（comass）就是欧几里得范数，因此$\lVert \omega(x, y) \rVert = \sqrt{x^2 + y^2}$。在$D$上，它至多为$1$。设$\gamma \colon [0, \ell] \to D$是一条闭曲线，满足$|\gamma'| = 1$。则$\big| \int \omega \big| \le \int_0^\ell \lVert \omega(\gamma) \rVert \, |\gamma'| \, ds \le \ell$。

等号成立需要几乎处处的$s$满足$\lVert \omega(\gamma(s)) \rVert = 1$，因此曲线位于$S$上，且对几乎处处的$s$，$\gamma'$是$(-y, x)$的单位向量，或对几乎处处的$s$是其负向量。因此$\gamma$以速度$1$沿一个方向绕$S$一周。只走一次且取等号的曲线是带有两种定向之一的$S$，并且$\int \omega = \pm 2\pi$。
:::

::: solution exr:curr-comass-four
把$v = (v', v'')$和$w = (w', w'')$写成部分在$\mathbb{R}^2$中的形式。则$\varphi(v, w) = \lambda \det(v', w') + \mu \det(v'', w'')$，且在平面内$|\det(a, b)| \le |a| |b|$。对于正交归一的$v, w$
$$ \varphi(v, w) \le \lambda |v'| |w'| + \mu |v''| |w''| \le \lambda \big( |v'| |w'| + |v''| |w''| \big) \le \lambda |v| |w| = \lambda . $$
$e_1, e_2$所张成的平面给出值$\lambda$，因此这就是余质量（comass）。

设等号成立。在最后一步，柯西-施瓦茨不等式取等需要$|v'| = |w'|$和$|v''| = |w''|$，因为两对都是$\mathbb{R}^2$的单位向量。对于$\lambda > \mu$，第二步需要$|v''| |w''| = 0$，所以$v'' = w'' = 0$。该平面就是$e_1, e_2$所张成的平面，带有此定向。对于$\lambda = \mu$，第一步需要$\det(v', w') = |v'| |w'|$和$\det(v'', w'') = |v''| |w''|$。因此$w'$是$v'$逆时针旋转直角所得，而$w''$是$v''$以同样方式旋转所得。这意味着$w = Jv$，其中$J$如@ex:curr-two-planes所述。另一方面，$w = Jv$对每个单位向量$v$给出值$\lambda$。这些平面是复直线。
:::

::: solution exr:curr-infinite-mass
1. $T$是线性的，而$g_j \to g$连同所有导数推出$g_j'(0) \to g'(0)$。设$\psi \in C_c^\infty(\mathbb{R})$，满足$|\psi| \le 1$和$\psi'(0) = c > 0$。函数$g_j(x) = \psi(jx)$满足$|g_j| \le 1$和$T(g_j \, dx) = jc \to \infty$。因此$\mathbf{M}(T) = \infty$。对于函数$f$，有$\partial T(f) = T(f' \, dx) = f''(0)$。
2. 设$T_j(g \, dx) = j \big( g(\tfrac1j) - g(0) \big)$。则$T_j(g \, dx) \to g'(0)$且$\mathbf{M}(T_j) = 2j$。由@eq:curr-lsc，对每个这样的序列有$\liminf_j \mathbf{M}(T_j) = \infty$。因此$\mathbf{M}(T_j) \to \infty$。
:::

::: solution exr:curr-semicontinuity
1. 由@prop:curr-finite-mass，对开集$V$有$\lVert T \rVert(V) = \mathbf{M}_V(T)$，而该结论就是@eq:curr-lsc。对于@fig:curr-opening中的圆$T_j$，极限是$0$，且对每个$j$有$\mathbf{M}(T_j) = 2\pi$。
2. 若$\mathbf{M}(T) = 0$，则结论显然成立。设$K \subset U$是紧集。由第一部分的$U \setminus K$，
$$ \limsup_j \lVert T_j \rVert(K) = \limsup_j \big( \mathbf{M}(T_j) - \lVert T_j \rVert(U \setminus K) \big) \le \mathbf{M}(T) - \lVert T \rVert(U \setminus K) = \lVert T \rVert(K) . $$
设$f \in C_c(U)$，其中$f \ge 0$，最大值为$M > 0$。由@prop:fub-layer-cake得$\int f \, d\lVert T_j \rVert = \int_0^M \lVert T_j \rVert(\{f > t\}) \, dt$。集合$\{f > t\}$是开集。因此第一部分和@thm:mct-fatou给出$\int f \, d\lVert T \rVert \le \liminf_j \int f \, d\lVert T_j \rVert$。

集合$\{f > t\}$和$\{f \ge t\}$相差$\{f = t\}$，而它对至多可数个$t$具有正测度。因此$\int f \, d\lVert T_j \rVert = \int_0^M \lVert T_j \rVert(\{f \ge t\}) \, dt$，且集合$\{f \ge t\}$对$t > 0$是紧的。对大的$j$，被积函数$a_j(t)$至多为$C = \mathbf{M}(T) + 1$。因此由@thm:mct-fatou得到$C - a_j$的$\limsup_j \int f \, d\lVert T_j \rVert \le \int f \, d\lVert T \rVert$。$C_c(U)$中的每个函数都是$C_c(U)$中两个$f \ge 0$函数之差。
:::

::: solution exr:curr-constant-map
1. 对于$m \ge 1$，每个拉回$f^*\omega$都是$0$，因此$f_\# T = 0$。对于$m = 0$和函数$\omega$，$f^*\omega$是常数$\omega(c)$。因此$f_\# T(\omega) = T(\omega(c)) = \omega(c) \, T(1)$，且$f_\# T = T(1) \, [\![c]\!]$。
2. $f^*\omega(x)(v_1, \dots, v_m) = \omega(f(x))(Df(x) v_1, \dots, Df(x) v_m)$。这$m$个向量$Df(x) v_i$线性相关，因此值为$0$。所以$f^*\omega = 0$以及$f_\# T = 0$。
3. 由@prop:curr-lipschitz-image可知，$f_\# T$是支撑在紧集$K = f(\operatorname{supp} T)$上的正常电流。由于$\mathcal{H}^m(K) = 0$，@thm:curr-absolute给出$\lVert f_\# T \rVert(K) = 0$。该测度在支撑外无质量。因此$f_\# T = 0$。
:::

::: solution exr:curr-cone-circle
*顶点$0$。* 映射$(t, \theta) \mapsto t(\cos\theta, \sin\theta, 0)$是用极坐标给出的圆盘参数化，带有圆盘的定向。因此，作为平面$x_3 = 0$中的电流，$C_0(T) = [\![D]\!]$，其质量是$\pi$。界是$\frac{1}{2} \cdot 2\pi = \pi$，取等号。

*顶点$(0, 0, h)$。* 该电流是以圆为边界的锥面。从$a$到圆上各点的线段长度为$\sqrt{1 + h^2}$，且垂直于圆的切线。因此，由$t$和$\theta$给出的参数化的面积因子是$t \sqrt{1 + h^2}$，面积是$\pi \sqrt{1 + h^2}$。界是$\frac{\sqrt{1 + h^2}}{2} \cdot 2\pi$，取等号。

*顶点$(\frac12, 0, 0)$。* 所有线段都在平面内，因此$C_a(T)$是平面内具有紧支撑的电流，其边界是$T$。电流$C_a(T) - [\![D]\!]$的边界是$0$。由@cor:curr-constancy，它是$[\![\mathbb{R}^2]\!]$的倍数，由紧支撑知它是$0$。因此$C_a(T) = [\![D]\!]$，质量是$\pi$。用$R = \frac32$得到的界是$\frac{3\pi}{2}$，更大。
:::

::: solution exr:curr-circle-constancy
1. 由@prop:curr-finite-mass，$T(g\eta) = \int g \, \langle \eta, \vec{T} \rangle \, d\lVert T \rVert$。该测度位于$S$上，其中$g = 0$。因此$T(g \eta) = 0$。对于函数$\varphi$，$0 = \partial T(g \varphi) = T(\varphi \, dg) + T(g \, d\varphi) = T(\varphi \, dg)$。这里用到$T(\omega)$对所有光滑形式都有定义，因为$S$是紧的。
2. 由第1部分可知，对所有 $\varphi$，有 $\int \varphi \, \langle dg, \vec{T} \rangle \, d\lVert T \rVert = 0$，因此 $\langle dg, \vec{T} \rangle = 0$ 几乎处处成立。由于在 $S$ 上 $dg = 2x \, dx + 2y \, dy \ne 0$，单位向量 $\vec{T}$ 几乎处处等于 $\pm t$ 乘以 $t = (-y, x)$。因此，关于有符号测度 $\sigma = \langle \vec{T}, t \rangle \, \lVert T \rVert$，有 $T(\omega) = \int_S \langle \omega, t \rangle \, d\sigma$，其中因子几乎处处为 $1$ 或 $-1$。

设 $b(\theta)$ 是圆上的光滑函数，$f$ 是 $\mathbb{R}^2$ 上的光滑函数，且在 $S$ 附近有 $f = b(\theta)$。则在 $S$ 上有 $\langle df, t \rangle = b'(\theta)$，且 $0 = \partial T(f) = \int_S b' \, d\sigma$。设 $a$ 是圆上的光滑函数，其平均值为 $\bar{a}$。则存在光滑的周期函数 $b$，使得 $a - \bar{a} = b'$ 成立。所以
$$ \int_S a \, d\sigma = \bar{a} \, \sigma(S) = c \int_0^{2\pi} a \, d\theta \qquad \text{with } c = \frac{\sigma(S)}{2\pi} . $$
所以 $\sigma = c \, \mathcal{H}^1 \llcorner S$，且 $T = c \, [\![S]\!]$。

3. 流 $\partial R$ 的支撑在 $S$ 中，且 $\partial \partial R = 0$。设 $\eta = -y \, dx + x \, dy$。由第1部分可知，$[\![S]\!]$ 的某个倍数在 $g \eta$ 上等于 $0$。但 $d(g\eta) = dg \wedge \eta + g \, d\eta$，而在 $S$ 上，这等于 $(2x \, dx + 2y \, dy) \wedge (-y \, dx + x \, dy) = 2(x^2 + y^2) \, dx \wedge dy = 2 \, dx \wedge dy$。因此 $\partial R(g \eta) = 2 \cdot 2\pi \ne 0$，且 $\partial R$ 不是 $[\![S]\!]$ 的倍数。它的质量是无限的。
:::

::: solution exr:curr-two-points
设 $T = [\![q]\!] - [\![p]\!]$。取 $B = [\![p, q]\!]$ 和 $A = 0$，得到 $\mathbf{F}(T) \le d$。取 $B = 0$，得到 $\mathbf{F}(T) \le \mathbf{M}(T) = 2$。

对于下界，设 $a = \min(1, \frac d2)$ 和 $f(x) = \max(a - |x - q|, 0) - \max(a - |x - p|, 0)$。这两部分分别位于以 $q$ 和 $p$ 为中心的球上，且这两个球的内部不相交。我们有 $|f| \le a \le 1$。每部分的利普希茨常数都是 $1$。因此，若 $f(x)$ 和 $f(y)$ 不同号，则 $|f(x) - f(y)| \le |x - y|$。若 $f(x) > 0 > f(y)$，则 $f(x) - f(y) = 2a - |x - q| - |y - p| \le d - |x - q| - |y - p| \le |x - y|$。设 $f_\varepsilon$ 为它的磨光函数。它们光滑、具有紧支集，且 $|f_\varepsilon| \le 1$、$|df_\varepsilon| \le 1$。由 @eq:curr-flat-bound 得 $\mathbf{F}(T) \ge T(f_\varepsilon) \to f(q) - f(p) = 2a = \min(2, d)$。
:::

::: solution exr:curr-segment-slices
在线段 $f(x_1, 1) = \sqrt{x_1^2 + 1}$ 上，函数值介于 $1$ 与 $\sqrt5$ 之间。当 $r < 1$ 以及 $r > \sqrt5$ 时，截面为 $0$。当 $1 < r < \sqrt5$ 时，设 $s = \sqrt{r^2 - 1}$。则 $T \llcorner \{f \le r\} = [\![(-s, 1), (s, 1)]\!]$，且 $T$ 的两端不属于 $\{f \le r\}$。所以
$$ \langle T, f, r \rangle = [\![(s, 1)]\!] - [\![(-s, 1)]\!] , \qquad \int \mathbf{M}(\langle T, f, r \rangle) \, dr = 2 (\sqrt5 - 1) \approx 2.47 . $$
这里 $L = 1$，且 $\mathbf{M}(T) = 4$，所以由 @thm:curr-slicing 得到界 $4$。沿线段方向的梯度为 $|\nabla^E f| = \frac{|x_1|}{\sqrt{x_1^2 + 1}}$，由 @prop:curr-integral-slices 得
$$ \int_{-2}^2 \frac{|x_1|}{\sqrt{x_1^2 + 1}} \, dx_1 = 2 \Big[ \sqrt{x_1^2 + 1} \Big]_0^2 = 2 (\sqrt5 - 1) . $$
方向也一致：在 $(s, 1)$ 处，函数沿 $T$ 的正方向增大，给出符号 $+$；在 $(-s, 1)$ 处，函数沿同一方向减小。
:::

::: solution exr:curr-not-rectifiable
由 @prop:curr-finite-mass 可知，$\lVert T \rVert$ 是 $|X|$ 倍的勒贝格测度，所以 $\mathbf{M}(T) = \int |X| \, dx$。对于函数 $f$，有 $\partial T(f) = \int \langle df, X \rangle \, dx = - \int f \operatorname{div} X \, dx$。所以 $\partial T$ 是关于 $-\operatorname{div} X$ 的积分，且 $\mathbf{M}(\partial T) = \int |\operatorname{div} X| \, dx < \infty$。因此 $T$ 是正规的。

若 $T$ 是可求长的，则 $\lVert T \rVert$ 分布在集合 $E$ 上，且满足 $\mathcal{H}^1(E) < \infty$。这样的集合的勒贝格测度为 $0$。所以 $\mathbf{M}(T) = \int_E |X| \, dx = 0$，且 $X = 0$。

设$\varphi \in C_c^\infty(\mathbb{R}^2)$是关于$|x|$的函数，具有$\varphi \ne 0$和$X(x, y) = \varphi \cdot (-y, x)$。$\varphi$在方向$(-y, x)$上的导数为$0$，$\operatorname{div} (-y, x)$也是如此。因此$\operatorname{div} X = 0$和$\partial T = 0$。这个电流是围绕$0$的若干圆周的倍数的积分。
:::

::: solution exr:curr-grid-loops
1. 填满正方形需要代价 $s^2$，而 $B = 0$ 需要代价 $4s$。对于下界，将正方形的中心置于原点。设 $c = \min(\frac12, \frac2s)$，并设 $\kappa(t)$ 是 $[-1, 1]$ 中最接近 $ct$ 的数。在高度 $y$ 处、方向为 $e_1$ 的边得到 $w_e = -\kappa(y)$，在位置 $x$ 处、方向为 $e_2$ 的边得到 $w_e = \kappa(x)$。所以 $|w_e| \le 1$。在以 $(x, y)$ 和 $(x + 1, y + 1)$ 为角点的正方形周围，总和为
$$ -\kappa(y) + \kappa(x + 1) + \kappa(y + 1) - \kappa(x) , $$
它位于 $0$ 与 $2c \le 1$ 之间。所以 $w$ 是允许的。在 $T$ 的每条边上，沿 $T$ 的值为 $\kappa(\frac s2) = \min(\frac{cs}{2}, 1) = \min(\frac s4, 1)$。所以 $\sum_e T_e w_e = 4s \cdot \min(\frac s4, 1) = \min(s^2, 4s)$。

2. 程序给出 $28$。极小链在孔的四个方格上为 $B = -1$，其余处为 $0$。所以保留外环，其长度为 $24$，孔的填充代价为 $4$。填满环的代价为 $36 - 4 = 32$，全部保留的代价为 $24 + 8 = 32$。
:::

::: solution exr:curr-zigzag
每颗牙是一个底边为 $\frac1k$、高为 $\frac{1}{2k}$ 的三角形。图形的长度为 $\sqrt2$。设 $T = [\![(0, 0), (1, 0)]\!]$，并设 $B_k$ 为图形与线段之间的区域，其定向满足 $\partial [\![B_k]\!] = T - T_k$。面积为 $k \cdot \frac12 \cdot \frac1k \cdot \frac{1}{2k} = \frac{1}{4k}$。所以 $\mathbf{F}(T_k - T) \le \frac{1}{4k}$，且 $T_k \to T$。

设 $f \in C_c(\mathbb{R}^2)$，并设 $\zeta_k$ 是以 $\gamma_k$ 为图形的函数。则 $\int f \, d\lVert T_k \rVert = \int_0^1 f(x, \zeta_k(x)) \sqrt2 \, dx \to \sqrt2 \int_0^1 f(x, 0) \, dx$。所以 $\lVert T_k \rVert$ 弱* 收敛于 $\sqrt2 \, \lVert T \rVert$。流 $T$ 的质量为 $1$。所以这些测度的弱* 极限大于 $\lVert T \rVert$。方向 $\frac{1}{\sqrt2}(1, \pm 1)$ 的竖直部分在极限中相互抵消。
:::

::: solution exr:curr-product-mass
*范数。* 设 $\omega \in \Lambda^{m+1}(\mathbb{R} \times \mathbb{R}^n)$ 满足 $\lVert \omega \rVert \le 1$，并设 $\beta \in \Lambda^m \mathbb{R}^n$ 为余向量 $\langle \beta, \zeta \rangle = \langle \omega, \partial_t \wedge \zeta \rangle$。对于 $\mathbb{R}^n$ 的一个简单单位 $m$-向量 $\zeta$，$\partial_t \wedge \zeta$ 是一个简单单位 $(m+1)$-向量。所以 $\lVert \beta \rVert \le 1$ 和 $\langle \omega, \partial_t \wedge \xi \rangle = \langle \beta, \xi \rangle \le \lVert \xi \rVert$。这给出 $\lVert \partial_t \wedge \xi \rVert \le \lVert \xi \rVert$。对于另一个不等式，设 $\varphi \in \Lambda^m \mathbb{R}^n$ 满足 $\lVert \varphi \rVert \le 1$ 和 $\langle \varphi, \xi \rangle = \lVert \xi \rVert$。由 @prop:curr-comass-rules 的第5部分，$\varphi$ 拉回到 $\mathbb{R} \times \mathbb{R}^n$ 后的余质量至多为 $1$。由第4部分，$\lVert dt \wedge \varphi \rVert \le 1$。又 $\langle dt \wedge \varphi, \partial_t \wedge \xi \rangle = \langle \varphi, \xi \rangle$，因为 $\xi$ 中的向量在方向 $\partial_t$ 上没有分量。所以 $\lVert \partial_t \wedge \xi \rVert \ge \lVert \xi \rVert$。

*流。* 设 $\omega = \alpha_t + dt \wedge \beta_t$ 如 @eq:curr-product 中所示。则对 $\xi \in \Lambda_m \mathbb{R}^n$，有 $\langle \omega, \partial_t \wedge \xi \rangle = \langle \beta_t, \xi \rangle$，且
$$ ([\![0, 1]\!] \times T)(\omega) = \int_0^1 \int \langle \beta_t, \vec{T} \rangle \, d\lVert T \rVert \, dt = \int \langle \omega, \partial_t \wedge \vec{T} \rangle \, d \big( \mathcal{L}^1 \llcorner [0, 1] \times \lVert T \rVert \big) . $$
这里 $\mathcal{L}^1$ 是 $\mathbb{R}$ 上的勒贝格测度。场 $\partial_t \wedge \vec{T}$ 几乎处处具有质量范数 $1$。由 @prop:curr-finite-mass 中的唯一性可知，乘积测度就是质量测度。其总质量为 $\mathbf{M}(T)$。
:::

::: solution exr:curr-lean
Mathlib 的外导数是 `extDeriv`。引理 `extDeriv_extDeriv` 说明，当它对一个 $C^2$ 类形式作用两次时结果为 $0$，而 `extDeriv_add` 是它在一点处的加法法则。其余部分是：线性映射将 $0$ 映为 $0$，并将和映为和。

```lean
import Mathlib.Analysis.Calculus.DifferentialForm.Basic

variable {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] {k : ℕ}

/-- The boundary of a function `T` of `(k+1)`-forms, a function of `k`-forms. -/
noncomputable def boundary (T : (E → E [⋀^Fin (k + 1)]→L[ℝ] ℝ) → ℝ)
    (ω : E → E [⋀^Fin k]→L[ℝ] ℝ) : ℝ :=
  T (extDeriv ω)

/-- The boundary of the boundary of a linear functional is `0` on forms of class `C^2`. -/
theorem boundary_boundary (T : (E → E [⋀^Fin (k + 1 + 1)]→L[ℝ] ℝ) →ₗ[ℝ] ℝ)
    {ω : E → E [⋀^Fin k]→L[ℝ] ℝ} (hω : ContDiff ℝ 2 ω) :
    boundary (boundary T) ω = 0 := by
  have h : extDeriv (extDeriv ω) = 0 :=
    extDeriv_extDeriv hω (by simp)
  simp only [boundary]
  rw [h, map_zero]

/-- The boundary of a linear functional is additive on differentiable forms. -/
theorem boundary_add (T : (E → E [⋀^Fin (k + 1)]→L[ℝ] ℝ) →ₗ[ℝ] ℝ)
    {ω η : E → E [⋀^Fin k]→L[ℝ] ℝ}
    (hω : Differentiable ℝ ω) (hη : Differentiable ℝ η) :
    boundary T (ω + η) = boundary T ω + boundary T η := by
  have h : extDeriv (ω + η) = extDeriv ω + extDeriv η := by
    funext x
    exact extDeriv_add (hω x) (hη x)
  simp only [boundary]
  rw [h, map_add]
```
:::

::: solution exr:curr-flat-duality
设 $\sigma$ 为上确界。由 @eq:curr-flat-bound 得 $\sigma \le \mathbf{F}(T)$。我们证明 $\mathbf{F}(T) \le \sigma$。

*延拓。* 设 $X$ 是 $\mathbb{R}^n$ 上在无穷远处消失的连续 $m$-形式与连续 $(m+1)$-形式的配对 $(\alpha, \beta)$ 构成的空间，赋予范数 $\max(\sup \lVert \alpha \rVert, \sup \lVert \beta \rVert)$。在满足 $\omega \in \mathcal{D}^m(\mathbb{R}^n)$ 的配对 $(\omega, d\omega)$ 构成的子空间上，泛函 $\ell(\omega, d\omega) = T(\omega)$ 是线性的，且绝对值不超过 $|\ell| \le \sigma$ 乘以范数。由 @thm:hahn-norming 可将其延拓到 $X$ 上，并保持相同的上界。设 $A(\alpha) = \ell(\alpha, 0)$ 和 $B(\beta) = \ell(0, \beta)$。在具有紧支集的光滑形式上，它们是质量有限的流，且
$$ T(\omega) = A(\omega) + B(d\omega) = (A + \partial B)(\omega) . $$
给定 $\varepsilon > 0$，取 $\alpha$ 和 $\beta$，使得 $\sup \lVert \alpha \rVert \le 1$、$\sup \lVert \beta \rVert \le 1$、$A(\alpha) \ge \mathbf{M}(A) - \varepsilon$ 和 $B(\beta) \ge \mathbf{M}(B) - \varepsilon$。配对 $(\alpha, \beta)$ 的范数至多为 $1$，所以 $\mathbf{M}(A) + \mathbf{M}(B) - 2\varepsilon \le \ell(\alpha, \beta) \le \sigma$。因此 $\mathbf{M}(A) + \mathbf{M}(B) \le \sigma$。

*紧支集。* 设 $R > 0$，并设 $\chi \in C_c^\infty(\mathbb{R}^n)$ 满足 $0 \le \chi \le 1$、$|d\chi| \le \frac1R$，且在 $\operatorname{supp} T$ 附近 $\chi = 1$。这样的 $\chi$ 存在：让它在大球之外的距离 $2R$ 上从 $1$ 下降到 $0$。则
$$ T(\omega) = T(\chi \omega) = A(\chi \omega) + B(d\chi \wedge \omega) + B(\chi \, d\omega) . $$
所以 $T = A' + \partial B'$，其中 $A' = A \llcorner \chi + B \llcorner d\chi$，$B' = B \llcorner \chi$。二者都具有紧支集。由 @prop:curr-comass-rules 的第4部分，$\mathbf{M}(A') + \mathbf{M}(B') \le \mathbf{M}(A) + \frac1R \mathbf{M}(B) + \mathbf{M}(B) \le (1 + \frac1R) \sigma$。因此对每个 $R$ 有 $\mathbf{F}(T) \le (1 + \frac1R) \sigma$，且 $\mathbf{F}(T) \le \sigma$。
:::

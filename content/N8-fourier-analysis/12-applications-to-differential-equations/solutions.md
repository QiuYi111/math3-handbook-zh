---
title: 答案与解法
---

## 自我检测

::: answer chk:fpde-examples
1. 因子是$e^{t (2\pi i \xi)^3} = e^{-8\pi^3 i \xi^3 t}$，其绝对值为$1$。
2. 薛定谔方程的因子对所有$\xi$绝对值都是$1$。热方程和半平面的因子都趋于$0$。余弦则两者都不是。
3. $\hat u_t = -(1 + 4\pi^2 |\xi|^2) \hat u$，所以 $\hat u = e^{-t} e^{-4\pi^2 t|\xi|^2} \hat f$ 和 $u(\cdot, t) = e^{-t} K_t * f$。
:::

::: answer chk:fpde-heat
1. 由@prop:fpde-heat-good-kernel得$K_t * K_1 = K_{t + 1}$。
2. $u_t = 2 = u_{xx}$，且$u(x, 0) = x^2$。增长关于$x$是多项式的，对$0 \le t \le T$一致，因此由@prop:fpde-heat-uniqueness得到$u(\cdot, t) = K_t * f$。
3. 在$\mathcal{S}'(\mathbb{R}^n)$中$K_t = K_t * \delta \to \delta$。这不是$L^1$中的收敛。若极限$h$在$L^1$中，则它几乎处处是$0$，因为对$x \ne 0$有$K_t(x) \to 0$，但$\lVert K_t \rVert_1 = 1$。
:::

::: answer chk:fpde-wave
1. $u(0, t) = \frac12 \int_{-t}^t g$，即当$t \le 1$时为$t$，当$t \ge 1$时为$1$。
2. 在 $\xi = 0$ 附近它接近 $2\pi t|\xi|$，而后者在 $0$ 处没有导数。缓增函数具有各阶导数。
3. $\lVert \hat u(t) \rVert_2 = \lVert C_t \hat f \rVert_2 \le \lVert \hat f \rVert_2$. 对于 $t \ne 0$ 我们有 $|C_t| < 1$ 几乎处处成立，因此相等仅在 $f = 0$ 时成立。
:::

::: answer chk:fpde-half-plane
1. $u(x, y) = e^{-y} \cos x$. 它是调和的、有界的，并且取正确的值，且这样的函数只有一个。
2. 设$u$经$u(x, -y) = -u(x, y)$扩展。该扩展在$\mathbb{R}^2$和$|u| \le |y|$上是调和的。因此它是次数不超过$1$的多项式（@exr:tdis-liouville），且在$y = 0$处为零。故有$u = cy$，其中$0 \le c \le 1$。
3. 它们相等，因为变换$e^{-2\pi y|\xi|} \mathcal{F} f$和$-i \operatorname{sgn}(\xi) e^{-2\pi y|\xi|} \mathcal{F} f$几乎处处具有相同的绝对值。
:::

::: answer chk:fpde-multipliers
1. 平移 $u \mapsto u(\cdot + h)$。
2. 因子$1 - 4\pi^2|\xi|^2$在球面$|\xi| = \frac{1}{2\pi}$上为零。例如$u(x) = \cos x_1$。
3. $\hat \delta = 1$ 和 $\int (1 + |\xi|^2)^s \, d\xi < \infty$ 在 $\mathbb{R}^3$ 上恰好适用于 $s < -\frac32$。因此，$\delta \in H^s$ 适用于这些 $s$，且 $u - \Delta u = \delta$ 的解 $\frac{e^{-|x|}}{4\pi|x|}$ 位于 $H^s$ 中，针对 $s < \frac12$。
:::

::: answer chk:fpde-schrodinger
1. $u(x, t) = e^{2\pi i k x - 4\pi^2 i k^2 t} = e^{2\pi i k (x - 2\pi k t)}$。速度是$2\pi k$，是波包速度$4\pi k$的一半。
2. 同一个方程。对于$v(x, t) = \overline{u(x, -t)}$我们有$i v_t(x, t) = -i \, \overline{u_t(x, -t)} = \overline{(i u_t)(x, -t)} = -\overline{\Delta u(x, -t)} = -\Delta v(x, t)$。
3. 不，因为对所有的$t$，都有$\lVert u(t) \rVert_2 = \lVert f \rVert_2 > 0$。
:::

::: answer chk:fpde-link-n4
1. 项为$(a_k \cos k\pi t + b_k \sin k\pi t) \sin k\pi x$，每一项在$t$中的周期为$2$。
2. $e^{-4\pi^2 t \xi^2}$，对$k = 1, 2, \dots$在$\xi = \frac k2$处读出。
:::

## 解

::: solution exr:fpde-gaussian
$e^{-\pi x^2}$的变换是$e^{-\pi \xi^2}$，因此$\hat u(\xi, t) = e^{-\pi(1 + 4\pi t) \xi^2}$和
$$ u(x, t) = \frac{1}{\sqrt{1 + 4\pi t}} \, e^{-\pi x^2/(1 + 4\pi t)} . $$
高度是$(1 + 4\pi t)^{-1/2}$，面积是$\hat u(0, t) = 1$。
:::

::: solution exr:fpde-standing
$u(x, t) = \frac12 \big( \sin(x + t) + \sin(x - t) \big) = \sin x \cos t$。满足$k \in \mathbb{Z}$的点$x = k\pi$始终不动。两个方向相反的波叠加成驻波。
:::

::: solution exr:fpde-hyperbolic
乘子是$(2\pi i \xi_1)^2 - (2\pi i \xi_2)^2 = -4\pi^2 (\xi_1^2 - \xi_2^2)$。它在两条直线$\xi_1 = \pm \xi_2$上为零。因此不能直接相除，该算子不是椭圆型的。
:::

::: solution exr:fpde-moments
函数$x_j K_t$关于$x_j$是奇函数且可积，因此其积分为$0$。由@eq:ftr-gauss-kernel可得$\hat K_t(\xi) = e^{-4\pi^2 t|\xi|^2}$，再由$\int (-2\pi i x_j)^2 K_t(x) \, dx = \partial_j^2 \hat K_t(0) = -8\pi^2 t$可知，$\int x_j^2 K_t = 2t$，且对$j$求和为$2nt$。距离的均方根是$\sqrt{2nt}$，它按$\sqrt t$的量级增长。
:::

::: solution exr:fpde-one-wave
达朗贝尔公式给出 $\frac12 \big( f(x + t) + f(x - t) \big) + \frac12 \big( f(x + t) - f(x - t) \big) = f(x + t)$。这里 $u_t = u_x = f'(x + t)$。所以 $\frac12 \int |u_t|^2 = \frac12 \int |u_x|^2$，两部分相等且为常数。
:::

::: solution exr:fpde-plane-box
1. 我们有 $u(x, y) = \frac1\pi \int_{-1}^{1} \frac{y \, ds}{(x - s)^2 + y^2} = \frac1\pi \Big( \arctan \frac{x + 1}{y} - \arctan \frac{x - 1}{y} \Big)$。所以 $u(0, 1) = \frac2\pi \arctan 1 = \frac12$。
2. $u(1, y) = \frac1\pi \arctan \frac2y \to \frac12$，这是跳跃两侧的平均值。
:::

::: solution exr:fpde-double-pole
$e^{-|x|}$的变换是$\frac{2}{1 + 4\pi^2 \xi^2}$，所以$\hat u = \frac12 \big( \frac{2}{1 + 4\pi^2 \xi^2} \big)^2$。因此$u$是$e^{-|x|}$与自身卷积的一半。当$x \ge 0$时，$e^{-|x - y| - |y|}$在$y < 0$、在$0 \le y \le x$、在$y > x$上的积分分别为$\frac12 e^{-x}$、$x e^{-x}$和$\frac12 e^{-x}$。所以
$$ u(x) = \frac12 (1 + |x|) \, e^{-|x|} . $$
由@thm:fpde-elliptic可知，$\mathcal{S}'(\mathbb{R})$中的唯一解是$x > 0$上的$u' = -\frac12 x e^{-x}$和$u'' = \frac12 (x - 1) e^{-x}$，且$u'' = u - e^{-|x|}$是连续的。但$u'''$在$0$处跳跃，因此$u$是二阶连续可微的，但不是三阶连续可微的。
:::

::: solution exr:fpde-multiplier-norm
普朗歇尔定理给出$\lVert T_m f \rVert_2 = \lVert m \mathcal{F} f \rVert_2 \le \lVert m \rVert_\infty \lVert f \rVert_2$。设$0 \le c < \lVert m \rVert_\infty$。集合$|m| > c$的测度为正，因此包含一个集合$A$，满足$0 < |A| < \infty$。取$f = \mathcal{F}^{-1} \mathbf{1}_A$，得到$\lVert T_m f \rVert_2 \ge c \lVert f \rVert_2$。所以范数是$\lVert m \rVert_\infty$。

若$|m| = 1$几乎处处成立，则$T_m$保持范数，且逆为$T_{\bar m}$，因此是酉算子。反之，设$T_m$为酉算子。则对所有$f$，都有$\int (|m|^2 - 1) |\mathcal{F} f|^2 = 0$。令对所有有限测度的$A$都有$\mathcal{F} f = \mathbf{1}_A$，可得$|m| = 1$几乎处处成立。
:::

::: solution exr:fpde-backward
$u_k(x, t) = e^{-k} e^{-4\pi^2 k^2 t} \cos(2\pi k x)$满足方程，且在$t = 0$处取值为$f_k$。它是唯一的有界解。由@prop:fpde-heat-uniqueness可知，从时间$-1$起，这样的$u$满足$f_k = K_1 * u(\cdot, -1)$。因此$\hat f_k = e^{-4\pi^2 \xi^2} \hat u(\cdot, -1)$决定了$u(\cdot, -1)$，并由此决定之后的所有值。

$f_k$的$j$阶导数至多为$(2\pi k)^j e^{-k} \to 0$。当$t < 0$时，有$\sup_x |u_k(x, t)| = e^{4\pi^2 k^2 |t| - k} \to \infty$。因此，时间反向求解时，解不连续依赖于初始数据。
:::

::: solution exr:fpde-large-time
我们有$(K_t * f - M K_t)(x) = \int \big( K_t(x - y) - K_t(x) \big) f(y) \, dy$。托内利定理和尺度变换$x = \sqrt t \, z$给出
$$ \lVert K_t * f - M K_t \rVert_1 \le \int |f(y)| \, \big\lVert K_1( \cdot - y/\sqrt t) - K_1 \big\rVert_1 \, dy . $$
当$t \to \infty$时，对每个$y$，内部的范数趋于$0$（由@prop:lsp-translation），且至多为$2$。由控制收敛定理得证。若两个初始数据的积分相同，则它们解的差在$L^1$中趋于$0$：只记住总量$M$。
:::

::: solution exr:fpde-plane-growth
我们可以取$u$为实值函数，且$a \ge 0$。由@thm:harm-schwarz-reflection，函数$u$延拓为$\mathbb{R}^2$上的调和函数，并满足$u(x, -y) = -u(x, y)$。它满足$|u(x, y)| \le C (1 + |x| + |y|)^a$，所以$\Delta u = 0$是缓增广义函数。由@exr:tdis-liouville可知它是多项式。在每条直线上增长率低于幂$1$的多项式必为常数。该常数是$u(0, 0) = 0$。函数$u = y$表明$a = 1$是不允许的。
:::

::: solution exr:fpde-poisson-regularity
设$f = -\Delta u$，则$4\pi^2|\xi|^2 \hat u = \hat f$。当$|\xi| \ge 1$时，有$1 + |\xi|^2 \le 2|\xi|^2$，所以
$$ (1 + |\xi|^2)^{s + 2} |\hat u|^2 \le 4 |\xi|^4 (1 + |\xi|^2)^s |\hat u|^2 = \frac{4}{(2\pi)^4} (1 + |\xi|^2)^s |\hat f|^2 , $$
它是可积的。当$|\xi| \le 1$时，权重$(1 + |\xi|^2)^{s + 2}$有界，且$|\hat u|^2$可积。因此$u \in H^{s + 2}(\mathbb{R}^n)$。

对于$u = 1$，有$\Delta u = 0$，它属于每个$H^s$，但$\hat u = \delta$不是函数。因此$u$不属于任何$H^s$。
:::

::: solution exr:fpde-decay
1. 对于$p = \infty$这是@prop:fpde-dispersion，对于$p = 2$它是@thm:fpde-schrodinger。对于$2 < p < \infty$，
$$ \lVert u(t) \rVert_p^p = \int |u|^{p - 2} |u|^2 \, dx \le \lVert u(t) \rVert_\infty^{p - 2} \, \lVert u(t) \rVert_2^2 \le \big( (4\pi|t|)^{-n/2} \lVert f \rVert_1 \big)^{p - 2} \, \lVert f \rVert_2^2 . $$
开$p$次方即得结论，因为$\frac n2 \cdot \frac{p - 2}{p} = n \big( \frac12 - \frac1p \big)$。
2. 设$\varepsilon > 0$，并选取$h \in \mathcal{S}(\mathbb{R}^n)$满足$\lVert f - h \rVert_2 \le \varepsilon$。设$v$为数据$h$对应的解。函数$|v(\cdot, t)|^2$在半径为$R$的球上的积分不超过其体积乘以$(4\pi|t|)^{-n} \lVert h \rVert_1^2$，且该值趋近于$0$。由@thm:fpde-schrodinger的第3部分可知，$\lVert u(t) - v(t) \rVert_2 = \lVert f - h \rVert_2 \le \varepsilon$。因此，对于较大的$|t|$，函数$u(t)$在球内的$L^2$范数不超过$2\varepsilon$。
:::

::: solution exr:fpde-kirchhoff
设 $\rho = |\xi|$。平均值在旋转下不变，因此我们可以取 $\xi = \rho e_3$。对于球面上一个与 $x_3$轴成角度 $\theta$的点，有 $y \cdot \xi = t\rho \cos\theta$。平均值是
$$ \frac12 \int_0^\pi e^{2\pi i t \rho \cos\theta} \sin\theta \, d\theta = \frac12 \int_{-1}^1 e^{2\pi i t \rho s} \, ds = \frac{\sin(2\pi t \rho)}{2\pi t \rho} . $$
通过反演$g(x + y) = \int \hat g(\xi) \, e^{2\pi i x \cdot \xi} e^{2\pi i y \cdot \xi} \, d\xi$。我们对$|y| = t$取平均，并使用菲比尼定理：
$$ t \, M_t g(x) = \int \hat g(\xi) \, \frac{\sin(2\pi t|\xi|)}{2\pi|\xi|} \, e^{2\pi i x \cdot \xi} \, d\xi = \int S_t \, \hat g \, e^{2\pi i x \cdot \xi} \, d\xi . $$
这是@thm:fpde-wave的解中属于$g$的部分。同样的公式对$f$也成立。由于$\partial_t S_t = C_t$，在积分号下对$t$求导，得到$\partial_t \big( t \, M_t f(x) \big) = \int C_t \hat f \, e^{2\pi i x \cdot \xi} \, d\xi$，即属于$f$的部分。
:::

::: solution exr:fpde-fourier-line
代换$y = x + 2\sqrt t \, q$将积分变为$\int K_t(x - y) f(y) \, dy$，其中$K_t(x - y) |f(y)| \le \frac{A}{\sqrt{4\pi t}} e^{ay^2 - (x - y)^2/(4t)}$。对于$\tau \le t \le b$，当$0 < \tau < b < \frac{1}{4a}$，以及对于$|x| \le R$，指数最多为$-cy^2 + \frac{R}{2\tau} |y|$，且满足$c = \frac{1}{4b} - a > 0$。因此该积分收敛。

让$(x, t)$保持在$\mathbb{R} \times (0, \frac{1}{4a})$的一个紧子集内。$K_t(x - y)$在$x$和$t$中的每一阶导数都是$K_t(x - y)$倍的关于$y$的多项式，且系数有界。因此可以将所有导数移到积分号下，于是$u_t = u_{xx}$可由$K_t$的方程得出。

对于极限，使用第一种形式。若$|x - x_0| \le 1$且$t \le \frac{1}{32a}$，则$(x + 2\sqrt t \, q)^2 \le 2x^2 + 8tq^2$。因此被积函数至多为$A e^{2ax^2} e^{8atq^2 - q^2} \le C e^{-3q^2/4}$。对每个$q$，当$(x, t) \to (x_0, 0)$时，它趋近于$f(x_0) e^{-q^2}$。控制收敛定理给出$u(x, t) \to f(x_0) \frac{1}{\sqrt\pi} \int e^{-q^2} \, dq = f(x_0)$。

这一时刻是最优的。对于$f(x) = e^{ax^2}$，在$x = 0$处的积分是$\frac{1}{\sqrt\pi} \int e^{(4at - 1)q^2} \, dq = (1 - 4at)^{-1/2}$。当$t \to \frac{1}{4a}$时，它趋于$\infty$；当$t \ge \frac{1}{4a}$时，它发散。
:::

::: solution exr:fpde-tychonoff
计划是估计$g^{(k)}$，证明所有导数级数在紧集上一致收敛，并比较各项。

*界值。* 函数 $e^{-1/z^2}$在 $z \ne 0$上是全纯的。对于 $|\zeta| \le \theta$，当取一个固定的较小值 $\theta \in (0, 1)$时，由连续性可得 $\operatorname{Re} (1 + \zeta)^{-2} \ge \frac12$。因此，当 $t > 0$和 $|z - t| \le \theta t$成立时，有 $|e^{-1/z^2}| \le e^{-1/(2t^2)}$。在半径为 $\theta t$的圆周上应用柯西估计得 $|g^{(k)}(t)| \le \frac{k!}{(\theta t)^k} e^{-1/(2t^2)}$。特别地，每个 $g^{(k)}(t)$当 $t \to 0$从右侧趋近时趋于 $0$。所以 $g$在 $\mathbb{R}$上具有所有阶的导数，且这些导数在 $t \le 0$上是 $0$的。

*收敛性。* 由于$k! \, k! \le (2k)!$，对于$t > 0$，
$$ \sum_{k \ge 0} \frac{|g^{(k)}(t)|}{(2k)!} \, x^{2k} \le e^{-1/(2t^2)} \sum_{k \ge 0} \frac{1}{k!} \Big( \frac{x^2}{\theta t} \Big)^k = \exp\Big( \frac{x^2}{\theta t} - \frac{1}{2t^2} \Big) . $$
设$|x| \le R$。右边的界在$t \to 0$时趋于$0$，所以小 $t$的项加起来很小。对于$t \ge \tau > 0$，每一项至多为$\frac{1}{k!} \big( \frac{R^2}{\theta \tau} \big)^k$。因此该级数在$|x| \le R$，$t \in \mathbb{R}$上一致收敛。在$t$中对$j$阶求导、在$x$中对$i$阶求导，得到的项是$\frac{g^{(k + j)}(t)}{(2k - i)!} x^{2k - i}$。我们有$(k + j)! \le j! \, 2^{k + j} k!$，以及$\frac{(2k)!}{(2k - i)!} \le (2k)^i \le C_i 2^k$。所以把$x^2$换成$R_1^2$，并取$R_1 = \max(R, 1)$时，这些项至多为
$$ C \, \frac{1}{(\theta t)^j} \, \frac{1}{k!} \Big( \frac{4 R_1^2}{\theta t} \Big)^k e^{-1/(2t^2)} , $$
同样的论证适用。因此$u$在$\mathbb{R}^2$上具有各阶导数，且它们就是逐项求导后所得级数的和。

*方程。* 我们得到
$$ u_{xx} = \sum_{k \ge 1} \frac{g^{(k)}(t)}{(2k - 2)!} \, x^{2k - 2} = \sum_{k \ge 0} \frac{g^{(k + 1)}(t)}{(2k)!} \, x^{2k} = u_t . $$
对于$t \le 0$，所有项都是$0$。对于$t > 0$，我们有$u(0, t) = g(t) = e^{-1/t^2} \ne 0$。
:::

::: solution exr:fpde-heat-compute
在$t = 1$处的精确解为$u(x) = w^{-1/2} e^{-\pi x^2/w}$，其中$w = 1 + 4\pi$。最大误差是：$L = 8$时为$6.7 \cdot 10^{-3}$，$L = 16$时为$9.9 \cdot 10^{-8}$，$L = 24$时约为$10^{-15}$，这是舍入误差的量级。

程序求出的是数据以$L$为周期、且在区间上等于$f$的解。这里在区间外$f$至多为$e^{-16\pi} < 10^{-21}$，所以这些数据在舍入误差范围内等于$\sum_m f(x + mL)$，解等于$\sum_m u(x + mL)$。因此，在$x$处的误差是$m \ne 0$各项之和。它在端点$x = -\frac L2$处最大，那里相邻的副本加上$u(\frac L2)$。当$L = 8$时，这是$w^{-1/2} e^{-16\pi/w} = 6.7 \cdot 10^{-3}$；当$L = 16$时，这是$w^{-1/2} e^{-64\pi/w} = 9.9 \cdot 10^{-8}$。增加更多样本但保持$L$不变并没有帮助。
:::

::: solution exr:fpde-lean
```lean
import Mathlib.Analysis.Distribution.FourierMultiplier

open SchwartzMap Laplacian Real

example (n : ℕ) (f : 𝓢(EuclideanSpace ℝ (Fin n), ℂ)) :
    Δ f = -(2 * π) ^ 2 • fourierMultiplierCLM ℂ (‖·‖ ^ 2) f :=
  laplacian_eq_fourierMultiplierCLM f
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::

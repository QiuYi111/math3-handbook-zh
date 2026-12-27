---
title: 答案与解法
---

## 自我检测

::: answer chk:conf-conformal
1. 这里 $f'(z) = 3z^2 - 3$，所以除 $\pm 1$ 外 $f$ 处处共形。那里 $f''(\pm 1) = \pm 6 \ne 0$，所以 $f(z) - f(\pm 1)$ 有一个 $2$ 阶零点，角度被加倍。
2. 取 $u = x^3 + xy^2$ 和 $v = x^2 y + y^3$，在 $1$ 处的雅可比矩阵是 $\operatorname{diag}(3, 1)$。它不是乘以一个复数，所以 $f$ 在 $1$ 处不共形：从 $1$ 到 $1 + i$ 的角 $\frac{\pi}{4}$，变成了从 $3$ 到 $3 + i$ 的角。
3. 当 $0 < y < \pi$ 时，$e^{x + iy}$ 的辐角是 $y \in (0, \pi)$，且 $\mathbb{H}$ 上的每个点都恰好由一次 @prop:cps-exp-strip 产生。导数 $e^z$ 没有零点。
:::

::: answer chk:conf-mobius
1. 矩阵是 $A = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$ 和 $B = \begin{pmatrix} 2 & -1 \\ 0 & 1 \end{pmatrix}$。然后 $BA = \begin{pmatrix} 1 & 2 \\ 1 & 0 \end{pmatrix}$ 得到 $\frac{z + 2}{z}$，而 $AB = \begin{pmatrix} 2 & 0 \\ 2 & -1 \end{pmatrix}$ 得到 $\frac{2z}{2z - 1}$。
2. 根据@thm:conf-mobius-group的第2部分，逆是$\frac{-iw - i}{-w + 2} = \frac{i(w + 1)}{w - 2}$。
3. 圆经过$0$，所以它的像是一条直线。它包含$2$和$1 + i$，其像分别为$\frac12$和$\frac{1 - i}{2}$，所以像是一条直线$\operatorname{Re} w = \frac12$。
:::

::: answer chk:conf-cross-ratio
1. 映射 $\frac{1 - z}{1 + z}$ 将 $1, 0, -1$ 映到 $0, 1, \infty$，且 $w \mapsto iw$ 将 $0, 1, \infty$ 映到 $0, i, \infty$。因此是 $T(z) = i \frac{1 - z}{1 + z}$。
2. $(i, 1, -1, -i) = \frac{(i - 1)(-1 + i)}{(2i)(-2)} = \frac{-2i}{-4i} = \frac12$。它是实数，所以这些点共圆，即都在单位圆上。
3. 由@eq:conf-symmetric-circle，$3^* = 1 + \frac{1}{2} = \frac32$。
:::

::: answer chk:conf-disc
1. 映射 $z \mapsto -iz$ 可行。一般来说，$\varphi_{-b} \circ \varphi_a$ 把 $a$ 映到 $b$。
2. 映射$z \mapsto 3z + 2$，其矩阵为$\begin{pmatrix} \sqrt3 & 2/\sqrt3 \\ 0 & 1/\sqrt3 \end{pmatrix}$。
3. 矩阵是实矩阵，其行列式为$2 - 1 = 1$，因此@prop:conf-half-plane-automorphisms适用。
:::

::: answer chk:conf-schwarz
1. 在 $z_0 = \frac12$ 处施瓦茨引理取等，所以 $f(z) = e^{i\theta} z$，而 $f(\frac12) = \frac12$ 给出 $f(z) = z$。
2. 由 @thm:conf-schwarz-pick（在 $z = 0$ 处），$|f'(0)| \le 1 - \frac14 = \frac34$。映射 $\varphi_{-1/2}$ 有 $\varphi_{-1/2}(0) = \frac12$，在 $0$ 处的导数为 $\frac34$。
3. $d(0, \frac12) = \log 3$。对于第二对，$\rho = \frac{1}{5/4} = \frac45$，所以 $d = \log 9$。
:::

::: answer chk:conf-types
1. 映射 $\frac1z$ 固定 $\pm 1$，其矩阵乘以 $i$ 后，行列式为 $1$，迹为 $0$，所以它是椭圆型的，且 $k = -1$。映射 $-\frac1z$ 固定 $\pm i$，同理它是椭圆型的，且 $k = -1$。
2. 矩阵 $\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$ 的迹为 $2$，所以该映射是抛物型的，不动点为 $0$。它的 $n$ 次幂是 $\begin{pmatrix} 1 & 0 \\ n & 1 \end{pmatrix}$，所以 $T^n(z) = \frac{z}{nz + 1}$。
3. 它固定 $\infty$ 和 $\frac{1}{1 - 2i}$，该处的乘子是 $2i$。因为 $|2i| \ne 1$ 且 $2i$ 不是正数，该映射是斜驶型的。
:::

::: answer chk:conf-catalogue
1. 映射 $z^3$ 将该扇区映射到 $\mathbb{H}$，因此 $\frac{z^3 - i}{z^3 + i}$ 成立。
2. 第一象限。
3. 椭圆 $\frac{u^2}{(10/3)^2} + \frac{v^2}{(8/3)^2} = 1$。
:::

::: answer chk:conf-schwarz-christoffel
1. $f(0)$和$f(1)$处的角是直角，顶点$f(\infty)$处的角是$0$。在$(0, 1)$上被积函数是$\frac{-i}{\sqrt{t(1 - t)}}$，因此$f(1) = -i\pi$。图像是一个半条带$\{ \operatorname{Re} w > 0, \ -\pi < \operatorname{Im} w < 0 \}$。
2. $\alpha_k = 1 - \frac{\text{angle}}{\pi}$给出$\frac12, \frac34, \frac34$，其和为$2$。
3. 在$(1, \frac1k)$中，因子$\sqrt{1 - \zeta^2}$是$-i\sqrt{\zeta^2 - 1}$，另一个因子为正，所以$f'$是$i$倍的正数。
:::

::: answer chk:conf-transfer
1. $z^2$将象限映射到$\mathbb{H}$，所以$u = \frac{1}{\pi} \arg z^2 = \frac{2}{\pi} \arg z$。
2. $u \circ f = |z|^4 = (x^2 + y^2)^2$的拉普拉斯为$16 |z|^2$，和$|f'|^2 \Delta u = |2z|^2 \cdot 4 = 16 |z|^2$。
3. $\operatorname{Im} F = y (1 - \frac{1}{x^2 + y^2})$在实轴上为零。在$\pm i$，$F'(z) = 1 - \frac{1}{z^2} = 2$，因此速度是$\infty$处速度的两倍。
:::

## 解法

::: solution exr:conf-images
1. 在@eq:conf-circle中，直线有$A = 0$，$\beta = \frac{i}{2}$和$D = -1$。@thm:conf-circles的证明得到$-w\bar w + \frac{i}{2} (w - \bar w) = 0$，即$|w|^2 + \operatorname{Im} w = 0$，这个圆是$|w + \frac{i}{2}| = \frac12$。
2. $T(1) = -2$、$T(-1) = 0$和$T(i) = \frac{-1 - 3i}{5}$位于圆$|w + 1| = 1$上，该圆是像。由于$T(0) = -\frac12$，盘面映射到$|w + 1| < 1$。
3. $|T(iy)| = \frac{|iy - 1|}{|iy + 1|} = 1$，所以像就是单位圆。
:::

::: solution exr:conf-zero-one-inf
写 $T(0) = \frac{b}{d}$，$T(\infty) = \frac{a}{c}$ 和 $T(1) = \frac{a + b}{c + d}$。

1. $T(z) = -\frac{iz + 1}{z + i}$，其矩阵为 $\frac{1}{\sqrt2} \begin{pmatrix} i & 1 \\ -1 & -i \end{pmatrix}$。
2. $T(z) = \frac{z - 1}{z}$，其矩阵为 $\begin{pmatrix} 1 & -1 \\ 1 & 0 \end{pmatrix}$。
3. $T(z) = \frac{3z + 1}{z + 1}$，其矩阵为 $\frac{1}{\sqrt2} \begin{pmatrix} 3 & 1 \\ 1 & 1 \end{pmatrix}$。
:::

::: solution exr:conf-fixed-types
1. 迹 $2$，行列式 $1$：抛物型，不动点为 $0$，且 $\frac{1}{T(z)} = \frac1z + 2$。
2. 行列式 $4$，所以归一化迹的平方是 $\frac{16}{4} = 4$：抛物型，不动点为 $1$。
3. 行列式 $-2$ 和迹 $2i$，所以 $\tau^2 = \frac{-4}{-2} = 2$：椭圆型。不动点是 $\pm 1$ 和 $T'(1) = \frac{-2}{(1 + i)^2} = i$。
4. 固定点是 $\infty$ 和 $-3$，且 $T'(-3) = 2$：双曲型。
:::

::: solution exr:conf-concyclic
1. 一个乘积的辐角等于各因子辐角之和，模$2\pi$。
2. 设点位于圆上。点$z$和$z_2$位于弧$z_1$与$z_3$之间同一段弧上。则点$z$与点$z_2$对弦$z_1 z_3$所成的角相等，由圆周角定理可知，第一部分的差值为$0$。若它们位于不同弧上，则两角之和为$\pi$，差值为$\pi$模$2\pi$。在两种情况下，交叉比均为实数。
3. 所有差值都是某个方向 $e^{i\theta}$ 的实数倍，因此每个商都是实数。
:::

::: solution exr:conf-half-plane-disc
1. 如果 $f$ 是这样一个映射，$f \circ C^{-1}$ 是 $\mathbb{D}$ 的固定 $0$ 的自同构，所以 @thm:conf-disc-automorphisms。
2. $C'(i) = \frac{2i}{(2i)^2} = -\frac{i}{2}$，所以 $e^{i\theta} = i$，且 $f(z) = i \frac{z - i}{z + i}$。
3. $z \mapsto iz$ 把右半平面映到 $\mathbb{H}$，把 $1$ 映到 $i$，所以 $C(iz) = \frac{z - 1}{z + 1}$ 可行。
:::

::: solution exr:conf-sector-power
1. 扇形 $0 < \arg w < \frac{3\pi}{4}$，以及同一扇形去掉 $\overline{\mathbb{D}}$ 后的部分。
2. $z^4$ 把扇形映到 $\mathbb{H}$，把 $e^{i\pi/8}$ 映到 $i$，所以 $\frac{z^4 - i}{z^4 + i}$ 可行。
3. 取 $\arg z \in (0, 2\pi)$，根 $\sqrt z = |z|^{1/2} e^{i \arg z / 2}$ 把该区域映到 $\mathbb{H}$，$\frac{\sqrt z - i}{\sqrt z + i}$ 把它映到 $\mathbb{D}$。
:::

::: solution exr:conf-distance-zero-r
1. $\frac{2}{1 - t^2} = \frac{1}{1 - t} + \frac{1}{1 + t}$ 有原函数 $\log \frac{1 + t}{1 - t}$，且 $\rho(0, r) = r$。
2. $\rho(0, z) = |z|$。所以 $d(0, \frac{i}{2}) = \log 3$。对于第二对，$\rho = \frac{|i - 1|/2}{|1 - i/4|} = 0.6860$，$d = 1.6807$。
3. 这里 $\rho(r, s) = \frac{s - r}{1 - rs}$，应用 $\tanh$ 的加法公式得 $\operatorname{artanh} s - \operatorname{artanh} r = \operatorname{artanh} \frac{s - r}{1 - rs}$。
:::

::: solution exr:conf-finite-order
1. $S \circ T^n \circ S^{-1}$等于$w \mapsto e^{in\alpha} w$，当且仅当$e^{in\alpha} = 1$成立。
2. $T^2(z) = \frac{z - 1}{z}$和$T^3(z) = z$。矩阵$\begin{pmatrix} 0 & 1 \\ -1 & 1 \end{pmatrix}$的行列式为$1$，迹为$1$，不动点为$e^{\pm i\pi/3}$。
3. 固定点是实二次方程的根，判别式为 $\tau^2 - 4 < 0$，所以是 $p$ 和 $\bar p$。由 @thm:conf-types，该映射是椭圆型的，且 $S(z) = \frac{z - p}{z - \bar p}$ 把它共轭成旋转。
:::

::: solution exr:conf-sine-rectangle
1. $\sin(x + iy) = \sin x \cosh y + i \cos x \sinh y$，以及 $(\frac{u}{\cosh y})^2 + (\frac{v}{\sinh y})^2 = 1$ 在 $v \ge 0$ 时的情形。焦点是 $\pm \sqrt{\cosh^2 y - \sinh^2 y} = \pm 1$。
2. $0 < y < 1$ 的这些半椭圆的并集：以 $\cosh 1 = 1.543$ 和 $\sinh 1 = 1.175$ 为半轴的椭圆内部的上半部分。
3. 由 @prop:conf-joukowski，圆 $|z| = r$、$1 < r < 2$ 填满以 $\frac52$ 和 $\frac32$ 为半轴的椭圆内部（除去 $[-2, 2]$），且 $J$ 在其中是单射。
:::

::: solution exr:conf-harmonic-measure
1. 每个辐角都是 $\mathbb{H}$ 上全纯对数的虚部，所以 $u$ 是调和的。对 $-1$ 与 $1$ 之间的实数 $x$，辐角趋于 $\pi$ 和 $0$；对 $|x| > 1$，它们趋于相等的值。
2. $\pi u = \arg \frac{z - 1}{z + 1}$，由 @thm:conf-cross-ratio 的第2部分，它在过 $\pm 1$ 的圆弧上为常数。
:::

::: solution exr:conf-schwarz-general
1. $g(z) = f(z)/z^m$ 全纯，且在 $|z| = r$ 上 $|g| < r^{-m}$。设 $r \to 1$ 如引理证明中所述。
2. 对 $|z| = r < R$，$|f(z)/z| \le \frac{M}{r}$。由最大模原理和 $r \to R$ 得 $|f(z)| \le \frac{M |z|}{R}$，以及 $|f'(0)| = |g(0)| \le \frac{M}{R}$。
3. 设 $|f| \le M$ 在 $\mathbb{C}$ 上。对 $f - f(0)$ 用第2部分，每个圆盘上都有界 $2M$，得到对所有 $R$，$|f(z) - f(0)| \le \frac{2M |z|}{R}$ 成立，所以 $f$ 是常数。
:::

::: solution exr:conf-automorphisms-proof
1. 由@prop:conf-inverse，得$(g^{-1})'(0) = \frac{1}{g'(0)}$。两者模长均不超过$1$，故$|g'(0)| = 1$。
2. 取等时，$g$ 是旋转，且 $f = g \circ \varphi_a$。
3. 如果 $f(a) = a$，则 $\varphi_a \circ f \circ \varphi_{-a}$ 固定 $0$，所以它是旋转 $e^{i\theta} z$，且 $f = \varphi_{-a} \circ (e^{i\theta} \varphi_a)$。
:::

::: solution exr:conf-schwarz-pick-proof
1. 证明文中所示的映射$g$作为复合函数，是从$\mathbb{D}$到$\mathbb{D}$的全纯映射。在$\zeta_0 = \varphi_w(z_0) \ne 0$处取等，或者对$g'(0)$取等，使$g$成为施瓦茨引理中的旋转。
2. 由$1 - |C(z)|^2 = \frac{4 \operatorname{Im} z}{|z + i|^2}$和$|C'(z)| = \frac{2}{|z + i|^2}$得$\frac{|C'(z)|}{1 - |C(z)|^2} = \frac{1}{2 \operatorname{Im} z}$。将@thm:conf-schwarz-pick应用于$F = C \circ f \circ C^{-1}$在$C(z)$处，并使用链式法则。
3. 由第一个不等式得$\zeta = \varphi_{1/2}(f(z))$满足$|\zeta| \le |z|$和$f(z) = \varphi_{-1/2}(\zeta)$。由@eq:conf-phi-identity和$|1 + \frac12 \zeta| \le 1 + \frac12 |\zeta|$得$|\varphi_{-1/2}(\zeta)| \le \frac{|\zeta| + \frac12}{1 + \frac12 |\zeta|}$，它随$|\zeta|$增大而增大。
:::

::: solution exr:conf-symmetry-orthogonal
1. 在公共点$P$处，两圆成直角相交，当且仅当半径$P - c$和$P - m$互相垂直。由勾股定理，这等价于$|m - c|^2 = R^2 + \rho^2$。
2. 取$c = 0$和$R = 1$，则$z^* = z/|z|^2$。经过$z$和$z^*$的直线经过$0$。对于以$m$为圆心、半径为$\rho$且经过$z$和$z^*$的圆，$0$的幂$|m|^2 - \rho^2$为$|z| \, |z^*| = 1$，第1部分适用。反之，同样的幂论证在经过$z$的射线上给出$|w| = 1/|z|$，因此$w = z^*$。
3. $T$将经过$z$和$z^*$的圆映射为经过$Tz$和$Tz^*$的圆，并保持$C$中除极点外各点处的直角。因此$Tz$和$Tz^*$对$T(C)$具有第2部分所述的性质。
:::

::: solution exr:conf-lorentz
1. $(AXA^*)^* = AXA^*$，且$\det (AXA^*) = |\det A|^2 \det X = \det X$。该映射关于$X$是线性的。
2. $A v v^* A^* = (Av)(Av)^*$，且$Av$表示$T_A(\xi/\eta)$。取$\zeta = \xi/\eta$时，射线的方向为$\frac{(x, y, w)}{t} = \big( \frac{2\zeta}{1 + |\zeta|^2}, \frac{|\zeta|^2 - 1}{|\zeta|^2 + 1} \big)$，即$\zeta$的球极投影。
:::

::: solution exr:conf-lemniscate
1. 在$[0, 1]$上被积函数为正，且$f(1) = \frac{\varpi}{2}$。作代换$\zeta = i\eta$得$f(iz) = i f(z)$，取$z = 1$时，线段$[0, i]$映为$[0, \frac{i\varpi}{2}]$。
2. 以$1, i, -1, -i$为预顶点，且所有$\alpha_k = \frac12$，乘积为$(1 - z^4)^{-1/2}$。顶点为$f(i^k) = i^k \frac{\varpi}{2}$，而$f(iz) = i f(z)$使像在旋转$\frac{\pi}{2}$下对称。
3. $t = \sin u$给出$\frac{\varpi}{2} = \int_0^{\pi/2} \frac{du}{\sqrt{1 + \sin^2 u}}$和$K(\frac{1}{\sqrt2}) = \int_0^{\pi/2} \frac{du}{\sqrt{1 - \frac12 \sin^2 u}} = \sqrt2 \int_0^{\pi/2} \frac{du}{\sqrt{1 + \cos^2 u}}$。变换$u \mapsto \frac{\pi}{2} - u$表明两个积分相等。程序给出$K(\frac{1}{\sqrt2}) = 1.854075$，所以$\varpi = 2.622057$。
:::

::: solution exr:conf-three-points-compute
1. 该矩阵相差一个因子为$\begin{pmatrix} -i & i \\ 1 & 1 \end{pmatrix}$，即$S(z) = -i \frac{z - 1}{z + 1}$，其中$S(1) = 0$、$S(i) = 1$、$S(-1) = \infty$。
2. $S(-i) = -1$是实数，因此$-i$位于圆上。$S(2) = -\frac{i}{3}$和$S(\frac{1 + i}{2}) = \frac{2 + i}{5}$不是实数。
3. 两个交比相符到其大小的$10^{-15}$倍量级，误差来自若干乘积与商的舍入。
:::

::: solution exr:conf-lean
1. 且 3. 引理直接给出这些命题。

```lean
import Mathlib

open Metric Set

example (f : ℂ → ℂ) (hd : DifferentiableOn ℂ f (ball 0 1))
    (h_maps : MapsTo f (ball 0 1) (closedBall 0 1)) (h₀ : f 0 = 0) (z : ℂ) (hz : ‖z‖ < 1) :
    ‖f z‖ ≤ ‖z‖ :=
  Complex.norm_le_norm_of_mapsTo_ball hd h_maps h₀ hz

example (f : ℂ → ℂ) (hd : DifferentiableOn ℂ f (ball 0 1))
    (h_maps : MapsTo f (ball 0 1) (closedBall 0 1)) (h₀ : f 0 = 0) :
    ‖deriv f 0‖ ≤ 1 :=
  Complex.norm_deriv_le_one_of_mapsTo_ball hd (by simpa [h₀] using h_maps) one_pos
```

2. 证明只使用了圆$|z| = r$上的$|f| \le 1$，由此得到$|f(z)/z| \le \frac1r$。当$f$将$\mathbb{D}$映射到$\mathbb{D}$时，开圆盘映到闭圆盘内，因此 Lean 语句稍更一般。
:::

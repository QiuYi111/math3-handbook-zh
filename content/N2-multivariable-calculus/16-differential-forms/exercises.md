---
title: 练习
---

::: exercise exr:df-compute-d {level=1}
计算每个微分形式的外导数。

1. $x^2 y \, dx + e^z \, dy$在$\mathbb{R}^3$上。
2. $\sin(xy) \, dz \wedge dx$在$\mathbb{R}^3$上。
3. $f(x, y) \, dx \wedge dy$ 在 $\mathbb{R}^2$ 上，其中 $f$ 是光滑函数。
4. $x_1 \, dx_2 + x_3 \, dx_4$在$\mathbb{R}^4$上。
:::

::: exercise exr:df-wedge {level=1}
在$\mathbb{R}^3$上定义$\alpha = x \, dx + y \, dy$、$\beta = z \, dx - dz$和$\gamma = dy$。

1. 计算 $\alpha \wedge \beta$，并以基 $dy \wedge dz$、$dz \wedge dx$、$dx \wedge dy$表示它。
2. 计算 $\alpha \wedge \beta \wedge \gamma$ 和 $\beta \wedge \beta$。
3. 在点$(1, 1, 1)$处，用两种方法计算$\mathbf{u} = (1, 0, 0)$和$\mathbf{v} = (0, 1, 1)$的$(\alpha \wedge \beta)(\mathbf{u}, \mathbf{v})$：由第1部分，以及由@prop:df-wedge-rules的第3部分。
:::

::: exercise exr:df-line-integral-form {level=1}
设 $\boldsymbol{\gamma}(t) = (\cos t, \sin t, t)$，其中 $0 \le t \le \pi$。

1. 证明$\omega = 2xy \, dx + x^2 \, dy + dz$是某个函数$f$的微分，并利用@eq:df-gradient-theorem计算$\int_{\boldsymbol{\gamma}} \omega$。
2. 用@eq:df-line-integral来计算同一个积分。
3. 计算 $\int_{\boldsymbol{\gamma}} (-y \, dx + x \, dy)$。
:::

::: exercise exr:df-closed-exact {level=1}
判断$\mathbb{R}^3$上的每个形式是否闭。对每个闭形式，找出形式$\eta$，使$d\eta = \omega$成立。

1. $\omega = y \, dx + x \, dy$.
2. $\omega = y \, dx - x \, dy$.
3. $\omega = yz \, dy \wedge dz$.
4. $\omega = x \, dy \wedge dz + y \, dz \wedge dx$.
:::

::: exercise exr:df-dd-vector {level=2}
1. 利用@eq:df-grad-curl-div证明：对$\mathbb{R}^3$上的0-形式，@thm:d-squared-zero就是恒等式$\operatorname{curl} \nabla f = \mathbf{0}$；对1-形式，它是$\operatorname{div} \operatorname{curl} \mathbf{F} = 0$。
2. @thm:d-squared-zero对$\mathbb{R}^2$上的0-形式，在第13章的语言中怎么说？
3. 为什么@thm:d-squared-zero对$\mathbb{R}^3$上的2-形式不给出任何结论？
:::

::: exercise exr:df-polar {level=2}
设$\mathbf{P}(r, \theta) = (r \cos\theta, r \sin\theta)$在$(0, \infty) \times \mathbb{R}$上。

1. 计算 $\mathbf{P}^{*}(x \, dx + y \, dy)$ 和 $\mathbf{P}^{*}(-y \, dx + x \, dy)$。
2. 证明$\mathbf{P}^{*} d\theta = d\theta$，其中左边的$d\theta$是角度形式（@eq:df-angle-form），右边是坐标$\theta$的微分。
3. 设 $c(t) = (\cos 2\pi t, \sin 2\pi t)$。用$(r, \theta)$平面中的1-立方$b$写出$c = \mathbf{P} \circ b$，并把$\int_c d\theta$算作$\int_b \mathbf{P}^{*} d\theta$。
:::

::: exercise exr:df-spherical {level=2}
设$\mathbf{S}(\rho, \varphi, \theta) = (\rho \sin\varphi \cos\theta, \ \rho \sin\varphi \sin\theta, \ \rho \cos\varphi)$为@def:spherical-map中的球面映射。本题对其公式在所有实数$\varphi$和$\theta$上使用。

1. 使用@eq:df-pullback-det和@prop:chain-spherical-determinant证明$\mathbf{S}^{*}(dx \wedge dy \wedge dz) = \rho^2 \sin\varphi \, d\rho \wedge d\varphi \wedge d\theta$。
2. 设 $\boldsymbol{\sigma}(\varphi, \theta) = \mathbf{S}(1, \varphi, \theta)$ 和 $\omega = x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy$。证明 $\boldsymbol{\sigma}^{*} \omega = \sin\varphi \, d\varphi \wedge d\theta$。
3. 设 $c(s, t) = \boldsymbol{\sigma}(\pi s, 2\pi t)$。计算 $\int_c \omega$。
:::

::: exercise exr:df-stokes-check {level=2}
1. 设$c$是奇异2-立方。把$\partial c$写成四个1-立方组成的链，并证明$\partial(\partial c) = 0$：正方形的每个角出现两次，符号相反。
2. 设$c(s, t) = (s, t, st)$和$\omega = z \, dx$在$\mathbb{R}^3$上。计算$\int_c d\omega$和$\int_{\partial c} \omega$，并验证它们相等。
:::

::: exercise exr:df-pullback-comp {level=2}
令$\boldsymbol{\varphi}(u, v) = (u^2, v, uv)$从$\mathbb{R}^2$到$\mathbb{R}^3$，且令$\omega = y \, dz$。

1. 计算 $\boldsymbol{\varphi}^{*} \omega$ 和 $d(\boldsymbol{\varphi}^{*} \omega)$。
2. 计算 $d\omega$ 和 $\boldsymbol{\varphi}^{*}(d\omega)$，并验证 @thm:pullback-commutes-d。
3. 不做计算，直接写出$\boldsymbol{\varphi}^{*}(dx \wedge dy \wedge dz)$，并说明理由。
:::

::: exercise exr:df-green-cube {level=3}
设$c$是$\mathbb{R}^2$中的奇异2-立方，它是从包含$[0, 1]^2$的某个开集到其像的微分同胚，且$\det Dc > 0$。设$D = c([0, 1]^2)$和$\omega = P \, dx + Q \, dy$。

1. 证明$c$的四个面按@eq:df-cube-boundary中的符号恰好沿$\partial D$逆时针绕行一圈。
2. 由$D$的格林定理推出$c$和$\omega$的@eq:df-stokes-cube。
3. 说明为什么@thm:stokes-cube的证明不需要格林定理。
:::

::: exercise exr:df-poincare-one {level=3}
设$U \subseteq \mathbb{R}^n$是开集，关于$\mathbf{0}$呈星形；$\omega = a_1 \, dx_1 + \dots + a_n \, dx_n$是$U$上的闭1-形式。像@eq:df-cone中那样设$f = K\omega$，于是$f(\mathbf{x}) = \int_0^1 \sum_i a_i(t\mathbf{x}) \, x_i \, dt$。

1. 证明$\frac{\partial}{\partial x_j} \big( \sum_i a_i(t\mathbf{x}) \, x_i \big) = \frac{d}{dt} \big( t \, a_j(t\mathbf{x}) \big)$。
2. 由此得出$df = \omega$。
:::

::: exercise exr:df-annulus {level=3}
设$c(s, t) = \big( (1 + s) \cos 2\pi t, \ (1 + s) \sin 2\pi t \big)$，它是像为环$1 \le \lVert \mathbf{x} \rVert \le 2$的奇异2-立方。

1. 计算$c$的四个面和$\partial c$。证明面$(2, 0)$和面$(2, 1)$是同一个1-立方。
2. 设$\omega$是$\mathbb{R}^2 \setminus \{\mathbf{0}\}$上的闭1-形式。证明它沿半径为2的圆周的积分等于沿半径为1的圆周的积分，两者都按逆时针方向。
3. 角度形式沿这两个圆周的积分都是$2\pi$。尽管环有洞，为什么这不与@thm:stokes-cube矛盾？
:::

::: exercise exr:df-sphere-not-exact {level=3}
设$\omega = (x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy) / \lVert \mathbf{x} \rVert^3$是$\mathbb{R}^3 \setminus \{\mathbf{0}\}$上的形式，即反平方场的通量形式。

1. 证明$\omega$是闭形式。
2. 设$c(s, t) = \mathbf{S}(1, \pi s, 2\pi t)$，这是作为奇异2-立方体的单位球面。证明对每个1-形式$\eta$都有$\int_{\partial c} \eta = 0$。
3. 计算 $\int_c \omega$，并得出 $\omega$不是恰当形式。
:::

::: exercise exr:df-lean {level=3 lean=true}
在 Mathlib 中，实赋范空间$E$上的$k$-形式是映射`ω : E → E [⋀^Fin k]→L[ℝ] ℝ`，它在每一点给出关于$k$个向量的连续交错映射。外微分是`extDeriv`，引理`extDeriv_extDeriv`说：在假设`ContDiff ℝ r ω`和`minSmoothness ℝ 2 ≤ r`下，`extDeriv (extDeriv ω) = 0`。

1. 用 Lean 表述：对$E$上属于$C^\infty$类的每个1-形式`ω`，都有`extDeriv (extDeriv ω) = 0`。用`extDeriv_extDeriv`证明。
2. 对于$E = \mathbb{R}^3$，这是第15章中的哪一个恒等式？
:::

::: lean exr:df-lean
:::

::: exercise exr:df-poincare-k {level=4 source=spivak1965}
证明 @eq:df-homotopy-formula。设 $U$ 是开集，且关于 $\mathbf{0}$ 呈星形；设 $\omega = a \, dx_I$，其中 $I = (i_1, \dots, i_k)$。

1. 使用@eq:df-dx-list将$K\omega$写成坐标形式：
$$ K\omega(\mathbf{x}) = \sum_{l=1}^{k} (-1)^{l-1} \Big( \int_0^1 t^{k-1} a(t\mathbf{x}) \, dt \Big) \, x_{i_l} \, dx_{i_1} \wedge \dots \wedge \widehat{dx_{i_l}} \wedge \dots \wedge dx_{i_k} . $$
2. 计算 $d(K\omega)$ 和 $K(d\omega)$，并证明它们的和为 $\omega$。
:::

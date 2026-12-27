---
title: 答案与解法
---

## 自我检测

::: answer chk:df-why
1. 这个集合是$M = [a, b]$，其边界是点$b$，带有符号$+$，以及点$a$，带有符号$-$。该形式是函数$\omega = G$，且$d\omega = G'(x) \, dx$。然后$\int_M d\omega = \int_a^b G' = G(b) - G(a) = \int_{\partial M} \omega$。
2. 一个 2-形式在$\mathbb{R}^5$中有$\binom{5}{2} = 10$个分量。方程$\binom{n}{2} = n(n - 1)/2 = n$在$n \ge 1$下有解$n = 3$。这就是为什么只有$\mathbb{R}^3$的旋度是一个向量场。
:::

::: answer chk:df-one-forms
1. $\omega(1, 1)(2, 3) = 1 \cdot 3 - 1 \cdot 2 = 1$.
2. $df = e^{yz} \, dx + xz e^{yz} \, dy + xy e^{yz} \, dz$.
3. 利用$x = \cos t$、$y = \sin t$和$z = t$，被积函数是$-t \sin t + \cos^2 t + \sin t$。在$[0, 2\pi]$上的三个积分分别是$2\pi$、$\pi$和$0$，因此答案是$3\pi$。
:::

::: answer chk:df-k-forms
1. $(dx \wedge dz)(\mathbf{u}, \mathbf{v}) = u_1 v_3 - u_3 v_1 = 1 \cdot (-1) - 3 \cdot 0 = -1$.
2. $(dx + 2 \, dy) \wedge (3 \, dx - dy) = -dx \wedge dy + 6 \, dy \wedge dx = -7 \, dx \wedge dy$.
3. $\binom{5}{3} = 10$.
:::

::: answer chk:df-d
1. $d(xy \, dz + z \, dx) = (y \, dx + x \, dy) \wedge dz + dz \wedge dx = x \, dy \wedge dz + (1 - y) \, dz \wedge dx$.
2. 由@eq:df-grad-curl-div的最后一行与$\mathbf{F} = (x, y, z)$可得答案为$3 \, dx \wedge dy \wedge dz$。
3. 其形式为$d(xyz)$，因此是恰当的，也是闭合的。
:::

::: answer chk:df-pullback
1. $\boldsymbol{\varphi}^{*}(x \, dy) = u^2 \, d(uv) = u^2 v \, du + u^3 \, dv$.
2. $(du + dv) \wedge (du - dv) = -du \wedge dv + dv \wedge du = -2 \, du \wedge dv$。$D\boldsymbol{\varphi}$的行列式是$-2 < 0$，所以$\boldsymbol{\varphi}$反转了定向。
:::

::: answer chk:df-stokes-cube
1. 这里$d\omega = dx \wedge dy$和$\int_{I^2} d\omega = 1$。在面$(2, 0)$和$(2, 1)$上，坐标$y$不变，所以$dy$拉回为 0。在面$(1, 0)$上有$x = 0$。在面$(1, 1)$上，$t \mapsto (1, t)$，拉回是$dt$，积分为 1，符号为$(-1)^{1+1} = +1$。两边都等于 1。
2. 一个三立方体有$3 \cdot 2 = 6$个面。符号$(-1)^{i + \alpha}$对$-1$为$(1, 0)$，对$-1$为$(2, 1)$，对$+1$为$(3, 1)$。
:::

::: answer chk:df-poincare
1. 对于$k = 2$，$(K\omega)(\mathbf{x})(\mathbf{v}) = \int_0^1 t \, (dx \wedge dy)(\mathbf{x}, \mathbf{v}) \, dt = \frac{1}{2}(x v_2 - y v_1)$。所以$K\omega = \frac{1}{2}(x \, dy - y \, dx)$，且$d(K\omega) = \frac{1}{2}(dx \wedge dy - dy \wedge dx) = dx \wedge dy$。
2. 是的。集合$U$关于$(1, 0)$是星形的，所以庞加莱引理适用。极角函数$f$的值域是$(-\pi, \pi)$，由$f(x, y) = 2 \arctan\big( y / (x + \sqrt{x^2 + y^2}) \big)$给出。@fig:df-closed-not-exact的跃变位于被$U$排除的半直线上。
:::

## 练习题

::: solution exr:df-compute-d
1. $d(x^2 y) \wedge dx + d(e^z) \wedge dy = x^2 \, dy \wedge dx + e^z \, dz \wedge dy = -x^2 \, dx \wedge dy - e^z \, dy \wedge dz$.
2. $d(\sin(xy)) \wedge dz \wedge dx = x \cos(xy) \, dy \wedge dz \wedge dx = x \cos(xy) \, dx \wedge dy \wedge dz$ 项中 $dx$ 的系数为 0，因为 $dx$ 出现了两次。
3. 结果是在$\mathbb{R}^2$上的一个3形式，因此它为0。具体来说，$f_x \, dx \wedge dx \wedge dy + f_y \, dy \wedge dx \wedge dy = 0$。
4. $dx_1 \wedge dx_2 + dx_3 \wedge dx_4$.
:::

::: solution exr:df-wedge
1. $\alpha \wedge \beta = xz \, dx \wedge dx - x \, dx \wedge dz + yz \, dy \wedge dx - y \, dy \wedge dz = -y \, dy \wedge dz + x \, dz \wedge dx - yz \, dx \wedge dy$.
2. 仅不含$dy$的项存活：$\alpha \wedge \beta \wedge \gamma = x \, dz \wedge dx \wedge dy = x \, dx \wedge dy \wedge dz$。同样地，$\beta \wedge \beta = 0$对每一微分形式成立。
3. 在$(1, 1, 1)$处，$\alpha \wedge \beta = -dy \wedge dz + dz \wedge dx - dx \wedge dy$。对$\mathbf{u}$，$\mathbf{v}$，三种基本形式给出$0$，$-1$和$1$，所以值为$0 - 1 - 1 = -2$。第二种方法中，此时$\alpha = dx + dy$且$\beta = dx - dz$，并有$\alpha(\mathbf{u}) = 1$，$\alpha(\mathbf{v}) = 1$，$\beta(\mathbf{u}) = 1$和$\beta(\mathbf{v}) = -1$。行列式为$1 \cdot (-1) - 1 \cdot 1 = -2$。
:::

::: solution exr:df-line-integral-form
1. 对$f = x^2 y + z$，$\omega = df$。曲线从$(1, 0, 0)$到$(-1, 0, \pi)$，因此$\int_{\boldsymbol{\gamma}} \omega = \pi - 0 = \pi$。
2. 被积函数是$-2 \sin^2 t \cos t + \cos^3 t + 1$。第一项的原函数是$-\frac{2}{3} \sin^3 t$，它在两端都为 0。第二项关于$t = \pi/2$是奇函数，因此它在$[0, \pi]$上的积分为 0。答案是$\pi$。
3. 被积函数是 $\sin^2 t + \cos^2 t = 1$，所以积分是 $\pi$。
:::

::: solution exr:df-closed-exact
1. 闭形式，且$\eta = xy$。
2. 不封闭：$d\omega = dy \wedge dx - dx \wedge dy = -2 \, dx \wedge dy$。
3. 闭形式：$d\omega = \partial_x(yz) \, dx \wedge dy \wedge dz = 0$。尝试$\eta = g \, dz$。则$d\eta = g_x \, dx \wedge dz + g_y \, dy \wedge dz$，所以我们需要$g_x = 0$和$g_y = yz$。函数$g = y^2 z / 2$满足条件，且$\eta = \frac{1}{2} y^2 z \, dz$。
4. 不封闭：$d\omega = (1 + 1) \, dx \wedge dy \wedge dz$。
:::

::: solution exr:df-dd-vector
1. 由@eq:df-grad-curl-div的第一行，$df$是$\nabla f$的功形式。由第二行，$d(df)$是$\operatorname{curl} \nabla f$的通量形式。通量形式恰好在其场为$\mathbf{0}$时为零，因此$d(df) = 0$表明$\operatorname{curl} \nabla f = \mathbf{0}$。同样，对$\mathbf{F}$的功形式$\omega$，$d\omega$是$\operatorname{curl} \mathbf{F}$的通量形式，并且$d(d\omega) = \operatorname{div} \operatorname{curl} \mathbf{F} \, dx \wedge dy \wedge dz$。
2. $d(df) = d(f_x \, dx + f_y \, dy) = (f_{yx} - f_{xy}) \, dx \wedge dy = 0$：梯度场的标量旋度为 0。
3. 对$\mathbb{R}^3$上的 2-形式$\omega$，$d(d\omega)$是$\mathbb{R}^3$上的 4-形式，而$\mathbb{R}^3$上的每个 4-形式都是 0。
:::

::: solution exr:df-polar
1. 由@ex:df-polar-pullback，$\mathbf{P}^{*}(x \, dx + y \, dy) = r \cos\theta (\cos\theta \, dr - r \sin\theta \, d\theta) + r \sin\theta (\sin\theta \, dr + r \cos\theta \, d\theta) = r \, dr$。同样，$\mathbf{P}^{*}(-y \, dx + x \, dy) = r^2 \, d\theta$。
2. 系数$1/(x^2 + y^2)$的拉回是$1/r^2$。所以$\mathbf{P}^{*} d\theta = r^2 \, d\theta / r^2 = d\theta$。
3. 设 $b(t) = (1, 2\pi t)$。则 $c = \mathbf{P} \circ b$ 和 $c^{*} = b^{*} \mathbf{P}^{*}$，所以 $\int_c d\theta = \int_b \mathbf{P}^{*} d\theta = \int_b d\theta = \int_0^1 2\pi \, dt = 2\pi$。
:::

::: solution exr:df-spherical
1. 由@eq:df-pullback-det取$g = 1$，$\mathbf{S}^{*}(dx \wedge dy \wedge dz) = \det D\mathbf{S} \; d\rho \wedge d\varphi \wedge d\theta$，且行列式为$\rho^2 \sin\varphi$。
2. 由@eq:df-pullback-value和@eq:df-two-form-flux取$\mathbf{F}(\mathbf{x}) = \mathbf{x}$，$\boldsymbol{\sigma}^{*} \omega$的系数为$\boldsymbol{\sigma} \cdot (\boldsymbol{\sigma}_\varphi \times \boldsymbol{\sigma}_\theta)$。这里$\boldsymbol{\sigma}_\varphi = (\cos\varphi \cos\theta, \cos\varphi \sin\theta, -\sin\varphi)$，$\boldsymbol{\sigma}_\theta = (-\sin\varphi \sin\theta, \sin\varphi \cos\theta, 0)$，$\boldsymbol{\sigma}_\varphi \times \boldsymbol{\sigma}_\theta = \sin\varphi \, \boldsymbol{\sigma}$。因为$\lVert \boldsymbol{\sigma} \rVert = 1$，该系数为$\sin\varphi$。
3. 设$L(s, t) = (\pi s, 2\pi t)$，使得$c = \boldsymbol{\sigma} \circ L$。则$c^{*} \omega = L^{*}(\sin\varphi \, d\varphi \wedge d\theta) = 2\pi^2 \sin(\pi s) \, ds \wedge dt$，且$\int_c \omega = 2\pi^2 \int_0^1 \sin(\pi s) \, ds = 2\pi^2 \cdot \frac{2}{\pi} = 4\pi$。
:::

::: solution exr:df-stokes-check
1. $\partial c = -c_{(1,0)} + c_{(1,1)} + c_{(2,0)} - c_{(2,1)}$。1-立方体$b$的边界是$b(1) - b(0)$。所以
$$ \partial(\partial c) = -\big( c(0,1) - c(0,0) \big) + \big( c(1,1) - c(1,0) \big) + \big( c(1,0) - c(0,0) \big) - \big( c(1,1) - c(0,1) \big) = 0 . $$
2. $d\omega = dz \wedge dx$，和 $c^{*}(dz \wedge dx) = (t \, ds + s \, dt) \wedge ds = -s \, ds \wedge dt$。所以 $\int_c d\omega = -\int_0^1 \int_0^1 s \, ds \, dt = -\frac{1}{2}$。在面 $(1, 0)$ 和 $(1, 1)$ 上，坐标 $x$ 是常数，而在面 $(2, 0)$ 上有 $z = 0$，因此这些面贡献为 0。面 $(2, 1)$ 是 $s \mapsto (s, 1, s)$，$z \, dx$ 的拉回是 $s \, ds$，其符号是 $-1$。所以 $\int_{\partial c} \omega = -\frac{1}{2}$ 也成立。
:::

::: solution exr:df-pullback-comp
1. $\boldsymbol{\varphi}^{*} \omega = v \, d(uv) = v^2 \, du + uv \, dv$，且$d(\boldsymbol{\varphi}^{*} \omega) = 2v \, dv \wedge du + v \, du \wedge dv = -v \, du \wedge dv$。
2. $d\omega = dy \wedge dz$，且$\boldsymbol{\varphi}^{*}(dy \wedge dz) = dv \wedge (v \, du + u \, dv) = -v \, du \wedge dv$。两个结果一致。
3. 拉回是$\mathbb{R}^2$上的 3-形式，因此为 0。$\boldsymbol{\varphi}$的像是曲面，而曲面没有体积。
:::

## 提示

::: hint exr:df-green-cube
1. 映射$c$把正方形的边界映到$\partial D$。考虑符号后，各面沿正方形逆时针绕行（@fig:df-cube-boundary），且$\det Dc > 0$保持这个方向。
2. 由@eq:df-cov-forms，左边为$\int_{[0, 1]^2} c^{*}(d\omega) = \int_D d\omega$，右边是绕$\partial D$的线积分。
3. 证明在正方形上用富比尼定理和微积分基本定理完成，拉回把结果带到$c$。
:::

::: hint exr:df-poincare-one
1. 先用链式法则，再用闭条件$\partial a_i / \partial x_j = \partial a_j / \partial x_i$。
2. 用@lem:li-differentiate-under在积分号下求导，并用第 1 部分和微积分基本定理。
:::

::: hint exr:df-annulus
1. 面$(1, 0)$和$(1, 1)$是半径 1 和 2 的圆，逆时针定向，符号为$-1$和$+1$。面$(2, 0)$和$(2, 1)$都是$s \mapsto (1 + s, 0)$，符号相反。
2. 用@thm:stokes-cube，取$d\omega = 0$。
3. 该定理说明两个积分相等，而不是它们等于零。
:::

::: hint exr:df-sphere-not-exact
1. 该场的散度为 0（@ex:sg-radial）。用@eq:df-grad-curl-div的最后一行。
2. 面$s = 0$和$s = 1$映到极点，所以每个 1-形式在这些面上的拉回为 0。面$t = 0$和$t = 1$是同一半条经线，符号相反。
3. 在单位球面上$\lVert \mathbf{x} \rVert = 1$，所以由@exr:df-spherical得$\int_c \omega = 4\pi$。若$\omega = d\eta$，则由@thm:stokes-cube和第 2 部分得 0。
:::

::: hint exr:df-lean
1. 命题是`example {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] (ω : E → E [⋀^Fin 1]→L[ℝ] ℝ) (h : ContDiff ℝ ∞ ω) : extDeriv (extDeriv ω) = 0`。证明是`extDeriv_extDeriv h _`，其中第二个参数证明`minSmoothness ℝ 2 ≤ ∞`。引理`minSmoothness_of_isRCLikeNormedField`把`minSmoothness ℝ 2`改写为`2`，`norm_cast`或`simp`完成其余部分。
2. $\mathbb{R}^3$上的 1-形式是场$\mathbf{F}$的功形式，命题是$\operatorname{div} \operatorname{curl} \mathbf{F} = 0$。
:::

::: hint exr:df-poincare-k
1. $dx_I(\mathbf{x}, \mathbf{v}_1, \dots, \mathbf{v}_{k-1})$的值是以$(x_{i_1}, \dots, x_{i_k})$为第一列的行列式。沿该列展开。
2. 设$A(\mathbf{x}) = \int_0^1 t^{k-1} a(t\mathbf{x}) \, dt$和$B_j(\mathbf{x}) = \int_0^1 t^k \, \partial_j a(t\mathbf{x}) \, dt$，使得$\partial_j A = B_j$。$d(K\omega)$中带$dx_{i_l} \wedge dx_{I \setminus i_l}$的项给出$k A \, dx_I$。带$\partial_j A$的项与$K(d\omega)$中带$x_{i_l}$的项相消。剩下的是$\big( kA + \sum_j x_j B_j \big) dx_I$，而$\frac{d}{dt}\big( t^k a(t\mathbf{x}) \big)$是此系数的被积函数。
:::

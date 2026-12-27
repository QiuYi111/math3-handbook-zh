---
title: 答案与解法
---

## 自我检测

::: answer chk:cvar-linear
1. $\det T = 3 \cdot 2 - 0 \cdot 1 = 6$，所以面积是 $6\pi$。
2. $T(x, y) = (x + y)(1, 2)$，所以像在一条直线上，这是一个零测集。这里 $\det T = 0$。
3. $m(T(E)) = |{-1}| \, m(E) = m(E)$.
:::

::: answer chk:cvar-cubes
1. $D\varphi(x, y) = \begin{pmatrix} 2x & -2y \\ 2y & 2x \end{pmatrix}$，所以 $\det D\varphi(1, 0.5) = 5$，平行四边形的面积是 $5 \cdot 0.16 = 0.8$。
2. 不，因为 $|\psi(x) - \psi(0)| / |x| = |x|^{-1/2}$ 无界。但 $\psi$ 在每个集合 $\{ |x| \ge \frac1k \}$ 上是利普希茨的，而且这些集合覆盖了 $\mathbb{R} \setminus \{0\}$。像 $\psi(\{0\})$ 只是一个点，所以它也是零测集。所以 $\psi$ 仍然把零测集映成零测集。
3. $\det D\varphi(x, y) = 4x^2 + 4y^2$，它只在 $(0, 0)$ 处等于 $0$。所以 $(0, 0)$ 是唯一的临界点，$0 = \varphi(0, 0)$ 是唯一的临界值。
:::

::: answer chk:cvar-theorem
1. $\det D\varphi = 2^n$，所以 $\int f \, dm = 2^n \int f(2x) \, dx$，且 $\int f(2x) \, dx = 2^{-n} \int f \, dm$。
2. 零测集 $E$ 的像是零测集 $\varphi(E)$，由 @cor:cvar-c1-measurable 得出。
3. 不是。它是一个 $C^1$ 双射，但它的反函数 $y^{1/3}$ 在 $0$ 处不可导。
:::

::: answer chk:cvar-polar
1. $\int_0^R \int_0^{2\pi} d\theta \, r \, dr = \pi R^2$.
2. 不存在这样的 $a$：在靠近 $0$ 处需要 $a < n$，在无穷远处需要 $a > n$。
3. 反射 $\xi_n \mapsto -\xi_n$ 把 $A$ 映到下半球，赤道上方的锥体位于一个超平面内。所以 $\sigma(A) = \frac{n \omega_n}{2}$。
:::

::: answer chk:cvar-gaussian
1. $\sigma(S^3) = 2\pi^2 / \Gamma(2) = 2\pi^2$.
2. $\pi^{3/2}$，由 @prop:cvar-gaussian 得出。
3. $q_3(r)$是$r^2 e^{-r^2/2}$的常数倍，其导数是$(2r - r^3) e^{-r^2/2}$的常数倍。因此$q_3$在$r = \sqrt2$处取得最大值。
:::

::: answer chk:cvar-link-p1
1. $\varphi(x) = e^x$ 把 $(0, 1)$ 映到 $(1, e)$ 上，且 $(\varphi^{-1})'(y) = \frac1y$。所以 $Y$ 在 $(1, e)$ 上的密度为 $\frac1y$。
2. $f_{X+Y}(s) = \int_0^1 \mathbf{1}_{(0, 1)}(s - y) \, dy$ 在 $[0, 1]$ 上等于 $s$，在 $[1, 2]$ 上等于 $2 - s$，其他地方等于 $0$。
3. $X^2 + Y^2 = -2 \ln U_1 \le 2 \ln 2$ 当且仅当 $U_1 \ge \frac12$，因此概率是 $\frac12$。
:::

## 练习题

::: solution exr:cvar-three-matrices
行列式为 $3 \cdot 2 - 1 = 5$、$4 - 4 = 0$ 和 $0 + 6 = 6$，因此根据 @thm:cvar-linear，面积为 $5$、$0$ 和 $6$。
:::

::: solution exr:cvar-image-ball
由@thm:cvar-linear，$m(T(B(0, 1))) = 2 \omega_3 = \frac{8\pi}{3}$。由于$\det T^{-1} = -\frac12$，$m(T^{-1}(B(0, 1))) = \frac{2\pi}{3}$。
:::

::: solution exr:cvar-ellipsoid
椭球体$T(\overline{B})$是闭单位球体$\overline{B}$在$T(x, y, z) = (ax, by, cz)$下的像。球面是零测集，因此由@thm:cvar-linear可知体积为$abc \, \omega_3 = \frac43 \pi abc$。
:::

::: solution exr:cvar-power-ball3
由@prop:cvar-power-integrable，取$n = 3$和$3 \omega_3 = 4\pi$：恰好当$a < 3$时成立，积分值为$\frac{4\pi}{3 - a}$。
:::

::: solution exr:cvar-normal-ratio
将$\varphi(x, y) = (x / y, y)$作用在$\{ y \ne 0 \}$上，其逆映射为$(z, y) \mapsto (zy, y)$，且$|\det D\varphi^{-1}| = |y|$。由@prop:cvar-density知，$(X / Y, Y)$的密度为$\frac{1}{2\pi} e^{-(z^2 + 1) y^2 / 2} |y|$。对$y$积分：
$$ f(z) = \frac{2}{2\pi} \int_0^\infty e^{-(1 + z^2) y^2 / 2} \, y \, dy = \frac{1}{\pi (1 + z^2)} , $$
柯西分布。
:::

::: solution exr:cvar-cantor-image
$c$是连续且递增的，随着$c(0) = 0$和$c(1) = 1$的变化，因此$c([0, 1]) = [0, 1]$。一点$x \notin K$位于被移除的区间$(a, b)$内，且满足$a \in K$，而$c$在$[a, b]$上为常数，所以$c(x) = c(a)$。因此$c(K) = [0, 1]$，尽管$m(K) = 0$。这并不违背@thm:cvar-lipschitz-null：它表明$c$不具备利普希茨性质。
:::

::: solution exr:cvar-gaussian-moments
该函数是径向的，所以由@eq:cvar-radial可知积分等于$n \omega_n \int_0^\infty r^{n - 1 + k} e^{-r^2} \, dr$。在$0$附近，因子$e^{-r^2}$接近$1$，因此当$n - 1 + k \le -1$时积分发散，即$k \le -n$。当$k > -n$时，令$t = r^2$，如@prop:cvar-sphere-area的证明中那样。积分等于$\frac12 \Gamma(\frac{n + k}{2})$，再由$n \omega_n = 2\pi^{n/2} / \Gamma(\frac n2)$得到该公式。当$n = 3$且$k = -1$时，积分等于$\pi^{3/2} \Gamma(1) / \Gamma(\frac32) = \pi^{3/2} / (\frac12 \sqrt\pi) = 2\pi$。
:::

::: solution exr:cvar-lower-dimension
令$\Phi(x, t) = \psi(x)$，其中$x \in \mathbb{R}^k$且$t \in \mathbb{R}^{n-k}$。它在$\mathbb{R}^n$上是$C^1$的，而$\psi(\mathbb{R}^k)$是零测集$\mathbb{R}^k \times \{0\}$的像。因此由@cor:cvar-c1-measurable可知它是零测集。
:::

::: solution exr:cvar-compute
程序给出的结果是：

| $k$ | `ImageArea(k)` | `Quadrature(k)` |
| --- | --- | --- |
| $10$ | $5.850000$ | $5.660000$ |
| $100$ | $5.663700$ | $5.666600$ |
| $1000$ | $5.666625$ | $5.666666$ |

两者都趋向于 $\frac{17}{3} \approx 5.666667$。中点法则对每个方格 $x^2$ 或 $y^2$ 的面积低估了 $\frac{h^2}{12}$ 倍，因此 `Quadrature(k)` 恰好等于 $\frac{17}{3} - \frac{2}{3k^2}$。计数的误差仅出现在与 $\varphi(Q)$ 边界相交的方格中。
:::

::: solution exr:cvar-lean
`MeasureTheory.Measure.integral_comp_mul_left`说明$\int g(ax) \, dx = |a^{-1}| \int g$。我们用 Lean 4.36.0 和 Mathlib 验证了这一点。

```lean
import Mathlib.MeasureTheory.Measure.Haar.NormedSpace
import Mathlib.MeasureTheory.Function.Jacobian

open MeasureTheory

theorem integral_comp_two_mul (f : ℝ → ℝ) :
    ∫ x : ℝ, f (2 * x) = (1 / 2) * ∫ x : ℝ, f x := by
  rw [Measure.integral_comp_mul_left, smul_eq_mul]
  norm_num

#check @MeasureTheory.integral_image_eq_integral_abs_det_fderiv_smul
```

`#check`输出以下定理：可测集`s`和映射`f`，该映射在`s`上是一一的，且`s`上每一点处的导数为`f' x`，且`s`。定理说明，`g`在`f '' s`上的积分等于`|(f' x).det| • g (f x)`在`s`上的积分。它不要求导数连续。
:::

::: solution exr:cvar-fold
$\varphi(E) = [0, 1]^2$的测度为$1$，但$\int_E 2|y| \, dm = 2$。令$E^+ = [0, 1] \times (0, 1]$和$E^- = [0, 1] \times [-1, 0)$。在开集$\{ y > 0 \}$上，映射$\varphi$是到$\{ v > 0 \}$上的$C^1$微分同胚，其逆映射为$(u, v) \mapsto (u, \sqrt v)$；在$\{ y < 0 \}$上同样成立，其中逆映射为$-\sqrt v$。由@thm:cvar-change-of-variables，$m(\varphi(E^+)) = \int_{E^+} |\det D\varphi| \, dm = 1$，对$E^-$同理。两个像都是$[0, 1] \times (0, 1]$。因此，在零测直线$\{ v = 0 \}$之外有$N = \mathbf{1}_{\varphi(E^+)} + \mathbf{1}_{\varphi(E^-)}$，且$\int N \, dm = 2 = \int_E |\det D\varphi| \, dm$。该积分对$\varphi(E)$中每个点的计数次数，等于它被击中的次数。
:::

::: solution exr:cvar-injective
集合$U' = \{ \det D\varphi \ne 0 \}$是开集。由反函数定理（@thm:inverse-function）以及$\varphi$是一一的，可知$\varphi(U')$是开集，且$\varphi : U' \to \varphi(U')$是$C^1$微分同胚。由@thm:cvar-sard知，$\varphi(U \setminus U')$是零测集。所以
$$ \int_{\varphi(U)} f \, dm = \int_{\varphi(U')} f \, dm = \int_{U'} (f \circ \varphi) |\det D\varphi| \, dm = \int_U (f \circ \varphi) |\det D\varphi| \, dm . $$
例如，$\varphi(x) = x^3$在$\mathbb{R}$上有$\varphi'(0) = 0$。
:::

::: solution exr:cvar-sphere-uniform
设$I \subseteq (0, \infty)$和$A \subseteq S^{n-1}$是博雷尔集。由@thm:cvar-polar，
$$ \mathbb{P}(|X| \in I, \ X / |X| \in A) = (2\pi)^{-n/2} \, \sigma(A) \int_I e^{-r^2/2} r^{n-1} \, dr . $$
这是一个关于$A$的函数与一个关于$I$的函数的乘积，因此$|X|$和$X / |X|$独立。当$I = (0, \infty)$时，它等于$c \, \sigma(A)$，由$A = S^{n-1}$可得$c = 1 / \sigma(S^{n-1})$。
:::

::: solution exr:cvar-sphere-moments
对于保持长度的线性 $R$，$\int g \circ R \, d\sigma = \int g \, d\sigma$ 用于指标 $g$，依此类推，对于每一个可积的 $g$。对于 $i \ne j$，使 $\xi_i$ 变号的反射将 $\xi_i \xi_j$ 变为 $-\xi_i \xi_j$，因此积分值为 $0$。交换两个坐标可证明 $\xi_i^2$ 的积分相等。它们的和为 $\int_{S^{n-1}} |\xi|^2 \, d\sigma = \sigma(S^{n-1}) = n \omega_n$，因此每个积分值为 $\omega_n$。由 @eq:cvar-polar，
$$ \int_{B(0, 1)} x_1^2 \, dm = \int_0^1 \Big( \int_{S^{n-1}} r^2 \xi_1^2 \, d\sigma \Big) r^{n-1} \, dr = \omega_n \int_0^1 r^{n+1} \, dr = \frac{\omega_n}{n + 2} . $$
当$n = 1$时，这是$\frac23 = \int_{-1}^1 x^2 \, dx$；当$n = 2$时，它是$\frac{\pi}{4} = \int_0^1 \int_0^{2\pi} r^2 \cos^2\theta \, d\theta \, r \, dr$。
:::

::: solution exr:cvar-jacobi1841
由链式法则$D(\varphi \circ \psi)(x) = D\varphi(\psi(x)) \, D\psi(x)$，以及矩阵乘积的行列式等于行列式的乘积（@thm:det-product）。

对于$\varphi(x', t) = (x', h(x', t))$，其中$x' \in \mathbb{R}^{n-1}$，有$\det D\varphi = \partial_t h$。固定$x'$。映射$t \mapsto h(x', t)$是从截面$U_{x'}$到截面$V_{x'}$的$C^1$微分同胚，因为$\varphi$是微分同胚。由$n = 1$的情形，
$$ \int_{V_{x'}} f(x', y) \, dy = \int_{U_{x'}} f(x', h(x', t)) \, |\partial_t h(x', t)| \, dt . $$
对$x'$积分，并在两边应用托内利定理。
:::

::: solution exr:cvar-lax1999
令$F(t) = \int_{-\infty}^t f$，并取$S \ge R$，使得$[-S, S]$之外$f = 0$。则$(F \circ \varphi)' = (f \circ \varphi) \varphi'$，且当$|x| > S$时$f(\varphi(x)) = f(x) = 0$。所以
$$ \int f(\varphi(x)) \varphi'(x) \, dx = F(\varphi(S)) - F(\varphi(-S)) = F(S) - F(-S) = \int f(y) \, dy . $$
对于给定的$\varphi$，$\varphi'(\pm 1) = 1$，所以是$C^1$。现在在$x = 0$处进行$\varphi(x) = 0$，并在$3(1 - x^2)^2 = 1$处，于$x = \pm \sqrt{1 - 1/\sqrt{3}} \approx \pm 0.650$处。有$\varphi'(0) = -2$和$\varphi' = 4\sqrt{3} - 4 \approx 2.93$。符号$+$、$-$、$+$相加得$1$。以$|\varphi'|$代替$\varphi'$时，每个接近$0$的值都会被计数$3$次。因此，包含$|\det|$的公式需要一一对应映射，而包含$\det$的公式则不需要。
:::

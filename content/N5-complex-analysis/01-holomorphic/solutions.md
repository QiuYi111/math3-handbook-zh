---
title: 答案与解法
---

## 自测

::: answer chk:hol-complex-field
1. $(1 + 2i)(3 - i) = 3 - i + 6i - 2i^2 = 5 + 5i$。接下来$(1 + i)^2 = 2i$，所以$(1 + i)^4 = (2i)^2 = -4$。由@eq:hol-inverse，$1/(3 + 4i) = (3 - 4i)/25$。
2. 对于$z \neq 0$我们有$z \bar z = |z|^2$，所以$1/z = \bar z / |z|^2$。它等于$\bar z$当且仅当$|z|^2 = 1$。数$0$没有逆元，其模为$0$，因此它不属于任何一个集合。
3. 由@thm:hol-triangle的证明可得$|z + w|^2 = |z|^2 + 2 \operatorname{Re}(z \bar w) + |w|^2$。所以等号成立当且仅当$\operatorname{Re}(z \bar w) = |z \bar w|$，也就是$z \bar w$是实数$\ge 0$。对于$z, w \neq 0$，这意味着$w = tz$，其中$t > 0$是实数，如@exr:hol-parallelogram所示。
:::

::: answer chk:hol-polar
1. $-\sqrt3 + i = 2(\cos\frac{5\pi}{6} + i \sin\frac{5\pi}{6})$与$\operatorname{Arg} = \frac{5\pi}{6}$。$-2i = 2(\cos(-\frac\pi2) + i \sin(-\frac\pi2))$与$\operatorname{Arg} = -\frac\pi2$。$-1 - i = \sqrt2 (\cos(-\frac{3\pi}{4}) + i \sin(-\frac{3\pi}{4}))$与$\operatorname{Arg} = -\frac{3\pi}{4}$。
2. 由$-8 = 8(\cos\pi + i \sin\pi)$，@eq:hol-roots给出$k = 0, 1, 2$的$2(\cos\frac{\pi + 2\pi k}{3} + i \sin\frac{\pi + 2\pi k}{3})$。它们是$1 + \sqrt3 i$、$-2$和$1 - \sqrt3 i$。
3. 设$S$为和，令$e_1 = \cos\frac{2\pi}{n} + i \sin\frac{2\pi}{n}$。乘以$e_1$会置换$n$次单位根，因为$e_1 e_k = e_{k + 1}$且$e_1 e_{n - 1} = e_0$。所以$e_1 S = S$。由于$e_1 \neq 1$对$n \ge 2$成立，得$S = 0$。
:::

::: answer chk:hol-plane-topology
1. 去心圆盘是开的且路径连通的，所以是一个区域。这个长条是开的且凸的，所以也是一个区域。第三个集合是开的，但它是第一、第三开象限的并，因此不连通。在集合内从$1 + i$到$-1 - i$的一条路径上，实部会变号，所以根据介值定理，它会在某一点处为零。这一点不在集合中。集合$\mathbb{C} \setminus \mathbb{Z}$是开的，因为$\mathbb{Z}$是闭集；其中每个点都能沿线段连到直线$\operatorname{Im} z = 1$上的一点，因此它是路径连通的，也是一个区域。
2. 实部的级数是 $\sum_{m \ge 1} (-1)^m / (2m)$，虚部是 $\sum_{m \ge 0} (-1)^m / (2m + 1)$。两者都由交错级数判别法收敛，因此该级数收敛。但它不绝对收敛，因为 $|i^n / n| = 1/n$而调和级数发散。
3. 由@thm:hol-triangle可知$\big| |z_n| - |z| \big| \le |z_n - z|$，又有$|\bar z_n - \bar z| = |\overline{z_n - z}| = |z_n - z|$。
:::

::: answer chk:hol-riemann-sphere
1. $P(i) = \frac12 (0, 2, 0) = (0, 1, 0)$和$P(1 + i) = \frac13 (2, 2, 1)$。由@eq:hol-stereographic-inverse，$P^{-1}(0, -\frac35, \frac45) = (-\frac35 i) / \frac15 = -3i$。
2. 由@eq:hol-chordal、$\chi(0, \infty) = 2$、$\chi(1, -1) = 2 \cdot 2 / (\sqrt2 \sqrt2) = 2$和$\chi(1, i) = 2\sqrt2 / 2 = \sqrt2$可知。前两对是$S$的对径点。
3. 赤道 $X_3 = 0$ 是单位圆 $|z| = 1$ 的像。圆 $X_1 = 0$ 是虚轴连同 $\infty$ 的像。
:::

::: answer chk:hol-complex-derivative
1. 由@prop:hol-rules可知：对$z \neq i$，$\big( (z^2 + 1)^3 \big)' = 3(z^2 + 1)^2 \cdot 2z = 6z(z^2 + 1)^2$，以及$\big( z/(z - i) \big)' = \big( (z - i) - z \big) / (z - i)^2 = -i/(z - i)^2$。
2. $\big( f(h) - f(0) \big) / h = h \bar h / h = \bar h$，趋近于$0$。所以$f'(0) = 0$。
3. 无处可导。商$\operatorname{Re} h / h$对实数$h$为$1$，对虚数$h$为$0$，因此它在$0$处没有极限。同样的结论在每个点$a$处也成立，因为$\operatorname{Re}(a + h) - \operatorname{Re} a = \operatorname{Re} h$。
:::

::: answer chk:hol-cauchy-riemann
1. $z^3 = x^3 - 3xy^2 + i(3x^2 y - y^3)$. 所以 $u_x = 3x^2 - 3y^2 = v_y$ 和 $u_y = -6xy = -v_x$。
2. 这里$u = x^2 + a y^2$，$v = bxy$。由方程$u_x = v_y$得$2x = bx$，所以$b = 2$。由方程$u_y = -v_x$得$2ay = -by = -2y$，所以$a = -1$。于是函数为$z^2$。
3. 由@sec:hol-cauchy-riemann的乘积法则，结合$\partial z / \partial \bar z = 0$与$\partial \bar z / \partial \bar z = 1$，得$\partial (z^2 \bar z) / \partial \bar z = z^2$。该式仅在$0$处为零。该函数具有连续的偏导数，因此处处有全导数，且由@thm:hol-cauchy-riemann知，它恰好在$0$处复可微。
:::

::: answer chk:hol-holomorphic
1. 在$\mathbb{C} \setminus \{i, -i\}$上，其中$z^2 + 1 \neq 0$。
2. 设$f^2 = c$。则$|f| = \sqrt{|c|}$是常数，所以由@prop:hol-modulus-constant可知，$f$是常数。
3. 不是。如果$f = u + iv$是全纯的，那么$v_y = u_x = 2x$和$v_x = -u_y = -2y$。$v$的这些一阶偏导数有连续的偏导数，而且$\partial_x v_y = 2$，而$\partial_y v_x = -2$。这与@thm:schwarz矛盾。另外$\Delta u = 4 \neq 0$，所以$u$不是调和函数。
:::

::: answer chk:hol-pictures
1. 对于$z = t(1 + i)$中的实数$t$，得到$z^2 = 2t^2 i$，因此在$z^2$下的像为射线$\{ si : s \ge 0 \}$，被覆盖两次。对于$t \neq 0$，得到$1/z = (1 - i)/(2t)$，因此在$1/z$下的像为直线$y = -x$，不包含$0$；直线上的点$0$映射到$\infty$。
2. $1/z = (x - iy)/(x^2 + y^2)$。当$c \neq 0$时，曲线$x/(x^2 + y^2) = c$是以$\frac{1}{2c}$为圆心、半径为$\frac{1}{2|c|}$的圆，去掉点$0$。当$d \neq 0$时，曲线$-y/(x^2 + y^2) = d$是以$-\frac{i}{2d}$为圆心、半径为$\frac{1}{2|d|}$的圆，去掉$0$。水平集$0$是去掉$0$的两条坐标轴。圆心分别在实轴上的$p$处和虚轴上的$q$处、半径分别为$|p|$和$|q|$的两个圆满足$|p - q|^2 = |p|^2 + |q|^2$。因此，在每一个交点处，两条半径互相垂直，所以这两个圆也互相垂直。这与@cor:hol-orthogonal-levels一致，因为$(1/z)' = -1/z^2 \neq 0$。
3. 这一步$k = n/2$得到$z = 0$，其中$1/z$不是有限的。程序在那里结束一段，并在实轴上的线段$[-\frac n2, -1]$和$[1, \frac n2]$上画出两段。离$0$最近的点在像平面上走出的步子很大；当一步长于$J$时，也在这里结束一段，并把只有一个点的段丢掉。程序从不用$\infty$把这两段连起来。
:::

## 练习题

::: solution exr:hol-arithmetic
1. $(1 + 5i)(2 - i) = 2 - i + 10i - 5i^2 = 7 + 9i$，和是$10 + 7i$。
2. $\dfrac{1 + i}{2 - 3i} = \dfrac{(1 + i)(2 + 3i)}{13} = \dfrac{-1 + 5i}{13}$.
3. $2027 = 4 \cdot 506 + 3$，所以 $i^{2027} = i^3 = -i$。接着 $(1 - i)^2 = -2i$，所以 $(1 - i)^{10} = (-2i)^5 = -32 i^5 = -32 i$。
:::

::: solution exr:hol-moduli
1. $|3 + 4i| = 5$，$|(1 + i)^7| = (\sqrt2)^7 = 8\sqrt2$，第三个模是$|2 + i|^3 / |1 - 2i|^2 = 5^{3/2} / 5 = \sqrt5$。
2. 共轭保持乘积和$\bar 1 = 1$，所以$\bar z \cdot \overline{1/z} = \overline{z \cdot (1/z)} = 1$，以及$\overline{1/z} = 1/\bar z$。对$n \ge 0$，由$|zw| = |z||w|$经归纳得$|z^n| = |z|^n$。另外$|z| \cdot |1/z| = 1$，所以$|z^{-n}| = |1/z^n| = 1/|z|^n$。
3. 第一个集合是到$1$和$-1$距离相等的点的集合，也就是虚轴。由于$|z - i|^2 - |z + i|^2 = -4 \operatorname{Im} z$，第二个集合是上半平面$\operatorname{Im} z > 0$。
:::

::: solution exr:hol-polar-roots
1. $1 - \sqrt3 i = 2(\cos(-\frac\pi3) + i \sin(-\frac\pi3))$，其$\operatorname{Arg} = -\frac\pi3$；以及$-5 = 5(\cos\pi + i \sin\pi)$，其$\operatorname{Arg} = \pi$。
2. $(1 - \sqrt3 i)^6 = 2^6 (\cos(-2\pi) + i \sin(-2\pi)) = 64$.
3. $i = \cos\frac\pi2 + i \sin\frac\pi2$，所以三个立方根的辐角分别是$\frac\pi6$、$\frac{5\pi}{6}$和$\frac{3\pi}{2}$。它们是$\frac{\sqrt3}{2} + \frac i2$、$-\frac{\sqrt3}{2} + \frac i2$和$-i$。接着$-16 = 16(\cos\pi + i \sin\pi)$，所以四个四次方根是$2(\cos(\frac\pi4 + \frac{k\pi}{2}) + i \sin(\frac\pi4 + \frac{k\pi}{2}))$。它们是四个数$\pm\sqrt2 \pm \sqrt2 i$。
:::

::: solution exr:hol-cr-check
1. $u = x^3 - 3xy^2 - 2x$和$v = 3x^2 y - y^3 - 2y$。于是$u_x = 3x^2 - 3y^2 - 2 = v_y$和$u_y = -6xy = -v_x$。偏导数连续，所以由@thm:hol-cr-sufficient可知$f$在$\mathbb{C}$上全纯，且$f' = 3z^2 - 2$。
2. 记$r^2 = x^2 + y^2$，则$u = x/r^2$和$v = -y/r^2$。于是$u_x = (y^2 - x^2)/r^4 = v_y$和$u_y = -2xy/r^4 = -v_x$，它们在$\mathbb{C} \setminus \{0\}$上连续。所以$f$在该区域全纯，且$f' = u_x + i v_x = -(x - iy)^2 / r^4 = -\bar z^2 / |z|^4 = -1/z^2$。
3. $u = x^2$和$v = y^2$，所以$u_y = 0 = -v_x$，而$u_x = v_y$成为$2x = 2y$。偏导数连续，所以$f$在每一点都有全导数（@thm:c1-implies-differentiable）。由@thm:hol-cauchy-riemann可知，$f$恰好在直线$y = x$上复可微，且$f'(x + ix) = 2x$。该直线上不含任何圆盘，所以$f$不在任何开集上全纯。
:::

::: solution exr:hol-parallelogram
1. $|z \pm w|^2 = |z|^2 \pm 2 \operatorname{Re}(z \bar w) + |w|^2$. 将两个方程相加。点$0$、$z$、$z + w$和$w$是一个平行四边形的四个顶点，对角线为$z + w$和$z - w$。因此，该定律指出：两条对角线的平方和等于四条边的平方和。
2. 由第1部分可知，恰当$\operatorname{Re}(z \bar w) = |z||w| = |z \bar w|$时等号成立，即当$z \bar w = s$为实数$> 0$时。此时$w = s / \bar z = (s / |z|^2) z$。反之，若$w = tz$且$t > 0$，则得$|z + w| = (1 + t)|z| = |z| + |w|$。
3. $|1 - \bar w z|^2 = 1 - 2 \operatorname{Re}(\bar w z) + |w|^2 |z|^2$和$|z - w|^2 = |z|^2 - 2 \operatorname{Re}(z \bar w) + |w|^2$。中间项相等，所以差为$1 + |z|^2 |w|^2 - |z|^2 - |w|^2 = (1 - |z|^2)(1 - |w|^2) > 0$。因为$|\bar w z| < 1$，$1 - \bar w z$不是$0$。除以$|1 - \bar w z|^2$即得不等式。
:::

::: solution exr:hol-inversion-sphere
1. $1/z = \bar z / |z|^2 = (x - iy)/|z|^2$和$|1/z|^2 = 1/|z|^2$。同前一解法，将分子和分母同乘$|z|^2$：
$$ P(1/z) = \frac{(2x, \; -2y, \; 1 - |z|^2)}{|z|^2 + 1} = R(P(z)) . $$
又因为$R(0, 0, -1) = (0, 0, 1)$，所以$R$将$P(0)$与$P(\infty) = N$互换。
2. 设$J$是$z \mapsto 1/z$在$\hat{\mathbb{C}}$上的映射。第1部分给出$P \circ J = R \circ P$。旋转$R$保持距离，所以$\chi(Jz, Jw) = |R P(z) - R P(w)| = |P(z) - P(w)| = \chi(z, w)$。
3. 设$C$是$\mathbb{C}$中的圆，或一条直线与$\infty$的并。由@thm:hol-stereographic-circles知，$P(C)$是球面$S$被平面$\Pi$截出的圆。于是$R(P(C))$是$S$被平面$R(\Pi)$截出的图形，仍是一个圆。再次由该定理可知，$J(C) = P^{-1}(R(P(C)))$是$\mathbb{C}$中的圆，或一条直线与$\infty$的并。它恰在包含$\infty = J(0)$时是直线，即恰在$C$经过$0$时。
:::

::: solution exr:hol-where-differentiable
1. $u = x^2 + y^2$和$v = 0$，所以@eq:hol-cauchy-riemann化为$2x = 0$和$2y = 0$。偏导数连续，因此$f$处处有全微分，且由@thm:hol-cauchy-riemann可知，它仅在$0$处复可微，此时$f'(0) = 0$。
2. $z \operatorname{Re} z = x^2 + ixy$，所以$u_x = 2x$、$v_y = x$、$u_y = 0$和$v_x = y$。这些方程给出$x = 0$和$y = 0$。所以$f$仅在$0$处复可微，此时$f'(0) = 0$，并且在任何开集上都不全纯。
3. $f$在两条坐标轴上为零，所以在$0$处$u_x = u_y = 0$，且$v = 0$。因此方程在$0$处成立。对实数$t > 0$和实数$h = t(1 + i)$，得$\big( f(h) - f(0) \big)/h = t / (t(1 + i)) = (1 - i)/2$；对实数$h$，商为$0$。所以该商在$0$处无极限。由@thm:hol-cauchy-riemann可知，$f$在$0$处没有全微分。
:::

::: solution exr:hol-harmonic-conjugate
1. $u_{xx} + u_{yy} = 6x - 6x = 0$。方程要求$v_y = u_x = 3x^2 - 3y^2$，所以$v = 3x^2 y - y^3 + \varphi(x)$。于是$v_x = 6xy + \varphi'(x)$必须等于$-u_y = 6xy$，所以$\varphi$是常数$c$。所以$v = 3x^2 y - y^3 + c$，$u + iv = z^3 + ic$。
2. $\Delta u = e^x \cos y - e^x \cos y - 0 = 0$。接着$v_y = u_x = e^x \cos y - 2y$给出$v = e^x \sin y - y^2 + \varphi(x)$，$v_x = e^x \sin y + \varphi'(x) = -u_y = e^x \sin y + 2x$给出$\varphi = x^2 + c$。所以$u + iv = E(z) + iz^2 + ic$，其中$E$是@ex:hol-exponential-cr的函数。
3. $\Delta u = 2 + 4 = 6 \neq 0$。同@chk:hol-holomorphic的答案，若函数$v$满足$v_y = u_x = 2x$和$v_x = -u_y = -4y$，就会有$\partial_x v_y = 2$和$\partial_y v_x = -4$，与@thm:schwarz矛盾。
:::

::: solution exr:hol-grid-compute
1. 该映射是$f(z) = 1 - 2/(z + 1)$，极点为$-1$，且$f(-1) = \infty$、$f(\infty) = 1$。直线$x = -1$和$y = 0$经过极点。在这些直线上，程序遇到非有限值或靠近极点的长步长，于是在那里闭合一段，并把每幅图像画成两段。例如$f(-1 + iy) = 1 + 2i/y$，所以直线$x = -1$映射到直线$\operatorname{Re} w = 1$，程序画出两部分$\operatorname{Im} w \ge \frac12$和$\operatorname{Im} w \le -\frac12$。实轴映射到实轴。由@exr:hol-inversion-sphere及$f$的形式，其他直线映射到经过$1$的圆。
2. 虚轴映到单位圆（不包含$1$），右半平面映到开单位圆盘。确实，$|f(z)| < 1$当且仅当$|z - 1| < |z + 1|$，也就是当且仅当$\operatorname{Re} z > 0$；而$|f(z)| = 1$当且仅当$\operatorname{Re} z = 0$。反过来，对$w \neq 1$，数$z = (1 + w)/(1 - w)$满足$f(z) = w$，并且$\operatorname{Re} z = (1 - |w|^2)/|1 - w|^2$，后者在$|w| < 1$时为正，在$|w| = 1$时等于$0$。
3. 这里$f'(z) = 2/(z + 1)^2$，$f'(2 + i) = 2/(8 + 6i) = 0.16 - 0.12i$。程序给出的误差约为$5.0 \cdot 10^{-6}$、$5.0 \cdot 10^{-10}$和$4.2 \cdot 10^{-11}$。由泰勒公式，中心商有阶为$h^2$的误差，所以当$h$减少$10^{-2}$时，误差先减少$10^{-4}$。对小的$h$，阶为$10^{-16}/h$的舍入误差更大；在$h = 10^{-8}$处，误差又增大到约$7 \cdot 10^{-9}$。
:::

::: solution exr:hol-lean
Mathlib中的范数是模，适用于范数域和内积空间的引理也适用于$\mathbb{C}$。引理`Complex.mul_conj`将$z \bar z$表为实数`Complex.normSq z`，`Complex.normSq_eq_norm_sq`将其化为`‖z‖ ^ 2`。每个$\mathbb{R}$上的内积空间都满足平行四边形法则，而$\mathbb{C}$就是这样的空间。

```lean
import Mathlib
open ComplexConjugate

example (z w : ℂ) : ‖z * w‖ = ‖z‖ * ‖w‖ := norm_mul z w

example (z w : ℂ) : ‖z + w‖ ≤ ‖z‖ + ‖w‖ := norm_add_le z w

example (z : ℂ) : z * conj z = ((‖z‖ ^ 2 : ℝ) : ℂ) := by
  rw [Complex.mul_conj, Complex.normSq_eq_norm_sq]

example (z w : ℂ) : ‖z + w‖ ^ 2 + ‖z - w‖ ^ 2 = 2 * ‖z‖ ^ 2 + 2 * ‖w‖ ^ 2 := by
  have := parallelogram_law_with_norm ℝ z w
  nlinarith [this]
```

引理`parallelogram_law_with_norm`用诸如`‖z + w‖ * ‖z + w‖`的乘积表述该法则，`nlinarith`将它们化为平方。
:::

::: solution exr:hol-cr-polar
1. 设$\omega = \cos\theta_0 + i \sin\theta_0$，所以$a = r_0 \omega$。设$\gamma$是可导曲线，$\gamma(t_0) = a$。由@eq:hol-linear-approximation，$f(\gamma(t)) - f(a) = \big( f'(a) + r(\gamma(t) - a) \big) (\gamma(t) - a)$。除以$t - t_0$并令$t \to t_0$，得$(f \circ \gamma)'(t_0) = f'(a) \gamma'(t_0)$。对射线$\gamma(r) = r\omega$，这给出$U_r + i V_r = f'(a) \omega$。对圆$\gamma(\theta) = r_0(\cos\theta + i \sin\theta)$，有$\gamma'(\theta_0) = i r_0 \omega$，所以$U_\theta + i V_\theta = i r_0 f'(a) \omega = i r_0 (U_r + i V_r)$。比较实部和虚部，得$U_\theta = -r_0 V_r$和$V_\theta = r_0 U_r$。
2. 由$U_r + i V_r = f'(a) \omega$和$\bar\omega \omega = 1$。
3. $U = \ln r$和$V = \theta$给出$U_r = 1/r = V_\theta / r$和$V_r = 0 = -U_\theta / r$。对$\theta = \operatorname{Arg} z \in (-\pi, \pi)$，公式$\tan(\theta/2) = \sin\theta / (1 + \cos\theta) = y/(|z| + x)$给出$\operatorname{Arg} z = 2\arctan\big( y/(|z| + x) \big)$，因为$|z| + x > 0$远离$(-\infty, 0]$。计算得$v_x = -y/|z|^2$和$v_y = x/|z|^2$，$u = \frac12 \ln(x^2 + y^2)$给出$u_x = x/|z|^2$和$u_y = y/|z|^2$。这些函数连续且满足@eq:hol-cauchy-riemann，所以由@thm:hol-cr-sufficient知$f$全纯。由第2部分，$f'(a) = \bar\omega \cdot \frac{1}{r_0} = 1/a$。
:::

::: solution exr:hol-line-constant
1. 函数$g = (f - c)/w$在$U$上全纯且取实数值，因此$\operatorname{Im} g = 0$为常数。由@prop:hol-modulus-constant可知，$g$为常数，$f = c + wg$也为常数。
2. 对$f = u + iv$，$(a - ib)(u + iv) = (au + bv) + i(av - bu)$。所以$\operatorname{Re}\big( (a - ib) f \big) = 0$，由@prop:hol-modulus-constant知$(a - ib) f$为常数。因为$a - ib \neq 0$，所以$f$为常数。
3. 于是函数$(f + \bar f)/2 = \operatorname{Re} f$全纯且取实值。由第1部分知它为常数，所以由@prop:hol-modulus-constant知$f$为常数。
:::

::: solution exr:hol-angles
1. 同@exr:hol-cr-polar的解法，$(f \circ \gamma_j)'(0) = f'(a) \gamma_j'(0)$，且这些速度不为$0$。新速度的商是$f'(a) \gamma_2'(0) / \big( f'(a) \gamma_1'(0) \big) = \gamma_2'(0) / \gamma_1'(0)$，所以角度相同。
2. 曲线$\bar\gamma_j$的速度为$\overline{\gamma_j'(0)}$，其商为$\overline{\gamma_2'(0) / \gamma_1'(0)}$。共轭改变每个辐角的符号（@def:hol-argument）。
3. 设这些直线为$\{ t v_j : t \in \mathbb{R} \}$，其中$|v_j| = 1$，$v_2 / v_1 = \cos\alpha + i \sin\alpha$。它们的像是射线$\{ s v_j^2 : s \ge 0 \}$，由@prop:hol-polar-product得$v_2^2 / v_1^2 = \cos 2\alpha + i \sin 2\alpha$。在图@fig:hol-level-curves中，集合$u = 0$是一对对角线，$z^2$将其映射到虚轴；集合$v = 0$是一对坐标轴，$z^2$将其映射到实轴。像中的射线以角度$\pi/2$相交，所以这些直线在$0$处以角度$\pi/4$相交。第1部分不适用，因为$f'(0) = 0$。
:::

::: solution exr:hol-looman
1. 如果偏导数连续，则@thm:hol-cr-sufficient适用。一般地，四个偏导数不必连续，有偏导数的函数也不必有全微分。所以证明中不能使用@thm:hol-cauchy-riemann。Looman和Menchoff的证明使用了Baire范畴定理。
2. 设$E$为@ex:hol-exponential-cr中的函数。则$g(w) = E(-w)$，所以由@prop:hol-rules知$g$是整函数。由@prop:hol-rules的链式法则，映射$z \mapsto 1/z^4$在$\mathbb{C} \setminus \{0\}$上全纯，$f$也全纯。
3. 对实数$t \neq 0$，$t^4$和$(it)^4$都是实数$t^4$，所以$f(t) = f(it) = g(t^{-4}) = e^{-1/t^4}$。因为对$s > 0$有$e^s \ge s$，所以$0 < e^{-1/t^4} \le t^4$。因此商$f(t)/t$和$f(it)/t$趋于$0$，且$u_x = v_x = u_y = v_y = 0$在$0$处成立。在其他点，由第2部分知@eq:hol-cauchy-riemann成立，且@thm:hol-cauchy-riemann。
4. 对$z = t(1 + i)/\sqrt2$，有$z^2 = t^2 i$和$z^4 = -t^4$。所以$f(z) = g(-t^{-4}) = e^{1/t^4}$，当$t \to 0$时它趋于$\infty$。所以$f$在$0$处不连续，由@prop:hol-linear-approximation可知它在该点不复可微。
:::

::: solution exr:hol-no-three
1. $|L_x y|^2 = |x|^2 |y|^2$ 对所有 $y$ 意味着 $\langle (L_x^{\mathsf T} L_x - |x|^2 I) y, y \rangle = 0$ 对所有 $y$。矩阵 $L_x^{\mathsf T} L_x - |x|^2 I$ 是对称的，而满足 $\langle By, y \rangle = 0$ 对所有 $y$ 成立的对称矩阵 $B$ 是 $0$，这由 $\langle B(y + y'), y + y' \rangle = 0$ 得出。
2. 由双线性性得 $L_{u + tv} = L_u + t L_v$，且 $|u + tv|^2 = 1 + t^2$。第1部分给出 $L_u^{\mathsf T} L_u + t (L_u^{\mathsf T} L_v + L_v^{\mathsf T} L_u) + t^2 L_v^{\mathsf T} L_v = (1 + t^2) I$。结合 $L_u^{\mathsf T} L_u = L_v^{\mathsf T} L_v = I$，对所有 $t$ 都剩下 $t(L_u^{\mathsf T} L_v + L_v^{\mathsf T} L_u) = 0$。
3. 由第2部分得 $A^{\mathsf T} = L_v^{\mathsf T} L_u = -A$。方阵 $L_u$ 满足 $L_u^{\mathsf T} L_u = I$，所以它是正交矩阵，且 $L_u L_u^{\mathsf T} = I$ 也成立。于是 $A^{\mathsf T} A = L_v^{\mathsf T} L_u L_u^{\mathsf T} L_v = L_v^{\mathsf T} L_v = I$。所以 $A^2 = -A^{\mathsf T} A = -I$。
4. $(\det A)^2 = \det(-I) = (-1)^3 = -1$，这对实数 $\det A$ 是不可能的。在 $\mathbb{R}^2$ 中得到 $\det(-I) = 1$，这并无矛盾：对 $u = 1$ 和 $v = i$，矩阵 $A$ 是旋转 $\pi/2$ 的旋转，即乘以 $i$。
:::

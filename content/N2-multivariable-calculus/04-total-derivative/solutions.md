---
title: 答案与解法
---

## 自我检测

::: answer chk:tot-partial
$f_x = e^x \cos y$和$f_y = -e^x \sin y$。对于方向导数，代入$\varphi(t) = f(t\cos\theta, t\sin\theta) = e^{t\cos\theta} \cos(t\sin\theta)$。然后$\varphi'(t) = \cos\theta \, e^{t\cos\theta} \cos(t\sin\theta) - \sin\theta \, e^{t\cos\theta} \sin(t\sin\theta)$，因此$D_{\mathbf{u}} f(0, 0) = \varphi'(0) = \cos\theta$。
:::

::: answer chk:tot-not-enough
对于$\mathbf{u} = (1, -1)$我们得到$u_1^2/u_2 = -1$，对于$\mathbf{u} = (2, 1)$我们得到$4/1 = 4$。在直线$y = 0$上，函数$g$在每一点都为0，因此它在这条直线上的限制是常数且连续的。函数$g$在$\mathbb{R}^2$上仍不在原点连续。
:::

::: answer chk:tot-derivative
$f(1 + h, 2 + k) - f(1, 2) = 2h + 4k + h^2 + k^2$. 当$T(h, k) = 2h + 4k$时，误差为$h^2 + k^2 = \lVert (h, k) \rVert^2$，除以$\lVert (h, k) \rVert$后趋于0。因此$Df(1, 2)(h, k) = 2h + 4k$。函数$g$在原点不连续，所以由@prop:differentiable-continuous-rn可知它在该点不可导。
:::

::: answer chk:tot-jacobian
矩阵的各行是$x + y$、$xy$和$e^x$的偏导数：$(1 \;\; 1)$、$(y \;\; x)$和$(e^x \;\; 0)$。在$(0, 1)$处，矩阵是
$$ \begin{pmatrix} 1 & 1 \\ 1 & 0 \\ 1 & 0 \end{pmatrix} . $$
:::

::: answer chk:tot-c1
$f_x = 2xy\cos(x^2 y) + e^{x - y}$和$f_y = x^2 \cos(x^2 y) - e^{x - y}$都在$\mathbb{R}^2$上连续，所以由@thm:c1-implies-differentiable，$f$属于$C^1$类，并且在每一点都可微。在原点处，$f_x = 1$，$f_y = -1$，所以$Df(0, 0)(h, k) = h - k$。
:::

::: answer chk:tot-gradient
$\nabla f = (2x, 4y)$在$(1, 0.5)$处的值为$(2, 2)$。最陡上升方向是$(1, 1)/\sqrt{2}$，最大变化率是$\lVert (2, 2) \rVert = 2\sqrt{2}$。由于$f(1, 0.5) = 1.5$，切平面是$z = 1.5 + 2(x - 1) + 2(y - 0.5)$，即$z = 2x + 2y - 1.5$。
:::

## 练习题

::: solution exr:tot-partial-practice
1. $f_x = 3x^2 y^2 - 4y$ 和 $f_y = 2x^3 y - 4x + 5y^4$。
2. 由N1的链式法则，$f_x = \dfrac{1}{1 + y^2/x^2} \cdot \Big(-\dfrac{y}{x^2}\Big) = -\dfrac{y}{x^2 + y^2}$和$f_y = \dfrac{1}{1 + y^2/x^2} \cdot \dfrac{1}{x} = \dfrac{x}{x^2 + y^2}$。
3. $\partial_1 f = 2xz \, e^{x^2 + y^2}$，$\partial_2 f = 2yz \, e^{x^2 + y^2}$和$\partial_3 f = e^{x^2 + y^2}$。
4. $f(\mathbf{x}) = c_1 x_1 + \dots + c_n x_n$，所以在每一点处都有$\partial_i f = c_i$。
:::

::: solution exr:tot-gradient-practice
1. $f_x = 2xy + 1/(x + y)$ 和 $f_y = x^2 + 1/(x + y)$，所以 $\nabla f(1, 1) = (5/2, \, 3/2)$。
2. $\nabla f = (y + z, \, x + z, \, x + y) = (5, 4, 3)$在$(1, 2, 3)$处。该函数是多项式，因此可导，且@prop:directional-from-gradient适用于单位向量$\mathbf{u} = (1, 1, 1)/\sqrt{3}$。速率是$(5 + 4 + 3)/\sqrt{3} = 4\sqrt{3}$。
3. $\nabla f = (3x^2 - 3, \, 2y)$在$(1, 0)$和$(-1, 0)$处恰好等于$\mathbf{0}$。
:::

::: solution exr:tot-tangent-plane-practice
1. $f(2, 1) = 3$、$f_x = 2x = 4$和$f_y = -2y = -2$。平面是$z = 3 + 4(x - 2) - 2(y - 1)$。
2. $f(0, \pi/2) = 1$、$f_x = e^x \sin y = 1$和$f_y = e^x \cos y = 0$。平面是$z = 1 + x$。
3. $f_x = y$和$f_y = x$，所以平面是$z = ab + b(x - a) + a(y - b) = bx + ay - ab$。在$(0, 0)$处，它是$z = 0$。图形与该平面的交点为$xy = 0$，即$x$轴与$y$轴的并集。
:::

::: solution exr:tot-jacobian-practice
1. $J_{\mathbf{f}} = \begin{pmatrix} 2x & -2y \\ 2y & 2x \end{pmatrix}$，行列式为$4x^2 + 4y^2$。
2. $J_{\mathbf{f}} = \begin{pmatrix} 1 & 2 & 3 \\ yz & xz & xy \end{pmatrix}$.
3. $J_{\mathbf{f}}(t)$是$(-\sin t, \, \cos t, \, 1)$列，即螺线的速度。
:::

::: solution exr:tot-polar-spherical
1. 由@ex:tot-polar-jacobian可知，
$$ J_{\mathbf{P}}(2, \pi/3) = \begin{pmatrix} 1/2 & -\sqrt{3} \\ \sqrt{3}/2 & 1 \end{pmatrix} , \qquad \mathbf{P}(2, \pi/3) = (1, \sqrt{3}) . $$
由$\mathbf{h} = (0.01, 0.02)$得$J_{\mathbf{P}}\mathbf{h} \approx (-0.02964, \, 0.02866)$，因此$\mathbf{P}(2.01, \pi/3 + 0.02) \approx (0.97036, \, 1.76071)$。真值为$(0.96999, \, 1.76046)$。
2. $J_{\mathbf{S}}$的列是相对于$\rho$、$\varphi$和$\theta$的偏导数：
$$ \partial_\rho \mathbf{S} = (\sin\varphi\cos\theta, \, \sin\varphi\sin\theta, \, \cos\varphi) , \qquad \partial_\varphi \mathbf{S} = (\rho\cos\varphi\cos\theta, \, \rho\cos\varphi\sin\theta, \, -\rho\sin\varphi) , $$
$$ \partial_\theta \mathbf{S} = (-\rho\sin\varphi\sin\theta, \, \rho\sin\varphi\cos\theta, \, 0) . $$
我们沿第三行展开行列式 $(\cos\varphi, \, -\rho\sin\varphi, \, 0)$。第一个元素的余子式是 $\rho^2 \cos\varphi \sin\varphi (\cos^2\theta + \sin^2\theta) = \rho^2 \cos\varphi\sin\varphi$，第二个元素的余子式是 $\rho \sin^2\varphi$。因此，行列式为 $\cos\varphi \cdot \rho^2 \cos\varphi\sin\varphi + \rho\sin\varphi \cdot \rho\sin^2\varphi = \rho^2 \sin\varphi$。
3. $\partial_\rho \mathbf{S} \cdot \partial_\varphi \mathbf{S} = \rho\sin\varphi\cos\varphi - \rho\cos\varphi\sin\varphi = 0$，另外两个点积以相同方式为零，因为$\sin\theta\cos\theta$中的项相互抵消。长度分别为 1、$\rho$和$\rho|\sin\varphi|$。它们的乘积$\rho^2 \sin\varphi$是$0 \le \varphi \le \pi$的行列式的绝对值，正如正交列所必须的那样。
:::

::: solution exr:tot-differentiable-not-c1
1. $|f(\mathbf{h})| \le \lVert \mathbf{h} \rVert^2$，所以$|f(\mathbf{h}) - f(\mathbf{0}) - 0| / \lVert \mathbf{h} \rVert \le \lVert \mathbf{h} \rVert \to 0$。因此@eq:tot-derivative在$T = 0$时成立。
2. 写出$r = \sqrt{x^2 + y^2}$，使得$\partial r / \partial x = x/r$成立。接着
$$ f_x(x, y) = 2x \sin(1/r) + r^2 \cos(1/r) \cdot \Big(-\frac{1}{r^2}\Big) \cdot \frac{x}{r} = 2x\sin(1/r) - \frac{x}{r}\cos(1/r) . $$
对于$x > 0$和$y = 0$，这是$2x\sin(1/x) - \cos(1/x)$。在$x = 1/(2k\pi)$处，它是$-1$，在$x = 1/((2k + 1)\pi)$处，它是$1$。两个序列都趋于0，所以当$x \to 0^+$时，$f_x(x, 0)$没有极限。
3. 在开集 $\mathbb{R}^2 \setminus \{\mathbf{0}\}$ 上，两个偏导数都连续，由第2部分的公式以及 $f_y$ 的相同公式可知。因此，由 @thm:c1-implies-differentiable 可知 $f$ 在该处可微，且由第1部分可知在 $\mathbf{0}$ 处也可微。由第2部分可知函数 $f_x$ 在 $\mathbf{0}$ 处不连续，因此 $f$ 在 $\mathbb{R}^2$ 上不属于 $C^1$ 类。
:::

::: solution exr:tot-square-root
1. 在两个坐标轴上$f = 0$，因此原点处的差商为0，且$f_x(0, 0) = f_y(0, 0) = 0$。由于$|xy| \le (x^2 + y^2)/2$，我们有$f(x, y) \le \lVert (x, y) \rVert / \sqrt{2}$，它趋于0。
2. 如果$f$在原点可微，则$Df(0, 0) = 0$由@thm:jacobian-represents-derivative可知，且$f(\mathbf{h}) / \lVert \mathbf{h} \rVert$会趋于0。当$t \ne 0$时，取$\mathbf{h} = (t, t)$，得到$f(\mathbf{h}) = |t|$和$\lVert \mathbf{h} \rVert = \sqrt{2}\,|t|$。对每个$t$，商都是$1/\sqrt{2}$，所以它不趋于0。
:::

::: solution exr:tot-norm-derivative
1. 在开集$\mathbb{R}^n \setminus \{\mathbf{0}\}$上，有$f = (x_1^2 + \dots + x_n^2)^{1/2}$，且由N1的链式法则得$\partial_i f(\mathbf{x}) = x_i / \lVert \mathbf{x} \rVert$。这些函数在那里连续，因此$f$在每个$\mathbf{a} \ne \mathbf{0}$处可微，且其导数为$\nabla f(\mathbf{a}) = \mathbf{a} / \lVert \mathbf{a} \rVert$。
2. $\big(f(t\mathbf{e}_i) - f(\mathbf{0})\big)/t = |t|/t$，对于$1$而言是$t > 0$，对于$-1$而言是$t < 0$。它没有极限，所以$\partial_i f(\mathbf{0})$不存在，且由@thm:jacobian-represents-derivative可知$f$在$\mathbf{0}$处不可导。
3. 梯度是从原点指向$\mathbf{a}$的单位向量。因此，$f$从原点沿直线向外增长最快，增长率为1。对于$c > 0$，等值面$\{f = c\}$是以原点为球心、半径为$c$的球面，梯度与这些球面垂直。
:::

::: solution exr:tot-product-rule
由@eq:tot-remainder，$f(\mathbf{a} + \mathbf{h}) = A + B + C$且$g(\mathbf{a} + \mathbf{h}) = A' + B' + C'$，其中$A = f(\mathbf{a})$，$B = Df(\mathbf{a})\mathbf{h}$，$C = \lVert \mathbf{h} \rVert \varepsilon_1(\mathbf{h})$，$A'$，$B'$，$C'$；对于$g$，各项相同。乘积为$AA' + (AB' + BA') + R$，其中
$$ R = BB' + AC' + CA' + BC' + CB' + CC' . $$
映射$\mathbf{h} \mapsto AB' + BA'$是线性的。我们证明$R / \lVert \mathbf{h} \rVert \to 0$。由算子范数，$|B| \le \lVert Df(\mathbf{a}) \rVert \, \lVert \mathbf{h} \rVert$且$|B'| \le \lVert Dg(\mathbf{a}) \rVert \, \lVert \mathbf{h} \rVert$。所以$|BB'| / \lVert \mathbf{h} \rVert \le \lVert Df(\mathbf{a}) \rVert \, \lVert Dg(\mathbf{a}) \rVert \, \lVert \mathbf{h} \rVert \to 0$。接着，$AC' / \lVert \mathbf{h} \rVert = f(\mathbf{a}) \varepsilon_2(\mathbf{h}) \to 0$，$CA'$同理。每个$BC'$$CB'$$CC'$都等于$\lVert \mathbf{h} \rVert$乘以一个有界因子，再乘以$\varepsilon_1$或$\varepsilon_2$，同样的论证适用。由此得到$D(fg)(\mathbf{a})$的公式。它的矩阵是$f(\mathbf{a}) J_g(\mathbf{a}) + g(\mathbf{a}) J_f(\mathbf{a})$，由此得到梯度的公式。
:::

::: solution exr:tot-product-lean
Mathlib 包含投影的导数，`hasFDerivAt_fst`和`hasFDerivAt_snd`，以及乘积法则`HasFDerivAt.mul`。对于$c = \mathrm{fst}$和$d = \mathrm{snd}$，乘积法则给出导数$c(\mathbf{p}) \, d' + d(\mathbf{p}) \, c' = p_1 \, \mathrm{snd} + p_2 \, \mathrm{fst}$：

```lean
example (p : ℝ × ℝ) :
    HasFDerivAt (fun q : ℝ × ℝ => q.1 * q.2)
      (p.1 • ContinuousLinearMap.snd ℝ ℝ ℝ + p.2 • ContinuousLinearMap.fst ℝ ℝ ℝ) p :=
  hasFDerivAt_fst.mul hasFDerivAt_snd

example (p h : ℝ × ℝ) :
    (p.1 • ContinuousLinearMap.snd ℝ ℝ ℝ + p.2 • ContinuousLinearMap.fst ℝ ℝ ℝ) h
      = p.1 * h.2 + p.2 * h.1 := by
  simp
```

第二个陈述展开连续线性映射的和与数乘，`simp`借助`add_apply`、`smul_apply`、`fst`、`snd`的引理做到了这一点。结果$p_1 k + p_2 h$是@ex:tot-derivative-examples的导数。这个映射的矩阵是行$(p_2 \;\; p_1)$；对于`Fin n → ℝ`之间的映射，Mathlib 用`LinearMap.toMatrix'`计算这类矩阵。
:::

::: hint exr:tot-weaker-c1
写出$f(a + h, b + k) - f(a, b) = \big[f(a + h, b + k) - f(a + h, b)\big] + \big[f(a + h, b) - f(a, b)\big]$。第一个括号中只有$y$变化，所以由中值定理得到$k \, f_y(a + h, b + \theta k)$，其中$0 < \theta < 1$；$f_y$在$(a, b)$处的连续性控制着$f_y(a + h, b + \theta k) - f_y(a, b)$。由@prop:linear-approximation，第二个括号是$h f_x(a, b) + h \, \varepsilon(h)$。把两个误差相加，再除以$\lVert (h, k) \rVert$。
:::

::: hint exr:tot-gradient-level
1. 令$\mathbf{k}(t) = \boldsymbol{\gamma}(t) - \mathbf{a}$。由@eq:tot-remainder，有$f(\boldsymbol{\gamma}(t)) - f(\mathbf{a}) = \nabla f(\mathbf{a}) \cdot \mathbf{k}(t) + \lVert \mathbf{k}(t) \rVert \, \varepsilon(\mathbf{k}(t))$；当$\mathbf{k}(t) = \mathbf{0}$时也成立，因为$\varepsilon(\mathbf{0}) = 0$。除以$t$。商$\mathbf{k}(t)/t$趋于$\boldsymbol{\gamma}'(0)$，所以$\lVert \mathbf{k}(t) \rVert / |t|$有界，且$\varepsilon(\mathbf{k}(t)) \to 0$，因为$\mathbf{k}(t) \to \mathbf{0}$。
2. 函数$t \mapsto f(\boldsymbol{\gamma}(t))$是常数函数。
3. $f(\cos t, \sin(t)/\sqrt{2}) = \cos^2 t + \sin^2 t = 1$。在$t = 0$处，点为$(1, 0)$，$\nabla f = (2, 0)$，$\boldsymbol{\gamma}'(0) = (0, 1/\sqrt{2})$。
:::

::: hint exr:tot-mean-value
1. $\varphi$在$t$处的差商等于$f$在$\mathbf{x} + t(\mathbf{y} - \mathbf{x})$处沿向量$\mathbf{y} - \mathbf{x}$的差商。使用@prop:directional-from-gradient。
2. 对$\varphi$在$[0, 1]$上应用中值定理，然后应用柯西-施瓦茨不等式。
3. 角$\theta \in (-\pi, \pi)$的梯度为$(-y, x)/(x^2 + y^2)$，它在环面上的范数为$1/\lVert \mathbf{x} \rVert \le 1$。比较当$\varepsilon > 0$很小时的各点$(-1.5, \pm\varepsilon)$。
:::

::: hint exr:tot-zero-gradient
在每个位于$U$内的球内，函数$f$是常数，由@exr:tot-mean-value与$M = 0$可知。对于从$\mathbf{x}$到$\mathbf{y}$的路径$\boldsymbol{\gamma} \colon [0, 1] \to U$，令$s$为满足$f(\boldsymbol{\gamma}(u)) = f(\mathbf{x})$对所有$u \in [0, t]$成立的$t$的上确界。用围绕$\boldsymbol{\gamma}(s)$的球以及$\boldsymbol{\gamma}$的连续性，证明$s = 1$，且上确界可以取到。
:::

::: hint exr:tot-frechet-example
1. $|x^3 y| = |x| \cdot |x^2 y| \le |x| \, (x^4 + y^2)/2$.
2. 对于$u_2 \ne 0$，差商是$t u_1^3 u_2 / (t^2 u_1^4 + u_2^2)$。
3. 由@prop:tot-directional-linear可知，唯一候选解为$Df(\mathbf{0}) = 0$。在抛物线$\mathbf{h} = (x, x^2)$上检验商式$f(\mathbf{h}) / \lVert \mathbf{h} \rVert$，其中$f = x/2$。
:::

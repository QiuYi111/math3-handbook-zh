---
title: 练习
---

::: exercise exr:tot-partial-practice {level=1}
求每个函数的所有偏导数。

1. $f(x, y) = x^3 y^2 - 4xy + y^5$.
2. $f(x, y) = \arctan(y/x)$对于$x > 0$。
3. $f(x, y, z) = z \, e^{x^2 + y^2}$.
4. $f(\mathbf{x}) = \mathbf{c} \cdot \mathbf{x}$ 在 $\mathbb{R}^n$ 上，对于一个固定的向量 $\mathbf{c}$。
:::

::: exercise exr:tot-gradient-practice {level=1}
1. 求$\nabla f(1, 1)$，其中$f(x, y) = x^2 y + \ln(x + y)$。
2. 求函数$f(x, y, z) = xy + yz + zx$在点$(1, 2, 3)$沿向量$(1, 1, 1)$方向的方向导数，以单位距离的变化率计。
3. 在平面的哪些点上，函数$f(x, y) = x^3 - 3x + y^2$的梯度等于$\mathbf{0}$？
:::

::: exercise exr:tot-tangent-plane-practice {level=1}
求函数$f$的图像在点$(a, b)$处的切平面。

1. $f(x, y) = x^2 - y^2$在$(a, b) = (2, 1)$。
2. $f(x, y) = e^{x} \sin y$在$(a, b) = (0, \pi/2)$。
3. $f(x, y) = xy$ 在一般点 $(a, b)$。证明在 $(0, 0)$ 处的切平面是平面 $z = 0$，且该平面与图形相交于两条直线。
:::

::: exercise exr:tot-jacobian-practice {level=1}
求每个映射的雅可比矩阵，当其为方阵时，求其行列式。

1. $\mathbf{f}(x, y) = (x^2 - y^2, \; 2xy)$.
2. $\mathbf{f}(x, y, z) = (x + 2y + 3z, \; xyz)$.
3. $\mathbf{f}(t) = (\cos t, \; \sin t, \; t)$.
:::

::: exercise exr:tot-polar-spherical {level=2}
1. 求极坐标映射$\mathbf{P}(r, \theta) = (r\cos\theta, r\sin\theta)$在$(2, \pi/3)$处的雅可比矩阵，并用它来估计$\mathbf{P}(2.01, \pi/3 + 0.02)$。
2. 球面映射是$\mathbf{S}(\rho, \varphi, \theta) = (\rho\sin\varphi\cos\theta, \; \rho\sin\varphi\sin\theta, \; \rho\cos\varphi)$。求它的雅可比矩阵，并证明其行列式为$\rho^2 \sin\varphi$。
3. 证明$J_{\mathbf{S}}$的三个列向量两两正交，并求出它们的长度。
:::

::: exercise exr:tot-differentiable-not-c1 {level=2}
设$f(\mathbf{x}) = \lVert \mathbf{x} \rVert^2 \sin(1/\lVert \mathbf{x} \rVert)$对$\mathbb{R}^2$中的$\mathbf{x} \ne \mathbf{0}$成立，并设$f(\mathbf{0}) = 0$，如@pit:tot-c1-not-necessary所示。

1. 证明$f$在$\mathbf{0}$处可导，导数为$Df(\mathbf{0}) = 0$。
2. 计算$f_x(x, y)$，其中$(x, y) \ne (0, 0)$，并证明$f_x(x, 0)$在$x \to 0$时没有极限。
3. 证明函数$f$在$\mathbb{R}^2$的每一点可导，但在$\mathbb{R}^2$上不属于类$C^1$。
:::

::: exercise exr:tot-square-root {level=2}
设 $f(x, y) = \sqrt{|xy|}$。

1. 证明$f_x(0, 0) = f_y(0, 0) = 0$，且$f$在原点连续。
2. 证明$f$在原点不可导。观察点$(t, t)$。
:::

::: exercise exr:tot-norm-derivative {level=2}
设$f(\mathbf{x}) = \lVert \mathbf{x} \rVert$在$\mathbb{R}^n$上。

1. 证明$f$在每个点$\mathbf{a} \ne \mathbf{0}$处可微，且$\nabla f(\mathbf{a}) = \mathbf{a} / \lVert \mathbf{a} \rVert$。用@thm:c1-implies-differentiable。
2. 证明$f$在$\mathbf{0}$处没有偏导数，因此它在该点不可微。
3. 用语言描述$f$在$\mathbf{a} \ne \mathbf{0}$处的最陡上升方向，以及$f$的等值集。
:::

::: exercise exr:tot-product-rule {level=2}
设$f, g \colon U \to \mathbb{R}$在$\mathbf{a}$处可微。由@def:total-derivative证明$fg$在$\mathbf{a}$处可微，且其导数为
$$ D(fg)(\mathbf{a})\mathbf{h} = f(\mathbf{a}) \, Dg(\mathbf{a})\mathbf{h} + g(\mathbf{a}) \, Df(\mathbf{a})\mathbf{h} , \qquad \nabla(fg)(\mathbf{a}) = f(\mathbf{a}) \nabla g(\mathbf{a}) + g(\mathbf{a}) \nabla f(\mathbf{a}) . $$
:::

::: exercise exr:tot-product-lean {level=2 lean=true}
在 Mathlib 中，`HasFDerivAt f f' p`指出 `f`在 `p`处有全导数 `f'`，其中 `f'`是连续线性映射。将平面视为乘积类型 `ℝ × ℝ`，其投影为 `ContinuousLinearMap.fst ℝ ℝ ℝ`和 `ContinuousLinearMap.snd ℝ ℝ ℝ`。在 Lean 中证明 $f(x, y) = xy$在 $\mathbf{p} = (p_1, p_2)$处的导数为 $p_1 \, \mathrm{snd} + p_2 \, \mathrm{fst}$。然后证明该映射将 $(h, k)$映射到 $p_1 k + p_2 h$，如 @ex:tot-derivative-examples所示。
:::

::: lean exr:tot-product-lean
:::

::: exercise exr:tot-weaker-c1 {level=3}
设$f \colon U \to \mathbb{R}$，其中$U \subseteq \mathbb{R}^2$是开集，并设$\mathbf{a} \in U$。假设$f_x$在$\mathbf{a}$处存在，且$f_y$在$\mathbf{a}$的一个邻域球内存在，并在$\mathbf{a}$处连续。证明$f$在$\mathbf{a}$处可微。所以一个偏导数根本不需要连续。
:::

::: exercise exr:tot-gradient-level {level=3}
设$f \colon U \to \mathbb{R}$在$\mathbf{a}$处可微，又设$\boldsymbol{\gamma} \colon (-\delta, \delta) \to U$是一条曲线，满足$\boldsymbol{\gamma}(0) = \mathbf{a}$，且在0处可微。

1. 由@eq:tot-remainder证明$t \mapsto f(\boldsymbol{\gamma}(t))$在$t = 0$处的导数为$\nabla f(\mathbf{a}) \cdot \boldsymbol{\gamma}'(0)$。对情形$\boldsymbol{\gamma}(t) = \mathbf{a}$要小心处理。
2. 可得，若 $\boldsymbol{\gamma}$ 在水平集 $\{f = c\}$ 上运行，则 $\nabla f(\mathbf{a})$ 与 $\boldsymbol{\gamma}'(0)$ 正交。
3. 检查$f(x, y) = x^2 + 2y^2$和曲线$(\cos t, \sin(t)/\sqrt{2})$。
:::

::: exercise exr:tot-mean-value {level=3}
设$U$为开集且凸集，且$f \colon U \to \mathbb{R}$在$U$上可微，且对所有$\mathbf{x} \in U$有$\lVert \nabla f(\mathbf{x}) \rVert \le M$。

1. 对于$\mathbf{x}, \mathbf{y} \in U$，将$\varphi(t) = f(\mathbf{x} + t(\mathbf{y} - \mathbf{x}))$代入$t \in [0, 1]$。证明$\varphi'(t) = \nabla f(\mathbf{x} + t(\mathbf{y} - \mathbf{x})) \cdot (\mathbf{y} - \mathbf{x})$。
2. 证明 $|f(\mathbf{y}) - f(\mathbf{x})| \le M \lVert \mathbf{y} - \mathbf{x} \rVert$。
3. 以一个例子说明，当$U$不是凸集时，结论可能不成立。在环域$1 < \lVert \mathbf{x} \rVert < 2$上，考虑极坐标中的角度$\theta$，并去掉负$x$轴上的点。
:::

::: exercise exr:tot-zero-gradient {level=3}
设$U$是开集且路径连通，设$f \colon U \to \mathbb{R}$在$U$上可微且$\nabla f = \mathbf{0}$成立。证明$f$在$U$上为常数。在小球上使用@exr:tot-mean-value，并利用两点间的路径以及$[0, 1]$的紧致性。
:::

::: exercise exr:tot-frechet-example {level=4 source=frechet1912}
设 $f(x, y) = x^3 y / (x^4 + y^2)$ 对于 $(x, y) \ne (0, 0)$ 和 $f(0, 0) = 0$。

1. 证明$f$在原点连续。
2. 证明对每个$\mathbf{u}$都有$D_{\mathbf{u}} f(0, 0) = 0$。因此$\mathbf{u} \mapsto D_{\mathbf{u}} f(0, 0)$存在且是线性的。
3. 证明$f$在原点不可导。

方向导数存在且关于方向线性依赖的映射称为盖托可微的。这个例子表明，即使函数连续，盖托可微性也弱于全导数。弗雷歇在1912年的论文中，将由偏导数构成的微分与按@sec:tot-derivative给出的定义进行了比较[@frechet1912]。
:::

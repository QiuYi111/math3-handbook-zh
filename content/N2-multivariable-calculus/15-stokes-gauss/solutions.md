---
title: 答案与解法
---

## 自我检测

::: answer chk:sg-curl-div
1. $\operatorname{curl} \mathbf{F} = (x - x, \ y - y, \ z - z) = \mathbf{0}$和$\operatorname{div} \mathbf{F} = 0$。事实上$\mathbf{F} = \nabla(xyz)$。对于$\mathbf{G}$，我们得到$\operatorname{curl} \mathbf{G} = (0 - 0, \ 0 - 0, \ -2y - 0) = (0, 0, -2y)$和$\operatorname{div} \mathbf{G} = 2x - 2x + 1 = 1$。
2. 当$F_1 = F_2 = 0$且$F_3 = f$时，由@eq:sg-curl得到$(f_y - 0, \ 0 - f_x, \ 0 - 0) = (f_y, -f_x, 0)$。它与$\nabla f = (f_x, f_y, 0)$的点积是$f_y f_x - f_x f_y = 0$。
:::

::: answer chk:sg-stokes-patch
1. 由$\operatorname{curl} \mathbf{F} = (0, 0, 2)$和$\mathbf{r}_\varphi \times \mathbf{r}_\theta = \sin\varphi \, \mathbf{r}$，得通量为$\int_0^{2\pi} \int_0^{\pi/2} 2 \cos\varphi \sin\varphi \, d\varphi \, d\theta = 2\pi$。边$\varphi = 0$映射到北极，那里$\mathbf{r}_\theta = \mathbf{0}$，所以贡献为0。边$\theta = 0$和$\theta = 2\pi$映射到同一条经线的同一半，但方向相反，所以相互抵消。边$\varphi = \pi/2$是赤道，沿$\theta$增大的方向走，那里有$\oint -y \, dx + x \, dy = 2\pi$。
2. $\mathbf{r}_u = (0, 1, 0)$ 和 $\mathbf{r}_v = (1, 0, 0)$，所以 $\mathbf{r}_u \times \mathbf{r}_v = (0, 0, -1)$。正方形的边界依次经过 $(0, 0, 0)$、$(0, 1, 0)$、$(1, 1, 0)$ 和 $(1, 0, 0)$，从上方看是顺时针方向。从下方看，也就是从法向量的端点看，则是逆时针方向，符合右手定则。
:::

::: answer chk:sg-stokes-surface
1. 罐子是一个封闭曲面，所以对于每个属于 $C^1$ 类的场，@eq:sg-closed-curl 都给出 0。不必计算这个场。
2. 在$(1, 0, 0)$处，法向量为$\mathbf{e}_1$。在下底面圆上，表面位于其上方，因此$\mathbf{e}_1 \times \mathbf{v}$必须指向向上，且$\mathbf{v} = \mathbf{e}_2$：从上方看，下底面圆呈逆时针方向。在上底面圆上，$\mathbf{e}_1 \times \mathbf{v}$必须指向向下，因此$\mathbf{v} = -\mathbf{e}_2$，且从上方看，上底面圆呈顺时针方向。
:::

::: answer chk:sg-gauss
1. $\operatorname{div} \mathbf{F} = y + z + x$，三个项在立方体上的积分都是 $1/2$，所以通量为 $3/2$。
2. 在平面 $x = 0$ 上，点满足 $x = 0$，法向量为 $-\mathbf{e}_1$，所以 $\mathbf{x} \cdot \mathbf{n} = -x = 0$。在平面 $y = 0$ 和 $z = 0$ 上的面也一样：位置向量就在该面内。在面 $x + y + z = 1$ 上，有 $\mathbf{n} = (1, 1, 1)/\sqrt{3}$ 和 $\mathbf{x} \cdot \mathbf{n} = 1/\sqrt{3}$。这个面是边长为 $\sqrt{2}$ 的等边三角形，面积为 $\sqrt{3}/2$。所以体积为 $\frac{1}{3} \cdot \frac{1}{\sqrt{3}} \cdot \frac{\sqrt{3}}{2} = \frac{1}{6}$。
:::

::: answer chk:sg-general
1. 用高斯定理：$\operatorname{div} \mathbf{F} = 3$，所以通量为 $3 \cdot \frac{4\pi}{3}(27 - 1) = 104\pi$。直接计算：在外球面上 $\mathbf{F} \cdot \mathbf{n} = 3$，面积为 $36\pi$，得 $108\pi$。在内球面上，$E$ 的外法向指向原点，所以 $\mathbf{F} \cdot \mathbf{n} = -1$，面积为 $4\pi$，得 $-4\pi$。总和为 $104\pi$。
2. 是的。原点不在盒子内，所以 $\mathbf{E}$ 在包含盒子的某个开集上属于 $C^1$ 类，并且在那里 $\operatorname{div} \mathbf{E} = 0$。@thm:gauss-box 给出通量为 0。
:::

::: answer chk:sg-applications
1. 立方体向外的总通量为 $4\pi q$，由 @prop:sg-gauss-law 得出。六个面全等，电荷在中心，所以每个面的通量相同，为 $4\pi q/6 = 2\pi q/3$。
2. $\operatorname{div} \mathbf{u} = 1 + 1 - 2 = 0$。当 $\rho$ 为常数时，连续性方程 @eq:sg-continuity 变成 $\rho \operatorname{div} \mathbf{u} = 0$，该式成立。所以是的。
:::

::: answer chk:sg-identities
1. $\operatorname{curl} \mathbf{F} = (0 - 2yz, \ 0 - z, \ 0 - x^2) = (-2yz, \ -z, \ -x^2)$。它的散度为 $0 + 0 + 0 = 0$。
2. $\operatorname{div} \mathbf{G} = 0 + 0 + 0 = 0$。公式给出 $A_1 = \int_0^z t \, dt - \int_0^y x \, ds = z^2/2 - xy$ 和 $A_2 = -\int_0^z y \, dt = -yz$。于是 $\operatorname{curl}(A_1, A_2, 0) = (0 + y, \ z - 0, \ 0 + x) = (y, z, x)$。
:::

## 练习题

::: solution exr:sg-compute
1. $\operatorname{curl} \mathbf{F} = (0 - y, \ 0 - z, \ 0 - x) = (-y, -z, -x)$ 和 $\operatorname{div} \mathbf{F} = y + z + x$。
2. $\operatorname{curl} \mathbf{F} = (0, \ 0, \ e^x \cos y - e^x \cos y) = \mathbf{0}$ 和 $\operatorname{div} \mathbf{F} = e^x \sin y - e^x \sin y + 1 = 1$。
3. $\boldsymbol{\omega} \times \mathbf{x} = (\omega_2 z - \omega_3 y, \ \omega_3 x - \omega_1 z, \ \omega_1 y - \omega_2 x)$。旋度的第一个分量是 $\partial_y(\omega_1 y - \omega_2 x) - \partial_z(\omega_3 x - \omega_1 z) = 2\omega_1$，另外两个分量同理，所以 $\operatorname{curl} \mathbf{F} = 2\boldsymbol{\omega}$。散度为 0，因为第 $i$ 个分量不含 $x_i$。对每个坐标轴，这都是 @ex:sg-rotation。
4. $\partial \rho / \partial x = x/\rho$，所以 $\partial_x (f(\rho) x) = f'(\rho) x^2/\rho + f(\rho)$。三个坐标上的和是 $\operatorname{div} \mathbf{F} = \rho f'(\rho) + 3 f(\rho)$。旋度的第一个分量是 $\partial_y(f z) - \partial_z(f y) = f' (yz - zy)/\rho = 0$，所以 $\operatorname{curl} \mathbf{F} = \mathbf{0}$。当 $\rho f' + 3f = 0$ 时，散度为 0。乘以 $\rho^2$：得到 $(\rho^3 f)' = 0$，所以 $f = c/\rho^3$，即逆平方场及其倍数。
:::

::: solution exr:sg-gauss-flux
1. $\operatorname{div} \mathbf{F} = 3(x^2 + y^2 + z^2)$。在球坐标下，球体上的积分为 $\int_0^1 3\rho^2 \cdot 4\pi \rho^2 \, d\rho = 12\pi/5$。
2. $\operatorname{div} \mathbf{F} = 3$且体积为6，所以通量是18。
3. $\operatorname{div} \mathbf{F} = 0 + 0 + 0 = 0$，所以通量为0。
4. $\operatorname{div} \mathbf{F} = 3$且体积为$2\pi$，所以通量为$6\pi$。
:::

::: solution exr:sg-stokes-plane
1. $(\mathbf{e}_2 - \mathbf{e}_1) \times (\mathbf{e}_3 - \mathbf{e}_2) = (-1, 1, 0) \times (0, -1, 1) = (1, 1, 1)$。沿这个向量看，边按逆时针方向绕行，所以 $\mathbf{n} = (1, 1, 1)/\sqrt{3}$。
2. $\operatorname{curl} \mathbf{F} = (1, 1, 1)$，所以 $\operatorname{curl} \mathbf{F} \cdot \mathbf{n} = \sqrt{3}$。三角形的面积是 $\sqrt{3}/2$，其环流为 $\sqrt{3} \cdot \sqrt{3}/2 = 3/2$。
3. 取 $\mathbf{r}(t) = (1 - t, \ t, \ 0)$ 得 $\mathbf{F} = (0, \ 1 - t, \ t)$ 和 $\mathbf{r}' = (-1, 1, 0)$，所以积分为 $\int_0^1 (1 - t) \, dt = 1/2$。映射 $(x, y, z) \mapsto (z, x, y)$ 把 $\mathbf{e}_1$ 映到 $\mathbf{e}_2$，把 $\mathbf{e}_2$ 映到 $\mathbf{e}_3$，把 $\mathbf{e}_3$ 映到 $\mathbf{e}_1$，并且 $\mathbf{F}$ 在该映射下不变。所以三条边的积分相同，总和为 $3/2$。
:::

::: solution exr:sg-orientation
1. 在 $(1, 0, 0)$ 处，外法向量是 $\mathbf{e}_1$，曲面位于下方，所以 $\mathbf{e}_1 \times \mathbf{v} = -\mathbf{e}_3$ 且 $\mathbf{v} = -\mathbf{e}_2$。圆周按顺时针方向走。
2. 在 $(1, 0, 0)$ 处，向量 $-\mathbf{e}_3 \times \mathbf{v}$ 必须指向中心，即 $-\mathbf{e}_1$。由此得 $\mathbf{v} = -\mathbf{e}_2$，圆周按顺时针方向走。
3. 外圈逆时针方向运行，内圈顺时针方向运行，如同第13章所述有孔区域的情况。
4. 法向量向上，边缘是高度为 1 的圆 $x^2 + y^2 = 1$。它按逆时针方向走。
:::

::: solution exr:sg-inverse-square
1. 原点不在球内，因此$\mathbf{E}$在球的邻域内属于$C^1$类，且在该处的散度为0。由@thm:gauss-general可知通量为0。
2. 立方体包含原点。由 @prop:sg-gauss-law 和一个电荷 $q = 1$，通量为 $4\pi$。由对称性，六个面平分，所以每个面得到 $2\pi/3$。
3. 在面 $z = 1$ 上，法向量是 $\mathbf{e}_3$，且 $\mathbf{E} \cdot \mathbf{n} = (x^2 + y^2 + 1)^{-3/2}$。所以由第 2 部分得 $\int_{-1}^{1} \int_{-1}^{1} (x^2 + y^2 + 1)^{-3/2} \, dx \, dy = 2\pi/3$。
4. 椭球包含原点，因此通量为$4\pi$，如同第2部分所述。
:::

::: solution exr:sg-hemisphere
1. $(0, 0, 1) \cdot \sin\varphi \, \mathbf{r} = \sin\varphi \cos\varphi$，且 $\int_0^{2\pi} \int_0^{\pi/2} \sin\varphi \cos\varphi \, d\varphi \, d\theta = 2\pi \cdot \frac{1}{2} = \pi$。
2. 在圆$\mathbf{r}(t) = (\cos t, \sin t, 0)$上，所以$\mathbf{F} = (0, \cos t, \cos t \sin t)$和$\mathbf{r}' = (-\sin t, \cos t, 0)$。积分是$\int_0^{2\pi} \cos^2 t \, dt = \pi$。
3. 在下半部分$\varphi$从$\pi/2$到$\pi$，并$\int_{\pi/2}^{\pi} \sin\varphi \cos\varphi \, d\varphi = -1/2$。通量为$-\pi$。这两部分构成一个单位球面，是一个闭合曲面，因此总和为0（由@eq:sg-closed-curl）。另一种观点：两个半部分对赤道诱导出的定向相反，因此两个线积分相互抵消。
:::

::: solution exr:sg-product-rules
1. 由乘积法则，$\partial_i(f F_i) = (\partial_i f) F_i + f \partial_i F_i$。对 $i$ 求和，得到第一条法则。$\operatorname{curl}(f\mathbf{F})$ 的第一个分量是
$$ \partial_y(f F_3) - \partial_z(f F_2) = (f_y F_3 - f_z F_2) + f(\partial_y F_3 - \partial_z F_2) , $$
它是 $\nabla f \times \mathbf{F} + f \operatorname{curl} \mathbf{F}$ 的第一个分量。其余分量同理可得。
2. 由$f = \rho^{-3}$得$\nabla f = -3\rho^{-4} \, \mathbf{x}/\rho = -3\rho^{-5} \mathbf{x}$，且$\operatorname{div} \mathbf{x} = 3$。所以$\operatorname{div}(\rho^{-3} \mathbf{x}) = -3\rho^{-5} \rho^2 + 3\rho^{-3} = 0$。
3. 将第一条规则应用于$\mathbf{F} = \nabla g$，并使用$\operatorname{div} \nabla g = \Delta g$。
:::

::: solution exr:sg-volume-flux
1. $\mathbf{r}_\varphi = (a \cos\varphi \cos\theta, \ b \cos\varphi \sin\theta, \ -c \sin\varphi)$ 和 $\mathbf{r}_\theta = (-a \sin\varphi \sin\theta, \ b \sin\varphi \cos\theta, \ 0)$。它们的叉积是 $(bc \sin^2\varphi \cos\theta, \ ac \sin^2\varphi \sin\theta, \ ab \sin\varphi \cos\varphi)$，指向 $E$ 的外侧。与 $\mathbf{r}$ 的点积是 $abc \sin^3\varphi + abc \sin\varphi \cos^2\varphi = abc \sin\varphi$。所以 $\operatorname{vol}(E) = \frac{1}{3} \int_0^{2\pi} \int_0^\pi abc \sin\varphi \, d\varphi \, d\theta = \frac{4}{3} \pi abc$。
2. 侧面是 $\mathbf{r}(s, \theta) = (s \cos\theta, \ s \sin\theta, \ s)$ 的像，且 $\mathbf{x} = s \, \mathbf{r}_s$ 与它相切。所以在那里 $\mathbf{x} \cdot \mathbf{n} = 0$。在上底面上 $\mathbf{n} = \mathbf{e}_3$ 和 $\mathbf{x} \cdot \mathbf{n} = h$，底面的面积为 $\pi h^2$。体积为 $\frac{1}{3} h \cdot \pi h^2 = \pi h^3/3$。
:::

::: solution exr:sg-box-compute
1. 通量一侧对每个 $m$ 给出 48。在 $x$ 为常数的面上，被积函数是 $F_1 = x^3$，为常数，其余面也一样，所以面上的中点法则没有误差。散度 $3x^2 + 3y^2 + 2z$ 不是常数，中点法则在宽度为 $h$ 的单元上对 $x^2$ 积分时，误差为 $h^3/12$。整个盒子累加后得到 $48 - 7.5/m^2$：47.7，47.925，47.98125 和 47.9953125。当 $m$ 加倍时，误差变为原来的四分之一。
2. 两边都趋向 $3(1 - \cos 1.5) - (e - e^{-1})(2 \sin 2 - \sin 3.5 - \sin 0.5) \approx -1.18428$。散度的积分约为 $-1.15778$、$-1.17763$、$-1.18262$、$-1.18386$，通量一侧的误差与它们大小相同。两个误差都按 $1/m^2$ 衰减。
3. 通量一侧趋向 $4\pi \approx 12.566$，但散度的积分接近 0，因为每个中点处的散度都是 0。这个场在原点处不属于 $C^1$ 类，所以 @thm:gauss-box 不适用。所有通量都来自原点处的点电荷，而任何中点都看不到它。
:::

## 提示

::: hint exr:sg-stokes-graph
1. 把 $\mathbf{r}(t) = (x(t), y(t), f(x(t), y(t)))$ 代入线积分，然后 $z' = f_x x' + f_y y'$。
2. 设 $p(x, y) = P + R_3 f_x$ 和 $q(x, y) = Q + R_3 f_y$。则 $q_x = Q_x + Q_z f_x + (R_{3,x} + R_{3,z} f_x) f_y + R_3 f_{yx}$，且 $p_y$ 就是把 $x$ 和 $y$ 互换后得到的式子。Schwarz 定理（@thm:schwarz）消去 $R_3 f_{xy}$。
3. 你应该得到 $q_x - p_y = -(R_{3,y} - Q_z) f_x - (P_z - R_{3,x}) f_y + (Q_x - P_y)$，即 $\operatorname{curl} \mathbf{F} \cdot (-f_x, -f_y, 1)$。
:::

::: hint exr:sg-gauss-graphs
1. 侧壁的法向量是$(\gamma_2', -\gamma_1', 0)$或其相反数，因此它的第三个分量为0。
2. 第三分量的 @thm:gauss-elementary 的证明只用到沿方向 $z$ 的描述。请结合第 1 部分的侧壁把它写出来。
3. $D$ 是单位圆盘。两边都等于 $\pi$：体积是 $\iint_D (2 - 2r^2) \, dA = \pi$，顶面给出 $\iint_D (2 - r^2) \, dA = 3\pi/2$，底面给出 $-\iint_D r^2 \, dA = -\pi/2$。
:::

::: hint exr:sg-green-identities
1. 将@thm:gauss-general应用于$f \nabla g$，并使用@exr:sg-product-rules的第3部分。
2. 在第一部分中交换 $f$ 和 $g$，然后相减。
3. 对 $g = f$ 使用第 1 部分。于是 $\iiint_E \lVert \nabla f \rVert^2 \, dV = 0$，所以在 $E$ 上有 $\nabla f = \mathbf{0}$，且 $f$ 在连通集 $E$ 上为常数。对两个调和函数，把这一结论用于它们的差。
:::

::: hint exr:sg-wire
1. 这是第13章（@eq:green-angle-field）的角度域，其第三个分量为0。
2. 取$\mathbf{r}(s, t) = \big( (1 + s(1 + \cos 3t)) \cos t, \ (1 + s(1 + \cos 3t)) \sin t, \ s \sin 3t \big)$。它到$z$轴的距离至少为1。
3. 在图像附近，旋度为 $\mathbf{0}$，所以通量为 0。矩形的边 $t = 0$ 和 $t = 2\pi$ 映到同一条曲线，只是方向相反。边 $s = 1$ 给出绕 $C$ 的环流，边 $s = 0$ 给出绕圆的环流的相反数。
:::

::: hint exr:sg-gauss-lean
取 `f x = ![F₁ x, F₂ x, F₃ x]`，其中 `f' x = fderiv ℝ f x`，坏集 `s = ∅`。则 `∑ i, f' x (e i) i` 是散度。连续性假设来自 `ContDiff.continuous`，可导性假设来自 `ContDiff.differentiable` 和 `DifferentiableAt.hasFDerivAt`，可积性来自 `ContinuousOn.integrableOn_Icc`。
:::

::: hint exr:sg-gauss-charge
1. 对固定的 $\mathbf{y} \in B$，$(\mathbf{x} - \mathbf{y})/\lVert \mathbf{x} - \mathbf{y} \rVert^3$ 从 $\partial W$ 流出的通量为 $4\pi$，由 @prop:sg-gauss-law 得出。被积函数在紧集 $\partial W \times B$ 上连续，所以可以交换积分顺序。
2. 在 $\mathbf{E}(T\mathbf{x})$ 的积分中代入 $\mathbf{y} = T\mathbf{z}$，并使用 $\lvert \det T \rvert = 1$ 和 $\rho(T\mathbf{z}) = \rho(\mathbf{z})$。然后用保持 $\mathbf{x}$ 不变的旋转：向量 $\mathbf{E}(\mathbf{x})$ 在所有这种旋转下都不变，所以它在过 $\mathbf{x}$ 的直线上。
3. 半径为 $r$ 的球面流出的通量为 $4\pi r^2 g(r)$。第 1 部分给出 $4\pi q$，所以 $g(r) = q/r^2$。
:::

---
title: 答案与解法
---

## 自我检测

::: answer chk:chain-rule
1. 由$g(\boldsymbol{\gamma}(t)) = t \cdot t^2 = t^3$可知，在1处的导数为3。用链式法则，$\nabla g(x, y) = (y, x)$，所以$\nabla g(1, 1) = (1, 1)$，且$\boldsymbol{\gamma}'(1) = (1, 2)$。点积是$1 + 2 = 3$。
2. $\mathbf{g}(\mathbf{b} + \mathbf{k})$在$\mathbf{k} = \mathbf{0}$处的公式给出$\mathbf{s}(\mathbf{0}) = \mathbf{0}$，因此不等式的两边都是0。
:::

::: answer chk:chain-matrices
1. $J_{\mathbf{f}}$是$2 \times 3$，$J_{\mathbf{g}}$是$4 \times 2$，且$J_{\mathbf{g} \circ \mathbf{f}}$是$4 \times 3$。
2. $J_{\mathbf{f}} = \begin{bmatrix} 2x & -2y \\ 2y & 2x \end{bmatrix}$，所以$\det J_{\mathbf{f}}(x, y) = 4(x^2 + y^2)$。由于$\mathbf{f}(1, 1) = (0, 2)$，由@eq:chain-det可得$\det J_{\mathbf{f} \circ \mathbf{f}}(1, 1) = \det J_{\mathbf{f}}(0, 2) \cdot \det J_{\mathbf{f}}(1, 1) = 16 \cdot 8 = 128$。
:::

::: answer chk:chain-classical
1. $\partial z / \partial s = y \cdot 2s + x \cdot 1 = 2s(s + t) + s^2$，在$(1, 1)$处它等于5。直接计算，$z = s^3 + s^2 t$，且$\partial z / \partial s = 3s^2 + 2st = 5$。
2. 设$F = x^3 + y^3 - 9$，我们有$F_x = 3x^2 = 3$，且在$(1, 2)$处$F_y = 3y^2 = 12$，所以斜率是$-3/12 = -1/4$。
:::

::: answer chk:chain-mvt
1. $D\mathbf{f}(x, y)(h, k) = (h \cos x, \ -\tfrac12 k \sin y)$，其范数的平方是$h^2 \cos^2 x + \tfrac14 k^2 \sin^2 y \le h^2 + k^2$。所以$\lVert D\mathbf{f}(x, y) \rVert \le 1$，又因$\mathbb{R}^2$是凸集，由@cor:chain-convex-lipschitz可得$\lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{y}) \rVert \le \lVert \mathbf{x} - \mathbf{y} \rVert$。
2. 点$\mathbf{a}$和点$\mathbf{b}$到原点的距离$r \approx 1.5008$相同。从$\mathbf{a}$出发，沿半径为$r$的圆逆时针走到$\mathbf{b}$。这段弧所对的圆心角为$2\pi - 0.067$，所以其长度约为$1.5008 \times 6.217 \approx 9.33$。
:::

::: answer chk:chain-homogeneous
1. $f(tx, ty) = \sqrt{t^4(x^4 + y^4)} = t^2 f(x, y)$，所以次数是2。在$(1, 1)$处，$f = \sqrt 2$，且$f_x = 2x^3 / \sqrt{x^4 + y^4} = \sqrt 2 = f_y$，所以$x f_x + y f_y = 2\sqrt 2 = 2f$。
2. 取$k = 0$时，@eq:chain-euler变为$\mathbf{x} \cdot \nabla f(\mathbf{x}) = 0$。$f$沿经过$\mathbf{x}$的射线的导数为0，这对该射线上的常值函数是必然的。
:::

::: answer chk:chain-coordinates
1. 对$(-1, \sqrt 3)$：$r = 2$，$\theta = 2\pi/3$。对$(0, 1, 1)$：$\rho = \sqrt 2$，$\cos\varphi = 1/\sqrt 2$，所以$\varphi = \pi/4$，且$\theta = \pi/2$。
2. $v = r\cos\theta$，所以$v_r = \cos\theta$，且$v_\theta = -r\sin\theta$。于是$v_r^2 + v_\theta^2 / r^2 = \cos^2\theta + \sin^2\theta = 1 = \lVert (1, 0) \rVert^2 = \lVert \nabla u \rVert^2$。
:::

## 练习题

::: solution exr:chain-practice
1. $\nabla f = (e^y, \ x e^y)$，$\boldsymbol{\gamma}(1) = (1, 1)$，$\boldsymbol{\gamma}'(1) = (2, 3)$。所以$(f \circ \boldsymbol{\gamma})'(1) = 2e + 3e = 5e$。直接计算，$f(\boldsymbol{\gamma}(t)) = t^2 e^{t^3}$，其导数为$(2t + 3t^4) e^{t^3}$，在$t = 1$处为$5e$。
2. $\mathbf{F}(1, 2) = (3, -1)$，$J_g(3, -1) = \begin{bmatrix} 2u & -2v \end{bmatrix} = \begin{bmatrix} 6 & 2 \end{bmatrix}$。取$J_{\mathbf{F}} = \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$时，乘积为$\begin{bmatrix} 8 & 4 \end{bmatrix}$。直接计算，$g(\mathbf{F}(x, y)) = (x + y)^2 - (x - y)^2 = 4xy$，它在$(1, 2)$处的梯度为$(4y, 4x) = (8, 4)$。
:::

::: solution exr:chain-jacobian-practice
$\mathbf{f}(1, 1) = (1, 2)$。这些矩阵是
$$ J_{\mathbf{g}}(1, 2) J_{\mathbf{f}}(1, 1) = \begin{bmatrix} 1 & 1 \\ v & u \\ 0 & 2v \end{bmatrix} \begin{bmatrix} y & x \\ 2x & 1 \end{bmatrix} = \begin{bmatrix} 1 & 1 \\ 2 & 1 \\ 0 & 4 \end{bmatrix} \begin{bmatrix} 1 & 1 \\ 2 & 1 \end{bmatrix} = \begin{bmatrix} 3 & 2 \\ 4 & 3 \\ 8 & 4 \end{bmatrix} , $$
大小分别为$3 \times 2$、$2 \times 2$、$3 \times 2$。作为检验，$\mathbf{g}(\mathbf{f}(x, y)) = \big( xy + x^2 + y, \ x^3 y + x y^2, \ (x^2 + y)^2 \big)$在$(1, 1)$处的三个偏导数分别是$(3, 2)$、$(4, 3)$和$(8, 4)$。
:::

::: solution exr:chain-tree-practice
树的最上方是$z$，下面是$x$和$y$，而$x$和$y$下面各有$s$和$t$。在$(s, t) = (0, \pi/2)$处，$x = 0$，$y = \pi/2$，所以$z_x = e^x \sin y = 1$，$z_y = e^x \cos y = 0$。取$x_s = t$，$x_t = s$，$y_s = y_t = 1$，
$$ \frac{\partial z}{\partial s} = 1 \cdot \frac{\pi}{2} + 0 \cdot 1 = \frac{\pi}{2}, \qquad \frac{\partial z}{\partial t} = 1 \cdot 0 + 0 \cdot 1 = 0 . $$
:::

::: solution exr:chain-homogeneous-practice
1. 次数为3。$x(2xy) + y(x^2 - 12y^2) = 3x^2 y - 12 y^3 = 3f$。
2. 次数为3。梯度是$3(x^2 + y^2 + z^2)^{1/2} (x, y, z)$，它与$(x, y, z)$的点积是$3(x^2 + y^2 + z^2)^{3/2} = 3f$。
3. 次数为0。$f_x = 2y/(x + y)^2$，$f_y = -2x/(x + y)^2$，所以$x f_x + y f_y = 0$。
4. 不是齐次函数：在$y$轴上，$f(0, t) = t$随$t^1$增长；在$x$轴上，$f(t, 0) = t^2$随$t^2$增长。
:::

::: solution exr:chain-coordinates-practice
1. 柱坐标系：$r = \sqrt 2$，$\theta = \pi/4$，$z = \sqrt 2$。球坐标系：$\rho = \sqrt{1 + 1 + 2} = 2$，$\cos\varphi = \sqrt 2 / 2$，所以$\varphi = \pi/4$，且$\theta = \pi/4$。
2. $\big( 2 \sin\tfrac{\pi}{3} \cos\tfrac{\pi}{2}, \ 2 \sin\tfrac{\pi}{3} \sin\tfrac{\pi}{2}, \ 2 \cos\tfrac{\pi}{3} \big) = (0, \sqrt 3, 1)$.
3. 最后一行是$(0, 0, 1)$，所以行列式是$1 \cdot \det \begin{bmatrix} \cos\theta & -r\sin\theta \\ \sin\theta & r\cos\theta \end{bmatrix} = r$。
:::

::: solution exr:chain-transport
1. 由链式法则，$u_t = -c F'(x - ct)$，$u_x = F'(x - ct)$，所以$u_t + c u_x = 0$。
2. 由链式法则，$w_t = u_x(\xi + ct, t) \cdot c + u_t(\xi + ct, t) = 0$。固定$\xi$时，函数$t \mapsto w(\xi, t)$在$\mathbb{R}$上的导数为0，所以由@prop:zero-derivative-constant知它是常值函数，且有$w(\xi, t) = w(\xi, 0) = u(\xi, 0)$。由$\xi = x - ct$可得$u(x, t) = u(x - ct, 0)$。
:::

::: solution exr:chain-polar-laplacian
1. 写成矩阵形式，$\begin{bmatrix} v_r & v_\theta \end{bmatrix} = \begin{bmatrix} u_x & u_y \end{bmatrix} J_{\mathbf{P}}$，所以$\begin{bmatrix} u_x & u_y \end{bmatrix} = \begin{bmatrix} v_r & v_\theta \end{bmatrix} J_{\mathbf{P}}^{-1}$，其中
$$ J_{\mathbf{P}}^{-1} = \begin{bmatrix} \cos\theta & \sin\theta \\ -\sin\theta / r & \cos\theta / r \end{bmatrix} . $$
两列给出了两个公式。
2. 设$W = \cos\theta \, v_r - \frac{\sin\theta}{r} v_\theta$，它是以极坐标表示的$u_x$。于是$u_{xx} = \cos\theta \, W_r - \frac{\sin\theta}{r} W_\theta$，其中
$$ W_r = \cos\theta \, v_{rr} + \frac{\sin\theta}{r^2} v_\theta - \frac{\sin\theta}{r} v_{\theta r}, \qquad W_\theta = -\sin\theta \, v_r + \cos\theta \, v_{r\theta} - \frac{\cos\theta}{r} v_\theta - \frac{\sin\theta}{r} v_{\theta\theta} . $$
所以
$$ u_{xx} = \cos^2\theta \, v_{rr} + \frac{\sin^2\theta}{r} v_r + \frac{\sin^2\theta}{r^2} v_{\theta\theta} + \frac{2 \sin\theta\cos\theta}{r^2} v_\theta - \frac{\sin\theta\cos\theta}{r} (v_{r\theta} + v_{\theta r}) . $$
对$u_y$做同样的步骤，得到
$$ u_{yy} = \sin^2\theta \, v_{rr} + \frac{\cos^2\theta}{r} v_r + \frac{\cos^2\theta}{r^2} v_{\theta\theta} - \frac{2 \sin\theta\cos\theta}{r^2} v_\theta + \frac{\sin\theta\cos\theta}{r} (v_{r\theta} + v_{\theta r}) . $$
在求和过程中，交叉项相互抵消，且$\cos^2\theta + \sin^2\theta = 1$给出该公式。
3. 对$u = x^2 + y^2$，$v = r^2$，右边为$2 + 2 + 0 = 4 = u_{xx} + u_{yy}$。对$u = \ln(x^2 + y^2)$，$v = 2\ln r$，右边为$-2/r^2 + 2/r^2 = 0$。直接计算，$u_{xx} = 2(y^2 - x^2)/(x^2 + y^2)^2$，$u_{yy} = 2(x^2 - y^2)/(x^2 + y^2)^2$，两者之和为0。
:::

::: solution exr:chain-euler-second
设 $\varphi(t) = f(t\mathbf{x}) = t^k f(\mathbf{x})$。由 @eq:chain-along-curve得 $\varphi'(t) = \sum_i x_i \, \partial_i f(t\mathbf{x})$。每个 $\partial_i f$具有连续的偏导数，因此可微（@thm:c1-implies-differentiable），且链式法则再次给出 $\varphi''(t) = \sum_i \sum_j x_i x_j \, \partial_j \partial_i f(t\mathbf{x})$。从另一侧得 $\varphi''(t) = k(k - 1) t^{k-2} f(\mathbf{x})$。令 $t = 1$。

对$f = x^3 - 3xy^2$：$f_{xx} = 6x$，$f_{xy} = f_{yx} = -6y$，$f_{yy} = -6x$。在$(1, 1)$处，总和为$6 - 6 - 6 - 6 = -12$，且$k(k - 1) f = 6 \cdot (-2) = -12$。
:::

::: solution exr:chain-inverse-polar
1. 逆矩阵出现在@exr:chain-polar-laplacian的解中。它的行是$r$和$\theta$的梯度：$\partial r / \partial x = \cos\theta$、$\partial r / \partial y = \sin\theta$、$\partial \theta / \partial x = -\sin\theta / r$和$\partial \theta / \partial y = \cos\theta / r$。
2. $r_x = x/r = \cos\theta$和$r_y = y/r = \sin\theta$。对于$\theta = \arctan(y/x)$，$\theta_x = \dfrac{-y/x^2}{1 + y^2/x^2} = -\dfrac{y}{x^2 + y^2} = -\dfrac{\sin\theta}{r}$和$\theta_y = \dfrac{x}{x^2 + y^2} = \dfrac{\cos\theta}{r}$。
3. $\partial x / \partial \theta = -r\sin\theta$，所以$1/(\partial x / \partial \theta) = -1/(r\sin\theta)$，除非$\sin^2\theta = 1$，否则它与$\partial\theta / \partial x = -\sin\theta / r$不同。偏导$\partial \theta / \partial x$保持$y$不变，而$\partial x / \partial \theta$保持$r$不变：它们描述的是沿不同曲线的变化。雅可比矩阵是整体求逆，不能逐个元素求逆。
:::

::: solution exr:chain-level-tangent
1. 在$(1, 1)$处，$\nabla f = (2x + y, \ x + 2y) = (3, 3)$。一个切向量与它正交，例如$(1, -1)$。
2. 斜率是 $-f_x / f_y = -1$，切线是 $y - 1 = -(x - 1)$，即 $x + y = 2$。
3. 切线在$f_y = 0$且$f_x \ne 0$处是竖直的。由$x + 2y = 0$得$x = -2y$，由$f = 4y^2 - 2y^2 + y^2 = 3y^2 = 3$得$y = \pm 1$。这些点是$(-2, 1)$和$(2, -1)$，且在这些点处$f_x = \mp 3 \ne 0$。
:::

::: solution exr:chain-little-o
1. $\lVert T\mathbf{r}(\mathbf{h}) \rVert / \lVert \mathbf{h} \rVert \le \lVert T \rVert \, \lVert \mathbf{r}(\mathbf{h}) \rVert / \lVert \mathbf{h} \rVert \to 0$，依据@eq:rn-operator-inequality。
2. 设$\varepsilon > 0$，选取$\eta > 0$，使得当$\lVert \mathbf{k} \rVert < \eta$时$\lVert \mathbf{s}(\mathbf{k}) \rVert \le \varepsilon \lVert \mathbf{k} \rVert$；在$\mathbf{k} = \mathbf{0}$处这也成立。若对$\mathbf{k}(\mathbf{h})$的界对$\lVert \mathbf{h} \rVert < \delta_1$成立，则当$\lVert \mathbf{h} \rVert < \min(\delta_1, \eta / C)$时，有$\lVert \mathbf{k}(\mathbf{h}) \rVert < \eta$和$\lVert \mathbf{s}(\mathbf{k}(\mathbf{h})) \rVert \le \varepsilon C \lVert \mathbf{h} \rVert$。
3. 两个这样的函数之和由三角不等式可知是$o(\lVert \mathbf{h} \rVert)$。按@thm:chain-rule-rn证明中的记号，$\mathbf{g}(\mathbf{f}(\mathbf{a} + \mathbf{h})) = \mathbf{g}(\mathbf{b}) + BA\mathbf{h} + B\mathbf{r}(\mathbf{h}) + \mathbf{s}(\mathbf{k}(\mathbf{h}))$。由第1部分，项$B\mathbf{r}(\mathbf{h})$是$o(\lVert \mathbf{h} \rVert)$。由于在$\mathbf{0}$附近$\lVert \mathbf{k}(\mathbf{h}) \rVert \le (\lVert A \rVert + 1) \lVert \mathbf{h} \rVert$，由第2部分，项$\mathbf{s}(\mathbf{k}(\mathbf{h}))$是$o(\lVert \mathbf{h} \rVert)$。它们之和是$o(\lVert \mathbf{h} \rVert)$，所以导数是$BA$。
:::

::: solution exr:chain-mvt-curves
1. 设$\mathbf{v} = \mathbf{f}(b) - \mathbf{f}(a)$；若$\mathbf{v} = \mathbf{0}$，则结论对每个$c$都成立。否则$\varphi(t) = \mathbf{v} \cdot \mathbf{f}(t)$在$[a, b]$上连续，在$(a, b)$上可导，且满足$\varphi' = \mathbf{v} \cdot \mathbf{f}'$。由@thm:mean-value知，存在一个$c$，使得$\lVert \mathbf{v} \rVert^2 = \varphi(b) - \varphi(a) = \mathbf{v} \cdot \mathbf{f}'(c) (b - a) \le \lVert \mathbf{v} \rVert \, \lVert \mathbf{f}'(c) \rVert (b - a)$。两边同除以$\lVert \mathbf{v} \rVert$。
2. $\lVert \mathbf{f}(\pi) - \mathbf{f}(0) \rVert = \lVert (-2, 0) \rVert = 2$，而对每个$c$都有$\lVert \mathbf{f}'(c) \rVert \pi = \pi > 2$。
3. $\lVert \mathbf{f}(1) - \mathbf{f}(0) \rVert = \sqrt 2$且$\lVert \mathbf{f}'(c) \rVert = \sqrt{1 + 4c^2}$。不等式$\sqrt 2 \le \sqrt{1 + 4c^2}$对$c \ge 1/2$成立，所以第1部分中的数$c$就是$[1/2, 1)$中的那些数。
:::

::: solution exr:chain-partial-x-zero
1. 去掉的半直线是闭集$\{x = 0\}$与$\{y \ge 0\}$的交集，所以它是闭集，$U$是开集。$U$中满足$y < 0$的每个点$(x, y)$，都能与$(0, -1)$用一条线段连接，且在该线段上$y < 0$。满足$x \ne 0$的每个点都能与$(x, -1)$用一条竖直线段连接，且在该线段上$x \ne 0$，然后再连到$(0, -1)$。所以$U$是路径连通的。
2. 在满足$x > 0$和$y > 0$的点附近，$f = y^2$。在满足$x < 0$或$y < 0$的点附近，$f = 0$。在满足$(x, 0)$和$x > 0$的点【(x, 0)】附近，$f(x, y) = \max(y, 0)^2$。该函数在$y = 0$处可导，且导数为0，因为$\max(y, 0)^2 \le y^2$。在每种情况下，$f$在该点附近都与$x$无关，所以$\partial f / \partial x = 0$。
3. $f(1, 1) = 1$ 和 $f(-1, 1) = 0$。
4. 若$U$与高度为$y$的直线的交集是一个区间，则函数$x \mapsto f(x, y)$在该区间上的导数为零，所以由@prop:zero-derivative-constant知它是常数。凸集与每条直线的交集是该直线上的凸子集，即区间。
:::

::: solution exr:chain-homogeneous-linear
1. $f(\mathbf{0}) = f(2 \cdot \mathbf{0}) = 2 f(\mathbf{0})$，所以$f(\mathbf{0}) = 0$。设$\mathbf{x} \ne \mathbf{0}$和$t > 0$。则$f(\mathbf{x}) = f(t\mathbf{x}) / t = \nabla f(\mathbf{0}) \cdot \mathbf{x} + r(t\mathbf{x}) / t$，其中$r$是在$\mathbf{0}$处的余项。当$t \to 0^+$时，$|r(t\mathbf{x})| / t = \lVert \mathbf{x} \rVert \, |r(t\mathbf{x})| / \lVert t\mathbf{x} \rVert \to 0$，所以$f(\mathbf{x}) = \nabla f(\mathbf{0}) \cdot \mathbf{x}$。
2. $f(tx, ty) = t^3 x^3 / (t^2(x^2 + y^2)) = t f(x, y)$。对单位向量$\mathbf{u} = (u_1, u_2)$，$f(t\mathbf{u})/t = f(\mathbf{u}) = u_1^3$对$t > 0$成立，对$t < 0$也成立，因为$f(-\mathbf{x}) = -f(\mathbf{x})$。所以方向导数为$u_1^3$。若$f$在原点可微，则第1部分会给出$f(x, y) = f(1, 0) x + f(0, 1) y = x$。但$f(1, 1) = 1/2$。
:::

::: solution exr:chain-hadamard
1. $J_{\mathbf{F}} = e^x \begin{bmatrix} \cos y & -\sin y \\ \sin y & \cos y \end{bmatrix}$，行列式为$e^{2x}(\cos^2 y + \sin^2 y) = e^{2x}$。但$\mathbf{F}(0, 0) = \mathbf{F}(0, 2\pi) = (1, 0)$。
2. $D\mathbf{G}(\mathbf{x}) = D\mathbf{F}(\mathbf{x}) - I$的范数至多为$\tfrac12$，且$\mathbb{R}^n$是凸集，所以$\lVert \mathbf{G}(\mathbf{x}) - \mathbf{G}(\mathbf{y}) \rVert \le \tfrac12 \lVert \mathbf{x} - \mathbf{y} \rVert$。然后$\mathbf{F}(\mathbf{x}) - \mathbf{F}(\mathbf{y}) = (\mathbf{x} - \mathbf{y}) + (\mathbf{G}(\mathbf{x}) - \mathbf{G}(\mathbf{y}))$，由反三角不等式得$\lVert \mathbf{F}(\mathbf{x}) - \mathbf{F}(\mathbf{y}) \rVert \ge \lVert \mathbf{x} - \mathbf{y} \rVert - \tfrac12 \lVert \mathbf{x} - \mathbf{y} \rVert$。若$\mathbf{F}(\mathbf{x}) = \mathbf{F}(\mathbf{y})$，则必有$\mathbf{x} = \mathbf{y}$。
3. $J_{\mathbf{F}}^{-1} = e^{-x} \begin{bmatrix} \cos y & \sin y \\ -\sin y & \cos y \end{bmatrix}$是$e^{-x}$倍的旋转，因此其范数为$e^{-x}$，在$x \to -\infty$时无界。
4. 设$f \colon \mathbb{R} \to \mathbb{R}$是$C^1$的映射，满足$f'(x) \ne 0$和$|1/f'(x)| \le M$，即$|f'(x)| \ge 1/M$。由于$f'$连续且从不为0，由介值定理知它不变号；不妨设$f' \ge 1/M$。于是$f$严格递增，因而是单射；由@thm:mean-value知，当$x > 0$时$f(x) \ge f(0) + x/M$，当$x < 0$时$f(x) \le f(0) + x/M$。所以$f$能取到任意大的值和任意小的值，再由介值定理，它能取到每一个值。
:::

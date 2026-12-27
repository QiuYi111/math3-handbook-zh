---
title: 答案与解法
---

## 自我检测

::: answer chk:vff-fields
1. 在$p = (x, y, z)$处，点积$p \cdot (y, -x, 1) = xy - yx + z = z$不为$0$，故第一个向量场在赤道处不与$S^2$相切。对第二个向量场，$p \cdot (-z, 0, x) = -xz + zx = 0$，故它在处处相切。它是@ex:vff-sphere-rotation的向量场$-Y$。
2. 作为一个$\mathbb{R}^3$向量，$\partial/\partial u$是$\mathbf{x}_u = \big( -(a + b\cos v)\sin u, \ (a + b\cos v)\cos u, \ 0 \big)$。它的长度是$a + b\cos v$，在外赤道上为$a + b$，在内赤道上为$a - b$。
3. $Zf = -y \, \partial f/\partial x + x \, \partial f/\partial y = -y \cdot y + x \cdot x = x^2 - y^2$.
:::

::: answer chk:vff-integral-curves
1. 这个系统是$x' = 1$，$y' = y$，因此$\gamma(t) = (x_0 + t, \ y_0 e^t)$在$\mathbb{R}$上。这些曲线是图形$y = c \, e^x$，每一个对应一个常数$c$，而直线$y = 0$代表情况$c = 0$。
2. 是的。这里有$\alpha = -3/4 = a/b$加上$a = -3$和$b = 4$，所以由@prop:vff-kronecker可知，该曲线满足$\gamma(t + 8\pi) = \gamma(t)$。由@exr:vff-kronecker-period可知，它首次回到起点的时间为$8\pi$。
3. 这条曲线是$x(t) = -1/(1 + t)$，因为此时$x' = 1/(1 + t)^2 = x^2$且$x(0) = -1$。它的定义域是$(-1, \infty)$：当$t \to -1$时，曲线趋向于$-\infty$；当$t \to \infty$时，它趋近于场的零点$0$。
:::

::: answer chk:vff-flows
1. 经过$x$的曲线是$t \mapsto x + t$，只要它不碰到$0$。对于$x > 0$，定义域是$(-x, \infty)$，对于$x < 0$，定义域是$(-\infty, -x)$。因此$\mathcal{D} = \{ (t, x) : x \ne 0, \ x(x + t) > 0 \}$。
2. 系统 $x' = x$、$y' = 2y$在 $\theta_t(x, y) = (e^t x, \ e^{2t} y)$上给出 $\mathbb{R} \times \mathbb{R}^2$。然后 $\theta_s(\theta_t(x, y)) = (e^{s + t} x, \ e^{2(s + t)} y) = \theta_{s + t}(x, y)$。
3. $R_t Z(p) = R_t(-y, x, 0) = (-y\cos t - x\sin t, \ -y\sin t + x\cos t, \ 0)$也成立，且$R_t p = (x\cos t - y\sin t, \ x\sin t + y\cos t, \ z)$和$Z$在此点上是$\big( -(x\sin t + y\cos t), \ x\cos t - y\sin t, \ 0 \big)$。这两个向量相等。
:::

::: answer chk:vff-complete
1. 不对。经过$0$的曲线解了$x' = 1 + x^2$、$x(0) = 0$，因此它在$(-\pi/2, \pi/2)$上是$x(t) = \tan t$，并且离开每一个紧集时趋向于$t \to \pi/2$。
2. 在$\mathbb{R}$上，这些曲线位于$x_0 e^t$上，在$\mathbb{R}$内，因此该域是完整的。在$(0, \infty)$上，相同的曲线保持在$(0, \infty)$内，因此该域在那里也是完整的。在$(0, 1)$上，经过$x_0$的曲线在时刻$-\log x_0$离开了区间，因此其定义域是$(-\infty, -\log x_0)$，该域不完整。
3. $\theta_0(x) = x$、$\theta_s(\theta_t(x)) = e^{s + t} x = \theta_{s + t}(x)$和$(t, x) \mapsto e^t x$是光滑的。由@prop:vff-one-parameter可知其场为$X_x = \frac{d}{dt}\big|_{t = 0} e^t x = x$，所以$X = x \, d/dx$。
:::

::: answer chk:vff-related
1. 由@eq:vff-pushforward可知，$F_*(d/dx)$在$q$处为$dF(d/dx) = 2 \, d/dx$。对于$x \, d/dx$，该点为$x = q/2$，且$dF(x \, d/dx) = 2x \, d/dx = q \, d/dx$。因此$F_*(x \, d/dx) = x \, d/dx$：该场在缩放下保持不变。
2. 是的。$dF_{(x, y)}$将$(a, b)$映射到$a$，因此它将$(1, y)$映射到$1$，即$d/dx$在$F(x, y)$处。
3. 在赤道上 $z = 0$，因此 $\varphi_N(x, y, 0) = (x, y)$。图像是一个单位圆。
:::

::: answer chk:vff-bracket
1. 由$X = (0, x)$和$Y = (y, 0)$，@eq:vff-bracket-coordinates得出第一分量$X(y) - Y(0) = x$和第二分量$X(0) - Y(x) = -y$。所以$[x \, \partial/\partial y, \ y \, \partial/\partial x] = x \, \partial/\partial x - y \, \partial/\partial y$。
2. 只有项$\partial(e^x)/\partial x = e^x$存活，因此括号为$e^x \, \partial/\partial y$。从原点出发，四条腿分别到达$(t, 0)$、$(t, te^t)$、$(0, te^t)$和$(0, te^t - t)$。间隙为$\big( 0, t(e^t - 1) \big) = \big( 0, t^2 + t^3/2 + \dots \big)$，而$t^2$倍的原点处的括号等于$(0, t^2)$，正如@eq:vff-gap所述。
3. $[L_x, [L_x, L_y]] = [L_x, -L_z] = [L_z, L_x] = -L_y$。对于雅可比恒等式，$[L_y, L_z] = -L_x$、$[L_z, L_x] = -L_y$和$[L_x, L_y] = -L_z$给出三项$[L_x, -L_x]$、$[L_y, -L_y]$和$[L_z, -L_z]$，每一项都是$0$。
:::

::: answer chk:vff-canonical
1. 使用切片 $x = 0$。该构造给出 $\psi(t, u) = \theta_t(0, u) = (t, u + t)$，其逆为 $(x, y) \mapsto (x, y - x)$。在图表 $x^1 = x$中，$x^2 = y - x$我们有 $\partial/\partial x^1 = \partial/\partial x + \partial/\partial y = X$，且该图表在整个 $\mathbb{R}^2$上成立。
2. 中心。其曲线$e^{tA}\mathbf{x}_0$是以原点为圆心的圆，每条都是闭曲线，周期为$2\pi$。源、汇和鞍点的曲线（原点处的常值曲线除外），除原点处的常值曲线外，都沿着时间的一个方向趋于无穷远。
3. 在$(0, \infty)$取$y = \log x$。然后$dy(x \, d/dx) = (1/x) \cdot x = 1$，所以$x \, d/dx = d/dy$在那里，且$\log x$是靠近$1$并在$(0, \infty)$上的流动盒图。
:::

## 练习题

::: solution exr:vff-saddle
系统 $x' = x$、$y' = -y$给出 $\gamma(t) = (x_0 e^t, \ y_0 e^{-t})$ 在 $\mathbb{R}$ 上，且 $\theta_t(x, y) = (e^t x, \ e^{-t} y)$。然后 $\theta_s \circ \theta_t = \theta_{s + t}$，因为 $e^s e^t = e^{s + t}$。乘积 $x(t) y(t) = x_0 y_0$ 为常数，因此具有 $x_0 y_0 = c \ne 0$ 的曲线沿双曲线 $xy = c$ 的一支运行。当 $c = 0$ 时，曲线位于坐标轴上。存在五条这样的曲线：原点处的常数曲线以及四个开放半轴。$x$ 轴的两个半轴远离原点，而$y$ 轴的两个半轴趋向原点。该向量场是完整的，因为每条曲线都在 $\mathbb{R}$ 上定义。这是 @fig:vff-singular-points 的鞍点。
:::

::: solution exr:vff-circle-sine
1. $\partial_\theta$是$(-y, x)$在$(x, y) = (\cos\theta, \sin\theta)$上的值，因此$X = y \, (-y, x) = (-y^2, xy)$。它的零点是坐标满足$y = \sin\theta = 0$的点，即$(1, 0)$和$(-1, 0)$。
2. 在角的图表中，方程是$\theta' = \sin\theta$。借助$\sin\theta = 2\sin(\theta/2)\cos(\theta/2)$，
$$ \frac{d}{dt} \tan\frac{\theta}{2} = \frac{\theta'}{2\cos^2(\theta/2)} = \frac{\sin(\theta/2)}{\cos(\theta/2)} = \tan\frac{\theta}{2} . $$
所以 $\tan(\theta/2) = e^t \tan(\theta_0/2)$，而 $\theta(t) = 2\arctan\big( e^t \tan(\theta_0/2) \big)$对所有 $t$保持在 $(0, \pi)$中。
3. 当$t \to \infty$时，$\tan(\theta/2) \to \infty$，$\theta \to \pi$，所以曲线趋于$(-1, 0)$。当$t \to -\infty$时，它趋于$(1, 0)$。下半圆的情形相同，有$\theta \to -\pi$和$\theta \to 0$。所以两个开半圆都从$(1, 0)$流向$(-1, 0)$。由@thm:vff-compact-complete可知，该场是完整的；公式也直接给出了定义域$\mathbb{R}$。
:::

::: solution exr:vff-plane-brackets
1. 两个场都是线性的：$X = A\mathbf{x}$ 和 $Y = \mathbf{x}$ 与 $A = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$。由 @eq:vff-bracket-coordinates 得 $[X, Y] = DY \, X - DX \, Y = A\mathbf{x} - A\mathbf{x} = 0$。由 @thm:vff-commuting-flows 可知流动可交换：旋转与缩放 $\mathbf{x} \mapsto e^s \mathbf{x}$ 可交换。
2. 只有$[\partial/\partial x, x^2 \, \partial/\partial y]$中$X^1 \, \partial Y^2/\partial x = 2x$存活，因此括号是$2x \, \partial/\partial y$。对于$X = (x, 0)$和$Y = (0, x^2)$，第二项是$X^1 \, \partial Y^2/\partial x = 2x^2$，第一项是$-Y^2 \, \partial X^1/\partial y = 0$。所以$[x \, \partial/\partial x, \ x^2 \, \partial/\partial y] = 2x^2 \, \partial/\partial y$。
:::

::: solution exr:vff-linear-pushforward
在每一点处，$A$的微分是$A$。由@eq:vff-pushforward可知，$(A_*X)_{\mathbf{q}} = A \, X(A^{-1}\mathbf{q}) = ABA^{-1}\mathbf{q}$。对于$A = \operatorname{diag}(2, 1)$和旋转矩阵$B$，
$$ ABA^{-1} = \begin{pmatrix} 0 & -2 \\ \frac12 & 0 \end{pmatrix} , \qquad A_*X = -2y \, \frac{\partial}{\partial x} + \frac{x}{2} \, \frac{\partial}{\partial y} . $$
由@prop:vff-related-flows可知，$A_*X$的曲线是$x^2 + y^2 = r^2$在$A$下的像，这些像是椭圆$x^2 + 4y^2 = 4r^2$。作为验证，将$A_*X$应用于$x^2 + 4y^2$得$2x(-2y) + 8y(x/2) = 0$。
:::

::: solution exr:vff-stereographic-coordinate
1. 在重叠部分$\mathbf{u} \ne \mathbf{0}$处，写出$s = \lVert \mathbf{u} \rVert^2$和$\mathbf{w} = \mathbf{u}/s$。根据第二章的基变换公式，
$$ \frac{\partial}{\partial u^1} = \frac{\partial w^1}{\partial u^1} \frac{\partial}{\partial w^1} + \frac{\partial w^2}{\partial u^1} \frac{\partial}{\partial w^2} , \qquad \frac{\partial w^1}{\partial u^1} = \frac{(u^2)^2 - (u^1)^2}{s^2} , \quad \frac{\partial w^2}{\partial u^1} = \frac{-2u^1 u^2}{s^2} . $$
过渡映射的逆是$\mathbf{u} = \mathbf{w}/\lVert \mathbf{w} \rVert^2$，所以$u^i/s = w^i$，且$u^i u^j/s^2 = w^i w^j$。这给出了公式。
2. 右边是$\mathbf{w}$中的多项式，所以它是$\varphi_S$的整个定义域$S^2 \setminus \{S\}$上的光滑场，在北极$\mathbf{w} = \mathbf{0}$处的值为$0$。在重叠部分上，它与$S^2 \setminus \{N\}$上光滑的$\partial/\partial u^1$一致。所以两者合起来是$S^2$上的光滑场。它在$S^2 \setminus \{N\}$上没有零点，而在那里它是一个坐标场，所以它唯一的零点是北极。在复数$w = w^1 + iw^2$中，该场为$-w^2$。它有一个零点，正如 G3 所说它至少有一个零点，见@sec:vff-link-g3。
:::

::: solution exr:vff-bracket-derivation
先对$Y$用乘积法则，再对$X$用乘积法则，
$$ X\big( Y(fg) \big) = X(f \, Yg + g \, Yf) = (Xf)(Yg) + f \, X(Yg) + (Xg)(Yf) + g \, X(Yf) . $$
交换$X$和$Y$并相减。项$(Xf)(Yg) + (Xg)(Yf)$在两边都出现，相互抵消，剩下的就是$f \, [X, Y]g + g \, [X, Y]f$。举例来说，在$\mathbb{R}$和$f = g = x$上取$X = Y = d/dx$，在点$0$处计算。于是$X(Y(x^2)) = 2$，而$f(0) \, X(Yg)(0) + g(0) \, X(Yf)(0) = 0$。因此$X \circ Y$不是导子：由于二阶导数，乘积法则不成立。
:::

::: solution exr:vff-s3-frame
1. 令$X_i = A_i \mathbf{x}$。每个矩阵$A_i$都是反对称且正交的，并且$A_1 A_2 = A_3$、$A_2 A_3 = A_1$、$A_3 A_1 = A_2$，你可以通过矩阵乘法验证。对反对称的$A$，有$\mathbf{x} \cdot A\mathbf{x} = 0$，所以每个$X_i$都与$S^3$相切，并且由@prop:vff-restriction，它在$S^3$上光滑。因为$A_i$是正交的，所以$\lVert X_i \rVert = \lVert \mathbf{x} \rVert = 1$。当$i \ne j$时，$A_i\mathbf{x} \cdot A_j\mathbf{x} = -\mathbf{x} \cdot A_i A_j \mathbf{x}$，并且$A_i A_j = \pm A_k$是反对称的，所以它等于$0$。$3$维空间$T_pS^3$中的三个标准正交向量构成一组基。
2. 因为$D(B\mathbf{x}) = B$且$D(A\mathbf{x}) = A$，所以由@eq:vff-bracket-coordinates得到$B A\mathbf{x} - A B\mathbf{x}$。
3. $A_1 A_2 = A_3$的转置是$A_2 A_1 = -A_3$。所以$[X_1, X_2] = (A_2 A_1 - A_1 A_2)\mathbf{x} = -2A_3\mathbf{x} = -2X_3$。同样地，$[X_2, X_3] = -2X_1$和$[X_3, X_1] = -2X_2$。在相差因子$-1$的意义下，这些就是四元数$i$、$j$、$k$的规则$[i, j] = 2k$。第12章会在$S^3$上以左不变场的形式遇到它们。
:::

::: solution exr:vff-linear-growth
设$\gamma \colon J \to \mathbb{R}^n$是一条极大积分曲线，并假设$b = \sup J < \infty$。对于$0 \le t < b$，令$u(t) = 1 + \lVert \gamma(t) \rVert$。由$\gamma(t) = \gamma(0) + \int_0^t X(\gamma(r)) \, dr$，
$$ u(t) \le u(0) + C \int_0^t u(r) \, dr = U(t) . $$
于是$U' = Cu \le CU$，所以$(e^{-Ct} U)' \le 0$，并且$u(t) \le U(t) \le u(0) e^{Ct} \le u(0) e^{Cb}$。因此对$0 \le t < b$，$\gamma(t)$始终在半径为$u(0)e^{Cb}$的闭球内，而这是紧致的。这与@prop:vff-escape矛盾。所以$\sup J = \infty$。场$-X$满足同样的界，它的曲线是$t \mapsto \gamma(-t)$，所以$\inf J = -\infty$也成立。
:::

::: solution exr:vff-reparametrize
1. $\tau$是光滑的，且$\tau' = f \circ \gamma > 0$，所以它是从$J$到包含$0$的开区间$J'$的微分同胚。由$\gamma = \beta \circ \tau$和链式法则，$\gamma'(s) = \tau'(s) \, \beta'(\tau(s))$。还有$\gamma'(s) = f(\gamma(s)) \, X(\gamma(s))$。除以$\tau'(s) = f(\gamma(s))$：$\beta'(\tau(s)) = X(\beta(\tau(s)))$。所以$\beta$是$X$在$J'$上的积分曲线。
2. 函数$f = 1/\sqrt{1 + \lVert X \rVert^2}$光滑且为正，并且$\lVert fX \rVert < 1$。所以@exr:vff-linear-growth在$C = 1$时适用，因此$fX$是完备的。
:::

::: solution exr:vff-cube
假设$Y = g \, d/dy$与$F$是$d/dx$相关的。那么对所有的$x$都有$g(x^3) = F'(x) = 3x^2$，所以$g(y) = 3y^{2/3}$，其中$y^{1/3}$是实立方根。于是当$h \to 0$时，$(g(h) - g(0))/h = 3h^{-1/3}$无界，所以$g$在$0$处不可导，因而不存在光滑的$Y$。对于$x \, d/dx$，$dF_x(x) = 3x^2 \cdot x = 3F(x)$，这是$3y \, d/dy$在$F(x)$处的值。两个流分别是$\theta_t(x) = e^t x$和$\psi_t(y) = e^{3t} y$，并且$F(\theta_t(x)) = e^{3t} x^3 = \psi_t(F(x))$。
:::

::: solution exr:vff-projective
1. 对函数$h$，$f(gh')' - g(fh')' = fg'h' + fgh'' - gf'h' - gfh'' = (fg' - gf')h'$。所以$[X_0, X_1] = X_0$，$[X_0, X_2] = 2X_1$和$[X_1, X_2] = (x \cdot 2x - x^2) \, d/dx = X_2$。
2. $X_0$的流是$x + t$，$X_1$的流是$e^t x$，两者都在$\mathbb{R} \times \mathbb{R}$上。对于$X_2$，方程$x' = x^2$给出
$$ \theta_t(x) = \frac{x}{1 - tx} , \qquad \mathcal{D} = \{ (t, x) : tx < 1 \} . $$
三者都具有形式$(ax + b)/(cx + d)$：矩阵分别是$\begin{pmatrix} 1 & t \\ 0 & 1 \end{pmatrix}$、$\begin{pmatrix} e^t & 0 \\ 0 & 1 \end{pmatrix}$和$\begin{pmatrix} 1 & 0 \\ -t & 1 \end{pmatrix}$。
3. $X_0$和$X_1$是完备的。$X_2$不是完备的：过$x > 0$的曲线只在$t < 1/x$上有定义，如@fig:vff-escape所示。三个场张成一个维数为$3$的李代数。在射影直线$\mathbb{R}P^1$上，逃向无穷远处只是一个点，所以三个流都是完备的。
:::

::: solution exr:vff-stereographic-x
1. 在球面上，$u = x/(1 - z)$和$v = y/(1 - z)$。沿$L_x$，$x$、$y$、$z$的导数分别是$0$、$-z$、$y$，所以
$$ L_x u = \frac{xy}{(1 - z)^2} = uv , \qquad L_x v = \frac{-z(1 - z) + y^2}{(1 - z)^2} . $$
取$s = u^2 + v^2$，有$1 - z = 2/(1 + s)$、$z = (s - 1)/(s + 1)$和$y = 2v/(1 + s)$，其中第二个是$\big( -2(s - 1) + 4v^2 \big)/4 = \frac12(1 - u^2 + v^2)$。由@eq:vff-pushforward，这些是$(\varphi_N)_* L_x$的分量。零点需要$uv = 0$且$1 - u^2 + v^2 = 0$。取$u = 0$，第二个为$1 + v^2 \ne 0$，所以$v = 0$且$u = \pm 1$：零点是$(\pm 1, 0)$，即$(\pm 1, 0, 0)$的像。
2. $L_x$的流是绕$x$轴的旋转，所以每条曲线都落在一个平面$x = c$上。由@prop:vff-related-flows的第2项，$\varphi_N$把这些曲线映到前推的曲线上，在球面$x = 2u/(1 + s)$上。对于$c = 0$，条件是$u = 0$。对于$c \ne 0$，是$u^2 + v^2 - 2u/c + 1 = 0$，即$(u - 1/c)^2 + v^2 = 1/c^2 - 1$。当$0 < |c| < 1$时，这是一个圆心为$(1/c, 0)$的圆；当$c = \pm 1$时，它是零点$(\pm 1, 0)$。
3. 令$g = u^2 + v^2 - 2u/c + 1$。将该场作用于$g$得到$uv(2u - 2/c) + (1 - u^2 + v^2)v = v(u^2 + v^2 - 2u/c + 1) = vg$，它在圆$g = 0$上为$0$。
:::

::: solution exr:vff-kronecker-period
1. @eq:smf-torus的映射$\mathbf{x}$满足$\mathbf{x}(u, v) = \mathbf{x}(u', v')$，当且仅当$u - u'$和$v - v'$都在$2\pi\mathbb{Z}$中。所以$\gamma(t + T) = \gamma(t)$当且仅当对整数$k$和$m$，有$T = 2\pi k$和$\alpha T = 2\pi m$。第二个条件说$ka/b$是整数，所以$b$整除$ka$。又因为$a$和$b$没有公因子，所以$b$整除$k$。$T > 0$的最小值是$2\pi b$。在这段时间内，角$u$增加$2\pi b$，$v$增加$2\pi a$，所以曲线在$u$中绕$b$圈，在$v$中绕$|a|$圈。
2. 如果存在周期$T \ne 0$，就会得到$T = 2\pi k$和$\alpha T = 2\pi m$，其中$k \ne 0$。于是$\alpha = m/k$是有理数。
:::

::: solution exr:vff-rotation-derivative
这里$\theta_t = R_t$，它是线性的，所以$d(\theta_{-t}) = R_{-t}$。@eq:vff-lie-derivative的向量是
$$ R_{-t} \big( \mathbf{e}_1 \times R_t p \big) = R_{-t}\mathbf{e}_1 \times R_{-t} R_t p = (R_{-t}\mathbf{e}_1) \times p . $$
由于$R_{-t}\mathbf{e}_1 = (\cos t, -\sin t, 0)$，它在$t = 0$处的导数是$-\mathbf{e}_2$，向量的导数是$-\mathbf{e}_2 \times p = -L_y(p)$。由@eq:vff-rotation-brackets得到$[L_z, L_x] = -L_y$，是同一个场。
:::

::: solution exr:vff-commuting-local
思路：证明$d\theta_t$在$p$附近把$Y$映到$Y$，所以$\theta_t$把$\psi$曲线映到$\psi$曲线，然后选取$U$和$\varepsilon$，使所有映射都有定义。

把$M$换成开集$W$，其中$[X, Y] = 0$。限制到$W$的流与$\theta$、$\psi$一致，只要曲线停留在$W$内。由@lem:vff-uniform-time应用于紧邻域，以及由@thm:vff-fundamental-flows中流域的开性，存在一个$\varepsilon > 0$和开集$U \subseteq U' \subseteq W$，满足$p \in U$，并具有三个性质。第一，对$|s| < \varepsilon$，$\psi_s(U) \subseteq U'$成立。第二，对$q \in U'$和$|t| < \varepsilon$，$\theta_t(q)$有定义。第三，对$q \in U$和$|s|, |t| < \varepsilon$，$\psi_s(\theta_t(q))$有定义。

步骤 1. 对$q \in U'$和$|t| < \varepsilon$，$d(\theta_t)_q(Y_q) = Y_{\theta_t(q)}$。对$r$在$0$到$t$之间，令$V(r) = d(\theta_{-r})_{\theta_r(q)}\big( Y_{\theta_r(q)} \big)$。证明@thm:vff-commuting-flows时的计算只用到曲线$r \mapsto \theta_r(q)$，它给出$V' = 0$。所以$V(t) = V(0) = Y_q$，把$d\theta_t$作用于它就得到结论。

步骤 2. 固定$q \in U$和$|t| < \varepsilon$，令$\sigma(s) = \theta_t(\psi_s(q))$，其中$|s| < \varepsilon$。在点$\psi_s(q) \in U'$处由步骤1得$\sigma'(s) = d\theta_t\big( Y_{\psi_s(q)} \big) = Y_{\sigma(s)}$。所以$\sigma$是从$\theta_t(q)$出发的$Y$的积分曲线。由@thm:vff-integral-curves中的唯一性，$\sigma(s) = \psi_s(\theta_t(q))$。
:::

::: solution exr:vff-two-parameter
由@thm:vff-fundamental-flows，$\hat{c}$在$(0, 0)$附近光滑，所以泰勒定理给出
$$ \hat{c}(s, t) = \hat{p} + \sum_{1 \le k + l \le 2} \frac{s^k t^l}{k! \, l!} \, \partial_s^k \partial_t^l \hat{c}(0, 0) + O\big( (|s| + |t|)^3 \big) . $$
因为对所有$s$有$c(s, 0) = \psi_{-s}\psi_s(p) = p$，所以每个导数$\partial_s^k \hat{c}(0, 0)$都是$0$。又因为$c(0, t) = \theta_{-t}\theta_t(p) = p$，所以每个$\partial_t^l \hat{c}(0, 0)$也是如此。只剩下项$st \, \partial_s \partial_t \hat{c}(0, 0)$。令$s = t$：则$\hat{c}(t, t) = \hat{p} + t^2 \, \partial_s \partial_t \hat{c}(0, 0) + O(t^3)$。由@eq:vff-gap，$t^2$的系数是$[X, Y]^\wedge(\hat{p})$，所以$\partial_s \partial_t \hat{c}(0, 0) = [X, Y]^\wedge(\hat{p})$。
:::

::: solution exr:vff-linear-part
1. 在两幅坐标图中，向量$X_q$的分量分别是$\hat{X}(\mathbf{x})$和$\tilde{X}(\tau(\mathbf{x}))$，其中$\mathbf{x}$是$q$在第一幅坐标图中的坐标。由第2章的基变换公式，分量的变换由雅可比矩阵$D\tau(\mathbf{x})$给出。
2. 用乘积法则对第1项在$\hat{p}$处求导：
$$ D\tilde{X}(\tau(\hat{p})) \, D\tau(\hat{p}) = D^2\tau(\hat{p})\big( \hat{X}(\hat{p}), \cdot \big) + D\tau(\hat{p}) \, D\hat{X}(\hat{p}) . $$
第一项含有$\hat{X}(\hat{p}) = \mathbf{0}$，所以它为零；在右边乘以$D\tau(\hat{p})^{-1}$就得到公式。当$X_p \ne 0$时，$\tau$的二阶导数留在公式中。
3. 这里 $\tau(x) = e^x$ 和 $\tilde{X}(e^x) = e^x$，所以 $\tilde{X}(y) = y$ 和 $X = y \, d/dy$。然后 $D\hat{X} = 0$ 在每一点成立，但 $D\tilde{X} = 1$。第2项的公式会给出 $0$，因此不成立，因为它必须如此，因为 $X$ 没有零点。
:::

::: solution exr:vff-lie
兰兰将无穷小变换写成一阶算子 $Xf = \xi_1(x) \, \partial f/\partial x_1 + \dots + \xi_n(x) \, \partial f/\partial x_n$[@lie1888]。用我们的说法，它是一个向量场 $X$，其分量为 $\xi_i$，作用在函数 $f$上如 @prop:vff-derivation所示。通过积分系统 $dx_i/dt = \xi_i(x)$可得到一个一参数变换群，这就是 $X$的流，如 @prop:vff-one-parameter所示。反之，该群在 $t = 0$处的导数又回到 $Xf$。对于两个这样的算子，他构造出 $X(Yf) - Y(Xf)$，并用圆括号表示。$f$的二阶导数相互抵消，如 @def:vff-lie-bracket所示，因此结果仍是一阶算子。他的主要条件是：当 $r$个独立的无穷小变换 $X_1 f, \dots, X_r f$生成一个 $r$参数变换群时，任意两个变换的括号都是具有常系数的组合 $\sum_s c_{iks} X_s f$。这些常数 $c_{iks}$是李代数的结构常数，而 @prop:vff-rotation-brackets的旋转场是具有 $r = 3$的例子。
:::

::: solution exr:vff-jacobi
Jacobi希望通过对一阶偏微分方程以及这样的方程组进行积分，方法是找到足够多的沿解保持不变的函数[@jacobi1862]。对于两个一阶线性算子$A(f) = \sum_i a_i \, \partial f/\partial x_i$和$B(f) = \sum_i b_i \, \partial f/\partial x_i$，他构造$A(B(f)) - B(A(f))$。每一项$a_i b_j \, \partial^2 f/\partial x_i \partial x_j$都出现两次并相互抵消，因为混合偏导数相等，所以这个组合仍是一阶线性算子。这就是@eq:vff-bracket-coordinates。然后他转向变量$x_i$和$p_i$的两个函数的泊松括号$(f, g)$。在第26节中，他证明形如$((f, g), h)$的三个括号按循环次序相加，其和为$0$。对于由函数$g$定义的算子$f \mapsto (g, f)$，它是@eq:vff-jacobi。这表明两个首次积分的括号仍是首次积分。
:::

::: solution exr:vff-compute
1. 测试`TestOrder`运行此过程。错误与$2.666 \times 10^{-5}$、$1.667 \times 10^{-6}$和$1.042 \times 10^{-7}$有关，针对$n = 10$、$20$和$40$。每次步长加倍，误差除以$16.00 = 2^4$。因此，该方法在步长$h = t/n$时的误差为$O(h^4)$，该方法的阶数为$4$。
2. $\lVert \text{gap} \rVert / t^2$的值大约是$0.6712$、$0.6292$、$0.6067$、$0.5950$、$0.5891$和$0.5861$。它们趋近于$\lVert L_z(\mathbf{q}) \rVert = \sqrt{0.34} \approx 0.583095$，因为$[L_x, L_y] = -L_z$被@eq:vff-rotation-brackets所除。与这个数的差值约为$0.088$、$0.046$、$0.024$、$0.012$、$0.006$和$0.003$，因此在$t$时减半，这是$O(t^3)$在@eq:vff-gap被$t^2$除之后的结果。将间隙除以$t^2$后趋近于向量$-L_z(\mathbf{q}) = (y, -x, 0) = (-0.5, -0.3, 0)$；在$t = 0.00625$时为$(-0.5022, -0.3022, -0.0006)$。
:::

::: solution exr:vff-lean
Mathlib 中的引理`VectorField.lieBracket_swap`是每个赋范空间的如下命题。

```lean
example (V W : ℝ × ℝ → ℝ × ℝ) (x : ℝ × ℝ) :
    VectorField.lieBracket ℝ V W x = - VectorField.lieBracket ℝ W V x :=
  VectorField.lieBracket_swap
```

其证明展开定义：两边分别是 $DW \, V - DV \, W$ 和 $-(DV \, W - DW \, V)$，二者相等。流形上场的括号是 `VectorField.mlieBracket`，通过坐标图定义，而 `VectorField.mlieBracket_swap` 在那里遵循相同的规则。
:::

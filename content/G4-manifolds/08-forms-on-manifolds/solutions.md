---
title: 答案与解法
---

## 自我检测

::: answer chk:dfm-alternating
1. $(dx \wedge dy)(u, v) = 1 \cdot 1 - 2 \cdot 3 = -5$，以及$(dy \wedge dx)(u, v) = 5$。符号为负，所以从$u$到$v$的转向是顺时针的。
2. 取$\mathbf{n} = (2, 0, 1)$的$\alpha(u, v) = \mathbf{n} \cdot (u \times v)$。于是$(i_u \alpha)(w) = \mathbf{n} \cdot (u \times w) = (\mathbf{n} \times u) \cdot w$，当且仅当$u$是$(2, 0, 1)$的倍数时，它对所有$w$都等于$0$。
3. $\binom{4}{2} = 6$，且$\Lambda^5(V^*) = 0$，因为$5 > 4$。
:::

::: answer chk:dfm-forms
1. $(r, t) \mapsto (r\cos t, r\sin t)$的雅可比行列式为$r$，因此$dx \wedge dy = r \, dr \wedge dt$。
2. $\omega_p(e_1, e_2) = \det(e_3, e_1, e_2) = 1$，和 $\omega_p(e_2, e_1) = -1$。
3. 是的。对径映射$a(p) = -p$给出$a^*(z \, dz) = (-z) \, d(-z) = z \, dz$，所以这个形式在$p$和$-p$处，对经$da$配对的向量取值相同，因此它下降。
:::

::: answer chk:dfm-pullback
1. $c^*(x \, dx + y \, dy) = \cos t \, (-\sin t) \, dt + \sin t \cos t \, dt = 0$。由规则4，$x \, dx + y \, dy = d\big( \frac12 (x^2 + y^2) \big)$拉回为常数$\frac12$的$d$，即$0$。
2. $\det \begin{pmatrix} 1 & 1 \\ v & u \end{pmatrix} = u - v$，所以$F^*(dx \wedge dy) = (u - v) \, du \wedge dv$。它在直线$u = v$上为$0$，而$F$沿这条直线把平面折叠。
3. $da_p(v) = -v$，所以$(a^*\omega)_p(v, w) = \omega_{-p}(-v, -w) = \det(-p, -v, -w) = -\det(p, v, w) = -\omega_p(v, w)$。
:::

::: answer chk:dfm-exterior-derivative
1. $d(xy \, dz) = y \, dx \wedge dz + x \, dy \wedge dz$。于是它的$d$是$dy \wedge dx \wedge dz + dx \wedge dy \wedge dz = 0$。
2. $d\omega = dx \wedge dy$，所以 $d\omega(X, Y) = 1 \cdot x - 0 \cdot 0 = x$。在右边，$X(\omega(Y)) = \partial_x(x^2) = 2x$和$Y(\omega(X)) = 0$。也$[X, Y] = \partial_y$，所以$\omega([X, Y]) = x$。右边是$2x - 0 - x = x$。
3. 首先，$\eta$是$1$维流形上的$1$-形式，因此$d\eta$是该流形上的$2$-形式，且为$0$。其次，$d\eta = \iota^* d(x \, dy) = \iota^*(dx \wedge dy)$，由于直线的$\Lambda^2$为$0$，所以该式为$0$。
:::

::: answer chk:dfm-cartan
1. $i_X(dx \wedge dy) = x \, dy$，所以$\mathcal{L}_X(dx \wedge dy) = d(x \, dy) + i_X(0) = dx \wedge dy$。该流给出$\theta_t^*(dx \wedge dy) = d(e^t x) \wedge dy = e^t \, dx \wedge dy$，在$t = 0$处的导数为$dx \wedge dy$。
2. 矢量场$(x, -y, 0)$的散度为$1 - 1 + 0 = 0$，所以由@prop:dfm-divergence-free可知，它的流保持体积。矢量场$(x, y, z)$的散度为$3$，而它的流$e^t p$把体积乘以$e^{3t}$。
3. 若$d\omega = 0$，则由卡当公式可得$\mathcal{L}_X \omega = d(i_X \omega)$。
:::

::: answer chk:dfm-closed-exact
1. $d\eta = 2 \, dx \wedge dy \ne 0$，所以$\eta$不闭合。它在$S^1$上的拉回是$d\theta$，由@prop:dfm-angle-form可知该式闭合但不恰当。
2. 取$\gamma(t) = (\cos t, \sin t)$，则形式$(1 + x) \, d\theta$拉回为$dt + \cos t \, dt$。函数$f = y$满足$\gamma^* df = \cos t \, dt$。所以$f = y$，并且$c = 1$。
3. $d(x \, dy \wedge dz) = dx \wedge dy \wedge dz \ne 0$，所以这个形式甚至不是闭合的。
:::

::: answer chk:dfm-maxwell
1. $F = 2 \, dx \wedge dy + dz \wedge dt$。它的系数是常数，所以$dF = 0$。
2. $A = x \, dy - y \, dx$满足$dA = 2 \, dx \wedge dy$。本也有$A = 2x \, dy$。两者之差为$d(xy)$，这是一次规范变换。
3. ${\star}(dx \wedge dt) = dy \wedge dz$，且${\star}(dy \wedge dz) = -dx \wedge dt$。所以${\star}{\star}(dx \wedge dt) = -dx \wedge dt$。
:::

::: answer chk:dfm-symplectic
1. $X_H = p \, \partial_q - q \, \partial_p$。它的积分曲线为$q = r\cos(t - t_0)$，$p = -r\sin(t - t_0)$，即$0$处顺时针旋转、角速度为$1$的圆。
2. $\omega$是闭形式，因为它的系数是常数。取$v = (a, b, c, e)$，则$i_v \omega = a \, dy - b \, dx + c \, dw - e \, dz$，它仅在$v = 0$时为$0$。两个交叉项相等，因为$2$-形式可交换，并且$\omega \wedge \omega = 2 \, dx \wedge dy \wedge dz \wedge dw$。
3. 绕$x$轴旋转的场为$X = -z \, \partial_y + y \, \partial_z$。循环变换$(x, y, z) \mapsto (y, z, x)$是一次旋转，因此保持$\omega$，并把@sec:dfm-symplectic的$H = z$情形化为这一情形。
:::

## 练习题

::: solution exr:dfm-wedge-compute
1. $(dx + dy) \wedge (dx - dy) = -dx \wedge dy + dy \wedge dx = -2 \, dx \wedge dy$。该程序包对这个乘积输出`(-2) dx1^dx2`。
2. $dy \wedge dy$和$dz \wedge dz$这两项为$0$，并且$dz \wedge dy = -dy \wedge dz$。所以乘积为$dx \wedge dy - dx \wedge dz - 3 \, dy \wedge dz$。
3. $(dx \wedge dy)^2$和$(dz \wedge dw)^2$这两个平方项为$0$。两个交叉项相等，因为$2$-形式可交换。所以乘积为$2 \, dx \wedge dy \wedge dz \wedge dw$。
:::

::: solution exr:dfm-wedge-eval
1. $(dx \wedge dy)(u, v) = 1 \cdot 1 - 0 \cdot 0 = 1$ 和 $(dy \wedge dz)(u, v) = 0 \cdot 1 - 2 \cdot 1 = -2$。所以 $\alpha(u, v) = 1 - 6 = -5$。
2. $dy \wedge dz$、$dz \wedge dx$和$dx \wedge dy$的系数给出$n = (3, 0, 1)$。接着$u \times v = (-2, -1, 1)$，并$n \cdot (u \times v) = -6 + 0 + 1 = -5$。
3. $\alpha(u, v) = 0$当且仅当$u \times v$与$n$正交，也就是说，当$u$和$v$张成的平面包含$n$时。例如$u = (3, 0, 1)$和$v = (0, 1, 0)$：$\alpha(u, v) = 3 + 3 \cdot (-1) = 0$。所有这样的平面都包含过$n$的直线。
:::

::: solution exr:dfm-interior
1. $i_{\partial_x}(dx \wedge dy) = dy$，程序包对此加以确认。对于旋转场，$i_X(dx \wedge dy) = X^x \, dy - X^y \, dx = -y \, dy - x \, dx$。
2. $i_{\partial_x}(dx \wedge dy \wedge dz) = dy \wedge dz$。对于径向场，$x \, dy \wedge dz - y \, dx \wedge dz + z \, dx \wedge dy$，即$\Phi$。
3. $i_X(dy \wedge dz) = y \, dz - z \, dy$、$i_X(dz \wedge dx) = z \, dx - x \, dz$和$i_X(dx \wedge dy) = x \, dy - y \, dx$。所以$i_X \Phi = x(y \, dz - z \, dy) + y(z \, dx - x \, dz) + z(x \, dy - y \, dx) = 0$。
:::

::: solution exr:dfm-polar-pullback
利用$P^*dx = \cos t \, dr - r \sin t \, dt$和$P^*dy = \sin t \, dr + r \cos t \, dt$：
$$ P^*(x \, dy - y \, dx) = r^2 \, dt , \qquad P^*(x \, dx + y \, dy) = r \, dr , \qquad P^*(dx \wedge dy) = r \, dr \wedge dt . $$
$P$的雅可比行列式为$r \cos^2 t + r \sin^2 t = r$，正如@prop:dfm-top-pullback所预言的那样。
:::

::: solution exr:dfm-curl-grad
由@eq:dfm-grad-curl-div、$df = \omega_{\operatorname{grad} f}$和$d\omega_F = \Phi_{\operatorname{curl} F}$可知。所以$d(df) = \Phi_{\operatorname{curl} \operatorname{grad} f}$成立，而通量形式只有在场为$0$时才是$0$。同样地，$d(\Phi_G) = (\operatorname{div} G) \, \mathrm{vol}$与$G = \operatorname{curl} F$一起给出$\operatorname{div} \operatorname{curl} F = 0$。

对于$f = x^2 y z$，$\operatorname{grad} f = (2xyz, x^2 z, x^2 y)$，其旋度是$(x^2 - x^2, 2xy - 2xy, 2xz - 2xz) = 0$。对于$F = (yz, xz^2, x^3)$，$\operatorname{curl} F = (-2xz, y - 3x^2, z^2 - z)$，其散度是$-2z + 1 + 2z - 1 = 0$。
:::

::: solution exr:dfm-angle-not-exact
1. 利用$r^2 = x^2 + y^2$、$\partial_x(x/r^2) = (y^2 - x^2)/r^4$和$\partial_y(-y/r^2) = (y^2 - x^2)/r^4$。$dx \wedge dy$在$d(d\theta)$中的系数是它们的差，即$0$。
2. $c^* df = d(f \circ c)$，所以$\int_0^{2\pi} c^* df = f(c(2\pi)) - f(c(0)) = 0$。@fig:dfm-angle的图（b）表明，沿$A$的连续角增加$2\pi$，所以$d\theta$在$A$上的积分为$2\pi$。
3. 在$x > 0$上，$f = \arctan(y/x)$满足$df = (x \, dy - y \, dx)/(x^2 + y^2)$。所以$d\theta$在那里是恰当形式，由第2部分可知，它沿闭回路$B$的积分为$0$。
:::

::: solution exr:dfm-sphere-stereo
1. 在北极点，$\omega = dx \wedge dy$定义在$(x, y)$-平面上，而$0$处的$d\psi_S$是映到该平面上的$2$倍恒等映射。所以在$0$处，$\psi_S^*\omega = 4 \, dw_1 \wedge dw_2$。
2. 过渡映射$\tau(u) = u/\lvert u \rvert^2$是自身的逆，并且在$0$之外$\psi_S = \psi_N \circ \tau$。它的雅可比矩阵$(I - 2\hat{u}\hat{u}^T)/\lvert u \rvert^2$的特征值为$-\lvert u \rvert^{-2}$和$\lvert u \rvert^{-2}$，所以$\det D\tau(u) = -\lvert u \rvert^{-4}$。由@prop:dfm-top-pullback和@eq:dfm-area-stereo可知，
$$ \psi_S^*\omega = \tau^*\psi_N^*\omega = \frac{-4}{(1 + \lvert w \rvert^{-2})^2} \cdot \big( -\lvert w \rvert^{-4} \big) \, dw_1 \wedge dw_2 = \frac{4}{(1 + \lvert w \rvert^2)^2} \, dw_1 \wedge dw_2 . $$
在$w = 0$处，第1部分给出同样的值。
3. 过渡映射$\tau$的雅可比行列式为负，所以两个坐标图相对于$\omega$以相反的方向转向。第9章把这样的一对坐标图称为定向相反的坐标图。
:::

::: solution exr:dfm-cartan-functions
1. $i_X f = 0$，所以右边为$i_X(df) = Xf = \mathcal{L}_X f$。对于$df$，右边为$d(i_X df) + i_X(d \, df) = d(Xf)$，由规则3它等于$\mathcal{L}_X df$。
2. $i_X(x \, dy) = x^2$和$d(x \, dy) = dx \wedge dy$，且$i_X(dx \wedge dy) = -y \, dy - x \, dx$。所以$\mathcal{L}_X(x \, dy) = 2x \, dx - x \, dx - y \, dy = x \, dx - y \, dy$。由@eq:dfm-lie-coordinates得$(Xx) \, dy + x \, dX^y = -y \, dy + x \, dx$，结果相同。
3. $\mathcal{L}_X(dx \wedge dy) = d(-x \, dx - y \, dy) = 0$。平面的旋转保持面积。
:::

::: solution exr:dfm-pendulum
1. $dH = \sin q \, dq + p \, dp$，且@eq:dfm-hamilton-equations给出$X_H = p \, \partial_q - \sin q \, \partial_p$。然后$X_H H = p \sin q - \sin q \, p = 0$。
2. 在曲线上，$\sin(q/2) = k \sin s$，因此$\cos q = 1 - 2k^2 \sin^2 s$和$\frac12 p^2 = 2k^2 \cos^2 s$。然后$H = 2k^2 - 1$。在$p = \pm 2\cos(q/2)$上，$\frac12 p^2 = 2\cos^2(q/2) = 1 + \cos q$，所以$H = 1$。
3. $X_H = 0$，其中$p = 0$且$\sin q = 0$：底部是$q = 0$且$H = -1$，这是$H$的最小值；顶部是$q = \pi$且$H = 1$，它位于分界线上。
4. $X_H = -z \, \partial_y + y \, \partial_z$，绕$x$轴的旋转，如@chk:dfm-symplectic所示。
:::

::: solution exr:dfm-torus-forms
1. $F^*d\theta = 2 \, d\theta + d\varphi$，且$F^*d\varphi = d\theta + d\varphi$。所以$F^*(d\theta \wedge d\varphi) = (2 \, d\theta + d\varphi) \wedge (d\theta + d\varphi) = 2 \, d\theta \wedge d\varphi + d\varphi \wedge d\theta = d\theta \wedge d\varphi$。
2. $a \, d\theta + b \, d\varphi$在圆$\varphi = 0$上的积分为$2\pi a$，在$\theta = 0$上的积分为$2\pi b$。恰当形式沿每条闭曲线的积分都是$0$，所以$a = b = 0$。
3. 由第2部分可知，$F^*d\theta = 2 \, d\theta + d\varphi$不是恰当形式。矩阵$\begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$的行列式为$1$，其逆矩阵$\begin{pmatrix} 1 & -1 \\ -1 & 2 \end{pmatrix}$的元素都是整数。所以$F$是一个微分同胚，而第1部分表明它保持$d\theta \wedge d\varphi$。
:::

::: solution exr:dfm-prove-d
1. 设$\tau = \tilde\varphi \circ \varphi^{-1}$为$\varphi(U \cap \tilde U)$上的映射。则$(\varphi^{-1})^*\omega = \tau^*(\tilde\varphi^{-1})^*\omega$，且由@thm:pullback-commutes-d可得$d\big( (\varphi^{-1})^*\omega \big) = \tau^* d\big( (\tilde\varphi^{-1})^*\omega \big)$。应用$\varphi^*$，并使用$\varphi^* \tau^* = (\tau \circ \varphi)^* = \tilde\varphi^*$。由此得到$d_\varphi \omega = d_{\tilde\varphi} \omega$。所以这些局部算子在重叠区域上一致，并定义了$M$上的$d$。
2. 把$Y$替换为$fY$。则$X(\omega(fY)) = (Xf) \, \omega(Y) + f \, X(\omega(Y))$且$fY(\omega(X)) = f \, Y(\omega(X))$。此外$[X, fY] = (Xf) \, Y + f \, [X, Y]$。含$Xf$的项相消，其余部分是$f$乘以右边。
3. 由反对称性，右边对$X$也是$C^\infty(M)$-线性的。若$Y_p = 0$，在$p$附近把形式写作$Y = \sum_i Y^i \partial_i$，其中$Y^i(p) = 0$，再乘以一个在$p$附近等于$1$的隆起函数（bump function）。由函数上的线性性可得，在$p$处的值为$0$。所以在$p$处的值只依赖于$X_p$和$Y_p$，并且是它们的一个交替双线性映射，即一个$2$-形式。
:::

::: solution exr:dfm-prove-cartan
1. $\mathcal{L}_X(f \, dg) = (Xf) \, dg + f \, d(Xg)$。另一方面，$d(i_X(f \, dg)) = d(f \, Xg) = (Xg) \, df + f \, d(Xg)$，且$i_X(df \wedge dg) = (Xf) \, dg - (Xg) \, df$。两者之和为$(Xf) \, dg + f \, d(Xg)$。
2. 设 $D = \mathcal{L}_X i_Y - i_Y \mathcal{L}_X$。由于 $\mathcal{L}_X$是导算子，$i_Y$是次数为 $-1$的反导算子，故 $D$是次数为 $-1$的反导算子。在函数上，$D f = 0 - i_Y(Xf) = 0$。在 $df$上，$D(df) = X(Yf) - i_Y d(Xf) = X(Yf) - Y(Xf) = [X, Y] f = i_{[X, Y]} df$。一个次数为 $-1$且在函数上满足 $0$的反导算子是函数上的线性算子，因此在局部坐标系中，它由其在 $dx^i$上的取值决定。两边在此处一致。
3. $\mathcal{L}_X \mathcal{L}_Y - \mathcal{L}_Y \mathcal{L}_X$是一个次数为$0$的局部导数，它与$d$可交换。在函数上，它是$X(Yf) - Y(Xf) = [X, Y] f$。根据@thm:dfm-cartan证明中的论证，它等于$\mathcal{L}_{[X, Y]}$。
:::

::: solution exr:dfm-gauge
1. $d(\vec{A} \cdot dx)$具有空间部分$\Phi_{\operatorname{curl} \vec{A}}$和时间部分$\sum_i \partial_t A_i \, dt \wedge dx^i = -(\partial_t \vec{A} \cdot dx) \wedge dt$。也$d(-\phi \, dt) = -(\nabla\phi \cdot dx) \wedge dt$。与@eq:dfm-maxwell-form比较：$B = \operatorname{curl} \vec{A}$和$E = -\nabla\phi - \partial_t \vec{A}$。
2. $dF = d(dA) = 0$，所以由@prop:dfm-maxwell、$\operatorname{div} B = 0$和$\operatorname{curl} E + \partial_t B = 0$可得。直接地，这些是$\operatorname{div} \operatorname{curl} \vec{A} = 0$和$-\operatorname{curl} \operatorname{grad} \phi - \partial_t \operatorname{curl} \vec{A} + \partial_t \operatorname{curl} \vec{A} = 0$。
3. $d(A + df) = dA$。这一变化是$\phi \mapsto \phi - \partial_t f$和$\vec{A} \mapsto \vec{A} + \nabla f$。
4. $F = 2 \, dx \wedge dy + dz \wedge dt$，且$A = -y \, dx + x \, dy + z \, dt$有$dA = F$。所以$\phi = -z$和$\vec{A} = (-y, x, 0)$。检查：$-\nabla\phi = (0, 0, 1)$和$\operatorname{curl}(-y, x, 0) = (0, 0, 2)$。
:::

::: solution exr:dfm-canonical-nondegenerate
1. 余矢是$\xi = \sum_i p_i \, dq^i = \sum_j \big( \sum_i p_i \, \partial q^i/\partial \tilde{q}^j \big) d\tilde{q}^j$，它给出$\tilde{p}_j$。在$T^*M$上，$d\tilde{q}^j = \sum_l (\partial \tilde{q}^j / \partial q^l) \, dq^l$。因此$\sum_j \tilde{p}_j \, d\tilde{q}^j = \sum_{i, l} p_i \big( \sum_j \frac{\partial q^i}{\partial \tilde{q}^j} \frac{\partial \tilde{q}^j}{\partial q^l} \big) dq^l = \sum_i p_i \, dq^i$，因为两个雅可比矩阵互为逆矩阵。
2. 假设对某个$v \ne 0$有$\omega(v, \cdot) = 0$，并把$v = e_1$扩充为基$e_1, \dots, e_{2n}$。由@eq:dfm-wedge，$\omega^n(e_1, \dots, e_{2n})$是指标的一种划分的各对上的$n$值$\omega(e_a, e_b)$的乘积之和。每个乘积都包含一个值$\pm\omega(e_1, e_b) = 0$。因此在一个基上$\omega^n = 0$，并且$\omega^n = 0$。
3. 由@eq:dfm-canonical可知，$\omega^n$是$\pm n!$倍的$2n$型基形式，这并非$0$。由第2部分可知，$\omega$在每一点处是非退化的。
:::

::: solution exr:dfm-cartan1899
1. $d\alpha = df \wedge dg$，所以 $\alpha \wedge d\alpha = f \, dg \wedge df \wedge dg = 0$。
2. $d\alpha = -dp \wedge dx = dx \wedge dp$，以及$\alpha \wedge d\alpha = dz \wedge dx \wedge dp - p \, dx \wedge dx \wedge dp = dz \wedge dx \wedge dp$，在任何点上都不等于$0$。由第1部分可知，$\alpha$在任何开集上都不是$f \, dg$。
3. $g_1 = z$、$f = -p$和$g_2 = x$。因此$\alpha$需要三个函数，对于定义在$\mathbb{R}^3$上的$1$-形式而言，最多需要三个函数。
4. 卡丹写出$\omega'$，作为由其系数微分构成的外微分表达式$\omega$的导出形式。这就是我们的$d\omega$。
:::

::: solution exr:dfm-maxwell1865
1. $\operatorname{div} B = \partial_y \cos(z - t) = 0$、$\operatorname{curl} E = (0, -\sin(z - t), 0)$和$\partial_t B = (0, \sin(z - t), 0)$，所以$\operatorname{curl} E + \partial_t B = 0$和$dF = 0$由@eq:dfm-maxwell-df得出。对于${\star}F$，将$E$替换为$-B$，并将$B$替换为$E$：$\operatorname{div} E = 0$，以及$\operatorname{curl} B = (\sin(z - t), 0, 0) = \partial_t E$。所以$d{\star}F = 0$。
2. 利用$\rho = 0$，$\operatorname{curl} \operatorname{curl} E = \nabla(\operatorname{div} E) - \Delta E = -\Delta E$。利用$J = 0$，$\operatorname{curl} \operatorname{curl} E = -\partial_t \operatorname{curl} B = -\partial_t^2 E$。因此$\partial_t^2 E = \Delta E$，在我们的单位制中是一个速度为$1$的波。
3. 麦克斯韦将韦伯与库仑单位的比值，$v = 310{,}740{,}000$米每秒，与菲索测得的光速$314{,}858{,}000$、傅科测得的光速$298{,}000{,}000$，以及由恒星视差得出的光速$308{,}000{,}000$进行比较。
:::

::: solution exr:dfm-compute
1. 程序打印`(x2) dx1^dx3 + (x1) dx2^dx3 + (-2*x4) dx1^dx4`和`0`。手动计算得$d(x_1 x_2) \wedge dx_3 = x_2 \, dx_1 \wedge dx_3 + x_1 \, dx_2 \wedge dx_3$，和$d(x_4^2) \wedge dx_1 = 2x_4 \, dx_4 \wedge dx_1 = -2x_4 \, dx_1 \wedge dx_4$。
2. 所有$200$形式都能精确给出$d(dw) = 0$，因为系数是具有整数系数的多项式，且混合偏导数相等。
3. 所有$100$次试验都得到$\mathcal{L}_X w = d(i_X w) + i_X(dw)$，也得到$\mathcal{L}_X(dw) = d(\mathcal{L}_X w)$。
4. 利用$q = (x_1, x_2)$和$p = (x_3, x_4)$，该包提供$\omega \wedge \omega = -2 \, dx_1 \wedge dx_2 \wedge dx_3 \wedge dx_4$。这是@eq:dfm-canonical用于$n = 2$，伴有$(-1)^1 \, 2! = -2$。
:::

::: solution exr:dfm-lean
该引理`extDeriv_extDeriv`需要$C^2$类的光滑性以及`minSmoothness ℝ 2 ≤ 2`条件，这由`simp`证明了。

```lean
example {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] {k : ℕ}
    (ω : E → E [⋀^Fin k]→L[ℝ] ℝ) (hω : ContDiff ℝ 2 ω) :
    extDeriv (extDeriv ω) = 0 := by
  exact extDeriv_extDeriv hω (by simp)
```
:::

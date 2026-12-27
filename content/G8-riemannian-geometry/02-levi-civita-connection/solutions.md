---
title: 答案与解法
---

## 自我检测

::: answer chk:lcc-opening
1. 对于$\lvert \cos\varphi \rvert = 1/\sqrt{2}$，所以$\varphi = 45^\circ$和$\varphi = 135^\circ$。
2. $\partial_y = \sin\theta \, \partial_r + \frac{\cos\theta}{r} \, \partial_\theta$的成分$\sin\theta$和$\cos\theta/r$不是常数。
3. $f = 1 + y$. 然后 $[fX, Y] = -(Yf) X = -\partial_x$，但 $[X, Y] = 0$。
:::

::: answer chk:lcc-connections
1. 由@prop:lcc-affine可知，第一个是联络：额外项对$X$和$Y$中的函数是线性的。第二个不是。它在乘积法则中有$2(Xf) Y$。
2. 将$a = e^h$代入@eq:lcc-change-of-frame，得$\omega' = \omega + dh$。
3. $\partial_r = e_1$和$\partial_\theta = r e_2$。所以$\nabla \partial_r = d\theta \, e_2 = \frac{1}{r} \, d\theta \, \partial_\theta$和$\nabla \partial_\theta = dr \, e_2 - r \, d\theta \, e_1 = \frac{1}{r} \, dr \, \partial_\theta - r \, d\theta \, \partial_r$。所以$\Gamma^\theta_{r\theta} = \Gamma^\theta_{\theta r} = 1/r$和$\Gamma^r_{\theta\theta} = -r$。其余的是$0$。
:::

::: answer chk:lcc-curves
1. $D_t s = -(\sin t) u + (\cos t) v$是$E_p$中的普通导数。平行截面是常值截面。
2. 转一圈，向量转过$-2\pi\cos\varphi$。只有当$\varphi = 90^\circ$时，这个角才是$2\pi$在$0 < \varphi < \pi$上的整数倍。转两圈后，条件是$2\cos\varphi \in \mathbb{Z}$，所以$\varphi = 60^\circ$、$90^\circ$或$120^\circ$。
3. 方程 $\dot{y} = -\alpha(c') y$给出 $P_c = e^{-\int_c \alpha}$。
:::

::: answer chk:lcc-induced
1. 也就是说，由规则4，$(\nabla_X \mathrm{id})(s) = \nabla_X s - \nabla_X s = 0$。
2. $(\nabla_{\partial_i} dx^k)(\partial_j) = \partial_i(\delta^k_j) - dx^k(\Gamma^l_{ij} \partial_l) = -\Gamma^k_{ij}$. 所以 $\nabla_{\partial_i} dx^k = -\Gamma^k_{ij} \, dx^j$.
3. $P_c$垂直于@prop:lcc-metric。取沿$c$的一个定向正交基。在此基下，从$c(a)$到$c(t)$的平行移动的行列式在$t$处连续，其值为$\pm 1$，且初始值为$1$。因此，在终点处其值为$1$。在$c(a) = c(b)$处的两个基之间相差一个行列式为$1$的映射，故$\det P_c = 1$。
:::

::: answer chk:lcc-curvature
1. $A \wedge A = 0$，因为只有$A^1_2$不是$0$。所以$\Omega^1_2 = dx \wedge dy$和其他项都是$0$。
2. $\omega$是反对称的，所以$d\omega$也是。而$\omega^i_k \wedge \omega^k_j = \omega^k_i \wedge \omega^j_k = -\omega^j_k \wedge \omega^k_i$，因此$\omega \wedge \omega$是反对称的。所以$\Omega$也是。
3. 在长度为$1$的标架中，$1 \times 1$矩阵$\omega$是反对称的，因此它是$0$。
:::

::: answer chk:lcc-holonomy
1. 对于平凡联络，其值为$\{ 1 \}$。对于莫比乌斯带，其值为$\{ 1, -1 \}$。
2. 该群由$e^{-2\pi ia}$生成。它有限当且仅当$a$为有理数。
3. 由@thm:lcc-flat-bundles，它们（在同构意义下）对应矩阵$B = \rho(\gamma)$，其中$B^2 = 1$。这样的矩阵可对角化，特征值为$1$和$-1$。$-1$的重数是$0, 1, \dots, r$，所以有$r + 1$个丛。
:::

::: answer chk:lcc-levi-civita
1. 它是度量的，因为$\langle X \times Y, Z \rangle + \langle Y, X \times Z \rangle = 0$。挠率是$X \times Y - Y \times X = 2 X \times Y$。
2. 与$g$相同的联络。把@eq:lcc-koszul的两边都乘以$c^2$。
3. $f = r$给出$\Gamma^r_{\theta\theta} = -r$和$\Gamma^\theta_{r\theta} = \Gamma^\theta_{\theta r} = 1/r$，与第2.2节相同。
:::

::: answer chk:lcc-frames
1. $d\theta^1 = \frac{1}{y^2} \, dx \wedge dy$和$d\theta^2 = 0$。形式$\omega^2_1 = dx/y$满足@eq:lcc-cartan-first：$\omega^2_1 \wedge \theta^2 = \frac{1}{y^2} \, dx \wedge dy$和$\omega^2_1 \wedge \theta^1 = 0$。
2. $\operatorname{Hess} f(\partial_r, \partial_r) = 1$、$\operatorname{Hess} f(\partial_r, \partial_\theta) = 0$和$\operatorname{Hess} f(\partial_\theta, \partial_\theta) = -\Gamma^r_{\theta\theta} \, r = r^2$。所以$\operatorname{Hess} f = g$。
3. $\Delta f$在$M$上的积分是$0$，由@prop:lcc-divergence得出，而$1$的积分是$M$的体积，该体积为正。
:::

::: answer chk:lcc-computing
1. $\sin x + \varepsilon \cos x$和$1/x - \varepsilon/x^2$。
2. 误差大约缩小为$10^4$倍，因此约为$3.9 \cdot 10^{-9}$。
:::

## 练习题

::: solution exr:lcc-half-space
这里$g_{ij} = \delta_{ij}/z^2$，只有$\partial_z g_{ii} = -2/z^3$不是$0$。取$g^{ii} = z^2$，则
$$ \Gamma^x_{xz} = \Gamma^x_{zx} = \Gamma^y_{yz} = \Gamma^y_{zy} = \Gamma^z_{zz} = -\frac{1}{z} , \qquad \Gamma^z_{xx} = \Gamma^z_{yy} = \frac{1}{z} , $$
其余的都是$0$。
:::

::: solution exr:lcc-meridian
由@eq:lcc-sphere-forms，在$\partial_\varphi$上$\omega = 0$，因此沿经线，标架$e_1, e_2$是平行的。在赤道上$\cos\varphi = 0$，所以标架在那里也是平行的。因此在整个路径上，向量与向南方向的夹角是常数。在极点处，第二条经线的向南方向是第一条经线的向南方向转过$\alpha$。所以向量转过了$\alpha$。这就是三角形的面积，即$\alpha \int_0^{\pi/2} \sin\varphi \, d\varphi = \alpha$。
:::

::: solution exr:lcc-radial-divergence
这里 $\sqrt{G} = f$，所以 @eq:lcc-divergence 得到 $\frac{1}{f}(rf)' = 1 + rf'/f$。三个结果分别是 $2$、$1 + r \cot r$ 和 $1 + r \coth r$。在 $r = 0.8$ 时，它们变为 $2$、$1.776972$ 和 $2.204753$。
:::

::: solution exr:lcc-three-operators
第一个是连接，因为$\langle X, Y \rangle \partial_x$在两个变量上对函数是线性的。第二个在$Y$上不具备可加性：对于$Y = 0$，它给出$X$，而不是$0$。第三个在$X$上不具备可加性：对于$X$和$-X$，项$|X| Y$相加得到$2|X| Y$，而不是$0$。
:::

::: solution exr:lcc-prove-metric
*1 和 3。* 设$(s_i)$是正交标架。把$s = s_j$和$u = s_i$代入@eq:lcc-metric。左边是$0$，右边是$\langle \omega^k_j(X) s_k, s_i \rangle + \langle s_j, \omega^k_i(X) s_k \rangle = \omega^i_j(X) + \overline{\omega^j_i(X)}$。所以 1 推出 3。若 3 成立，则对框架的截面有@eq:lcc-metric。当$s$或$u$乘以函数时，@eq:lcc-metric的两边变化方式相同，所以它对所有截面都成立。

*3 推出 *2。设 $y$ 和 $z$ 为两个平行截面沿 $c$ 在正交基下的分量，且设 $B = \omega(c')$。则 $\dot{y} = -By$ 和 $\dot{z} = -Bz$。因此 $\frac{d}{dt} \sum_i y^i \bar{z}^i = -\sum_{i,j} (B^i_j + \overline{B^j_i}) \, y^j \bar{z}^i = 0$。

*2 推出 1。* 设$c$是一条曲线，满足$c'(0) = X_p$。沿$c$平行移动$E_p$的一组规范正交基。由 2，这给出规范正交的平行截面$u_i(t)$。沿$c$写出$s = y^i u_i$和$u = z^i u_i$。则$\langle s, u \rangle = \sum_i y^i \bar{z}^i$，并且$D_t s = \dot{y}^i u_i$，$D_t u = \dot{z}^i u_i$。这个和在$0$处的导数为@eq:lcc-metric，其中$p$。
:::

::: solution exr:lcc-stereographic-frame
1. 令$\theta^1 = e^u dx$和$\theta^2 = e^u dy$，其中$u = \log 2 - \log(1 + x^2 + y^2)$。于是$d\theta^1 = -u_y e^u \, dx \wedge dy$和$d\theta^2 = u_x e^u \, dx \wedge dy$。形式$\omega^2_1 = u_x \, dy - u_y \, dx$满足@eq:lcc-cartan-first。所以
$$ \omega^2_1 = \frac{2(y \, dx - x \, dy)}{1 + x^2 + y^2} , \qquad d\omega^2_1 = (u_{xx} + u_{yy}) \, dx \wedge dy = -\frac{4 \, dx \wedge dy}{(1 + x^2 + y^2)^2} = -\theta^1 \wedge \theta^2 . $$
2. 由@eq:lcc-sphere-curvature，对每个规范正交标架都有$d\omega^2_1 = \Omega^2_1 = -\theta^1 \wedge \theta^2$，因为改变定向会使两边都乘以因子$-1$。假设$S^2$上存在标架。那么$\omega^2_1$是$S^2$上的$1$-形式，并且由@thm:stk-stokes有$\int_{S^2} d\omega^2_1 = 0$。但$\theta^1 \wedge \theta^2$是面积形式乘以一个常数符号，即$\pm$。所以积分等于$\pm 4\pi$，矛盾。
:::

::: solution exr:lcc-critical-hessian
1. 由@eq:lcc-hessian，有$\operatorname{Hess} f(X, Y) = X(Yf) - df(\nabla_X Y)$，且$df_p = 0$。所以在$p$处它是$X(Yf)$，其中不含度量。
2. 设 $f(x) = x$。对于度量 $dx^2$，其海森矩阵为 $0$。对于 $h(x)^2 dx^2$，其符号为 $h'/h$，因此 $\operatorname{Hess} f(\partial_x, \partial_x) = -h'/h$。选项 $h = e^x$ 和 $h = e^{-x}$ 分别得到 $-1$ 和 $1$。
:::

::: solution exr:lcc-product
让$X, X'$来自$M$，让$Y, Y'$来自$N$。所有括号$[X, Y]$消失，且$\langle X, X' \rangle$沿$N$保持不变。由@eq:lcc-koszul可知，$\nabla_X X'$是$M$上的场的提升，$\nabla_Y Y'$是$N$上场的提升，且$\nabla_X Y = \nabla_Y X = 0$。例如，$2 \langle \nabla_X X', Y \rangle = -Y \langle X, X' \rangle = 0$。

所以 $R(X, Y) X' = \nabla_X \nabla_Y X' - \nabla_Y \nabla_X X' = 0 - 0$，因为 $\nabla_X X'$来自 $M$。同样地 $R(X, Y) Y' = 0$。提升的场张成每个切空间，因此 $R(X, Y) = 0$。
:::

::: solution exr:lcc-conformal
1. 在@eq:lcc-koszul中对于$g'$，第一项是$X(e^{2u} \langle Y, Z \rangle) = e^{2u} \big( X \langle Y, Z \rangle + 2(Xu) \langle Y, Z \rangle \big)$，依此类推。除以$2e^{2u}$：
$$ \langle \nabla'_X Y, Z \rangle = \langle \nabla_X Y, Z \rangle + (Xu) \langle Y, Z \rangle + (Yu) \langle Z, X \rangle - (Zu) \langle X, Y \rangle . $$
由于$Zu = \langle \operatorname{grad} u, Z \rangle$，这是@eq:lcc-conformal。
2. 仅适用于常数$u$。若联络一致，则在一点取$X = Y$与$\langle X, X \rangle = 1$：$2(Xu) X = \operatorname{grad} u$。与$X$的内积得$2 Xu = Xu$，因此对每个单位向量有$Xu = 0$。
:::

::: solution exr:lcc-same-curves
由@prop:lcc-affine，$A(X, Y) = \nabla'_X Y - \nabla_X Y$是张量。挠率相同，所以$A(X, Y) - A(Y, X) = 0$。设$v \in T_pM$。在坐标系中，$D_t c' = 0$是关于$c$的二阶微分方程，所以在$t = 0$附近有解，且$c'(0) = v$。由假设，$D'_t c' = 0$也成立。由@eq:lcc-along-chart，$0 = D'_t c' - D_t c' = A(c', c')$。所以对每个$v$，都有$A(v, v) = 0$。于是$2A(v, w) = A(v + w, v + w) - A(v, v) - A(w, w) = 0$。
:::

::: solution exr:lcc-parallel-sections
1. 固定$p$。平行截面$s$对从$p$出发的每条曲线$c$，都满足$s(c(1)) = P_c \, s(p)$。所以$s \mapsto s(p)$是单射线性映射$\mathcal{P} \to E_p$。
2. 如果$\nabla$是平坦的，那么由@thm:lcc-flat-bundles，带联络的$E$同构于$M \times \mathbb{R}^r$，因为基本群是平凡的。常截面给出$\dim \mathcal{P} = r$。反之，设$s_1, \dots, s_r$是$\mathcal{P}$的一组基。由第1部分，它们的值在每一点都线性无关。所以它们是平行标架，由@thm:lcc-flat，$\nabla$是平坦的。
3. 带有$\rho(1) = -1$的莫比乌斯带。一个平行截面会有$s(p) = -s(p)$。
:::

::: solution exr:lcc-line-bundle
1. 由@exr:lcc-parallel-sections可知，存在一个非$0$的平行截面。它没有零点，因为$P_c$是同构。一个处处非零的截面是线丛的框架。
2. 线丛上度量联络的曲率$\Omega$是纯虚数。因此$\Omega = i \, d\beta$，其中$\beta = \operatorname{Im} \alpha$是实$1$-形式。联络$\nabla' = \nabla - i\beta$是度量的，由@eq:lcc-structure知其曲率为$\Omega - i \, d\beta = 0$。使用第1部分。
:::

::: solution exr:lcc-small-square
使用正方形平面的坐标$(\sigma, \tau)$，结合$p = (0, 0)$。取基底$E_p$，沿$\tau = 0$移动，然后从每个点$(\sigma, 0)$沿方向$\tau$移动。在此坐标系中，$\omega(\partial_\tau) = 0$处处成立，且$\omega(\partial_\sigma) = 0$对$\tau = 0$成立。因此$(\omega \wedge \omega)(\partial_\sigma, \partial_\tau) = 0$，而@eq:lcc-structure给出
$$ \Omega(\partial_\sigma, \partial_\tau) = -\partial_\tau \big( \omega(\partial_\sigma) \big) , \qquad \omega(\partial_\sigma)(\sigma, \tau) = -\int_0^\tau \Omega(\partial_\sigma, \partial_\tau)(\sigma, \tau') \, d\tau' . $$
因此在$\tau = t$这一侧，有$\omega(\partial_\sigma) = -t \, \Omega_p(X, Y)$，精确到二阶项。在这个标架中，沿前两条边和最后一条边的平行移动都是恒等映射。在第三条边上，曲线的速度为$-\partial_\sigma$，因此$\dot{y} = \omega(\partial_\sigma) y$在时间$s$内成立。由此得到$y \mapsto y - st \, \Omega_p(X, Y) y$，精确到三阶项。

另一个方向给出逆映射，即$1 + st \, R(X, Y)$，精确到三阶项。对于第一个方向，在球面上取$X = \partial_\varphi$和$Y = \partial_\theta$，由@eq:lcc-sphere-curvature得到$e_1 \mapsto e_1 + st \sin\varphi \, e_2$。这就是@fig:lcc-loop的转向。
:::

::: solution exr:lcc-lie-group
1. 对于左不变向量场，$\langle Y, Z \rangle$是常数，且$c \langle [X, Y], Z \rangle + c \langle Y, [X, Z] \rangle = 0$，正如@prop:lcc-biinvariant的证明中那样。因此$\nabla^c$是度量的。挠率为$c[X, Y] - c[Y, X] - [X, Y] = (2c - 1)[X, Y]$。
2. 由雅可比恒等式，$[X, [Y, Z]] - [Y, [X, Z]] = [[X, Y], Z]$。因此
$$ R(X, Y) Z = c^2 [[X, Y], Z] - c[[X, Y], Z] = (c^2 - c) [[X, Y], Z] . $$
它在$c = 0$和$c = 1$时为零。当$c$取其他值时，它不会在整个$G$上恒为零，因为在$\mathrm{SU}(2)$上对某个$X, Y, Z$有$[[X, Y], Z] \ne 0$。当$c = \frac{1}{2}$时，它为$-\frac{1}{4} [[X, Y], Z]$。
3. 当$c = 0$时，左不变向量场的一个基是平行的。当$c = 1$时，取右不变向量场。设$Z = h^j E_j$，其中$E_j$是左不变的，且设$X$是左不变的。那么$\nabla^1_X Z = (Xh^j) E_j + h^j [X, E_j] = [X, Z]$。这对右不变的$Z$来说是$0$，因为$X$和$Z$的流分别是右乘和左乘，而二者可交换。
:::

::: solution exr:lcc-ambrose-singer
1. 正方形上的丛$F^*E$是平凡的，带有联络形式$\omega$。沿边界一周的平行移动为$e^{-\int \omega}$，且由斯托克斯定理等于$\int_{\partial} \omega = \int F^* \Omega$。三条边是常曲线，其平行移动为$1$。因此$P_c^{\pm 1} = \exp \int F^*\Omega$，其中正负号取决于上边的方向。
2. 从$q$出发的曲线在$c$之后接上另一条曲线，仍是从$p$出发的曲线。这给出第一个结论。在坐标卡中沿从$q$出发的射线平行移动$\mathfrak{h}_q$的一组基。在$q$附近，这给出空间$\mathfrak{h}_x$的光滑标架。所以它们构成$\operatorname{End} E$的一个光滑子丛，且平行移动保持它。由@prop:lcc-from-transport，$\nabla_X$把它（的子丛）的截面映到自身的截面。所以对于它的截面$A$，由@prop:lcc-induced的规则4，$\operatorname{End} E$的曲率给出$[R(X, Y), A]$，其取值在这个子丛中。所以对$A \in \mathfrak{h}_q$，有$[R(u, v), A] \in \mathfrak{h}_q$。用$P_c$共轭：则对$A \in \mathfrak{h}_p$，有$[P_c^{-1} R(u, v) P_c, A] \in \mathfrak{h}_p$。
3. 取$F^*E$上联络在坐标$(\sigma, \tau) \in [0, 1]^2$下的标架@exr:lcc-small-square。在此标架中，$\omega(\partial_\tau) = 0$且$\omega(\partial_\sigma) = -\int_0^\tau \Omega(\partial_\sigma, \partial_\tau) \, d\tau'$。该标架是沿曲线从$p$平行移动来的，因此在这个标架中，$\Omega$的每个值都是映射$P^{-1} R(u, v) P \in \mathfrak{h}_p$。于是$\omega(\partial_\sigma) \in \mathfrak{h}_p$。在上边上，从$\sigma = 0$出发的平行移动是矩阵$Y(\sigma)$，其中$Y' = -\omega(\partial_\sigma) Y$且$Y(0) = 1$。由第2部分和@prop:lgp-subalgebra，群$H$存在：它是通过$1$的、由平面$g \, \mathfrak{h}_p$构成的叶（完整证明见[@lee2013]）。其逆满足$(Y^{-1})' = Y^{-1} \omega(\partial_\sigma)$，所以它的速度位于这些平面内。因此$Y^{-1}$留在叶$H$内，$Y$也是如此。边$\sigma = 0$和$\sigma = 1$是$M$中的常曲线，且标架沿它们保持不变。因此$P_c = Y(1) \in H$。
4. 第3部分也适用于分段光滑曲线。在拐角处暂停的参数变换可使其变为光滑，而$P_c$不变。这里$\mathfrak{h}_p \subseteq \mathfrak{so}(2)$，其维数为$1$。若$R = 0$，则$\operatorname{Hol}_p$是$\{ 1 \}$。若在某点处$R \ne 0$，则$\mathfrak{h}_p = \mathfrak{so}(2)$，$\operatorname{Hol}_p = \mathrm{SO}(2)$。
:::

::: solution exr:lcc-weyl
1. 将$X \langle Y, Z \rangle = \langle \nabla^\varphi_X Y, Z \rangle + \langle Y, \nabla^\varphi_X Z \rangle - 2\varphi(X) \langle Y, Z \rangle$代入@thm:lcc-levi-civita的证明中。它可以用$X \langle Y, Z \rangle + 2\varphi(X) \langle Y, Z \rangle$代替$X \langle Y, Z \rangle$。如同@exr:lcc-conformal所示，结果是
$$ \nabla^\varphi_X Y = \nabla_X Y + \varphi(X) Y + \varphi(Y) X - \langle X, Y \rangle \varphi^\sharp , $$
其中$\varphi^\sharp$是含$\langle \varphi^\sharp, Z \rangle = \varphi(Z)$的域。反之，这种联系具有这两个性质。
2. 对于沿$c$的平行向量场$V$和$W$，有$\frac{d}{dt} \langle V, W \rangle = -2\varphi(c') \langle V, W \rangle$。因此所有内积都乘以$e^{-2\int_c \varphi}$。角度保持不变，长度乘以$e^{-\int_c \varphi}$。反过来，设$\nabla'$的平行移动把一个度量$g$乘以一个因子。由@prop:lcc-from-transport作用于$T^*M \otimes T^*M$的截面$g$，有$\nabla'_X g = \mu(X) \, g$，其中$\mu(X)$是每一点处的数。在标准正交标架中，$\mu(X) = \frac{1}{n} \sum_i (\nabla'_X g)(e_i, e_i)$，因此$\mu$是光滑的$1$。由第1部分，$\nabla' = \nabla^\varphi$，其中$\varphi = -\frac{1}{2} \mu$。不可能有其他$\varphi$，因为$\nabla^\varphi g$决定了$\varphi$。
3. $\nabla^\varphi_X(e^{2u} g) = (2Xu - 2\varphi(X)) \, e^{2u} g$。所以这个形式是$\varphi - du$，并且$d(\varphi - du) = d\varphi$。
4. 若$d\varphi = 0$，则每点附近有$\varphi = du$。由第3部分，对应于$e^{2u} g$的形式是$0$。因此$\nabla^\varphi$是$e^{2u} g$的度量联络，且无挠。反过来，若$\nabla^\varphi$是$e^{2u} g$的联络，则那里有$\varphi - du = 0$。
:::

::: solution exr:lcc-ellipsoid
1. 经$300$步后，两个数在小数点后六位一致。

| $p$ | 角度 | $p$ | 角度 |
| --- | --- | --- | --- |
| 0.6 | 0.156850 | 1.6 | 0.907580 |
| 0.8 | 0.267248 | 1.8 | 0.801095 |
| 1.0 | 0.437101 | 2.0 | 0.590360 |
| 1.2 | 0.656210 | 2.2 | 0.380879 |
| 1.4 | 0.847387 | 2.4 | 0.229550 |

2. 它在$p = 1.6$处最大。椭球的曲率在最长轴的两个端点处最大，即在$\varphi = \pi/2 = 1.571$和$\theta = 0$，也就是$\theta = \pi$处。在那里，$K = 2^2/(1.5^2 \cdot 1^2) = 1.778$。要计算这个积分还需要更多条件，因为$dA$也在变化。在这个椭球上
$$ K \, dA = \frac{\sin\varphi}{3h^3} \, d\varphi \, d\theta , \qquad h^2 = \sin^2\varphi \Big( \frac{\cos^2\theta}{4} + \frac{\sin^2\theta}{2.25} \Big) + \cos^2\varphi . $$
对每个$\theta$，第一个因子关于$\varphi = \pi/2$对称，并在两侧递减，因为$\sin\varphi$递减而$h$递增。十个圆盘相差的只是$\varphi$方向上的平移。因此，$p$最接近$\pi/2$的圆盘夹角最大，这就是$p = 1.6$。
:::

::: solution exr:lcc-lean
两条规则交替使用六次。这六个方程给出$S(x, y, z) = -S(x, y, z)$。

```lean
example {V : Type*} [AddCommGroup V] [Module ℝ V] (S : V →ₗ[ℝ] V →ₗ[ℝ] V →ₗ[ℝ] ℝ)
    (h₁ : ∀ x y z, S x y z = S y x z) (h₂ : ∀ x y z, S x y z = -S x z y) : S = 0 := by
  ext x y z
  have a := h₂ x y z
  have b := h₁ x z y
  have c := h₂ z x y
  have d := h₁ z y x
  have e := h₂ y z x
  have f := h₁ y x z
  simp only [LinearMap.zero_apply]
  linarith
```
:::

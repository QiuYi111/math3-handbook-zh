---
title: 指数映射的导数
---

如果一个族的测地线均从$p$出发，那么$J$在该点处为零，而另一端点是$\exp_p$（@fig:jac-dexp）的取值。

::: proposition prop:jac-dexp (指数映射的导数)
设$v \in \mathcal{E}_p$、$w \in T_pM$和$\gamma(t) = \exp_p(tv)$满足$0 \le t \le 1$。沿$\gamma$的雅可比场满足$J(0) = 0$和$J'(0) = w$，它就是
$$ J(t) = d(\exp_p)_{tv}(tw) . $$ {#eq:jac-dexp}
特别是 $d(\exp_p)_v(w) = J(1)$。
:::

::: proof
设$f(s, t) = \exp_p(t(v + sw))$。集合$\mathcal{E}_p$是开集，并包含紧致线段$\{tv : 0 \le t \le 1\}$。因此，对某个$\delta > 0$，$f$在$(-\delta, \delta) \times [0, 1]$上有定义且光滑。固定$s$，曲线$t \mapsto f(s, t)$是一条测地线。由@thm:jac-equation的第1部分，$J(t) = \partial_s f(0, t)$是一个雅可比场；再由链式法则，它等于@eq:jac-dexp的右边。我们有$f(s, 0) = p$，所以$J(0) = 0$。曲线$s \mapsto \partial_t f(s, 0) = v + sw$始终在向量空间$T_pM$中，因此在$(0, 0)$处$J'(0) = D_t \partial_s f = D_s \partial_t f = w$。
:::

高斯引理是这一命题的切向部分。由@eq:jac-tangential$\langle J, \gamma' \rangle = \alpha + \beta t$，结合$\alpha = 0$和$\beta = \langle w, v \rangle$。对于$t = 1$，这即是@eq:rgeo-gauss。

::: figure fig:jac-dexp {fig=g8-jac-dexp width=1.0}
(a) 单位球面切平面上的正方形，边长为$0.3$，中心到$0$的距离为$2$。(b) 它在$\exp_p$下的像。沿射线方向的边长度不变。横跨射线方向的边约变为原来的$\frac{\sin 2}{2} = 0.455$倍。
:::

## 常曲率

::: proposition prop:jac-constant (常曲率)
设$M$具有常曲率$k$，设$\gamma$是单位速度的测地线，且满足$\gamma(0) = p$。设$w \perp \gamma'(0)$，且$E$是沿$\gamma$的平行场，且满足$E(0) = w$。

1. 具有$J(0) = 0$和$J'(0) = w$的雅可比场是$J(t) = \mathrm{sn}_k(t) E(t)$。
2. 设$\exp_p$将$B_\rho(0)$微分同胚地映射到其像上。在坐标$(r, \xi)$下（其中$q = \exp_p(r\xi)$、$0 < r < \rho$和$|\xi| = 1$），度量为$dr^2 + \mathrm{sn}_k(r)^2 ds^2$，其中$ds^2$是$T_pM$上单位球面的度量。
:::

::: proof
1. 平行移动保持$E \perp \gamma'$，所以$R_\gamma E = kE$。于是$J'' + R_\gamma J = (\mathrm{sn}_k'' + k \, \mathrm{sn}_k) E = 0$，其中$J(0) = 0$和$J'(0) = \mathrm{sn}_k'(0) E(0) = w$。

2. 设 $\Phi(r, \xi) = \exp_p(r\xi)$。则 $d\Phi(\partial_r) = \gamma'(r)$对测地线 $\gamma$成立，其中 $\gamma'(0) = \xi$。向量 $w$在点 $\xi$处与单位球面相切，且垂直于 $\xi$，且 $d\Phi(w) = d(\exp_p)_{r\xi}(rw) = J(r) = \mathrm{sn}_k(r) E(r)$。因此 $\langle d\Phi(w), \gamma' \rangle = 0$，且 $\langle d\Phi(w), d\Phi(w') \rangle = \mathrm{sn}_k(r)^2 \langle w, w' \rangle$，因为平行移动是等距变换。
:::

因此，在每个点附近，曲率为常数$k$的度量就是第1.3节的模型度量。

对于任意度量，设$J_w$为满足$J_w(0) = 0$和$J_w'(0) = w$的雅可比场。相同的计算可得极坐标下的度量，
$$ \langle d\Phi(w), d\Phi(w') \rangle = \langle J_w(r), J_{w'}(r) \rangle , \qquad |d\Phi(\partial_r)| = 1 , \quad d\Phi(\partial_r) \perp d\Phi(w) . $$ {#eq:jac-polar}
对于$n = 2$和一个单位向量$w$，有$J_w = fE$，其中$E$是平行单位场，且$f'' + Kf = 0$。这就是@thm:geo-jacobi-polar。

::: example ex:jac-ellipse (一个圆盘变成一段弧)
设$M = S^2 \times \mathbb{R}$，并设$\gamma$是因子$S^2$中的一个大圆。沿$S^2$的切向且与$\gamma'$正交的平行场$E_1$满足$R_\gamma E_1 = E_1$，而$E_2 = \partial_z$满足$R_\gamma E_2 = 0$。满足$J'(0) = aE_1 + bE_2$的场是$a \sin t \, E_1 + b t \, E_2$。因此，$d(\exp_p)$把距离为$t$处垂直于射线的单位小圆盘映成椭圆，其两条半轴分别变为原来的$\frac{\sin t}{t}$倍和$1$倍。在$t = \pi$处，椭圆退化为一条线段。
:::

::: check chk:jac-dexp
1. $\exp_p$在$\mathbb{H}^2$上把点$v$处满足$|v| = 2$的短向量拉伸多少倍，如果该向量与$v$正交？如果与$v$平行呢？
2. 哪个雅可比场描述$d(\exp_p)_v(v)$？
3. 在曲率为常数$k > 0$的流形上，@prop:jac-constant中的$\rho$最大能取多大？
:::

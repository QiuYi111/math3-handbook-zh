---
title: 积分曲线
---

$\mathbb{R}^n$中一个向量场的流线，是每条曲线在其每一点处的速度都等于该向量场的曲线（@def:flow-line）。在流形上，同一个定义也适用，只是把速度换成@def:tgt-velocity。

::: definition def:vff-integral-curve (积分曲线)
设$X$是$M$上的光滑向量场。$X$的一条**积分曲线**，是定义在开区间$J \subseteq \mathbb{R}$上的光滑曲线$\gamma \colon J \to M$，满足
$$ \gamma'(t) = X_{\gamma(t)} \qquad \text{for all } t \in J . $$ {#eq:vff-integral-curve}
若$0 \in J$，点$\gamma(0)$为其起点。
:::

::: lean def:vff-integral-curve
:::

在坐标图$(U, (x^i))$中，把$\hat{\gamma}^i = x^i \circ \gamma$记为曲线的坐标，把$\hat{X}^i = X^i \circ \varphi^{-1}$记为场在$\varphi(U)$上的分量函数。由@def:tgt-velocity得$\gamma'(t) = \sum_i (\hat{\gamma}^i)'(t) \, \partial/\partial x^i$。因此，只要曲线仍在$U$内，@eq:vff-integral-curve就是该微分方程组。
$$ (\hat{\gamma}^i)'(t) = \hat{X}^i\big( \hat{\gamma}^1(t), \dots, \hat{\gamma}^n(t) \big) , \qquad i = 1, \dots, n . $$ {#eq:vff-ode}
以$p$为起点的积分曲线，是初值问题@eq:vff-ode在初始条件$\hat{\gamma}(0) = \varphi(p)$下的解，这里“解”按N1（@def:solution-ivp）的意义理解。

::: example ex:vff-latitude (纬线圈)
球面@ex:vff-sphere-rotation上旋转场$Z = (-y, x, 0)$的积分曲线是纬圆。对于$S^2$上满足$r \ge 0$的点$p = (r\cos\alpha, r\sin\alpha, z_0)$，曲线
$$ \gamma(t) = \big( r\cos(\alpha + t), \ r\sin(\alpha + t), \ z_0 \big) $$
位于$S^2$上，速度为$(-r\sin(\alpha + t), r\cos(\alpha + t), 0) = Z_{\gamma(t)}$。由@prop:sie-tangent-subspace，它作为$S^2$中曲线的速度，就是用它在$\mathbb{R}^3$中的速度。在极点$r = 0$处，积分曲线为常值曲线，这与场的每个零点处一样。@fig:vff-sphere-rotation的(a)图画出了场沿五条纬线的分布。
:::

::: figure fig:vff-sphere-rotation {fig=g4-vff-sphere-rotation width=1.0}
(a) $S^2$上的旋转场$(-y, x, 0)$，沿五条纬圆（即它的积分曲线）画出。两极是向量场的零点。(b) 该向量场的流在时刻$\pi/3$把一个曲面小方块沿纬圆移动。这相当于绕$z$轴旋转$\pi/3$。
:::

## 存在性与唯一性

N3的定理给出了@eq:vff-ode的解。它们需要在$\mathbb{R}^n$上满足利普希茨条件，因此我们先把这个场截断。

::: lemma lem:vff-cutoff (截断向量场) {lean="none: this library has not stated it yet"}
设$F \colon W \to \mathbb{R}^n$在开集$W \subseteq \mathbb{R}^n$上光滑，$\bar{B}$是$W$中的闭球。存在一个光滑映射$\tilde{F} \colon \mathbb{R}^n \to \mathbb{R}^n$，它在$\bar{B}$上等于$F$，在$W$的某个紧子集之外为零，并且在$\mathbb{R}^n$上满足利普希茨条件。
:::

::: proof
取一个更大的闭球$\bar{B}'$在$W$中，以相同中心，以及一个光滑的$\beta$，该函数在$1$上等于$\bar{B}$，且在$0$外满足$\bar{B}'$，如命题@lem:tgt-bump的证明所示。将$\tilde{F} = \beta F$置于$W$上，且在$\tilde{F} = 0$外满足$W$。其导数连续且在$\bar{B}'$之外为零，因此有界，由某个$L$有界。根据N2的平均值不等式，得$|\tilde{F}(\mathbf{x}) - \tilde{F}(\mathbf{y})| \le L |\mathbf{x} - \mathbf{y}|$。
:::

::: theorem thm:vff-integral-curves (积分曲线)
设$X$是$M$上的光滑向量场，$p \in M$。

1. 存在$\varepsilon > 0$和$X$的一条积分曲线$\gamma \colon (-\varepsilon, \varepsilon) \to M$，满足$\gamma(0) = p$。
2. 两条$X$的积分曲线若在某一时刻相等，则它们在其定义域的交集上也相等。
3. 存在唯一一条积分曲线$\gamma_p \colon J_p \to M$，满足$\gamma_p(0) = p$，其定义域$J_p$包含所有以$p$为起点的积分曲线的定义域。每一条这样的曲线都是$\gamma_p$的限制。
:::

::: proof
1. 取$p$处的一张坐标卡$(U, \varphi)$，以及在$\varphi(U)$中关于$\varphi(p)$的闭球$\bar{B}$。用 Lipschitz 映射$\tilde{X}$把向量场$\hat{X} = (\hat{X}^1, \dots, \hat{X}^n)$截断，其中@lem:vff-cutoff在$\bar{B}$上等于$\hat{X}$。由@thm:cmap-picard-lindelof在$[0, 1]$上成立，以及作代换$t \mapsto -t$后在$[-1, 0]$上成立，问题$\mathbf{y}' = \tilde{X}(\mathbf{y})$、$\mathbf{y}(0) = \varphi(p)$在$[-1, 1]$上有解。它是连续的，因此对$|t| < \varepsilon$，当$\varepsilon > 0$时它保持在开球$B$内。在那里它满足@eq:vff-ode。解是$C^1$，所以$\hat{X}(\mathbf{y}(t))$是$C^1$，所以$\mathbf{y}$是$C^2$，依此类推：$\mathbf{y}$是光滑的。曲线$\gamma = \varphi^{-1} \circ \mathbf{y}$就是我们想要的积分曲线。
2. 设$\gamma_1$和$\gamma_2$分别是$J_1$和$J_2$上的积分曲线，且在时刻$t_0$处相等。设$S$为所有具有$\gamma_1(t) = \gamma_2(t)$的$t \in J_1 \cap J_2$的集合。该集合包含$t_0$。它在$J_1 \cap J_2$中是闭集，因为$M$是豪斯多夫空间。它也是开集：若$\gamma_1(t_1) = \gamma_2(t_1) = q$，取$q$处的一个坐标图和一个截断函数$\tilde{X}$，如第1项所述。在$t_1$附近，两条曲线均位于满足$\tilde{X} = \hat{X}$的球内，因此两条曲线都满足$\mathbf{y}' = \tilde{X}(\mathbf{y})$，且在$t_1$处取相同值。@thm:cmap-picard-lindelof中的唯一性给出$\gamma_1 = \gamma_2$在$t_1$附近成立。区间$J_1 \cap J_2$是连通的，所以$S = J_1 \cap J_2$。
3. 设$J_p$为所有起点在$p$的积分曲线定义域的并集。它是一个开区间，因为它是包含$0$的若干开区间的并集。对于$t \in J_p$，对任意一条定义域包含$t$的积分曲线$\gamma$，规定$\gamma_p(t) = \gamma(t)$。由第2项可知，该值与所选的$\gamma$无关。在每个$t$附近，$\gamma_p$与某条积分曲线一致，因此它本身是一条积分曲线。
:::

::: lean thm:vff-integral-curves
:::

曲线$\gamma_p$是$X$的**最大积分曲线**，它从$p$出发。最大意味着它不能被延伸为一个在更长区间上的积分曲线。在N2中，流线只需属于类$C^1$，但根据第1项的论证，光滑场的流线是光滑的。

## 在环面上的线性流

在环面上，常向量场的积分曲线在角度坐标图中是直线。它们的行为取决于斜率，如@fig:vff-kronecker所示。

::: proposition prop:vff-kronecker (克罗内克流) {lean="none: this library has not stated it yet"}
设$\alpha \in \mathbb{R}$，并在@eq:smf-torus的环面$T^2$上设$X = \partial/\partial u + \alpha \, \partial/\partial v$。通过$\mathbf{x}(u_0, v_0)$的最大积分曲线是
$$ \gamma(t) = \mathbf{x}(u_0 + t, \ v_0 + \alpha t) , \qquad t \in \mathbb{R} . $$ {#eq:vff-kronecker}

1. 若$\alpha = a/b$，其中$a$和$b > 0$为整数，那么对一切$t$都有$\gamma(t + 2\pi b) = \gamma(t)$，并且$\gamma$的像是一条闭曲线。
2. 如果$\alpha$是无理数，则$\gamma$是一对一的，其像在$T^2$中是稠密的。
:::

::: proof
在包含$(u_0 + t, v_0 + \alpha t)$的角度坐标图中，这条曲线的坐标是$u_0 + t$和$v_0 + \alpha t$，它们的导数是$1$和$\alpha$，正是$X$的分量。因此$\gamma$是定义在整个$\mathbb{R}$上的积分曲线，而且是极大的。

1. 在时刻$t + 2\pi b$，角度分别增长了$2\pi b$和$2\pi a$，而$\mathbf{x}$在每个角度上的周期都是$2\pi$。
2. 旋转环面通过$\mathbf{x}(u, v) \mapsto (e^{iu}, e^{iv})$微分同胚于$S^1 \times S^1 \subseteq \mathbb{C}^2$。在此映射下，$\gamma(2\pi s)$变为$(e^{iu_0} e^{2\pi i s}, e^{iv_0} e^{2\pi i \alpha s})$。这是@prop:sie-dense-line的稠密线，乘以常点$(e^{iu_0}, e^{iv_0})$。乘以常点是$S^1 \times S^1$的同胚，因此保持这两种性质。
:::

这种流称为**克罗内克流**，或**环面上的线性流**。对于$\alpha = 2/3$，曲线在$u$转三次、$v$转两次后闭合。对于$\alpha = \sqrt{2}$，它永不闭合，且随着$t$增大而接近环面上的每一点。

::: figure fig:vff-kronecker {fig=g4-vff-kronecker width=1.0}
环面（半径为$2$和$0.75$）上$\partial/\partial u + \alpha \, \partial/\partial v$的积分曲线。(a) $\alpha = 2/3$，$0 \le t \le 6\pi$：曲线闭合。(b) $\alpha = \sqrt{2}$，$0 \le t \le 60$：曲线不闭合，其绕行铺满曲面。
:::

## 逃逸的曲线

积分曲线不一定对所有时间都存在。在$M = \mathbb{R}$上，取向量场$X = x^2 \, \partial/\partial x$。其积分曲线满足$x' = x^2$。对于$x_0 \ne 0$，满足$x(0) = x_0$的解是
$$ x(t) = \frac{x_0}{1 - x_0 t} , $$ {#eq:vff-escape}
其导数为$x_0^2/(1 - x_0 t)^2 = x(t)^2$。当$x_0 > 0$时，它定义在$(-\infty, 1/x_0)$上，且当$t \to 1/x_0$时$x(t) \to \infty$。它不能延拓过$1/x_0$，因为在该时刻附近它无界。当$x_0 < 0$时，它定义在$(1/x_0, \infty)$上；当$x_0 = 0$时，它是$\mathbb{R}$上的常曲线。@fig:vff-escape画出了这些曲线。

::: figure fig:vff-escape {fig=g4-vff-escape width=0.7}
$x^2 \, \partial/\partial x$在$\mathbb{R}$上的最大积分曲线$x(t) = x_0/(1 - x_0 t)$，其中$x_0 = -2, -1, -\frac12, 0, \frac12, 1, 2$。满足$x_0 > 0$的曲线在虚线时刻$t = 1/x_0$趋于无穷。满足$x_0 < 0$的曲线在时刻$t = 1/x_0 < 0$从$-\infty$出发，趋向$0$。
:::

该场$x^2 \, \partial/\partial x$在$\mathbb{R}$上处处光滑，但增长太快，其曲线在有限时间内离开每个有界集。流形$\mathbb{R}$不紧致，而@sec:vff-complete正说明了这一点。

::: check chk:vff-integral-curves
1. 求$\partial/\partial x + y \, \partial/\partial y$在$\mathbb{R}^2$上的积分曲线。
2. 参数为$\alpha = -3/4$的曲线@eq:vff-kronecker的像是闭合的吗？它经过多长时间回到起点？
3. 在$\mathbb{R}$上，求向量场$x^2 \, \partial/\partial x$过$x_0 = -1$的最大积分曲线及其定义域。
:::

---
title: 重陀螺
---

一个旋转的陀螺不会倒下，尽管重力将其向下拉。它的轴会绕竖直方向转动。本节将用三个守恒量来解释这一现象。

## 刚体与它的势能

::: definition def:rigb-heavy-top (重陀螺)
**重陀螺**是这样一个刚体：在空间中的恒定重力$-g\,\mathbf{e}_3$下，它具有一个固定点$\mathbf{0}$，刚体内质心$\mathbf{c} \ne \mathbf{0}$不等于固定点。若关于固定点的主转动惯量满足$I_1 = I_2$，并且$\mathbf{c} = l\,\mathbf{e}_3$，其中$l > 0$，则称它是**拉格朗日陀螺**。
:::

::: lean def:rigb-heavy-top
:::

势能等于质心高度乘以$mg$，即$U(R) = mg\,(R\mathbf{c}) \cdot \mathbf{e}_3$。设$\boldsymbol{\gamma} = R^{\mathsf T}\mathbf{e}_3$为刚体坐标系中的向上方向。重力在刚体坐标系中的力矩为$\mathbf{N} = \mathbf{c} \times (-mg\boldsymbol{\gamma})$。固定在空间中的向量随刚体转动，因此由@eq:rigb-torque
$$ \mathbf{M}' = \mathbf{M} \times \boldsymbol{\Omega} + mg\,\boldsymbol{\gamma} \times \mathbf{c} , \qquad \boldsymbol{\gamma}' = \boldsymbol{\gamma} \times \boldsymbol{\Omega} . $$ {#eq:rigb-heavy}

::: pitfall pit:rigb-fixed-point (关于固定点的矩)
在本节中，$I_1$和$I_3$属于支点，而不属于质心。对于以质心为参考点的陀螺，其关于质心的力矩为$I_1^c, I_3^c$，@prop:rigb-parallel-axis给出$I_1 = I_1^c + ml^2$和$I_3 = I_3^c$。
:::

对于拉格朗日陀螺，$U = mgl\cos\theta$，其中$\theta$是轴的欧拉角。由@eq:rigb-euler-omega，当$0 < \theta < \pi$时，拉格朗日量为
$$ L = \tfrac12I_1\bigl(\theta'^2 + \varphi'^2\sin^2\theta\bigr) + \tfrac12I_3\bigl(\psi' + \varphi'\cos\theta\bigr)^2 - mgl\cos\theta . $$ {#eq:rigb-top-lagrangian}
角度$\varphi$和$\psi$不会出现。它们是循环的（@def:symn-cyclic），因此$\partial L/\partial\varphi'$和$\partial L/\partial\psi'$是常数（@prop:symn-cyclic）。

::: proposition prop:rigb-top-integrals (拉格朗日陀螺的三个积分)
在拉格朗日陀螺的任意运动中，能量$E = T + U$、角动量沿刚体轴的分量$M_3 = I_3\Omega_3$以及沿竖直方向的分量$M_z = \mathbf{M}_s \cdot \mathbf{e}_3 = \mathbf{M} \cdot \boldsymbol{\gamma}$都是常数。当$0 < \theta < \pi$时，
$$ M_3 = \frac{\partial L}{\partial\psi'} = I_3(\psi' + \varphi'\cos\theta) , \qquad M_z = \frac{\partial L}{\partial\varphi'} = I_1\varphi'\sin^2\theta + M_3\cos\theta . $$ {#eq:rigb-top-integrals}
:::

::: proof
能量由@thm:lagm-energy保持不变。对于其余部分，我们使用@eq:rigb-heavy，它在$\theta = 0$和$\theta = \pi$处也成立，而在这些位置角度失效。利用$\mathbf{c} = l\mathbf{e}_3$，$\boldsymbol{\gamma} \times \mathbf{c}$的第三分量为$0$，$\mathbf{M} \times \boldsymbol{\Omega}$的第三分量为$(I_1 - I_2)\Omega_1\Omega_2 = 0$。因此$M_3' = 0$。在空间中，力矩$\mathbf{x} \times (-mg\,\mathbf{e}_3)$垂直于$\mathbf{e}_3$，所以$M_z' = 0$。

$M_3$的公式是@eq:rigb-euler-omega中的第三行。由@eq:rigb-euler-angles，$\boldsymbol{\gamma} = (\sin\theta\sin\psi, \sin\theta\cos\psi, \cos\theta)$，所以$I_1(\Omega_1\gamma_1 + \Omega_2\gamma_2) = I_1\varphi'\sin^2\theta$。这两个表达式都是@eq:rigb-top-lagrangian的导数。
:::

::: lean prop:rigb-top-integrals
:::

## 一个自由度

两个常数在已知$\theta$时给出$\varphi$和$\psi$的速率：
$$ \varphi' = \frac{M_z - M_3\cos\theta}{I_1\sin^2\theta} , \qquad \psi' = \frac{M_3}{I_3} - \varphi'\cos\theta . $$ {#eq:rigb-top-rates}
将$\varphi'$代入能量表达式，省略常数$M_3^2/(2I_3)$：
$$ E_* = E - \frac{M_3^2}{2I_3} = \tfrac12I_1\theta'^2 + U_{\mathrm{eff}}(\theta) , \qquad U_{\mathrm{eff}}(\theta) = \frac{(M_z - M_3\cos\theta)^2}{2I_1\sin^2\theta} + mgl\cos\theta . $$ {#eq:rigb-top-energy}

::: proposition prop:rigb-top-reduction (轴在两个圆之间摆动)
考虑具有给定$M_z$和$M_3$，$\lvert M_z\rvert \ne \lvert M_3\rvert$的拉格朗日陀螺的运动。

1. 轴永远不是竖直的，并且$I_1\theta'' = -U_{\mathrm{eff}}'(\theta)$。
2. $U_{\mathrm{eff}}$在$(0, \pi)$中恰有一个临界点$\theta_0$。它是最小点，并且$U_{\mathrm{eff}}''(\theta_0) > 0$。
3. 要么$\theta = \theta_0$是常数；要么$\theta$在两个角度$\theta_1 < \theta_2$之间周期性振荡，这两个角度是$U_{\mathrm{eff}}(\theta) = E_*$的解。
:::

::: proof
第一部分：如果在某一时刻$\boldsymbol{\gamma} = \pm\mathbf{e}_3$成立，那么$M_z = \mathbf{M} \cdot \boldsymbol{\gamma} = \pm M_3$也成立，但这是不允许的。因此，欧拉角对所有$t$都适用。$\theta$的拉格朗日方程是$I_1\theta'' = I_1\varphi'^2\sin\theta\cos\theta - M_3\varphi'\sin\theta + mgl\sin\theta$。代入@eq:rigb-top-rates后，右边等于$-U_{\mathrm{eff}}'(\theta)$。

第二部分：令$u = \cos\theta \in (-1, 1)$。对任意数$e$，定义
$$ f_e(u) = \frac{2}{I_1}(1 - u^2)(e - mgl\,u) - \frac{(M_z - M_3u)^2}{I_1^2} = \frac{2\sin^2\theta}{I_1}\bigl(e - U_{\mathrm{eff}}(\theta)\bigr) . $$ {#eq:rigb-cubic}
这是一个关于$u$的次数为$3$的多项式，首项系数为正，$f_e(1) < 0$和$f_e(-1) < 0$。因此它有一个零点$u_3 > 1$，在$(-1, 1)$内最多有两个零点（计重数）。由于$U_{\mathrm{eff}} \to \infty$在两端都成立，它存在一个最小值。设$\theta_0$为任意一个临界点，其满足$e = U_{\mathrm{eff}}(\theta_0)$和$u_0 = \cos\theta_0$。则$f_e$和$f_e'$在$u_0$处消失。所以$f_e(u) = c\,(u - u_0)^2(u - u_3)$在$c > 0$下成立，且在所有其他$u \in (-1, 1)$处为负。因此在所有其他角度上$U_{\mathrm{eff}} > e$成立，而$\theta_0$是唯一的最小值点，也是唯一的临界点。由$f_e''(u_0) = 2c(u_0 - u_3) < 0$可得$U_{\mathrm{eff}}''(\theta_0) > 0$。

第三部分：如果$E_* = U_{\mathrm{eff}}(\theta_0)$，则$\theta = \theta_0$。否则，$E_*$更大。由第二部分，$U_{\mathrm{eff}}$在$(0, \theta_0)$上递减，在$(\theta_0, \pi)$上递增。所以它在两侧各恰有一个点取值为$E_*$，且$U_{\mathrm{eff}}' \ne 0$。由@prop:phpl-period，$\theta$在这两点之间是周期性的。
:::

::: lean prop:rigb-top-reduction
:::

$\theta$的运动称为章动，$\varphi$的运动称为进动。由@eq:rigb-top-rates，进动在$\cos\theta = M_z/M_3$处改变方向。若这个角度严格位于$\theta_1$和$\theta_2$之间，轴的轨迹有环。若它超出这个范围，轨迹是一条波浪线。若它等于$\theta_1$，轨迹有尖点，如图@fig:rigb-top-nutation所示。情况$\lvert M_z\rvert = \lvert M_3\rvert$需要小心处理，因为轴这时可能变为竖直。

::: example ex:rigb-top-release (释放一个陀螺)
设$I_1 = 1$、$I_3 = \frac12$、$mgl = 1$和$M_3 = 3$。拿着正在旋转的陀螺，使它的轴位于$60°$且保持静止，然后松手，所以开始时$\theta' = \varphi' = 0$。于是$M_z = 3\cos60° = \frac32$，$E_* = \cos60° = \frac12$。三次方程@eq:rigb-cubic是
$$ f(u) = 2(1 - u^2)(\tfrac12 - u) - 9(\tfrac12 - u)^2 = (\tfrac12 - u)\bigl(2 - 2u^2 - \tfrac92 + 9u\bigr) . $$
第二个因子在$u = (9 - \sqrt{61})/4 = 0.2974$处为零。所以轴下降到$72.70°$，再上升到$60°$，如此往复。一次章动用时$2.28$，使$\varphi$前进$0.79$。下落会使进动开始：当$\theta > 60°$时，分子$M_z - M_3\cos\theta$为正。
:::

::: figure fig:rigb-top-nutation {fig=c8-rigb-top-nutation width=1.0}
在$I_1 = 1$、$I_3 = \frac12$、$mgl = 1$和$M_3 = 3$时，轴在单位球面上的轨迹。(a) 波浪线，(b) 尖点，对应@ex:rigb-top-release的陀螺，(c) 环。两个圆分别是$\theta = \theta_1$和$\theta = \theta_2$。
:::

## 睡眠陀螺

一个快速绕竖直轴旋转的陀螺似乎静止不动，被称为“睡眠陀螺”。此时$\boldsymbol{\gamma} = \mathbf{e}_3$和$\boldsymbol{\Omega} = \Omega_3\mathbf{e}_3$为常量，且@eq:rigb-heavy成立。欧拉角在此处失效，因此我们使用$\mathbf{M}$和$\boldsymbol{\gamma}$。我们称竖直旋转是稳定的，如果当$t = 0$足够小时，对于所有$t \ge 0$，$\lvert\boldsymbol{\gamma} - \mathbf{e}_3\rvert$和$\lvert\boldsymbol{\Omega} - \Omega_3\mathbf{e}_3\rvert$始终可以保持在我们所希望的任意小范围内。

::: proposition prop:rigb-sleeping-top (陀螺在什么情况下能“睡眠”)
一个拉格朗日陀螺以角速度$\Omega_3$作竖直转动时，若$I_3^2\Omega_3^2 \ge 4I_1mgl$，则竖直转动稳定；若$I_3^2\Omega_3^2 < 4I_1mgl$，则不稳定。
:::

::: proof
这里我们证明稳定性，不稳定的情形见@exr:rigb-sleeping-top。对任意运动，令$p = M_3$，$s = 1 - \gamma_3 \in [0, 2]$，$\mathbf{x} = (M_1, M_2)$和$\mathbf{y} = (\gamma_1, \gamma_2)$，所以$\lvert\mathbf{y}\rvert^2 = 1 - \gamma_3^2 = 2s - s^2$。由@prop:rigb-top-integrals，数
$$ V = \Bigl(E - \frac{p^2}{2I_3} - mgl\Bigr) - \frac{p}{2I_1}(M_z - p) = \frac{\lvert\mathbf{x}\rvert^2}{2I_1} - mgl\,s - \frac{p}{2I_1}(\mathbf{x} \cdot \mathbf{y} - ps) $$
是常数。配方，并利用$\lvert\mathbf{y}\rvert^2 = 2s - s^2$：
$$ V = \frac{1}{2I_1}\Bigl\lvert\mathbf{x} - \frac p2\mathbf{y}\Bigr\rvert^2 + \Bigl(\frac{p^2}{4I_1} - mgl\Bigr)s + \frac{p^2}{8I_1}s^2 . $$ {#eq:rigb-sleeping-v}
设$p_0 = I_3\Omega_3$，其中$p_0^2 \ge 4I_1mgl$。再设一个运动从竖直转动附近开始。它的常数$p$接近$p_0$，并且$V$接近$0$。$s$的系数可能为负，但它至少是$-\eta$，其中$\eta \ge 0$可以任意小。由于$s \le 2$，@eq:rigb-sleeping-v给出
$$ \frac{p^2}{8I_1}s^2 \le V + 2\eta , \qquad \frac{1}{2I_1}\Bigl\lvert\mathbf{x} - \frac p2\mathbf{y}\Bigr\rvert^2 \le V + 2\eta $$
在所有时刻都如此。由于在$p_0$附近的$p$满足$p^2 \ge p_0^2/2 > 0$，$s$保持很小，然后$\mathbf{y}$，再然后$\mathbf{x}$。所以$\boldsymbol{\gamma}$保持在$\mathbf{e}_3$附近，$\boldsymbol{\Omega}$保持在$\Omega_3\mathbf{e}_3$附近。
:::

::: lean prop:rigb-sleeping-top
:::

Arnold 在 [@arnold1989, §31] 中给出了严格不等式。等号情形也稳定，因为有$s^2$这一项。

::: example ex:rigb-sleeping-top (阈值以上和以下)
设$I_1 = 1$、$I_3 = \frac12$和$mgl = 1$。阈值是$M_3^2 = 4$，即$\Omega_3 = 4$。取$M_z = M_3$。用变量$w = \tan^2(\theta/2)$，有效势为
$$ U_{\mathrm{eff}} = mgl + \frac{M_3^2}{2I_1}\,w - 2mgl\,\frac{w}{1 + w} . $$ {#eq:rigb-sleeping-potential}
对于$M_3 = 2.5$，它随$\theta$增大，小误差保持很小。对于$M_3 = 1.6$，它先下降，然后在$1 + w = 4/1.6^2 = 1.5625$处回到数值$mgl$。那里有$\cos\theta = 2/(1 + w) - 1 = 0.28$和$\theta = 73.74°$。所以，一个从竖直附近开始的陀螺会摆到约$74°$处，然后回来。图@fig:rigb-sleeping-top画出了两个势。
:::

::: figure fig:rigb-sleeping-top {fig=c8-rigb-sleeping-top width=0.8}
竖直陀螺的有效势$U_{\mathrm{eff}}$，其中$M_z = M_3$，$I_1 = mgl = 1$。在$\theta = 0$处，当$M_3 = 2.5$时它取最小值，在阈值$M_3 = 2$时它也取最小值；当$M_3 = 1.6$时它取最大值。圆点标出角度$73.74°$，此时最后一条曲线回到高度$mgl$。
:::

::: check chk:rigb-top
1. 把@ex:rigb-top-release中的陀螺反向旋转，即$M_3 = -3$，仍从同样的静止状态开始。它向哪个方向进动？
2. 一个陀螺有$\theta = \pi/2$和$M_z = 0$，开始时$M_3 \ne 0$和$\theta' = 0$。轴会保持水平吗？
3. 如果陀螺重两倍、形状相同，阈值速率$\Omega_3$必须改变多少倍？
:::

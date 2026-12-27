---
title: 角动量与中心力
---

太阳沿两者连线方向吸引行星。这样的力不能使行星绕中心转动，由此得到一个新的守恒量：角动量。它使运动保持在一个平面内，并给出开普勒第二定律。然后能量将运动化归为一个自由度 [@arnold1989, §§7-8]。

## 角动量与中心场

::: definition def:nwtn-angular-momentum (角动量)
质量为$m$、位于$\mathbf{x}$的质点关于原点的**角动量**是$\mathbf{M} = m \, \mathbf{x} \times \mathbf{x}'$，等于@def:cross-product的叉积。作用在$\mathbf{x}$处的力$\mathbf{F}$的力矩是$\mathbf{x} \times \mathbf{F}$。
:::

::: lean def:nwtn-angular-momentum
:::

$\mathbf{x} \times \mathbf{x}'$的每一项都是乘积的和，因此乘积法则成立。若$m\mathbf{x}'' = \mathbf{F}$，则由于$\mathbf{x}' \times \mathbf{x}' = \mathbf{0}$由@prop:cross-rules得出，
$$ \mathbf{M}' = m \, \mathbf{x}' \times \mathbf{x}' + m \, \mathbf{x} \times \mathbf{x}'' = \mathbf{x} \times \mathbf{F} . $$ {#eq:nwtn-torque}

::: definition def:nwtn-central-force (中心力)
**中心力**是定义在$\mathbb{R}^3 \setminus \{\mathbf{0}\}$上的场$\mathbf{F}(\mathbf{x}) = f(\lvert \mathbf{x} \rvert) \, \mathbf{x}/\lvert \mathbf{x} \rvert$，其中函数$f$在$(0, \infty)$上属于$C^1$类。
:::

::: lean def:nwtn-central-force
:::

中心力是保守力：用 $U(r) = -\int_1^r f(s) \, ds$ 和 $r = \lvert \mathbf{x} \rvert$，$-\nabla U(r) = -U'(r) \, \mathbf{x}/r = \mathbf{F}$。反之，每一类 $C^2$ 的势能 $U(\lvert \mathbf{x} \rvert)$ 都对应一个中心力，由 $f = -U'$ 给出。

::: proposition prop:nwtn-central-planar (中心场中的运动是平面运动)
设质点在中心场中运动。则：

1. 它的角动量$\mathbf{M}$是恒定的；
2. 若$\mathbf{M} \ne \mathbf{0}$，运动位于通过$\mathbf{0}$且垂直于$\mathbf{M}$的平面内；
3. 若$\mathbf{M} = \mathbf{0}$，则运动位于通过$\mathbf{0}$的直线上。
:::

::: proof
1. 力为$c\mathbf{x}$，其中$c = f(r)/r$，且$\mathbf{x} \times (c\mathbf{x}) = c(\mathbf{x} \times \mathbf{x}) = \mathbf{0}$。所以由@eq:nwtn-torque得$\mathbf{M}' = \mathbf{0}$。

2. 由@prop:cross-orthogonal，有$\mathbf{x} \cdot (\mathbf{x} \times \mathbf{x}') = 0$，所以每个时刻都有$\mathbf{x}(t) \cdot \mathbf{M} = 0$。

3. 这一部分是@exr:nwtn-central-planar。
:::

::: lean prop:nwtn-central-planar
:::

@exr:nwtn-lean-torque在 Lean 中检验了步骤$\mathbf{x} \times (c\mathbf{x}) = \mathbf{0}$。从现在起设$\mathbf{M} = M\mathbf{e}_3$且$M > 0$。运动位于平面$x_3 = 0$内，且$\mathbf{x} \ne \mathbf{0}$，因为$\mathbf{x} \times \mathbf{x}' \ne \mathbf{0}$。因此存在$C^2$类极坐标$r(t) > 0$和$\theta(t)$，满足$\mathbf{x} = r\mathbf{e}_r$，其中$\mathbf{e}_r = (\cos\theta, \sin\theta, 0)$和$\mathbf{e}_\theta = (-\sin\theta, \cos\theta, 0)$。于是
$$ \mathbf{x}' = r' \mathbf{e}_r + r\theta' \mathbf{e}_\theta , \qquad \mathbf{x}'' = (r'' - r\theta'^2) \mathbf{e}_r + (2r'\theta' + r\theta'') \mathbf{e}_\theta , $$ {#eq:nwtn-polar-velocity}
和 $\mathbf{x} \times \mathbf{x}' = r^2\theta' \mathbf{e}_3$。所以
$$ M = m r^2 \theta' . $$ {#eq:nwtn-m-polar}
角度增大，当$r$较小时转动得很快。

## 开普勒第二定律

角度$\theta$增大，因此$r$是$\theta$的函数。在时间$t_0 < t_1$之间，若角度最多增加$2\pi$，则从$\mathbf{0}$到$\mathbf{x}$的线段扫过的区域面积，由@thm:polar-integral与$f = 1$得出。
$$ S = \int_{\theta(t_0)}^{\theta(t_1)} \frac12 r^2 \, d\theta = \int_{t_0}^{t_1} \frac12 r^2 \theta' \, dt . $$

::: corollary cor:nwtn-areal (开普勒第二定律)
在中央力场中，从中心指向某点的线段在相等时间内扫过的面积相等，其扫过速率为$S' = M/(2m)$。
:::

::: proof
由@eq:nwtn-m-polar可知，$\frac12 r^2 \theta' = M/(2m)$为常数。角度增长超过$2\pi$的时间，可分解为若干较短时间之和。
:::

::: lean cor:nwtn-areal
:::

该定律适用于每一个中心场。@fig:nwtn-areal以@fig:nwtn-opening的运行轨道展示了这一点，涉及$m = 1$、$\mathbf{M} = \mathbf{x}_0 \times \mathbf{v}_0 = (0, 0, 1.2)$以及速率$0.6$。

::: figure fig:nwtn-areal {fig=c8-nwtn-areal width=0.8}
开普勒第二定律描述轨道运动。每个阴影扇形在时间$T/12$内被扫过，其中$T = 14.993321$是周期。靠近焦点时，扇形短而宽；远离焦点时，扇形长而窄。所有六个扇形的面积均为$MT/24 = 0.749666$到$10^{-6}$。
:::

## 有效势能

::: definition def:nwtn-effective-potential (有效势能)
对于质量为$m$的质点，在势能为$U(r)$、角动量为$M > 0$的中心场中，其**有效势**为$U_{\mathrm{eff}}(r) = U(r) + M^2/(2mr^2)$。
:::

::: lean def:nwtn-effective-potential
:::

新项是转动的动能$\frac12 m r^2\theta'^2$，由@eq:nwtn-m-polar将它写成$r$的函数。

::: proposition prop:nwtn-effective-potential (降为一自由度问题)
距离 $r(t)$ 服从
$$ m r'' = -U_{\mathrm{eff}}'(r) , $$ {#eq:nwtn-radial}
能量是 $E = \frac12 m r'^2 + U_{\mathrm{eff}}(r)$，角度由 $\theta' = M/(mr^2)$决定。运动保持在 $U_{\mathrm{eff}}(r) \le E$处。
:::

::: proof
由@eq:nwtn-polar-velocity可知，$m\mathbf{x}'' = -U'(r)\mathbf{e}_r$的$\mathbf{e}_r$分量为$m(r'' - r\theta'^2) = -U'(r)$。由@eq:nwtn-m-polar可知$m r\theta'^2 = M^2/(mr^3)$，因此$m r'' = -U'(r) + M^2/(mr^3) = -U_{\mathrm{eff}}'(r)$。又有$\lvert \mathbf{x}' \rvert^2 = r'^2 + r^2\theta'^2$，所以$E = \frac12 m r'^2 + M^2/(2mr^2) + U(r)$。
:::

::: lean prop:nwtn-effective-potential
:::

所以@sec:nwtn-one-degree适用于$r$。如果$U_{\mathrm{eff}} = E$在$r_{\min} < r_{\max}$处成立，$U_{\mathrm{eff}} < E$在两者之间成立，并且$U_{\mathrm{eff}}'(r_{\min}) < 0 < U_{\mathrm{eff}}'(r_{\max})$，那么由@prop:nwtn-period可知，$r$在转折点$r_{\min}$和$r_{\max}$之间来回变化。

::: example ex:nwtn-running-effective (运行轨道)
运行轨道的参数为$m = 1$，受力为$-\mathbf{x}/\lvert\mathbf{x}\rvert^3$，因此$U = -1/r$，且$M = 1.2$。所以$U_{\mathrm{eff}} = -1/r + 0.72/r^2$和$E = 0.72 - 1 = -0.28$。转折点满足$0.28 r^2 - r + 0.72 = 0$，故得$r = (1 \pm 0.44)/0.56$：$r_{\min} = 1$和$r_{\max} = 18/7 = 2.571429$。函数$U_{\mathrm{eff}}$的最小值点在$r = 1.44$，其值为$-0.347222$。@fig:nwtn-effective-potential展示了该图像。
:::

::: figure fig:nwtn-effective-potential {fig=c8-nwtn-effective-potential width=0.85}
运行轨道（强调）的有效势能$-1/r + 0.72/r^2$如上图$U = -1/r$（虚线所示）。能级$E = -0.28$在转折点$r = 1$和$r = 2.571429$处与之相交。
:::

::: example ex:nwtn-circular (圆形轨道)
半径为$r_0$的圆周轨道上，$r$保持不变，因此$U_{\mathrm{eff}}'(r_0) = 0$。对于$U = -k/r$，这意味着$k/r_0^2 = M^2/(m r_0^3)$。于是速度$v = r_0\theta' = M/(m r_0)$为
$$ v = \sqrt{\frac{k}{m r_0}} = \sqrt{\frac{G m_0}{r_0}} $$
质心质量为$m_0$，且$k = G m_0 m$。在运行单位中，$r_0 = 1$处的圆周速度为$1$。运行轨道初始速度较快，因此逐渐远离中心。
:::

::: pitfall pit:nwtn-m-zero (零角动量)
对于$\mathbf{M} = \mathbf{0}$，点沿通过中心的直线运动。在吸引场中，它可能落入中心，而中心处的力未定义，此时解结束。本节的极坐标需要$M > 0$。
:::

::: check chk:nwtn-central
1. 在中心力场中，质量为1的质点位于$(2, 0, 0)$，速度为$(0, 0.5, 0.5)$。求$\mathbf{M}$及其运动平面。
2. 兰兰的运行轨道扫过整个椭圆（面积为$\pi ab$，其中$a = 25/14$，$b = 1.603567$）需要多长时间？
3. 对于$U = -1/r$、$m = 1$和$M = 1$，$U_{\mathrm{eff}}$的最小值出现在何处？该处的圆轨道能量是多少？
:::

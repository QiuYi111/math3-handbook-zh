---
title: 旋转框架
---

牛顿方程在惯性系中成立，而你脚下的地面在转动。在拉格朗日方程中，转动参考系是依赖于时间的坐标变换。我们把它代入$L$，并读出其中的力[@arnold1989, §27; @landau1976, §39]。

## 转动参考系中的力

设单位向量$\mathbf{n}$为转动的轴，$\Omega$为其转速，并令$\boldsymbol{\Omega} = \Omega\mathbf{n}$。设$A(t)$为绕$\mathbf{n}$旋转角度$\Omega t$的转动。在转动参考系中坐标为$\mathbf{y}$的点，在惯性参考系中的位置为$\mathbf{x} = A(t)\mathbf{y}$。于是$A'(t)\mathbf{y} = A(t)(\boldsymbol{\Omega} \times \mathbf{y})$，所以
$$ \mathbf{x}' = A(t)\bigl( \mathbf{y}' + \boldsymbol{\Omega} \times \mathbf{y} \bigr) . $$ {#eq:lagm-frame-velocity}

::: proposition prop:lagm-rotating-frame (转动参考系中的运动)
一个质量为$m$的质点，在转动参考系中的势能$U(\mathbf{y})$不依赖于$t$。其在坐标$\mathbf{y}$下的拉格朗日函数是
$$ L(\mathbf{y}, \mathbf{v}) = \tfrac12 m\lvert\mathbf{v} + \boldsymbol{\Omega} \times \mathbf{y}\rvert^2 - U(\mathbf{y}) , $$ {#eq:lagm-frame-l}
拉格朗日方程是
$$ m\mathbf{y}'' = -\nabla U - 2m\,\boldsymbol{\Omega} \times \mathbf{y}' - m\,\boldsymbol{\Omega} \times (\boldsymbol{\Omega} \times \mathbf{y}) . $$ {#eq:lagm-frame-equation}
:::

::: proof
旋转$A(t)$保持长度不变，因此由@eq:lagm-frame-velocity得到$T = \frac12 m\lvert\mathbf{y}' + \boldsymbol{\Omega} \times \mathbf{y}\rvert^2$。由@prop:lagm-lagrange-equations和$\mathbf{X}(\mathbf{y}, t) = A(t)\mathbf{y}$可知，这些运动是@eq:lagm-frame-l的拉格朗日方程的解。令$\mathbf{u} = \mathbf{v} + \boldsymbol{\Omega} \times \mathbf{y}$。则$\partial L/\partial\mathbf{v} = m\mathbf{u}$。对于向量$\mathbf{h}$，$\frac12\lvert\mathbf{u}\rvert^2$沿$\mathbf{h}$在$\mathbf{y}$中的导数是$\mathbf{u} \cdot (\boldsymbol{\Omega} \times \mathbf{h}) = -(\boldsymbol{\Omega} \times \mathbf{u}) \cdot \mathbf{h}$，因此$\partial L/\partial\mathbf{y} = -m\,\boldsymbol{\Omega} \times \mathbf{u} - \nabla U$。拉格朗日方程为
$$ m(\mathbf{y}'' + \boldsymbol{\Omega} \times \mathbf{y}') = -m\,\boldsymbol{\Omega} \times \mathbf{y}' - m\,\boldsymbol{\Omega} \times (\boldsymbol{\Omega} \times \mathbf{y}) - \nabla U , $$
这就是@eq:lagm-frame-equation。
:::

::: lean prop:lagm-rotating-frame
:::

右边的第二项是**科里奥利力** $-2m\,\boldsymbol{\Omega} \times \mathbf{y}'$ [@coriolis1835]。它仅作用于在转动参考系中运动的质点，且与速度垂直，因此不做功。第三项是离心力。它指向远离轴的方向，大小为 $m\Omega^2$ 乘以到轴的距离，等于 $\nabla\bigl( \frac12 m\lvert\boldsymbol{\Omega} \times \mathbf{y}\rvert^2 \bigr)$。能量函数是
$$ E = \tfrac12 m\lvert\mathbf{y}'\rvert^2 + U(\mathbf{y}) - \tfrac12 m\lvert\boldsymbol{\Omega} \times \mathbf{y}\rvert^2 , $$ {#eq:lagm-frame-energy}
所以离心力具有势能，科里奥利力不出现在$E$中。

::: pitfall pit:lagm-coriolis (科里奥利力在小尺度上很小)
在地球上，$\Omega = 7.292 \times 10^{-5}$每秒。一个以$30$米/秒运动的球，最多获得$2\Omega v = 0.0044$米/秒$^2$的加速度，约为$g$的$1/2200$。持续数天的风暴会因此偏转，而水槽中的水则不会。
:::

## 环上的珠子

在以@ex:lagm-hoop-equation为参数的圆环参考系中，珠子受到重力和离心力。方程@eq:lagm-hoop是保守系统$q'' = -V'(q)$，其中
$$ V(q) = -\frac{g}{R}\cos q - \frac{\Omega^2}{2}\sin^2 q . $$ {#eq:lagm-hoop-potential}

::: proposition prop:lagm-hoop (珠子的平衡点)
1. 若$\Omega^2 \le g/R$，$(-\pi, \pi]$中的平衡点是$0$和$\pi$。最低点$0$是稳定的，$\pi$是不稳定的。
2. 若$\Omega^2 > g/R$，则还有两个平衡点$\pm q_*$，满足$\cos q_* = g/(R\Omega^2)$。它们是稳定的，而$0$和$\pi$是不稳定的。在$\pm q_*$附近的小振荡频率为$\Omega\sin q_*$。
:::

::: lean prop:lagm-hoop
:::

你将在@exr:lagm-hoop中证明这一点。所以当速度超过$\sqrt{g/R}$时，最低点失去稳定性，并出现两个新的稳定点。这是机械系统中N4的叉式分岔。@fig:lagm-hoop展示了所有速度下的平衡点。

::: figure fig:lagm-hoop {fig=c8-lagm-hoop width=1.0}
(a) 圆环上的珠子处于平衡位置$q_*$，受力为重力与离心力，它们的合力沿环方向的分量为零。(b) 平衡点关于$\Omega^2R/g$的位置关系。实线表示稳定，虚线表示不稳定。分支$\pm q_*$在$\Omega^2 = g/R$处从$0$分出。
:::

::: example ex:lagm-hoop-numbers (一个25厘米的圆环)
对于$R = 0.25$米和$g = 9.81$米/秒$^2$，临界转速为$\sqrt{g/R} = 6.264$每秒，即$59.8$转每分钟。低于此转速时，珠子停在底部。在$\Omega^2 = 2g/R$时，即$84.6$转每分钟，$\cos q_* = \frac12$，珠子停在$60$度处。在任何转速下都有$q_* < 90$度：珠子永远不会停在中心高度。
:::

## 傅科摆

1851年，傅科用单摆证明了地球的自转@foucault1851。设单摆摆线的长度为$\ell$，位于纬度$\beta$处，且摆动很小。设$(y_1, y_2)$为地面参考系中的水平位置，其中$y_1$指向东，$y_2$指向北，且$\nu^2 = g/\ell$。在一阶近似下，只有$\boldsymbol{\Omega}$的竖直分量$\Omega\sin\beta$起作用，而离心力只改变$g$的大小和方向。因此，@eq:lagm-frame-equation变为
$$ y_1'' = -\nu^2y_1 + 2\Omega\sin\beta \, y_2' , \qquad y_2'' = -\nu^2y_2 - 2\Omega\sin\beta \, y_1' . $$ {#eq:lagm-foucault}
在@exr:lagm-foucault中你解这些方程：摆球在一个平面内摆动，而该平面以速率$-\Omega\sin\beta$旋转。负号表示在地球北半球从上方看时为顺时针方向。在巴黎，纬度$\beta = 48.85$度，平面每小时旋转$11.3$度，转一整圈需$31.8$小时。在赤道处它不旋转。@fig:lagm-foucault展示了转得太快的轨迹，以便你能看清这个转动。

::: figure fig:lagm-foucault {fig=c8-lagm-foucault width=0.6}
从上方看的傅科摆，$\nu = 1$，$\Omega\sin\beta = 0.05$。摆锤从图中的点由静止开始。每次摆动都向右偏转，轨迹是一条玫瑰线，其尖点在振幅圆上。
:::

::: check chk:lagm-rotating
1. 一个点静止于惯性系中。描述它在旋转参考系中的运动，并用@eq:lagm-frame-equation与$U = 0$验证该结果。
2. 一列火车在纬度$\beta > 0$向北行驶。科里奥利力会将其推向哪一侧？
3. 在哪个纬度上，傅科摆的平面每$48$小时旋转一次？地球自转一圈需$24$小时。
:::

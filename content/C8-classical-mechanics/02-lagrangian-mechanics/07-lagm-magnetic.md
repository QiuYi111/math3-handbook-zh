---
title: 依赖于速度的力
---

科里奥利力来自$L$中关于$\mathbf{v}$的一次项。磁场的力也依赖于速度且不做功，同样来自线性项。

## 一个电荷的拉格朗日量

带电荷$e$的质点在电场$\mathbf{E}(\mathbf{x}, t)$和磁场$\mathbf{B}(\mathbf{x}, t)$中受到洛伦兹力$e(\mathbf{E} + \mathbf{x}' \times \mathbf{B})$。我们用粗体$\mathbf{E}$表示场，用$E$表示能量。这些场来自电势$\phi(\mathbf{x}, t)$和矢势$\mathbf{A}(\mathbf{x}, t)$：
$$ \mathbf{E} = -\nabla\phi - \frac{\partial\mathbf{A}}{\partial t} , \qquad \mathbf{B} = \operatorname{curl}\mathbf{A} . $$ {#eq:lagm-potentials}

::: proposition prop:lagm-lorentz (洛伦兹力)
拉格朗日量
$$ L(\mathbf{x}, \mathbf{v}, t) = \tfrac12 m\lvert\mathbf{v}\rvert^2 + e\,\mathbf{A}(\mathbf{x}, t) \cdot \mathbf{v} - e\,\phi(\mathbf{x}, t) $$ {#eq:lagm-charge-l}
满足拉格朗日方程$m\mathbf{x}'' = e(\mathbf{E} + \mathbf{x}' \times \mathbf{B})$。其能量函数为$E = \frac12 m\lvert\mathbf{v}\rvert^2 + e\phi$。
:::

::: lean prop:lagm-lorentz
:::

第一部分在@exr:lagm-lorentz中证明。对于第二部分，$\mathbf{v} \cdot \partial L/\partial\mathbf{v} = m\lvert\mathbf{v}\rvert^2 + e\,\mathbf{A} \cdot \mathbf{v}$，再减去$L$得$\frac12 m\lvert\mathbf{v}\rvert^2 + e\phi$。矢势没有出现，因为磁力不做功。所以如果$\mathbf{A}$和$\phi$不依赖于$t$，由@thm:lagm-energy可知能量是常量。

比较@eq:lagm-charge-l和@eq:lagm-frame-l。线性项$m(\boldsymbol{\Omega} \times \mathbf{y}) \cdot \mathbf{v}$对应于常场中的$e\mathbf{B} = 2m\boldsymbol{\Omega}$。所以科里奥利力的作用类似于磁力。

::: pitfall pit:lagm-canonical-momentum ($v$中的导数不是$mv$)
这里$\partial L/\partial\mathbf{v} = m\mathbf{v} + e\mathbf{A}$，而不是$m\mathbf{v}$。导数$p_i = \partial L/\partial v^i$成为第7章的坐标。它们依赖于$\mathbf{A}$的选择，而$m\mathbf{v}$不依赖。
:::

## 不同的函数，相同的运动

一个场的矢量势并不唯一：$\mathbf{A} + \nabla\chi$对每一个光滑的$\chi$（@prop:curl-grad-zero）具有相同的旋度。下一条陈述表明，这样的选择不会影响运动。

::: proposition prop:lagm-gauge (加入时间导数)
设$f$是定义在$Q \times J$上的光滑函数，且
$$ \tilde{L}(q, v, t) = L(q, v, t) + \frac{\partial f}{\partial t}(q, t) + \sum_{i=1}^n\frac{\partial f}{\partial q^i}(q, t)\,v^i . $$ {#eq:lagm-gauge}
则$L$和$\tilde{L}$有相同的拉格朗日方程。
:::

::: lean prop:lagm-gauge
:::

沿曲线，附加项为$\frac{d}{dt}f(q(t), t)$。其证明见@exr:lagm-gauge。取$f = e\chi(\mathbf{x}, t)$时，这个变换把@eq:lagm-charge-l的势$(\mathbf{A}, \phi)$变为$(\mathbf{A} + \nabla\chi, \phi - \partial\chi/\partial t)$，由@eq:lagm-potentials可知场保持不变。例$L = q^2v$中的@pit:lagm-partial是$f = q^3/3$加到$L = 0$上的情形。

## 常场

::: example ex:lagm-magnetic (磁场中的圆周运动)
设$\mathbf{B} = (0, 0, B)$为常向量，且$eB > 0$，$\mathbf{E} = \mathbf{0}$。取$\mathbf{A} = \frac12\mathbf{B} \times \mathbf{x} = \frac{B}{2}(-y, x, 0)$和$\phi = 0$。则$\operatorname{curl}\mathbf{A} = (0, 0, B)$，并且
$$ L = \tfrac12 m(x'^2 + y'^2 + z'^2) + \tfrac12 eB(xy' - yx') . $$
关于$x$的拉格朗日方程是$\frac{d}{dt}(mx' - \frac12 eBy) = \frac12 eBy'$。结合关于$y$和$z$的方程，
$$ x'' = \frac{eB}{m}y' , \qquad y'' = -\frac{eB}{m}x' , \qquad z'' = 0 . $$ {#eq:lagm-magnetic}
设$c = eB/m$，$w = x' + iy'$。则$w' = -icw$，所以$w(t) = w(0)e^{-ict}$。平面内的速度以恒定速率$c$顺时针旋转，其大小$s$不变。所以质点在半径为$s/c = ms/(eB)$的圆上运动，频率为
$$ c = \frac{eB}{m} , $$ {#eq:lagm-cyclotron}
并以恒定速率沿$z$方向运动。频率与速率无关：速度更快的电荷在相同时间内沿更大的圆运动。
:::

::: example ex:lagm-drift (交叉场中的漂移)
加上恒定电场$\mathbf{E} = (0, E_0, 0)$，其中$\phi = -E_0y$。方程为$x'' = cy'$和$y'' = cE_0/B - cx'$。令$u = E_0/B$。在坐标$\xi = x - ut$中它们变为$\xi'' = cy'$和$y'' = -c\xi'$，即没有电场时的方程。所以运动是圆周运动加上速度为$u$、沿$x$方向的漂移，该方向与两个场都垂直。从原点由静止出发，
$$ x = u\Bigl( t - \frac{\sin ct}{c} \Bigr) , \qquad y = \frac{u}{c}(1 - \cos ct) , $$ {#eq:lagm-drift}
轨迹是半径为$u/c$的轮子产生的摆线（@thm:pmc-cycloid）。电荷不会沿$\mathbf{E}$跑掉。@fig:lagm-magnetic展示了两种情况。Go测试得到的频率$c$和漂移$u$精确到$10^{-9}$。
:::

::: figure fig:lagm-magnetic {fig=c8-lagm-magnetic width=1.0}
电荷满足$eB/m = 1$；磁场指向纸面外。(a) 三个粒子从原点出发，速度分别为$0.5$、$1$和$1.5$，方向向右。三条圆周运动耗时都为$2\pi$。(b) 交叉场中的漂移$E_0/B = 0.3$向右。电荷从静止出发（下曲线），以及以速度$(0.9, 0)$出发（上曲线，已上移）。
:::

::: check chk:lagm-magnetic
1. 一个带电荷量为 $eB/m = 2$ 的电荷以初速度 $(3, 0, 1)$ 开始运动，描述它的轨迹。
2. 证明$\mathbf{A}_1 = (-By, 0, 0)$的旋度与@ex:lagm-magnetic的$\mathbf{A}$相同，并求出$\chi$，其中使用$\mathbf{A}_1 = \mathbf{A} + \nabla\chi$。
3. 电荷在@ex:lagm-drift中，以哪个初速度运动时会沿直线运动？
:::

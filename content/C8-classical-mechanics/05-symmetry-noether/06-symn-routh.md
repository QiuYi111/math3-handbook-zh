---
title: 用循环坐标约化
---

第一章中，有心力场变成了半直线$r > 0$上带有效势的问题。这种约化的一般形式以劳斯命名。如果已知某个循环坐标的动量，就可以从拉格朗日量中消去该坐标[@marsdenratiu1999, 第8章；@landau1976, §41]。

## 劳斯函数

设$q^1$是$L$在某坐标系中的循环坐标，其余坐标和速度记为$\bar{q} = (q^2, \dots, q^n)$和$\bar{v} = (v^2, \dots, v^n)$。固定一个值$c$，考虑满足$p_1 = c$的运动。方程
$$ \frac{\partial L}{\partial v^1}(\bar{q}, v^1, \bar{v}, t) = c $$ {#eq:symn-level}
应给出$v^1$。为此假设$\partial^2L/\partial(v^1)^2 \ne 0$。由隐函数定理（@thm:implicit-function），@eq:symn-level的每个解附近恰好有一个光滑解$v^1 = \psi(\bar{q}, \bar{v}, t)$。对自然系统，$\partial^2L/\partial(v^1)^2 = g_{11} > 0$，方程关于$v^1$是线性的，且$\psi$处处有定义。

::: definition def:symn-routhian (劳斯函数)
设$q^1$是循环坐标，令$v^1 = \psi(\bar{q}, \bar{v}, t)$解出@eq:symn-level。函数
$$ R(\bar{q}, \bar{v}, t) = L(\bar{q}, \psi, \bar{v}, t) - c\,\psi $$ {#eq:symn-routhian}
称为$L$在能级$p_1 = c$上的**劳斯函数**。它也叫 Routhian。
:::

::: lean def:symn-routhian
:::

::: proposition prop:symn-routh (劳斯约化)
设$q^1$是循环坐标，$\partial^2L/\partial(v^1)^2 \ne 0$，并设$R$是能级$p_1 = c$上的劳斯函数。

1. 在每个满足$p_1 = c$和$v^1 = \psi$的运动中，坐标$\bar{q}(t)$满足$R$的拉格朗日方程。
2. 反之，设$\bar{q}(t)$满足$R$的拉格朗日方程，且$q^1(t) = q^1_0 + \int_{t_0}^t \psi(\bar{q}, \bar{q}', \tau)\,d\tau$。那么$(q^1(t), \bar{q}(t))$是$L$的一个运动，且满足$p_1 = c$。
:::

::: proof
设$y$是变量$q^a$、$v^a$中的一个，且$a \ge 2$。由链式法则，
$$ \frac{\partial R}{\partial y} = \frac{\partial L}{\partial y} + \Bigl( \frac{\partial L}{\partial v^1} - c \Bigr)\frac{\partial\psi}{\partial y} = \frac{\partial L}{\partial y} $$ {#eq:symn-routh-derivative}
在$v^1 = \psi$处，因为括号为零 $0$。所以在满足$(q^1)' = \psi$的曲线上，$R$关于$q^a$的方程就是$L$关于$q^a$的方程。这是第一部分。在第二部分中，曲线满足$(q^1)' = \psi$，所以它满足$L$关于$a \ge 2$的方程。$q^1$的方程是$\frac{d}{dt}p_1 = 0$，它成立是因为$p_1 = c$。
:::

::: lean prop:symn-routh
:::

一个具有$n$个自由度的系统变成了具有$n - 1$个自由度的系统。最后，一次积分消去了被移除的坐标。

::: pitfall pit:symn-routh-sign (先减去$cv^1$)
把$v^1 = \psi$代入$L$，并将结果当作拉格朗日量，是错误的。对于中心场，这会得到$\frac12mr'^2 + \frac{c^2}{2mr^2} - U$。其方程中的离心力符号错误。
:::

## 自然系统

设 $L = \frac12\sum g_{ij}v^iv^j - U$，其中 $g_{ij}$ 和 $U$ 与 $q^1$ 无关。若对 $a \ge 2$ 有 $g_{1a} = 0$，则 $p_1 = g_{11}v^1$、$\psi = c/g_{11}$，并且
$$ R = \frac12\sum_{a, b \ge 2} g_{ab}v^av^b - U_{\mathrm{eff}}(\bar{q}) , \qquad U_{\mathrm{eff}} = U + \frac{c^2}{2g_{11}} . $$ {#eq:symn-amended}
所以约化后的系统仍是自然系统，只是势能中多了一个新部分。若某些$g_{1a} \ne 0$，则当$\beta = \sum_a g_{1a}v^a$时，同样的计算得到
$$ R = \frac12\sum_{a, b \ge 2} \Bigl( g_{ab} - \frac{g_{1a}g_{1b}}{g_{11}} \Bigr)v^av^b + \frac{c\beta}{g_{11}} - U - \frac{c^2}{2g_{11}} . $$ {#eq:symn-routh-general}
$c\beta/g_{11}$项在速度上是线性的，如同@eq:lagm-charge-l中的磁项。

::: example ex:symn-central (中心场)
对于@eq:symn-polar，循环坐标是$\theta$，具有$g_{11} = mr^2$和$c = M$。所以
$$ R = \tfrac12mr'^2 - \Bigl( U(r) + \frac{M^2}{2mr^2} \Bigr) . $$
这是@def:nwtn-effective-potential的有效势。关于$R$的拉格朗日方程是@eq:nwtn-radial，并且$\theta' = \psi = M/(mr^2)$。
:::

## 球面单摆

拉格朗日量@eq:lagm-spherical-l有循环坐标$\varphi$，并且 $g_{11} = m\ell^2\sin^2\theta$，没有混合项。其动量为$p_\varphi = m\ell^2\sin^2\theta\,\varphi' = M_z$。在等能面$M_z = c$上，由@eq:symn-amended得到
$$ R = \tfrac12m\ell^2\theta'^2 - U_{\mathrm{eff}}(\theta) , \qquad U_{\mathrm{eff}}(\theta) = \frac{c^2}{2m\ell^2\sin^2\theta} - mg\ell\cos\theta . $$ {#eq:symn-spherical-r}
所以太空中的单摆可看成区间 $0 < \theta < \pi$ 上的一个点。对于$c \ne 0$，势能在两端都趋于$+\infty$。能量为$E$的运动保持在$U_{\mathrm{eff}} \le E$的区域，因此永远不会到达两极，而在两极处坐标图失效。

::: pitfall pit:symn-poles (垂直角动量为零)
对于$c = 0$，两堵“墙”都不存在。摆锤保持在竖直平面内。当它经过最低点或最高点时，$\varphi$会跳变$\pi$。这种约化只在相邻两次经过之间成立。描述整个运动时，应使用平面单摆的角度，它可以为负值。
:::

::: example ex:symn-spherical (被横向抛出的单摆)
设$m = \ell = g = 1$。把摆球保持在中心高度，即$\theta = \pi/2$，并以速度$1$水平抛出。则$c = 1$，且$E = \frac12$。函数$\theta$的极值点满足$U_{\mathrm{eff}}(\theta) = \frac12$。代入$z = \cos\theta$后得到
$$ (1 + 2z)(1 - z^2) = 1 , \qquad z\,(2 - z - 2z^2) = 0 . $$
$(-1, 1)$的根是$z = 0$和$z = \frac14(\sqrt{17} - 1) = 0.780776$。因此$\theta$在$38.67$度到$90$度之间变动，如@fig:symn-reduced所示。通过数值积分可知，$\theta$完成一次摆动（下落再上升）所需的时间为$3.4731$。在此时间内，$\varphi$增加了$279.5$度。所以@fig:symn-spherical-pendulum的轨迹在一个摆动后不会闭合。
:::

::: figure fig:symn-reduced {fig=c8-symn-reduced width=0.85}
兰兰和本的球面单摆的有效势能为$m = \ell = g = 1$和$c = 1$。@ex:symn-spherical的运动具有能量$\frac12$，并停留在其两个极值点之间的阴影带内。
:::

::: figure fig:symn-spherical-pendulum {fig=c8-symn-spherical-pendulum width=0.6}
从上方看到的@ex:symn-spherical的运动，其中$\theta$摆了五次。圆点是起点。轨迹始终位于单位圆和内半径为 $\sin 38.67^\circ$ 的圆之间；单位圆与它在中心高度处相遇。
:::

::: check chk:symn-routh
1. 对于哪个$c$，当$m = \ell = g = 1$成立时，$U_{\mathrm{eff}}$在@eq:symn-spherical-r中的最小值出现在$\theta = 60$度？
2. 设 $L = \frac12(v^1)^2 + v^1v^2 + (v^2)^2 - U(q^2)$。在水平面 $p_1 = c$ 上计算 $R$，并求 $q^2$ 的拉格朗日方程。
3. 为何该方法对$L = q^2v^1 + \frac12(v^2)^2$失效？
:::

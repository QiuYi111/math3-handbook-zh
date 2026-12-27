---
title: 对称性的积分
---

为什么一个在$z$方向平移下保持不变的场，能保持动量的$z$分量？用牛顿形式来回答很简短。沿$z$方向的力为$-\partial U/\partial z = 0$，所以$mz'' = 0$。这种论证的拉格朗日形式对每个坐标都适用，包括角度 [@landau1976, §7; @arnold1989, 第 3 章]。

## 循环坐标

设$(Q, L)$是拉格朗日系统，$q = (q^1, \dots, q^n)$是$Q$的一个坐标卡，自然坐标卡为$TQ$的$(q, v)$。函数
$$ p_i = \frac{\partial L}{\partial v^i} $$ {#eq:symn-momentum}
是坐标$q^i$的广义动量。对于质量为$m$、动能为$L = \frac12m\lvert\mathbf{v}\rvert^2 - U(\mathbf{x})$且采用直角坐标的质点，$p_i = mv^i$是通常动量的一个分量。

::: definition def:symn-cyclic (循环坐标)
若在自然坐标卡中$\partial L/\partial q^1 = 0$成立，则坐标卡中的坐标$q^1$是$L$的一个**循环坐标**。它也称可忽略坐标。速度$v^1$仍可能出现在$L$中。
:::

::: lean def:symn-cyclic
:::

::: proposition prop:symn-cyclic (循环坐标动量)
设$q^1$是$L$的循环坐标。则$p_1$在每一条运动过程中保持不变，只要运动保持在坐标图内。反之，设$L$与$t$无关，设矩阵$W = (\partial^2L/\partial v^i\partial v^j)$在$TQ$上可逆，且$p_1$在坐标图内的每一条运动中保持不变，则$q^1$是循环的。
:::

::: proof
在运动过程中，$i = 1$的拉格朗日方程为 @eq:lagm-lagrange
$$ \frac{dp_1}{dt} = \frac{\partial L}{\partial q^1}(q, q', t) . $$ {#eq:symn-p-rate}
若$q^1$是循环的，则右边为$0$。对于逆命题，取自然图上的任意一点$(q_0, v_0)$。由@prop:lagm-second-order-field可知，从此点开始有一运动。对该运动，@eq:symn-p-rate的左边在起点时为$0$，因此在$(q_0, v_0)$时为$\partial L/\partial q^1 = 0$。
:::

::: lean prop:symn-cyclic
:::

当 $W$ 可逆时，运动是定义在 $TQ$（@prop:lagm-second-order-field）上的向量场 $Z$ 的积分曲线。那么在 $TQ$ 上沿每条运动保持不变的函数，就是 $Z$ 在 @def:exu-first-integral 意义下的一个第一积分。我们通常简称为“积分”，也用于依赖于 $t$ 的函数。

## 平移与旋转

平移。设$L = \frac12m\lvert\mathbf{v}\rvert^2 - U(\mathbf{x})$，且$U$在沿$z$的平移下不变。则$z$是循环的，且$p_z = mz'$为常数。若$U$在$(y, z)$平面内的所有平移下不变，则有两个动量分量为常数。

旋转。取平面内的极坐标 $x = r\cos\theta$, $y = r\sin\theta$，以及一个势能 $U(r)$。由 @eq:nwtn-polar-velocity，
$$ L = \tfrac12m\bigl( r'^2 + r^2\theta'^2 \bigr) - U(r) , \qquad p_\theta = mr^2\theta' . $$ {#eq:symn-polar}
该场在关于原点的旋转下不变，因此角度$\theta$是循环坐标。其动量$p_\theta$是@eq:nwtn-m-polar的角动量$M$。图@fig:symn-cyclic展示了在两个图表中的运动。

::: figure fig:symn-cyclic {fig=c8-symn-cyclic width=1.0}
中心场中的运动$U = \frac12r^2$，取$m = 1$。(a) 平面内的轨道，若干等时间间隔的位置。(b) 同一运动在极坐标卡中的图像。(b) 中曲线竖直平移就得到另一个运动，因为$L$中不含$\theta$。当$r$很大时，角度增长缓慢，而$r^2\theta'$保持不变。
:::

所以角的动量是角动量，长度的动量是普通动量。两条定律其实是同一条定律，只是在不同坐标卡中看到。选哪个坐标卡很关键：在直角坐标中，$x$和$y$都不是@eq:symn-polar的循环坐标，同一种对称性很难看出来。

::: example ex:symn-two-shifts (一条直线上两个物体)
设直线上两点相互吸引，拉格朗日量为$L = \frac12m_1v_1^2 + \frac12m_2v_2^2 - U(x_1 - x_2)$。没有循环坐标。改用相对位置$x = x_1 - x_2$和$X = x_2$。速度为$v_1 = x' + X'$和$v_2 = X'$，所以$X$不出现在$L$中，而且
$$ p_X = m_1(x' + X') + m_2X' = m_1v_1 + m_2v_2 . $$
总动量保持不变。新坐标$X$使两个点共同运动，这是系统的对称性。
:::

::: pitfall pit:symn-momentum (动量并不总是 $mv$)
对于磁场$\mathbf{B} = B\mathbf{e}_3$中的电荷，取$\mathbf{A} = B(0, x, 0)$满足@eq:lagm-charge-l，且无电场。则$L = \frac12m\lvert\mathbf{v}\rvert^2 + eBxv_y$，而$y$和$z$是循环坐标。与$y$对应的常数是$p_y = my' + eBx$，而$my'$在变化。每次计算$\partial L/\partial v^i$。
:::

这种方法需要一个坐标卡，使对称性只平移一个坐标。在$Q$的一小块区域上通常能找到这样的坐标卡，但往往很难找，而且很少能覆盖整个$Q$。接下来的几节将摆脱坐标卡，从映射出发，而不是从坐标出发。

::: check chk:symn-opening
1. 设$L = \frac12m(x'^2 + y'^2 + z'^2) - U(x^2 + y^2)$。在坐标卡$(x, y, z)$中哪些坐标是循环坐标？在柱坐标$(r, \theta, z)$中呢？
2. 设 $L = \frac12(1 + q_1^2)v_2^2 + \frac12v_1^2$。求循环坐标及其动量。$v_2$是否为常量？
3. 物体以$L = \frac12mz'^2 - mgz$下落。$z$是循环坐标吗？$p_z$怎样变化？
:::

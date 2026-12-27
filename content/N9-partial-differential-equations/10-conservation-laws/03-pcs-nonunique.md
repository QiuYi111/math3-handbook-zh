---
title: 解太多
---

取数据为$0$（当$x < 0$）和$1$（当$x > 0$）的 Burgers 方程。速度为$\frac12$的跃变是一个积分解。还有一个更好的。从点$\xi < 0$出发的直线$x = \xi + tg(\xi)$是竖直的，而从$\xi > 0$出发的直线速度为$1$。它们留下了一个楔形区域$0 < x < t$未被填满。我们用从原点出发、满足$0 < c < 1$的直线$x = ct$来填满它，在这样的直线上取值等于速度$c$，即$u = c = \frac xt$。这是楔形区域中的一个解，因为$-\frac{x}{t^2} + \frac xt \cdot \frac1t = 0$。

我们对每一个严格凸通量都这样做。此处这意味着$f \in C^1(\mathbb{R})$和$f'$是严格递增的。因此每个速度至多对应一个值。

::: proposition prop:pcs-fan (扇形波) {lean="none: needs the inverse of f' and integration by parts on a fan in the plane, which Mathlib does not have"}
设$f$严格凸且$u_- < u_+$。设$\varphi(\xi)$在$\xi \le f'(u_-)$处为$u_-$，在$\xi \ge f'(u_+)$处为$u_+$，且数$p$介于$f'(p) = \xi$之间。则$u(x, t) = \varphi\big( \frac xt \big)$在$t > 0$处连续，并且是@eq:pcs-law的积分解，其数据在$u_-$处为$x < 0$，在$x > 0$处为$u_+$。
:::

::: proof
兰兰所考虑的递增连续函数$f'$在$[u_-, u_+]$上的反函数是连续且递增的，因此$\varphi$是连续且非减的。

设 $m(\xi) = \xi\varphi(\xi) - f(\varphi(\xi))$。我们证明 $m$ 可微，且 $m' = \varphi$。对 $\xi \ne \eta$，令 $p = \varphi(\xi)$ 和 $r = \varphi(\eta)$。若 $p \ne r$，则有 $f(r) - f(p) = c(r - p)$，其中 $c = f'(w)$，$w$ 是位于 $p$ 与 $r$ 之间的某个数，且
$$ m(\eta) - m(\xi) = \eta r - \xi p - c(r - p) = (\eta - \xi)p + (\eta - c)(r - p) . $$
当$f'(u_-) \le \xi, \eta \le f'(u_+)$时，数$c$位于$\xi$与$\eta$之间。因此最后一项至多为$|\eta - \xi||r - p|$，且当$\eta \to \xi$时$\frac{m(\eta) - m(\xi)}{\eta - \xi} \to p$。当$\xi \le f'(u_-)$时，函数为$m = \xi u_- - f(u_-)$，其导数为$u_-$；当$\xi \ge f'(u_+)$时同理。在两端的边界处，单侧导数相等。

设 $U(x, t) = t \, m\big( \frac xt \big)$，其中 $t > 0$。此函数属于类 $C^1$，且
$$ U_x = \varphi\Big( \frac xt \Big) = u , \qquad U_t = m\Big( \frac xt \Big) - \frac xt \varphi\Big( \frac xt \Big) = -f(u) . $$
对一个测试函数$\psi \in C^2$，我们做两次分部积分：
$$ \iint \big( u\psi_t + f(u)\psi_x \big) = \iint \big( U_x\psi_t - U_t\psi_x \big) = \iint U(-\psi_{tx} + \psi_{xt}) = 0 . $$
测试函数$\psi \in C^1$是经过光滑化的函数$\psi * \zeta_\varepsilon$的极限，后者的导数一致收敛，因此该方程对它也成立。数据的取法同@eq:pcs-data，因为当$|x| \ge Ct$时$u = g$，其中$C$为常数。所以@lem:pcs-start适用。
:::

这个函数称为**稀疏波**，也叫扇形波。在这样的波中，气体变得越来越稀薄。@fig:pcs-fan把它与跃变作了比较。

::: figure fig:pcs-fan {fig=n9-pcs-fan width=0.95}
在$(x, t)$平面中，具有数据$0$（当$x < 0$）和$1$（当$x > 0$）的方程$u_t + uu_x = 0$的两个积分解，并画出细的特征线。(a) 扇形波：在阴影楔形区域$0 < x < t$中$u = \frac xt$。(b) 沿$x = \frac t2$的跃变（粗线）。特征线从跃变处出发。(c)、(d) 两个解在时刻$t = 2$的图像。
:::

还有更多例子。对每个$0 < c < 1$，都可以取从$0$到$c$的扇形波，再以速度$\frac{1 + c}{2}$从$c$跃变到$1$，该速度大于$c$。即使数据为$g = 0$，也有无穷多个积分解（@exr:pcs-four-pieces）。其中之一是函数$v = \min(0, |x| - \frac t2)$在@ex:phj-two-solutions上的斜率$v_x$。

## 允许哪些跃变

看特征线。在@ex:pcs-speeds的跃变（从$1$降到$0$）旁边取一点$(x, t)$，过它的特征线可以追溯到$t = 0$。因此$(x, t)$处的值来自数据。在向上跃变的旁边，这条线追溯到跃变本身在时刻$t > 0$的位置。那里的值不知从何而来。@fig:pcs-entropy画出了这两种情况。

::: figure fig:pcs-entropy {fig=n9-pcs-entropy width=0.95}
Burgers 方程在速度为$\frac12$的跃变（粗线）处的特征线。(a) 从$u_- = 1$降到$u_+ = 0$：特征线从两侧进入跃变。(b) 从$u_- = 0$升到$u_+ = 1$：特征线从跃变两侧离开。
:::

因此我们要求特征线从两侧都进入跃变：跃变左侧的值比跃变快，右侧的值比跃变慢，
$$ f'(u_-) \ge s \ge f'(u_+) . $$ {#eq:pcs-lax-condition}
对于严格凸的$f$且$u_- \ne u_+$，第一项和最后一项说明$u_- > u_+$。反过来，设$u_- > u_+$，则$s = f'(w)$，其中$u_- > w > u_+$，所以@eq:pcs-lax-condition成立。对严格凸的$f$，我们有**熵条件**：
$$ u_- > u_+ \qquad \text{at each jump: a jump must go down.} $$ {#eq:pcs-down}
若$f$严格凹，即$-f$严格凸，则同样的论证给出$u_- < u_+$。在交通中，跃变必须向上：司机可能突然遇上堵车，但拥堵不会一下子消散。绿灯亮时，从$1$到$0$的跃变变成扇形波（@exr:pcs-green-light）。

满足Rankine-Hugoniot条件和熵条件的跃变是一种**激波**。

这个条件的名称来自气体动力学。气体穿过激波后熵会增大。这个条件给时间定出了方向。若$u(x, t)$是 Burgers 方程的解，则$u(-x, T - t)$也是，但这种关于$x$和$t$的反射会把向下的跃变变成向上的跃变。激波之后，过去无法恢复：@ex:pcs-merge有两个不同的数据，但从时刻$1$起解却相同。

::: check chk:pcs-nonunique
1. 写出$f(u) = e^u$在$u_- = 0$和$u_+ = 1$时的扇形波。
2. 对于线性通量$f(u) = bu$，@eq:pcs-lax-condition允许哪些跃变？
3. 验证从$0$到$c$的扇形波连同从$c$到$1$的跃变是 Burgers 方程的积分解。
:::

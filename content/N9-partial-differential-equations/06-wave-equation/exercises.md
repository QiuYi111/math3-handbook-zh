---
title: 练习
---

::: exercise exr:pwv-sine {level=1}
解$u_{tt} = c^2 u_{xx}$在$\mathbb{R}$上的问题，使用$u(x, 0) = \sin x$和$u_t(x, 0) = 0$。将结果写成乘积形式。哪些点始终不动？
:::

::: exercise exr:pwv-cosine {level=1}
解$u_{tt} = c^2 u_{xx}$在$\mathbb{R}$中，使用$u(x, 0) = 0$和$u_t(x, 0) = \cos x$。
:::

::: exercise exr:pwv-domain {level=1}
设$c = 1$在直线上。求$(3, 2)$的域依赖。哪些区间上的数据决定三角形$(0, 0)$、$(6, 0)$和$(3, 3)$中的$u$？在哪些时刻，$[0, 1]$上的数据可以改变$u(4, t)$？
:::

::: exercise exr:pwv-spherical-waves {level=1}
设$F \in C^2(\mathbb{R})$和$r = |x|$用于$x \in \mathbb{R}^3$。

1. 证明 $u = \frac{F(r - t)}{r}$ 满足 $u_{tt} = \Delta u$ 在 $x \ne 0$ 的条件下。
2. 对于哪些$F$，在$x = 0$附近，$u$对每个$t \in \mathbb{R}$是有界的？
3. $\frac{F(r - t)}{r}$是$x \ne 0$在$\mathbb{R}^2$中的解，对所有$F$都成立吗？
:::

::: exercise exr:pwv-parallelogram {level=2}
证明 @prop:pwv-parallelogram。使用变量 $\xi = x + ct$ 和 $\eta = x - ct$，并在矩形区域上积分。
:::

::: exercise exr:pwv-free-end {level=2}
一根长度为$[0, \infty)$的弦从静止状态具有形状$g \in C^2([0, \infty))$，其末端是自由的：$u_x(0, t) = 0$在$t \ge 0$处成立。

1. 对$g$施加什么条件，才能保证$C^2$类解的存在？证明该条件是充分的，并求出$x \ge ct$和$x \le ct$的解。解是否唯一？
2. 一个高度为$1$的脉冲传到自由端。端点上升到多高？
:::

::: exercise exr:pwv-right-wave {level=2}
设 $g \in C^2(\mathbb{R})$ 和 $h \in C^1(\mathbb{R})$。对于哪些数据，解在 $\mathbb{R}$ 处具有形式 $u(x, t) = G(x - ct)$，即向右传播而无向左传播的波？
:::

::: exercise exr:pwv-period {level=2}
设$u$在$[0, \pi] \times [0, \infty)$上属于$C^2$类，且满足$u_{tt} = u_{xx}$与$u(0, t) = u(\pi, t) = 0$。证明$u(x, t + \pi) = -u(\pi - x, t)$，并证明$u$在$t$中具有周期$2\pi$。给出一个具有更小周期$\pi$的解。
:::

::: exercise exr:pwv-duration {level=2}
在以速度$c$运动的$\mathbb{R}^3$中，设$g$和$h$在半径为$a$的球外均为$0$。一名听者位于距球心$d > a$处。

1. 在哪些时间段内听众能听到声音？持续多久？这个时间如何依赖于$d$？
2. 声速是$340 \, \mathrm{m/s}$。求$a = 1 \, \mathrm{m}$和$d = 100 \, \mathrm{m}$的时间。
:::

::: exercise exr:pwv-epd {level=3}
1. 合上书本，对$w \in C^2(\mathbb{R}^n)$和$r > 0$证明@eq:pwv-darboux，使用单位球内的散度定理。然后证明@eq:pwv-epd。
2. 证明其逆命题。设$u$在$\mathbb{R}^n \times (0, T)$上属于类$C^2$，对每个$x$，令$M_u(x, r, t)$满足@eq:pwv-epd的第一个方程对$r > 0$。则$u_{tt} = \Delta u$。
:::

::: exercise exr:pwv-decay {level=3}
证明 @prop:pwv-decay。

1. 设 $S$ 是 $\partial B(x, t)$ 在 $B(0, a)$ 中的部分。证明其面积至多为 $4\pi a^2$。将 $S$ 视为一个顶角为 $\theta_0$、顶点在 $x$ 的帽形区域，并分别考虑 $\theta_0 \le \frac\pi2$ 和 $\theta_0 > \frac\pi2$ 两种情形。
2. 推导$t \ge a$和$t < a$的界。
3. 用@eq:pwv-radial证明最后的结论。
:::

::: exercise exr:pwv-telegraph {level=3}
长电缆中的电压$u$在电缆平衡时满足 Telegraph 方程$u_{tt} + 2u_t + u = u_{xx}$，当时间和长度以合适的单位测量时。

1. 证明 $v = e^t u$ 满足波动方程，并求出 $u(x, 0) = g(x) \in C^2(\mathbb{R})$ 和 $u_t(x, 0) = h(x) \in C^1(\mathbb{R})$ 的 $u$。
2. 设$g$和$h$在某个有界区间外为$0$。对于哪些$h$，$e^t u$是两个相互远离的脉冲之和，每个脉冲在某个有界区间外为$0$？对于哪些$h$，每个脉冲在$t = 0$处为$\frac12 g$？阻尼对消息有何影响？
:::

::: exercise exr:pwv-five {level=3}
设$u$为$u_{tt} = \Delta u$在$\mathbb{R}^5$中的解，属于$C^3$类，在$\mathbb{R}^5 \times [0, \infty)$上，具有数据$g$和$h$。

1. 设 $M = M_u(x, r, t)$ 和 $v = 3rM + r^2 M_r$。证明 $v = \frac1r \partial_r (r^3 M)$ 和 $v_{tt} = v_{rr}$。
2. 推导出对于 $t > 0$
$$ u(x, t) = \frac13 \, \partial_t \Big( \frac1t \, \partial_t \big( t^3 M_g(x, t) \big) \Big) + \frac13 \cdot \frac1t \, \partial_t \big( t^3 M_h(x, t) \big) . $$ {#eq:pwv-five}
3. 哪些导数出现在$g$和$h$中？惠更斯原理是否成立？用$g = 0$和$h(x) = |x|^2$检验该公式。
:::

::: exercise exr:pwv-wall {level=3}
空气充满 $\mathbb{R}^3$ 的半空间 $x_3 > 0$，且满足 $c = 1$。设 $g \in C^3(\mathbb{R}^3)$ 和 $h \in C^2(\mathbb{R}^3)$ 为位于球 $B(p, a)$ 外部的 $0$，且满足 $p = (0, 0, b)$ 和 $b > a$。

1. 求解$x_3 \ge 0$，利用这些数据以及墙上标示的$u = 0$和$x_3 = 0$。证明它在墙上的所有属于$C^2$类的解中是唯一的。
2. 对墙上的$\partial u / \partial x_3 = 0$做同样的处理。不要求唯一性。
3. 兰兰站在$x$处。回声何时开始？对于哪一个$x$，声音与回声之间是寂静的？
:::

::: exercise exr:pwv-functions {level=4 source=dalembert1747}
达朗贝尔于1747年发现了这两个波。他要求$F$和$G$由一个公式表示。欧拉希望允许手可以画出的每一条曲线，例如被拨动的弦。

1. 设$u$在$\mathbb{R}^2$上连续，并满足平行四边形法则@eq:pwv-parallelogram。证明$u(x, t) = F(x + ct) + G(x - ct)$中$F$与$G$连续。
2. 证明这样的函数是每类有界集合上由类$C^2$的解的均匀极限。
3. 证明逆命题：若类$C^2$在$\mathbb{R}^2$上的解在有界集上一致趋于$u$，则$u$连续且满足该法则。
4. 谁是对的关于被拨动的弦？
:::

::: exercise exr:pwv-light-rays {level=4 source=kirchhoff1883}
在关于光线的论文中，基尔霍夫发现某点处的光强可以通过其周围一个闭合曲面上的光强来求得。设$U \subseteq \mathbb{R}^3$为有界且开的区域，其边界为光滑曲面$x \in U$，设$u$为在$\mathbb{R}^3 \times \mathbb{R}$上属于类$C^2$的方程$u_{tt} = \Delta u$的解。设$\varrho(y) = |y - x|$，对于函数$\varphi(y, t)$，定义$[\varphi](y) = \varphi(y, t - \varrho(y))$。证明
$$ u(x, t) = \frac{1}{4\pi} \int_{\partial U} \Big( \frac{[\partial_\nu u]}{\varrho} - [u] \, \partial_\nu \frac1\varrho + \frac{[u_t]}{\varrho} \, \partial_\nu \varrho \Big) dS . $$ {#eq:pwv-light-rays}

1. 证明场$\frac1\varrho [\nabla u] - [u] \nabla \frac1\varrho + \frac1\varrho [u_t] \nabla\varrho$在$y \ne x$处的散度为$0$。
2. 去掉围绕$x$的一个小球，完成证明。
3. 本章中哪一个公式对应$U = B(x, t)$？
:::

::: exercise exr:pwv-order {level=2 compute=true}
使用@alg:pwv-leapfrog与$c = 1$。

1. 函数$u = \sin \pi x \cos \pi t + \frac12 \sin 3\pi x \cos 3\pi t$在$[0, 1]$上求解具有固定端点的方程。取$\delta = \frac1N$与$N = 20, 40, 80, 160$，计算至$t = \frac34$。此时求出$\lambda = \frac12$和$\lambda = 1$的最大误差，并确定其阶数。
2. 对于$\lambda = 1.05$，从行中间的$U_j^0 = U_j^1 = 1$开始，其余位置为$N = 400$和$0$。计算$\lVert U^{k+1} \rVert / \lVert U^k \rVert$对应$k = 50$、$100$和$150$，并与$q$比较。
:::

::: exercise exr:pwv-lean {level=2 lean=true}
在 Lean 中使用 Mathlib，设 $F, G \colon \mathbb{R} \to \mathbb{R}$二阶可导。证明 $u(x, t) = F(x - t) + G(x + t)$在每一点满足 $u_{tt} = u_{xx}$。使用 `deriv_comp_const_sub`或 `HasDerivAt`。
:::

## 谈谈它

- 为什么墙壁裸露的房间使语音难以理解，尽管声音在$\mathbb{R}^3$处有锐利的末端？
- 热方程使其数据变得平滑，而波动方程则不会。哪个解公式性质体现了这一点？
- 两人告诉你，鞭子响是因为聚焦，或者是因为末端细小。本章哪些事实能帮助判断？
- 项目：在大礼堂或墙壁前拍手。记录拍手声与第一次回声之间的时间间隔，并计算墙的距离。然后将礼堂建模为一个长方体，找出声源在最多三次反射下的镜像位置。将计算出的时间与实际录音中的时间进行比较。

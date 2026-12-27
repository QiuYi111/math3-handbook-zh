---
title: 出处
---

## 延迟势

扬声器在一段时间内对空气施力。这是方程右端的源$f(x, t)$。由杜哈梅原理（@def:pht-duhamel），解是若干个无源波的叠加，每个对应一个时刻$s$。对于含$u_{tt}$的方程，在短时间$ds$内施加大小为$f(\cdot, s)$的推力，会使速度改变$f(\cdot, s) \, ds$。所以从时刻$s$开始的波，初值为$0$，初速度为$f(\cdot, s)$。在$\mathbb{R}^3$中，它由基尔霍夫公式给出为$(t - s) M_{f(\cdot, s)}(x, t - s)$。

::: theorem thm:pwv-retarded (有源波) {lean="none: Mathlib has no Duhamel principle for the wave equation and no retarded potentials"}
设$f$在$\mathbb{R}^3 \times [0, \infty)$上属于$C^2$类。对$x \in \mathbb{R}^3$和$t \ge 0$，令
$$ u(x, t) = \int_0^t (t - s) \, M_{f(\cdot, s)}(x, t - s) \, ds . $$ {#eq:pwv-duhamel}

1. 函数$u$在$\mathbb{R}^3 \times [0, \infty)$上属于$C^2$类。它满足$u_{tt} - \Delta u = f$，且满足$u(x, 0) = 0$和$u_t(x, 0) = 0$。
2. 对于$T > 0$，在$\mathbb{R}^3 \times [0, T]$上没有其他属于$C^2$类的解。
3. 我们有
$$ u(x, t) = \frac{1}{4\pi} \int_{B(x, t)} \frac{f\big( y, \, t - |y - x| \big)}{|y - x|} \, dy . $$ {#eq:pwv-retarded}
:::

积分@eq:pwv-retarded是$f$的**推迟势**。它的形式与密度为$f$的电荷的势相同。但点$y$对$x$的作用，取的是$f$在较早时刻$t - |y - x|$的值，此时信号刚离开$y$。

::: proof
*第一步：被积函数。* 设
$$ N(x, t, s) = t \, M_{f(\cdot, s)}(x, t) = \frac{t}{4\pi} \int_{S^2} f(x + tz, s) \, d\sigma(z) \qquad (x \in \mathbb{R}^3, \ t \in \mathbb{R}, \ s \ge 0) . $$
$f(x + tz, s)$直到$2$阶的各阶导数在$(x, t, s, z)$内连续，且$z$在紧集上取值。如同@prop:pwv-epd的证明中那样，$N$属于$C^2$类。对每个固定的$s$，@thm:pwv-kirchhoff的证明中的第一步给出
$$ N_{tt} = \Delta N , \qquad N(x, 0, s) = 0 , \qquad N_t(x, 0, s) = f(x, s) . $$ {#eq:pwv-duhamel-start}

*第二步：$u$的导数。* 我们有$u(x, t) = \int_0^t N(x, t - s, s) \, ds$。对于$C^1$类函数$P(x, t, s)$，
$$ \frac{\partial}{\partial t} \int_0^t P(x, t - s, s) \, ds = P(x, 0, t) + \int_0^t P_t(x, t - s, s) \, ds , $$
由基本定理及积分号下求导可得。令$P = N$，然后令$P = N_t$，@eq:pwv-duhamel-start式给出
$$ u_t = \int_0^t N_t(x, t - s, s) \, ds , \qquad u_{tt} = f(x, t) + \int_0^t N_{tt}(x, t - s, s) \, ds . $$
$x$中的导数移到积分号内，且$\Delta u = \int_0^t \Delta N(x, t - s, s) \, ds$。因此得$u_{tt} - \Delta u = f$。

*第三步：确定$C^2$类直到$t = 0$。* 取$s = t\varsigma$后，这些积分都等于$t \int_0^1 Q(x, t - t\varsigma, t\varsigma) \, d\varsigma$，其中$Q$是连续函数。因此，对于$t \ge 0$，它们在$(x, t)$上连续。$u_{x_i x_j}$和$u_{t x_i}$也是如此。在$t = 0$处，$u$和$u_t$的积分为$0$。

*第四步：唯一性。* 两个解之差满足无源项的方程，且数据为$0$。由@thm:pwv-kirchhoff可知，它为$0$。

*第五步：另一种形式。* 令$\rho = t - s$，并以$x$为中心使用极坐标（@thm:cvar-polar）：
$$ u(x, t) = \int_0^t \frac{\rho}{4\pi\rho^2} \int_{\partial B(x, \rho)} f(y, t - \rho) \, dS(y) \, d\rho = \frac{1}{4\pi} \int_{B(x, t)} \frac{f(y, t - |y - x|)}{|y - x|} \, dy . $$
被积函数可积，因为$\frac{1}{|y - x|}$在$\mathbb{R}^3$中$x$的附近可积。
:::

取@thm:pwv-kirchhoff中那样的初始数据$g$和$h$，再加上该定理的解。对于速度$c$，用与@eq:pwv-scale中相同的缩放，可把$f$变为$\frac{1}{c^2} f$，且
$$ u(x, t) = \frac{1}{4\pi c^2} \int_{B(x, ct)} \frac{f\big( y, \, t - |y - x|/c \big)}{|y - x|} \, dy . $$ {#eq:pwv-retarded-speed}

::: example ex:pwv-switch (一个被开启的源)
设$f(y, t) = \varphi(y)$，其中$\varphi \in C^2(\mathbb{R}^3)$且$\varphi = 0$在$B(0, a)$之外。源从$t = 0$开始，然后保持不变。对于$t \ge |x| + a$，球$B(x, t)$包含$B(0, a)$，且
$$ u(x, t) = \int_{\mathbb{R}^3} \frac{\varphi(y)}{4\pi |y - x|} \, dy . $$
从这时起，$u(x, t)$恰好是$-\Delta u = \varphi$的定常解，也就是第四章中的牛顿势。对于$t \le |x| - a$，其值为$0$。因此，定常场在以速度$1$移动的波前之后形成。在$\mathbb{R}^2$中没有定常场：对于$\varphi \ge 0$，并非$0$处处成立，尾部@eq:pwv-tail使$u(x, t)$至少按$\ln t$的倍数增长。
:::

::: example ex:pwv-source-line (一条直线上的源)
在一维中，从时刻$s$开始的波是$\frac{1}{2c} \int_{x - c(t - s)}^{x + c(t - s)} f(y, s) \, dy$。因此，对$\mathbb{R} \times [0, \infty)$上$C^1$类的$f$，零数据的解是
$$ u(x, t) = \frac{1}{2c} \int_0^t \int_{x - c(t - s)}^{x + c(t - s)} f(y, s) \, dy \, ds . $$ {#eq:pwv-source-line}
这等于$\frac{1}{2c}$乘以$f$在以顶点$(x, t)$、底边为依赖域[?]的三角形上的积分。对于承受自身重量的弦，$f = -b$，其中$b$为重力加速度。该三角形的面积为$ct^2$，且$u = -\frac12 bt^2$。一根被释放的无限长弦自由下落。
:::

::: check chk:pwv-sources
1. 分别由@eq:pwv-duhamel和@eq:pwv-retarded求$\mathbb{R}^3$中$f = 1$、数据为零的解。
2. 太阳光到达地球大约需要$500$秒。在时刻$t$，地球上的$u$所用的是太阳上某一点的哪个$f$值，即@eq:pwv-retarded-speed？
3. 在第二步中，$u_{tt}$中的项$f(x, t)$来自哪里？为什么$u_t$中没有这样的项？
:::

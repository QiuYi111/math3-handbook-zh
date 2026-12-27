---
title: 波动方程
---

**波动方程**是函数$u_{tt} = \Delta u$在$u(x, t)$下满足$x \in \mathbb{R}^n$和$t \in \mathbb{R}$的方程。它描述了在$n = 1$时的弦、在$n = 2$时的膜以及在$n = 3$时的声波，单位中波速为$1$。初始数据是$t = 0$时刻的位置$u = f$和速度$u_t = g$。在每个频率下，解为$\hat u(\cdot, t) = C_t \hat f + S_t \hat g$，其中
$$ C_t(\xi) = \cos(2\pi t |\xi|) , \qquad S_t(\xi) = \frac{\sin(2\pi t |\xi|)}{2\pi |\xi|} , \qquad S_t(0) = t . $$ {#eq:fpde-wave-factors}

## 解的构成

函数$|\xi|$在$0$处没有导数，但$C_t$和$S_t$有任意阶导数。它们的幂级数是
$$ C_t(\xi) = \sum_{j \ge 0} \frac{(-1)^j (2\pi t)^{2j}}{(2j)!} \, |\xi|^{2j} , \qquad S_t(\xi) = \sum_{j \ge 0} \frac{(-1)^j (2\pi)^{2j} t^{2j + 1}}{(2j + 1)!} \, |\xi|^{2j} . $$
它们只含$|\xi|$的偶次幂，且$|\xi|^2 = \xi_1^2 + \dots + \xi_n^2$是多项式。对于$|\xi| \ge 1$，$|\xi|$的阶数至少为$1$的导数都有界。因此$C_t$和$S_t$关于$\xi$的每阶导数都有界，且对$|t| \le T$一致有界。因此$C_t$和$S_t$具有缓增性，作用于$\mathcal{S}'(\mathbb{R}^n)$上。

::: theorem thm:fpde-wave (波动方程) {lean="none: Mathlib has no wave equation for tempered distributions"}
设 $f, g \in \mathcal{S}'(\mathbb{R}^n)$。

1. 存在唯一的族$u(t) \in \mathcal{S}'(\mathbb{R}^n)$，$t \in \mathbb{R}$，满足$u''(t) = \Delta u(t)$，$u(0) = f$和$u'(0) = g$，且$u(t)$和$u'(t)$在每个区间$[-T, T]$上都是有界族。它由$\hat u(t) = C_t \hat f + S_t \hat g$给出。
2. 如果$f, g \in \mathcal{S}(\mathbb{R}^n)$，则$u$是$\mathbb{R}^n \times \mathbb{R}$上的光滑函数，满足$u_{tt} = \Delta u$，且对每个$t$都有$u(\cdot, t) \in \mathcal{S}(\mathbb{R}^n)$。
:::

::: proof
计划是把$C_t$和$S_t$移到测试函数上，并用一个反向运行的解作测试来证明唯一性。

存在性。设$\psi \in \mathcal{S}(\mathbb{R}^n)$。由上述界，$q_N(C_t \psi)$和$q_N(S_t \psi)$在$|t| \le T$上至多为$C q_N(\psi)$。由关于$t$的泰勒公式，$C_t \psi$和$S_t \psi$作为$t$的函数在$\mathcal{S}(\mathbb{R}^n)$中有导数，即$-4\pi^2 |\xi|^2 S_t \psi$和$C_t \psi$。因此$\hat u(t)(\psi) = \hat f(C_t \psi) + \hat g(S_t \psi)$有二阶导数$\hat u(t)(-4\pi^2 |\xi|^2 \psi)$，在$t = 0$处的函数值和导数值分别为$\hat f(\psi)$和$\hat g(\psi)$。逆变换给出$u$，其中$u$和$u'$在$[-T, T]$上有界。

唯一性。设$u$是任一这样的族，固定$t$，并令$\varphi_s = S_{t - s} \psi$。则$\varphi_s' = -C_{t - s} \psi$和$\varphi_s'' = -4\pi^2 |\xi|^2 \varphi_s$。由@lem:fpde-product，函数$G(s) = \hat u'(s)(\varphi_s) - \hat u(s)(\varphi_s')$的导数是$\hat u''(s)(\varphi_s) - \hat u(s)(\varphi_s'') = \hat u(s)(-4\pi^2 |\xi|^2 \varphi_s + 4\pi^2 |\xi|^2 \varphi_s) = 0$。在$s = t$处有$\varphi_t = 0$和$\varphi_t' = -\psi$，所以$G(t) = \hat u(t)(\psi)$。在$s = 0$处得到$G(0) = \hat g(S_t \psi) + \hat f(C_t \psi)$。由于$G(t) = G(0)$，数据决定了$\hat u(t)$。

第二部分。现在$\hat u(\cdot, t) \in \mathcal{S}(\mathbb{R}^n)$，所以$u(\cdot, t) \in \mathcal{S}(\mathbb{R}^n)$和$u(x, t) = \int \hat u(\xi, t) e^{2\pi i x \cdot \xi} \, d\xi$。$x$和$t$中的所有导数都可在积分号下求取（@thm:mct-parameter-derivative）。
:::

## 一维

::: proposition prop:fpde-dalembert (达朗贝尔（d'Alembert）公式) {lean="none: Mathlib has no d'Alembert formula for the wave equation"}
设$n = 1$，$f$属于$C^2$类，$g$属于$C^1$类，均在$\mathbb{R}$上。则
$$ u(x, t) = \frac{f(x + t) + f(x - t)}{2} + \frac12 \int_{x - t}^{x + t} g(y) \, dy $$ {#eq:fpde-dalembert}
属于$C^2$类，并且是$u_{tt} = u_{xx}$在$\mathbb{R}^2$上满足$u(x, 0) = f(x)$和$u_t(x, 0) = g(x)$的唯一$C^2$解。当$f, g \in \mathcal{S}(\mathbb{R})$时，它就是@thm:fpde-wave的解。
:::

::: proof
两次求导表明@eq:fpde-dalembert是满足这些数据的解。设$u$是任一$C^2$解，并令$w = u_t + u_x$。则$w_t - w_x = u_{tt} - u_{xx} = 0$。因此$w$在$x + t$为常数的直线上是常数，且$w(x, t) = h(x + t)$，其中$h = g + f'$。在直线$x = a + s$上（$t = s$），函数$u$关于$s$的导数为$w = h(a + 2s)$。我们从$0$积分到$t$，其中$a = x - t$：
$$ u(x, t) = f(x - t) + \int_0^t h(x - t + 2s) \, ds = f(x - t) + \frac12 \int_{x - t}^{x + t} \big( g(y) + f'(y) \big) \, dy . $$
这就是@eq:fpde-dalembert。关于@thm:fpde-wave的函数也是一个$C^2$解，所以两者相同。
:::

乘子也说明了同样的事：$C_t(\xi) = \frac12 (e^{2\pi i t \xi} + e^{-2\pi i t \xi})$是两个平移因子的和的一半，而$S_t$是$\frac12 \mathbf{1}_{[-t, t]}$在$t > 0$时的变换。@fig:fpde-wave显示了两项。

::: figure fig:fpde-wave {fig=n8-fpde-wave width=0.95}
达朗贝尔公式在$t = 0$（细线）、$1$和$2.5$时的两部分。左图：$f = e^{-\pi x^2}$，$g = 0$。波峰分成两个高度减半的波峰。右图：$f = 0$，$g = e^{-\pi x^2}$。解上升到接近$\frac12$，并在两个波前之间保持该值。
:::

对于$t > 0$，值$u(x, t)$只依赖于$[x - t, x + t]$中的数据。所以信号传播速度至多为$1$。波动方程不平滑：若$g = 0$，且$f$有一个角点，则$u$在每个时刻$t \ne 0$有两个角点。

## 能量

::: proposition prop:fpde-wave-energy (能量守恒) {lean="none: Mathlib has no wave equation and no conservation of energy"}
设$f \in H^1(\mathbb{R}^n)$，$g \in L^2(\mathbb{R}^n)$，且$u$是@thm:fpde-wave的解。则对每个$t$，有$u(t) \in H^1(\mathbb{R}^n)$和$u'(t) \in L^2(\mathbb{R}^n)$，且能量
$$ E(t) = \frac12 \int_{\mathbb{R}^n} \big( |u'(t)|^2 + |\nabla u(t)|^2 \big) \, dx $$
不依赖于$t$。
:::

::: proof
设$a(t) = 2\pi |\xi| \, \hat u(t)$，$b(t) = \hat u'(t)$和$\alpha = 2\pi t |\xi|$。由@eq:fpde-wave-factors，
$$ a(t) = \cos \alpha \; a(0) + \sin \alpha \; b(0) , \qquad b(t) = -\sin \alpha \; a(0) + \cos \alpha \; b(0) . $$
这里$a(0) = 2\pi|\xi| \hat f$和$b(0) = \hat g$在$L^2(\mathbb{R}^n)$中，所以$a(t)$和$b(t)$也在其中。又因$|C_t| \le 1$和$|S_t| \le |t|$，有$\hat u(t) \in L^2(\mathbb{R}^n)$。该矩阵是旋转，所以对几乎每个$\xi$都有$|a(t)|^2 + |b(t)|^2 = |a(0)|^2 + |b(0)|^2$。由Plancherel定理，$\int |\nabla u(t)|^2 = \int |a(t)|^2$和$\int |u'(t)|^2 = \int |b(t)|^2$。我们对$\xi$积分。
:::

## 三维情形

对于$n = 3$，设$M_t h(x)$是$h$在球面$|y - x| = t$上的平均值。若$f$属于$C^3$类，$g$属于$C^2$类，则对$t > 0$，解由基尔霍夫（Kirchhoff）公式给出
$$ u(x, t) = \frac{\partial}{\partial t} \big( t \, M_t f(x) \big) + t \, M_t g(x) . $$ {#eq:fpde-kirchhoff}
我们仅在此陈述它[@kirchhoff1883]，[@evans2010，第2.4.1节]。@exr:fpde-kirchhoff对$\mathcal{S}(\mathbb{R}^3)$中的数据推导了它，N9则用球面平均按所述形式证明了它。

设$f$和$g$在以$0$为中心、半径为$r$的球外为零。以$x$为中心、半径为$t$的球仅当$t - r \le |x| \le t + r$时才与此球相交。所以在此壳层外$u(x, t) = 0$（@fig:fpde-light-cone）。这种情形称为*尖锐波前*：位于$x$的听者把短声听成短声。

::: figure fig:fpde-light-cone {fig=n8-fpde-light-cone width=0.75}
$\mathbb{R}^3$中来自半径为$r = \frac12$的球内数据的波，截面取在$x_2 = x_3 = 0$。解只可能在阴影区域$t - r \le |x| \le t + r$中非零。虚线是$|x| = t$。位于$x_1 = 2$的听者在$t = 1.5$到$t = 2.5$之间听到波。
:::

波前并非在所有维数中都尖锐。对$n = 1$，@eq:fpde-dalembert中的速度项在波前之后留下$\frac12 \int g$，如@fig:fpde-wave右侧所示。对$n = 2$，解用到整个圆盘$|y - x| \le t$中的数据，膜上的波会留下尾波。在每一维中，速度至多为$1$。我们只对$n \ge 2$陈述这些事实，N9证明了它们。

::: algorithm alg:fpde-wave (用两个因子求解波动方程)
1. 输入：$[-\frac L2, \frac L2)$上的样本$f_j$和$g_j$，如@alg:fpde-heat所示，以及时间$t$
2. $c, d \leftarrow$$f$和$g$的快速变换
3. 对每个$k$，令其频率为$\xi$：$w \leftarrow 2\pi|\xi|$；若$w > 0$，则$s \leftarrow \sin(wt)/w$，否则$t$；$c_k \leftarrow \cos(wt) \, c_k + s \, d_k$
4. 返回$c$的快速逆变换
:::

```go file=examples/N8/pde/pde.go region=wave
c, d := Forward(f), Forward(g)
for k := range c {
    w := 2 * math.Pi * math.Abs(Freq(k, len(c), length))
    s := t
    if w > 0 {
        s = math.Sin(w*t) / w
    }
    c[k] = complex(math.Cos(w*t), 0)*c[k] + complex(s, 0)*d[k]
}
u := Backward(c)
```

只要没有来自相邻副本的波到达，答案就是正确的。一步可到达任意时刻$t$。

::: check chk:fpde-wave
1. 设$n = 1$，$f = 0$，且$g$是$[-1, 1]$的指示函数。求$t > 0$时的$u(0, t)$。
2. 为什么$\sin(2\pi t|\xi|)$去掉分母后不具有缓增性？
3. 设$f \in L^2(\mathbb{R}^n)$和$g = 0$。证明$\lVert u(t) \rVert_2 \le \lVert f \rVert_2$。等号成立吗？
:::

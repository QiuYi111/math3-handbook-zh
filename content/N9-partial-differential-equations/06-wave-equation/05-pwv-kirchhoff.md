---
title: 基尔霍夫公式
---

## 公式

设$n = 3$，且$c = 1$。由@cor:pwv-string，函数$v = rM_u$的行为像一根弦，初始数据为$rM_g$和$rM_h$。由达朗贝尔公式得$v$，而$v_r(0, t)$就是$u(x, t)$。这告诉我们$u$必须是什么。定理表明，所得结果确实是一个解。N8给出了这个公式（@eq:fpde-kirchhoff），并在习题中只对施瓦茨函数作了证明。

::: theorem thm:pwv-kirchhoff (基尔霍夫公式) {lean="none: Mathlib has no spherical means and no surface integrals on spheres in R^3 with derivatives in the radius"}
设$g \in C^3(\mathbb{R}^3)$和$h \in C^2(\mathbb{R}^3)$。对于$x \in \mathbb{R}^3$和$t \ge 0$，置
$$ u(x, t) = \frac{\partial}{\partial t} \big( t \, M_g(x, t) \big) + t \, M_h(x, t) . $$ {#eq:pwv-kirchhoff}

1. 函数$u$在$\mathbb{R}^3 \times [0, \infty)$上属于类$C^2$，并且满足$u_{tt} = \Delta u$及$u(x, 0) = g(x)$、$u_t(x, 0) = h(x)$。
2. 设$T > 0$。在$\mathbb{R}^3 \times [0, T]$上，没有其他属于类$C^2$且满足这些数据的解。
3. 当$t > 0$时，
$$ u(x, t) = \frac{1}{4\pi t^2} \int_{\partial B(x, t)} \Big( g(y) + \nabla g(y) \cdot (y - x) + t \, h(y) \Big) \, dS(y) . $$ {#eq:pwv-kirchhoff-surface}
:::

这个公式的两种形式称为**基尔霍夫公式**。

::: proof
计划：我们证明$tM_h$满足该方程，接着证明$\partial_t(tM_g)$也满足，然后验证两个初始值。解的唯一性由函数$rM$的达朗贝尔公式给出。

*第一步：函数 $tM_w$.* 设 $w \in C^k(\mathbb{R}^3)$，其中 $k \ge 2$ 且 $N_w(x, t) = tM_w(x, t)$。由 @prop:pwv-epd 知其在 $\mathbb{R}^3 \times \mathbb{R}$ 上属于类 $C^k$。在 $n = 3$ 上满足 $M = M_w$ 和 @eq:pwv-darboux，
$$ \partial_t^2 N_w = 2M_t + tM_{tt} = t \Big( M_{tt} + \frac2t M_t \Big) = t \, \Delta_x M = \Delta_x N_w \qquad (t \ne 0) . $$
两边关于$t$连续，因此方程在$t = 0$处也成立，在那里两边都是$0$。所以$N_h$属于类$C^2$并满足该方程。

*第二步：函数 $\partial_t N_g$.* 因为 $g \in C^3$，$N_g$属于类 $C^3$，$\partial_t N_g$属于类 $C^2$。我们可以交换至阶数 $3$的导数，因此 $\partial_t^2 (\partial_t N_g) = \partial_t \Delta N_g = \Delta (\partial_t N_g)$。故 $u = \partial_t N_g + N_h$属于类 $C^2$，并满足该方程。

*第3步：初始值。* 对于$w = g$和$w = h$，我们有$\partial_t N_w = M_w + t \, \partial_t M_w$，它在$t = 0$处等于$w(x)$。另外有$N_w(x, 0) = 0$，且由第1步得$\partial_t^2 N_w(x, 0) = 0$。因此
$$ \begin{aligned} u(x, 0) &= \partial_t N_g(x, 0) + N_h(x, 0) = g(x) + 0 , \\ u_t(x, 0) &= \partial_t^2 N_g(x, 0) + \partial_t N_h(x, 0) = 0 + h(x) . \end{aligned} $$

*第4步：唯一性。* 设$w$为两个解的差，固定$x$。由@cor:pwv-string知函数$v(r, t) = rM_w(x, r, t)$在$\mathbb{R} \times [0, T]$上属于类$C^2$，且满足$v_{tt} = v_{rr}$，其边界数据为$0$。由@thm:pwv-dalembert的第2部分得$v = 0$。因此$w(x, t) = v_r(0, t) = 0$。

*第5步：球面积分。* 我们有$M_g(x, t) = \frac{1}{4\pi} \int_{S^2} g(x + tz) \, d\sigma(z)$，且可以在积分号下求导。因此$\partial_t (tM_g)$是$S^2$上$g(x + tz) + t \nabla g(x + tz) \cdot z$的平均值。令$y = x + tz$。则$tz = y - x$，且$dS(y) = t^2 \, d\sigma(z)$。
:::

再次不需要对$u$的增长性作任何假设。原因在第4步。对小的$r$，值$v(r, t)$只用到了$|s| \le r + t$上的数据$v(s, 0)$，所以值$w(x, t)$只用到了球$\bar B(x, t)$里的数据。远处的$w$来不及把影响传到$x$。热方程具有无限传播速度，因此第5章需要这样的条件。

对于速度 $c$，@eq:pwv-scale给出
$$ u(x, t) = \frac{\partial}{\partial t} \big( t \, M_g(x, ct) \big) + t \, M_h(x, ct) . $$ {#eq:pwv-kirchhoff-speed}

这里的数据必须比达朗贝尔定理的要求多一阶导数，因为公式中含有$\nabla g$。@sec:pwv-focus表明，假设中不能省略对$g$的三阶导数条件。由@eq:pwv-kirchhoff-surface我们还能看出$u$如何依赖于数据：
$$ |u(x, t)| \le \sup |g| + t \sup |\nabla g| + t \sup |h| . $$ {#eq:pwv-kirchhoff-bound}

::: example ex:pwv-plane-wave (平面波)
设$e \in \mathbb{R}^3$为单位向量，$F \in C^3(\mathbb{R})$。函数$u = F(x \cdot e - t)$在垂直于$e$的平面上为常数，并沿方向$e$向前移动。我们有$u_{tt} = F''$和$\Delta u = |e|^2 F''$，所以它是$g(x) = F(x \cdot e)$和$h(x) = -F'(x \cdot e)$对应的解。由唯一性，公式必须给出这个解。取$F = \cos$和$x = 0$，它表明$\cos(tz_1) - tz_1 \sin(tz_1) + t \sin(tz_1)$在球面上的平均值为$\cos t$。最后一项关于$z_1$是奇函数，平均值为$0$。其余各项的平均值为$\frac{d}{dt} \big( t \cdot \frac{\sin t}{t} \big) = \cos t$。
:::

## 一个球发出的声音

::: example ex:pwv-sound (单位球发出的声音)
设$g = 0$，在单位球$B(0, 1)$上令$h = 1$，在其他地方令$h = 0$。这不是$C^2$类函数，所以我们先说明该公式的含义。对$t > 0$，令$u(x, t) = tM_h(x, t)$。取$h_k \in C^2(\mathbb{R}^3)$，使$0 \le h_k \le 1$，且对$|y| \ne 1$有$h_k(y) \to h(y)$。如果$\partial B(x, t)$不是单位球面本身，它与单位球面至多相交于一个圆，该圆的面积为$0$。由控制收敛定理得$tM_{h_k}(x, t) \to tM_h(x, t)$。所以，除$x = 0$、$t = 1$外，$u$在每一点都是$h_k$的解的极限。

现在$u(x, t)$等于$t$乘以球面$\partial B(x, t)$落在单位球内的那一部分的面积。设$d = |x| > 0$，设$\theta$为点$x$处$y - x$与$-x$的夹角（@fig:pwv-kirchhoff）。则$|y|^2 = d^2 + t^2 - 2dt \cos\theta$，而$|y| < 1$等价于$\cos \theta > \frac{d^2 + t^2 - 1}{2dt}$。球面上满足$\cos \theta > \kappa$的部分占总面积的份额是$\frac{1 - \kappa}{2}$，其中$|\kappa| \le 1$。因此
$$ u(x, t) = \frac t2 \Big( 1 - \frac{d^2 + t^2 - 1}{2dt} \Big) = \frac{1 - (d - t)^2}{4d} \qquad \text{if } |d - t| \le 1 \le d + t . $$ {#eq:pwv-sound}
对于$d > 1$，$0$在其余所有时刻都成立。在距离$d = 5$处，声音从$t = 4$开始，在$t = 6$结束。在$t = 5$时声音最大，其值为$u = \frac{1}{20} = 0.05$。
:::

::: figure fig:pwv-kirchhoff {fig=n9-pwv-kirchhoff width=0.8}
在距单位球球心为$5$的点$x$处作截面。球面$\partial B(x, 5)$落在球内的部分占总面积的份额为$\frac{1 - 0.98}{2} = 0.01$。因此$u(x, 5) = 5 \cdot 0.01 = 0.05$。
:::

## 用求积法计算基尔霍夫公式

对于一般数据，我们用乘积求积法计算球面平均值：高度$z_3$方向用高斯点，绕第三轴的角方向用等步长。

::: algorithm alg:pwv-kirchhoff (电脑上的基尔霍夫公式)
输入：$g$、$\nabla g$、$h$、一点$x$、时间$t > 0$和数$m$。输出：$u(x, t)$的近似值，其中$c = 1$。

1. 取$[-1, 1]$上高斯-勒让德求积公式的节点$a_1, \dots, a_m$和权重$w_1, \dots, w_m$，其中$\sum_i w_i = 2$。
2. 对于$1 \le i \le m$和$0 \le j < 2m$，设$z = \big( \sqrt{1 - a_i^2} \cos \frac{j\pi}{m}, \, \sqrt{1 - a_i^2} \sin \frac{j\pi}{m}, \, a_i \big)$和$y = x + tz$。
3. 返回$\frac{w_i}{4m} \big( g(y) + t \nabla g(y) \cdot z + t \, h(y) \big)$对一切$i$和$j$求和所得的总和。
:::

在该程序中，第三章的函数`laplace.Mean`完成了前两个步骤。

```go file=examples/N9/wave/wave.go region=kirchhoff
// Kirchhoff returns u(x, t) in R^3 for the data g and h, with the gradient
// of g, by a rule with m heights and 2m angles.
func Kirchhoff(g func(Point) float64, grad func(Point) Point,
    h func(Point) float64, x Point, t float64, m int) float64 {
    return laplace.Mean(func(y Point) float64 {
        d := grad(y)
        s := g(y) + t*h(y)
        for i := range y {
            s += d[i] * (y[i] - x[i])
        }
        return s
    }, x, t, m)
}
```

对于平面波$\cos(x \cdot e - t)$，取$e = \frac13 (1, 2, 2)$、$x = (0.3, -0.2, 0.5)$和$t = 2$，用$m = 12$计算时误差小于$10^{-9}$。对于@ex:pwv-sound发出的声音，被积函数有跳跃，求积公式收敛很慢。在$x = (0, 0, 5)$、$t = 5$处，取$m = 400$时公式给出$0.0489$，而不是$0.05$。

::: check chk:pwv-kirchhoff
1. 把$g = 0$和$h(x) = |x|^2$代入@eq:pwv-kirchhoff。检查方程和初值。
2. 在证明的第3步中，为什么在$t = 0$处$\partial_t^2 N_g = 0$？
3. 在@ex:pwv-sound中求$u(0, t)$，其中$t \ne 1$。函数$u$在哪里不连续？
:::

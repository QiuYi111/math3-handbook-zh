---
title: 一种变化的速度
---

河流在中间流速快，在河岸附近流速慢。设流速随位置变化：$b \colon \mathbb{R}^n \to \mathbb{R}^n$是类$C^1$的向量场，且
$$ u_t + b(x) \cdot \nabla u = 0 . $$ {#eq:pfo-transport}
流中的一粒粒子沿$x' = b(x)$的解运动。链式法则给出
$$ \frac{d}{dt} u(x(t), t) = u_t + b(x(t)) \cdot \nabla u = 0 , $$
所以再次，$u$在每条粒子路径上保持不变。

::: definition def:pfo-characteristic (特性曲线)
**特征曲线**是@eq:pfo-transport在$\mathbb{R}^n \times \mathbb{R}$中的曲线$t \mapsto (x(t), t)$，具有$x'(t) = b(x(t))$。沿此类曲线用常微分方程求解一阶方程的方法称为**特征线法**。
:::

::: lean def:pfo-characteristic
:::

设$\varphi_t$为$b$的流动，因此$\varphi_t(\xi)$是从$\xi$出发的粒子在时刻$t$所在的位置。

::: theorem thm:pfo-transport (流动中的传输) {lean="none: Mathlib has no transport along the flow of a time-dependent vector field with the Jacobian of the flow"}
设$b \colon \mathbb{R}^n \to \mathbb{R}^n$属于类$C^1$，且假设$x' = b(x)$的每一个最大解在所有$t \in \mathbb{R}$上均存在。设$g \in C^1(\mathbb{R}^n)$。则@eq:pfo-transport在$\mathbb{R}^n \times [0, \infty)$上恰好有一个类$C^1$的解$u$，满足$u(x, 0) = g(x)$，即
$$ u(x, t) = g\big( \varphi_{-t}(x) \big) . $$ {#eq:pfo-flow-solution}
:::

::: proof
唯一性。设$u$为一个解且$\xi \in \mathbb{R}^n$。曲线$s \mapsto (\varphi_s(\xi), s)$是特征曲线，所以$u(\varphi_s(\xi), s)$与$s \ge 0$无关，且
$$ u(\varphi_t(\xi), t) = g(\xi) \qquad (t \ge 0) . $$ {#eq:pfo-along}
由@thm:exu-flow可知，$\varphi_t$是$\mathbb{R}^n$与$\varphi_{-t}$之间的双射。将$\xi = \varphi_{-t}(x)$代入得@eq:pfo-flow-solution。

存在性。由@cor:dep-ck与$k = 1$，映射$(t, \xi) \mapsto \varphi_t(\xi)$在$\mathbb{R} \times \mathbb{R}^n$上属于类$C^1$。因此，函数$u$在@eq:pfo-flow-solution上属于类$C^1$，且$u(x, 0) = g(x)$。它满足@eq:pfo-along，因为$\varphi_{-t}(\varphi_t(\xi)) = \xi$。对$t$中的@eq:pfo-along求导：
$$ u_t(\varphi_t(\xi), t) + b(\varphi_t(\xi)) \cdot \nabla u(\varphi_t(\xi), t) = 0 . $$
每一个$(x, t)$都具有形式$(\varphi_t(\xi), t)$，所以@eq:pfo-transport在每一点上成立。
:::

关于流动的假设成立当且仅当$\lVert b(x) \rVert \le A + B \lVert x \rVert$，其中常数为$A$和$B$（@prop:exu-linear-growth），特别地，当$b$有界时成立。如果速度也依赖于时间，则相同的证明可将$x' = b(x, t)$的解映射代替$\varphi_t$（@cor:dep-ck涵盖此情形）。

比较两种方法的侧重点。普通方程$x' = b(x)$可能是非线性的，难以求解，而@eq:pfo-transport在$u$上是线性的。一种方法同时求解所有初始值$g$的传输方程。

::: example ex:pfo-shear (剪切旋转)
设$n = 2$和$b(x) = \omega(|x|) (-x_2, x_1)$满足$\omega(r) = \frac{2}{1 + r^2}$。一个粒子停留在其圆周$|x| = r$上，因为$x \cdot b(x) = 0$，且它以角速度$\omega(r)$旋转。因此$\varphi_t$是半径为$r$的圆绕角度$\omega(r) t$的旋转。该场属于$C^1$类和$\lVert b(x) \rVert \le 2 \lVert x \rVert$类，且@thm:pfo-transport成立。在极坐标下，以$g = g(r, \theta)$为条件，解为$u = g(r, \theta - \omega(r) t)$。靠近中心的粒子比外部的粒子转得更快。@fig:pfo-flow展示了如何一条直线排列的粒子变成螺旋状。
:::

::: figure fig:pfo-flow {fig=n9-pfo-flow width=0.95}
@ex:pfo-shear 在 $0$、$1$ 和 $3$ 时刻的流动情况。从 $(0, 0)$ 到 $(3, 0)$ 段上的一行粒子变为螺旋状。每个粒子保持在自己的圆周上，内部的粒子转动得更快。
:::

一个静态方程$b(x) \cdot \nabla u = 0$中没有时间项，但方法相同：$u$沿$x' = b(x)$的解是常数。在$\mathbb{R}^n$中的这些曲线则也称为特征曲线。

::: example ex:pfo-rotation (旋转)
考虑平面中的 $xu_y - yu_x = 0$。速度为 $(-y, x)$，轨迹为 $(r \cos s, r \sin s)$。因此，$u$ 在关于原点的每条圆周上为常数，且平面中的每一个 $C^1$ 解均可表示为 $u(x, y) = f(\sqrt{x^2 + y^2})$，其中包含 $f(r) = u(r, 0)$。在射线 $x = r \ge 0$、$y = 0$ 上的值 $f(r)$ 可以预设，因为每条圆周与该射线相交一次。对于 $C^1$ 解，$f$ 必须属于 $C^1$ 类，且满足 $f'(0) = 0$，因为 $u$ 在原点可微，且 $u(-r, 0) = u(r, 0)$。整个 $x$ 轴上的值未必可以预设：每条圆周与轴相交于两点，因而 $u(-r, 0) = u(r, 0)$ 被强制确定。
:::

::: pitfall pit:pfo-global (来自无穷远的流动)
设$u_t + x^2 u_x = 0$在直线上，且$u(x, 0) = 0$。场$x^2$是光滑的，但其解在有限时间内发散，如同@ex:exu-flow-quadratic所示。函数
$$ u(x, t) = \begin{cases} \big( t + \tfrac1x \big)^2 & \text{if } x < 0 \text{ and } t + \tfrac1x > 0 , \\ 0 & \text{otherwise} \end{cases} $$
兰兰是类$C^1$在$\mathbb{R} \times [0, \infty)$上的第二个解。确实，$t + \frac1x$沿着特征曲线保持不变，且特征曲线满足$x < 0$。而$s \mapsto \max(s, 0)^2$属于类$C^1$，并在每个点$(0, t)$附近满足$u = 0$。具有$x < -\frac1t$的点所确定的曲线从未来自$t = 0$：向后追踪，它们会在$-\infty$之前到达。初始值对它们没有任何说明。
:::

@alg:pfo-characteristics将@eq:pfo-flow-solution转化为一个计算过程。它沿着粒子从$(x, t)$回溯到时间$0$，采用N4阶的经典龙格-库塔方法（@prop:dep-rk4-order），并在$g$处读取数值。

::: algorithm alg:pfo-characteristics (某一点的解)
1. 该域$b$，初始值$g$，一点$x$，一时间$t > 0$以及步数$N$
2. 设定$s = -t/N$和$y = x$
3. 重复 $N$ 次：计算 $k_1 = b(y)$、$k_2 = b(y + \frac s2 k_1)$、$k_3 = b(y + \frac s2 k_2)$ 和 $k_4 = b(y + sk_3)$，并设置 $y = y + \frac s6 (k_1 + 2k_2 + 2k_3 + k_4)$
4. 返回 $g(y)$
:::

```go file=examples/N9/transport/transport.go region=characteristics
y := append([]float64(nil), x...)
s := -t / float64(steps)
for k := 0; k < steps; k++ {
    k1 := b(y)
    k2 := b(along(y, s/2, k1))
    k3 := b(along(y, s/2, k2))
    k4 := b(along(y, s, k3))
    for i := range y {
        y[i] += s / 6 * (k1[i] + 2*k2[i] + 2*k3[i] + k4[i])
    }
}
return g(y)
```

对于$u_t + xu_x = 0$，精确解是$g(xe^{-t})$。取$g(x) = e^{-x^2}$，在点$(2, 1)$处用$N = 10$步，程序给出的误差小于$10^{-6}$；而用$20$步时，误差约小$16$倍。不需要网格，求一个点的值只需一条曲线。

::: check chk:pfo-flow
1. 在$u(x, y, 0) = g(x, y)$条件下，解$u_t + u_x + 2yu_y = 0$求$u(x, y, t)$。
2. 求平面内方程$2u_x + 3u_y = 0$的所有$C^1$解。
3. 在@ex:pfo-shear中，粒子在$t = \pi$时位于$(1, 0)$。从$t = 0$起，它转过了多大的角？对$g(x) = x_1$计算$u(1, 0, \pi)$。
:::

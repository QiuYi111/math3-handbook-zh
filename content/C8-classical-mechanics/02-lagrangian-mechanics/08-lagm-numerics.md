---
title: 计算拉格朗日系统
---

单摆的运动有公式可循。对于双摆，我们进行计算，而能量则告诉我们计算得有多准。本节的所有程序都在 Go 包 `examples/C8/lagrange` 中。

## 双摆

要使用龙格-库塔方法，我们需要@prop:lagm-second-order-field的向量场。因此，我们用矩阵@eq:lagm-double-matrix的逆来求解@eq:lagm-double-equations，从而得到加速度。

::: algorithm alg:lagm-double-pendulum (双摆)
1. 输入：起点 $y_0 = (\theta_1, \theta_2, v_1, v_2)$、步长 $h > 0$ 和步数 $N$
2. 用步骤3到6定义向量场$Z(\theta_1, \theta_2, v_1, v_2)$：
3. $\quad$设$s = \sin(\theta_1 - \theta_2)$和$c = \cos(\theta_1 - \theta_2)$
4. $\quad$设$r_1 = -sv_2^2 - 2\sin\theta_1$和$r_2 = sv_1^2 - \sin\theta_2$
5. $\quad$设$D = 2 - c^2$，$a_1 = (r_1 - cr_2)/D$和$a_2 = (2r_2 - cr_1)/D$
6. $\quad$返回 $(v_1, v_2, a_1, a_2)$
7. 对$k = 0, \dots, N - 1$：由$y_k$，用@alg:foe-rk4走一步，算出$y_{k+1}$，其中$y' = Z(y)$
8. 返回 $y_0, \dots, y_N$ 和最大的 $\lvert E(y_k) - E(y_0)\rvert$
:::

这里$E = v_1^2 + \frac12v_2^2 + v_1v_2\cos(\theta_1 - \theta_2) - 2\cos\theta_1 - \cos\theta_2$是@ex:lagm-natural-energy的能量。步骤3到6就是这段代码，其中`y`先存两个角度，再存两个速度。

```go file=examples/C8/lagrange/lagrange.go region=double
s, c := math.Sincos(y[0] - y[1])
r1 := -s*y[3]*y[3] - 2*math.Sin(y[0])
r2 := s*y[2]*y[2] - math.Sin(y[1])
d := 2 - c*c
return State{y[2], y[3], (r1 - c*r2) / d, (2*r2 - c*r1) / d}
```

::: example ex:lagm-energy-error (用能量检验每一步)
从静止状态出发，初始角度为$\theta_1 = 2.5$、$\theta_2 = 2$，如@fig:lagm-opening所示。在$0 \le t \le 10$内，能量的最大误差是

| 步骤 $h$ | $0.02$ | $0.01$ | $0.005$ |
| --- | --- | --- | --- |
| 最大的 $\lvert E(t) - E(0)\rvert$ | $1.66 \times 10^{-5}$ | $1.11 \times 10^{-6}$ | $7.22 \times 10^{-8}$ |

将步长减半，会使误差除以$14.9$并除以$15.4$，接近$2^4 = 16$。这正是该方法阶数$4$所预测的结果（@prop:dep-rk4-order）。若场中符号错误，误差将不会减小。@fig:lagm-energy-error展示了误差随时间的变化。
:::

::: figure fig:lagm-energy-error {fig=c8-lagm-energy-error width=0.95}
在时间$t$以内，双摆的最大能量误差随时间的曲线：使用龙格-库塔方法的三种步长，纵轴按十的幂次标度。步长每减半一次，整条曲线就整体下移，下移倍数接近$16$。
:::

## 残差

能量只是一个数值，一条错误的曲线也可能让它保持不变。第二种检验把算出的曲线代回拉格朗日方程。它只需要函数$L$，不需要手工推导方程，因此也能发现方程中的错误。

::: algorithm alg:lagm-residual (拉格朗日方程的残差)
1. 输入：一个函数 $L(q, v)$，一条曲线在若干时间点上的取值 $q_0, \dots, q_N$（步长为 $h$），以及一个很小的数 $\varepsilon > 0$
2. 对于$k = 0, \dots, N - 1$：
3. $\quad$设$\bar{q}_k = \frac12(q_k + q_{k+1})$和$v_k = (q_{k+1} - q_k)/h$
4. $\quad$在$(\bar{q}_k, v_k)$处用中心差分计算$P_k \approx \partial L/\partial v$和$G_k \approx \partial L/\partial q$，步长为$\varepsilon$
5. $\quad$若$k \ge 1$，则设$r_k = (P_k - P_{k-1})/h - \frac12(G_k + G_{k-1})$
6. 返回所有$r_k$中绝对值最大的一项 $\lvert r_k^i\rvert$
:::

```go file=examples/C8/lagrange/lagrange.go region=residual
m, v := make([]float64, n), make([]float64, n)
for i := range m {
    m[i] = (q[k][i] + q[k+1][i]) / 2
    v[i] = (q[k+1][i] - q[k][i]) / h
}
now := append(partials(l, m, v, m, eps), partials(l, m, v, v, eps)...)
for i := 0; k > 0 && i < n; i++ {
    r := (now[n+i]-before[n+i])/h - (now[i]+before[i])/2
    worst = math.Max(worst, math.Abs(r))
}
before = now
```

所有差分和平均值都取中心。因此对光滑曲线而言，$r_k$与@eq:lagm-lagrange在$t_k$处左端减右端的差相差 $O(h^2)$，再加上用$\varepsilon$做差分的误差。对于振幅为$\pi/2$、取$h = 10^{-3}$和$\varepsilon = 10^{-4}$的精确单摆运动，残差为$1.3 \times 10^{-7}$。曲线$\frac{\pi}{2}\cos t$并不对应真实的运动，其残差为$0.57$。对于数值计算得到的双摆，残差在$h = 0.01$处为$0.0079$，在$h = 0.005$处为$0.0020$，小了四倍。

## 两条逐渐分开的运动

::: example ex:lagm-chaos (相差 $10^{-8}$ 的两个初始条件)
让第二个双摆从静止开始，初始角度为$\theta_1 = 2.5 + 10^{-8}$、$\theta_2 = 2$。@fig:lagm-chaos展示了两个运动。在很长一段时间里，无法把两者区分开，但它们之间的距离每单位时间大致按一个固定倍数增长。到$t = 20.5$时，距离超过$10^{-2}$，是初始值的一百万倍。不久之后，两个摆就完全不一样了。步骤$0.01$、$0.005$和$0.001$给出的时间相同，都是$0.01$。
:::

::: figure fig:lagm-chaos {fig=c8-lagm-chaos width=1.0}
两个双摆的初始条件在$\theta_1$上相差$10^{-8}$。（a）两者的角度$\theta_2$随时间的变化。（b）两组角度之间的距离，纵轴按十的幂次标度。虚线为$10^{-2}$。
:::

这正是@def:dep-sensitive所描述的行为：每个起点附近都有一些起点，它们的运动与它的距离会达到某个固定值。这张图只是一个实验，不是证明。它也限制了我们能计算的范围：初始条件在$10^{-16}$附近的舍入误差也会以同样的方式增长，所以过一段时间后，算出的运动就不再是你输入的那个起点的运动。从$\theta_1 = \theta_2 = 1$静止出发的两个运动则一直保持在一起：到$t = 40$时，它们的距离仍低于$10^{-2}$。因此，同一系统中既有规则运动，也有不规则运动，二者并存。本卷最后几章会再讨论这个问题。

::: pitfall pit:lagm-energy-check (能量误差小，不代表误差小)
在@ex:lagm-chaos的运行中，能量误差始终很小，两个运动分开之后也是如此。两者都保持能量，但至多只有一个是你要的那个运动。能量检验的是数值方法的一步，而不是运动在能量面上的位置。
:::

::: check chk:lagm-numerics
1. 检查@alg:lagm-double-pendulum的第5步：证明$(a_1, a_2)$满足@eq:lagm-double-equations。
2. 对于$L = \frac12v^2$，@alg:lagm-residual从三个点$q_0, q_1, q_2$计算什么？
3. 在@ex:lagm-chaos中，距离从$10^{-8}$增长到$10^{-2}$，耗时为$20.5$。以这样的速度，误差从$10^{-16}$增长到$10^{-2}$需要多久？
:::

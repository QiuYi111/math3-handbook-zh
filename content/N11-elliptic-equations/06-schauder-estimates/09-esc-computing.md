---
title: 测量与行走
---

## 积分中的指数

@thm:esc-campanato也是一种测量方法。$J(g, B_r) / |B_r|$的根，是$g$到其均值的均方距离的根。若它按$r^\gamma$的规律变化，则把$r$减半会使其除以$2^\gamma$，取对数就得到$\gamma$。

::: algorithm alg:esc-oscillation (在一点处函数的指数)
输入：圆盘上关于$0$的函数$g$，以及整数$k$。输出：尺度$r = 2^{-k}$所显示的指数。用极坐标中的中点法则，计算半径$r$和$r/2$上的振幅。返回两者之商的以$2$为底的对数。
:::

```go file=examples/N11/schauder/schauder.go region=oscillation
// Oscillation returns the root of J(g, B_r)/|B_r| for the disc B_r around 0:
// the root of the mean square distance of g to its mean. It uses the midpoint
// rule with m rings and 4m angles.
func Oscillation(g func(x, y float64) float64, r float64, m int) float64 {
    var area, sum, square float64
    for i := 0; i < m; i++ {
        s := (float64(i) + 0.5) * r / float64(m)
        for k := 0; k < 4*m; k++ {
            t := (float64(k) + 0.5) * math.Pi / float64(2*m)
            v := g(s*math.Cos(t), s*math.Sin(t))
            area += s
            sum += s * v
            square += s * v * v
        }
    }
    mean := sum / area
    return math.Sqrt(math.Max(square/area-mean*mean, 0))
}

// Exponent returns the slope of log Oscillation against log r between the
// radii 2^-k and 2^-(k+1): the Hölder exponent that this scale shows.
func Exponent(g func(x, y float64) float64, k int) float64 {
    r := math.Pow(2, -float64(k))
    return math.Log2(Oscillation(g, r, 60) / Oscillation(g, r/2, 60))
}
```

::: example ex:esc-exponents (两族函数，两种结果)
对于函数@eq:esc-gamma-family，程序通过差商计算$\partial_{12} u$，再求其指数。对于$\gamma = 0.1, 0.2, \dots, 0.9$，它返回$\gamma$，误差低于$0.0001$。二阶导数与右边一样平滑，且不更差（@fig:esc-exponent）。

对于$u = xy \sqrt{-\log r}$，数值不同。表中给出$B_r$上在$r = 2^{-k}$时的振幅，以及相应的指数。

| $k$ | $\Delta u$的振幅 | 指数 | $\partial_{12} u$的振幅 | 指数 |
| --- | --- | --- | --- | --- |
| $3$ | $0.4696$ | $0.1952$ | $0.1735$ | $0.1906$ |
| $6$ | $0.3382$ | $0.1068$ | $0.1258$ | $0.1052$ |
| $12$ | $0.2419$ | $0.0564$ | $0.0904$ | $0.0559$ |
| $24$ | $0.1721$ | $0.0291$ | $0.0644$ | $0.0289$ |
| $48$ | $0.1221$ | $0.0148$ | $0.0458$ | $0.0147$ |

两个指数都趋于$0$，约为$0.7/k$。所以$\Delta u$不属于任何赫尔德空间，@thm:esc-interior对此不适用。最后一列还传递了另一条信息：$\partial_{12} u$的振幅趋于$0$，尽管$\partial_{12} u$本身无界：它在$B_r$上的均值不断增大，而积分$J$看不见这个均值。
:::

::: figure fig:esc-exponent {fig=n11-esc-exponent width=0.9}
程序为$\partial_{12} u$测得的指数。(a) 函数族@eq:esc-gamma-family对$\gamma$，尺度为$r = 2^{-6}$。(b)$u = xy \sqrt{-\log r}$在不同尺度$r = 2^{-k}$上。
:::

一个尺度说明不了问题。在尺度$2^{-3}$上，第二个函数看起来像指数为$0.19$的函数。测得的指数只有在许多尺度上保持不变时才有意义。

## 在网格上的行走

连续性方法可以直接在计算机上运行。我们取区间$(0, 1)$，边界值为零，$L_0 u = -u''$，和
$$ L_1 u = -\big( 1 + 2 \, |x - \tfrac12|^{1/2} \big) u'' + 3x \, u' + 5u , \qquad f = \sqrt x . $$ {#eq:esc-walk}
$u''$的系数以指数$\frac12$赫尔德连续，但在$\frac12$处不可导。在含$n$个内点的网格上，中心差分把$L_0$和$L_1$变成矩阵。$L_0$的逆是已知的：它由格林函数的值构成。

::: algorithm alg:esc-continuation (连续性方法)
输入：$L_0$、$L_1$和$L_0^{-1}$。输出：$L_1^{-1}$。从$t = 0$开始。当$t < 1$时，令$E = (L_0 - L_1) L_t^{-1}$，并选择满足$d \, \lVert E \rVert \le \frac12$的尽可能大的$d \le 1 - t$。通过@eq:esc-walk-series计算$L_{t+d}^{-1}$，并取$t + d$作为新的$t$。
:::

一步后的逆矩阵是原来逆矩阵的一个级数：
$$ L_{t+d}^{-1} = L_t^{-1} \sum_{i \ge 0} (dE)^i . $$ {#eq:esc-walk-series}
该程序累加到$i = 50$，因此相对误差最多为$2^{-50}$。

```go file=examples/N11/schauder/schauder.go region=continuation
// Continue returns the inverse of l1 and the number of steps, from the inverse
// inv of l0. A step of the length d goes from t to t + d, with d so small that
// the operator d (l0 - l1) L_t^-1 has the norm 1/2 at most. It stops with the
// inverse at t < 1 if the steps are used up.
func Continue(l0, l1, inv Matrix, steps int) (Matrix, float64, int) {
    n := len(l0)
    zero := New(n, func(i, j int) float64 { return 0 })
    diff := New(n, func(i, j int) float64 { return l0[i][j] - l1[i][j] })
    t, k := 0.0, 0
    for ; t < 1 && k < steps; k++ {
        e := AddMul(zero, 1, diff, inv)
        d := math.Min(1-t, 1/(2*e.Norm()))
        next := inv
        for i := 0; i < 50; i++ { // the Neumann series up to the power 50
            next = AddMul(inv, d, next, e)
        }
        inv, t = next, t+d
    }
    return inv, t, k
}
```

::: example ex:esc-walk-arrives (四步)
对于@eq:esc-walk，行走经过$4$步后到达，$n = 15$、$31$和$47$点相同。解与高斯消元的结果相差小于$10^{-15}$，且$u(\frac12)$为$0.041$、$0.040$和$0.040$。对于@ex:esc-walk-stops这一族，行走在$1$步后位于$t = 0.2000$，$5$步后位于$0.4544$，$10$步后位于$0.4899$，$20$步后位于$0.4931$。它从不越过$\frac{\pi^2}{20} \approx 0.4935$。当$n = 31$时，逆矩阵的范数从$1$步后的$0.2$增长到$20$步后的$3000$。
:::

$E$ 中因子的顺序很重要。@thm:esc-continuity 的证明使用了作用于 $X$ 的算子 $L_t^{-1} (L_0 - L_1)$。如果程序用 $u$ 的最大范数来度量它，那么对于 $n = 15$、$31$ 和 $63$，分别需要 $13$、$19$ 和 $28$ 步。步数随网格加密而增长，因为 $L_0 - L_1$ 包含 $u''$，而 $|u|$ 的最大值不能控制 $u''$。这是 $X$ 上的错误范数。算子 $(L_0 - L_1) L_t^{-1}$ 作用于 $Y$：它把右端项变成解的二阶导数。在 $1$ 维时，它在最大范数下有界，因为方程本身给出了 $u''$。在 $2$ 维时，由 @prop:esc-counterexample，这一点不成立。不依赖于网格的界在该处需要 Hölder 范数，这正是 Schauder 估计的内容。

::: check chk:esc-computing
1. `Exponent` 对线性函数返回什么，对 $g = |x|^{1/2} + 5$ 又返回什么？
2. 程序在 $g$ 跳跃的点返回指数 $0$。为什么？
3. 由 $L_{t+d} = (I - dE) L_t$ 推出 @eq:esc-walk-series。
4. 设 $\lVert (L_0 - L_1) L_t^{-1} \rVert \le M$ 对所有 $t$ 成立。行走最多需要多少步？
:::

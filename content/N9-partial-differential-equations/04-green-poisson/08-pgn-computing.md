---
title: 核的计算
---

## 球面上的泊松积分

在$\mathbb{R}^3$中，我们使用高度$t$和绕轴的角$\phi$，与第三章中求平均值的做法相同。这些高度取作高斯-勒让德公式的节点；该公式对次数不超过$2m - 1$的多项式精确成立。这些角度等间隔分布。对于像开头示例那样在高度$0$处发生跳跃的数据，我们在$[0, 1]$和$[-1, 0]$上各使用一次这样的公式。

::: algorithm alg:pgn-poisson-sphere ($\mathbb{R}^3$中单位球内的泊松积分)
输入：单位球面上的函数$g$、满足$|x| < 1$的点$x$，以及数$m$。输出：该解在点$x$处的近似值。

1. 求$[0, 1]$上高斯-勒让德公式的$m$个节点$h_i$和权重$w_i$。权重之和为$1$。
2. 对每个节点、两个高度$t = \pm h_i$以及满足$0 \le j < 2m$的角$\phi_j = \frac{\pi (j + 1/2)}{m}$，设点$y$为$(\sqrt{1 - t^2} \cos\phi_j, \sqrt{1 - t^2} \sin\phi_j, t)$。把$w_i \, g(y) \, \frac{1 - |x|^2}{|x - y|^3}$加入总和。
3. 用$4m$除这个和。
:::

```go file=examples/N9/green/green.go region=poisson

// Poisson returns Poisson's integral of g over the unit sphere at the point
// x with |x| < 1. It uses m heights in each half of the sphere and 2m angles.
func Poisson(g func(Point) float64, x Point, m int) float64 {
    heights, weights := gauss(m)
    top := 1 - dist2(x, Point{})
    sum := 0.0
    for i, h := range heights {
        for _, t := range []float64{h, -h} {
            s := math.Sqrt(1 - t*t)
            for j := range 2 * m {
                a := math.Pi * (float64(j) + 0.5) / float64(m)
                y := Point{s * math.Cos(a), s * math.Sin(a), t}
                d := dist2(x, y)
                sum += weights[i] * g(y) * top / (d * math.Sqrt(d))
            }
        }
    }
    return sum / float64(4*m)
}

```

@eq:pgn-hemisphere是一个测试。在高度$\frac12$处精确值为$0.8291796$。在高度$0.95$处为$0.9891$。程序得到：

| $m$ | 高度$0.5$ | 误差 | 高度$0.95$ | 误差 |
| --- | --- | --- | --- | --- |
| $4$ | $0.8275043$ | $1.7 \cdot 10^{-3}$ | $0.2185$ | $7.7 \cdot 10^{-1}$ |
| $8$ | $0.8291785$ | $1.1 \cdot 10^{-6}$ | $0.4216$ | $5.7 \cdot 10^{-1}$ |
| $16$ | $0.8291796$ | $3.2 \cdot 10^{-13}$ | $0.7194$ | $2.7 \cdot 10^{-1}$ |
| $32$ | $0.8291796$ | $< 10^{-14}$ | $0.9463$ | $4.3 \cdot 10^{-2}$ |

::: pitfall pit:pgn-near-boundary (接近球体)
当$x$靠近球面时，核是一个宽度约为$1 - |x|$的窄峰。若求积点的间距大于这个宽度，就看不到这个峰。用$g = 1$做测试能暴露这个错误，因为结果必须是$1$。对于靠近球面的点，用球面上最近的点$x_0$来计算$u(x) = g(x_0) + \int K(x, y) (g(y) - g(x_0)) \, dS(y)$。这时峰值要乘以一个小数，正如@thm:pgn-poisson-ball的证明第4步所示。
:::

## 区域外的电荷

对于其他区域，我们没有核函数，但可以模仿镜像法。我们在区域外放置许多电荷，并选择它们的大小，使电势在边界上与给定数据相符。这就是基本解法 [@fairweather1998]。

::: algorithm alg:pgn-charges (区域外的电荷)
输入：有界区域$U \subset \mathbb{R}^3$、在$\partial U$上的函数$g$和数$k < p$。输出：$U$上的一个调和函数，它在$\partial U$上接近$g$。

1. 在$\bar U$周围的曲面上选取$k$个点$s_1, \dots, s_k$，在$\partial U$上选取$p$个点$x_1, \dots, x_p$。
2. 求电荷$q_1, \dots, q_k$，使误差的平方和$\sum_{j} q_j \Phi(x_i - s_j) - g(x_i)$在$i = 1, \dots, p$上取最小值。
3. 返回$v(x) = \sum_j q_j \Phi(x - s_j)$。在$\partial U$的许多其他点处计算最大误差$|v - g|$。
:::

```go file=examples/N9/green/green.go region=charges

// Fit returns the charges q at the points sources for which the sum of the
// squares of the errors sum_j q[j] Phi(x, sources[j]) - g(x) over the
// points x is smallest.
func Fit(g func(Point) float64, points, sources []Point) []float64 {
    a := make([][]float64, len(points)) // the last column is g
    for i, x := range points {
        a[i] = make([]float64, len(sources)+1)
        for j, y := range sources {
            a[i][j] = Phi(x, y)
        }
        a[i][len(sources)] = g(x)
    }
    return leastSquares(a)
}

// Potential returns the potential at x of the charges q at sources.
func Potential(q []float64, sources []Point, x Point) float64 {
    sum := 0.0
    for j, y := range sources {
        sum += q[j] * Phi(x, y)
    }
    return sum
}

// MaxError returns the largest |u - g| over the points, where u is the
// potential of the charges.
func MaxError(g func(Point) float64, q []float64, sources, points []Point) float64 {
    worst := 0.0
    for _, x := range points {
        worst = math.Max(worst, math.Abs(Potential(q, sources, x)-g(x)))
    }
    return worst
}

```

函数`leastSquares`通过反射来求解该问题。矩阵的列近似线性相关，正规方程会损失一半的有效数字。

结果如何？函数$v$在$U$上恰好是调和的，而且一直光滑到边界。所有误差都在边界上。如果$u$是解，那么由@cor:plp-uniqueness
$$ \max_{\bar U} |v - u| = \max_{\partial U} |v - g| . $$ {#eq:pgn-error-bound}
所以第3步限制了整个区域上的误差，我们不必知道$u$。在$U$内部使用网格的方法，就没有这样简单的界。严格地说，程序只在一组有限的点上计算最大值，所以它只能近似地得到这个界。

::: example ex:pgn-ellipsoid-green (椭球的格林函数)
设$U$是以$0$为中心、半轴分别为$1$、$0.8$和$0.6$的椭球。由@thm:pgn-regular知，因为它是凸体，所以存在格林函数。对于$a = (0.3, 0, 0)$，我们需要一个在边界上取值为$\Phi(y - a)$的函数$h_a$。我们在半轴为此$1.7$倍的椭球上放置$k$个电荷，其中有$4k$个点位于$\partial U$上。于是$G(a, b) = \Phi(b - a) - h_a(b)$。我们对$b = (-0.2, 0.3, 0.1)$也做同样的处理。

| $k$ | $G(a, b)$ | $G(b, a)$ | $a$在$\partial U$上的误差 | $b$的误差 |
| --- | --- | --- | --- | --- |
| $50$ | $0.03992743$ | $0.03992109$ | $4.5 \cdot 10^{-3}$ | $3.2 \cdot 10^{-3}$ |
| $100$ | $0.03992668$ | $0.03992678$ | $9.7 \cdot 10^{-4}$ | $2.2 \cdot 10^{-3}$ |
| $200$ | $0.03992628$ | $0.03992628$ | $1.4 \cdot 10^{-4}$ | $6.2 \cdot 10^{-4}$ |

两个值来自两个不同的方程组。正如@prop:pgn-symmetry所预测的对称性，它们一致的有效数字越来越多。没有边界时的势是$\Phi(b - a) = 0.1345$。冷表面把它去掉了$70$%。内部的误差比边界上的小得多，因为边界上的误差有正有负，且平均值很小。
:::

电荷应放在哪里？对于球和一个极点$a$，答案是像点，一个电荷就够了。如果带电荷的曲面把该像点包围在内，那么无论数值$q_j$多小，也不会有电荷能接近数据$\Phi(y - a)$。电荷的势一直到该曲面都是调和的，而$h_a$不是。如果数据能延拓为整个空间上的调和函数，那么曲面越大越好（@exr:pgn-ellipsoid-square）。

::: check chk:pgn-computing
1. 规则$g = 1$在某个点$x$处给出$0.23$。你能得出什么结论？
2. 在@alg:pgn-charges中，为何$\bar U$内不能有电荷？
3. 在$\partial U$处的最大误差是$2 \cdot 10^{-6}$。关于中心处的误差，你知道些什么？
:::

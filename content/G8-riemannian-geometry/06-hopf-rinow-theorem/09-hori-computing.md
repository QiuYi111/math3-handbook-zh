---
title: 计算最短测地线
---

@thm:hori-closed-geodesic的证明没有说明怎样找出这条闭路。程序包`examples/G8/completeness`会一步步把闭路变短。

## 把闭路变短

设$M$是$\mathbb{R}^n$中一个区域对某个等距群的商，例如环面或圆柱面$C_\lambda$，设$T$是该群的一个元素。程序只保留区域中的点$x_0, \dots, x_{n-1}$，且满足$x_n = T(x_0)$。相邻点之间的最短测地线连成$M$中的一条闭路。

::: algorithm alg:hori-shorten (把闭路变短)
输入：一个度量$g$，一个等距映射$T$，一些点$x_0, \dots, x_{n-1}$，满足$n \ge 2$，且相邻点很近，以及一个数$\varepsilon > 0$。

1. 依次对$i = 0, 1, \dots, n - 1$中的每个下标，把$x_i$替换为从$x_{i-1}$到$x_{i+1}$的最短测地线的中点。这里$x_{-1} = T^{-1}(x_{n-1})$，$x_n = T(x_0)$。这是一次扫掠。
2. 十次扫掠后计算长度$\sum_i d(x_i, x_{i+1})$。
3. 当十次扫掠使环的长度减少不足$\varepsilon$时停止。
:::

::: proposition prop:hori-shorten (一次扫掠做什么)
设$M$紧致且连通，从@lem:hori-near-loops中取$\delta$，并设环的所有相邻点之间的距离都小于$\frac{\delta}{2}$。

1. 每一步都不会使环变长，也不会使相邻点之间的最大距离变大。环仍留在它所在的类中。
2. 如果一个环是扫掠序列某个子列的极限，那么它是闭测地线或常值环。
:::

::: proof
设$x$的相邻点为$p$和$q$，设$m$为中点。则$d(p, m) + d(m, q) = d(p, q) \le d(p, x) + d(x, q)$，且$d(p, m) = d(m, q) = \frac{1}{2} d(p, q)$至多是$d(p, x)$与$d(x, q)$中较大的一个。从$p$到$x$的那段和从$p$到$m$的那段，到$p$的距离都小于$\frac{\delta}{2}$，而另外两段与$q$的距离保持不变。所以旧环与新环之间的距离小于$\delta$，它们属于同一个类。

对于2，设$z$为极限环。一次扫掠$S$连续依赖于各点。环的长度递减到极限$\ell$，所以$L(z) = \ell$且$L(S(z)) = \ell$。因此，对$z$的扫掠每一步都不改变长度。于是每一步都有$d(p, x) + d(x, q) = d(p, q)$。这样，$x$处的两段就构成从$p$到$q$的最短测地线。因此环在$x$处没有拐角，该步只是让$x$沿环移动。这对每个点依次成立，所以$z$没有拐角。如果某些相邻点相等且$\ell > 0$，使用$S(S(z))$：它是同一条曲线，且它的所有相邻点都互不相同。
:::

```go file=examples/G8/completeness/completeness.go region=shorten
// Sweep moves each point of the loop in turn to the middle of the geodesic between its two neighbours.
func Sweep(g Metric, T Deck, loop [][]float64, steps int) {
    for i := range loop {
        p, q := neighbours(T, loop, i)
        loop[i], _ = geodesics.Flow(g, p, between(g, p, q, steps, 1e-7), 0.5, steps)
    }
}

// Shorten sweeps in rounds of ten until one round makes the loop shorter by less than tol. It returns the length and
// the number of sweeps, at most most.
func Shorten(g Metric, T Deck, loop [][]float64, steps, most int, tol float64) (float64, int) {
    last, k := Length(g, T, loop, steps), 0
    for k < most {
        for range 10 {
            Sweep(g, T, loop, steps)
        }
        k += 10
        next := Length(g, T, loop, steps)
        if last-next < tol {
            return next, k
        }
        last = next
    }
    return last, k
}
```

函数`between`按类似@alg:rgeo-shooting的步骤，求出满足$\exp_p(v) = q$的向量$v$。`neighbours`返回`loop[i]`前后的点，`Length`把各段长度加起来。

## 哪条环最短？

极限不一定是最短的环，而且可能依赖于起点。所以程序尝试多个起点。

::: algorithm alg:hori-classes (环面上的最短环)
输入：在$\mathbb{R}^2/\mathbb{Z}^2$上的一个度量$g$，一个类$(a, b) \ne (0, 0)$，以及数$m$和$n$。

1. 取从$x$到$x + (a, b)$的$m$条平行线段，每条上有$n$个点。
2. 对每个环做十次扫掠，保留最短的结果。
3. 对这个环应用@alg:hori-shorten。
:::

```go file=examples/G8/completeness/completeness.go region=classes
// Shortest looks for a shortest loop of the class (a, b) on the torus R^2/Z^2 with the metric g.
func Shortest(g Metric, a, b float64, m, n int) ([][]float64, float64) {
    T := Shift(a, b)
    var best [][]float64
    length := math.Inf(1)
    for i := range m {
        s := float64(i) / float64(m) / (a*a + b*b)
        loop := Line(T, []float64{-b * s, a * s}, n)
        if l, _ := Shorten(g, T, loop, 3, 10, 1e-4); l < length {
            best, length = loop, l
        }
    }
    length, _ = Shorten(g, T, best, 4, 100, 1e-6)
    return best, length
}
```

测试把结果与已知长度作比较。

- *平环面，类$(1, 2)$。* 线段上的八个点随机移动，每个坐标最多移动$0.2$。经过40次扫掠后，长度为$2.236067977$，接近$\sqrt5$。
- *柱面$C_2$。* 直线$x = y$上的四个点构成一个长度为$0.97890$的环。经过320次扫掠后，长度为$0.693147$，即$\log 2$（@ex:hori-cylinder-geodesic）。
- *@ex:hori-horn的角。* 十二个点从圆$r = 0$上出发。经过5次扫掠后，第一个点在$r = 0.585$，经过15次扫掠后在$r = 1.066$。长度分别为$3.416$和$2.143$。环滑走了。

::: example ex:hori-bump (带凸起的环面)
设$\mathbb{R}^2/\mathbb{Z}^2$上的度量为$g = dx^2 + dy^2 + dh^2$，它是$h = \frac{1}{2} \sin^2(\pi x) \sin^2(\pi y)$的图像。因为$g \ge dx^2 + dy^2$，所以类$(a, b)$中的每个环的长度至少为$\sqrt{a^2 + b^2}$。直线$y = 0$和$x = 0$的长度为$1$，因为那里$h = 0$。所以这是类$(1, 0)$和$(0, 1)$的最短长度，程序找到了这些直线。

对于类$(1, 1)$，程序找到一条长度为$1.4679$的环，它绕过凸起（@fig:hori-shorten）。对角线$x = y$从顶部越过。根据@prop:rgeo-fixed-set，它是闭测地线，因为反射$(x, y) \mapsto (y, x)$保持$g$不变。它的长度是$1.8394$。从对角线上出发的扫掠会停留在对角线上，而从对角线附近出发的扫掠会离开它。

证明的是什么？在计算误差范围内，最短长度在$\sqrt2 = 1.4142$与$1.4679$之间。这些数值并不能证明没有其他更短的环。
:::

::: figure fig:hori-shorten {fig=g8-hori-shorten width=1.0}
带凸起的环面上类$(1, 1)$的环，以及高度等高线。(a) 一个由8个点组成的环（圆点为点；最后一个点就是第一个点），以及一次、两次、三次和四次扫掠后的环。(b) 程序得到的环，以及从顶部越过的闭测地线（虚线）。
:::

::: check chk:hori-computing
1. 这些点位于一条闭测地线上，但它们之间的距离不相等。一次扫掠会做什么？
2. 从$S^2$上赤道以北的一条纬线上的点出发，相邻点很近。环的长度会怎样变化？
3. 给出带凸起的环面上类$(1, 2)$的最短环的长度的上界和下界。
:::

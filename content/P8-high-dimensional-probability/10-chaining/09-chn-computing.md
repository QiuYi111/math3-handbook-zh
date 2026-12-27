---
title: 计算熵和
---

有限集合的精确覆盖数很难求。贪心选择一次运行就能为所有半径得到好的网：总是加入距之前所有点最远的点。

::: algorithm alg:chn-dudley (用贪心网求熵和)
1. 给定$t_1, \ldots, t_V$中的点，距离为$d$
2. 令$j = 1$、$c_1 = t_1$、$Q = 0$，并令$\rho_1 = \max_i d(t_i, c_1)$
3. 当$\rho_j > 0$时，执行
4. | 令$c_{j+1}$为$t_i$中距集合$\{c_1, \ldots, c_j\}$最远的点
5. | 令$\rho_{j+1} = \max_i \min_{l \le j+1} d(t_i, c_l)$
6. | 将$(\rho_j - \rho_{j+1}) \sqrt{\log(j+1)}$加到$Q$，并将$1$加到$j$
7. 返回$Q$
:::

::: proposition prop:chn-greedy (贪心网在每个半径处都很好) {lean="none: Mathlib has no greedy nets"}
设$T = \{t_1, \ldots, t_V\}$。设$G(\varepsilon)$是满足$\rho_j < \varepsilon$的最小$j$。则$N(T, d, \varepsilon) \le G(\varepsilon) \le N(T, d, \varepsilon/2)$。因此$Q = \int_0^\infty \sqrt{\log G(\varepsilon)} \, d\varepsilon$满足$I \le Q \le 2I$，其中$I$是$T$的熵积分。
:::

::: proof
前$j = G(\varepsilon)$个中心构成半径为$\varepsilon$的网，因为$\rho_j < \varepsilon$。对于$j \ge 2$，每个中心$c_i$（其中$2 \le i \le j$）距它之前的中心的距离为$\rho_{i-1} \ge \rho_{j-1} \ge \varepsilon$。因此由@prop:rmn-packing，$G(\varepsilon) \le P(T, d, \varepsilon) \le N(T, d, \varepsilon/2)$。对$\sqrt{\log N(T, d, \varepsilon/2)}$积分得到$2I$。对于$\rho_{j+1} < \varepsilon \le \rho_j$，有$G(\varepsilon) = j + 1$，这就给出$Q$的公式。
:::

对于$X_t = \langle g, t \rangle$，可得$w(T) \le 4 \sqrt2 \, I \le 4 \sqrt 2 \, Q$。到各中心的距离保存在列表中，因此花费的距离计算至多约为$V^2$。

```go file=examples/P8/chaining/chaining.go region=nets

// Nets lists the points in the greedy order, which starts at points[0] and
// then always takes a point with the largest distance from the points before
// it. The number radii[j] is the largest distance of a point from the first
// j+1 points of the order, and the last radius is 0.
func Nets(points [][]float64) (order []int, radii []float64) {
    near := make([]float64, len(points))
    for i := range near {
        near[i] = math.Inf(1)
    }
    next := 0
    for {
        order = append(order, next)
        near[next] = 0
        c := points[next]
        for i, p := range points {
            near[i] = min(near[i], Dist(p, c))
            if near[i] > near[next] {
                next = i
            }
        }
        radii = append(radii, near[next])
        if near[next] == 0 {
            return order, radii
        }
    }
}
```

@alg:gcp-width用样本估计同一集合的宽度。表中的数据针对$\mathbb{R}^n$中的$200$个标准高斯点，共$10{,}000$个$g$的样本。

| $n$| 熵和$Q$| 界$4 \sqrt 2 \, Q$| $w(T)$的估计 |
|---|---|---|---|
| $2$ | $5.58$ | $31.6$ | $3.38$ |
| $5$ | $8.53$ | $48.2$ | $5.64$ |
| $20$ | $18.15$ | $102.7$ | $12.46$ |

在三种情况下，$w(T)$都介于$Q/2$和$Q$之间。

::: check chk:chn-computing
1. 对直线上$0, 1, 3$这些点，手工运行@alg:chn-dudley，取$c_1 = 0$。
2. 如果所有点都乘以$2$，$Q$如何变化？$w(T)$又如何变化？
:::

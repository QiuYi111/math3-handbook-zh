---
title: 计算贝塔数与投影
---

## 有限集的贝塔数

对于平面上的有限点集，@eq:rcfb-beta中的下确界是有限多条直线上的最小值。一条带状区域包含这些点，当且仅当它包含这些点的凸包。围住一个凸多边形的最窄带状区域，其边界上有一条多边形的边。这是因为，如果两条边界直线各自只在多边形的一个顶点处接触，那么向两个方向之一作微小旋转，就能使带状区域更窄。最佳直线$\Lambda$是该带状区域的中线。

::: algorithm alg:rcfb-beta (二进制正方形上的贝塔数)
输入：一个有限集$P \subset \mathbb{R}^2$和一个层级$k$。输出：对所有满足$P \cap 3Q \ne \emptyset$的第$k$级二进制正方形$Q$，数值$\beta_P(Q)$。
1. 对每个点，找出它所在的第$k$级正方形。将该点加入这个正方形及其八个相邻正方形的列表中。
2. 对每个列表计算凸包。
3. 对凸包的每条边，计算各顶点到该边所在直线的最大距离。这些数值中的最小值就是宽度$w$。
4. 返回$\beta_P(Q) = \frac{w}{2 \ell(Q)}$。如果列表中的所有点共线，则返回$0$。
:::

函数`Hull`按顺序找出凸包的各个顶点。步骤1、3和4是下面两段。

```go file=examples/N20/rectifiable/rectifiable.go region=hull
// Point is a point of the plane.
type Point struct{ X, Y float64 }

// cross is twice the signed area of the triangle a, b, c.
func cross(a, b, c Point) float64 {
    return (b.X-a.X)*(c.Y-a.Y) - (b.Y-a.Y)*(c.X-a.X)
}

// Width returns the least width of a strip that holds the corners h of a
// convex polygon. The best strip has one edge of h on its boundary.
func Width(h []Point) float64 {
    if len(h) < 3 {
        return 0
    }
    best := math.Inf(1)
    for i, a := range h {
        b, far := h[(i+1)%len(h)], 0.0
        for _, c := range h {
            far = max(far, math.Abs(cross(a, b, c)))
        }
        best = min(best, far/math.Hypot(b.X-a.X, b.Y-a.Y))
    }
    return best
}
```

```go file=examples/N20/rectifiable/rectifiable.go region=beta
// Beta returns the beta number of p for each half-open dyadic square of the
// side 2^-k whose triple meets p. The key is the lower left corner times 2^k.
func Beta(p []Point, k int) map[[2]int]float64 {
    scale := math.Ldexp(1, k)
    near := map[[2]int][]Point{}
    for _, v := range p {
        i, j := int(math.Floor(v.X*scale)), int(math.Floor(v.Y*scale))
        for a := -1; a <= 1; a++ {
            for b := -1; b <= 1; b++ {
                q := [2]int{i + a, j + b}
                near[q] = append(near[q], v)
            }
        }
    }
    beta := map[[2]int]float64{}
    for q, s := range near {
        beta[q] = Width(Hull(s)) / 2 * scale
    }
    return beta
}

// LevelSum returns the sum of beta^2 times the side over the squares of level k.
func LevelSum(p []Point, k int) float64 {
    sum := 0.0
    for _, b := range Beta(p, k) {
        sum += b * b
    }
    return math.Ldexp(sum, -k)
}
```

::: example ex:rcfb-level-sums (两级求和)
程序在第$k$级的正方形上计算$S_k = \sum_Q \beta_P(Q)^2 \ell(Q)$。第一组是单位圆上等距的$2048$个点。第二组是$F$的第$5$级正方形的$4096$个顶点。

| $k$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 圆 | $6.0790$ | $2.6775$ | $0.4217$ | $0.0959$ | $0.0219$ | $0.0052$ | $0.0011$ |
| 四角 | $2.2476$ | $2.3721$ | $2.7432$ | $2.3633$ | $2.7228$ | $2.3285$ | $2.6436$ |

对于圆，这一行中相邻两项的比值趋近于$\frac14$，即@ex:rcfb-beta-circle中的倍数。所有层级$k \ge 0$的总和约为$9.30$。对于四角，没有衰减，而且每增加一级，和都增加超过$2$。
:::

有限集在所有情况下都有$\beta^2(P) < \infty$，所以这个表格并不能说明$F$的情况。这些点只在比$4^{-5} = 2^{-10}$更大的尺度上表示$F$。同样，圆上的点之间距离约为$0.003$，其中$2^{-k}$接近这个数的那些层级对圆本身说明不了什么。

## 精确投影

设$p, q \ge 0$为整数，且不同时为$0$。第$F_k$阶段由$4^k$个正方形组成，其左下角为$4^{-k}(a, b)$，其中$a$和$b$在$4$进制下的各位数字是$0$或$3$。映射$(x, y) \mapsto 4^k (px + qy)$把这样的正方形映到端点都是整数的区间$[pa + qb, \, pa + qb + p + q]$。所以并集的长度是整数，程序不用四舍五入就能求出它。$F_k$在方向$(p, q)$上的投影长度等于这个整数除以$4^k \sqrt{p^2 + q^2}$。

```go file=examples/N20/rectifiable/rectifiable.go region=shadow
// Shadow returns the length of the projection of the stage F_k in the direction
// (p, q), with p, q >= 0, times the whole number 4^k and times |(p, q)|.
func Shadow(k, p, q int) int {
    digits := []int{0} // the corners of the k-th stage of C, times 4^k
    for i := 0; i < k; i++ {
        var next []int
        for _, a := range digits {
            next = append(next, 4*a, 4*a+3)
        }
        digits = next
    }
    var left []int // the left ends of the projected squares
    for _, a := range digits {
        for _, b := range digits {
            left = append(left, p*a+q*b)
        }
    }
    sort.Ints(left)
    total, end := 0, 0
    for _, x := range left {
        total += x + p + q - max(x, end)
        end = x + p + q
    }
    return total
}
```

::: example ex:rcfb-projection-table (四个方向)
表格列出了$F_k$在四个方向上的投影长度。

| $k$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
| --- | --- | --- | --- | --- | --- | --- |
| $(1, 0)$ | $0.5000$ | $0.2500$ | $0.1250$ | $0.0625$ | $0.0313$ | $0.0156$ |
| $(1, 1)$ | $1.0607$ | $0.7955$ | $0.5966$ | $0.4475$ | $0.3356$ | $0.2517$ |
| $(1, 3)$ | $1.1068$ | $0.9487$ | $0.8103$ | $0.6917$ | $0.5905$ | $0.5040$ |
| $(1, 2)$ | $1.3416$ | $1.3416$ | $1.3416$ | $1.3416$ | $1.3416$ | $1.3416$ |

第一行是$2^{-k}$，第二行是$\sqrt2 \, (\frac34)^k$，最后一行是每个阶段的$\frac{3}{\sqrt5}$。所有角度上的平均值缓慢下降。对于第$1$到第$6$阶段，它依次是$1.050$、$0.928$、$0.844$、$0.779$、$0.726$和$0.683$。
:::

由@thm:rcfb-four-corner可知，对几乎每个$\theta$，长度都趋于$|p_\theta(F)| = 0$，因此由控制收敛（@thm:mct-dominated），平均值趋于$0$。该定理没有给出速度，而表格表明速度很小。

::: check chk:rcfb-computing
1. 为什么@alg:rcfb-beta要把每个点放入九个列表？
2. 为什么$F_k$的投影长度趋于$|p_\theta(F)|$？
3. 程序对四个点$(0, 0), (1, 1), (2, 2), (3, 3)$给出$\beta = 0$。这是第4步中的哪一行？
:::

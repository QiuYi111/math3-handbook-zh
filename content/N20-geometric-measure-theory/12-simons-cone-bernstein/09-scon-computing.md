---
title: 计算
---

本章的程序见`examples/N20/simonscone`。它们求出四分之一平面内的最省成本曲线以及环上的第二变分的第一个特征值。

## 最短曲线

由@prop:scon-weight可知，从$(1, 1)$到坐标轴的曲线，其成本为$\int_\gamma (uv)^k \, ds$。我们用两种方法计算最小成本：第一种是在网络中找最短路，第二种是解曲线方程。

::: algorithm alg:scon-geodesic (从一点到坐标轴的最短路径)
输入：整数$k \ge 1$、网格大小$N$和可达范围$q$。

1. 节点是点$(\frac{i}{N}, \frac{j}{N})$，其中$0 \le i, j \le N$。如果两个节点之差为$\frac1N (a, b)$，且$\lvert a \rvert, \lvert b \rvert \le q$与$a$满足$b$没有公因数，就把它们连接起来。一对节点的价格是$(uv)^k$沿该线段的积分。
2. 从$(1, 1)$开始，成本为$0$。始终选择尚未完成且成本最小的节点，并更新其邻居（迪杰斯特拉算法）。
3. 在轴上的第一个节点处停止。该节点的成本是最低成本的上界。
4. 为改进结果，从点$(1, 0)$出发，利用$\theta = \frac{\pi}{2}$，求解$u' = \cos\theta$、$v' = \sin\theta$和@eq:scon-profile的曲线，直到它与对角线相交于第一点$(b, b)$。用该曲线的成本除以$b^{2k+1}$。如果曲线碰不到对角线，这一步就不给出候选。
:::

当$k \le 3$时，线段的价格可以精确计算，只有舍入误差：$(uv)^k$沿该线段是次数为$2k \le 6$的多项式，而四个高斯点可以无误差地积分次数为$7$的多项式。

```go file=examples/N20/simonscone/simonscone.go region=segment
// Point is a point (u, v) of the closed quarter plane.
type Point struct{ U, V float64 }

// Segment returns the integral of (uv)^k along the segment from p to q.
// It is exact up to rounding for k <= 3.
func Segment(p, q Point, k int) float64 {
    sum := 0.0
    for _, g := range gauss {
        u := p.U + g[0]*(q.U-p.U)
        v := p.V + g[0]*(q.V-p.V)
        sum += g[1] * math.Pow(u*v, float64(k))
    }
    return sum * math.Hypot(q.U-p.U, q.V-p.V)
}
```

```go file=examples/N20/simonscone/simonscone.go region=grid
// GridLeast returns the least cost of a path from (1, 1) to an axis on the
// grid with step 1/n in the unit square. A step of a path moves by at most
// reach cells in each direction. The second value is the end point.
func GridLeast(k, n, reach int) (float64, Point) {
    at := func(i, j int) Point {
        return Point{float64(i) / float64(n), float64(j) / float64(n)}
    }
    best := make([]float64, (n+1)*(n+1))
    for i := range best {
        best[i] = math.Inf(1)
    }
    q := &queue{{n, n, 0}}
    for q.Len() > 0 {
        x := heap.Pop(q).(item)
        if x.i == 0 || x.j == 0 {
            return x.cost, at(x.i, x.j)
        }
        if x.cost > best[x.i*(n+1)+x.j] {
            continue
        }
        for di := -reach; di <= reach; di++ {
            for dj := -reach; dj <= reach; dj++ {
                i, j := x.i+di, x.j+dj
                if gcd(di, dj) != 1 || i < 0 || j < 0 || i > n || j > n {
                    continue
                }
                c := x.cost + Segment(at(x.i, x.j), at(i, j), k)
                if c < best[i*(n+1)+j] {
                    best[i*(n+1)+j] = c
                    heap.Push(q, item{i, j, c})
                }
            }
        }
    }
    return math.Inf(1), Point{}
}
```

网格上的每条路径都是一条真实的曲线。所以结果是某条曲线的成本，不可能小于下确界。对角线在每个网格上都是一条路径。所以结果永远不会大于$\frac{\sqrt2}{2k+1}$，只差舍入误差。当$N = 40$且$q = 6$时，程序给出的结果是：$k = 1$对应$0.4628$，$k = 2$和$k = 3$分别对应$0.2828$和$0.2020$。在后两种情形中，路径是对角线。当$k = 3$时，由@prop:scon-curves知这就是精确答案。

对于$k = 2$而言，网格过于粗糙，无法看出另一条曲线更便宜。第4步可以看到。

```go file=examples/N20/simonscone/simonscone.go region=shoot
// Shoot follows the curve of a minimal hypersurface from (1, 0) up to its
// first point on the diagonal, or up to the arc length limit. It scales the
// curve so that this point is (1, 1), and returns the cost and the end (a, 0).
func Shoot(k int, h, limit float64) (cost, a float64, ok bool) {
    kf := float64(k)
    f := func(y [4]float64) [4]float64 {
        sin, cos := math.Sincos(y[2])
        return [4]float64{cos, sin, kf * (cos/y[1] - sin/y[0]),
            math.Pow(y[0]*y[1], kf)}
    }
    // The first terms of the power series at the axis.
    e := h / 10
    y := [4]float64{1 + kf*e*e/(2*(kf+1)), e, math.Pi/2 - kf*e/(kf+1),
        math.Pow(e, kf+1) / (kf + 1)}
    for s := e; s < limit; {
        step := h * math.Max(math.Min(1, 20*y[1]), s)
        z := rk4(f, y, step)
        if z[0] <= z[1] {
            t := (y[0] - y[1]) / ((y[0] - y[1]) - (z[0] - z[1]))
            u := y[0] + t*(z[0]-y[0])
            c := y[3] + t*(z[3]-y[3])
            return c / math.Pow(u, 2*kf+1), 1 / u, true
        }
        y, s = z, s+step
    }
    return 0, 0, false
}
```

在坐标轴附近，曲线的方程呈$\frac{0}{0}$的形式。如果$v = 0$附近有$\theta = \frac\pi2 - \beta v + \dots$，那么由@eq:scon-profile得$-\beta = k(\beta - 1)$，所以$\beta = \frac{k}{k+1}$。程序从离轴不远处的这些小项开始。按$\lambda$缩放会使成本乘以$\lambda^{2k+1}$，因此最后一行把对角线上的点移到$(1,1)$。

::: example ex:scon-geodesic-one (当$k = 1$时的最省成本曲线)
从$(1, 0)$出发的曲线与对角线交于$(b, b)$，其中$b = 1.572$。除以$b$后，曲线从$(0.636, 0)$到$(1, 1)$，成本为$0.46268$。对角线成本为$0.47140$，到$(\frac12, 0)$的线段成本为$0.46585$。当$k = 2$时，曲线终止于$(0.314, 0)$，成本为$0.28281$，而对角线成本为$0.28284$。当$k = 3$时，程序在弧长$1000$以内没有找到交点。
:::

满足方程的曲线只是候选，不是证明：静止的曲线未必最省成本。当$k = 1$时，该值与网格结果在$0.0002$以内一致，而网格结果是一个上界。

## 第一个特征值

以$S^k \times S^k$为底的锥当$k \le 2$时不稳定。要证明它不稳定，锥上需要多大的部分？设$1 < R$，令$M_R$为锥上满足$\lvert A \rvert^2 = \frac{c}{r^2}$的环形区域$\{ 1 < \lvert z \rvert < R \}$。我们取

$$ \frac{Q(\varphi)}{\int_{M_R} \varphi^2 / r^2} $$

在所有满足$0$（在$r = 1$和$r = R$之间取值）的函数$\varphi \ne 0$上的最小值。我们称它为$\lambda_1(R)$。权重$r^{-2}$使它具有缩放不变性。由@eq:scon-radial可知，我们需要求长度为$\log R$、两端取值为$0$的区间上$\int \psi'^2$与$\int \psi^2$之比的最小值。这个最小值是$\bigl( \frac{\pi}{\log R} \bigr)^2$，其中$\psi$是正弦函数。对于还依赖于$\sigma$的函数，由于每条射线上都成立这个不等式，比值不会更小。因此

$$ \lambda_1(R) = \frac{(n-3)^2}{4} - c + \Bigl( \frac{\pi}{\log R} \Bigr)^2 . $$ {#eq:scon-eigenvalue}

程序不使用这个公式。它用$s = \log r$代替$r$，把区间分成等长小格，并数出三对角矩阵的负主元个数。当格数为$4000$时，结果与@eq:scon-eigenvalue的误差小于$10^{-4}$。当$c = n - 2$时，结果为：

| $n$ | $R = 10$ | $R = 100$ | $R = 1000$ | $R \to \infty$ 时的极限 |
|---|---|---|---|---|
| $4$ | $0.1115$ | $-1.2846$ | $-1.5432$ | $-1.75$ |
| $6$ | $0.1115$ | $-1.2846$ | $-1.5432$ | $-1.75$ |
| $7$ | $0.8615$ | $-0.5346$ | $-0.7932$ | $-1$ |
| $8$ | $2.1115$ | $0.7154$ | $0.4568$ | $0.25$ |

```go file=examples/N20/simonscone/simonscone.go region=eigenvalue
// RingEigenvalue returns the least quotient of the second variation and the
// integral of phi^2/r^2 over functions on the ring 1 < r < R of a cone in R^n
// with |A|^2 = c/r^2 that are 0 for r = 1 and r = R. It uses cells equal
// steps in log r.
func RingEigenvalue(n int, c, R float64, cells int) float64 {
    h := math.Log(R) / float64(cells)
    weight := func(s float64) float64 { return math.Exp(float64(n-3) * s) }
    // below reports whether some eigenvalue is less than x: then a pivot of
    // the elimination for the tridiagonal matrix is negative.
    below := func(x float64) bool {
        pivot, left := math.Inf(1), 0.0
        for i := 1; i < cells; i++ {
            s := float64(i) * h
            right := weight(s+h/2) / h
            if i == 1 {
                left = weight(s-h/2) / h
            }
            pivot = left + right - (c+x)*h*weight(s) - left*left/pivot
            if pivot < 0 {
                return true
            }
            left = right
        }
        return false
    }
    lo, hi := -c-1, 1e6
    for range 100 {
        if mid := (lo + hi) / 2; below(mid) {
            hi = mid
        } else {
            lo = mid
        }
    }
    return (lo + hi) / 2
}
```

对于$n = 4$和$n = 6$，特征值在$R = e^{\pi / \sqrt{1.75}} = 10.75$处变为负数。锥体上的一个小环是稳定的，尽管整个锥体不稳定。因此，只覆盖最大半径与最小半径之比$10$的网格计算，无法通过微小变化发现这种不稳定性。对于$n = 8$，对每一个$R$，特征值均为正数。

::: check chk:scon-computing
1. 网格结果为何永远不会小于真正的下确界？
2. 该程序在网格上对$0.2828$给出$k = 2$。这是否说明对角线是最便宜的路径？
3. 对于哪些$R$，锥体在$n = 7$、$c = 5$时的环是不稳定的？
:::

---
title: 计算
---

该程序不断对多边形进行对称化，然后我们计算某些多边形的@thm:isop-faber-krahn的特征值。

## 多边形的 Steiner 对称化

::: algorithm alg:isop-steiner (Steiner 对多边形的对称化)
输入：一个多边形按逆时针顺序排列的顶点。输出：该多边形沿$y$轴方向对称化后的顶点。

1. 把各顶点的不同横坐标$x_0 < x_1 < \dots < x_m$排序。
2. 对于每一条条带$x_{i-1} < x < x_i$，取穿过它的边。令$v(x)$为在$x$处上边高度之和减去下边高度之和。计算$v$在条带两端的极限值。
3. 对端点$x$处的每个极限$v$，存储两个点$(x, -\frac v2)$和$(x, \frac v2)$。去掉相等的相邻点。
4. 从左到右返回下侧的点，然后从右到左返回上侧的点。
:::

条带内部没有顶点，所以没有两条边在那里相交，$v$就是该截面的长度。它在条带内是线性的。因此输出恰好是$E^s$，只有舍入造成误差。上边是从右向左走的，这决定了程序中的符号。若换一个方向，我们先旋转多边形。由$k$个顶点至多得到$2k$个。

```go file=examples/N20/isoperimetric/isoperimetric.go region=steiner
// Steiner symmetrizes a polygon in the direction of the y-axis. The corners
// are in counterclockwise order.
func Steiner(p []Point) []Point {
    xs := make([]float64, len(p))
    for i, a := range p {
        xs[i] = a.X
    }
    slices.Sort(xs)
    xs = slices.CompactFunc(xs, func(a, b float64) bool { return math.Abs(b-a) < 1e-12 })
    var low, high []Point
    for i := 1; i < len(xs); i++ {
        left, right := 0.0, 0.0 // the lengths at the ends of the strip
        for j, a := range p {
            b, sign := p[(j+1)%len(p)], -0.5
            if a.X > b.X {
                a, b, sign = b, a, 0.5
            }
            if mid := (xs[i-1] + xs[i]) / 2; a.X < mid && mid < b.X {
                m := (b.Y - a.Y) / (b.X - a.X)
                left += sign * (a.Y + m*(xs[i-1]-a.X))
                right += sign * (a.Y + m*(xs[i]-a.X))
            }
        }
        low = append(low, Point{xs[i-1], -left}, Point{xs[i], -right})
        high = append(high, Point{xs[i-1], left}, Point{xs[i], right})
    }
    slices.Reverse(high)
    same := func(a, b Point) bool { return math.Hypot(a.X-b.X, a.Y-b.Y) < 1e-12 }
    q := slices.CompactFunc(append(low, high...), same)
    if same(q[0], q[len(q)-1]) {
        q = q[1:]
    }
    return q
}
```

我们取顶点为$(0, 0), (3, 0), (3, 1), (1, 1), (1, 3), (0, 3)$的 L 形多边形。它的面积是$5$，周长是$12$。随机角度取$\pi s_j / m$，其中$m = 2^{31} - 1$，且$s_{j+1} = 48271 \, s_j \bmod m$。种子为$s_0$，我们使用$s_2, s_3, \dots$。各周长如下：

| 轮次 | 0 | 1 | 2 | 4 | 6 | 8 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 种子1 | 12.000 | 11.184 | 9.584 | 8.569 | 8.091 | 7.989 | 7.949 |
| 种子3 | 12.000 | 9.675 | 8.717 | 8.006 | 7.947 | 7.930 | 7.928 |

由@thm:isop-inequality可知，任何值都不能小于$2\sqrt{5\pi} = 7.927$。表中周长似乎趋向这个数，但这还不是证明。

## 多边形的特征值

对凸多边形，我们在平面上取宽度为$h$的网格，把网格点处的$-\Delta u$用它与四个邻点的差分代替。如果某个邻点在区域外，就取从该格点朝它方向距离为$d \le h$的边界点，其中$u = 0$。这会在矩阵的对角线上加$\frac{1}{hd}$，而区域内的邻点会加$\frac{1}{h^2}$。矩阵是对称的，我们用反迭代法求它的最小特征值。第三行假定误差是$h^2$的倍数，因此误差为$\frac13 (4 \lambda_{1/64} - \lambda_{1/32})$。正多边形的面积是$1$：

| 边数 | 3 | 4 | 5 | 6 | 8 | 12 |
| --- | --- | --- | --- | --- | --- | --- |
| $h = \frac{1}{32}$ | 22.76 | 19.72 | 18.90 | 18.57 | 18.32 | 18.20 |
| $h = \frac{1}{64}$ | 22.78 | 19.74 | 18.91 | 18.58 | 18.34 | 18.21 |
| 合计 | 22.79 | 19.74 | 18.92 | 18.59 | 18.34 | 18.22 |

精确值是三角形$\frac{4\pi^2}{\sqrt3} = 22.79$、正方形$2\pi^2 = 19.74$。所有值都大于圆盘的$18.17$，正如@thm:isop-faber-krahn所说。@fig:isop-eigenvalue展示了更多多边形。

::: figure fig:isop-eigenvalue {fig=n20-isop-eigenvalue width=0.75}
面积为$1$、边数为$k$的正多边形的第一特征值。虚线表示圆盘的$18.17$。
:::

::: check chk:isop-computing
1. @alg:isop-steiner对顶点为$(0, 0), (1, 0), (2, 1), (1, 1)$的平行四边形返回什么？比较周长。
2. 第一个表中，每个数都不大于它前面的数。哪条定理说明了这一点？
3. 用第二个表求面积为$4$的正六边形的第一特征值。
:::

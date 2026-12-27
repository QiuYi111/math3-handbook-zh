---
title: 最接近的两点
---

空管员在地图上观察$n$架飞机，想找出彼此最近的两架。检查全部$\binom{n}{2}$对需要$\Theta(n^2)$步。分治法用$O(n \log n)$步找到这一对。合并步骤是该方法的关键，一个简单的几何论证为它给出上界。

## 问题

::: definition def:dac-closest-pair (最近点对)
**最近点对问题**：给定平面上的$n \ge 2$个点$p_1, \dots, p_n$，求最小距离$\delta = \min_{i < j} |p_i - p_j|$以及达到该距离的一对点。
:::

::: lean def:dac-closest-pair
:::

点可以重复，此时$\delta = 0$。这里字 RAM 的每一步处理一个实坐标。算法在第一次调用之前先按$x$把所有点排序一次。此后每次调用得到的点都按$x$有序，返回时按$y$有序，与归并排序相同。

设$n$个呼叫点按$x$排序。将前$m = \lfloor n/2 \rfloor$个点放入左半部分$P_L$，其余点放入右半部分$P_R$，令$x_m$为左半部分$P_R$的第一个点的$x$。$P_L$中的每个点具有$x \le x_m$，$P_R$中的每个点具有$x \ge x_m$。两个呼叫在$P_L$和$\delta_R$中给出最小距离$\delta_L$在$P_R$中。令$\delta = \min(\delta_L, \delta_R)$。距离小于$\delta$的点对必有一个点位于每半部分。由于它们的$x$相差小于$\delta$，且分别位于$x_m$两侧，因此这两个点都落在带状区域$|x - x_m| < \delta$内。@fig:dac-closest-pair显示了该带状区域。

::: figure fig:dac-closest-pair {fig=d12-dac-closest-pair width=0.85}
虚线$x = x_m$将24个点分开；两半内部的最小距离分别是$\delta_L$和$\delta_R$。宽为$2\delta$的阴影条带包含所有可能更近的点对。在条带中点$p$的上方，高为$\delta$的矩形分成八个边长为$\delta/2$的正方形，每个正方形至多包含一个点。
:::

在最坏情况下，条带包含全部$n$个点，因此检验所有点对仍需$\Theta(n^2)$步。下一个命题免去其中大部分检验。

::: proposition prop:dac-strip (条带中的七个点) {lean="none: the proof packs points into squares of the strip, and it is long"}
将带状区域内的点按$y$排序，设$p$为其中一点。在这个顺序中，排在$p$之后且$y$小于$y_p + \delta$的点至多有七个。
:::

::: proof
这样的点$q$位于矩形$[x_m - \delta, x_m + \delta] \times [y_p, y_p + \delta]$内。把左半部分$[x_m - \delta, x_m] \times [y_p, y_p + \delta]$分成四个边长为$\delta/2$的闭正方形。同一正方形中的两个点相距至多$\delta/\sqrt2 < \delta$，而$P_L$中的两个点相距至少$\delta_L \ge \delta$。因此每个正方形至多包含一个$P_L$中的点，左半部分至多包含四个$P_L$中的点。同理，右半部分至多包含四个$P_R$中的点。矩形中$P_L$的点满足$x \le x_m$，因此位于左半部分；$P_R$的点位于右半部分。所以矩形至多包含条带中的八个点，$p$是其中之一。
:::

::: algorithm alg:dac-closest-pair (最近点对)
1. 给定$n \ge 2$个按$x$排序的点；该算法返回$\delta$，并使点仍按$y$排序。
2. 若$n \le 3$，测试所有点对，按$y$排序点，返回最小距离
3. 设$m = \lfloor n/2 \rfloor$，设$x_m$为点$m + 1$的$x$
4. 设$\delta = \min(\delta_L, \delta_R)$，其中对点$1, \dots, m$和点$m + 1, \dots, n$的调用
5. 将两部分通过$y$合并，如同归并排序。
6. 设$s_1, \dots, s_t$为具有$|x - x_m| < \delta$的点，按$y$的顺序排列。
7. 对于$i = 1$到$t$
8. | 对$j = i + 1, i + 2, \dots$循环，当$j \le t$且$y(s_j) - y(s_i) < \delta$时
9. | | 设 $\delta = \min(\delta, |s_i - s_j|)$
10. 返回 $\delta$
:::

Go 函数`ClosestPair`来自`examples/D12/divide`，先按$x$对点排序，再调用`closest`，它实现以下算法：

```go file=examples/D12/divide/closest.go region=closest-pair
func closest(p []Point) float64 {
    n := len(p)
    if n <= 3 {
        d := BruteClosest(p)
        slices.SortFunc(p, byY)
        return d
    }
    m := n / 2
    xm := p[m].X
    d := min(closest(p[:m]), closest(p[m:]))
    merged := make([]Point, 0, n)
    i, j := 0, m
    for i < m || j < n {
        if j == n || (i < m && p[i].Y <= p[j].Y) {
            merged = append(merged, p[i])
            i++
        } else {
            merged = append(merged, p[j])
            j++
        }
    }
    copy(p, merged)
    strip := merged[:0]
    for _, q := range p {
        if math.Abs(q.X-xm) < d {
            strip = append(strip, q)
        }
    }
    for i := range strip {
        // at most seven later points of the strip are closer than d in y
        for j := i + 1; j < len(strip) && strip[j].Y-strip[i].Y < d; j++ {
            d = min(d, Dist(strip[i], strip[j]))
        }
    }
    return d
}
```

::: theorem thm:dac-closest-pair (在$O(n \log n)$步内求最近点对) {lean="none: the proof needs the bound on the points in the strip, which this library has not stated yet"}
@alg:dac-closest-pair先按$x$排序，然后在$O(n \log n)$步内返回$n \ge 2$个点的最小距离。
:::

::: proof
正确性通过关于$n$的强归纳法证明。对于$n \le 3$，第2行检验所有点对。否则，设$p$和$q$为最接近的一对点，按$y$的顺序，$q$排在$p$之后。如果两点位于同一半部分，则对那一半的调用会找到它们之间的距离。否则，要么$|p - q| \ge \delta$，此时$\delta$已经正确；要么$|p - q| < \delta$，此时两点都在带状区域中。随后$y(q) - y(p) \le |p - q|$，它在第9行到达该点对之前始终小于当前的$\delta$，因为$\delta$只会降到不小于$|p - q|$的值。所以第8行的循环会到达$q$，第9行求出$|p - q|$。

关于代价，由@prop:dac-strip可知，第8行对每个$s_i$最多测试七个点$s_j$。所以第5到第9行共需$O(n)$步，且$T(n) = T(\lfloor n/2 \rfloor) + T(\lceil n/2 \rceil) + O(n)$。这正是归并排序的递推式，所以$T(n) = O(n \log n)$，而第一次按$x$的排序同样需要$O(n \log n)$步。
:::

七这个上界偏松。对矩形作更精细的计数，可以看出需要测试的点更少，但每个常数仍使条带需要$O(n)$步。Go 包中的测试把`ClosestPair`与在20次试验中每次取2000个随机点做的全点对测试相比较，其中一半试验里许多点有相同的$x$。

::: check chk:dac-closest-pair
1. 为何算法按$y$对点进行排序，而不是在每次调用中对条带进行排序？
2. 这些点是 $(0, 0)$, $(1, 0)$, $(3, 0)$, $(3, 1)$。$x_m$、$\delta_L$、$\delta_R$以及这条带状区域是什么？
3. 位于$x_m$同一侧的两个条带内的点，距离能否小于$\delta$？
:::

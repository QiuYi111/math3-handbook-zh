---
title: 计算
---

在方格上，曲线的平坦范数是一个有限问题。设$h = \frac1N$为方格的边长。链$T$给每条边$e$赋予一个整数$T_e$，链$B$给每个方格$s$赋予一个数$B_s$。$B$的费用是
$$ h \sum_e |T_e - (\partial B)_e| + h^2 \sum_s |B_s| , \qquad (\partial B)_e = B_{\text{left of } e} - B_{\text{right of } e} . $$ {#eq:curr-grid-price}
在网格之外 $B = 0$。所有 $B$ 的最小值是 $T$ 的平坦范数的一个上界。它可能大于 $\mathbf{F}(T)$，因为网格上的曲线无法以其他角度转弯。

自然数 $B_s$ 已经足够。设 $B$ 为实数且 $t \in [0, 1)$，设 $B^t_s$ 为不超过 $B_s + t$ 的最大自然数。$B^t_s$ 对 $t$ 的平均值是 $B_s$。$B^t_s - B^t_{s'}$ 的两个值位于某个自然数的一侧，或恰好在该自然数上。因此，$|T_e - (\partial B^t)_e|$ 对 $t$ 的平均值是 $|T_e - (\partial B)_e|$，$|B^t_s|$ 也是如此。所以存在某个 $B^t$，其价格不超过 $B$ 的价格。

一个下界来自网格形式。设$w_e$为具有$|w_e| \le N$的数，其围绕每个小方格、带符号的和的绝对值至多为$1$。则$\sum_e T_e w_e$至多是每个$B$价格的$N^2$倍。这是网格上的@eq:curr-flat-bound。我们将$w_e$理解为从左方格流向右方格的$e$流量。

::: algorithm alg:curr-flat-norm (网格上的平坦范数)
在网格的边上填入整数$T_e$，每个小方格的边长为$\frac1N$。输出一条最便宜的路径$B$，并提供一种证明该路径最便宜的形式$w$。

1. 构建一个网络。节点是方格以及一个代表外部的节点。每条边$e$是从左方格到右方格的弧，其流量在$-N$与$N$之间，单位流量的增益为$T_e$。从外部到每个方格的弧，其流量在$-1$与$1$之间，单位流量的增益为$0$。初始流量为$0$。
2. 寻找一条弧路循环，该循环有空间容纳更多流量且总收益为正。若存在这样的循环，则将其所能容纳的流量全部送入该循环，并重复此步骤。
3. 若不存在，则在每条从$u$到$v$的弧有容量的节点上取数值$p$，对应$p(v) \ge p(u) + \text{gain}$。返回$B_s = p(\text{outside}) - p(s)$及流量$w$。
:::

增益在每轮中至少增长$1$，且有上界，因此算法终止。最后令$c = T_e - (\partial B)_e = T_e + p(\text{left}) - p(\text{right})$。若$c > 0$，则该弧无容量空间，故$w_e = N$。若$c < 0$，则$w_e = -N$。同样地，流入$s$的流量等于$B_s$的符号，当且仅当$B_s \ne 0$成立。因此，$w$的增益是$N^2$倍于$B$的价格。由下界可知二者均为最优。第二步使用了贝尔曼-福特方法：

```go file=examples/N20/currents/currents.go region=flat
// Improve looks for a cycle of arcs with room and with positive gain, and
// sends as much flow around it as fits. If there is no such cycle, it returns
// false and potentials p with p[v] >= p[u] + gain for each arc with room.
func Improve(a []Arc, nodes int) (p []int, found bool) {
    p = make([]int, nodes)
    last := make([]int, nodes) // the arc into the node, or its reverse
    for round := 0; ; round++ {
        changed := -1
        for k := range a {
            for _, d := range []int{1, -1} {
                u, v := a[k].From, a[k].To
                if d < 0 {
                    u, v = v, u
                }
                if d*a[k].Flow < a[k].Cap && p[u]+d*a[k].Gain > p[v] {
                    p[v], last[v], changed = p[u]+d*a[k].Gain, d*(k+1), v
                }
            }
        }
        if changed < 0 {
            return p, false
        }
        if round == nodes {
            push(a, last, changed)
            return nil, true
        }
    }
}
```

对于$N = 8$以及两个单位线段@ex:curr-parallel，距离为$d$时，该程序求得这些值。

| $d$ | $\frac18$ | $\frac14$ | $\frac38$ | $\frac12$ | $\frac58$ | $\frac34$ | $\frac78$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 网格上的最小值 | $\frac38$ | $\frac34$ | $\frac98$ | $\frac32$ | $\frac{15}8$ | $2$ | $2$ |

这些都是$\min(3d, 2)$。网格无法找到弧线。在@exr:curr-grid-loops中你通过手算证明该数值。

::: check chk:curr-computing
1. 一个网格有 $N = 1$。计算一个正方形边界所需的最小价格，并给出证明形式 $w$。
2. 网格上的最小值不小于$\mathbf{F}(T)$。
3. 在第3步中，为何正方形$B_s = 0$的流量为$s$，且来自外部的流量为$0$？
:::

---
title: 所有点对之间
---

列出所有城镇之间距离的表格，或程序所有可达关系的表格，都要求对所有$n^2$个点对求出$\delta(u, v)$。从每个顶点出发运行一次贝尔曼-福特算法，需要$O(n^2(n + m))$步；对于稠密图，这就是$O(n^4)$。本节给出两种更好的方法。

## Floyd–Warshall 算法

给顶点编号 $1, \dots, n$。路径的内顶点是指除两个端点外的其他顶点。设 $D^{(k)}(i, j)$ 为从 $i$ 到 $j$ 的一条路径的最小权值，且其所有内顶点均位于 $\{1, \dots, k\}$ 内。对于 $k = 0$，没有内顶点，因此 $D^{(0)}(i, j)$ 是 $0$ 对于 $i = j$，$w(i, j)$ 对于一条弧，以及 $\infty$ 对于其他情况。一条具有内顶点在 $\{1, \dots, k\}$ 的最优路径，要么避开 $k$，要么恰好经过 $k$，并在该点分成两条内顶点均在 $\{1, \dots, k - 1\}$ 的路径。所以
$$
D^{(k)}(i, j) = \min\bigl(D^{(k-1)}(i, j), \; D^{(k-1)}(i, k) + D^{(k-1)}(k, j)\bigr),
$$
前提是没有负环。当$k = n$时，允许所有顶点，且$D^{(n)}(i, j) = \delta(i, j)$。**Floyd–Warshall 算法**在一张表中算出各表$D^{(1)}, \dots, D^{(n)}$，并原地更新这张表。

::: algorithm alg:gra-floyd-warshall (Floyd–Warshall 算法)
输入：顶点为$1, \dots, n$的带权有向图。

1. 对每条弧$(i, j)$令$D(i, j) = w(i, j)$，对所有 i 令$D(i, i) = 0$，其余点对令$D(i, j) = \infty$
2. 对$k = 1, \dots, n$：
3. $\quad$对每个点对$i, j$：若$D(i, k) + D(k, j) < D(i, j)$，则令$D(i, j) = D(i, k) + D(k, j)$
4. 若存在满足$D(i, i) < 0$的 i，报告负环；否则返回$D$
:::

```go file=examples/D12/graphs/shortest.go region=floyd-warshall
func (g *Digraph) FloydWarshall() ([][]int, bool) {
    n := g.N()
    d := make([][]int, n)
    for i := range n {
        d[i] = make([]int, n)
        for j := range n {
            d[i][j] = Inf
        }
        d[i][i] = 0
        for _, a := range g.Out[i] {
            d[i][a.To] = min(d[i][a.To], a.W)
        }
    }
    for k := range n { // now allow k as an inner vertex
        for i := range n {
            for j := range n {
                if d[i][k] < Inf && d[k][j] < Inf && d[i][k]+d[k][j] < d[i][j] {
                    d[i][j] = d[i][k] + d[k][j]
                }
            }
        }
    }
    for i := range n {
        if d[i][i] < 0 {
            return d, false
        }
    }
    return d, true
}
```

::: theorem thm:gra-floyd-warshall (Floyd–Warshall 算法是正确的) {lean="none: this library has not stated the Floyd-Warshall algorithm yet"}
@alg:gra-floyd-warshall需要$O(n^3)$步。如果图没有负环，它对所有点对返回$D(i, j) = \delta(i, j)$。如果图有负环，最后会有某个$D(i, i) < 0$，算法就报告负环。
:::

::: proof
每个有限项始终是从$i$到$j$的一条游走的权值。开始时成立；第 3 行把从$i$到$k$的游走与从$k$到$j$的游走拼接起来。各项只会变小。

我们对$k$归纳证明：第$k$轮之后，对每条从$x$到$y$、内点在$\{1, \dots, k\}$中的路径或环$Q$，都有$D(x, y) \le w(Q)$。当$k = 0$时，路径或环$Q$要么是单个顶点，要么是单条弧，第 1 行已覆盖。设$k \ge 1$。如果$k$不是$Q$的内点，则第$k - 1$轮后命题已成立，且各项只会变小。否则$Q$恰好经过一次$k$，并在那里分成从$x$到$k$的路径$Q_1$和从$k$到$y$的路径$Q_2$，它们的内点都在$\{1, \dots, k - 1\}$中。第$k$轮处理点对$x, y$时，已有$D(x, k) \le w(Q_1)$和$D(k, y) \le w(Q_2)$，所以第 3 行之后$D(x, y) \le w(Q_1) + w(Q_2) = w(Q)$。

设没有负环。若$\delta(i, j)$有限，它就是某条路径的权值，所以最后有$D(i, j) \le \delta(i, j)$。每个元素都是某条游走的权值，所以$D(i, j) \ge \delta(i, j)$，二者相等。若$j$从$i$不可达，则$D(i, j)$保持为$\infty$。每个$D(i, i)$都是闭合游走的权值，至少为 0，所以不会报告任何环。现在设$C$是一个负环，$k$是它的最大编号顶点，$i$是$C$的另一个顶点。把$C$看作从$i$到$i$、内点在$\{1, \dots, k\}$中的环。第$k$轮后，$D(i, i) \le w(C) < 0$。三重循环中$n$轮共需$O(n^3)$步。
:::

@fig:gra-floyd-warshall展示了一个有四个顶点的图的五张表，以及权值为$-2$的负弧$13$。第 3 轮中，权值为$1$的路径$1, 3, 2$取代了权值为 6 的弧$12$；第 4 轮中，顶点 2 经过顶点 4 到达 1 和 3。

::: figure fig:gra-floyd-warshall {fig=d12-gra-floyd-warshall width=0.95}
含弧$12, 13, 23, 24, 32, 41$的图，其权值依次为$6, -2, 5, 2, 3, 0$，以及 Floyd–Warshall 算法的表$D^{(0)}, \dots, D^{(4)}$。第$k$轮可以使用顶点$k$作为路径内点。第$k$轮降低的条目用阴影标出。表$D^{(4)}$给出所有$\delta(i, j)$，其对角线为 0。
:::

同样的循环也能求可达性。图$G$的**传递闭包**$G^*$是在相同顶点上的有向图：只要$j$从$i$可达（含$i = j$的情形），就有弧$(i, j)$。Warshall 算法［@warshall1962］用逻辑值 true 和 false 运行@alg:gra-floyd-warshall的循环。开始时，若$T(i, j)$为真当且仅当$i = j$或$(i, j)$是一条弧；第 3 行变为$T(i, j) = T(i, j) \lor (T(i, k) \land T(k, j))$。它需要$O(n^3)$步；若每一行是用$\ell$位字表示的位向量，则只需$O(n^3 / \ell)$步。Go 包中的方法`Closure`就是这样做的，它的测试将其与广度优先搜索进行比较。

## Johnson 重赋权

对于弧较少的图，用二叉堆运行$n$次 Dijkstra 算法需要$O(n m \log n)$步；当$m$接近$n$时，这远少于$n^3$。但 Dijkstra 算法要求权重$w \ge 0$。**Johnson 重赋权**［@johnson1977］能在不改变最短路径的前提下使所有权重非负。

::: proposition prop:gra-johnson (重赋权)
设$h$是从顶点集到实数的任意函数，令$w_h(u, v) = w(u, v) + h(u) - h(v)$。那么从$u$到$v$的每条游走$p$都满足$w_h(p) = w(p) + h(u) - h(v)$。所以两种权值有相同的最短路径和相同的负环。现在加入一个新顶点$q$，并给它到每个顶点的弧都赋权 0，令$h(v) = \delta(q, v)$。若$G$没有负环，则每条弧都满足$w_h(u, v) \ge 0$。
:::

::: proof
在$p = (u = v_0, \dots, v_k = v)$上把$w_h$相加，每个内点$h(v_i)$既以$+$出现一次，又以$-$出现一次，只剩下$h(v_0) - h(v_k)$。从$u$到$v$的所有游走都改变相同的量，因此它们在权值排序中的次序不变，闭合游走的权值也不变。新顶点没有入弧，所以不在任何环上，且$h(v)$有限：$q$能到达每个顶点。到$u$的最短游走再接上弧$(u, v)$，就是到$v$的一条游走，所以$\delta(q, v) \le \delta(q, u) + w(u, v)$。这就得到$w_h(u, v) \ge 0$。
:::

::: lean prop:gra-johnson
:::

::: algorithm alg:gra-johnson (Johnson 算法)
输入：带权有向图。

1. 添加顶点$q$以及权值为 0 的弧$(q, v)$，从$q$出发运行@alg:gra-bellman-ford；若报告负环，就报告该负环并停止
2. 令$h(v) = \delta(q, v)$，并对$G$的每条弧【(u, v)】令$w_h(u, v) = w(u, v) + h(u) - h(v)$
3. 对每个顶点$u$：以权值$w_h$从$u$运行 Dijkstra 算法，并令$\delta(u, v) = D(v) - h(u) + h(v)$
:::

```go file=examples/D12/graphs/shortest.go region=johnson
func (g *Digraph) Johnson() ([][]int, bool) {
    n := g.N()
    q := New(n + 1) // g with a new vertex n and the arcs (n, v) of weight 0
    for u := range n {
        q.Out[u] = g.Out[u]
        q.AddArc(n, u, 0)
    }
    h, _, ok := q.BellmanFord(n)
    if !ok {
        return nil, false
    }
    r := New(n) // the same arcs with the weights w(u, v) + h(u) - h(v) >= 0
    for u := range n {
        for _, a := range g.Out[u] {
            r.AddArc(u, a.To, a.W+h[u]-h[a.To])
        }
    }
    d := make([][]int, n)
    for u := range n {
        d[u] = r.Dijkstra(u)
        for v := range n {
            if d[u][v] < Inf {
                d[u][v] += h[v] - h[u] // undo the reweighting
            }
        }
    }
    return d, true
}
```

第 1 行需要$O(n(n + m))$步；第 3 行中，使用@prop:dst-heap-ops的堆运行$n$次 Dijkstra 算法，每次$O((n + m) \log n)$步。总计 Johnson 算法需要$O(n(n + m) \log n)$步。斐波那契堆［@fredman1987］可将其降到$O(n^2 \log n + nm)$。Go 包的测试在随机图上（部分含负环）检查：从每个顶点出发的 Bellman–Ford 算法、Floyd–Warshall 算法和 Johnson 算法得到相同的表和相同的结论。

::: check chk:gra-all-pairs
1. 在@fig:gra-floyd-warshall中，哪条路径给出$\delta(2, 1) = 2$？
2. 对权值为$-1$的弧$ab$、权值为$-2$的弧$bc$和权值为 4 的弧$ac$，计算$h$和$w_h$。
3. $n$次 Dijkstra 算法何时比 Floyd–Warshall 算法更快？
:::

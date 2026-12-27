---
title: 最短路径与负权弧
---

现在每条弧$(u, v)$都有一个权重$w(u, v)$，即一个可能为负的实数。负权重表示收益：某条路径上的退款，或最终金额多于初始金额的货币交换。一条路径的权重是其所有弧的权重之和。

::: definition def:gra-shortest-weight (最短路径权重)
在带权有向图中，**最短路径权重** $\delta(u, v)$是從 $u$ 到 $v$ 的所有路径权重的下确界。若 $v$ 无法从 $u$ 达到，则其值为 $\infty$；若存在权重任意小的路径，则其值为 $-\infty$。一个**负环**是指权重为负的环。从 $u$ 到 $v$ 权重为 $\delta(u, v)$ 的路径是一条最短路径。
:::

::: lean def:gra-shortest-weight
:::

一条经过负环顶点的路径可以绕负环$k$圈，其权重随着$k$的增长趋于$-\infty$。因此，当一条从$u$到$v$的路径遇到负环时，$\delta(u, v) = -\infty$；否则，$\delta(u, v)$是路径的权重。一条重复顶点的路径包含一个闭合路径，它可分解为若干环路。这些环路与路径相交，因此它们的权重至少为0，去掉闭合路径不会提高路径权重。路径的数目是有限的，所以最小权重必被达到。特别地，最短路径至多有$n - 1$条边。

某条最短路径的一部分仍是最短路径。如果$\delta(s, v)$是有限的，且路径$s = v_0, \dots, v_k = v$的权值为$\delta(s, v)$，那么到达$v_i$的部分的权值为$\delta(s, v_i)$。一条通往$v_i$的更轻路径，加上剩余部分，将构成一条通往$v$的更轻路径。

## 放松

单源$s$算法为每个顶点保存一个$D(v)$的估计值$\delta(s, v)$和一个父指针$P(v)$。算法开始时，令$D(s) = 0$，对每个$v \ne s$令$D(v) = \infty$，所有顶点的父指针为空。之后，算法每次只沿一步更新这些估计值。

::: definition def:gra-relax (放松)
**弧$(u, v)$的松弛操作是：若$D(u) + w(u, v) < D(v)$，则设$D(v) = D(u) + w(u, v)$和$P(v) = u$。**
:::

::: lean def:gra-relax
:::

D1 以与迪杰斯特拉算法（@alg:dijkstra，第5行）相同的方式松弛边。这两个算法仅在松弛的顺序上有所不同。

::: proposition prop:gra-relaxation (松弛的性质) {lean="none: this library has only part 1, not part 2 on relaxing the arcs of a shortest path in order"}
从上述估计开始，任意顺序松弛弧。然后：

1. 每一个有限$D(v)$都是从$s$到$v$的一条路径的权值，因此$D(v) \ge \delta(s, v)$始终成立，一旦$D(v) = \delta(s, v)$发生，它就不会再改变；
2. 不存在从$s$可达的负环，且$s = v_0, v_1, \dots, v_k$是一条最短路径；如果按照此顺序松弛弧$(v_0, v_1), (v_1, v_2), \dots, (v_{k-1}, v_k)$，其间可能还有其他松弛操作，然后在之后松弛$D(v_k) = \delta(s, v_k)$。
:::

::: proof
对于第一个结论，对松弛操作的次数进行归纳。开始时$D(s) = 0$是长度为0的路径的权重。一次松弛操作将$D(v) = D(u) + w(u, v)$设为$u$后接弧$(u, v)$的权重。估计值只会减小，且不会低于$\delta(s, v)$，因此一旦达到$\delta(s, v)$，它就会保持不变。

对于第二个结论，不存在可到达的负环，所以 $\delta(s, s) = 0 = D(s)$，且 $D(s)$保持为 0。在松弛 $(v_{i-1}, v_i)$之后，我们得到 $D(v_i) \le D(v_{i-1}) + w(v_{i-1}, v_i)$。由 $i$的归纳法可知，$D(v_{i-1}) = \delta(s, v_{i-1})$在此时成立，且路径到 $v_i$的部分是最短路径。因此 $D(v_i) \le \delta(s, v_i)$，而第一个结论给出相等关系，该关系随后保持不变。
:::

迪杰斯特拉算法适用于具有$w \ge 0$的有向图。@thm:dijkstra-correct的证明完全适用，只需将边替换为弧。存在负弧时该算法会失效。

::: pitfall pit:gra-dijkstra-negative (戴克斯特拉算法与负边)
取权值为 2 的弧 $sa$，权值为 3 的弧 $sb$，权值为 $-2$ 的弧 $ba$。迪杰斯特拉算法将 $s$ 放入 $F$，然后将 $a$ 与 $D(a) = 2$ 连接，再将 $b$。弧 $ba$ 没有被松弛，因为 $a$ 已经在 $F$ 中。所以 $D(a) = 2$，但 $\delta(s, a) = 1$。规则“在 $F$ 中的顶点是最终顶点”需要权值 $w \ge 0$。给每条权值加上常数 $c$ 并不能帮助：一条包含 $k$ 条弧的路径会增加 $kc$，因此弧数少的路径更受青睐。
:::

## 贝尔曼-福特算法

**贝尔曼-福特算法** 每次迭代都松弛每条边。一条最短路径最多包含 $n - 1$ 条边，第 $i$ 次迭代会松弛其 $i$-条边，因此当不存在负环时，经过 $n - 1$ 次迭代就足够了。如果第 $n$ 次迭代仍能降低估计值，则说明存在负环。

::: algorithm alg:gra-bellman-ford (贝尔曼-福特算法)
一个带权重的有向图和一个顶点 $s$。

1. 设$D(s) = 0$，将$D(v) = \infty$代入$v \ne s$，且无父节点
2. 对于$\mathrm{pass} = 1, 2, \dots, n$：
3. $\quad$ 对每个顶点，$u$ 与 $D(u) < \infty$，松弛每条弧 $(u, v)$
4. $\quad$如果这一轮没有估计值发生改变，则返回$D$和$P$
5. 报告从$s$可以到达一个负环
:::

```go file=examples/D12/graphs/shortest.go region=bellman-ford
func (g *Digraph) BellmanFord(s int) (dist, parent []int, ok bool) {
    n := g.N()
    dist, parent = make([]int, n), make([]int, n)
    for v := range n {
        dist[v], parent[v] = Inf, -1
    }
    dist[s] = 0
    for pass := 1; pass <= n; pass++ {
        changed := false
        for u := range n {
            if dist[u] == Inf {
                continue
            }
            for _, a := range g.Out[u] {
                if dist[u]+a.W < dist[a.To] { // relax the arc (u, a.To)
                    dist[a.To] = dist[u] + a.W
                    parent[a.To] = u
                    changed = true
                }
            }
        }
        if !changed {
            return dist, parent, true
        }
    }
    return dist, parent, false // pass n changed an estimate: a negative cycle
}
```

::: theorem thm:gra-bellman-ford (贝尔曼-福特算法是正确的。) {lean="none: this library has relaxation, but not the passes of the Bellman-Ford algorithm"}
设$G$有$n$个顶点、$m$条弧及权重，设$s$为一个顶点。若从$s$不可达任何负环，则对每一个顶点$v$，@alg:gra-bellman-ford返回$D(v) = \delta(s, v)$，且父节点给出最短路径。若从$s$可达负环，则算法报告该负环。该算法共需$O(n(n + m))$步。
:::

::: proof
一次传递中若没有估计值发生变化，则所有估计值保持不变，因此后续的所有传递也不会产生变化。假设不存在负环。每个$v$到$\delta(s, v) < \infty$的路径，其最短路径最多包含$n - 1$条边。第$i$次传递会松弛所有边，因此该路径中的第$i$条边会在前面边被松弛之后被松弛。由@prop:gra-relaxation可知，$D(v) = \delta(s, v)$在第$n - 1$次传递之后成立。那些$s$无法到达的顶点仍保持$D(v) = \infty = \delta(s, v)$。因此第$n$次传递不会发生任何变化，算法最晚在第$n$次传递结束时返回。此时$D(v) = \delta(s, v)$成立，无论是否提前返回。对于$v \ne s$到$D(v)$有限的情况，最后一次使$D(v)$发生变化的松弛操作给出$D(v) = D(P(v)) + w(P(v), v)$，因此父节点可以追溯一条从$s$出发的最短路径。

现在设经过$v_0, v_1, \dots, v_k = v_0$的回路权值为负，且该回路从$s$可达。假设某一轮没有改变任何估计值。那么，对每条满足$D(u) < \infty$的弧，都有$D(v) \le D(u) + w(u, v)$。由$D(s) = 0$可知，所有$s$可达的顶点都有有限估计值，回路上的顶点也包括在内。把$i = 1, \dots, k$对应的不等式$D(v_i) \le D(v_{i-1}) + w(v_{i-1}, v_i)$相加。两边各自相加，$D$的总和相等，于是$0 \le w(v_0, \dots, v_k) < 0$，产生矛盾。所以每一轮都会改变某个估计值，第 5 行会报告该回路。每一轮都要读取$O(n + m)$中的所有列表，最多进行$n$轮。
:::

@fig:gra-bellman-ford展示了顶点按$s, a, b, c, d$的顺序运行的一次过程。第 1 轮已经用到负弧$ba$，第 3 轮没有任何变化。回路$b, a, c, d, b$的权值为$-3 + 3 - 1 + 2 = 1$，因此不存在负环。

::: figure fig:gra-bellman-ford {fig=d12-gra-bellman-ford width=0.95}
左图：含有源点$s$和权值为$-3$的负弧$ba$的图。右图：按$s, a, b, c, d$的顺序松弛这些列表时，每一轮后的估计值$D$。发生变化的条目用阴影标出。第 3 轮没有任何变化，最后一列是$\delta(s, \cdot)$。最短路径树的弧用强调色表示。
:::

同一轮内弧的顺序只影响速度，不影响正确性。在有向无环图中，按弧尾的拓扑序处理弧只需一轮：这就是@alg:gra-dag-paths，需要$O(n + m)$步。方法`BellmanFord`会提前返回，因此在很多图上所需的轮数远少于$n$。

::: check chk:gra-bellman-ford
1. 在由权值为 2 的弧$sa$、权值为 3 的弧$sb$和权值为$-2$的弧$ba$组成的图上运行@alg:gra-bellman-ford。它要进行多少轮？
2. 在由权值为 1 的弧$ab$和权值为$-2$的弧$ba$组成的图上运行，源点为$a$。它会报告什么？在第几轮之后？
3. 为什么$s$不可达的顶点永远不会参与松弛？
:::

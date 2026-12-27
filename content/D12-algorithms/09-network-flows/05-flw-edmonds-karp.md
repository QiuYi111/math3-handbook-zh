---
title: 埃德蒙兹-卡普算法
---

@prop:flw-ford-fulkerson-integer的上限随流量的值增长，而糟糕的路径选择可能达到这一上限。在@fig:flw-slow中，最大流$2C$需要两次增广，分别沿$s, a, t$和$s, b, t$进行。路径$s, a, b, t$和$s, b, a, t$各自依次具有剩余容量1，因为第二次增广会抵消$ab$上的单位流量。依次取用这些路径需要$2C$次增广。

::: figure fig:flw-slow {fig=d12-flw-slow width=0.95}
一个因路径选择不佳而变慢的网络。弧$sa$、$sb$、$at$和$bt$的容量为$C$，而$ab$的容量为1。左图：路径$s, a, b, t$。右图：路径$s, b, a, t$，它沿$ab$反向走。每条路径都使流的值增加1，因此依次取用它们需要$2C$次增广。
:::

对于$C = 10^9$，用30位二进制表示时，该方法要进行二十亿次增广。所以福特-富尔克森方法的运行时间不能用输入规模的多项式来界定。J. 埃德蒙兹和R. M. 卡普提出了两条规则来解决这个问题[@edmonds1972]。第一条规则选取剩余容量最大的路径，并用@exr:flw-edmonds-karp-paper处理它。第二条规则是本节的主题。

## 最短增广路径

**埃德蒙兹-卡普算法**是福特-富尔克森方法的一种，其中每条增广路径的弧数最少。广度优先搜索可以找到这样的路径（@alg:bfs，@thm:bfs-distance）。

::: algorithm alg:flw-edmonds-karp (埃德蒙兹-卡普算法)
输入：流网络$N$，含源点$s$和汇点$t$。

1. 对所有数对置$f(u, v) = 0$
2. 循环：
3. $\quad$ 在 $N_f$ 中从 $s$ 出发运行广度优先搜索，并为到达的每个顶点记录到达它的弧
4. $\quad$ 若未到达 $t$，则返回 $f$
5. $\quad$ 从 $t$ 沿记录的弧回溯到 $s$；这得到一条从 $s$ 到 $t$ 的最短路径 $P$
6. $\quad$ 沿 $P$ 增广 $f$，增量为它的剩余容量 $\delta$
:::

Go 函数`ShortestAugment`执行循环的一次迭代。搜索一到达`t`就停止。数组`parent`保存首次到达每个顶点的弧。从`t`开始的两条回溯路径求出$\delta$并将它推送。

```go file=examples/D12/flow/edmondskarp.go region=edmonds-karp
parent := make([]int, g.N()) // the arc by which the search first reached each vertex
for i := range parent {
    parent[i] = -1
}
reached := make([]bool, g.N())
reached[s] = true
queue := []int{s}
for len(queue) > 0 && !reached[t] { // breadth-first search in the residual network
    u := queue[0]
    queue = queue[1:]
    for _, i := range g.Out[u] {
        if a := g.Arcs[i]; a.Cap > a.Flow && !reached[a.To] {
            reached[a.To] = true
            parent[a.To] = i
            queue = append(queue, a.To)
        }
    }
}
if !reached[t] {
    return 0
}
d := math.MaxInt // the residual capacity of the path
for v := t; v != s; v = g.Arcs[parent[v]].From {
    d = min(d, g.residual(parent[v]))
}
for v := t; v != s; v = g.Arcs[parent[v]].From {
    g.push(parent[v], d)
}
return d
```

在@fig:flw-slow的网络中，该算法选取路径$s, a, t$和$s, b, t$，每条有两条弧，两次增广后停止。测试`TestSlowNetwork`在$C = 1000$时检验这一点。

## 距离永远不会减少

设$d_f(v)$为$N_f$中从$s$到$v$的距离，即路径的最少弧数；若$s$不能到达$v$，则$d_f(v) = \infty$。本分析基于一个引理。

::: lemma lem:flw-distances (距离永远不会减少) {lean="none: the statement uses the shortest augmenting paths of the Edmonds-Karp algorithm, which this library has not stated yet"}
设 $f'$ 是从流 $f$ 出发，对 @alg:flw-edmonds-karp 进行一次增广后的流，那么 $d_{f'}(v) \ge d_f(v)$ 对每个顶点 $v$ 成立。
:::

::: proof
假设不是。在满足$d_{f'}(v) < d_f(v)$的顶点$v$中，选一个$d_{f'}(v)$最小的。则$v \ne s$，因为$d_{f'}(s) = d_f(s) = 0$。设$u$为$N_{f'}$中从$s$到$v$的最短路径上$v$前面的顶点。则$d_{f'}(u) = d_{f'}(v) - 1$，并且由$v$的选择，$d_{f'}(u) \ge d_f(u)$。分两种情况。

如果$(u, v)$是$N_f$的一段弧，则$d_f(v) \le d_f(u) + 1 \le d_{f'}(u) + 1 = d_{f'}(v)$。这与$v$的选择相矛盾。

如果$(u, v)$不是$N_f$的弧，则$c_f(u, v) = 0 < c_{f'}(u, v)$。由@prop:flw-augment可知，$(u, v)$的剩余容量增长时，$(v, u)$必须在增广路径上。该路径是$N_f$中的最短路径，所以$d_f(u) = d_f(v) + 1$。于是$d_f(v) = d_f(u) - 1 \le d_{f'}(u) - 1 = d_{f'}(v) - 2$。这又与$v$的选择矛盾。
:::

@fig:flw-distances是一个有八个顶点、十五条弧的网络中距离的变化。五条增广路径分别有1、2、2、3和6条弧。每个顶点的距离保持不变或增大。最后一次增广后，从$s$出发的所有弧都已满，因此$s$无法到达任何其他顶点。

::: figure fig:flw-distances {fig=d12-flw-distances width=0.95}
在一个有八个顶点、十五条弧的网络中，每次@alg:flw-edmonds-karp增广之前及最后一次增广之后，残差网络中每个顶点到$s$的距离。$t$的距离以强调色标出，依次为$1, 2, 2, 3, 6$，之后$t$无法到达。没有折线下降。最终流的值为8。
:::

## 增广的次数

路$P$的一条弧$(u, v)$是关键的，如果它的残量容量等于$\delta$，即$P$的残量容量。每条增广路至少有一条关键弧，由@prop:flw-augment可知，增广后这些关键弧的残量容量为 0。于是它们离开残量网络。

::: theorem thm:flw-edmonds-karp (埃德蒙兹和卡普) {lean="none: the proof needs the distances in the residual network, which this library has not stated yet"}
对于任意实数容量，@alg:flw-edmonds-karp在最多$nm$次增广后停止，并返回一个最大流。如果每个顶点都位于一条弧上，则其运行时间为$O(nm^2)$步。
:::

::: proof
每条增广路径使用满足下列条件的数对$(u, v)$：$(u, v)$或$(v, u)$是$N$的弧；这样的数对至多有$2m$个。我们证明，每个数对至多$n/2$次成为关键。

设$(u, v)$在从$f$出发的增广中是关键的。该路径是最短路径，所以$d_f(v) = d_f(u) + 1$。此次增广后，$(u, v)$不在残差网络中。它只有在后来的流$g$出发的增广使用$(v, u)$时才会重新出现，此时$d_g(u) = d_g(v) + 1$。由@lem:flw-distances可知$d_g(v) \ge d_f(v)$，所以
$$d_g(u) = d_g(v) + 1 \ge d_f(v) + 1 = d_f(u) + 2.$$
因此，在$(u, v)$两次成为关键之间，$u$的距离至少增加2。当$(u, v)$是关键时，$u$位于从$s$到$t$的路径上，且$u \ne t$，所以$0 \le d(u) \le n - 2$。因此，$(u, v)$至多成为关键$(n - 2)/2 + 1 = n/2$次。

每次增广都有一个关键数对，所以至多有$2m \cdot n/2 = nm$次增广。随后循环停止，$N_f$中没有从$s$到$t$的路径。由@thm:flw-max-flow-min-cut可知，该流是最大流。循环的每一轮包括一次搜索和一次沿路径的遍历，需$O(n + m) = O(m)$步。总计为$O(nm^2)$。
:::

该界限对无理容量也成立，因为证明中从未用到整数。测试在500个随机网络上检验界限$nm$，而`TestDistancesGrow`检验@lem:flw-distances。实际上，增广次数远低于该界限（@exr:flw-random-compute）。

## 更快的算法

1970年，Y. 迪尼茨找到了更好利用距离的方法[@dinitz2006]。固定残差网络的距离$d$，只保留$N_f$中满足$d(v) = d(u) + 1$的弧$(u, v)$。这些弧构成分层图。从$s$到$t$在$N_f$中的每条最短路径都是分层图中的一条路径。阻塞流是分层图中的一个流，它使分层图中从$s$到$t$的每条路径至少有一条弧被填满。

::: algorithm alg:flw-dinitz (迪尼茨算法)
输入：流网络$N$，含源点$s$和汇点$t$。

1. 对所有数对置$f(u, v) = 0$
2. 当$N_f$中有从$s$到$t$的路径时：
3. $\quad$ 用广度优先搜索计算 $N_f$ 中从 $s$ 出发的距离 $d$
4. $\quad$ 当分层图中有从 $s$ 到 $t$ 且不含满弧的路径时：
5. $\quad\quad$ 沿这样的一条路径，按其剩余容量增广 $f$
6. 返回 $f$
:::

外层循环的一轮称为一个阶段。内层循环逐条路径地构建阻塞流。它的搜索不会回到已经发现无用的弧。在 Go 中，`next[u]`是`u`的列表中第一条可能仍通向`t`的弧。当从`u`沿某条弧的搜索失败时，该弧在本阶段余下时间里是无用的，`next[u]`会移过它。

```go file=examples/D12/flow/dinitz.go region=dinitz
if u == t {
    return limit
}
for ; next[u] < len(g.Out[u]); next[u]++ {
    i := g.Out[u][next[u]]
    a := g.Arcs[i]
    if r := a.Cap - a.Flow; r > 0 && level[a.To] == level[u]+1 { // an arc of the level graph
        if d := g.blocking(a.To, t, min(limit, r), level, next); d > 0 {
            g.push(i, d)
            return d
        }
    }
}
return 0 // no path from u: later searches skip u
```

阶段中的每条路径会填满分层图中的一条弧。这样的弧在本阶段内不会恢复，因为没有路径会使用从某层指向更低层的弧。所以一个阶段至多找到$2m$条路径。每条路径需$O(n)$步，再加上移动指针`next`的步数，这些步数每阶段合计为$O(m)$。所以一个阶段需$O(nm)$步。一个阶段之后，$N_f$中从$s$到$t$的每条路径都比之前更长，所以$d_f(t)$增大，至多有$n - 1$个阶段（@exr:flw-dinitz-paper）。总共需$O(n^2 m)$步。

其他方法根本不用路径。A. V. Goldberg 和 R. E. Tarjan 的推-重标方法维持一个预流，其中顶点接收的流量可能多于发出的流量[@goldberg1988]。它沿弧把多余流量推向标签较低的顶点，并在顶点无法推送时提高其标签。其最简单形式需$O(n^2 m)$步，配合好的数据结构则为$O(nm \log(n^2/m))$。2022年，L. Chen、R. Kyng、Y. P. Liu、R. Peng、M. Probst Gutenberg 和 S. Sachdeva 提出了一个针对多项式大小的整数容量的算法，运行时间为$m^{1 + o(1)}$[@chen2022]。它使用连续优化中的方法，也能求出最小费用流。

::: check chk:flw-edmonds-karp
1. 在@fig:flw-opening中，从零流开始。@alg:flw-edmonds-karp的第一条路径有多少条弧？这个长度的路径有哪些？
2. 在@fig:flw-slow中取$C = 5$时，迪尼茨算法进行多少次增广？经过多少个阶段？
3. 证明@alg:flw-edmonds-karp中连续至多$2m$次增广不会改变$t$的距离。
:::

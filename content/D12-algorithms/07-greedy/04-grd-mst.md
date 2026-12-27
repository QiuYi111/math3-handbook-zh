---
title: 再看最小生成树
---

## 割和环的两个性质

D1 用两种贪心方法，为一个含$n$个顶点、$m$条边的连通加权图$G = (V, E)$找到了最小生成树。克鲁斯卡尔算法（@alg:kruskal）从最轻的边开始取边，保留每一条不形成环的边。普里姆算法（@alg:prim）从一个顶点开始生长出一棵树，每次加入离开这棵树的最轻的边。两者都依赖于割性质（@thm:cut-property）。取一个边集，它包含于某棵最小生成树，且不跨越集合$S$的割。那么可以把这个割中最轻的一条边加入其中。D1 中割性质的证明是一个交换论证。第二个性质与它互为镜像。它指出哪些边永远不需要。

::: proposition prop:grd-cycle-property (环性质) {lean="none: this library has no minimum spanning trees yet"}
设$C$是$G$中的一个环，设$e$是$C$的一条边，且比$C$中其他每条边都重。那么没有最小生成树包含$e$。
:::

::: proof
设$T$是一棵包含$e = uv$的生成树。从$T$中删去$e$，得到两棵树，其顶点集分别为$S \ni u$和$V \setminus S \ni v$。路径$C - e$从$u$到$v$，所以它有一条边$e'$在$S$的割中。那么$T - e + e'$是连通的，并有$n - 1$条边，所以它是一棵生成树。它的权为$w(T) - w(e) + w(e') < w(T)$。所以$T$不是最小生成树。
:::

环性质给出第三种贪心算法，它与克鲁斯卡尔算法相反：从最重的边开始，逐条取边，并删去每一条不会使图断开的边。当权重互不相同时，这两个性质还表明这棵树是唯一的。

::: proposition prop:grd-mst-unique (权重互不相同时只有一棵树) {lean="none: this library has no minimum spanning trees yet"}
如果$G$中边的权重互不相同，则$G$有且仅有一个最小生成树。
:::

::: proof
设$T$和$T'$为两个不同的最小生成树，设$e$是属于其中一个但不属于两个的最轻边。说$e \in T \setminus T'$。那么$T' + e$包含一个经过$C$到$e$的环。环$C$不在$T$内部，因此它有一条边$e' \notin T$，且$e' \in T' \setminus T$。由$e$的选择及边权的互异性，得$w(e') > w(e)$。所以$T' + e - e'$是一个比$T'$更轻的生成树，矛盾。
:::

相等的权重可以区分开而不改变问题：权重相等时，按边的编号比较。对这种顺序最小的树，对原权重也是最小的。函数`lighter`就是这样做的。

## 博鲁夫卡算法

最古老的最小生成树算法出自1926年[@boruvka1926]。O. 博鲁夫卡为摩拉维亚的一处电网设计了它。该算法分阶段进行。在每个阶段，目前建成的森林中每个连通分量都选出自己最轻的出边，然后一次性加入所有这些边。

::: algorithm alg:grd-boruvka (博鲁夫卡算法)
输入：顶点为$1, \dots, n$的连通图，各边权重互不相同。

1. 置$F = \emptyset$，使每个顶点都是$(V, F)$的一个连通分量
2. 当$(V, F)$的连通分量多于一个时：
3. $\quad$对每个连通分量$K$，设$e_K$是最轻的边，其一端在$K$内，另一端在$K$外
4. $\quad$把所有边$e_K$加入$F$
5. 返回 $F$
:::

函数`Boruvka`把各连通分量保存在第5章的并查集结构中。遍历一遍所有边，就能找出每个根的最轻出边。然后调用`Union`（@alg:dsu-union）加入每条边，如果一条边被两个分量同时选中，就跳过一次。

```go file=examples/D12/greedy/boruvka.go region=boruvka
for {
    best := make([]int, n) // the lightest edge that leaves each component, or -1
    for i := range best {
        best[i] = -1
    }
    for i, ed := range e {
        r, s := f.Find(ed.U), f.Find(ed.V)
        if r == s {
            continue
        }
        for _, c := range []int{r, s} {
            if best[c] < 0 || lighter(e, i, best[c]) {
                best[c] = i
            }
        }
    }
    added := false
    for c := range n {
        if i := best[c]; i >= 0 && f.Union(e[i].U, e[i].V) { // skip an edge chosen twice
            tree = append(tree, e[i])
            total += e[i].W
            added = true
        }
    }
    if !added {
        break
    }
    phases++
}
```

::: theorem thm:grd-boruvka (博鲁夫卡算法) {lean="none: the proof needs minimum spanning trees and the cut property, which this library has not stated yet"}
对于各边权重互不相同的连通图，@alg:grd-boruvka返回最小生成树。每个阶段至少使连通分量数减半，所以至多有$\lfloor \log_2 n \rfloor$个阶段，算法在$O(m \log n)$步内运行结束。
:::

::: proof
设$T$是最小生成树，由@prop:grd-mst-unique可知它是唯一的。在某个阶段中，边$e_K$是$K$的割中最轻的边。假设阶段开始时$F \subseteq T$成立。对集合$F$和集合$K$应用@thm:cut-property，这个割中没有$F$的边。它给出一棵包含$F \cup \{e_K\}$的最小生成树，而这棵树就是$T$。所以该阶段加入的每条边都在$T$中。由归纳法，$F \subseteq T$始终成立。特别地，同一阶段的边不会构成环，并且在阶段结束时$F$是$T$内的一棵生成树，所以$F = T$。

在一个阶段中，每个连通分量都向另一个连通分量加一条边。所以新森林的每个连通分量至少合并了两个旧分量，连通分量数$k$至多为$k / 2$。经过$j$个阶段后，剩下的分量至多为$n / 2^j$个。最后一个阶段开始时至少有2个分量，所以阶段数$p$满足$2 \le n / 2^{p-1}$，从而$p \le \log_2 n$。一个阶段要把每条边读一遍，并执行$O(m)$次`Find`和`Union`的调用。使用路径压缩和按大小合并时，这些调用共需$O(m \, \alpha(n))$步（@thm:dsu-alpha）。这给出$O(m \, \alpha(n) \log n)$步。要是每个阶段后按连通分量给顶点重新编号，并使用普通数组，那么一个阶段需要$O(n + m)$步。对于连通图有$n \le m + 1$，所以这个界是$O(m \log n)$。
:::

@fig:grd-boruvka展示了一个有十二个顶点的运行示例。第一阶段加入八条边，剩下四个连通分量。第二阶段加入两条边，第三阶段加入一条。

::: figure fig:grd-boruvka {fig=d12-grd-boruvka width=0.95}
博鲁夫卡算法在含十二个顶点、23条边、边权为1到23的图上运行。第一阶段加入八条边$1, 2, 3, 4, 5, 6, 7, 13$，剩下四个连通分量。第二阶段加入边9和边10，第三阶段加入边12。虚线边不在树中。
:::

这个算法有两个长处。各连通分量独立地选边，所以并行计算机可以很快地运行一个阶段。而且一个阶段会使图变小，这使得博鲁夫卡阶段成为已知最快算法的一部分。卡格尔、克莱因和塔扬的随机算法期望运行时间为$O(m)$，它把博鲁夫卡阶段与边的随机抽样交替进行 [@karger1995]。

::: check chk:grd-mst
1. 在边为$ab, bc, ca, cd$、权重依次为$1, 3, 2, 4$的图中，依据@prop:grd-cycle-property，哪条边不在任何最小生成树中？
2. 在路径 $1, 2, 3, 4, 5$上运行 @alg:grd-boruvka，边权为 $2, 1, 4, 3$。需要多少个阶段？
3. 给出一个边权相等的图，使它可以有两棵最小生成树。
:::

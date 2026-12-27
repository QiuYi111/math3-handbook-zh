---
title: 回顾有向图
---

第一章用顶点和弧定义了有向图$D$（@def:kcon-directed-graph）。一条弧$uv$从它的尾$u$指向它的头$v$，并且$D$可能同时有弧$uv$和弧$vu$。出度$\deg^{+}(v)$统计从$v$出发的弧的条数，入度$\deg^{-}(v)$统计进入$v$的弧的条数。本节介绍途径和环，并把不含环的有向图的顶点排成顺序。

## 途径、路径和环

从$v_0$到$v_k$的一条有向途径是顶点序列$v_0, v_1, \dots, v_k$，其中每一条$v_{i-1}v_i$都是一条弧。它的长度是$k$，即弧的条数。如果它的顶点互不相同，它是有向路径。如果$k \ge 2$、$v_k = v_0$，并且顶点$v_0, \dots, v_{k-1}$互不相同，它是有向环。所以两条弧$uv$和$vu$构成一个长度为2的有向环。如果$D$有一条从$u$到$v$的有向路径，我们就说$u$可以到达$v$。每个顶点都能到达自己。

从$u$到$v$的有向途径包含一条从$u$到$v$的有向路径：删去同一顶点两次出现之间的一段，并重复这样做。同样地，任何长度为正的闭有向途径都包含一个有向环。

第一章的手拉手引理（@eq:kcon-directed-handshake）有一种局部形式。对于顶点集合$X$，设$a^{+}(X)$为尾在$X$中、头在$X$外的弧的条数。设$a^{-}(X)$为头在$X$中、尾在$X$外的弧的条数。

::: proposition prop:dig-degree-sum (度数和)
设$D$是有$m$条弧的有向图。那么$\sum_{v} \deg^{+}(v) = \sum_{v} \deg^{-}(v) = m$。此外，对于每个顶点集合$X$，
$$ \sum_{v \in X} \bigl(\deg^{+}(v) - \deg^{-}(v)\bigr) = a^{+}(X) - a^{-}(X) . $$ {#eq:dig-degree-sum}
:::

::: proof
每条弧使它尾点的出度加1，使它头点的入度加1，所以两个总和都是$m$。在@eq:dig-degree-sum中，两端都在$X$的弧对左边贡献$1 - 1 = 0$。离开$X$的弧贡献1，进入$X$的弧贡献$-1$，两端都不在$X$的弧贡献为0。
:::

::: lean prop:dig-degree-sum
:::

## 有向无环图

::: definition def:dig-topological-order (有向无环图和拓扑序)
一个**有向无环图**是不含有向环的有向图。有向图的**拓扑序**$D$是其顶点的一种顺序$v_1, v_2, \dots, v_n$，使得每条弧都指向前进方向：对于每条弧$v_i v_j$，都有$i < j$。
:::

::: lean def:dig-topological-order
:::

如果一个顶点的入度为0，就称它为[源点]{.idx}；出度为0的顶点称为[汇点]{.idx}。在拓扑序中，第一个顶点是源点，最后一个是汇点。

::: theorem thm:dig-topological-order (拓扑序) {lean="none: this library has only that a graph with a topological order is acyclic, not the converse"}
一个有向图具有拓扑序当且仅当它是无环的。
:::

::: proof
设$v_1, \dots, v_n$是一个拓扑序。沿有向环走，每过一条边，顶点的编号都增大，所以无法回到起点。因此$D$没有环。

反过来，设$D$没有环，且有$n \ge 1$个顶点。首先，$D$有一个源点。取一条最长的有向路径$P$，它的第一个顶点是$u$。若有一条弧$wu$，使$w$在$P$上，就会形成一个有向环；若有一条弧$wu$，使$w$不在$P$上，就会得到一条更长的路径。所以没有弧进入$u$。现在对$n$进行归纳。把源点$u$排在最前面。图$D - u$没有环，由归纳法它有拓扑序，我们把它排在$u$之后。从$u$出发的每条弧都离开$u$，所以都是向前的。
:::

这个证明是一个算法。它反复移除一个源点，且恰好在图中存在有向环时失败。A. B. 卡恩于1962年为大型项目的网络给出了该算法[@kahn1962]。

::: algorithm alg:dig-topological (按源点求拓扑序)
输入：一个有向图$D$。

1. 为每个顶点 $v$ 计算 $\deg^{-}(v)$，并令 $R$ 为源点的集合。
2. 而$R$非空：从$R$中取出一个顶点$v$，把$v$放在序列的下一位。对每条弧$vw$，把$\deg^{-}(w)$减 1，若它变为 0，则把$w$加入$R$
3. 如果顺序包含全部$n$个顶点，就返回它；否则$D$中有环
:::

每条弧只检查一次，所以该算法的运行时间与$n + m$成正比。在`examples/D3/digraph`中，函数`Topological`把$R$维护为一个栈：

```go file=examples/D3/digraph/digraph.go region=topological
indeg := make([]int, n)
for _, heads := range out {
    for _, w := range heads {
        indeg[w]++
    }
}
var ready []int // the vertices that no arc enters from the vertices not yet in the order
for v := range n {
    if indeg[v] == 0 {
        ready = append(ready, v)
    }
}
for len(ready) > 0 {
    v := ready[len(ready)-1]
    ready = ready[:len(ready)-1]
    order = append(order, v)
    for _, w := range out[v] { // remove v and its arcs
        indeg[w]--
        if indeg[w] == 0 {
            ready = append(ready, w)
        }
    }
}
```

有向无环图描述依赖关系。在一门课程中，顶点是各个主题，弧$uv$表示主题$v$使用了主题$u$。拓扑序是一种教学顺序。形式证明库（如 F4）具有相同的结构：每个引理指向使用它的结果，证明检查器按照拓扑序读取引理。@fig:dig-topological以分层的方式绘制有向无环图。一个顶点的层是终止于该顶点的最长有向路径上的顶点数，因此每条弧都指向更高一层。

::: figure fig:dig-topological {fig=d3-dig-topological width=0.75}
一个有八个顶点的有向无环图，从左到右分为四层绘制。每条弧都指向更靠后的层，因此把各层依次排列得到的任何顺序都是拓扑序。顶点下方的数字给出了这样一个顺序。
:::

有向无环图通常具有许多拓扑序。它恰好有一个拓扑序当且仅当存在一条经过所有顶点的有向路径（@exr:dig-topological-count）。

::: check chk:dig-basics
1. 顶点是 $1, \dots, 4$，弧是 $12$、$13$、$24$ 和 $34$。列出所有拓扑序。
2. 用@eq:dig-degree-sum证明：在有向图中，若每个顶点都满足$\deg^{+}(v) = \deg^{-}(v)$，则对每个集合$X$，离开它的弧数与进入它的弧数相等。
3. 为什么一个至少包含一个顶点的有向无环图存在一个汇点？
:::

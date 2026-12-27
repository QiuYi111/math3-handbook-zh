---
title: 最小生成树
---

回到本章开头的城镇和电缆。每条可能的电缆都有一个价格，我们要找连接所有城镇的最便宜网络。本节说明：贪心地选最便宜且不造成麻烦的边，总能得到最便宜的网络。

## 问题

一个[加权图]{.idx}是图$G$，它的每条边$e$都有一个数$w(e)$，称为边$e$的权重。子图$H$的权重是它所有边权重之和$w(H)$。

::: definition def:minimum-spanning-tree (最小生成树)
连通加权图$G$的**最小生成树**是$G$的一棵生成树$T$，它在$G$的所有生成树中权重$w(T)$最小。
:::

::: lean def:minimum-spanning-tree
:::

一个连通图有有限多个生成树，因此存在最小生成树。当权重相等时，可能有多个最小生成树。权重可以为负数，且以下内容并不需要权重为正。

对于顶点集的子集$S$，若$S \ne \emptyset$且$S \ne V$，则$S$的[割]{.idx}是指一个端点在$S$内、另一个端点在$S$外的所有边组成的集合。一棵生成树必须包含每个割中的一条边：树中从$S$的一个顶点到$S$外顶点的路径，必定在某条边处离开$S$。

::: theorem thm:cut-property (割性质)
设$G$是连通加权图，$F$是边集，它包含在某个最小生成树中。设$S$是顶点集，满足$S \ne \emptyset$且$S \ne V$，并且$F$中没有边在$S$的割中。若$e$是$S$的割中权重最小的边，则$F \cup \{e\}$包含在某个最小生成树中。
:::

::: proof
设$T$是包含$F$的最小生成树。若$e \in T$，就证完了。否则，设$e = uv$，其中$u \in S$。由@prop:tree-exchange，$e$与$T$中从$u$到$v$的路径构成一个环。这条路径从$S$出发，在$S$外结束，所以它有一条边$f$在$S$的割中。于是$T' = T + e - f$是生成树，且$w(T') = w(T) + w(e) - w(f) \le w(T)$，因为$e$是割中权重最小的边。所以$T'$也是最小生成树。它包含$e$，也包含$F$，因为$f$在割中，而$F$中没有边在割中。
:::

::: lean thm:cut-property
:::

当$F = \emptyset$时，定理表明：任意割的最轻边都在某个最小生成树中。@fig:cut-property展示了一个割，它的最轻边比图中许多边都重。证明过程还说明：如果$e$是该割唯一的最轻边，则对于不包含$e$的每个$T$，都有$w(T') < w(T)$，所以每棵最小生成树都包含$e$。

::: figure fig:cut-property {fig=d1-cut-property width=0.5}
$S = \{c, f\}$的割由四条深色且有颜色的边组成。权重为7的有色边$ac$是其中最轻的，所以它在每棵最小生成树中。图中有六条边比7轻，但它们都不在这个割中。
:::

## 克鲁斯卡尔算法

克鲁斯卡尔算法按权重从小到大查看边：若一条边与已选的边不构成环，就选它。

::: algorithm alg:kruskal (克鲁斯卡尔算法)
1. 将边排序，使得 $w(e_1) \le w(e_2) \le \dots \le w(e_m)$；设置 $F = \emptyset$
2. 对于$i = 1, \dots, m$：
3. $\quad$ 如果 $e_i$ 的端点位于图 $(V, F)$ 的不同连通分量中：
4. $\quad\quad$把$e_i$加入$F$
5. 返回 $F$
:::

::: lean alg:kruskal
:::

@fig:kruskal-steps展示了运行过程。算法依次取权重为1、2、3、4、5的边，拒收6，因为$b$和$d$已经连通，再取7，并拒收其余所有边。这棵树的权重是$1 + 2 + 3 + 4 + 5 + 7 = 22$。

::: figure fig:kruskal-steps {fig=d1-kruskal-steps width=1.0}
克鲁斯卡尔算法的四幅图。已选的边有颜色，拒收的边画成虚线，尚未查看的边为灰色。每条被拒收的边，其两端都位于目前森林的同一棵树中。
:::

::: theorem thm:kruskal-correct (克鲁斯卡尔算法是正确的)
对于连通加权图$G$，克鲁斯卡尔算法返回一棵最小生成树。
:::

::: proof
我们证明：每一步之后，$F$都包含在某个最小生成树中。开始时就成立，此时$F = \emptyset$。假设算法取$e_i = uv$之前成立。设$S$为$u$在$(V, F)$中的连通分量所含的顶点集。$F$中没有边在$S$的割中，而$e_i$在，因为$v \notin S$。每个满足$j < i$的$e_j$，要么已被选取，因而在$F$中；要么被拒收，此时它的两端当时在森林的同一分量中。分量只会变大，所以被拒收边的两端仍在同一分量中，并且该边不在$S$的割中。因此割中每条边都是某个满足$j \ge i$的$e_j$，而$e_i$是最轻的一条。由@thm:cut-property，$F \cup \{e_i\}$包含在某个最小生成树中。

最后，$F$包含在最小生成树$T$中。假设$F \ne T$。则$(V, F)$是森林，边数少于$n - 1$，由@prop:tree-forest-edges可知它至少有两个分量。因为$G$连通，$G$中有边连接其中两个分量。算法查看这条边时，它的两端已分别处于两个不同的分量中。当时这两个分量比现在的分量小，所以算法取了这条边。这是矛盾，所以$F = T$。
:::

::: lean thm:kruskal-correct
:::

## 并查集

@alg:kruskal的第3步问：两个顶点是否在目前所建森林的同一分量中。这个问题不一定要靠搜索来回答。[并查集]{.idx}结构维护$V$的一个划分，划分为若干块，有两个操作：$\mathrm{Find}(x)$返回$x$所在块的名称，$\mathrm{Union}(x, y)$合并$x$和$y$所在的块。第3步问是否$\mathrm{Find}(u) \ne \mathrm{Find}(v)$，第4步调用$\mathrm{Union}(u, v)$。

::: algorithm alg:union-find (带按大小合并与路径压缩的并查集)
1. 每块是一棵有根树；每个元素$x$存储$\mathrm{parent}(x)$，根满足$\mathrm{parent}(r) = r$
2. $\mathrm{Find}(x)$：从$x$沿父节点走到根$r$；然后对路径上的每个$y$设置$\mathrm{parent}(y) = r$；返回$r$
3. $\mathrm{Union}(x, y)$：找出根$r$和$s$；若$r \ne s$，就把较小树的根挂到另一个根下面
:::

::: lean alg:union-find
:::

$x$所在的块以其树的根命名。第2步中重新设置父节点称为[路径压缩]{.idx}，如@fig:union-find所示。`examples/D1/mst`中的函数`Find`和`Union`执行这些步骤：

```go file=examples/D1/mst/mst.go region=unionfind

// Find returns the root of the tree of x, and hangs each vertex on the way directly below the root.
func (uf *UnionFind) Find(x int) int {
    root := x
    for uf.parent[root] != root {
        root = uf.parent[root]
    }
    for uf.parent[x] != root { // path compression
        next := uf.parent[x]
        uf.parent[x] = root
        x = next
    }
    return root
}

// Union joins the blocks of x and y, and reports whether they were different blocks.
func (uf *UnionFind) Union(x, y int) bool {
    rx, ry := uf.Find(x), uf.Find(y)
    if rx == ry {
        return false
    }
    if uf.size[rx] < uf.size[ry] { // the smaller tree goes below the root of the larger
        rx, ry = ry, rx
    }
    uf.parent[ry] = rx
    uf.size[rx] += uf.size[ry]
    return true
}

```

::: figure fig:union-find {fig=d1-union-find width=0.7}
并查集的树状结构。左图：$\mathrm{Find}(5)$沿有色路径爬升至根节点1。右图：操作之后，该路径上的所有元素直接指向根节点，此后任意一个元素的$\mathrm{Find}$只需一步即可完成。
:::

::: proposition prop:tree-union-size (按大小合并使树保持扁平)
按大小合并时，每棵高度为$h$的树至少有$2^h$个元素。因此$\mathrm{Find}$向上最多走$\log_2 n$步。
:::

::: proof
我们对并操作的次数进行归纳，路径压缩只会降低树的高度。初始时，每棵树的高度为 0，包含 1 个元素。一次并操作将较小树的根 $s$（大小为 $b$，高度为 $h_s$）挂在另一棵树的根 $r$（大小为 $a \ge b$）之下。新树的高度至多是 $h_r$ 和 $h_s + 1$ 中的较大值。新树有 $a + b \ge 2b \ge 2 \cdot 2^{h_s}$ 个元素，也至少有 $2^{h_r}$ 个元素。因此，对于其新的高度 $h$，它至少有 $2^{h}$ 个元素。一棵树最多有 $n$ 个元素，所以 $2^h \le n$。
:::

::: lean prop:tree-union-size
:::

加上路径压缩后，塔贾恩证明了对$n$个元素执行$k$次操作所需时间与$k \, \alpha(n)$成正比，其中$\alpha$增长得如此缓慢，以至于对于计算机中能容纳的任意$n$，都有$\alpha(n) \le 4$[@tarjan1975]。排序边的开销大于其余部分，因此克鲁斯卡尔算法的时间复杂度为$m \log m$。函数`Kruskal`对`examples/D1/mst`进行排序，然后执行如下操作：

```go file=examples/D1/mst/mst.go region=kruskal
uf := NewUnionFind(n)
var tree []Edge
total := 0.0
for _, e := range sorted { // the edges by increasing weight
    if uf.Union(e.U, e.V) { // the ends lie in different trees: take e
        tree = append(tree, e)
        total += e.W
    }
}
```

## 普里姆算法

普里姆算法从一个起始顶点开始生长一棵树。每一步，它添加一条从树中伸出、连接到树外的最轻的边。

::: algorithm alg:prim (普里姆算法)
1. 设定$S = \{s\}$和$F = \emptyset$
2. 当$S \ne V$时：
3. $\quad$设$e = uv$为割$S$中权值最小的边，且$u \in S$。
4. $\quad$将$e$加入$F$，并将$v$加入$S$。
5. 返回 $F$
:::

::: lean alg:prim
:::

普里姆算法同样正确，理由相同。在每一步之前，$F$是一棵顶点集为$S$的树，因此$F$中的任何一条边都不在$S$的割中，且@thm:cut-property对所选的边适用。在@fig:kruskal-steps的图中，从$s = a$出发，它依次取$ad$、$de$、$eg$、$ab$、$ac$和$cf$，是同一棵树，只是顺序不同。一个[堆]{.idx}保存着离开树的边，并能快速给出最轻的一条。函数`Prim`在某条边的一个端点加入树时，将该边放入堆中。如果一条边从堆中取出时两个端点都已在树中，就跳过它：

```go file=examples/D1/mst/mst.go region=prim
in := make([]bool, n) // in[v]: v is a vertex of the tree
h := &edgeHeap{}
add := func(v int) {
    in[v] = true
    for _, e := range adj[v] {
        if !in[e.V] {
            heap.Push(h, e)
        }
    }
}
var tree []Edge
total := 0.0
add(0)
for h.Len() > 0 {
    e := heap.Pop(h).(Edge) // the lightest edge in the heap
    if in[e.V] {            // both ends are in the tree by now
        continue
    }
    tree = append(tree, e)
    total += e.W
    add(e.V)
}
```

每条边最多进入堆一次，且每个堆操作的时间与$\log m$成正比，因此普里姆算法的运行时间也与$m \log m$成正比。

::: pitfall pit:tree-mst-paths (最小生成树不给出最短路径)
在最小生成树中，两个城镇之间的路径可能比图中的最短路径长得多。在所有权值为 1 的$C_n$中，一棵最小生成树是一条路径，路径两端相邻的两个顶点在树中相距$n - 1$步，但在图中只相距 1 步。最小生成树最小化的是总权值，而不是距离。
:::

::: check chk:tree-mst
1. 在@fig:kruskal-steps的图中，哪些边属于每一个最小生成树？对一个只有一个顶点的集合$S$使用割性质。
2. 对同一个图从$g$运行普里姆算法。它依次选取边的顺序是怎样的？
3. 证明：如果所有边的权值都不同，那么最小生成树是唯一的。
:::

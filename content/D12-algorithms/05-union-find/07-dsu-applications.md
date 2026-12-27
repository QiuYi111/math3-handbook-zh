---
title: 应用
---

## 克鲁斯卡尔算法

克鲁斯卡尔算法（@alg:kruskal）对$n$个顶点的图的$m$条边排序，然后逐个考察边，选入两端分属不同树的那些边。D1已证明它返回最小生成树（@thm:kruskal-correct）。用并查集森林时，这个判断是一次合并，它报告两个根原来是否不同：

```go file=examples/D12/unionfind/apps.go region=kruskal
f := New(n, Compress)
var tree []Edge
total := 0.0
for _, e := range sorted { // the edges by increasing weight
    if f.Union(e.U, e.V) { // the ends lie in different trees: take e
        tree = append(tree, e)
        total += e.W
    }
}
```

循环执行$n$次 MakeSet 和$m$次合并，按@thm:dsu-alpha需要$O(m \, \alpha(n))$步。排序需要$O(m \log m)$步，占主导。所以克鲁斯卡尔算法需要$O(m \log m)$步；若边已排好序，则需要$O(m \, \alpha(n))$步。@fig:dsu-kruskal展示了在网格图上运行过程中森林的树。

::: figure fig:dsu-kruskal {fig=d12-dsu-kruskal width=0.9}
在带随机权重的8×8网格图上运行克鲁斯卡尔算法。左图是前40条边加入后的森林，每棵树一种颜色，孤立的顶点为灰色。右图是含63条边的最小生成树。
:::

## 离线最近公共祖先

在有根树中，节点$u$和$v$的最近公共祖先是同时为二者祖先的最深节点。节点是它自己的祖先。在离线问题中，树和$q$个节点对是预先给出的，答案可以按任意顺序输出。下面的算法对树做一次深度优先遍历。CLRS 称之为塔扬离线算法[@cormen2022，习题19-3]。它为每个已访问完的子树维护一个节点集合，并用该集合的祖先$\mathrm{anc}$来命名这个集合。

::: algorithm alg:dsu-offline-lca (离线最近公共祖先)
一棵带根树，共有$n$个节点，以及一组节点对$\{u, v\}$。

1. 访问（$u$）：
2. $\quad$ $\mathrm{MakeSet}(u)$，并设 $\mathrm{anc}(u) = u$
3. 每个孩子的 $\quad$，$u$ 的 $v$：
4. $\quad\quad$访问（$v$）
5. $\quad\quad$ $\mathrm{Union}(u, v)$，并设 $\mathrm{anc}(\mathrm{Find}(u)) = u$
6. $\quad$标记 $u$为完成
7. 对于列表中每一对 $\{u, v\}$，只要 $v$ 已完成，则执行 $\quad$：
8. $\quad\quad$题$\{u, v\}$的答案是$\mathrm{anc}(\mathrm{Find}(v))$
9. 访问根节点
:::

以下是 Go 语言中 Visit 函数的主体内容。森林在开始时创建所有节点的集合：

```go file=examples/D12/unionfind/apps.go region=lca
anc[u] = u
for _, v := range children[u] {
    visit(v)
    f.Union(u, v) // the finished subtree of v joins the set of u
    anc[f.Find(u)] = u
}
done[u] = true
for _, i := range ask[u] {
    v := queries[i][0] + queries[i][1] - u
    if done[v] {
        ans[i] = anc[f.Find(v)]
    }
}
```

::: theorem thm:dsu-lca (离线最近公共祖先) {lean="none: this library has not stated the offline algorithm of Tarjan for least common ancestors yet"}
@alg:dsu-offline-lca给出列表中每一对节点的最近公共祖先。对$n$个节点、$q$对的树，它需要$O((n + q) \, \alpha(n))$步。
:::

::: proof
在任一时刻，设$a_0, a_1, \dots, a_d$为从根$a_0$向下、访问已开始但尚未结束的节点。对每个$i$，设$S_i$为$a_i$加上$a_i$已访问完的各子节点的子树。我们断言：森林中只含已开始访问节点的集合恰好是$S_0, \dots, S_d$，且对每个$z$∈$S_i$，有$\mathrm{anc}(\mathrm{Find}(z)) = a_i$。

该断言在第2行之后成立，此时$u$成为$a_d$，即$S_d = \{u\}$。Visit($v$) 结束时，$v$的子节点都已处理完，所以$v$的集合是$v$的整个子树。第5行把这棵子树并入$u$的集合，并用$u$命名合并后的集合。这就是$u = a_d$的新$S_d$。

现在考虑第8行中的配对$\{u, v\}$。$u = a_d$和$v$已经完成。让$v$位于$S_i$中。如果$i = d$，则$v$位于$u$的子树中，答案是$u$。如果$i < d$，则$v$位于$a_i$的子树中，但不在其子节点$a_{i+1}$的子树中，这满足$u$。在两种情况下，$a_i$都是最近公共祖先。每一对在其第二个节点访问结束时得到答案，因为此时第一个节点已结束。

除了森林操作，这次遍历只需$O(n + q)$步。森林共执行$n$次 MakeSet、$n - 1$次合并和至多$n - 1 + q$次查找。由@thm:dsu-alpha，这些操作共需$O((n + q) \, \alpha(n))$步。
:::

A. V. Aho、J. E. Hopcroft 和 J. D. Ullman 也在1976年用不相交集合解决了离线问题[@aho1976]。

## 渗透

以概率$p$独立地打开$L$×$L$网格的每个格点。共边的两个打开格点相连，连通块就是打开格点的连通分量。S. R. Broadbent 和 J. M. Hammersley 在1957年提出了这个多孔岩石模型[@broadbent1957]。液体从最上面一行进入，流经打开的格点。问题是：有没有连通块把最上面一行和最下面一行连起来。当$L$足够大时，若$p$低于阈值$p_c$，这一事件发生的概率接近0；高于阈值时，概率接近1。

M. E. J. Newman 和 R. M. Ziff 按随机顺序一次打开一个格点，并用并查集森林维护连通块[@newman2000]。每个新打开的格点都与相邻的打开格点合并。另有两个额外元素代表最上一行和最下一行，只需一次测试就能判断是否有连通块横跨整个网格。

::: algorithm alg:dsu-percolation (单次运行的渗透阈值)
具有$L^2$个格点的网格的尺寸$L$。

1. 为每个站点制作一个集合，以及两个集合 $\mathit{top}$ 和 $\mathit{bottom}$
2. 对于$k = 1, \dots, L^2$，其位置$x$在随机顺序中排第$k$位：
3. $\quad$开放 $x$
4. $\quad$若$x$在第一行：$\mathrm{Union}(x, \mathit{top})$；若$x$在最后一行：$\mathrm{Union}(x, \mathit{bottom})$
5. $\quad$对$x$的每个开邻域$y$：$\mathrm{Union}(x, y)$
6. $\quad$若 $\mathrm{Find}(\mathit{top}) = \mathrm{Find}(\mathit{bottom})$：返回 $k / L^2$
:::

```go file=examples/D12/unionfind/apps.go region=percolation
top, bottom := L*L, L*L+1 // two extra elements for the top and the bottom rows
f := New(L*L+2, Compress)
open := make([]bool, L*L)
for k, x := range rnd.Perm(L * L) { // open the sites in a random order
    open[x] = true
    i, j := x/L, x%L
    if i == 0 {
        f.Union(x, top)
    }
    if i == L-1 {
        f.Union(x, bottom)
    }
    for _, y := range [4]int{x - L, x + L, x - 1, x + 1} {
        if y >= 0 && y < L*L && open[y] && (y/L == i || y%L == j) {
            f.Union(x, y)
        }
    }
    if f.Same(top, bottom) {
        return float64(k+1) / float64(L*L)
    }
}
```

一次运行需要$O(L^2 \, \alpha(L^2))$步，因此每格大约花费一步。它返回首次出现跨越时开放格子的比例。对许多次运行取该比例的平均值，可估计$p_c$。纽曼和齐夫为该网格找到了$p_c \approx 0.59274621$[@newman2000]。@fig:dsu-percolation展示了在三个$p$值下的聚类情况，而@exr:dsu-percolation-compute则从1000次运行中估算出$p_c$。

::: figure fig:dsu-percolation {fig=d12-dsu-percolation width=0.9}
一个40×40的网格，以随机顺序打开站点，密度分别为$p = 0.45$、$0.59$和$0.70$。开放站点根据并查集找出的连通簇着色，最大的簇呈深色。在$p = 0.45$处，簇较小。在$p = 0.59$处，接近$p_c$，最大的簇较细，但从上到下贯穿整个网格。在$p = 0.70$处，一个簇包含大多数开放站点。
:::

## 图像的连通区域

黑白图像是一个像素网格，共享边的黑像素组成区域。这些区域同样用合并操作来标记。把每个黑像素与它右边和下边的黑邻居合并，然后用所在树的根来命名每个像素。examples/D12/unionfind 中的函数`Clusters`正是这样做的，@fig:dsu-percolation就是用这个函数着色的。它访问每个像素两次，对$N$个像素共耗费$O(N \, \alpha(N))$步。

::: check chk:dsu-applications
1. 克鲁斯卡尔算法在边按权重排序的图上运行。它的代价是多少？
2. 在路径 $1, 2, 3$ 的根为 1 的 @alg:dsu-offline-lca 中，何时回答配对 $\{1, 3\}$，以及答案是什么？
3. 为什么@alg:dsu-percolation需要两个额外的集合，而不是去搜索第一行？
:::

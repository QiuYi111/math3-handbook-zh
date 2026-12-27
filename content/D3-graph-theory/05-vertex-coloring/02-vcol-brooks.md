---
title: 布鲁克斯定理
---

D1中陈述了布鲁克斯定理（@thm:brooks）：若连通图$G$既不是完全图也不是奇圈，则$\chi(G) \le \Delta(G)$。D1还证明了存在度数小于$\Delta(G)$的顶点的情形（@prop:col-brooks-nonregular）。证明按到该顶点$r$的距离从大到小的顺序贪心着色，$r$最后着色。除$r$外，每个顶点都有一个更靠近$r$的邻居，这个邻居排在它后面，所以它至多有$\Delta - 1$个邻居在它之前着色。顶点$r$的邻居少于$\Delta$个。现在我们来证明正则情形，用的是 L. Lovász 1975 年的证明[@lovasz1975]。

## 两个同色的邻居

在$\Delta$-正则图中，任意顺序的最后一个顶点$x$有$\Delta$个邻居已经着色，所以其中必有两个同色。Lovász 的想法是先把$x$的两个不相邻的邻居$y$和$z$都染成颜色1。其余顶点按到$x$的距离从大到小着色，而$G - y - z$必须是连通的。

::: lemma lem:vcol-lovasz-triple (Lovász 三元组) {lean="none: needs 2-connectivity and a long case split"}
设$G$是2-连通的$\Delta$-正则图，满足$\Delta \ge 3$，且不是完全图。则$G$中存在一个顶点$x$，它的两个邻居$y$和$z$满足：$y$与$z$不相邻，且$G - y - z$是连通的。
:::

::: proof
先假设$G$是3-连通的。图是连通的且不是完全图，所以它有两个距离为2的顶点，它们之间有一条路径$y x z$。于是$y$和$z$不相邻；又因为$\kappa(G) \ge 3$，$G - y - z$是连通的。

现在假设$\kappa(G) = 2$。那么某个顶点$x$具有这样的性质：$G - x$有割点：取$x$作为二顶点分离集中的一个。图$G - x$是连通的，因为$G$是2-连通的，并且它的最小度至少为$\Delta - 1 \ge 2$。由@thm:kcon-block-tree可知，它至少有两个叶块$B_1$和$B_2$；由@exr:kcon-leaf-block可知，每个叶块都是2-连通的。设$c_i$是$G - x$在$B_i$中的割点。如果$x$在$B_i - c_i$中没有邻点，那么$c_i$会将$B_i - c_i$与$G$的其余部分分离，从而$G$就不是2-连通的。因此$x$有一个邻点$y \in B_1 - c_1$和一个邻点$z \in B_2 - c_2$。

顶点$y$和$z$不相邻，因为它们之间的边若存在，会落在$G - x$的一个块中，而$y$和$z$位于不同的块中，且不是割点。图$B_1 - y$是连通的，并包含$c_1$，因为$B_1$是2-连通的；同样，$B_2 - z$是连通的，并包含$c_2$。因此，从$G - x$中删去$y$和$z$后，仍得到一个连通图。最后，$x$的度为$\Delta \ge 3$，所以它有一个不同于$y$和$z$的邻点，因而$G - y - z$是连通的。
:::

::: theorem thm:vcol-brooks (布鲁克斯定理) {lean="none: Brooks's theorem is not in Mathlib; the proof is long"}
设$G$是一个既不是完全图也不是奇圈的连通图。那么$\chi(G) \le \Delta(G)$。
:::

::: proof
设$\Delta = \Delta(G)$。若$\Delta \le 2$，则$G$是路径或偶圈，因为它连通、不是完全图，也不是奇圈。于是$\chi(G) \le 2 = \Delta$，除非$G$是$K_1$或$K_2$，而这两者都是完全图。因此设$\Delta \ge 3$。若$G$不是正则图，则由@prop:col-brooks-nonregular得到结论。所以设$G$是$\Delta$-正则的。

假设$G$有一个割点$v$。设$C_1, \dots, C_t$是$G - v$的连通分支，且$t \ge 2$，并令$G_i = G[C_i \cup \{v\}]$。在$G_i$中，顶点$v$的邻点少于$\Delta$个，因为它在每个$C_j$中都有邻点。按与$v$的距离从大到小的顺序对$G_i$贪心着色，$v$最后着色。如同@prop:col-brooks-nonregular，这至多使用$\Delta$种颜色。在每个$G_i$中重命名颜色，使得$v$得到颜色1。各着色在$v$处一致，且没有边连接两个不同的$C_i$，因此它们合起来用$\Delta$种颜色为$G$着色。

现在设$G$是2-连通的。取$x, y, z$如@lem:vcol-lovasz-triple所述。按如下顺序排列顶点：首先是$y$和$z$。接着是$G - y - z$的顶点，按它们在$G - y - z$中到$x$的距离从大到小排列；这个距离是有限的，因为该图连通。顶点$x$最后。贪心着色给$y$和$z$颜色1，因为它们不相邻。顶点$v \notin \{x, y, z\}$有一个邻点，位于$G - y - z$中到$x$的一条最短路径上，且这个邻点在$v$之后。因此，$v$的邻点中至多有$\Delta - 1$个在$v$之前着色，$v$得到的颜色至多为$\Delta$。$x$的$\Delta$个邻点中包含颜色相同的$y$和$z$，所以它们至多使用$\Delta - 1$种颜色。因此，$x$得到的颜色也至多为$\Delta$。
:::

这证明了D1中的@thm:brooks。@fig:vcol-brooks给出了彼得森图中的排列顺序，该图是3-连通的。任取顶点$x$和它的两个邻点，都可作为三元组，因为彼得森图没有三角形。

::: figure fig:vcol-brooks {fig=d3-vcol-brooks width=0.8}
彼得森图上的洛瓦兹顺序。(a)$y$和$z$排在最前。其余顶点按它们在$G - y - z$中到$x$的距离从大到小排列，沿着粗的搜索树，$x$最后。数字表示各顶点在顺序中的位置。(b) 按这个顺序贪心着色，$y$和$z$得到颜色1，三种颜色就够用。
:::

## 算法

这个证明就是一个算法。它需要广度优先搜索、割点检验，以及在2-连通情形下搜索三元组。

::: algorithm alg:vcol-brooks (一种用$\Delta$种颜色的着色方法)
1. 若$G$是完全图或奇圈，则停止；若$\Delta \le 2$，用两种颜色着色。
2. 若存在顶点$r$，其度小于$\Delta$：按到$r$的距离从大到小的顺序贪心着色，$r$最后着色
3. 若$G$有割点$v$：按步骤2的方法为每个$G[C_i \cup \{v\}]$着色，$v$最后，并重命名颜色，使得$v$在所有着色中都是颜色1
4. 否则按@lem:vcol-lovasz-triple找到$x, y, z$，并贪心着色，顺序为：$y$，$z$，然后$G - y - z$按到$x$的距离从大到小排列，$x$最后
:::

在`examples/D3/coloring`中，函数`farFirst`返回广度优先搜索的逆序顶点，根节点排在最后。在最后一种情形中，`Brooks`尝试所有三元组，引理表明必有其一成功。

```go file=examples/D3/coloring/coloring.go region=brooks
for r := 0; r < n; r++ {
    if g.Degree(r) < delta { // not regular: color r last
        return d1col.Greedy(g, farFirst(g, r, make([]bool, n)))
    }
}
for v := 0; v < n; v++ {
    if !connectedWithout(g, v) { // a cut vertex
        return byCutVertex(g, v)
    }
}
for x := 0; x < n; x++ { // 2-connected and regular
    nb := g.Neighbors(x)
    for i, y := range nb {
        for _, z := range nb[i+1:] {
            if !g.HasEdge(y, z) && connectedWithout(g, y, z) {
                gone := make([]bool, n)
                gone[y], gone[z] = true, true
                order := append([]int{y, z}, farFirst(g, x, gone)...)
                return d1col.Greedy(g, order) // y and z get color 0
            }
        }
    }
}
```

测试在随机图、随机正则图、超立方体、彼得森图以及一个带割点的4-正则图上运行`Brooks`，并检查每种着色。寻找三元组需要$O(n \Delta^2 (n + m))$步；线性时间是可能的（@exr:vcol-lovasz-paper）。

::: pitfall pit:vcol-brooks-chi (布鲁克斯界在一般情况下与$\chi$相差甚远)
布鲁克斯定理把贪心上界恰好提高一种颜色。对于$\chi$远小于$\Delta$的图，它什么也说不了。星图$K_{1,n}$有$\Delta = n$和$\chi = 2$。想要好的上界，可以先试试@thm:vcol-szekeres-wilf的退化度。
:::

::: check chk:vcol-brooks
1. 为什么证明中$y$和$z$必须不相邻？为什么$G - y - z$必须连通？
2. 在$K_{3,3}$中，按@lem:vcol-lovasz-triple找出一个三元组$x, y, z$。按证明中的顺序贪心着色，会得到什么结果？
3. 证明中在哪里使用了$G$不是奇圈这一条件？在哪里使用了$G$不是完全图这一条件？
:::

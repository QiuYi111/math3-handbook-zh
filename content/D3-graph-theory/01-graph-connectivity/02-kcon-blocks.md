---
title: 割点与块
---

去掉那些顶点，图就被切成连通性更好的部分，这些部分像树一样相连。一次深度优先搜索就能找到它们。

## 割点与块

::: definition def:kcon-cut-vertex (割点)
图 $G$ 的一个顶点 $v$ 是一个**割点**，当 $G - v$ 的连通分支数量多于 $G$ 时。
:::

::: lean def:kcon-cut-vertex
:::

割点是桥在顶点上的对应（@def:bridge）。若 $uv$ 是桥且 $\deg u \ge 2$，则 $u$ 是割点；但两个共用一个顶点的三角形有割点而没有桥。

::: definition def:kcon-block (块)
图 $G$ 的一个**块**是指 $G$ 的一个极大的连通子图 $B$，它自身没有割点。极大是说，包含 $B$ 的 $G$ 的连通子图中，凡是不含割点的都比不上它大。
:::

::: lean def:kcon-block
:::

一个至少有三个顶点的块是2连通的，有两个顶点的块是桥，有一个顶点的块是孤立顶点。@fig:kcon-blocks展示了一个具有五个块的图。

::: figure fig:kcon-blocks {fig=d3-kcon-blocks width=0.9}
一个有十二个顶点、五个块的图：三角形 $B_1$，由 $c, d, e, f$ 上的顶点组成的 2-连通块 $B_2$，桥 $B_3 = eg$，4-圈 $B_4$ 和三角形 $B_5$。割点 $c$、$e$ 和 $g$ 画成空心点。
:::

每条边都位于一个块中，且下一条命题表明这个块是唯一的。

::: proposition prop:kcon-blocks-meet (两个块至多共有一个顶点) {lean="none: Mathlib has no blocks of a graph; a block library over subgraphs is a long proof"}
$G$ 的两个不同的块 $B_1$ 和 $B_2$ 至多共有一个顶点。若它们共有顶点 $v$，则 $v$ 是 $G$ 的割点。反之，$G$ 的每个割点至少属于两个块。
:::

::: proof
先做一个说明。设 $H_1$ 和 $H_2$ 是无割点的连通子图。若它们至少共有两个顶点，则 $H_1 \cup H_2$ 连通且没有割点。事实上，对每个顶点 $w$，图 $H_1 - w$ 和 $H_2 - w$ 都连通，并且共有一个顶点。

若 $B_1$ 和 $B_2$ 共有两个顶点，则上面的说明表明 $B_1 \cup B_2$ 连通且没有割点。由极大性得 $B_1 = B_1 \cup B_2 = B_2$，矛盾。

现在设 $B_1$ 和 $B_2$ 共有顶点 $v$。两个块都不是单个顶点 $v$，因为孤立顶点不属于别的块。所以 $B_1 - v$ 和 $B_2 - v$ 都非空。假设 $G - v$ 中有一条从 $B_1 - v$ 到 $B_2 - v$ 的路径 $P$。则 $B_1 \cup B_2 \cup P$ 没有割点：移除 $v$ 后，仍可通过 $P$ 连通；移除其他顶点后，两个块在 $v$ 处相连，$P$ 的各部分仍附着在上面。这与 $B_1$ 的极大性矛盾。所以这样的路径不存在，$v$ 是割点。

反过来，设 $v$ 是割点，且 $x$ 和 $y$ 是 $v$ 在 $G - v$ 的不同连通分量中的邻点。边 $vx$ 和 $vy$ 不在同一个圈上，否则这个圈的其余部分会在 $G - v$ 中把 $x$ 和 $y$ 连起来。如果它们同属于一个块 $B$，那么 $B$ 至少有三个顶点，从而是 2-连通的，$B - v$ 就会把 $x$ 和 $y$ 连起来。所以 $vx$ 和 $vy$ 属于不同的块，且两个块都包含 $v$。
:::

## 块-割点树

::: definition def:kcon-block-graph (块-割点树)
图 $G$ 的**块-割点树**是以 $G$ 的块和割点为顶点的二分图：当 $c \in B$ 时，块 $B$ 与割点 $c$ 之间连一条边。
:::

::: lean def:kcon-block-graph
:::

::: theorem thm:kcon-block-tree (块构成一棵树) {lean="none: Mathlib has no blocks and no block-cutvertex graph; the tree proof is long"}
如果$G$是连通的，其块-割点图是一棵树。
:::

::: proof
图是连通的。设 $B$ 和 $B'$ 是块，且 $x \in B$、$y \in B'$，取 $G$ 中从 $x$ 到 $y$ 的一条路径。路径的每条边都属于一个块。路径从一个块进入另一个块时，这两个块共有路径经过的那个顶点。由 @prop:kcon-blocks-meet，这个顶点是割点，并且与两个块都相邻。所以路径上的各个块连同这些割点，构成从 $B$ 到 $B'$ 的一条游走路径。该图不含圈的证明见 @exr:kcon-block-tree。
:::

@fig:kcon-block-tree 给出了 @fig:kcon-blocks 的图的块-割点树。由 @prop:kcon-blocks-meet，割点在树中的度数至少为 2，所以树的叶都是块。一个叶块恰好含有一个割点。至少有 @prop:tree-two-leaves 的树至少有两个叶。所以含有割点的连通图至少有两个叶块。

::: figure fig:kcon-block-tree {fig=d3-kcon-block-tree width=0.75}
@fig:kcon-blocks 的图的块-割点树。块用方框表示，割点用圆点表示。叶 $B_1$、$B_4$ 和 $B_5$ 是叶块。
:::

## 用低点求块

D1 用一次深度优先搜索找出桥（@alg:dfs），同一次搜索也能找出所有块。让搜索按到达顶点的先后顺序给顶点编号$1, 2, \dots$，并用$\mathrm{pre}(v)$表示$v$的编号。树中每条边以外的边都把某个顶点与它的某个祖先相连（@prop:conn-dfs-ancestor）；我们称它为从下端通向高端的[回边]{.idx}。[低点]{.idx}$\mathrm{low}(v)$是$\mathrm{pre}(v)$与$v$的后代中经回边到达的诸顶点$w$的编号$\mathrm{pre}(w)$中的最小者，其中$v$算作它自己的后代。它满足
$$ \mathrm{low}(u) = \min\bigl( \{\mathrm{pre}(u)\} \cup \{\mathrm{pre}(w) : uw \text{ a back edge up}\} \cup \{\mathrm{low}(v) : v \text{ a child of } u\} \bigr) , $$ {#eq:kcon-low}
所以搜索在访问$u$结束时计算它。

::: proposition prop:kcon-lowpoint (低点判别法) {lean="none: a statement about a run of depth-first search, and Mathlib has no model of this algorithm"}
从根节点$r$开始对连通图进行深度优先搜索。然后：

1. 根 $r$ 是割点，当且仅当它至少有两个孩子；
2. 一个顶点$u \ne r$是割点当且仅当它有一个子顶点$v$满足$\mathrm{low}(v) \ge \mathrm{pre}(u)$。
:::

::: proof
对顶点 $v$，设 $T_v$ 为 $v$ 的后代组成的集合。由 @prop:conn-dfs-ancestor，从 $T_v$ 连到外部的每条边都通向 $v$ 的一个祖先：它要么是通向父顶点的树边，要么是回边。

1. 若 $r$ 只有一个孩子，则 $G - r$ 包含这棵树去掉根后的部分，所以连通。若 $r$ 有两个孩子 $v$ 和 $v'$，则从 $T_v$ 连到外部的边都向上通向 $v$ 的祖先，而这样的祖先只有 $r$。所以 $T_v$ 是 $G - r$ 的连通分量，$r$ 是割点。
2. 设 $u$ 有孩子 $v$ 满足 $\mathrm{low}(v) \ge \mathrm{pre}(u)$。那么从 $T_v$ 出发的回边都不越过 $u$，所以从 $T_v$ 连到外部的每条边都终止于 $u$。在 $G - u$ 中，集合 $T_v$ 与根断开，$u$ 是割点。反之，若对每个孩子 $v$ 都有 $\mathrm{low}(v) < \mathrm{pre}(u)$，则每个 $T_v$ 都有一条通向 $u$ 的真祖先的回边。所以在 $G - u$ 中，每个 $T_v$ 都与根相连，其余部分也通过树与根相连。
:::

为了求出各个块，搜索维护一个边的栈。沿树边向下时压入该树边，第一次看到回边时压入该回边。当 $u$ 的孩子 $v$ 访问结束且 $\mathrm{low}(v) \ge \mathrm{pre}(u)$ 时，栈中 $uv$ 以上的边连同 $uv$ 构成一个块，搜索把它们弹出。@fig:kcon-lowpoint 给出了 @fig:kcon-blocks 的图上的编号。

::: algorithm alg:kcon-blocks (用低点法求块)
1. 令 $t = 1$，并调用 $\mathrm{visit}(r, \text{none})$，其中 $\mathrm{visit}(u, p)$ 做以下操作：
2. $\quad$令 $\mathrm{pre}(u) = \mathrm{low}(u) = t$，并把 $t$ 加 1
3. $\quad$对 $u$ 的每个邻点 $v$：
4. $\quad\quad$若$v$未编号：压入$uv$，调用$\mathrm{visit}(v, u)$，并设置$\mathrm{low}(u) = \min(\mathrm{low}(u), \mathrm{low}(v))$
5. $\quad\quad\quad$若 $\mathrm{low}(v) \ge \mathrm{pre}(u)$，弹出边直到 $uv$；这些边构成一个块
6. $\quad\quad$否则如果$v \ne p$且$\mathrm{pre}(v) < \mathrm{pre}(u)$：压入$uv$并设置$\mathrm{low}(u) = \min(\mathrm{low}(u), \mathrm{pre}(v))$
:::

```go file=examples/D3/connectivity/connectivity.go region=blocks
var visit func(u, p int)
visit = func(u, p int) {
    pre[u], low[u] = t, t
    t++
    children := 0
    for _, v := range g.Neighbors(u) {
        switch {
        case pre[v] == -1: // a tree edge from u down to v
            stack = append(stack, [2]int{u, v})
            children++
            visit(v, u)
            low[u] = min(low[u], low[v])
            if low[v] >= pre[u] { // nothing below v climbs above u: a block ends at u
                if p != -1 || children > 1 {
                    isCut[u] = true
                }
                blocks = append(blocks, pop(&stack, [2]int{u, v}))
            }
        case v != p && pre[v] < pre[u]: // a back edge from u up to v
            stack = append(stack, [2]int{u, v})
            low[u] = min(low[u], pre[v])
        }
    }
}
```

函数`Blocks`对`examples/D3/connectivity`从每个尚未编号的顶点开始运行这次访问。当第5行对顶点$u$触发时，该顶点是割点；根节点除外，它需要两个子节点。每条边被压入和弹出各一次，因此时间为与$n + m$成正比。这是 Tarjan 的方法[@tarjan1972]。

::: figure fig:kcon-lowpoint {fig=d3-kcon-lowpoint width=0.9}
从$a$出发的图@fig:kcon-blocks的深度优先树，回边用虚线表示。每个顶点显示$\mathrm{pre}$和$\mathrm{low}$。子节点$d$、$g$、$k$和$h$分别满足其父节点$c$、$e$、$e$和$g$的$\mathrm{low} \ge \mathrm{pre}$，因此这些是割点。
:::

::: example
在@fig:kcon-lowpoint中，回边$ec$和$fc$给出$\mathrm{low}(d) = 3 = \mathrm{pre}(c)$，因此$c$是割点，在$cd$之后压入的边构成块$B_2$。$e$的子节点$g$满足$\mathrm{low}(g) = 7 > 5 = \mathrm{pre}(e)$，所以$eg$是桥，这正是 D1 的规则。
:::

::: check chk:kcon-blocks
1. 找出路径$P_5$以及两个三角形共用一个顶点所成的图的块和割点。
2. 画出网络@fig:kcon-opening的块-割点树。
3. 在@fig:kcon-lowpoint中，哪个顶点$u$及其子节点$v$构成块$B_5$？为何$a$不是割点？
:::

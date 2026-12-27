---
title: 树与子集
---

## 树中的独立集

图的独立集是指其中任意两个顶点之间都没有边的顶点集合（@def:col-clique-independent）。在一般图中找最大独立集是困难的：第12章证明了该问题是NP完全的。在树中只需$O(n)$步，因为子问题就是子树。

以顶点$r$为树根，对每个顶点$v$，令$T_v$为$v$及其后代的子树。$T_v$的最大独立集要么包含$v$，要么不包含，这两种情况对子节点有不同要求。令$\operatorname{in}(v)$为$T_v$中包含$v$的独立集的最大大小，$\operatorname{out}(v)$为不包含它的独立集的最大大小。

::: proposition prop:dyp-tree-independent (树的独立集) {lean="none: the statement uses rooted trees with their subtrees, which this library has not stated yet"}
对顶点$v$及其子结点$u_1, \dots, u_k$，
$$
\operatorname{in}(v) = 1 + \sum_{t=1}^{k} \operatorname{out}(u_t), \qquad \operatorname{out}(v) = \sum_{t=1}^{k} \max\bigl(\operatorname{in}(u_t), \operatorname{out}(u_t)\bigr),
$$
叶子取$\operatorname{in}(v) = 1$，$\operatorname{out}(v) = 0$。整棵树的最大独立集大小为$\max(\operatorname{in}(r), \operatorname{out}(r))$，所有值共需$O(n)$步。
:::

::: proof
$T_v$的边是从$v$到其子节点的边，以及子树$T_{u_t}$内部的边。因此，集合$I \subseteq T_v$是独立集，当且仅当每个部分$I \cap T_{u_t}$都是独立集，并且如果$v \in I$，则没有子节点$u_t$属于$I$。如果$v \in I$，则各部分都是$T_{u_t}$去掉$u_t$后的独立集，且可以各自独立地选择。所以最大大小为$1 + \sum \operatorname{out}(u_t)$。如果$v \notin I$，则每个部分是$T_{u_t}$的任意独立集，大小至多为$\max(\operatorname{in}(u_t), \operatorname{out}(u_t))$，而各最优部分合在一起仍是独立集。有$n$个顶点的树有$n - 1$条边，因此对所有$v$求和共有$n - 1$项。
:::

这些值必须从叶节点向上计算，使子节点先于其父节点。Go函数先按从根节点出发的搜索顺序列出顶点，然后倒序遍历这个列表。要找出这个集合本身，就从根节点向下走：如果$\operatorname{in}(r) \ge \operatorname{out}(r)$，就取$r$；对集合中顶点的每个子节点，跳过它。对不在集合中的顶点的每个子节点，再作同样的比较。

```go file=examples/D12/dynprog/tree.go region=tree-independent
for k := n - 1; k >= 0; k-- { // children before parents
    v := order[k]
    in[v] = 1
    for _, u := range adj[v] {
        if u != parent[v] {
            in[v] += out[u]
            out[v] += max(in[u], out[u])
        }
    }
}
```

@fig:dyp-tree-independent展示了包含12个顶点的树的数值。相同的每顶点两个数值也适用于顶点上的权重，此时用权重之和替代计数。它们还适用于树上的许多其他问题，例如最小顶点覆盖和最小支配集，但需要每顶点额外增加几个数值（@exr:dyp-path-independent）。

::: figure fig:dyp-tree-independent {fig=d12-dyp-tree-independent width=0.85}
一棵有12个顶点的树，每个顶点都有一对$\operatorname{in}(v)/\operatorname{out}(v)$。根节点的两个值都是7。从根节点向下走找到的最大独立集$\{a, e, g, h, i, j, k\}$用强调色标出。
:::

## 旅行商问题

在**旅行商问题**中，输入是$n$个城市$0, 1, \dots, n - 1$以及每个有序对的距离$d(i, j) \ge 0$。一次巡回访问每个城市一次并回到起点，所以它是完全图的一个哈密顿回路（@def:hamiltonian-cycle）。目标是总长度最小的巡回。巡回可以从城市0开始，因此有$(n - 1)!$条巡回可以尝试，对于$n = 20$，这比$10^{17}$还多。

贝尔曼和赫尔德-卡普的子问题记住已访问的城市集合和当前所在的城市，但不记住访问的顺序 [@bellman1962; @held1962]。对于集合$S \subseteq \{1, \dots, n - 1\}$和城市$j \in S$，设$C(S, j)$为一条路径的最小长度，该路径从0出发，访问$S$中每个城市一次，最后到达$j$。

::: theorem thm:dyp-held-karp (贝尔曼-赫尔德-卡普算法) {lean="none: this library has not stated the travelling salesman problem and its table over the subsets yet"}
$C(\{j\}, j) = d(0, j)$，并且对于$|S| \ge 2$和$j \in S$，
$$
C(S, j) = \min_{i \in S \setminus \{j\}} \bigl(C(S \setminus \{j\}, i) + d(i, j)\bigr).
$$
一条巡回的最小长度是$\min_{j} \bigl(C(\{1, \dots, n-1\}, j) + d(j, 0)\bigr)$。@alg:dyp-held-karp用$O(2^n n^2)$步时间和$O(2^n n)$空间计算它。
:::

::: proof
一条从0出发、经过$S$中城市、最后到达$j$的路径，如果$|S| \ge 2$，则它有一个城市$i \in S \setminus \{j\}$紧挨在$j$之前。它到$i$为止的部分是一条从0出发、经过$S \setminus \{j\}$中城市、最后到达$i$的路径，而任何这样的路径都可以加上从$i$到$j$的弧来延伸。所以最短长度是：对所有$i$取到达$i$的最优路径长度加上$d(i, j)$的最小值。一条巡回是经过$\{1, \dots, n-1\}$中所有城市、最后到达某个$j$的路径，再加上从$j$回到0的弧。这样的对$(S, j)$少于$2^{n-1} n$个，而每个这样的对都要对少于$n$个城市取最小值。
:::

::: algorithm alg:dyp-held-karp (贝尔曼-赫尔德-卡普)
输入：对$0 \le i, j < n$的距离$d(i, j)$，其中$n \ge 2$。

1. 对$j = 1, \dots, n - 1$：设$C(\{j\}, j) = d(0, j)$
2. 对$s = 2, \dots, n - 1$，对每个满足$|S| = s$的$S \subseteq \{1, \dots, n-1\}$，对每个$j \in S$：
3. $\quad$按@thm:dyp-held-karp计算$C(S, j)$
4. 返回 $\min_j \bigl(C(\{1, \dots, n-1\}, j) + d(j, 0)\bigr)$
:::

Go函数用位掩码表示集合，其中位$j - 1$代表城市$j$。$S$的一个子集的掩码小于$S$，所以按递增顺序循环掩码，就能在需要每个$C(S \setminus \{j\}, i)$之前先算出它。

```go file=examples/D12/dynprog/heldkarp.go region=held-karp
c := make([][]int, full) // c[S][j]: the shortest path from 0 through S that ends at j in S
for s := range c {
    c[s] = make([]int, n)
    for j := range c[s] {
        c[s][j] = inf
    }
}
for j := 1; j < n; j++ {
    c[1<<(j-1)][j] = d[0][j]
}
for s := 1; s < full; s++ { // subsets in increasing order, so subsets come first
    if bits.OnesCount(uint(s)) < 2 {
        continue
    }
    for j := 1; j < n; j++ {
        if s&(1<<(j-1)) == 0 {
            continue
        }
        r := s &^ (1 << (j - 1)) // S without j
        for i := 1; i < n; i++ {
            if r&(1<<(i-1)) != 0 && c[r][i]+d[i][j] < c[s][j] {
                c[s][j] = c[r][i] + d[i][j]
            }
        }
    }
}
```

@fig:dyp-held-karp以格的形​​式展示了五个城市的子集。表格有32个状态，而巡回有$4! = 24$条。对较小的$n$，巡回更少；但对$n = 20$，表格有$19 \cdot 2^{18}$个状态，约$5 \cdot 10^6$个，需要约$10^8$步，而巡回超过$10^{17}$条。时间$O(2^n n^2)$仍是指数级的。第12章说明旅行商问题是NP难的，对一般距离，目前还不知道有$O(c^n)$步的算法，其中$c < 2$是常数。

::: figure fig:dyp-held-karp {fig=d12-dyp-held-karp width=0.9}
五个城市的问题中，城市$\{1, 2, 3, 4\}$的16个子集按大小排列，每个子集有若干个状态$(S, j)$。强调色标出的链$\{3\}$、$\{3, 4\}$、$\{2, 3, 4\}$、$\{1, 2, 3, 4\}$带有最优巡回$0, 3, 4, 2, 1, 0$的值$C = 5, 9, 14, 18$，该巡回长度为21。
:::

::: check chk:dyp-trees-subsets
1. 求以一端为根的五个顶点路径的$\operatorname{in}$和$\operatorname{out}$。
2. 对$n$个城市，@thm:dyp-held-karp的表格有多少个状态$(S, j)$？
3. 为什么状态$(S, j)$需要记录最后一个城市$j$，而不只需要集合$S$？
:::

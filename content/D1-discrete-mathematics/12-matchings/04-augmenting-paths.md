---
title: 增广路径
---

@pit:match-greedy的贪心匹配$\{x_1 y_1, x_2 y_3, x_3 y_2\}$不能再增加一条边。但若先移动一些边，它就能增长。本节说明怎样找到这样的移动，以及它们如何导出一个算法。

## 交替路与增广路

设$M$是图$G$中的一个匹配。[交替路径]{.idx}是一条路径（@def:path），它的边依次属于$M$、不属于$M$。

::: definition def:augmenting-path (增广路径)
设$M$是图$G$中的一个匹配。$M$的一条**增广路径**是一条交替路径，它至少有一条边，且两端都是自由的。
:::

::: lean def:augmenting-path
:::

增广路径的第一条边和最后一条边不在$M$中，因为它们的端点是自由的。所以一条增广路径包含$k$条属于$M$的边和$k + 1$条不属于$M$的边，其中$k \ge 0$。两端都自由的单条边是$k = 0$时的增广路径。

在@fig:augmenting-path左图中，路径$(x_4, y_1, x_1, y_2, x_3, y_4)$是贪心匹配的增广路径。其边$x_4 y_1$、$x_1 y_2$和$x_3 y_4$位于$M$之外，边$y_1 x_1$和$y_2 x_3$位于$M$之内，其端点$x_4$和$y_4$是自由顶点。我们移除路径上的两条边$M$，并添加其余三条边。新集合有四条边，它是@fig:matching的匹配。

::: figure fig:augmenting-path {fig=d1-augmenting-path width=0.75}
左：包含三条边的贪心匹配，以及从$x_4$到$y_4$的增广路径（虚线边不在匹配中）。右：沿该路径切换后的匹配，包含四条边。
:::

对于两个边集$A$和$B$，它们的[对称差]{.idx}$A \mathbin{\triangle} B$是恰属于其中一个边集的边的集合。沿路径$P$切换，就是把$M$替换为$M \mathbin{\triangle} E(P)$，其中$E(P)$是$P$的边集。

::: proposition prop:match-switch (切换得到更大的匹配)
若$P$是匹配$M$的一条增广路径，则$M \mathbin{\triangle} E(P)$是一个含$\lvert M \rvert + 1$条边的匹配。
:::

::: proof
切换去掉$M$在$P$上的$k$条边，加上$P$的其余$k + 1$条边，所以边数增加一。$P$的内顶点在$M$中原本由$P$的一条边覆盖，切换后由在它处相接的$P$的另一条边覆盖。$P$的两个端点原本是自由的，切换后各由$P$的一条边覆盖。不在$P$上的顶点若在$M$中有边，那条边保留，而且不接触$P$。因此新集合中没有顶点是两条边的端点。
:::

::: lean prop:match-switch
:::

## 伯格定理

反过来是本节的主要结论：若不存在增广路径，则匹配已经是最大的。贝格1957年对所有图证明了这一点[@berge1957]。

::: theorem thm:berge (贝格定理) {lean="none: this library has only one direction, that a maximum matching has no augmenting path, not the converse"}
一个图$G$中的匹配$M$是最大匹配，当且仅当$G$没有关于$M$的增广路径。
:::

::: proof
如果$G$存在$M$的增广路径，则@prop:match-switch会得到更大的匹配，因此$M$不是最大匹配。

反过来，假设$M$不是最大的，并设$M'$是一个满足$\lvert M' \rvert > \lvert M \rvert$的匹配。令$H$是顶点为$G$的顶点、边集为$M \mathbin{\triangle} M'$的图。一个顶点至多是$M$的一条边的端点，也至多是$M'$的一条边的端点，所以在$H$中度数至多为2。所有顶点度数至多为2的连通图是路径或环：从最小度数的顶点出发的游走可以一直走，直到返回或停下。在$H$的每个连通分量中，边依次来自$M$和$M'$，因为同一匹配的两条边没有公共端点。所以$H$的每个环长度都是偶数，且其中$M$的边与$M'$的边一样多。

集合$M \mathbin{\triangle} M'$中$M'$的边比$M$的边多，所以$H$的某个连通分量中$M'$的边也更多。这个连通分量是一条路径$P$，它的起点和终点都以$M'$的边开始或结束。设$v$是$P$的一个端点。若$v$被$M$的一条边$e$覆盖，则$e$不在$M'$中，因为$M'$中与$v$相接的边在$P$上，而它不在$M$中。于是$e$是$H$中与$v$相接的一条边，那么$v$在$H$中的度数就是2。这对路径的端点不成立。所以$P$的两个端点对$M$都是自由的，$P$是$M$的增广路径。
:::

该定理提供了一种方法：从任意一个匹配开始，寻找一条增广路径，进行切换，然后重复此过程。每次切换增加一条边，因此在一个有$n$个顶点的图中，最多发生$n/2$次切换。难点在于寻找增广路径。

## 二部图的算法

设$G$为二部图，两部分别为$X$和$Y$。从自由顶点$u \in X$出发的交替路径是从$X$到$Y$沿$M$外的边行走，再从$Y$返回$X$沿$M$的边行走。从$u$出发的深度优先搜索（@alg:dfs），遵循这些规则，可找到所有能被从$u$出发的交替路径到达的$Y$中的顶点。$Y$中的每个顶点最多被访问一次。

::: algorithm alg:bipartite-matching (用增广路径求最大匹配)
1. 设 $M = \emptyset$
2. 对每个顶点 $u \in X$：
3. 从 $u$ 出发按 $\quad$ 进行搜索：沿 $M$ 外的边从 $X$ 走到 $Y$，再沿 $M$ 的边从 $Y$ 走到 $X$，并且 $Y$ 的每个顶点至多访问一次
4. $\quad$ 如果搜索到达 $Y$ 的一个自由顶点，则沿从 $u$ 到该顶点的路径切换 $M$。
5. 返回 $M$
:::

::: lean alg:bipartite-matching
:::

函数 `Max`（位于 `examples/D1/matching`）执行这些步骤。函数 `try` 从 $X$ 的一个顶点 $u$ 开始搜索。如果邻点 $v$ 是自由的，它就在增广路径的末端；否则，搜索继续从 $v$ 的配对点出发。搜索成功时，递归过程会沿返回的路径切换边的状态：

```go file=examples/D1/matching/matching.go region=augment
var seen []bool
var try func(u int) bool
try = func(u int) bool { // look for an augmenting path from the left vertex u
    for _, v := range g.Adj[u] {
        if seen[v] {
            continue
        }
        seen[v] = true
        if matchR[v] < 0 || try(matchR[v]) { // v is free, or its partner can move on
            matchL[u], matchR[v] = v, u
            return true
        }
    }
    return false
}
for u := 0; u < g.L; u++ {
    seen = make([]bool, g.R)
    if try(u) {
        size++
    }
}
```

每次搜索最多遍历每条边一次，因此对于$n$个顶点和$m$条边，所需时间与$n + m$成正比。整个算法的时间复杂度与$n (n + m)$成正比。

::: theorem thm:match-bipartite-correct (该算法是正确的) {lean="none: needs the other direction of Berge's theorem and an invariant of the search in `matchBipartite`; the proof is long"}
对于二分图，@alg:bipartite-matching返回一个最大匹配。
:::

::: proof
由 @prop:match-switch 可知，$M$ 仍是匹配。由 @thm:berge 可知，只需证明最后不存在增广路径。这样的路径会把 $X$ 中的一个自由顶点连接到 $Y$ 中的一个自由顶点，因为在二分图中，边数为奇数的路径会改变所在的一侧。$X$ 中最后是自由的顶点，在从它出发的搜索失败时就是自由的。因此只需证明下面这件事：设 $M$ 没有从 $u \in X$ 出发的增广路径，$P$ 是从另一个顶点 $x' \in X$ 到 $y' \in Y$ 的一条增广路径。那么新匹配 $M' = M \mathbin{\triangle} E(P)$ 没有从 $u$ 出发的增广路径。

假设$Q$是$M'$从$u$出发的一条增广路径。路径$Q$与$P$相交，否则它所有边在$M$和$M'$中的状态都相同，$Q$就会是$M$的增广路径。设$w$为$Q$在$P$上的第一个顶点。$P$的每个顶点都被$M'$用$P$的一条边覆盖。若$w$在$X$中，则$Q$沿$M'$的边进入$w$，$w$处的这条边在$P$上，于是$Q$的一个更早顶点也在$P$上。因此$w \in Y$。而$Q$沿一条既不在$M'$中也不在$P$中的边进入$w$，所以也不在$M$中。若$w \ne y'$，则$P$中从$w$指向$y'$的边在$M$中。于是$Q$从$u$到$w$的部分，接上$P$从$w$到$y'$的部分，构成$M$的交替路径。它的终点$y'$对$M$是自由的，$u$对$M$也是自由的，因为$M'$覆盖了$M$覆盖的所有顶点。所以这是$M$从$u$出发的增广路径，矛盾。
:::

霍普克罗夫特和卡普于1973年提出了一种更快的方法[@hopcroft1973]。每一轮找到许多没有公共顶点的最短增广路径，并把它们全部切换。只需大约$2 \sqrt{n}$轮，因此时间复杂度与$m \sqrt{n}$成正比。

## 由最后一次搜索得到的覆盖

当算法停止时，最后的搜索也证明了匹配是最大匹配。设$Z$为从$X$中某个自由顶点出发的交替路径所能到达的顶点集合，包含$X$中的所有自由顶点。设
$$ C = (X \setminus Z) \cup (Y \cap Z) , \qquad S = X \cap Z . $$

::: proposition prop:match-cover-from-search (搜索得到一个覆盖和一个霍尔集) {lean="none: needs the state of the last search of `matchBipartite`; the proof is long"}
设$M$为二分图的一个最大匹配。则$C$是一个顶点覆盖，其大小为$\lvert C \rvert = \lvert M \rvert$。也即$N(S) = Y \cap Z$，而$\lvert S \rvert - \lvert N(S) \rvert$是$X$的自由顶点个数。
:::

::: proof
一个顶点$y \in Y \cap Z$被$M$覆盖，否则到达它的路径将是增广路径。其对应顶点接下来被到达，因此它在$Z$中。一个属于$X \cap Z$的顶点被$M$覆盖，是通过其对应顶点到达的，因为路径只能沿着$X$中的边返回到$M$。因此，$M$中的边将$Y \cap Z$与$S$中的被覆盖顶点配对，而$\lvert S \rvert - \lvert Y \cap Z \rvert$是$X$中自由顶点的数量。

设$xy$是一条边，其两端点为$x \in S$。若$xy \notin M$，则到达$x$的路径继续至$y$，因此$y \in Z$。若$xy \in M$，则由上段可知$y \in Z$。因此每条边的端点要么在$X \setminus Z$，要么在$Y \cap Z$，且$C$是一个顶点覆盖。同时$N(S) \subseteq Y \cap Z$成立，另一包含关系成立，因为$Y \cap Z$中的每个顶点都可从$S$中的某个顶点到达。

$X$的每个自由顶点都在$Z$中，因此$C$的每个顶点都被$M$覆盖。$M$中没有一条边的两个端点都在$C$中，因为$Y \cap Z$中一个顶点的配对点也在$Z$中。因此把$C$的每个顶点映射到其所在的$M$的边的映射是单射，$\lvert C \rvert \le \lvert M \rvert$成立，再由@prop:match-weak-duality可得相等。
:::

该算法给出了 @thm:konig 的第二个证明。它同时也回答了 @pit:match-hall-all-sets：当 $M$ 不包含 $X$ 时，集合 $S$ 的邻居数量少于元素数量。函数 `Cover` 对 `examples/D1/matching` 进行计算，通过从 $X$ 的所有自由顶点出发进行第二次深度优先搜索，得到 $Z$，并返回 $C$。


在@fig:matching中，仅$x_5$在$X$中是自由的。从$x_5$出发的交替路径到达$y_1$和$y_3$，然后到达它们的对应点$x_4$和$x_2$，再无其他顶点。因此$S = \{x_2, x_4, x_5\}$，如同@fig:hall-violator，以及$C = \{x_1, x_3, y_1, y_3\}$，如同@fig:konig-cover。

::: pitfall pit:match-odd-cycles (搜索需要一个二分图)
@thm:berge对所有图都成立，但对@alg:bipartite-matching的搜索不成立。考虑循环$(r, a, b, c, d)$，再加上一个顶点$f$，它与$a$和$M = \{ab, cd\}$相邻。路径$(r, d, c, b, a, f)$是增广路径。从$r$出发的搜索首先访问$a$，接着访问$b$、$c$和$d$，然后停止，因为$a$已被访问过。在奇数环中，一个顶点可能通过路径被访问到奇数次或偶数次。埃德蒙斯于1965年解决了这个问题：他的算法将这样的奇数环收缩为一个顶点，称为[blossom]{.idx}，记作@edmonds1965。
:::

::: check chk:match-augmenting
1. 在@fig:augmenting-path中，找出贪心匹配的另一条增广路径，以及沿它切换后得到的匹配。
2. 在路径 $P_6 = (v_1, \dots, v_6)$ 中，设 $M = \{v_2 v_3, v_4 v_5\}$。找出一条增广路径，并说明 $M$ 是极大匹配但不是最大匹配。
3. 用 $X$ 的顶点按 $x_1, x_2, x_3$ 的顺序，且每个邻点列表按 $y_1, y_2, y_3$ 的顺序，对 $K_{3,3}$ 运行 @alg:bipartite-matching。它返回哪个匹配？
:::

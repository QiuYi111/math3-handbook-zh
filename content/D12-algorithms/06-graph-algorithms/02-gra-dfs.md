---
title: 在有向图中进行深度优先搜索
---

深度优先搜索（@alg:dfs）会沿着未使用的边尽可能前进，只有在无法继续时才回溯。在有向图中，一次搜索（$s$）只能找到 $s$ 可达的顶点。因此，搜索需要从每个先前搜索未发现的顶点重新开始，且在每个顶点处记录两次。

## 发现时间与完成时间

::: algorithm alg:gra-dfs-times (记录时间的深度优先搜索)
输入：一个有向图，给出每个顶点的出邻接表。

1. 将每个顶点染成白色，并设定$t = 0$
2. 对于顺序$0, 1, \dots, n - 1$中的每个顶点$u$：若$u$为白色，则设置$\mathrm{parent}(u) = \mathrm{none}$并调用$\mathrm{visit}(u)$
3. 其中$\mathrm{visit}(u)$执行以下操作：
4. 设定$\quad$、$t = t + 1$和$d(u) = t$，并将$u$染成灰色
5. $\quad$对$u$的每个出邻点$v$：如果$v$是白色，就置$\mathrm{parent}(v) = u$并调用$\mathrm{visit}(v)$
6. $\quad$设定 $t = t + 1$ 和 $f(u) = t$，并把 $u$ 染成黑色
:::

::: definition def:gra-dfs-times (发现时间与完成时间) {lean="none: this library has no depth-first search yet"}
在一次 @alg:gra-dfs-times 的运行中，发现时间 $d(u)$ 和完成时间 $f(u)$ 是第 4 行和第 6 行所设定的值。$u$ 的时间区间是 $[d(u), f(u)]$。父指针构成搜索森林，森林的根是第 2 行选出的顶点。如果从 $v$ 沿父指针上行的路径经过 $u$，则称顶点 $v$ 是 $u$ 的后代，此时 $u$ 是 $v$ 的祖先。每个顶点都是自己的后代。
:::

顶点 $u$ 在 $d(u)$ 之前为白色，从 $d(u)$ 到 $f(u)$ 之间为灰色，在 $f(u)$ 之后为黑色。任意时刻的灰色顶点是已开始调用 visit 但还没结束的那些顶点，它们构成森林中从根到当前顶点的路径。每个顶点被访问一次，$\mathrm{visit}(u)$ 的一次调用把它对应的列表读一遍，所以搜索需要 $O(n + m)$ 步。这些 $2n$ 个时间值是整数 $1, \dots, 2n$，每个只用一次。

```go file=examples/D12/graphs/dfs.go region=dfs-times
func (g *Digraph) DFS() Search {
    n := g.N()
    s := Search{D: make([]int, n), F: make([]int, n), Parent: make([]int, n)}
    time := 0
    var visit func(u int)
    visit = func(u int) {
        time++
        s.D[u] = time // u turns grey
        for _, a := range g.Out[u] {
            if s.D[a.To] == 0 { // a.To is white
                s.Parent[a.To] = u
                visit(a.To)
            }
        }
        time++
        s.F[u] = time // u turns black
        s.Order = append(s.Order, u)
    }
    for u := range n {
        if s.D[u] == 0 {
            s.Parent[u] = -1
            visit(u)
        }
    }
    slices.Reverse(s.Order)
    return s
}
```

列表`Order`收集顶点完成时的顺序，并在最后反转，因此它按$f$的降序保存顶点。@sec:gra-topological和@sec:gra-strong使用这个顺序。

本节及@sec:gra-strong的运行例子具有顶点$a, \dots, h$和弧
$$
ab, \; ac, \; bc, \; bd, \; ca, \; de, \; ef, \; fd, \; gh, \; hg, \; he,
$$
其中$ab$是弧$(a, b)$。列表按字母顺序排列，搜索从$a$开始。搜索访问$a, b, c$，找到指向灰色顶点$a$的弧$ca$。然后$c$结束，$b$继续前往$d, e, f$，依此类推。@fig:gra-dfs-intervals显示了时间。顶点$a$的区间为$[1, 12]$，该区间包含$b, c, d, e, f$的区间。一棵新的树从$g$开始，包含$[13, 16]$。

::: figure fig:gra-dfs-intervals {fig=d12-gra-dfs-intervals width=0.9}
深度优先搜索运行示例中的区间$[d(v), f(v)]$，画在从 1 到 16 的时间轴上。每个顶点的区间都包含在其父节点的区间内；两个区间要么嵌套，要么不相交。搜索森林中的两棵树分别以$a$和$g$为根。
:::

::: lemma lem:gra-parenthesis (括号引理) {lean="none: the statement uses the discovery and finish times of a depth-first search, which this library has not stated yet"}
在深度优先搜索中，任意两个区间$[d(u), f(u)]$和$[d(v), f(v)]$要么不相交，要么其中一个包含另一个。区间$v$位于区间$u$内部，当且仅当$v$是$u$的后代。
:::

::: proof
设 $d(u) < d(v)$。若 $d(v) < f(u)$，则 $v$是在 $u$年青时被发现的，也就是说，在 $\mathrm{visit}(u)$的调用过程中被发现的。因此，$\mathrm{visit}(v)$的调用是在其中发生的，且 $v$是 $u$的后代。这次内部调用最先结束，所以 $f(v) < f(u)$以及 $v$的时间区间位于 $u$的时间区间之内。若 $d(v) > f(u)$，则两个时间区间不相交。反之，若在 $\mathrm{visit}(u)$的调用过程中发现了 $u$的一个后代 $v$，那么它的区间就位于 $u$的区间之内。
:::

这个名字来源于在$d(u)$处写上“$(u$”，在$f(u)$处写上“$u)$”：结果是一个匹配良好的括号表达式。下一个定理说明了，在时刻$d(u)$，根据顶点的颜色，哪些顶点最终位于$u$之下。

::: theorem thm:gra-white-path (白路径定理) {lean="none: the statement uses the discovery and finish times of a depth-first search, which this library has not stated yet"}
考虑对有向图进行深度优先搜索。顶点$v$是顶点$u$的后代，当且仅当在时间$d(u)$时，存在一条从$u$到$v$的路径，其除$u$外的所有顶点均为白色。
:::

::: proof
设$v$是$u$的后代。在从$u$到$v$的森林路径上，每个顶点$w$都是$u$的后代。所以由@lem:gra-parenthesis可知，对$w \ne u$有$d(u) < d(w)$，并且在时刻$d(u)$，$w$是白色的。

反过来，设路径$u = w_0, w_1, \dots, w_k = v$的顶点$w_1, \dots, w_k$在时刻$d(u)$时为白色。假设某个$w_i$不是$u$的后代，取这样的$i$中最小的一个。则$i \ge 1$，且$w_{i-1}$是$u$的后代，因此$f(w_{i-1}) \le f(u)$。函数$\mathrm{visit}(w_{i-1})$在结束前读取弧$(w_{i-1}, w_i)$。此时$w_i$要么已经发现，要么现在被发现，因此$d(w_i) < f(w_{i-1}) \le f(u)$。此外$d(u) < d(w_i)$，因为$w_i$在时刻$d(u)$时是白色的。所以$w_i$的时间区间与$u$的时间区间相交且起始时间更晚。由@lem:gra-parenthesis可知它包含于其中，而$w_i$是$u$的后代，矛盾。
:::

## 四种弧

一次深度优先搜索将图中的每条弧归入四类之一。这种**弧的分类**是后面几节的主要工具。设$(u, v)$是一条弧。

- 如果$v$是沿它被发现的，且$\mathrm{parent}(v) = u$，那么它是树弧。
- 如果$v$是$u$的祖先，则称它为后向弧。
- 如果$v$是$u$的后代，且该弧不是树弧，那么它是前向弧。
- 如果$u$和$v$互不为对方的后代，则称它为交叉弧。

在$\mathrm{visit}(u)$读取该弧的那一刻，$v$的颜色就说明了它的类别。如果$v$是白色的，该弧是树弧。如果$v$是灰色的，那么$v$位于从某个根到$u$的灰色顶点路径上，所以它是$u$的祖先，该弧是后向弧。如果$v$是黑色的，那么$v$在这一刻之前就已结束，因此$f(v) < f(u)$。当$d(u) < d(v)$时，$v$的区间位于$u$的区间之内，该弧是前向弧。当$d(v) < d(u)$时，这两个区间不相交，因此$f(v) < d(u)$，该弧是交叉弧。交叉弧总是指向更早结束的顶点。

在运行示例中，树弧是$ab, bc, bd, de, ef, gh$，后向弧是$ca, fd, hg$，弧$ac$是前向弧，$he$是交叉弧。@fig:gra-arc-classes画出了这些弧。Go 包中的方法`Class`根据四个时间$d(u), f(u), d(v), f(v)$以及$v$的父节点，给出弧的类别。

::: figure fig:gra-arc-classes {fig=d12-gra-arc-classes width=0.85}
运行示例的搜索森林及其两棵树。树弧是黑色实线。后向弧$ca$、$fd$和$hg$是强调色的虚线，前向弧$ac$是点线，交叉弧$he$是灰色。每个顶点都标有它的区间$d/f$。
:::

::: proposition prop:gra-back-arc (循环与后弧) {lean="none: the statement uses the back arcs of a depth-first search, which this library has not stated yet"}
有向图有环，当且仅当对它的深度优先搜索会发现一条后向弧。对顶点的任何排列和列表的任何排列，这都成立。
:::

::: proof
后向弧$(u, v)$从$u$连到它的祖先$v$，且$v \ne u$，因为图中没有自环。从$v$到$u$的森林路径与弧$(u, v)$构成一个环。

反过来，设$C$是一个环，设$v$是$C$中最早被搜索发现的顶点，设$u$是环$C$上$v$前面的顶点。在时刻$d(v)$，沿$C$从$v$到$u$的路径上，除$v$外的所有顶点都是白色的。由@thm:gra-white-path可知，$u$是$v$的后代。所以弧$(u, v)$指向$u$的祖先，它是一条后向弧。
:::

方法`HasCycle`执行一次搜索并查找一条后向弧，需要$O(n + m)$步。在没有方向的图中，深度优先搜索的每条边都连接一个祖先和一个后代（@prop:conn-dfs-ancestor）。有方向时，会出现交叉弧。它们只从较晚的树或分支指向较早的树或分支，从不会反过来。

::: pitfall pit:gra-grey-black (只标记“已见”还不够)
D1 的搜索只把顶点标记为“已见”或“未见”。要查找环，搜索必须区分灰色顶点和黑色顶点。指向黑色顶点的弧不会形成环。在弧为$ab$、$ac$和$cb$的图中，从$a$出发的搜索先结束$b$，之后找到指向黑色顶点$b$的弧$cb$。但该图没有环。如果只检查“弧指向已见的顶点”，这里就会误报有环。
:::

::: check chk:gra-dfs
1. 在弧为$(1, 2), (1, 3), (2, 4), (3, 4), (4, 1)$的图上运行@alg:gra-dfs-times，列表按递增顺序排列。写出每个顶点的时间。
2. 对这次搜索的五条弧进行分类。
3. 如果$d(u) < d(v)$，交叉弧能从$u$指向$v$吗？
:::

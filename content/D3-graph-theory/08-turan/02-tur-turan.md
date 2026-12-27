---
title: Turán 定理
---

Mantel 的极值图由两部分组成。为了避开$K_{r+1}$，我们取$r$个部分。

## Turán 图

::: definition def:tur-complete-multipartite (完全多部图)
一个图是**完全多重部图**，如果它的顶点集可以划分成若干个独立集（称为部分），使得不同部分中的任意两个顶点都相邻。具有$r$个部分时，它是一个[完全$r$部图]{.idx}，当各部分的大小为$n_1, \dots, n_r$时，记作$K_{n_1, \dots, n_r}$。
:::

::: lean def:tur-complete-multipartite
:::

::: definition def:tur-turan-graph (Turán 图)
设 $n \ge 0$，$r \ge 1$。**Turán 图** $T_r(n)$ 是有 $n$ 个顶点的完全 $r$ 部图，各部的大小相差至多 1。它的边数为 $t_r(n)$。
:::

::: lean def:tur-turan-graph
:::

写出$n = qr + s$，其中$0 \le s < r$。那么$T_r(n)$有$s$个大小为$q + 1$的部，以及$r - s$个大小为$q$的部。若$n < r$，则有些部是空的，且有$T_r(n) = K_n$。@fig:tur-turan-graph画出了三个有十个顶点的 Turán 图。图$T_2(n)$是 Mantel 的图$K_{\lfloor n/2 \rfloor, \lceil n/2 \rceil}$。

::: figure fig:tur-turan-graph {fig=d3-tur-turan-graph width=1.0}
有十个顶点、分别为两部、三部和四部的 Turán 图。部越多，边越多：$t_2(10) = 25$、$t_3(10) = 33$和$t_4(10) = 37$。
:::

::: proposition prop:tur-edge-count (Turán 图)
1. $T_r(n)$没有$K_{r+1}$。
2. $t_r(n) = \binom{n}{2} - s \binom{q+1}{2} - (r - s) \binom{q}{2}$，和$t_r(n) \le \left(1 - \frac{1}{r}\right) \frac{n^2}{2}$，当$r$整除$n$时取等号。
3. 在具有$n$个顶点的完全$r$部图中，允许空部的情况下，$T_r(n)$的边数最多，其余所有图的边数都更少。
:::

::: proof
1. 一个团在每个部分中至多包含一个顶点，因为每个部分是独立集。所以它至多有 $r$ 个顶点。

2. 边是不属于同一部分的顶点对，由此得到公式。当各部分大小为$n_1, \dots, n_r$时，边的数量为$\frac{1}{2}\big(n^2 - \sum_i n_i^2\big)$。由柯西-施瓦茨不等式得$\sum_i n_i^2 \ge n^2/r$，当且仅当所有$n_i = n/r$时取等。

3. 设两部的顶点数满足$a \ge b + 2$。把大小为$a$的部中的一个顶点移到大小为$b$的部。这个顶点失去$b$个邻点，得到$a - 1$个新邻点，所以边数增加$a - 1 - b \ge 1$。因此，边数最多的完全$r$部图，其各部大小相差至多 1。这些大小由$n$和$r$唯一确定，所以该图就是$T_r(n)$。
:::

::: lean prop:tur-edge-count
:::

## Turán 定理

::: theorem thm:tur-turan (Turán 定理)
设$r \ge 1$。一个有$n$个顶点且不含$K_{r+1}$的图最多有$t_r(n)$条边。因此$\operatorname{ex}(n, K_{r+1}) = t_r(n) \le \left(1 - \frac{1}{r}\right) \frac{n^2}{2}$。
:::

::: lean thm:tur-turan
:::

当 $r = 2$ 时，这就是 Mantel 定理，因为 $t_2(n) = \lfloor n^2/4 \rfloor$。

::: proof
数学归纳法证明$n$。若$n \le r$，则$t_r(n) = \binom{n}{2}$成立，无需进一步证明。设$n > r$，并设$G$不含$K_{r+1}$，且在$n$个顶点的此类图中边数最多。则$G$包含一个$K_r$。事实上，$G$不是完全图。若添加一条缺失的边，则得到一个$K_{r+1}$，它必须包含这条新边。其其余$r - 1$个顶点中与新边一端相连的顶点构成$K_r$，位于$G$中。

设$A$为图$G$中$K_r$的顶点集。位于$A$之外的顶点在$A$中至多有$r - 1$个邻接点，否则将与$A$构成一个$K_{r+1}$。图$G - A$有$n - r$个顶点且不含$K_{r+1}$。所以
$$ e(G) \le \binom{r}{2} + (n - r)(r - 1) + t_r(n - r) . $$
现在从$T_r(n)$的每一部分中移除一个顶点。被移除的顶点构成一个$K_r$，其余每个顶点都与$r - 1$中的它们相邻，剩下的部分是$T_r(n - r)$。因此右边等于$t_r(n)$。
:::

证明显示，极值图包含一个$K_r$，其顶点与其他顶点的连接方式如$T_r(n)$所示。经更细致的分析，可得$T_r(n)$是唯一的极值图（@exr:tur-turan-unique）。另一证明则立即得出唯一性。

## Zykov 对称化

::: definition def:tur-symmetrization (Zykov 对称化)
设$u$和$v$是图$G$中的两个不相邻的顶点。对$u$进行**齐夫卡对称化**得到$v$，即删除所有与$u$相连的边，并将$u$与$v$的所有邻点连接。则$u$和$v$有相同的邻点。
:::

::: lean def:tur-symmetrization
:::

@fig:tur-symmetrization展示了其中一个步骤。有两个事实使其具有实用性。首先，该步骤改变了边的数量，变化为$\deg v - \deg u$，因为$u$不是$v$的邻居。其次，它不会产生新的团。新图中包含$u$的团不包含$v$，因为$u$和$v$不相邻。将$v$替换为$u$，我们得到一个大小为$G$的团，其大小相同。

::: figure fig:tur-symmetrization {fig=d3-tur-symmetrization width=0.75}
兹伊科夫对称化的一步。（a）顶点$u$和$v$不相邻，且$\deg u = 1 < 3 = \deg v$。（b）顶点$u$将其与$d$的边去掉，并变为$v$的副本。图中仍无三角形，且多出两条边。
:::

::: theorem thm:tur-turan-unique (极值图是唯一的)
设$r \ge 1$。任意一个具有$n$个顶点且不含$K_{r+1}$和$t_r(n)$条边的图，与$T_r(n)$同构。
:::

::: proof
设$G$无$K_{r+1}$，且在$n$个顶点的此类图中拥有最多的边。由@thm:tur-turan可知，所有满足题设条件的图都是这样的图。我们证明，“相等或不相邻”是其顶点上的一个等价关系。它具有自反性和对称性。假设它不具有传递性，则存在顶点$x$、$y$、$z$，使得$y$既不与$x$相邻，也不与$z$相邻，但$x$与$z$相邻。

若$\deg y < \deg x$，将$y$对称化为$x$会得到一个没有$K_{r+1}$且边数更多的图，这是不可能的。同样地，$\deg y \ge \deg z$也成立。现在将$x$对称化为$y$，然后将$z$对称化为$y$。第一步移除了边$xz$，因此第二步移除了$\deg z - 1$条边。边数的变化为
$$ (\deg y - \deg x) + (\deg y - \deg z + 1) \ge 1 , $$
再次出现矛盾。

关系的类是独立集，且不同类中的任意两个顶点都相邻：$G$是完全多重图。它没有$K_{r+1}$，因此至多有$r$个部分。由@prop:tur-edge-count可知，它是$T_r(n)$。这再次证明了Turán定理，并表明每一个不含$K_{r+1}$且边数不超过$t_r(n)$的图都是$T_r(n)$。
:::

::: lean thm:tur-turan-unique
:::

这个证明是一个算法，如果我们对任意一个没有$K_{r+1}$的图执行这些步骤。每一步至少增加一条边，因此循环最多在$\binom{n}{2}$步后停止。

::: algorithm alg:tur-symmetrization (Zykov 对称化)
输入：一个有$n$个顶点且不含$K_{r+1}$的图$G$。

1. 当存在满足$x z \in E$和$x y, y z \notin E$的$x, y, z$时：若$\deg y < \deg x$，则将$y$对称化为$x$；否则若$\deg y < \deg z$，则将$y$对称化为$z$；否则将$x$对称化为$y$，并将$z$对称化为$y$。
2. 此时$G$是至多$r$个部分的完全多部图；当它的部分少于$r$个且某个部分有两个顶点时，把一个顶点移到一个新的部分
3. 当两部分的大小均为$a \ge b + 2$时，将一个顶点从较大部分移动到较小部分
4. 返回 $G$，即 $T_r(n)$
:::

在`examples/D3/extremal`中，函数`Symmetrize`运行这个算法。其主循环是步骤1：

```go file=examples/D3/extremal/extremal.go region=symmetrize
for {
    x, y, z := triple(adj) // y is adjacent to neither x nor z, and x is adjacent to z
    if y < 0 {
        break
    }
    switch {
    case deg[y] < deg[x]:
        clone(y, x)
    case deg[y] < deg[z]:
        clone(y, z)
    default:
        clone(x, y)
        clone(z, y)
    }
    steps = append(steps, m)
}
```

测试从不含$K_{r+1}$的随机图开始，其中$n \le 11$且$r \le 4$。它检验每一步都增加一条边，且结果是$T_r(n)$，从而对每个图验证了Turán定理。

::: check chk:tur-turan
1. 计算$t_3(7)$和$t_4(7)$的值。
2. 证明 $t_r(n) - t_r(n-1) = n - \lceil n/r \rceil$。
3. 当$u$与$v$相邻时，为什么不能将$u$对称化为$v$？
:::

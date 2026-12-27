---
title: 完美图与弦图
---

第5.3节和第5.4节表明，$\chi(G)$可以远高于$\omega(G)$。本节研究那些在每一个诱导子图中团界等于实际值的图。

::: definition def:vcol-perfect (完美图)
如果$\chi(H) = \omega(H)$对$G$的每个诱导子图$H$都成立，就称图$G$是**完美图**。
:::

::: lean def:vcol-perfect
:::

$K_4$和$C_5$的不相交并满足$\chi = \omega = 4$，但它不是完美图：它的诱导子图$C_5$满足$\chi = 3$和$\omega = 2$。任何完美图都不含满足$r \ge 2$的奇圈$C_{2r+1}$作为诱导子图。

二部图是完美的，因为它的诱导子图$H$也是二部图，满足$\chi(H) = \omega(H) \le 2$。它们的补图也是完美的。

::: corollary cor:vcol-bipartite-complement (二部图的补图) {lean="none: Mathlib has no perfect graphs; the proof needs Kőnig's theorem on edge covers"}
如果$H$是二部图，则$\overline{H}$是完美图。
:::

::: proof
$\overline{H}$的诱导子图是$H$的某个诱导子图的补图，而这个补图也是二部图。所以只需证明：对每一张有$n$个顶点的二部图$H$，$\chi(\overline{H}) = \omega(\overline{H})$成立。

$\overline{H}$的团就是$H$的独立集，所以$\omega(\overline{H}) = \alpha(H)$。$\overline{H}$的一个颜色类是$H$的一个团。因为$H$没有三角形，所以每个颜色类要么是一个顶点，要么是$H$的一条边的两个端点。含$j$个大小为2的颜色类的着色使用$n - j$种颜色，这$j$条边构成$H$的一个匹配。反过来，含$j$条边的匹配给出这样的着色。所以$\chi(\overline{H}) = n - \nu(H)$。由柯尼希定理（@thm:konig），$\nu(H) = \beta(H)$；由加拉伊恒等式（@thm:gmat-gallai-identities），$n - \beta(H) = \alpha(H)$。合起来得$\chi(\overline{H}) = \alpha(H) = \omega(\overline{H})$。
:::

所以，柯尼希定理是关于完美图的一个命题。

## 弦图

图$G$中圈$C$的弦是$G$的一条边，它连接$C$上在$C$中不相邻的两个顶点。

::: definition def:vcol-chordal (弦图)
一个图是**弦图**，当且仅当其中每一个长度至少为4的环都包含一条弦。一个顶点$v$是**极简顶点**，当且仅当它的邻接顶点构成一个团。一个图$G$的**完美消除顺序**是其顶点的一个排列顺序$v_1, \dots, v_n$，使得每个$v_i$在诱导子图$G[\{v_i, \dots, v_n\}]$中都是极简顶点。
:::

::: lean def:vcol-chordal
:::

所以在完美消除顺序中，每个顶点在它之后的邻点构成一个团。弦图的每个诱导子图都是弦图。树和完全图是弦图，第5.1节的区间图也是弦图（@exr:vcol-interval-chordal）。满足$n \ge 4$的圈$C_n$不是弦图。

设$a$和$b$是连通图中的不相邻顶点。不含$a$和$b$的顶点集$S$是一个[$a$-$b$分离集]{.idx}，如果$a$和$b$位于$G - S$的不同分支中。如果$S$的任何真子集都不是这样的分离集，则它是极小$a$-$b$分离集。

::: lemma lem:vcol-separator-clique (最小分割集是团。) {lean="none: Mathlib has no chordal graphs and no minimal separators; the proof is long"}
在弦图中，每个极小$a$-$b$分离集都是团。
:::

::: proof
设$S$是弦图$G$的一个极小$a$-$b$分离集。设$A$和$B$分别是$G - S$中包含$a$和$b$的连通分支。每个$s \in S$在$A$中都有一个邻接点。否则$S \setminus \{s\}$仍会将$a$与$b$分开，因为从$a$到$b$经由$s$的每条路径，要么必须从$A$中的顶点进入$s$，要么在到达$S \setminus \{s\}$前就已相遇。同样地，每个$s \in S$在$B$中都有一个邻接点。

假设$x, y \in S$不相邻。设$P$是从$x$到$y$的一条所有内部顶点都在$A$中的最短路径，设$Q$是另一条所有内部顶点都在$B$中的此类路径。每条路径至少有两条边。它们共同构成一个长度至少为4的环。该环没有对角线：$P$和$Q$是最短的，没有边连接$A$与$B$，且$xy$不是一条边。这与$G$的选择矛盾。
:::

::: lemma lem:vcol-dirac-simplicial (狄拉克引理) {lean="none: Mathlib has no chordal graphs and no simplicial vertices; the proof is long"}
每个弦图都有一个单纯顶点。如果弦图不是完全图，它就有两个不相邻的单纯顶点。
:::

::: proof
对顶点数$n$归纳。在完全图中，每个顶点都是单纯顶点。设$G$是弦图且不是完全图。如果$G$不连通，就对两个分支分别用归纳法。所以设$G$连通，$a$和$b$是不相邻的两个顶点。设$S$是极小$a$-$b$分离集，设$A$和$B$是$G - S$中包含$a$和$b$的分支。

圆图$G_A = G[A \cup S]$的顶点数少于$G$。如果它是完全图，则$A$中的每个顶点在其中都是单简顶点。如果不是，则由归纳法可知它有两个不相邻的单简顶点。由@lem:vcol-separator-clique知，$S$是一个团，因此其中至少有一个顶点属于$A$。$A$中任一顶点的所有邻点都位于$A \cup S$中。因此，$A$中在$G_A$中为单简的顶点也在$G$中是单简的。同样地，$B$包含$G$的一个单简顶点。$A$与$B$之间没有边，因此这两个顶点不相邻。
:::

G. A. 狄拉克在1961年证明了这个引理[@dirac1961]。

::: theorem thm:vcol-chordal-peo (弦图与消元顺序) {lean="none: Mathlib has no chordal graphs and no perfect elimination orders; the proof is long"}
一个图是弦图当且仅当它有一个完美消除顺序。
:::

::: proof
设$G$是弦图。由@lem:vcol-dirac-simplicial，$G$有单纯顶点$v_1$。图$G - v_1$是弦图，由归纳法它有完美消除顺序$v_2, \dots, v_n$。于是$v_1, \dots, v_n$是$G$的完美消除顺序。

反过来，设$v_1, \dots, v_n$是完美消除顺序，$C$是长度至少为4的圈。设$v_i$是$C$中在顺序里最先出现的顶点。它在$C$上的两个邻点都排在后面，所以它们相邻。因为$C$的长度至少为4，这两个顶点在$C$中不相邻，所以它们之间的边是$C$的弦。
:::

::: theorem thm:vcol-chordal-perfect (弦图是完美的) {lean="none: Mathlib has no perfect graphs and no greedy coloring in a given order"}
设$v_1, \dots, v_n$是图$G$的一个完美消除顺序。按照顺序$v_n, v_{n-1}, \dots, v_1$进行贪心着色，使用$\omega(G)$种颜色。特别地，每一个团图都是完美的。
:::

::: proof
贪心着色$v_i$时，$v_i$已着色的邻点就是消除顺序中排在它后面的邻点。它们与$v_i$一起构成一个团，所以至多有$\omega(G) - 1$个。所以$1, \dots, \omega(G)$中总有一种颜色可选给$v_i$。因此$\chi(G) \le \omega(G)$，且等号成立。弦图的每个诱导子图都是弦图，所以对它也一样。
:::

## 字典序广度优先搜索

为了快速找到完美消除顺序，D. J. 罗斯、R. E. 塔扬和G. S. 卢克用了一种带打破平局规则的广度优先搜索[@rose1976]。

::: algorithm alg:vcol-lexbfs (字典序广度优先搜索)
**输入：** 一张有$n$个顶点的图$G$。

**输出：** 顶点的一个排列 $\sigma_1, \dots, \sigma_n$。

1. 给每个顶点赋予空标签。
2. 对于$i = n, n - 1, \dots, 1$：选择一个尚未被选中、且标签在字典序中最大的顶点$v$。设$\sigma_{n+1-i} = v$。把数字$i$加到顶点$v$的每个尚未被选中的邻点的标签上。
:::

标签是一个递减的数列。邻点被选得较早的顶点，其标签较大。因此，搜索访问顶点的顺序与广度优先搜索相同。

```go file=examples/D3/coloring/coloring.go region=lexbfs
n := g.N()
label := make([][]int, n)
done := make([]bool, n)
order := make([]int, 0, n)
for i := n; i > 0; i-- {
    best := -1 // a vertex left with the largest label
    for v := 0; v < n; v++ {
        if !done[v] && (best < 0 || slices.Compare(label[v], label[best]) > 0) {
            best = v
        }
    }
    done[best] = true
    order = append(order, best)
    for _, w := range g.Neighbors(best) {
        if !done[w] {
            label[w] = append(label[w], i)
        }
    }
}
return order
```

::: theorem thm:vcol-lexbfs (罗斯、塔扬和鲁克) {lean="none: a statement about the output of the LexBFS algorithm, and Mathlib has no model of it"}
一个图$G$是弦图，当且仅当@alg:vcol-lexbfs所给顺序的逆序是完美消除序。
:::

“如果”这一方向是@thm:vcol-chordal-peo，另一方向我们在此省略。使用更好的数据结构，搜索和检验顺序所需时间为$O(n + m)$。整个程序所需时间为$O(n^2)$。函数`Chordal`执行搜索并检验顺序，`ChordalColor`按搜索顺序进行贪心着色，如@fig:vcol-chordal所示。

::: figure fig:vcol-chordal {fig=d3-vcol-chordal width=1.0}
一个有八个顶点的弦图。（a）图中的数字给出一个完美消除序，即@alg:vcol-lexbfs所给顺序的逆序。每个顶点排在其后的邻点构成一个团。（b）按搜索顺序进行贪心着色，用了四种颜色；处于中间的团恰好有四个顶点。
:::

## 完美图定理

我们陈述两个定理，但不给出证明。C. 贝尔热在1961年提出了这两个猜想 [@berge1961]。

::: theorem thm:vcol-perfect-graph (完美图定理) {lean="none: the perfect graph theorem is not in Mathlib; the proof is long"}
一个图是完美的，当且仅当它的补图是完美的。
:::

L. Lovász 在1972年证明了这一点 [@lovasz1972b]。形如$C_{2r+1}$、其中$r \ge 2$的诱导奇环称为[奇洞]{.idx}，其补图称为[奇反洞]{.idx}。根据@def:vcol-perfect之后的注记和完美图定理，完美图既不含奇洞，也不含奇反洞。

::: theorem thm:vcol-strong-perfect (强完美图定理) {lean="none: the strong perfect graph theorem is not in Mathlib; its proof has about 150 pages"}
一个图是完美的，当且仅当它不包含奇数洞和奇数反洞。
:::

M. Chudnovsky、N. Robertson、P. Seymour 和 R. Thomas 于2006年在一篇179页的论文中证明了这一点 [@chudnovsky2006]。

::: check chk:vcol-perfect
1. 轮图$W_5$是完美的吗？边框有六个顶点的$W_6$是完美的吗？
2. 树中哪些顶点是单形顶点？描述一棵树的完美消除顺序。
3. 证明：若一个图中每个顶点都是单形顶点，则该图是若干个完全图的不交并。
:::

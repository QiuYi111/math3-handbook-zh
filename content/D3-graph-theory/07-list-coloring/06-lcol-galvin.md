---
title: 核与加尔文定理
---

第6章用$\Delta(G)$种颜色给二部图$G$的边染色（@thm:ecol-konig）。对列表是否也成立？1979年，Dinitz就$K_{n,n}$提出了这个问题：在$n \times n$数组中，每个格子都有一个含$n$个符号的列表，是否也能这样染色？Galvin在1995年[@galvin1995]回答了这个题。他的证法把定向和D1中的稳定匹配联系起来。

## 核函数

::: definition def:lcol-kernel (有向图的核)
有向图$D$的**核**是具有以下两条性质的顶点集$K$：

- $K$相互独立：没有弧连接$K$中的两个顶点；
- 每个在$K$之外的顶点都是一条弧的尾，该弧的头在$K$。
:::

::: lean def:lcol-kernel
:::

::: definition def:lcol-kernel-perfect (核完全有向图)
一个有向图$D$是**核完美**的，如果对于每一个顶点集$S$，由$S$诱导出的子图$D[S]$具有一个核。
:::

::: lean def:lcol-kernel-perfect
:::

并非每个有向图都有核。@fig:lcol-kernel画的是有向三角形。核至多含它的一个顶点，因为任意两个顶点之间都有弧。但每个顶点都不被它指向的那个顶点用弧指向，所以一个顶点也不能构成核。第二个图有两个核。无有向圈的有向图是核完美的（@exr:lcol-acyclic-kernel）。第九章研究竞赛图，其中任意两个顶点之间都有弧。在竞赛图中，核只能是一个顶点，且其余每个顶点都有弧指向它，所以大多数竞赛图没有核。

::: figure fig:lcol-kernel {fig=d3-lcol-kernel width=0.8}
核。(a) 有向三角形没有核。(b) 有向6环，加上从0到3的弦。实心点集$\{1, 3, 5\}$是一个核：它是独立集，且每个空心顶点都有一条弧指向它。点集$\{0, 2, 4\}$是另一个核。
:::

由下面的定理，核能给出列表染色。该定理把贪心界$|L(v)| > \deg^{+}_D(v)$从无有向圈的定向推广到所有核完美定向。

::: theorem thm:lcol-kernel-coloring (核完美定向给出列表染色) {lean="none: Mathlib has no kernels of directed graphs; the proof is long"}
设$D$是图$G$的核完美定向，$L$是列表分配，且对每个顶点$v$都有$|L(v)| > \deg^{+}_D(v)$。那么$G$有$L$-染色。
:::

::: proof
我们对顶点数作归纳。没有顶点的图有空染色。否则，从某个列表中取一种颜色$\alpha$，令$S$为列表中含$\alpha$的顶点集。集合$S$非空。令$K$为$D[S]$的一个核。把$K$中每个顶点染成颜色$\alpha$。这是允许的，因为$K$在$D[S]$中是独立集，所以$G$中没有边连接$K$中的两个顶点。

现在取$G' = G - K$，定向取$D' = D - K$。$D'$的每个诱导子图也是$D$的诱导子图，所以$D'$仍是核完美的。对$v \in S \setminus K$中的顶点，令$L'(v) = L(v) \setminus \{\alpha\}$；对$v \notin S$中的顶点，令$L'(v) = L(v)$。取$v \in S \setminus K$中的顶点。它少了一种颜色，也至少少了一个出邻点，因为$K$是$D[S]$的核，所以$v$有弧指向$K$。因此$|L'(v)| > \deg^{+}_{D'}(v)$仍成立。$S$外的顶点保持原来的列表，出度也不增加。由归纳假设，$G'$有$L'$-染色。其中没有颜色$\alpha$，因为$\alpha$不在任何列表$L'(v)$中。所以，$G'$的染色加上$K$上的颜色$\alpha$，构成$G$的$L$-染色。
:::

## 线图的一个定向

设$G$是二部图，两部为$X$和$Y$。第6章（@def:ecol-line-graph）的线图$L(G)$以$G$的边为顶点，两条边有公共端点时相邻。我们要给$L(G)$找一个出度小的核完美定向。取$G$的合法边染色$c$，颜色为$1, \dots, \Delta$；由@thm:ecol-konig，这样的染色存在。两条相邻的边$e$和$f$恰有一个公共端点。按如下方式定向：

- 若它们共享端点$x \in X$，弧从颜色较小的边指向颜色较大的边；
- 若它们共享端点$y \in Y$，弧从颜色较大的边指向颜色较小的边。

称这个定向为$D_c$。颜色为$i$的边$e = xy$在$x$处至多有$\Delta - i$条颜色更大的边，在$y$处至多有$i - 1$条颜色更小的边。所以
$$ \deg^{+}_{D_c}(e) \le (\Delta - i) + (i - 1) = \Delta - 1 . $$

::: lemma lem:lcol-stable-kernel (稳定匹配是核) {lean="none: needs stable matchings and kernels; the proof is long"}
定向$D_c$是核完美的。
:::

::: proof
设$S$是$G$的边集。我们用稳定匹配（@def:stable-matching）来求$D_c[S]$的一个核。$X$中的元素提出请求，$Y$中的元素接收请求。每个$x$按颜色给$S$中位于$x$的边排序，颜色大的在前。每个$y$按颜色给$S$中位于$y$的边排序，颜色小的在前。D1要求两侧大小相同，且列表是完整的。所以向较小的一侧添加新元素，直到两侧大小相同。再让每个元素把另一侧中它尚未排入列表的元素接在列表末尾。由@thm:gale-shapley，存在稳定匹配$M$。令$K$为$S$中属于$M$的边组成的集合。

集合$K$是一个匹配，所以其中任意两条边都没有公共端点，它在$D_c[S]$中是独立集。设$e = xy$是$S$中不在$K$里的边。因为$M$是稳定的，$(x, y)$不是阻挡对，所以$x$更喜欢它的配对对象而不是$y$，或者$y$更喜欢它的配对对象而不是$x$。在第一种情形下，$y$在$x$的列表的第一部分中，所以$x$的配对对象在该列表中排在$y$前面。因此，这个配对对象给出$S$中位于$x$的一条边$f$，其颜色大于$e$。于是$f \in K$，并且$D_c$中有从$e$到$f$的弧。第二种情形相同，只是$K$中在$y$处的边的颜色更小。所以$K$是$D_c[S]$的一个核。
:::

## Galvin定理

::: definition def:lcol-list-chromatic-index (列表色指数)
图$G$的**列表色指数**$\operatorname{ch}'(G)$，是使下述性质成立的最小$k$：给每条边分配一个大小为$k$的列表后，总能从各自列表中选取颜色，对边作合法染色。因此$\operatorname{ch}'(G) = \operatorname{ch}(L(G))$。
:::

::: lean def:lcol-list-chromatic-index
:::

相等的列表表明 $\operatorname{ch}'(G) \ge \chi'(G) \ge \Delta(G)$。

::: theorem thm:lcol-galvin (Galvin定理) {lean="none: rests on kernels and stable matchings; the proof is long"}
每一个二部图$G$满足$\operatorname{ch}'(G) = \Delta(G)$。
:::

::: proof
下界$\operatorname{ch}'(G) \ge \Delta(G)$对每一张图都成立。对于上界，取$c$和$D_c$如上所述。由@lem:lcol-stable-kernel可知，$D_c$是$L(G)$的一个核完美定向，其出度至多为$\Delta - 1$。列表长度$\Delta$大于这些出度，因此@thm:lcol-kernel-coloring可由这些列表给出一个着色。
:::

@fig:lcol-galvin画的是$K_{3,3}$的定向。@thm:lcol-kernel-coloring的证明是一个算法，引理给出每个核的求法。

::: figure fig:lcol-galvin {fig=d3-lcol-galvin width=0.8}
Galvin对$K_{3,3}$的定向。(a) 用颜色1、2、3给边作合法染色。(b) 线图中，边$x_i y_j$在第$i$行第$j$列。行内的弧指向颜色更大的边，列内的弧指向颜色更小的边，所以每个顶点的出度为2。颜色为3的三条边是实心的。它们构成一个核，也就是稳定匹配：每个$x_i$更喜欢颜色大的，每个$y_j$更喜欢颜色小的。
:::

::: algorithm alg:lcol-galvin (Galvin的列表边染色)
输入：二部图$G$，以及每条边的一个大小为$\Delta$的列表。

1. 用$1, \dots, \Delta$染色边，用@alg:ecol-bipartite，并让$D_c$为上述的定向
2. 当某些边没有颜色时，从其颜色列表中选取一种颜色$\alpha$
3. 设$S$为边的集合，这些边对应的色列表中包含$\alpha$。
4. 找出$S$的一个稳定匹配，使得每个$x$偏好较大的颜色，每个$y$偏好较小的颜色，并为这些边赋予颜色$\alpha$。
5. 去掉$S$其他边列表中的$\alpha$
:::

在`examples/D3/listcolor`中，函数`Galvin`运行这个循环，函数`Kernel`用`examples/D1/galeshapley`中D1的程序求稳定匹配：

```go file=examples/D3/listcolor/listcolor.go region=galvin
a := 0 // a color in the list of some edge without a color
for i := range edges {
    if col[i] == 0 && len(lists[i]) > 0 {
        a = lists[i][0]
        break
    }
}
if a == 0 {
    break
}
var S [][2]int // the edges without a color that have a in their lists
for i, e := range edges {
    if col[i] == 0 && contains(lists[i], a) {
        S = append(S, e)
    }
}
for _, e := range Kernel(left, c, S) { // a kernel of S gets the color a
    if e[0] > e[1] {
        e[0], e[1] = e[1], e[0]
    }
    col[index[e]] = a
}
for _, e := range S { // the rest of S loses a
    if i := index[e]; col[i] == 0 {
        lists[i] = without(lists[i], a)
    }
}
```

测试在随机二部图上检验结果，每条边有一个随机的、大小为$\Delta$的列表。每轮至少给一条边染色，所以Gale–Shapley算法至多运行$m$轮。

对于$K_{n,n}$，该定理回答了Dinitz的问题：在$n \times n$数组中，每个格子都有一个含$n$个元素的列表，总能从中选出一个元素，使每行每列都不重复，即得到拉丁方阵。Galvin的论文也讨论二部多重图[@galvin1995]。

## 列表着色猜想

Galvin定理指出，对二部图有$\operatorname{ch}'(G) = \chi'(G)$。目前还不知道有哪个图使这两个数不相等。

::: remark rem:lcol-list-conjecture (列表着色猜想)
每一个多重图$G$满足$\operatorname{ch}'(G) = \chi'(G)$。
:::

这个猜想尚未解决。根据维津定理（@thm:ecol-vizing），它将推出对任意简单图成立的$\operatorname{ch}'(G) \le \Delta(G) + 1$，即使这一较弱的界限也尚未被证明。对于顶点而言，差距可能很大（@thm:lcol-bipartite-not-choosable），但对于线图，目前尚不知存在差距。

::: check chk:lcol-galvin
1. 求有向路径 $1 \to 2 \to 3 \to 4$ 的一个核。它是否唯一？
2. 在方向$D_c$中，为什么颜色为$\Delta$的边在终点$X$处没有出邻边？
3. 为什么@thm:lcol-kernel-coloring的证明需要$D[S]$的核，而不是$D$的核？
:::

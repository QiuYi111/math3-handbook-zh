---
title: 摩尔图
---

图的直径是任意两顶点间距离的最大值（@def:graph-distance）。在每个节点只有少数连接的网络中，所有节点间的路径都很短，这样的网络就是最大度数小、直径小的图。这样的图最多能有多少个顶点？

::: theorem thm:srg-moore-bound (摩尔上界) {lean="none: the bound is short, but the case of equality with girth 5 is long"}
设$G$是一个最大度为$k \ge 2$、直径为 2 的图，则$n \le k^2 + 1$。等号成立当且仅当$G$是$k$-正则图且围长为 5。
:::

::: proof
固定一个顶点 $v$。其他每个顶点都是 $v$ 的邻居，或是某个邻居的邻居。最多有 $k$ 个邻居，每个邻居最多还有 $k - 1$ 个除了 $v$ 之外的邻居。因此有 $n \le 1 + k + k(k - 1) = k^2 + 1$。

等号在$v$处成立，当且仅当$v$及其邻居的度数都是$k$，$v$的任意两个邻居都不相邻，且距离为 2 的$k(k - 1)$个顶点互不相同。后两个条件说明没有三角形和 4 圈经过$v$。若$n = k^2 + 1$，则这对每个$v$都成立，所以$G$是$k$-正则图，且不含 3 圈和 4 圈。最短圈$C$的长度至多为 5。否则，在$C$上取两个距离为 3 的顶点，它们之间有一条长度至多为 2 的路径，$C$与这条路径就构成一个更短的圈。因此围长为 5。反过来，若$G$是$k$-正则图且围长为 5，则等号在每个顶点处成立。
:::

@fig:srg-moore-tree展示了彼得森图的计数，其中$k = 3$，$n = 10 = 3^2 + 1$。

::: figure fig:srg-moore-tree {fig=d3-srg-moore-tree width=0.6}
从顶点$v$看彼得森图。它的 3 个邻居和它们的 6 个其他邻居正好填满全部$1 + 3 + 6 = 10$个顶点，所以摩尔上界取等号。其余的边用虚线画出，把距离为 2 的 6 个顶点连成一个 6 圈。
:::

::: definition def:srg-moore-graph (摩尔图)
直径为 2 且围长为 5 的图称为**摩尔图**。
:::

::: lean def:srg-moore-graph
:::

::: theorem thm:srg-moore-srg (摩尔图是强正则图) {lean="none: Mathlib has no Moore graphs; the proof is long"}
摩尔图是$k$-正则图，其中$k \ge 2$。它有$k^2 + 1$个顶点，是强正则图，参数为$(k^2 + 1, k, 0, 1)$。
:::

::: proof
设$G$是摩尔图。由于直径为 2，任意两个不相邻的顶点有公共邻居；由于没有 4 圈，公共邻居至多一个，所以恰好一个。由于没有三角形，相邻的顶点没有公共邻居。

设$u$和$v$不相邻，$w$是它们的公共邻居。除$w$外，每个$x \in N(u)$都不与$v$相邻，所以$x$和$v$在$N(v)$中有公共邻居$\phi(x)$。于是$\phi(x) \ne w$，否则$u, x, w$会构成三角形。若$\phi(x) = \phi(x')$（$x \ne x'$），则$u, x, \phi(x), x'$构成 4 圈。所以$\phi$把$N(u) \setminus \{w\}$一一映射到$N(v) \setminus \{w\}$，且$\deg u \le \deg v$。由对称性，各顶点的度数相等。

所以补图$\bar G$的每条边两端度数相等。假设$\bar G$不连通，取一个连通分支$X$，其余部分记为$Y$。在$G$中，$X$的每个顶点都与$Y$的每个顶点相邻。两边各取两个顶点就会构成 4 圈，所以一边只能是单个顶点$w$。另一边没有边，否则它会与$w$构成三角形。于是$G$是星图，没有圈，这与事实矛盾。所以$\bar G$连通，$G$是$k$-正则图。它的围长是 5，所以$k \ge 2$，由@thm:srg-moore-bound得$n = k^2 + 1$。
:::

圈$C_5$是满足$k = 2$的摩尔图，彼得森图是满足$k = 3$的摩尔图。哪些其他度数是可能的，由特征值决定。

::: theorem thm:srg-hoffman-singleton (霍夫曼-辛顿定理) {lean="none: rests on the eigenvalues and multiplicities of strongly regular graphs"}
一个摩尔图的度为$k \in \{2, 3, 7, 57\}$。
:::

::: proof
由@thm:srg-moore-srg可知，该图的参数为$(k^2 + 1, k, 0, 1)$。所以$a - c = -1$且$\Delta = 1 + 4(k - 1) = 4k - 3$。由@eq:srg-multiplicities得$(f - g)\sqrt\Delta = k^2 - 2k$。

如果$f = g$，则$k^2 = 2k$且$k = 2$。如果$f \ne g$，则由@thm:srg-integrality得$\Delta = d^2$，其中$d$是整数，且$k = (d^2 + 3)/4$。于是
$$ k^2 - 2k = \frac{(d^2 + 3)(d^2 - 5)}{16} , \qquad \text{so} \qquad 16(f - g)d = d^4 - 2d^2 - 15 . $$
左边和$d^4 - 2d^2$都是$d$的倍数，所以$d$整除15。因此$d \in \{1, 3, 5, 15\}$和$k \in \{1, 3, 7, 57\}$。值$k = 1$被排除，因为$k \ge 2$。
:::

对于$k = 3$，@thm:srg-moore-bound的证明不止于此，它还构造出了这个图。

::: corollary cor:srg-petersen-unique (彼得森图是唯一的) {lean="none: needs an isomorphism to the Petersen graph; the proof is long"}
每个度数为3的摩尔图都与彼得森图同构。
:::

::: proof
固定一个顶点$v$，设它的三个邻居为$x_1, x_2, x_3$。每个$x_i$还有两个邻居，这 6 个顶点互不相同，正好构成图的其余部分。这 6 个顶点的度数都是 3，每人只有一条边连到它的父顶点$x_i$。它不与另一个$x_j$相邻，否则会形成经过$v$的 4 圈。所以这 6 个顶点构成一个 2-正则图。它没有三角形，因此是一个 6 圈。同一个$x_i$的两个子节点在这个 6 圈上不相邻，否则会形成三角形；它们在这个 6 圈上的距离也不是 2，否则会形成 4 圈。所以它们在这个 6 圈上相对。这就确定了图的结构（顶点名称除外），而彼得森图正是度数为 3 的摩尔图。
:::

对于$k = 7$，恰好存在一个摩尔图@hoffmansingleton1960。它是**霍夫曼-辛顿图**，有50个顶点。取五个五边形$P_0, \dots, P_4$和五个五角星$Q_0, \dots, Q_4$，每个都位于顶点$0, \dots, 4$上。在$P_h$中，顶点$j$与$j \pm 1$相邻，而在$Q_i$中与$j \pm 2$相邻。将$P_h$的顶点$j$连接到$Q_i$的顶点$hi + j$，模5（@fig:srg-hoffman-singleton）。每个顶点在其自身的五边形或五角星中有2个邻居，在另一行中有5个邻居，因此度数为7。`examples/D3/srg`中的检验验证了该图具有参数$(50, 7, 0, 1)$、圈长5以及表@sec:srg-eigenvalues中的谱。

::: figure fig:srg-hoffman-singleton {fig=d3-srg-hoffman-singleton width=0.95}
霍夫曼-辛顿图。上排是五个五边形$P_0, \dots, P_4$，下排是五个五角星$Q_0, \dots, Q_4$。$P_h$的顶点$j$与$Q_i$的顶点$hi + j$相邻。125 条边中，只画出了从$P_1$的顶点 0 到$Q_i$的顶点$i$的 5 条边。
:::

::: check chk:srg-moore
1. 求度数为 57 的摩尔图的重数$f$和$g$，以及它的顶点数。
2. 为何@thm:srg-hoffman-singleton的证明不允许$k = 4$？
3. 在霍夫曼-辛顿图中，求$P_0$的顶点 0 与$P_1$的顶点 0 的公共邻居。
:::

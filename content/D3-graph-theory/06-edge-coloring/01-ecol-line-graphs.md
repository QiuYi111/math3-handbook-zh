---
title: 边着色与线图
---

D1 把$G$的$k$色边着色定义为从边到$\{1, \dots, k\}$的函数，其中有公共端点的两条边颜色不同（@def:edge-coloring）。每个色类是匹配。色指数$\chi'(G)$是使这样的着色存在的最小$k$。本章中除@sec:ecol-multigraphs允许重边外，图都是简单图。

## 线图

一条边染色$G$是另一个图的顶点染色。

::: definition def:ecol-line-graph (线图)
设$G$是一个至少包含一条边的图。**线图**$L(G)$是这样一个图：其顶点是$G$的边，当两条边有公共端点时，对应的两个顶点相邻。
:::

::: lean def:ecol-line-graph
:::

@fig:ecol-line-graph给出了 bull 图及其线图。bull 图含一个三角形，其线图也含一个三角形。$G$的每个顶点$v$都对应$L(G)$中的一个团，它由$v$处的$d(v)$条边构成。$G$的每条边$uv$在$L(G)$中都有$d(u) + d(v) - 2$个邻居，因为每条在$u$处或在$v$处与它相接的其他边都与它有一个公共端点，而没有边与它有两个公共端点。

::: figure fig:ecol-line-graph {fig=d3-ecol-line-graph width=0.8}
bull 图$G$及其线图$L(G)$。$L(G)$的顶点带有$G$的边的颜色；$L(G)$的着色是正常的，因为$G$的边着色是正常的。
:::

::: theorem thm:ecol-line-chromatic (边着色是线图的着色)
设$G$是一个至少有一条边的图。$G$的边上的函数是$G$的边着色，当且仅当它是对$L(G)$的正常顶点着色。因此$\chi'(G) = \chi(L(G))$。
:::

::: proof
两个条件都说明，有公共端点的两条边颜色不同。
:::

::: lean thm:ecol-line-chromatic
:::

所以D1和第五章关于顶点着色的结果也适用于线图。第一个是贪心界。

::: proposition prop:ecol-greedy-bound (边的贪心上界) {lean="none: this library has only the lower bound, not the greedy upper bound"}
每个至少有一条边的图 $G$ 都有 $\Delta(G) \le \chi'(G) \le 2\Delta(G) - 1$。
:::

::: proof
最大度顶点处的$\Delta(G)$条边构成$L(G)$中的一个团，所以它们需要不同的颜色。对于上界，$L(G)$的每个顶点$uv$的度为$d(u) + d(v) - 2 \le 2\Delta(G) - 2$。由@thm:greedy-bound，对$L(G)$的贪心着色至多用$\Delta(L(G)) + 1 \le 2\Delta(G) - 1$种颜色。
:::

上界离真实值很远。大小为$L(G)$的团是一组两两有公共端点的边。如你在@exr:ecol-line-k4中所证，这样的边集要么在一个顶点处，要么构成一个三角形。所以当$\Delta(G) \ge 3$时，有$\omega(L(G)) = \Delta(G)$。维泽定理进而说明，若线图$H$是平面图，则$\chi(H) \le \omega(H) + 1$。对于一般图，第五章已经表明$\chi$可能远大于$\omega$。

线图有$m$个顶点和最多$\sum_v \binom{d(v)}{2}$条边。因此，我们直接对$G$的边进行着色，如`examples/D3/edgecolor`所示，并仅在测试时使用`LineGraph`。

## 边情形的门格尔定理

第一章证明过边情形的门格尔定理（@thm:kcon-menger-edge），@exr:kcon-line-graph要求从顶点形式出发再给出一个证明。下面就是这个证明。

::: proposition prop:ecol-menger-edge (从顶点情形的门格尔定理推出边情形的) {lean="none: needs the line graph and Menger's theorem, and Menger's theorem is not in Mathlib"}
设$x$和$y$是$G$的两个不同顶点。设$G'$是$G$加上两个新顶点$x'$和$y'$，以及两条新边$a = x'x$和$b = yy'$。则：

1. 一条边集$F$与$G$相交，当且仅当每条从$x$到$y$的路径在$G$处被截断，如果且仅如果$F$将$a$与$b$在$L(G')$中分离。
2. $G$中从$x$到$y$有$k$条边不相交的路径，当且仅当$L(G')$中从$a$到$b$有$k$条内部不相交的路径。

所以对$L(G')$中的$a$和$b$应用@thm:kcon-menger，得到@thm:kcon-menger-edge。
:::

::: proof
顶点$a$和$b$在$L(G')$中不相邻，因为$x \ne y$。$G$中边为$e_i = w_{i-1} w_i$的路径$x = w_0, w_1, \dots, w_r = y$，给出$L(G')$中的路径$a, e_1, \dots, e_r, b$，因为相邻的边有一个公共端点。反过来，设$a, f_1, \dots, f_s, b$是$L(G')$中的一条路径。那么$f_1$包含$x$，$f_s$包含$y$，且相邻的边有一个公共端点。因此边$f_1, \dots, f_s$构成$G$的一个连通子图，其中包含$x$和$y$，而这个子图中有一条从$x$到$y$的路径。

第1部分如下：从$x$到$y$且避开$F$的路径，给出从$a$到$b$且避开$F$的路径，反过来也一样。对第2部分，$G$中边不相交的路径给出$L(G')$中内部顶点集不相交的路径。反过来，$L(G')$中内部不相交的路径所用的边在$G$中两两不相交，它们包含的$G$中的路径也是边不相交的。$L(G')$的分离集不包含$a$或$b$，所以它是$G$的边集。这样的集合的最小大小，就是第1部分所说的把$x$与$y$分离的最少边数。由@thm:kcon-menger的第2部分，它等于从$x$到$y$的边不相交路径的最大条数。
:::

::: check chk:ecol-line-graphs
1. 画出$L(K_{1,4})$和$L(P_5)$，其中$P_5$是具有五个顶点的路径。
2. 一个图的度数为$3, 3, 2, 2, 2$，有六条边。它的线图有多少条边？
3. 为什么$L(G')$在@prop:ecol-menger-edge中需要新增边$a$和$b$，而不是使用$x$和$y$上的边？
:::

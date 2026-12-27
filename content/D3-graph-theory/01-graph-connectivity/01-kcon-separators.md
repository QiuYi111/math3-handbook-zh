---
title: 分离集与连通性
---

一个图$G$若任意两个顶点之间都由一条途径相连（@def:connected），就称为连通的。为衡量它的连通程度，我们统计必须去掉多少个顶点或边，它才会散架。对于一个顶点集合$S$，$G - S$是删去集合$S$中的顶点以及所有与它们相连的边后剩下的图。对于一个边集合$F$，$G - F$保留所有顶点，并删去集合$F$中的边。

## 连通性

::: definition def:kcon-separating-set (分离集)
如果$G - S$有不止一个连通分量，集合$S \subseteq V(G)$就是$G$的一个**分离集**。对于$S$外的两个顶点$x$和$y$，当$x$和$y$位于$G - S$的不同连通分量中时，集合$S$将$x$与$y$分离。
:::

::: lean def:kcon-separating-set
:::

将$x$与$y$分离的集合与每一条从$x$到$y$的路径都有交，反过来也成立。如果$x$与$y$相邻，那么没有其他顶点的集合能把它们分开。在@fig:kcon-opening中，集合$\{d\}$将$a$与$e$分离，集合$\{a, c\}$将$b$与$d$分离。

::: definition def:kcon-connectivity (连通性)
图$G$的**连通度**$\kappa(G)$是使得$G - S$不连通或只有一个顶点的集合$S \subseteq V(G)$的最小大小。
:::

::: lean def:kcon-connectivity
:::

第二种情况是为了完全图而设。没有顶点集能使$K_n$不连通，因为$K_n - S$仍是一个完全图；而去掉$n - 1$个顶点后，$K_n$只剩一个顶点。所以$\kappa(K_n) = n - 1$。其他任何图$G$都有两个不相邻的顶点$x, y$，而$V(G) \setminus \{x, y\}$能将它们分开。所以$\kappa(G) \le n - 2$，且$\kappa(G)$是分离集的最小大小。

::: definition def:kcon-k-connected (k-连通图)
一个图 $G$ 是 **k-连通图**，当它包含超过 $k$ 个顶点，并且对于任意包含少于 $k$ 个顶点的顶点集合 $S$，其剩余部分 $G - S$ 仍保持连通。
:::

::: lean def:kcon-k-connected
:::

所以$G$是$k$-连通的，当且仅当$\kappa(G) \ge k$；$\kappa(G)$是使$G$为$k$-连通的最大$k$。一个图是2-连通的，当且仅当它至少有3个顶点，且去掉任何一个顶点后仍连通。

## 边连通性

道路和城镇一样可能失效。对于满足$\varnothing \ne X \ne V(G)$的顶点集合$X$，边割$[X, \overline{X}]$是一个端点在$X$中、另一个端点在补集$\overline{X} = V(G) \setminus X$中的边的集合。删去$[X, \overline{X}]$后，$X$与$\overline{X}$之间没有边了，因此$G$不连通。

::: definition def:kcon-edge-connectivity (边连通性)
至少有2个顶点的图$G$的**边连通度**$\kappa'(G)$是使$G - F$不连通的边集$F$的最小大小。如果图至少有两个顶点，并且对任意少于$k$条边的边集$F$，$G - F$都连通，那么该图是**k-边连通图**。
:::

::: lean def:kcon-edge-connectivity
:::

使$G$不连通的最小集合$F$是一个边割：如果$X$是$G - F$的一个连通分量的顶点集，那么$[X, \overline{X}] \subseteq F$，并且由$F$的选取可知等号成立。桥是大小为1的边割，所以至少有2个顶点的连通图是2-边连通的，当且仅当它没有桥。

## Whitney定理

设$\delta(G)$为最小度数。度数为$\delta(G)$的顶点所连的边构成一个边割，去掉这些边会使该顶点孤立。所以当$G$至少有2个顶点时，$\kappa'(G) \le \delta(G)$。由Whitney的下一定理@whitney1932可知，顶点割集至多和边割集一样大。

::: theorem thm:kcon-whitney-inequality (Whitney定理) {lean="none: this library has only the bound of the edge connectivity by the least degree, not the bound of the connectivity by the edge connectivity"}
每个顶点数至少为2的图$G$都满足
$$ \kappa(G) \le \kappa'(G) \le \delta(G) . $$ {#eq:kcon-whitney}
:::

::: proof
第二个不等式已在上文证明。对于第一个不等式，设$[X, \overline{X}]$为一个边割，其大小为$k = \kappa'(G)$。若$X$中的每一个顶点都与$\overline{X}$中的每一个顶点相邻，则有$k = a(n - a)$与$a = \lvert X \rvert$，且$a(n - a) - (n - 1) = (a - 1)(n - a - 1) \ge 0$。因此$k \ge n - 1 \ge \kappa(G)$。

否则就有不相邻的 $x \in X$ 和 $y \in \overline{X}$。构造一个集合 $S$，每条割边对应其中一个顶点。对以 $x$ 为端点的割边，取它在 $\overline{X}$ 中的端点；对其他割边，取它在 $X$ 中的端点。于是 $\lvert S \rvert \le k$。$x$ 和 $y$ 都不在 $S$ 中，因为 $xy$ 不是边。从 $x$ 到 $y$ 的路径经过一条割边 $uv$，其中 $u \in X$；若 $u = x$，则 $v \in S$，若 $u \ne x$，则 $u \in S$。所以 $S$ 把 $x$ 与 $y$ 分开了，且 $\kappa(G) \le \lvert S \rvert \le k$。
:::

两个不等式都可以是严格的。在由 @fig:kcon-whitney-strict 表示的图中，顶点 $v$ 单独就是一个分离集，所以 $\kappa = 1$。每条边割至少有两条边，所以 $\kappa' = 2$，并且 $\delta = 3$。

::: figure fig:kcon-whitney-strict {fig=d3-kcon-whitney-strict width=0.8}
两个$K_4$和一个顶点$v$，该顶点在每侧各有两个邻点。移除$v$会使图断开，因此$\kappa = 1$。虚线边构成最小边割集，因此$\kappa' = 2$。每个顶点的度数至少为3，因此$\delta = 3$。
:::

## 一些取值

::: example
圈 $C_n$ 去掉一个顶点后仍然连通，而圈上两个不相邻的顶点会把它分开。所以 $\kappa(C_n) = 2$，对 $C_3 = K_3$ 也是如此；由惠特尼不等式得 $\kappa'(C_n) = 2$。当 $n \ge 3$ 时，路 $P_n$ 满足 $\kappa(P_n) = \kappa'(P_n) = 1$。
:::

::: example
设 $G = K_{m,n}$，其中 $1 \le m \le n$ 且 $n \ge 2$，两侧为 $A$ 和 $B$。若 $S$ 不含 $a \in A$ 和 $b \in B$，则 $G - S$ 连通，因为每个顶点都与 $a$ 或 $b$ 相邻。所以分离集含有 $A$ 或 $B$，且 $A$ 分隔 $B$ 中的顶点。因此 $\kappa(K_{m,n}) = m$；又因为 $\delta = m$，由 @eq:kcon-whitney 得 $\kappa'(K_{m,n}) = m$。
:::

对超立方体 $Q_d$ 和彼得森图，该不等式分别给出 $\kappa(Q_d) \le d$ 和 $\kappa \le 3$。两者都取到等号。第 5 节证明了彼得森图的情形，$Q_d$ 的情形见 @exr:kcon-cube。计算机可以按集合大小依次尝试每个集合 $S$，但这大约需要 $2^n$ 次检验。

::: check chk:kcon-separators
1. 求由两个共用一个顶点的三角形拼成的图的 $\kappa$ 和 $\kappa'$。
2. 试遍由两个顶点组成的集合来求 $\kappa(Q_3)$：为什么这样的集合都不能使 $Q_3$ 断开？
3. 为什么一个$k$-连通图至少有 $k + 1$ 个顶点和至少 $k(k + 1)/2$ 条边？
:::

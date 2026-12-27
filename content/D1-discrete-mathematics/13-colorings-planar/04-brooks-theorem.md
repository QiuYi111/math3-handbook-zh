---
title: 布罗克斯定理
---

完全图和奇数圈达到了贪心界 $\chi(G) \le \Delta(G) + 1$。R. L. 布鲁克斯于1941年证明，没有其他连通图能达到这一界限 [@brooks1941]。我们陈述他的定理，并证明一个重要的特例。

## 该陈述

::: theorem thm:brooks (布罗克斯定理) {lean="none: Brooks's theorem is not in Mathlib; the regular case is a long proof"}
设$G$为一个连通图。若$G$既不是完全图，也不是奇数长度的环，则
$$ \chi(G) \le \Delta(G) . $$ {#eq:col-brooks}
:::

## 一个特殊情况

当某个顶点的度小于$\Delta(G)$时，贪心法的良好顺序很容易找到：最后给该顶点着色，其余顶点在其中一个邻接顶点仍未着色时进行着色。

::: proposition prop:col-brooks-nonregular (非正则图的布罗斯定理) {lean="none: needs greedy coloring in the order of decreasing distance to r; the proof is long"}
设$G$是一个连通图，其中有一个顶点$r$的度小于$\Delta(G)$。则$\chi(G) \le \Delta(G)$。
:::

::: proof
设 $\Delta = \Delta(G)$，设 $d(v)$为 $v$到 $r$的距离，该距离有限，因为 $G$是连通的。按距离从大到小排列顶点，使得离 $r$更远的顶点排在前面，且将 $r$置于最后。按此顺序运行贪心算法。

取一个顶点$v \ne r$。从$v$到$r$的一条最短路径首先连接到一个邻接顶点$u$，该边具有$d(u) = d(v) - 1$。这个$u$在顺序中出现在$v$之后，因此当$v$被染色时，它尚未被染色。所以，顶点$v$的至多$\deg(v) - 1 \le \Delta - 1$个邻接顶点在$v$被染色前已被染色，贪心算法给$v$分配的颜色至多为$\Delta$。顶点$r$是最后被处理的，它有$\deg(r) \le \Delta - 1$个邻接顶点，因此它也最多获得颜色$\Delta$。
:::

同样的思路也开启了拉兹斯（L. Lovász）完整定理的证明，你可以在@west2001第5.1节或@diestel2017第5.2节中阅读。

::: example ex:col-brooks-examples (布罗斯定理的应用)
1. 彼得森图连通、3-正则，既不是完全图也不是圈。由@thm:brooks得$\chi \le 3$，又因为它有5-圈，所以$\chi = 3$。
2. 轮图$W_5$连通且$\Delta = 5$，其轮缘上的顶点度数为$3 < 5$。由@prop:col-brooks-nonregular得$\chi(W_5) \le 5$。真值是4，所以该上界未必是精确的。
3. 立方图$Q_3$是3正则的，具有$\chi = 2$，远低于$\Delta = 3$。
:::

::: pitfall pit:col-brooks-connected (检查布罗斯定理的条件)
定理针对的是连通图。一个由三角形和一条长路组成的、有两个连通分量的图，其$\Delta = 2$，需用3种颜色。这不矛盾：三角形本身是一个完全的分量。此外，例外是奇圈本身，而不是含有奇圈的图：轮图$W_5$含有5-圈，定理仍适用于它。
:::

::: check chk:col-brooks
1. 对连通、正则度为4且不是$K_5$的图，@thm:brooks说明了什么？
2. 为什么@prop:col-brooks-nonregular不适用于圈$C_5$？
3. 给出一个具有$\Delta = 3$和$\chi = 4$的连通图。
:::

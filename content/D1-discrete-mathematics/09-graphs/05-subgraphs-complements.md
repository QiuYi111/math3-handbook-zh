---
title: 子图与补图
---

一个图里常常包含对某个问题很重要的更小的图：朋友间的三角关系、两座城市间的一条路、一个班的考试安排。本节用两种方式把“包含”说清楚，然后用补图把图翻转过来。

## 子图

::: definition def:subgraph (子图)
若$V(H) \subseteq V(G)$且$E(H) \subseteq E(G)$，则图$H$是图$G$的**子图**。记作$H \subseteq G$。当$V(H) = V(G)$时，这个子图是[生成子图]{.idx}。
:::

::: lean def:subgraph
:::

子图保留一些顶点和一些边；保留的每条边都必须连同它的两个端点一起保留，因为$H$是一个图。生成子图保留所有顶点，去掉一些边。第11章寻找是树的生成子图，第12章寻找每个顶点的度都是1的生成子图。

::: definition def:induced-subgraph (诱导子图)
设$G = (V, E)$为图，$S \subseteq V$。由$S$**诱导**出的子图是图$G[S]$，其顶点集为$S$，边为$G$中两端都在$S$内的所有边。
:::

::: lean def:induced-subgraph
:::

所以$G[S]$是$G$以$S$为顶点集的最大子图：它能保留的边全都保留了。当$H = G[V(H)]$时，$H$是$G$的[诱导子图]{.idx}。@fig:subgraph-induced展示了二者的区别。

::: figure fig:subgraph-induced {fig=d1-subgraph-induced width=1.0}
左图：图$G$，有5个顶点和7条边。中图：子图$H$，顶点集为$S = \{1, 2, 3, 4\}$，有三条边$12$、$23$、$34$。$G$中的虚线边$14$和$13$连接$S$中的顶点，却不在$H$中，所以$H$不是诱导子图。右图：诱导子图$G[S]$，它保留了$G$中两端都在$S$内的全部五条边。
:::

有两种操作分别得到诱导子图和生成子图。对顶点$v$，图$G - v = G[V \setminus \{v\}]$删去$v$和所有以$v$为端点的边。对边$e$，图$G - e = (V, E \setminus \{e\})$删去$e$，保留它的两个端点。按顶点数作归纳的证明常常先删去一个顶点，@thm:graph-havel-hakimi的证明就是这样。

若$G[S]$是完全图，则顶点集$S$是[团]{.idx}；若$G[S]$没有边，则它是[独立集]{.idx}。在朋友关系图中，团是一组互相认识的人，独立集是一组互不相识的人。第14章说明，每个足够大的图都有一个大的团或大的独立集。

::: example ex:graph-subgraph-count (有多少个子图？)
$K_4$ 有多少个生成子图？生成子图是选择 6 条边的一个子集，因此共有 $2^6 = 64$ 个。$K_4$ 有多少个至少包含一个顶点的诱导子图？诱导子图是选择 4 个顶点的一个非空子集，因此共有 $2^4 - 1 = 15$ 个，每个都是完全图。
:::

## 补图

::: definition def:complement-graph (补图)
图$G = (V, E)$的**补图**是具有相同顶点集$V$的图$\overline{G}$，其中两个不同顶点相邻当且仅当它们在$G$中不相邻。
:::

::: lean def:complement-graph
:::

$G$的边和$\overline{G}$的边合在一起构成全部$\binom{n}{2}$对顶点，且没有任何一对同时属于两者。所以
$$ \lvert E(G) \rvert + \lvert E(\overline{G}) \rvert = \binom{n}{2} , \qquad \deg_G(v) + \deg_{\overline{G}}(v) = n - 1 $$ {#eq:graph-complement-counts}
对每个顶点$v$：其余$n - 1$个顶点中的每一个，都恰好在两个图之一中是$v$的邻居。补图的补图又是$G$。@fig:complement展示了一个有6条边的图及其有4条边的补图。$K_n$的补图是$n$个顶点上的空图。$G$中的一个团是$\overline{G}$中的一个独立集，反过来也成立。

::: figure fig:complement {fig=d1-complement width=0.75}
左图：图$G$，包含圈$1, 2, 3, 4, 5$和弦$13$。右图：其补图$\overline{G}$，其中四条边$14$、$24$、$25$、$35$用颜色标出，而$G$的边用浅色画出。两个图的边合起来是全部10对顶点，每个顶点在两个图中总共有4个邻居。
:::

在@fig:complement中，$G$中顶点$1, \dots, 5$的度数依次为$3, 2, 3, 2, 2$，而$\overline{G}$中为$1, 2, 1, 2, 2$，这与@eq:graph-complement-counts一致。有些图的形状和它们的补图相同。五边形$C_5$就是一个例子：它的补图是五角星，而五角星又是一个长度为5的圈。这样的图称为[self-complementary]{.idx}，@exr:graph-self-complementary找出了哪些$n$允许这样的图存在。

::: example ex:graph-complement-bipartite ($K_{p,q}$的补图)
$K_{p,q}$的补图在两侧之间没有边，因为$K_{p,q}$包含了所有这样的边。每侧内部的边全都保留，因为$K_{p,q}$没有其中的任何一条。所以它是$K_p$和$K_q$并排拼成，二者之间没有边。
:::

::: pitfall pit:graph-subgraph-not-induced (子图不必是诱导子图)
“图$G$含有三角形”的意思是$K_3$是它的子图。“图$G$含有$C_4$”指的是子图，所以$K_4$含有$C_4$，尽管$K_4$的任意4个顶点都不诱导出$C_4$。有些书用“包含”来表示诱导子图。要看清一句陈述用的是哪种意思。
:::

::: check chk:graph-subgraphs
1. 设$G$为图@fig:subgraph-induced中的图。求$G[\{3, 4, 5\}]$和$G - 3$。
2. $C_6$ 的补图有多少条边，它的度序列是什么？
3. 二部图的每个诱导子图都是二部图吗？每个子图都是吗？
:::

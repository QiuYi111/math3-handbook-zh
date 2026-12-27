---
title: 本章小结
---

- 图是一种模型：它保留事物及其相互之间的联系，而忽略其余部分。多重图可以在两个顶点之间有多条边，欧拉关于奇偶性的论证解决了柯尼斯堡七桥问题。
- 一个简单图 $G = (V, E)$ 是一个有限顶点集 $V$ 和顶点集 $V$ 的一组 2-子集构成的边集 $E$（@def:simple-graph）。顶点的度是与它相邻的顶点的个数（@def:degree）。
- 握手引理：所有顶点的度数之和为 $2m$（@thm:handshake），因此度数为奇数的顶点个数是偶数（@thm:odd-degree-even）。Havel-Hakimi 检验用来判定一个数列是否为某个图的度序列（@thm:graph-havel-hakimi，@alg:havel-hakimi）。
- 特殊图$K_n$、$P_n$、$C_n$、$K_{p,q}$、$Q_d$以及彼得森图可作例子和反例。如果图的顶点可以分成两部分，并且每条边都连接两部分中的顶点，这个图就是二部图（@def:bipartite-graph）。
- 子图保留一些顶点和边（@def:subgraph）。诱导子图 $G[S]$ 保留 $S$ 内部的所有边（@def:induced-subgraph）。补图 $\overline{G}$ 恰好由 $G$ 中没有的顶点对组成，因此每个顶点的度数变为 $n - 1 - \deg v$（@def:complement-graph）。
- 同构是顶点之间的双射，它把边映到边，把非边映到非边（@def:graph-isomorphism）。要证明两个图不同构，只需找到一个取值不同的不变量（@prop:isomorphism-invariants）。在 $n$ 个顶点上，有 $2^{\binom{n}{2}}$ 个标号图。
- 程序可以用邻接表存储图，共 $n + 2m$ 个条目；也可以用表格存储，共 $n^2$ 个单元格。`examples/D1/graphs` 的图类型使用列表（@alg:graph-type）。用 A1 的术语来说，邻接矩阵的幂可以数出途径的条数。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $V(G)$ | 图的顶点集 $G$ | @sec:simple-graphs |
| $E(G)$ | 图的边集 $G$ | @sec:simple-graphs |
| $N(v)$ | 顶点的邻域 $v$，其邻居的集合 | @sec:simple-graphs |
| $\deg(v)$ | 顶点的度，经过该顶点的边的数量 | @sec:simple-graphs |
| $\delta(G)$ | 图 $G$ 中顶点的最小度数 | @sec:simple-graphs |
| $\Delta(G)$ | 图中顶点的最大度数 $G$ | @sec:simple-graphs |
| $K_n$ | 完全图（含$n$个顶点） | @sec:special-graphs |
| $P_n$ | 有$n$个顶点的路径图 | @sec:special-graphs |
| $C_n$ | 有$n$个顶点的循环图 | @sec:special-graphs |
| $K_{p,q}$ | 具有$p$个和$q$个顶点的完全二部图 | @sec:special-graphs |
| $Q_d$ | 维度为$d$的超立方体，长度为$d$的二进制词的图 | @sec:special-graphs |
| $G[S]$ | 图$G$由顶点集$S$诱导出的子图 | @sec:subgraphs-complements |
| $\overline{G}$ | 图的补图 $G$ | @sec:subgraphs-complements |
| $G \cong H$ | 两个图是同构的 | @sec:isomorphism |

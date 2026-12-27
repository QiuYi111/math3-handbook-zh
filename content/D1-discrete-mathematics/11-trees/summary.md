---
title: 本章小结
---

- 一棵树是无环且连通的图，一个森林是无环的图（@def:tree，@def:forest）。一个具有$n$个顶点和$c$个连通分量的森林有$n - c$条边。
- 一棵树有六种等价描述：连通且无环；任意两点间有唯一路径；连通且有$n - 1$条边；无环且有$n - 1$条边；连通且每条边都是桥；无环，且每新增一条边都会形成一个环（@thm:tree-characterizations）。
- 一个至少有2个顶点的树至少有2个叶节点（@def:leaf，@prop:tree-two-leaves）。删除一个叶节点会得到一个树，这是对树进行归纳的步骤。
- 每一个连通图都有一个生成树（@def:spanning-tree，@thm:spanning-tree-exists）。一条在生成树之外的边会形成一个环，而这个环中的任意一条边都可以被替换出去。
- 一个割中的最轻边位于最小生成树中（@def:minimum-spanning-tree，@thm:cut-property）。Kruskal算法按边的权重从小到大选取边，并保留那些不会形成环的边（@thm:kruskal-correct）。使用带大小合并和路径压缩的并查集使循环检测变得高效（@alg:union-find）。Prim算法通过堆逐步扩展一棵树（@alg:prim）。
- 一棵有根树中，除根节点外，每个顶点都有一个父节点（@def:rooted-tree）。具有$n$个顶点的二叉树的数量由卡塔兰数$C_n$给出，一个具有$n$个顶点的二叉树的高度至少为$\log_2(n + 1) - 1$。
- Prüfer 码是长度为$n - 2$的词，其中每个顶点$v$出现$\deg v - 1$次（@def:pruefer-code，@prop:tree-code-degree）。这是一个双射，因此在$n$个标号顶点上共有$n^{n-2}$棵树（@thm:cayley-formula）。
- 拉普拉斯矩阵的行列式可以用来计算任意图的生成树数量。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\tau(G)$ | 图$G$的生成树个数 | @sec:spanning-trees |

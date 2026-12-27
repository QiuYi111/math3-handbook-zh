---
title: 本章小结
---

- 一条途径是从一个顶点沿着边走到另一个顶点。迹不重复任何边，路不重复任何顶点，而圈是长度至少为3的闭途径，只重复它的第一个顶点（@def:walk，@def:trail，@def:path，@def:cycle）。从$u$到$v$的每条途径都包含一条从$u$到$v$的路（@prop:walk-contains-path）。
- 可达性是一种等价关系，其等价类是图的连通分量（@def:connected，@def:connected-component）。一个有$n$个顶点和$m$条边的图至少有$n - m$个连通分量。
- 距离$d(u, v)$是某条最短路径的长度。（@def:graph-distance）广度优先搜索使用一个队列，能在时间上与$n + m$成正比地求出从一个顶点出发到所有其他顶点的距离。（@alg:bfs，@thm:bfs-distance）
- 深度优先搜索会沿一条路尽量往前走，然后回溯（@alg:dfs）。不在其树中的每条边都连接一个顶点到它的祖先，这一性质可以找出桥（@def:bridge）。
- 一个连通多重图有欧拉回路，当且仅当所有顶点的度都是偶数；有欧拉迹，当且仅当至多有两个顶点的度是奇数（@thm:euler-trail）。希尔霍泽算法把闭迹拼接成一条回路（@alg:hierholzer）。
- 哈密顿回路访问每个顶点一次（@def:hamiltonian-cycle）。目前尚无快速的判定方法。一个具有$n \ge 3$个顶点且所有顶点度数至少为$n/2$的图是哈密顿图（@thm:dirac）。
- 一个图是二部图当且仅当它没有奇数长度的环（@thm:bipartite-odd-cycle）。广度优先搜索可以找出两个部分或发现一个奇数长度的环。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $d(u, v)$ | 两个顶点之间的距离，最短路径的长度 | @sec:breadth-first-search |

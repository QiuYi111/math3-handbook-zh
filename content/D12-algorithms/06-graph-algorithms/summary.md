---
title: 本章小结
---

- 有向图用邻接表存储，占$O(n + m)$空间；它的反图可在$O(n + m)$步内构造出来（@def:gra-digraph）。广度优先搜索找出一个顶点能到达的所有顶点。
- 深度优先搜索为每个顶点给出一个区间 $[d(u), f(u)]$（@def:gra-dfs-times）。这些区间要么相互嵌套，要么互不相交（@lem:gra-parenthesis）。$v$是$u$的后代，当且仅当在时刻 $d(u)$（@thm:gra-white-path）存在一条白色路径连接它们。边分成树边、后向边、前向边和交叉边。图有环，当且仅当存在后向边（@prop:gra-back-arc）。
- 无环图有拓扑序，完成时间从晚到早的顺序就是一种（@def:gra-topological，@thm:gra-topological-sort）。Kahn 算法每次删去源点，卡住不动时就报告存在环（@alg:gra-kahn，@prop:gra-kahn）。沿拓扑序，可以统计从$s$出发的路径，并在$O(n + m)$步内找出最小权重和最大权重（@alg:gra-dag-paths）。
- 相互可达是一种等价关系，它的等价类就是强连通分量，分量图是无环的（@def:gra-strong-component，@prop:gra-component-graph）。Kosaraju-Sharir 算法对$G$和$G^R$各搜索一次就能找到这些分量（@alg:gra-kosaraju，@thm:gra-kosaraju-sharir）；Tarjan 算法只搜索一次，借助低链接来找到它们（@alg:gra-tarjan-scc）。2-可满足性问题通过蕴含图的连通分量来判定。
- 当从$u$到$v$的某条路径上存在负环时，最短路径权重 $\delta(u, v)$ 为 $-\infty$（@def:gra-shortest-weight）。松弛操作保证每个估计值不小于 $\delta$（@def:gra-relax，@prop:gra-relaxation）。存在负边时，Dijkstra 算法可能失效（@pit:gra-dijkstra-negative）。Bellman-Ford 算法在 $O(n(n + m))$ 步内求出 $\delta(s, \cdot)$，或找出一条负环（@alg:gra-bellman-ford，@thm:gra-bellman-ford）。
- Floyd-Warshall 算法在第 $k$ 轮允许经过的中间顶点为 $1, \dots, k$，在 $O(n^3)$ 步内求出所有距离（@alg:gra-floyd-warshall，@thm:gra-floyd-warshall）。Johnson 的重赋权 $w(u, v) + h(u) - h(v)$ 保持最短路径不变，并使权重非负，接下来运行 $n$ 次 Dijkstra 算法即可（@prop:gra-johnson，@alg:gra-johnson）。
- 差分约束系统 $x_j - x_i \le b$ 有解，当且仅当它的约束图没有负环；有解时，$x_i = \delta(v_0, v_i)$ 就是一个解（@prop:gra-difference-constraints）。
- 在 Lean 中，`Digraph` 中的可达性就是 `Relation.ReflTransGen G.Adj`；相互可达是等价关系，几行就能证明。`extend_partialOrder` 是拓扑排序在序上的形式。

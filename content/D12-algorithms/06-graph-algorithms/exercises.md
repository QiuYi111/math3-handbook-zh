---
title: 练习
---

::: exercise exr:gra-classify-hand {level=1}
在顶点$1, \dots, 6$上运行@alg:gra-dfs-times，弧为$13, 14, 16, 21, 26, 32, 42, 45, 65$，各列表按升序排列。给出每个顶点的区间，把九条弧分类，并找出强连通分量。
:::

::: exercise exr:gra-topo-hand {level=1}
图有顶点$a, \dots, g$和弧$ac, bc, bd, ce, de, df, eg, fg$。按完成时间找出一个拓扑序，顶点和列表都按字母顺序排列；再用@alg:gra-kahn找出另一个。
:::

::: exercise exr:gra-bellman-ford-hand {level=1}
从$s$出发，在权值为$4, 2, -3, 2, 5, 1$的弧$sa, sb, ba, ac, bc, cb$上运行@alg:gra-bellman-ford，$s, a, b, c$的列表按这个顺序。给出每一趟之后的估计值以及父节点树。当$cb$的权重取什么值时，会出现负环？
:::

::: exercise exr:gra-count-orders {level=2}
1. 数一数弧为$ab, ac, bd, cd, de, df$的图的拓扑序个数。
2. 数一数由两条不相交路径组成的图的拓扑序个数，两条路径分别有$k$和$\ell$个顶点。
3. 证明@exr:gra-topo-hand的图有14个拓扑序。
:::

::: exercise exr:gra-acyclic-induction {level=2}
不用深度优先搜索，证明：有向图无环当且仅当它有拓扑序。先证明无环图有一个汇点，即出度为0的顶点，再对$n$用归纳法。
:::

::: exercise exr:gra-one-source {level=2}
证明：有向图中存在一个顶点能到达所有顶点，当且仅当它的分量图（@prop:gra-component-graph）恰好有一个源点。证明此时深度优先搜索中完成时间最大的顶点就是这样的顶点，并给出一个$O(n + m)$步的判定方法。
:::

::: exercise exr:gra-fw-negative {level=2}
在顶点为$1, 2, 3, 1$、权值为$1, 1, -3$的环上运行@alg:gra-floyd-warshall，并给出每轮之后的表格。为什么最后的表项可以小于每条路径的权重？证明权重为负的闭路径包含一个负环。
:::

::: exercise exr:gra-longest-path {level=2}
一个项目包含任务$A, B, C, D, E$，分别需要$3, 2, 4, 1, 2$天。$C$需要$A$和$B$，$D$需要$B$，$E$需要$C$和$D$。没有这种依赖关系的任务可以同时进行。把项目的最短完成时间转化为无环图上的最长路径，用@alg:gra-dag-paths求解，并指出哪些任务一旦延迟就会拖延整个项目。
:::

::: exercise exr:gra-shortest-cycle {level=2}
设所有权重都大于或等于0。求经过给定顶点$v$的环的最小权重，要求$O((n + m) \log n)$步内求出。再求任意环的最小权重，并给出所有权重都是1时更快的方法。
:::

::: exercise exr:gra-white-path {level=3}
1. 证明在@alg:gra-dfs-times的任何时刻，灰色顶点都构成搜索树中从根到当前顶点的一条路径。
2. 证明若将“white”替换为“not black”，则@thm:gra-white-path不成立。（尝试弧$wu, uw, wv$以及从$w$出发的搜索。）
:::

::: exercise exr:gra-kosaraju-variants {level=3}
1. 举例说明，如果@alg:gra-kosaraju的第二趟搜索在$G$而不是$G^R$上进行，就会失败。
2. 以一个例子说明，对 $G$ 按完成时间升序进行第二次遍历同样会失败。
3. 证明第一趟搜索可以在$G^R$上进行，第二趟在$G$上进行。
:::

::: exercise exr:gra-tarjan-correct {level=3}
证明@alg:gra-tarjan-scc能找出强连通分量。给出@sec:gra-strong的不变式，并证明：一个顶点在其调用结束时仍留在栈中，当且仅当它到达一个编号比它小的灰色顶点。
:::

::: exercise exr:gra-two-sat {level=3}
设一个2-可满足性公式的蕴含图为$H$。

1. 证明：$H$中存在从$a$到$b$的路径，当且仅当存在从$\lnot b$到$\lnot a$的路径。
2. 证明：若$x_i$和$\lnot x_i$在同一个强连通分量中，则这个公式无解。
3. 否则，证明按@sec:gra-strong的规则能给出一个解。
:::

::: exercise exr:gra-johnson-potential {level=3}
加权图的一个势（potential）是一个函数 $h$，满足对每条弧都有 $w(u, v) + h(u) - h(v) \ge 0$。用 @prop:gra-difference-constraints 证明：势存在当且仅当图中没有负环。证明 $w_h$ 的一棵最短路径树也是 $w$ 的一棵最短路径树，因此 Johnson 的重赋权法能保持最短路径。
:::

::: exercise exr:gra-tarjan-paper {level=4 source=tarjan1972}
塔扬（Tarjan）[@tarjan1972] 也用深度优先搜索找出无向图的双连通分量，其中使用一个数值 LOWPT。阅读该方法，并在两个共用一个顶点的三角形上运行它。比较 LOWPT 与 LOWLINK，后者是塔扬对@alg:gra-tarjan-scc中$\mathrm{low}$的称呼。
:::

::: exercise exr:gra-sharir-paper {level=4 source=sharir1981}
Sharir [@sharir1981] 给出了程序的两遍算法。阅读它，并与@alg:gra-kosaraju比较。在程序的流程图中，顶点是代码块，弧是跳转。证明每个循环都位于一个强连通分量内。找出一个包含两个嵌套循环的程序的连通分量。
:::

::: exercise exr:gra-bellman-routing {level=4 source=bellman1958}
Bellman [@bellman1958] 把从城市 $i$ 到城市 $N$ 的时间 $f_i$ 写成 $f_i = \min_{j \ne i} (t_{ij} + f_j)$、$f_N = 0$ 的解，其中 $t_{ij} \ge 0$。阅读他的逐次逼近法。证明第 $k$ 次近似是最多使用 $k + 1$ 条弧的最短时间，并证明若每个环的时间都为正，则解唯一。
:::

::: exercise exr:gra-floyd-warshall-paper {level=4 source=floyd1962}
Floyd 算法 [@floyd1962] 只有几行，Warshall 定理 [@warshall1962] 给出了布尔版本。把该算法翻译成@alg:gra-floyd-warshall的记号。然后把对 $k$ 的循环放到最内层，并证明对于权为 1 的弧 $12, 24, 43$，结果是错的。
:::

::: exercise exr:gra-aspvall-paper {level=4 source=aspvall1979}
Aspvall、Plass 和 Tarjan [@aspvall1979] 在线性时间内判定 2-可满足性。用他们的方法求解$(x_1 \lor x_2) \land (\lnot x_1 \lor x_3) \land (\lnot x_2 \lor \lnot x_3) \land (x_1 \lor \lnot x_3)$。然后阅读他们如何处理带量词的公式。
:::

::: exercise exr:gra-giant-compute {level=2 compute=true}
在$n = 10^4$个顶点上构造随机有向图，每条弧 $(u, v)$（$u \ne v$）以概率 $c/(n - 1)$ 出现，取 $c = 0.5, 0.8, 1, 1.2, 1.5, 2, 3$。用 `TarjanSCC` 或 `Kosaraju` 求最大强连通分量的大小。将它与$\theta^2 n$比较，其中$\theta > 0$对 $c > 1$ 的情形求解了$\theta = 1 - e^{-c\theta}$[@karp1990]。
:::

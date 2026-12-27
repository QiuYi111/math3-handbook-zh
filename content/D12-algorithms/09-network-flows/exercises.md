---
title: 练习
---

::: exercise exr:flw-check-flow {level=1}
考虑@fig:flw-opening的网络。下面两个函数中哪一个是流？对于是流的那个，给出它的值。对于另一个，指出@def:flw-flow中的哪几条条件不满足，以及在哪里不满足。

1. $sa \mapsto 5$, $sb \mapsto 8$, $ba \mapsto 2$, $ac \mapsto 4$, $ad \mapsto 3$, $bd \mapsto 6$, $dc \mapsto 3$, $ce \mapsto 7$, $df \mapsto 6$, $ef \mapsto 1$, $et \mapsto 6$, $ft \mapsto 7$.
2. 把图中$ad$和$bd$上的流量分别改为 2 和 7 后得到的流。
:::

::: exercise exr:flw-cut-capacities {level=1}
列出@fig:flw-residual中网络的所有割及其容量。对于图中值为 2 的流，计算穿过每个割的净流量，并验证@lem:flw-cut-flow。哪些割是最小割？
:::

::: exercise exr:flw-ford-fulkerson-hand {level=1}
在零流状态下，对@fig:flw-opening的网络运行@alg:flw-edmonds-karp。搜索按字母顺序遍历每个顶点的出邻点。给出每条增广路径及其残差容量、最终流以及@alg:flw-min-cut的最小割。
:::

::: exercise exr:flw-min-cut-from-flow {level=2}
设$f$为一个最大流，设$S_f$为$s$在$N_f$中可达的顶点集合，设$T_f$为可达$t$在$N_f$中的顶点集合。

1. 证明：对每个最小割$(S, T)$，都有$S_f \subseteq S$。并由此得出，$S_f$对所有最大流都相同。
2. 证明$(V \setminus T_f, T_f)$是一个最小割，并且对每个最小割$(S, T)$，都有$T_f \subseteq T$。
3. 证明：最小割唯一，当且仅当$S_f \cup T_f = V$。
:::

::: exercise exr:flw-vertex-capacities {level=2}
假设每个顶点$v \ne s, t$还有一个容量$c(v)$，即流经它的流量的上限。将每个顶点拆成两个，把问题化为普通网络。然后证明关于顶点的 Menger 定理：设图$G$没有弧$(s, t)$。从$s$到$t$且两两不共享内部顶点的路径的最大条数，等于除去$s$和$t$后，使其移除后从$s$到$t$不再有路径的最少顶点数。
:::

::: exercise exr:flw-multi-source {level=2}
网络有多个源点 $s_1, \dots, s_k$ 和多个汇点 $t_1, \dots, t_l$。流在所有其他顶点处满足守恒性，其值等于所有源点的总净流出量。将最大流问题化归为只有一个源点和一个汇点的情形。如何处理每个源点的供应上限？
:::

::: exercise exr:flw-decomposition {level=2}
设$f$为一个网络中的流，该流没有进入$s$的弧，也没有离开$t$的弧。证明$f$可表示为至多$m$个流的和，每个流沿从$s$到$t$的路径或绕一个环以恒定流量传输。这些路径上的流量之和为$|f|$。证明一个整数$f$可分解为若干个整数部分。
:::

::: exercise exr:flw-konig-matrix {level=2}
在一个由 0 和 1 组成的矩阵中，“线”指一行或一列。用@prop:flw-konig证明：覆盖所有 1 所需的最少线条数，等于两两不同行的 1 的最大个数。求由$1100$、$1000$、$0111$、$1000$这四行组成的矩阵的这两个数。
:::

::: exercise exr:flw-distances-to-t {level=3}
设$\bar d_f(v)$为$v$到$t$在$N_f$中的距离。证明：对任意顶点$v$，@alg:flw-edmonds-karp的一次增广不会使$\bar d_f(v)$变小。仿照@lem:flw-distances的证明，并指出哪里用到了增广路径是最短路径。
:::

::: exercise exr:flw-menger-undirected {level=3}
证明无向图的边形式的 Menger 定理：从$s$到$t$的互不共享边的路径的最大条数，等于使$s$与$t$不连通所需移除的最少边数。把每条边$uv$换成两条弧$(u, v)$和$(v, u)$，并说明当一条流同时用到这两条弧时怎么处理。
:::

::: exercise exr:flw-lower-bounds {level=3}
每条弧现在还有一个下界$\ell(u, v) \le c(u, v)$，并且环流除了满足需求之外，还必须满足$\ell(u, v) \le f(u, v) \le c(u, v)$。把这个问题的环流化为带需求、没有下界的环流问题（@def:flw-circulation）。然后增加一条弧$(t, s)$，判断是否存在从$s$到$t$且满足下界的流。
:::

::: exercise exr:flw-elimination {level=3}
在@sec:flw-applications的球队淘汰网络中，假设最大流小于其余球队之间的剩余比赛总场数。设$R$是对应于最小割$(S, T)$的集合$S$中的球队集合。证明：集合$R$中的球队当前已有的胜场加上它们彼此之间的比赛场数超过$|R| W$，因此集合$R$中某支球队的最终胜场超过$W$。把这个结论应用于四支球队$A, B, C, D$，它们的胜场数分别为$18, 17, 17, 15$。$A$与$B$之间还剩一场，$A$与$C$之间还剩一场，$B$与$C$之间还剩两场，$D$与其他每支球队之间各剩一场。$D$会被淘汰吗？
:::

::: exercise exr:flw-hall-deficiency {level=3}
设$G$是一个二部图，其两部分为$U$和$W$。从@prop:flw-hall证明中的最小割可得，最大匹配的大小为
$$|U| - \max_{X \subseteq U} \bigl( |X| - |N(X)| \bigr).$$
检查公式@fig:flw-matching。
:::

::: exercise exr:flw-ford-paper {level=4 source=ford1956}
Ford 与 Fulkerson [@ford1956] 把流看作从$s$到$t$的路径上的流之和。设没有弧进入$s$，也没有弧离开$t$。证明：在容量限制下，这类路径流量之和的最大值，等于@def:flw-flow意义下的流的最大值。然后在文中找出是谁向作者提出了这个问题。
:::

::: exercise exr:flw-elias-paper {level=4 source=elias1956}
Elias、Feinstein 与 Shannon [@elias1956] 把割表述为这样的弧集：去掉它后，从源点到汇点不再有路径。证明：每个按包含关系极小的这类集合，都是某个$s$-$t$割$(S, T)$的前向弧集。由此得出：当所有容量都为正时，他们的最小值等于@def:flw-cut的最小值。
:::

::: exercise exr:flw-edmonds-karp-paper {level=4 source=edmonds1972}
兰兰和本[@edmonds1972]也研究沿残差容量最大的路径进行增广的规则。当容量为整数且最大流量为$|f^*|$时，证明这样的路径具有至少$(|f^*| - |f|)/(2m)$的残差容量。由此得出该规则会进行$O(m \log |f^*|)$次增广，并给出一种寻找此类路径的方法。
:::

::: exercise exr:flw-history {level=4 source=schrijver2002}
阅读斯里弗@schrijver2002的叙述。哈里斯和罗斯研究了哪一个网络？他们为谁研究？他们希望找到什么？运输问题提出了什么问题？它与流量有什么关系？最大流最小割定理的第一个证明是什么时候完成的？
:::

::: exercise exr:flw-dinitz-paper {level=4 source=dinitz2006}
Dinitz [@dinitz2006] 用分层网络描述了他 1970 年的算法。证明@sec:flw-edmonds-karp中的结论：在@alg:flw-dinitz的每一阶段之后，距离$d_f(t)$都会增大，因此至多有$n - 1$个阶段。
:::

::: exercise exr:flw-random-compute {level=2 compute=true}
构造有$n = 250, 500, 1000, 2000$个顶点的随机网络，其中每个顶点指向 5 个随机顶点，容量在 1 到 100 之间随机取值。取源点为 0，汇点为$n - 1$。运行`EdmondsKarp`和`Dinitz`，统计增广次数、阶段数和路径数。把结果与@thm:flw-edmonds-karp和$n - 1$给出的阶段数上界$nm$作比较。
:::

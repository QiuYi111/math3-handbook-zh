---
title: Dirac与Ore
---

D1将哈密顿环定义为经过所有顶点的环（@def:hamiltonian-cycle）。我们为有这种环的图命名，也为完成同样任务但不返回的路径命名。

::: definition def:ham-hamiltonian-path (哈密顿路径与哈密顿图)
图$G$的**哈密顿路径**是包含$G$每个顶点的路径。**哈密顿图**是有哈密顿圈的图。**可迹图**是有哈密顿路径的图。
:::

::: lean def:ham-hamiltonian-path
:::

哈密顿图是可迹的：去掉环上的一条边即可。反之不成立。路径$P_n$是可迹的，而当$n \ge 3$时它根本没有环。这两个问题很接近，有一个技巧能把第二个问题转化为第一个问题。*连接*$G \vee K_1$是图$G$加上一个新顶点$y$，它与$G$的每个顶点都相邻。

::: proposition prop:ham-traceable (从环得到路径)
一个至少有$G$的图是可迹的，当且仅当$G \vee K_1$是哈密顿图。
:::

::: proof
设$v_1, \dots, v_n$是$G$的一条哈密顿路径。那么$y, v_1, \dots, v_n, y$是$G \vee K_1$的一个哈密顿环。反之，从$G \vee K_1$的一个哈密顿环中去掉$y$。剩下的是经过$G$所有顶点的一条路径。
:::

::: lean prop:ham-traceable
:::

## 交叉论证

在D1中，Dirac定理的证明有一步起了关键作用。一条经过部分顶点的路径，如果两端有很多邻居，就能闭合成经过同样顶点的环。我们把这关键一步单独拿出来。

::: lemma lem:ham-crossing (交叉引理) {lean="none: the crossing argument on a Hamiltonian path is long; the D1 proof of Dirac's theorem has about 200 lines"}
设$G$有$n \ge 3$个顶点，设$v_1, \dots, v_n$是$G$的一条哈密顿路径。若$v_1$与$v_n$不相邻且$\deg(v_1) + \deg(v_n) \ge n$，则$G$是哈密顿图。
:::

::: proof
设$A$是由满足$v_1 v_{i+1} \in E(G)$的索引$i$组成的集合，设$B$是由满足$v_i v_n \in E(G)$的索引$i$组成的集合。$v_1$的每个邻居都是某个满足$1 \le i \le n - 2$的$v_{i+1}$，因为$v_1 v_n$不是边。同样，$v_n$的每个邻居都是某个满足$2 \le i \le n - 1$的$v_i$。所以$A$和$B$是$\{1, \dots, n - 1\}$的子集，且
$$ \lvert A \rvert + \lvert B \rvert = \deg(v_1) + \deg(v_n) \ge n > n - 1 . $$
所以某个索引$i$同时属于两个集合。那么$v_1 v_{i+1}$和$v_i v_n$是边，且
$$ v_1, v_2, \dots, v_i, v_n, v_{n-1}, \dots, v_{i+1}, v_1 $$
是一个哈密顿回路。
:::

@fig:ham-crossing展示了计数。端点在$v_1$的边画在直线之上，端点在$v_n$的边画在直线之下。其中两条边跨过同一个间隙$v_i v_{i+1}$，环跳过了这个间隙。

::: figure fig:ham-crossing {fig=d3-ham-crossing width=0.8}
交叉引理对于$n = 9$成立。顶点$v_1$的邻接点为$v_2, v_3, v_5, v_7, v_8$，因此$A = \{1, 2, 4, 6, 7\}$。顶点$v_9$的邻接点为$v_3, v_4, v_6, v_8$，因此$B = \{3, 4, 6, 8\}$。索引$4$同时属于两个集合，且该环用$v_1 v_5$和$v_4 v_9$替代虚线边$v_4 v_5$。
:::

## Ore的定理

Dirac要求每个顶点的度数都很大。Ore发现，证明只需要路径两端的度数大，而这两端不相邻 [@ore1960]。

::: theorem thm:ham-ore (Ore的定理) {lean="none: rests on the crossing lemma"}
设 $G$ 有 $n \ge 3$ 个顶点，且假设对任意两个不相邻的顶点 $u$ 和 $v$，都有 $\deg(u) + \deg(v) \ge n$。则 $G$ 是哈密顿图。
:::

::: proof
假设$G$不是哈密顿图。只要所得图仍是非哈密顿图，就不断向$G$添加边，设$H$是最终得到的图。添加边不会降低任何度数，所以$H$也满足条件。完全图$K_n$是哈密顿图，所以$H \ne K_n$。设$u$和$v$是$H$中不相邻的两个顶点。由$H$的选择，图$H + uv$有一个哈密顿环，且这个环用到边$uv$。从这个环中去掉边$uv$，就得到$H$中从$u$到$v$的一条哈密顿路径。由于$\deg_H(u) + \deg_H(v) \ge n$，@lem:ham-crossing表明$H$是哈密顿图，矛盾。
:::

兰兰定理如下：如果每个顶点的度数至少为$n/2$，那么每一对顶点的度数之和至少为$n$。奥尔条件更弱。取$K_{n-1}$与$n \ge 5$，并添加一个顶点$x$，使其与其中两个顶点相邻。一个不与$x$相邻的顶点$w$的度数为$n - 2$，因此$\deg(x) + \deg(w) = n$。奥尔定理适用，而兰兰定理不适用，因为$\deg(x) = 2 < n/2$。

界限$n$无法降低到$n - 1$。取两个完全图$K_{k+1}$，它们共享一个顶点$w$。该图有$n = 2k + 1$个顶点。两个不相邻的顶点位于不同的块中，每个顶点的度为$k$，因此度数之和为$2k = n - 1$。该图有一个割点$w$，且$G - w$有两个连通分支，所以$G$不存在哈密顿回路，由@prop:conn-hamilton-components可知。@exr:ham-ore-edges利用奥尔定理求出不含哈密顿回路的图的最大边数。

同样的方法也能得到哈密顿路径。若对任意两个不相邻的顶点都有$\deg(u) + \deg(v) \ge n - 1$，则$G \vee K_1$有$n + 1$个顶点，其中的度数之和至少为$n + 1$。Ore定理与@prop:ham-traceable表明$G$是可迹的。

::: check chk:ham-ore
1. 兰兰定理是否适用于$K_{3,3}$？是否适用于$K_{3,4}$？
2. 在证明@lem:ham-crossing时，为何索引$i = n - 1$不能属于$A$？
3. 向$K_5$添加两个顶点$x$和$y$，每个都与$K_5$的同样两个顶点$a$和$b$相邻。Ore定理适用吗？这个图是哈密顿图吗？
:::

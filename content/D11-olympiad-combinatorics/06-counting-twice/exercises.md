---
title: 练习
---

::: exercise exr:dbc-table {level=1}
一张 0-1 表有 12 行 9 列。每行有三个 1，并且对任意两列，恰好有一行在这两列上都是 1。(a) 证明每列有四个 1。(b) 写出这样一张表，以 @ex:dbc-grid 的 12 条线作为它的行。
:::

::: exercise exr:dbc-sum-sizes {level=1}
(a) 用两种方式数满足 $A \subseteq \{1, \dots, n\}$ 且 $i \in A$ 的数对 $(A, i)$，证明 $\sum_{A} \lvert A \rvert = n \, 2^{n-1}$，其中求和遍历所有子集 $A$。(b) 用同样的方法证明，当 $n \ge 2$ 时 $\sum_{A} \binom{\lvert A \rvert}{2} = \binom{n}{2} 2^{n-2}$。对 $n = 3$ 检验这两个等式。
:::

::: exercise exr:dbc-k33 {level=1}
(a) 对完全二分图 $K_{3,3}$ 检验 @eq:dbc-cherries：分别按中间点和端点来数它的樱桃。(b) 在 @fig:dbc-no-c4 的 Petersen 图中，证明两个不相邻的顶点恰有一个公共邻点。利用图中的计数：30 个樱桃，30 对不相邻的顶点，而每一对至多对应一个樱桃。
:::

::: exercise exr:dbc-triangles {level=1}
(a) 设 $T$ 是图的三角形个数。证明 $3T$ 等于对所有边 $uv$ 求和，求的是 $u$ 和 $v$ 的公共邻点个数。(b) 对完全图 $K_4$ 和图 @fig:dbc-cherries 分别计算等式两边。
:::

::: exercise exr:dbc-judges-small {level=1}
三位评委对四位选手进行评分，情况如@prop:dbc-judges所示。（a）证明至少有两位评委在至少两位选手上意见一致。（b）找出一个表格，使得任意两位评委在不超过两位选手上意见一致。
:::

::: exercise exr:dbc-chains-between {level=1}
(a) 集合 $\{1, \dots, 5\}$ 的子集的最大链中，有多少条同时经过 $\{1\}$ 和 $\{1, 2, 3\}$？(b) 设 $A \subseteq B \subseteq \{1, \dots, n\}$。证明同时经过 $A$ 和 $B$ 的最大链有 $\lvert A \rvert! \, (\lvert B \rvert - \lvert A \rvert)! \, (n - \lvert B \rvert)!$ 条。
:::

::: exercise exr:dbc-cycles-four {level=1}
检查 @ex:dbc-cycles 是否等于 $n = 4$。将 $\{1, 2, 3, 4\}$ 的 24 个排列按其循环数进行排序，并证明所有排列的循环数均为 $24 \bigl( 1 + \frac12 + \frac13 + \frac14 \bigr) = 50$。
:::

::: exercise exr:dbc-second-moment {level=2}
设 $n \ge 2$。（a）计算满足条件的三元组 $(\sigma, i, j)$，其中 $i \ne j$ 都是排列 $\sigma$ 的不动点，通过两种方法，证明 $\sum_k k (k - 1) \, p_n(k) = n!$。（b）推导出 $\sum_k k^2 \, p_n(k) = 2 \cdot n!$，并且随机排列的不动点个数 $X$ 的方差为 $\mathbb{E}[X^2] - \mathbb{E}[X]^2 = 1$。
:::

::: exercise exr:dbc-steiner {level=2}
假设$n$人组成三人委员会，使得每两人恰好共处一个委员会。使用@prop:dbc-design证明$n$除以6的余数为1或3。本章中哪些例子具有$n = 7$和$n = 9$？
:::

::: exercise exr:dbc-inversions {level=2}
一个排列 $\sigma$ 的 $\{1, \dots, n\}$ 的逆序对是指满足 $i < j$ 且 $\sigma(i) > \sigma(j)$ 的一对元素，如 @sec:ivt-permutations 所示。证明所有 $n!$ 排列的平均逆序对数为 $n(n - 1)/4$。（将每个排列与将相同数值按相反顺序排列的排列配对。）
:::

::: exercise exr:dbc-mantel-sharp {level=2}
(a) 对奇数 $n$，证明 $n$ 个顶点且不含三角形的图至多有 $(n^2 - 1)/4$ 条边。(b) 对每个 $n$，求一个不含三角形且有 $\lfloor n^2/4 \rfloor$ 条边的图。(c) 证明在 @ex:dbc-mantel 的证明中，当 $n$ 为偶数时，等号成立会迫使所有顶点的度数都是 $n/2$。
:::

::: exercise exr:dbc-ekr-star {level=2}
(a) 证明：@thm:dbc-ekr中 1 的星形族是一个相交族，它有$\binom{n-1}{k-1}$个集合。(b) 对于$k < n < 2k$，证明：所有$k$元子集组成的族是相交族，并且它比星形族更大。(c) 对于$n = 2k$，找出一个大小为$\binom{n-1}{k-1}$且不是星形族的相交族。（把每个$k$元子集与它的补集配对。）
:::

::: exercise exr:dbc-intersecting-all {level=2}
一个集合族$\{1, \dots, n\}$是相交的。证明它至多包含$2^{n-1}$个集合，并找出一个恰好包含$2^{n-1}$个集合的相交族。
:::

::: exercise exr:dbc-tournament {level=2}
一个包含$n$名选手的锦标赛是带边向量的完全图：每对选手之间，一人击败另一人。设$s_v$为$v$击败的选手人数。若三名选手中每人恰好击败另外两人中的一个，则称这三名选手构成一个循环三元组。证明循环三元组的个数为
$$ \binom{n}{3} - \sum_{v} \binom{s_v}{2} . $$
一个非循环的三元组中，恰好有一个人击败另外两人。
:::

::: exercise exr:dbc-random-judges {level=2 compute=true}
取 10000 个随机表格，每表有 $b = 5$ 名评委和 $a = 20$ 名参赛者，每个评分是通过或失败，概率为 $\frac12$。对每个表格计算 $k$，使用函数 `Agreement`（基于示例/ D11 / doublecount 或自编程序）。记录最小值和平均值 $k$，并与界值 $k \ge 8$（即 @prop:dbc-judges）进行比较。然后构建一个表格，包含 $a = 20$ 和 $k = 8$，来自恰好有两个通过的列。
:::

::: exercise exr:dbc-imo1989 {level=3}
设$n$和$k$是正整数，并设$S$是平面上$n$个点组成的集合。在$S$中，任意三点不共线，且对于$S$中的每个点$P$，$S$中至少有$k$个点到$P$的距离相等。证明$k < \frac12 + \sqrt{2n}$。这是 IMO 1989 第 3 题@imo1989。
:::

::: exercise exr:dbc-sperner {level=3}
(a) 由@thm:dbc-lym推出：$\{1, \dots, n\}$的子集组成的反链至多有$\binom{n}{\lfloor n/2 \rfloor}$个集合。(b) 对偶数$n$，证明等号成立时，反链必定是所有大小为$n/2$的集合组成的族。(c) 对$n = 3$，找出由同一大小的集合组成的、大小为 3 的两个反链。
:::

::: exercise exr:dbc-balanced {level=3}
设$x_1, \dots, x_n$为整数，其和为$s = qn + r$，其中$0 \le r < n$。证明
$$ \sum_{i=1}^{n} \binom{x_i}{2} \ge (n - r) \binom{q}{2} + r \binom{q + 1}{2} , $$
当$n - r$个$x_i$等于$q$，其余$r$个等于$q + 1$时取等号。（若$x_i \ge x_j + 2$，则将$x_i$替换为$x_i - 1$，将$x_j$替换为$x_j + 1$，并注意和的变化。）用此方法检验@ex:dbc-overlap的整数结论。
:::

::: exercise exr:dbc-bipartite-c4 {level=3}
一个二部图的两部分各有$n$个顶点，且不含长度为4的环。证明它至多有$\frac{n}{2} \bigl( 1 + \sqrt{4n - 3} \bigr)$条边。验证芬诺平面的关联图满足这一上界：一边是7个点，另一边是7条线，若某个@fig:dbc-opening为1，就在对应的点和线之间连一条边。
:::

::: exercise exr:dbc-max-cyclic {level=3}
用@exr:dbc-tournament证明：有$n = 2m + 1$名选手的竞赛图上至多有$\frac{n (n^2 - 1)}{24}$个循环三元组。找出一个有5名选手、5个循环三元组的竞赛图。
:::

::: exercise exr:dbc-unit-distances {level=3}
设平面上有 $n$ 个点。证明至多有 $\frac{n}{4} \bigl( 1 + \sqrt{8n - 7} \bigr)$ 对点之间的距离为 1。（半径为 1 的两个不同圆至多相交于两点。）
:::

::: exercise exr:dbc-kst {level=4 source=kovari1954}
设 $t \ge 2$，且一个含 $n$ 个顶点的图中没有 $K_{t,t}$：任意 $t$ 个顶点没有 $t$ 个公共邻居。证明该图至多有
$$ \frac12 (t - 1)^{1/t} \, n^{2 - 1/t} + \frac12 (t - 1) \, n $$
条边。计算满足条件的对 $(v, T)$ 的个数，其中 $T$ 是 $v$ 的 $t$ 个邻居组成的集合。
:::

## 讨论

- 本章的每个证明中，计数的一侧是精确的，另一侧是一个界。选三个证明，和朋友讨论哪一侧是精确计数，哪一侧是界。你能从题目的陈述猜出应该对哪一组对象计数吗？
- @thm:dbc-lym和@prop:dbc-fixed-points都可以看作期望。讨论概率语言在什么情况下使双重计数更容易被发现，又在什么情况下使其更难被发现。
- 教兰兰证明@prop:dbc-judges。从@fig:dbc-judges中的表格开始，让你的朋友一列一列地数出一致项，然后问：有多少对评委有共同的同意项？
- 一个小项目：编写一个程序，搜索具有$n$个顶点且不含4圈、边数尽可能多的图，对于$n = 5, 6, \dots, 10$。将你的最优图与界@prop:dbc-no-c4进行比较。

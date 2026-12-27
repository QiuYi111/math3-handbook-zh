---
title: 练习
---

::: exercise exr:col-small-graphs {level=1}
求每个图的色数。在每种情形下，给出一种染色方案以及下界的论证。

1. 完全二部图 $K_{2,3}$。
2. 轮图 $W_6$：一个中心顶点与六边形圈 $C_6$ 的六个顶点相连。
3. 彼得森图。（它的外层顶点是 $0, \dots, 4$，边为 $\{i, i+1 \bmod 5\}$；内层顶点是 $5, \dots, 9$，边为 $\{5 + i, 5 + (i + 2 \bmod 5)\}$；辐条为 $\{i, 5 + i\}$。）
4. $C_5$ 的补图，其中两个顶点相连当且仅当它们在圈上不相邻。
:::

::: exercise exr:col-greedy-run {level=1}
图 $G$ 的顶点为 $1, \dots, 6$，边为 $12, 13, 23, 34, 45, 46, 56$。

1. 按顺序 $1, 2, 3, 4, 5, 6$ 和顺序 $5, 6, 4, 1, 2, 3$ 分别运行 @alg:greedy-coloring。每种顺序各用了多少种颜色？
2. 求 $\chi(G)$。
3. 按 Welsh–Powell 顺序排列顶点，并计算界 @eq:col-welsh-powell。
:::

::: exercise exr:col-euler-check {level=1}
1. 一个连通平面图有 8 个顶点，每个面的长度都是 3。它有多少条边和多少个面？
2. 一个连通的平面图有12条边和5个面。它有多少个顶点？
3. 画一个具有5个顶点和7条边的平面图，列出其面及其边长，并验证边长之和为$2e$，且满足$v - e + f = 2$。
:::

::: exercise exr:col-edge-small {level=1}
求每个图的色指数，并给出边着色及下界。

1. 有6个顶点的路径。
2. 完全图 $K_4$ 和完全图 $K_5$。
3. 完全二部图 $K_{2,3}$。
4. 轮图 $W_4$：一个中心顶点与四边形圈 $C_4$ 的四个顶点相连。
:::

::: exercise exr:col-euler-components {level=2}
设$G$为一个平面图，有$v$个顶点，$e$条边，$f$个面和$k$个连通分量。

1. 证明 $v - e + f = 1 + k$。（提示：像 @thm:euler-formula 中那样对 $e$ 进行归纳，注意证明过程中的变化之处。）
2. 证明：对每个满足 $v \ge 3$ 的平面图，无论连通与否，@prop:planar-edge-bound 中的界 $e \le 3v - 6$ 都成立。（提示：对每个至少有 3 个顶点的连通分量应用该结论，并单独处理所有连通分量至多有 2 个顶点的图。）
:::

::: exercise exr:col-petersen-nonplanar {level=2}
含圈的图的圈长是指它最短圈的长度。

1. 设 $G$ 是连通平面图，它含有圈，且圈长为 $g \ge 3$。证明 $e \le \frac{g}{g - 2}(v - 2)$。
2. 验证情形 $g = 3$ 和 $g = 4$ 分别给出 @prop:planar-edge-bound 中的两个界。
3. 彼得森图满足 $v = 10$、$e = 15$，且圈长为 5。证明它不是平面图。
:::

::: exercise exr:col-random-orders {level=2 compute=true}
编写一个程序：在 Welsh–Powell 顺序以及由带种子生成器产生的 $T$ 个随机顺序上运行 @alg:greedy-coloring，并报告找到的最少颜色数，做法同 `BestOfRandomOrders` 在 `examples/D1/coloring` 中一样。

1. 在顶点数为 $2m$ 的皇冠图上，分别对 $m = 4, 8, 16$ 和 $T = 100$ 运行该程序。它能找到 2 种颜色吗？
2. 在彼得森图和 $C_5$ 的 Mycielski 图上运行该程序（见 @exr:col-mycielski），它们的色数分别是 3 和 4。随机顺序找到色数的频率是多少？
3. 对于 50 个顶点的随机图，其中每一对顶点以概率 $1/2$ 相连，把找出的最好颜色数与 $\Delta + 1$ 比较，并与界 @eq:col-welsh-powell 比较。
:::

::: exercise exr:col-lean-cycle {level=2 lean=true}
在 Lean 中使用 Mathlib，`SimpleGraph.cycleGraph n` 是 `Fin n` 上的圈图，`G.chromaticNumber` 是 `ℕ∞` 中的色数。定理 `SimpleGraph.chromaticNumber_cycleGraph_of_odd` 表明：当 `2 ≤ n` 且 `Odd n` 时，有 `(cycleGraph n).chromaticNumber = 3`。

1. 陈述并用 Lean 证明 `(SimpleGraph.cycleGraph 7).chromaticNumber = 3`。
2. 定理 `SimpleGraph.Colorable.mono_left` 表明：可 `n`-着色图 `G'` 的子图 `G ≤ G'` 也是 `n`-可着色的。利用它证明：在 `Fin 5` 上的图 `G ≤ completeGraph (Fin 5)` 是 5-可着色的。
3. 说明第 2 部分如何与 @ex:col-wheel 后面的注记相吻合。
:::

::: lean exr:col-lean-cycle
:::

::: exercise exr:col-lean-bipartite {level=3 lean=true}
定理 `SimpleGraph.Walk.three_le_chromaticNumber_of_odd_loop` 表明：含有奇数长度闭途径的图，其色数至少为 3。

1. 在 Mathlib 中找出这个定理以及 `SimpleGraph.Walk` 的定义，并用文字说明什么是奇数长度的闭途径。
2. 用 Lean 证明：`Fin 3` 上的完全图色数至少为 3，并给出一个长度为 3 的闭途径。
3. 奇数长度的闭途径不一定是圈。在纸上证明：每个奇数长度的闭途径都包含一个奇数长度的圈，从而使该定理与 @cor:col-three-odd-cycle 一致。
:::

::: lean exr:col-lean-bipartite
:::

::: exercise exr:col-degeneracy {level=3}
一个图$G$是$d$-退化的，如果其每个至少包含一个顶点的子图都存在一个度数至多为$d$的顶点。

1. 证明：$d$-退化图的色数满足 $\chi(G) \le d + 1$。（提示：反复删去度数最小的顶点，再按相反顺序染色。）
2. 证明平面图是 5-退化的，并由此再次得到 @prop:col-six-colors。
3. 证明树是 1-退化图，且一个 $d$-退化图含有 $n$ 个顶点时，至多有 $dn$ 条边。
4. 说明第 1 部分的界对每个图都不劣于 @thm:greedy-bound。
:::

::: exercise exr:col-five-color {level=3}
完整地写出 @thm:five-color 的证明。

1. 说明 $G - v$ 为什么是平面图，以及 $v$ 的邻点的顺时针顺序为什么是确定的。
2. 在情形 $v_3 \in K$ 下，证明路径 $P$ 与边 $v v_1$ 和 $v v_3$ 构成一个圈。
3. 说明为什么 $v_2$ 和 $v_4$ 不在 $C$ 上，以及为什么 $G - v$ 中从 $v_2$ 到 $v_4$ 的每条路径都与 $C$ 相交。
4. 证明中在哪里用到了链 $K$ 用的是颜色 1 和 3，而不是颜色 1 和 2？
5. 把证明改写成一种给平面图进行 5-着色的算法，并估计它的步数。
:::

::: exercise exr:col-platonic {level=3}
正多面体的面是 $p \ge 3$ 边形，每个顶点处有 $q \ge 3$ 个面相遇。它的图是一个连通平面图，是 $q$-正则的，且每个面的长度为 $p$。

1. 证明 $qv = 2e = pf$。
2. 利用 @thm:euler-formula 证明 $\frac{1}{p} + \frac{1}{q} = \frac12 + \frac1e$。
3. 推出 $(p, q)$ 是 $(3, 3)$、$(3, 4)$、$(4, 3)$、$(3, 5)$ 和 $(5, 3)$ 之一，并在每种情形下求出 $v$、$e$ 和 $f$。与 @fig:platonic-graphs 比较。
4. 一个足球由五边形和六边形缝制而成，每个顶点处有三个面相接。证明它恰好有12个五边形。
:::

::: exercise exr:col-konig-edge {level=3}
设 $G$ 是一个二部图，其中每个顶点的度数都至少为 $d \ge 1$。

1. 利用霍尔定理（@thm:hall）证明 $G$ 有完美匹配。
2. 去掉这个完美匹配，并对 $d$ 用归纳法证明 $\chi'(G) = d$。
3. 利用第2部分，用3种颜色为立方体图$Q_3$进行边着色。
:::

::: exercise exr:col-mycielski {level=4 source=mycielski1955}
设 $G$ 是一个顶点为 $x_1, \dots, x_n$ 的图。Mycielski 图 $M(G)$ 的顶点为 $x_1, \dots, x_n$，新增顶点 $y_1, \dots, y_n$，再加一个顶点 $z$。它的边是 $G$ 的边、对 $G$ 的每条边 $x_i x_j$ 添加的边 $y_i x_j$，以及所有形如 $y_i z$ 的边，其中 $i$。

1. 画出 $M(K_2)$，并说明它是 $C_5$。图 $M(C_5)$ 有 11 个顶点，称为 Grötzsch 图。
2. 证明若$G$中没有三角形，则$M(G)$中也没有三角形。
3. 证明 $\chi(M(G)) \le \chi(G) + 1$。
4. 证明 $\chi(M(G)) \ge \chi(G) + 1$。（提示：假设 $M(G)$ 有一种用 $k = \chi(G)$ 种颜色的染色，并设顶点 $z$ 的颜色为 $k$。将每个颜色为 $k$ 的顶点 $x_i$ 重新染成 $y_i$ 的颜色，并证明这样得到的是 $G$ 的一种用 $k - 1$ 种颜色的染色。）
5. 推导出对于每一个$k \ge 2$，都存在一个不含三角形且色数为$k$的图。
:::

## 讨论

- 贪心算法对每个顶点只处理一次，并且从不改变颜色。以@fig:greedy-order中的王冠图为例，讨论这条规则让你得到了什么，又失去了什么。
- 四色定理最初是借助计算机证明的。当时有些数学家不接受这个证明。讨论：你认为什么样的证明才令人信服？用证明助手验证一个证明，会不会改变你的看法？
- 一张学校的课程表就是一个着色问题。再找出另一个属于着色问题的规划任务，并说明其中的顶点、边和颜色分别是什么。

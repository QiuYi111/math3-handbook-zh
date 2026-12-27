---
title: 练习
---

::: exercise exr:lcol-small {level=1 compute=true}
求路径$P_4$、星图$K_{1,4}$、圈$C_4$和$C_5$、完全图$K_4$以及轮图$W_4$（四个轮缘顶点）的选择数。用`Choosable`在`examples/D3/listcolor`中验证你的值，并与颜色$1, \dots, 5$的列表对照。
:::

::: exercise exr:lcol-c4-lists {level=1}
设4圈$v_1 v_2 v_3 v_4$的列表为$\{1, 2\}$、$\{2, 3\}$、$\{3, 4\}$、$\{4, 1\}$。求所有$L$-染色。
:::

::: exercise exr:lcol-kernel-small {level=1}
有向图$D$有顶点$1, \dots, 5$，有弧$12$、$23$、$34$、$45$、$51$和$13$。求$D$的所有核。去掉弧$13$后的有向5圈有核吗？
:::

::: exercise exr:lcol-k33 {level=2}
证明$\operatorname{ch}(K_{3,3}) = 3$。设两边的顶点集为$A$和$B$，每个顶点的列表大小均为3。先考虑$A$上两个列表有公共颜色的情形。
:::

::: exercise exr:lcol-k24 {level=2 compute=true}
证明$\operatorname{ch}(K_{2,4}) = 3$。用@sec:lcol-two-choosable中的列表作为下界，用染色数作为上界。再用`BadLists`检验$K_{2,3}$没有大小为2的坏列表。
:::

::: exercise exr:lcol-trees {level=2}
证明：每棵至少有一条边的树，其选择数都是2。哪些森林是1-可选的？
:::

::: exercise exr:lcol-planar-bipartite {level=2}
完成@cor:lcol-planar-bipartite的证明。

1. 设$G$是一个图，其每个边集$S$都至少与$|S|/2$个顶点相交。构造一个二部图，一侧是$G$的边，另一侧是每个顶点的两个副本。用@thm:hall证明$G$有一个定向，使所有出度都不超过2。
2. 证明：二部图任一欧拉子图的弧数都是偶数。
:::

::: exercise exr:lcol-acyclic-kernel {level=2}
设$D$是一个无有向圈的有向图。

1. 证明$D$有一个出度为0的顶点。
2. 证明$D$有核。从出度为0的顶点开始，把这些顶点以及有弧指向它们的顶点一起删去。
3. 由此推出$D$是核完美图，且@thm:lcol-kernel-coloring包含贪心界$\operatorname{ch}(G) \le \operatorname{col}(G)$。
:::

::: exercise exr:lcol-even-cycle-kernel {level=3}
把偶圈$C_{2n}$沿圈定向。证明此定向是核完美的，于是由@thm:lcol-kernel-coloring得到“偶圈是2-可选的”的另一种证明。为什么这个论证对奇圈不成立？
:::

::: exercise exr:lcol-precolor {level=3}
设$G$是一个有大小为5的列表的平面图，$v$是一个顶点。用@thm:lcol-thomassen证明，$L(v)$的每种颜色都能延拓为$G$的一个$L$-染色。再设$uv$是一条边，证明从$L(u)$和$L(v)$中任取两种不同的颜色都能延拓。
:::

::: exercise exr:lcol-many-sides {level=3}
设$k \ge 2$。证明$K_{k, k^k}$不是$k$-可选的。给小侧的$k$个顶点分别指定互不相交的列表$A_1, \dots, A_k$，每个大小为$k$；再给大侧的每个顶点指定$k^k$个集合中的一个，并使它包含每个$A_i$中的恰好一种颜色。
:::

::: exercise exr:lcol-thomassen-paper {level=4}
阅读汤姆森的论文[@thomassen1994]。论文很短。把它的证明与@thm:lcol-thomassen的证明作比较，并说明它如何把一般平面图约化为近三角剖分。
:::

::: exercise exr:lcol-voigt-paper {level=4}
阅读福格特的论文[@voigt1993]。描述她构造的图，数出其顶点数，并与@sec:lcol-voigt中的图$H$作比较。
:::

::: exercise exr:lcol-galvin-paper {level=4}
阅读加尔文的论文[@galvin1995]。说明其证明如何利用稳定匹配，以及如何推广到二部多重图。
:::

::: exercise exr:lcol-alon-tarsi-paper {level=4}
阅读阿隆和塔西的论文[@alon1992]。陈述其证明所用的多项式结论，并说明为什么它给出@thm:lcol-alon-tarsi。
:::

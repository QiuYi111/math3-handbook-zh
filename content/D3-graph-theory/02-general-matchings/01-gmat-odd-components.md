---
title: 奇圈与奇连通分量
---

D1的匹配适用于所有图，但其中寻找增广路径的过程需要二分图。奇环会破坏这一过程，奇连通分量会阻碍完美匹配。

## 最大匹配

回想一下，$M$是$G$的一个匹配，即一组的没有公共端点的边（@def:matching）。当一个顶点是$M$中某条边的端点时，称它被$M$覆盖，否则称它为自由顶点。**最大匹配** $G$是指边数最多的匹配。这个边数称为**匹配数** $\nu(G)$。最大匹配不一定唯一，不能再加边的匹配也不一定是最大匹配。

Berge定理（@thm:berge）适用于所有图：匹配$M$是最大匹配当且仅当$G$关于$M$没有增广路径。要找到一个最大匹配，只需寻找增广路径即可。在二部图中，@alg:bipartite-matching可以找到这些路径；在一般图中，这可能失败，如@fig:gmat-odd-cycle所示。

::: figure fig:gmat-odd-cycle {fig=d3-gmat-odd-cycle width=0.5}
在5-环$r\,a\,b\,c\,d$上（另加顶点$f$和$M = \{ab, cd\}$）对D1进行搜索。箭头表示搜索的顺序。它最后到达$d$并停止，但$r\,d\,c\,b\,a\,f$是一条增广路径。
:::

@fig:gmat-odd-cycle重复了@pit:match-odd-cycles的例子。从$r$开始的搜索访问每个顶点一次。它通过一条位于$M$之外的边到达$a$，因此它只能沿着$M$的边$ab$离开$a$。增广路径通过$M$的边$ba$到达$a$，并沿$af$离开。在二部图中，每个顶点在从$r$出发的每条交替路径上要么处于偶数位置，要么处于奇数位置。经过$r$的奇圈使该圈上每个顶点同时具有两种位置。@sec:gmat-blossom通过收缩奇圈来修正搜索过程。

## 奇分量与亏缺

$H$的一个**奇分量**是$H$中含有奇数个顶点的一个连通分量，$\operatorname{odd}(H)$是$H$的奇分量的个数。D1证明了有完美匹配的图满足图特条件@eq:match-tutte-condition：$G - S$的每个奇分量各有一个顶点与它在$S$中的搭档配对。同样的计数方法也适用于任意匹配。

::: definition def:gmat-deficiency (亏缺)
对于图$G$的一个顶点集$S$，设$\operatorname{def}_G(S) = \operatorname{odd}(G - S) - \lvert S \rvert$。$G$的**缺陷**是
$$ \operatorname{def}(G) = \max_{S \subseteq V(G)} \bigl( \operatorname{odd}(G - S) - \lvert S \rvert \bigr) , $$
其中$S$取遍所有顶点集，包括空集。
:::

::: lean def:gmat-deficiency
:::

空集给出$\operatorname{def}(G) \ge \operatorname{odd}(G) \ge 0$。图特条件是说$\operatorname{def}(G) = 0$。

::: proposition prop:gmat-deficiency-parity (缺陷界)
设$G$有$n$个顶点，设$S$为一组顶点。

1. $\operatorname{odd}(G - S) - \lvert S \rvert \equiv n \pmod 2$.
2. 每个$G$的匹配至少会留下$\operatorname{odd}(G - S) - \lvert S \rvert$个自由顶点。因此，$\nu(G) \le \bigl( n - \operatorname{def}(G) \bigr)/2$。
:::

::: proof
顶点数为$n = \lvert S \rvert + \sum_K \lvert K \rvert$，其中求和遍历$G - S$的所有连通分量$K$。模2时，这个和同余于$\operatorname{odd}(G - S)$，并且$\lvert S \rvert \equiv -\lvert S \rvert$。这就给出了第一部分。

设$M$为一个匹配。若奇数分量$K$被$M$中的边在$K$内覆盖，则$\lvert K \rvert$为偶数。因此，每个奇数分量都有一个顶点是未配对的，或与$K$外的顶点配对。该顶点位于$S$中，因为没有边连接$G - S$的两个分量。至多$\lvert S \rvert$个奇数分量在$S$中获得配对伙伴，因此至少$\operatorname{odd}(G - S) - \lvert S \rvert$个奇数分量包含一个未配对顶点。该匹配覆盖了$2\lvert M \rvert$个顶点，故对每个$S$有$2\lvert M \rvert \le n - \operatorname{def}_G(S)$。
:::

::: lean prop:gmat-deficiency-parity
:::

::: example
在@fig:gmat-opening中，集合$S = \{s, t\}$产生$\operatorname{odd}(G - S) - \lvert S \rvert = 4 - 2 = 2$。因此，每一种匹配都至少让两名学生空余，且$\nu(G) \le 5$。匹配$\{sa, bc, de, tf, hi\}$有五条边，所以$\nu(G) = 5$和$\operatorname{def}(G) = 2$。
:::

@sec:gmat-tutte-berge证明了该命题的界限总是可以达到。某个集合$S$使计数精确。

::: check chk:gmat-odd-components
1. 求星形$K_{1,3}$和路径$P_5$的$\nu$与$\operatorname{def}$。
2. 在@fig:gmat-odd-cycle中，路径$r\,d\,c\,b\,a\,f$上的交换机给出哪种匹配？
3. 设$n$为偶数。证明：对每个集合$S$，$\operatorname{odd}(G - S)$和$\lvert S \rvert$的奇偶性相同。
:::

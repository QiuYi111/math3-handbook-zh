---
title: 塔特定理
---

霍尔定理是关于二部图的。对于一般的图，完美匹配的障碍来自奇数分量。对于图$H$，令$\operatorname{odd}(H)$为$H$中顶点数为奇数的分量个数。对于$G$的顶点集$S$，图$G - S$是图$G$去掉$S$中的顶点及其所有边后得到的图。

## 塔特条件

设$G$有一个完美匹配$M$，$S$是一个顶点集。$G - S$的一个有奇数个顶点的分量$H$无法被$H$内部的边覆盖。因此$H$中某个顶点的搭档在$H$之外，并且这个搭档在$S$中，因为$G - S$的两个不同分量之间没有边相连。不同的奇数分量用到$S$中不同的顶点。所以
$$ \operatorname{odd}(G - S) \le \lvert S \rvert \quad \text{for every set } S \text{ of vertices of } G . $$ {#eq:match-tutte-condition}
对于$S = \emptyset$，条件是说$G$的每个分量都有偶数个顶点。塔特在1947年证明了这个条件也是充分的[@tutte1947]。

::: theorem thm:tutte (塔特定理)
一个图 $G$ 存在完美匹配当且仅当 @eq:match-tutte-condition 成立。
:::

::: lean thm:tutte
:::

我们上面已证明这个条件是必要的。充分性的证明较长，留待本章注释中的参考书。对于二部图，@thm:hall给出了一条更短的途径（@exr:match-tutte-hall）。

@fig:tutte-odd展示了定理的一个应用。这个图有16个顶点，每个顶点的度数都是3。设$S = \{s\}$为中心。那么$G - S$有三个分量，每个分量有5个顶点，所以$\operatorname{odd}(G - S) = 3 > 1 = \lvert S \rvert$。因此这个图没有完美匹配。$s$处的三条边都是[桥]{.idx}：去掉任意一条都会使图不连通（@def:bridge）。

::: figure fig:tutte-odd {fig=d1-tutte-odd width=0.45}
每个顶点度数都是3的图，没有完美匹配。去掉中心$s$后，剩下三个分量，每个分量有5个顶点。其中至多有一个能和$s$匹配。
:::

::: pitfall pit:match-even-not-enough (顶点数为偶数还不够)
顶点数为偶数的连通图在$S = \emptyset$时满足条件，但在其他集合上仍可能不满足。星图$K_{1,3}$有四个顶点，去掉中心后剩下三个分量，每个分量只有一个顶点。所以$K_{1,3}$没有完美匹配。同样，@fig:tutte-odd表明正则图不一定有完美匹配，尽管正则二部图有完美匹配（@cor:match-regular）。
:::

## 彼得森定理

@fig:tutte-odd中的图有桥。彼得森在1891年证明，如果没有桥，这种情况就不会发生（@petersen1891）。

::: theorem thm:match-petersen (彼得森定理) {lean="none: Mathlib has Tutte's theorem, but the parity count of the edges from each odd component is a proof of about 200 lines"}
每个顶点的度数都是3、并且没有桥的图，都有完美匹配。
:::

::: proof
我们检查@eq:match-tutte-condition，并使用@thm:tutte。设$S$是一个顶点集，设$H$是$G - S$的一个奇数分量，它有$k$个顶点，与$S$之间有$m_H$条边相连。$H$中所有顶点的度数之和为$3k$。$H$内部的每条边对这个和贡献2，从$H$到$S$的每条边贡献1。所以$3k = 2 e + m_H$，其中$e$是$H$内部的边数。因为$k$是奇数，所以$m_H$是奇数，于是$m_H \ge 1$。如果$m_H = 1$，那么这条边就是桥，因为$H$只通过它与$G$的其余部分相连。所以$m_H \ge 3$。

$S$中每个顶点至多是3条边的端点，所以至多有$3 \lvert S \rvert$条边以$S$中的顶点为端点。从奇数分量连到$S$的边就在其中，所以
$$ 3 \operatorname{odd}(G - S) \le \sum_{H} m_H \le 3 \lvert S \rvert . $$
所以 $\operatorname{odd}(G - S) \le \lvert S \rvert$。
:::

彼得森图（@def:graph-petersen）没有桥，所以有完美匹配。连接外圈和内星形的五条边就构成一个完美匹配。

@thm:tutte中略去的证明还给出了$\nu(G)$的公式。这就是[Tutte-Berge 公式]{.idx}：最大匹配恰好留下$\max_S \bigl( \operatorname{odd}(G - S) - \lvert S \rvert \bigr)$个未匹配的顶点。Edmonds 算法（@pit:match-odd-cycles）能找出一个最大匹配，以及一个达到这个最大值的集合$S$。

::: check chk:match-tutte
1. 使用@eq:match-tutte-condition证明星形图$K_{1,5}$和路径图$P_5$均无完美匹配。
2. 在彼得森图中，设$S$为外圈的五个顶点。求$\operatorname{odd}(G - S)$。
3. 设$G$是顶点数为偶数的连通图，$v$是一个顶点。证明$\operatorname{odd}(G - v)$是奇数。
:::

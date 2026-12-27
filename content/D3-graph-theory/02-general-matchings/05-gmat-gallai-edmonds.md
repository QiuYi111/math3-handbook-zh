---
title: Gallai-Edmonds 结构定理
---

一个图可以有很多最大匹配和很多屏障。Gallai 和 Edmonds 找到了所有最大匹配都遵从的一种顶点划分，以及由它得到的一个屏障。

## 集合 D、A 和 C

::: definition def:gmat-gallai-edmonds-sets (Gallai-Edmonds 集)
设$G$是一个图。集合$D(G)$包含$G$的某个最大匹配未覆盖的顶点。集合$A(G)$包含$D(G)$之外的、与$D(G)$中某一顶点相邻的顶点。集合$C(G)$包含其余所有顶点。划分$D(G), A(G), C(G)$称为$G$的**Gallai-Edmonds分解**。
:::

::: lean def:gmat-gallai-edmonds-sets
:::

图明确时，我们简写为$D$、$A$和$C$，并用$c(D)$表示$G[D]$的连通分支数。若$G$有完美匹配，则$D = A = \emptyset$且$C = V(G)$。若$G$是因子临界图，则$D = V(G)$。$A$或$C$的顶点都被每个最大匹配覆盖。@fig:gmat-gallai-edmonds展示了这三个集合。

::: figure fig:gmat-gallai-edmonds {fig=d3-gmat-gallai-edmonds width=0.65}
一个有十一个顶点的图的Gallai-Edmonds集合。集合$D$包含三角形$d_1 d_2 d_3$以及单个顶点$d_4$和$d_5$。集合$A$是$\{a_1, a_2\}$，集合$C$是4圈$c_1 c_2 c_3 c_4$。
:::

::: theorem thm:gmat-gallai-edmonds (Gallai-Edmonds 结构定理) {lean="none: rests on Gallai's lemma and the Tutte-Berge formula; the proof is long"}
设$G$是一个有$n$个顶点的图，其三个集合为$D$、$A$和$C$。

1. $G[D]$的每个连通分支都是因子临界图。
2. 图$G[C]$有一个完美匹配。
3. $G - A$的奇连通分支就是$G[D]$的连通分支，且$A$是一个障碍。所以$\nu(G) = \bigl( n - c(D) + \lvert A \rvert \bigr)/2$。
4. $G$的每个最大匹配都包含：$G[D]$的每个连通分支的一个近完美匹配、$G[C]$的一个完美匹配，以及$A$每个顶点上的一条边。这些边指向$D$，并分别进入$G[D]$的不同连通分支。
:::

这里，奇数个顶点的图的近完美匹配覆盖除一个顶点外的所有顶点。证明逐个移除$A$中的顶点。下一个引理说明，这样做既不改变$D$，也不改变$C$。

::: lemma lem:gmat-stability (稳定性引理) {lean="none: needs the Gallai-Edmonds sets D, A and C, which are not in Mathlib"}
设 $a \in A(G)$。则 $\nu(G - a) = \nu(G) - 1$，且
$$ D(G - a) = D(G), \qquad A(G - a) = A(G) - a, \qquad C(G - a) = C(G) . $$
:::

证明是 @exr:gmat-stability。

::: proof (@thm:gmat-gallai-edmonds的证明)
对$A$的顶点逐个应用@lem:gmat-stability。图$G' = G - A$有$D(G') = D$、$A(G') = \emptyset$、$C(G') = C$和$\nu(G') = \nu(G) - \lvert A \rvert$。由于$A(G')$为空，$G'$中没有边连接$D$与$C$。所以$G'$的每个连通分支都在$D$中或在$C$中。

$G'$的一个最大匹配由其各连通分支的最大匹配组成。设$K$是$G'$中位于$D$内的一个连通分支。$K$的每个顶点都被$G'$的某个最大匹配遗漏，因此也被$K$的某个最大匹配遗漏。由@lem:gmat-gallai知，$K$是因子临界图。所以$G[D]$的连通分支就是$G'$中位于$D$内的连通分支，且它们都是因子临界图。这是第一部分。$G'$的一个最大匹配覆盖$C$的所有顶点，所以$G'$中位于$C$内的连通分支都有完美匹配。这是第二部分。

数边数：$\nu(G') = \bigl( \lvert D \rvert - c(D) + \lvert C \rvert \bigr)/2 = \bigl( n - \lvert A \rvert - c(D) \bigr)/2$。所以$\nu(G) = \bigl( n + \lvert A \rvert - c(D) \bigr)/2$。图$G - A$的奇连通分支就是图$G[D]$的$c(D)$个连通分支，所以$2\nu(G) = n - \operatorname{odd}(G - A) + \lvert A \rvert$。由@cor:gmat-barrier-maximum知，$A$是一个障碍。这是第三部分。该推论的第二部分，对障碍$A$而言，就是第四部分。
:::

::: example
在@fig:gmat-gallai-edmonds中，$\nu = (11 - 3 + 2)/2 = 5$。匹配$\{a_1 d_4, a_2 d_5, d_2 d_3, c_1 c_2, c_3 c_4\}$遗漏$d_1$，$\{a_1 d_1, a_2 d_4, d_2 d_3, c_1 c_2, c_3 c_4\}$遗漏$d_5$。由第四部分知，边$a_1 c_1$和$a_2 c_4$不在任何最大匹配中。
:::

该定理把@thm:gmat-tutte-berge变成了一幅图。集合$A$是一个标准障碍：$A$的每个顶点必须占用一个奇连通分支，剩下的每个奇连通分支消耗一个自由顶点。@sec:gmat-blossom由一个最大匹配算出$D$、$A$和$C$。

::: check chk:gmat-gallai-edmonds
1. 求星形$K_{1,3}$和路径$P_4$的$D$、$A$和$C$。
2. 一个图的$D$由两个三角形组成，$A = \{a\}$，而$C$是一条单独的边。用定理的第三部分求$\nu$。
3. 在@fig:gmat-gallai-edmonds中，找出一个最大匹配，该匹配遗漏$d_2$。
:::

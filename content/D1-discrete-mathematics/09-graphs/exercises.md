---
title: 练习
---

::: exercise exr:graph-degrees {level=1}
一个图有顶点$a, b, c, d, e, f$和边$ab$、$ac$、$bc$、$bd$、$cd$、$de$、$ef$。

1. 求每个顶点的度数，度数序列，$\delta(G)$和$\Delta(G)$。
2. 用这个图@thm:handshake进行验证。
3. 哪些顶点的度是奇数？验证其数量为偶数。
:::

::: exercise exr:graph-complement-count {level=1}
一个图$G$有8个顶点和11条边，其度序列是$(4, 4, 3, 3, 3, 2, 2, 1)$。

1. $\overline{G}$有多少条边？
2. $\overline{G}$的度序列是什么？
3. $G$能否与$\overline{G}$同构？
:::

::: exercise exr:graph-special-counts {level=1}
对每个图，给出顶点数、边数和每个顶点的度：$K_n$，$P_n$，$C_n$，$K_{p,q}$，$Q_d$和彼得森图。其中哪些是正则图？
:::

::: exercise exr:graph-iso-small {level=1}
对每一对图，判断它们是否同构。若同构，给出一个同构；若不同构，给出一个不同的不变量。

1. $C_4$ 和 $K_{1,3}$。
2. $C_4$ 和 $K_{2,2}$。
3. $C_6$ 和两个不相交的三角形，每个三角形都有自己的三个顶点。
4. $K_4$去掉一条边，以及$C_4$加一条对角线。
:::

::: exercise exr:graph-adjacency-matrix {level=1}
1. 写出$K_{1,3}$的邻接表和邻接矩阵，以中心点为顶点1。
2. 一个有$\{1, 2, 3, 4, 5\}$个顶点的图，它的邻接表各行是$01001$、$10100$、$01010$、$00101$、$10010$。画出这个图并说出它的名称。
:::

::: exercise exr:graph-no-3331 {level=2}
1. 证明不存在一个图具有度序列$(3, 3, 3, 1)$。
2. 证明不存在一个图具有度序列$(5, 5, 4, 3, 2, 1)$。
3. 是否存在一个多重图，其度数为$3, 3, 3, 1$？
:::

::: exercise exr:graph-labelled-count {level=2}
1. 有多少个顶点集为$\{1, \dots, n\}$的图恰好有$m$条边？
2. 利用第1部分，给出@prop:graph-count-labelled的另一种证法。
3. 在顶点集$\{1, \dots, 5\}$上有多少个图恰好有5条边？其中有多少个是环$C_5$？
:::

::: exercise exr:graph-same-degree {level=2}
设$G$是一个有$n \ge 2$个顶点的图。

1. 证明$G$中的两个顶点具有相同的度数。（提示：度数属于$\{0, \dots, n - 1\}$，但0和$n - 1$不能同时出现。）
2. 对每个$n \ge 2$，找出一个恰好有两个顶点度相同的图。
:::

::: exercise exr:graph-bipartite-edges {level=2}
1. 证明一个二部图若有$n$个顶点，则至多有$n^2 / 4$条边。
2. 什么样的图能使等号成立？
:::

::: exercise exr:graph-regular-exists {level=2}
设$0 \le r \le n - 1$。证明：在$n$个顶点上存在$r$-正则图，当且仅当$nr$为偶数。（提示：把顶点排成一圈，让每个顶点与它最近的若干个顶点相连。）
:::

::: exercise exr:graph-petersen {level=2}
参见@def:graph-petersen。

1. 证明彼得森图有10个顶点和15条边，且是3-正则图。
2. 证明它没有三角形。
3. 证明：两个不相邻的顶点恰好有一个公共邻居。由此推出该图不含子图$C_4$。
:::

::: exercise exr:graph-triangle-six {level=3}
设$G$是一个有6个顶点的图。

1. 证明$G$或$\overline{G}$中含有三角形。（提示：顶点$v$在$G$和$\overline{G}$中一共有5个邻居，所以在其中一个中至少有3个。）
2. 给出一个5个顶点的图，使得该图及其补图均不包含三角形。
:::

::: exercise exr:graph-self-complementary {level=3}
当$G \cong \overline{G}$时，称这个图是自补的。

1. 证明$n$个顶点的自补图有$n(n-1)/4$条边，并推出$n \equiv 0$或$1 \pmod 4$。
2. 找出一个 4 个顶点的自补图，以及一个 5 个顶点的自补图。
3. 找一个有 8 个顶点的自补图。（提示：将$P_4$中的每个顶点替换为两个顶点。）
:::

::: exercise exr:graph-hypercube {level=3}
设 $d \ge 1$。

1. 证明$Q_d$是二部图，其中含有偶数个1的词放在一侧。
2. 证明$Q_d$中两个不同的顶点有 0 或 2 个公共邻居。
3. 数一数$Q_d$中有多少个环$C_4$。
:::

::: exercise exr:graph-unlabelled-four {level=3}
1. 画出4个顶点上互不同构的全部11个图，按边数排列。
2. 将每张图与其补图配对。其中哪些是自补图？
3. 对每个图，数出它在$\{1, 2, 3, 4\}$上的标号图的个数，并验证这些个数之和等于$2^6$。
:::

::: exercise exr:graph-havel-hakimi-compute {level=3 compute=true}
一个整数列表$d_1 \ge \dots \ge d_n \ge 0$是候选度序列当且仅当每个$d_i \le n - 1$。

1. 用`examples/D1/havelhakimi`中的`IsGraphic`统计$n = 1, \dots, 9$的候选度序列。
2. 数出和为偶数的候选序列。当$n = 9$时，其中图形化的序列占多大比例？
3. 用@exr:graph-unlabelled-four中的11个图，手动验证$n \le 4$的计数。
:::

::: exercise exr:graph-erdos-gallai {level=4}
设$d_1 \ge d_2 \ge \dots \ge d_n \ge 0$为和是偶数的整数。Erdős和Gallai在1960年证明：这个列表是图形化度序列，当且仅当对每个$k = 1, \dots, n$
$$ \sum_{i=1}^{k} d_i \le k(k-1) + \sum_{i=k+1}^{n} \min(d_i, k) . $$

1. 证明这个条件是必要的。（提示：数一数前$k$个顶点处边端点的个数；集合内的边贡献2，连到第$i > k$个顶点的边贡献1。）
2. 证明这个条件对$(3, 3, 3, 3)$成立，对$(4, 4, 4, 1, 1)$不成立，并找出它首次不成立的$k$。
3. 证明这个条件是充分的。（提示：对总和作归纳。从$d_n$和$d_n$中最后一个等于$d_1$的项各减去1，证明新列表仍满足该条件@choudum1986。）
:::

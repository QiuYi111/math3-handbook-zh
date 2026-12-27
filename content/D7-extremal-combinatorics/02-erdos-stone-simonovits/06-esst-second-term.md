---
title: 第二项
---

对于满足$\chi(H) = 3$的图$H$，我们知道$\operatorname{ex}(n, H) = \frac{n^2}{4} + o(n^2)$。项$o(n^2)$有多大？对三角形来说，当$n$为偶数时它是0。对八面体来说，它甚至不是线性的：我们可以向Turán图添加约$n^{3/2}$条边。这个构造把不含4圈的图放在一部分，把匹配放在另一部分。

两个图（其顶点集$A$和$B$不相交）的*并*包含这两个图的全部边，以及所有满足$a \in A$和$b \in B$的顶点对$ab$。

::: theorem thm:esst-octahedron (八面体的一个下界)
对每个$n \ge 2$，
$$ \operatorname{ex}(n, K_{2,2,2}) \ge \left\lfloor \frac{n^2}{4} \right\rfloor + \operatorname{ex}\left( \left\lceil \frac{n}{2} \right\rceil, C_4 \right) + \left\lfloor \frac{n}{4} \right\rfloor . $$
所以当$n \to \infty$时，$\operatorname{ex}(n, K_{2,2,2}) \ge \frac{n^2}{4} + \left( \frac{\sqrt{2}}{8} + o(1) \right) n^{3/2}$。
:::

::: proof
设$A$有$\lceil n/2 \rceil$个顶点，取一个有$\operatorname{ex}(\lceil n/2 \rceil, C_4)$条边的不含$C_4$的图。设$B$有$\lfloor n/2 \rfloor$个顶点，取一个$\lfloor \lfloor n/2 \rfloor / 2 \rfloor = \lfloor n/4 \rfloor$条边的匹配。设$G$是如@fig:esst-octahedron所示的并。设$A$和$B$之间的顶点对数为$\lceil n/2 \rceil \lfloor n/2 \rfloor = \lfloor n^2/4 \rfloor$，于是$G$的边数与定理中的相同。

假设$G$包含一个八面体$O$，其顶点集为$X$。我们数一数$X$中有多少个顶点在$A$中。

*$A$中至少有四个。* 取$X \cap A$的四个顶点。$O$的另外两个顶点要么相对，要么相邻。如果它们相对，那么这四个顶点构成两组相对顶点对，而$O$在这四个顶点上有一个4圈。如果它们相邻，那么这四个顶点是$x, x', y, z$，其中$x$与$x'$、$y$相对，而$z$来自另外两组相对顶点对。于是$x y x' z$是$O$中的一个4圈。两种情况下，$A$上的图都包含$C_4$，矛盾。

*$A$中至多有三个。* 那么$X$的三个顶点落在$B$中。在$O$中，每个顶点只缺一个邻点。所以三个顶点中至多缺一对边，且某个顶点与另外两个都相邻。而在匹配中，任何顶点都没有两个邻点，矛盾。

对于第二个命题，@thm:tur-c4给出$\operatorname{ex}(\lceil n/2 \rceil, C_4) = (\frac{1}{2} + o(1)) (\frac{n}{2})^{3/2}$，以及$\frac{1}{2} \cdot 2^{-3/2} = \frac{\sqrt{2}}{8}$。项$\lfloor n/4 \rfloor$和$\lfloor n^2/4 \rfloor - \frac{n^2}{4}$都是$o(n^{3/2})$。
:::

::: figure fig:esst-octahedron {fig=d7-esst-octahedron width=1}
构造。（a）对于$n = 9$，部分$A$有5个顶点、6条边，且不含4圈；部分$B$有4个顶点，并包含一个匹配。两部分之间有20对顶点，共形成28条边。（b）一个八面体中，若四个顶点在$A$内，则其中存在一个4圈。（c）一个八面体中，若三个顶点在$B$内，则其中存在一条含3个顶点的路径。
:::

::: example ex:esst-octahedron-small (直到$n = 9$的精确值)
当$m = 3, 4, 5$时，$\operatorname{ex}(m, C_4)$的值分别是3、4和6。对$m = 3$是三角形，对$m = 4$是三角形再加一条边，对$m = 5$是两个有公共顶点的三角形。@thm:esst-octahedron给出
$$ 9 + 3 + 1 = 13, \qquad 12 + 4 + 1 = 17, \qquad 16 + 4 + 2 = 22, \qquad 20 + 6 + 2 = 28 $$
$n = 6, 7, 8, 9$时的边数。对$n = 6$，这是@ex:esst-six的数目。搜索可能的缺边集合，得到$\operatorname{ex}(7, K_{2,2,2}) = 17$（@sec:esst-computing）。现在用$k = 2$时的@eq:esst-average给出
$$ \operatorname{ex}(8, K_{2,2,2}) \le \left\lfloor \frac{8 \cdot 17}{6} \right\rfloor = 22, \qquad \operatorname{ex}(9, K_{2,2,2}) \le \left\lfloor \frac{9 \cdot 22}{7} \right\rfloor = 28 . $$
所以这个构造对$n = 6, 7, 8, 9$是最优的。对$n = 10$，两个界分别是33和35。
:::

## 这个构造有多好？

Erdős 和 Simonovits 证明，对所有足够大的$n$，这个构造是最优的[@erdossimonovits1971]。在$n \ge n_0$个顶点上，每个关于八面体的极值图都是关于$C_4$的极值图与有3个顶点的路径（即最大匹配）的并。两部分各有$\frac{n}{2} + o(n)$个顶点。我们陈述这个定理，但不给出证明。证明从稳定性开始，如第1章所述：极值图接近于$T_2(n)$，然后研究两部分内部的少数边。

由@thm:tur-c4可直接得到所述定理的第二项。若两部分分别有$a$和$n - a$个顶点，则边数至多为
$$ a (n - a) + \operatorname{ex}(a, C_4) + \frac{n - a}{2} \le \frac{n^2}{4} + \left( \frac{1}{2} + o(1) \right) \left( \frac{n}{2} \right)^{3/2} + \frac{n}{2} . $$
所以$\operatorname{ex}(n, K_{2,2,2}) = \frac{n^2}{4} + (\frac{\sqrt{2}}{8} + o(1)) \, n^{3/2}$。色数为3的图的第二项是一个关于二部图的问题，这里就是关于4圈的问题。第3章研究这类问题。

::: pitfall pit:esst-both-parts (只有一部分可以稠密)
不可能在两部分中都放入边数很多的$C_4$-自由图。如果每部分都有一个顶点在本部分内有两个邻点，那么这两条有3个顶点的路径以及它们之间的所有顶点对，构成一个含八面体的图。每条路径的两端是一组相对顶点对，两个中间顶点是第三组。
:::

::: check chk:esst-second-term
1. 两条有3个顶点的路径的并有13条边。去掉哪条边后剩下的图不含八面体？
2. 在$\operatorname{ex}(6, C_4) = 7$时，@thm:esst-octahedron对$n = 12$给出什么？
3. 为什么项$n^{3/2}$不与@thm:esst-erdos-stone矛盾？
:::

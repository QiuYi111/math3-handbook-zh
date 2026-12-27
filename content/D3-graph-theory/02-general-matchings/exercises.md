---
title: 练习
---

::: exercise exr:gmat-tutte-small {level=1 compute=true}
求每个图的$\nu$、亏值和障碍，并用`examples/D3/blossom`中的`Max`、`GallaiEdmonds`和`Odd`检验答案。

1. 星图$K_{1,4}$。
2. 具有7个顶点的路径 $P_7$。
3. 由一条边相连的两个三角形。
4. @fig:gmat-opening中的图。
5. 完全二部图 $K_{2,5}$。
:::

::: exercise exr:gmat-find-barrier {level=1}
树$T$是路径$a\,b\,c\,d\,e$，在$b$处多一个叶子$f$，在$d$处多一个叶子$g$。求$\nu(T)$和$T$的一个障碍。然后证明$\emptyset$、$\{a_1\}$和$\{a_1, a_2\}$都是@fig:gmat-gallai-edmonds中的图的障碍。
:::

::: exercise exr:gmat-ge-path-star {level=1}
求路径$P_n$在$n$为偶数和$n$为奇数时的集合$D$、$A$和$C$，以及星图$K_{1,k}$在$k \ge 2$时的这些集合。
:::

::: exercise exr:gmat-tree-unique {level=2}
证明一棵树至多有一个完美匹配。
:::

::: exercise exr:gmat-petersen-minus {level=2}
设$P$为彼得森图。证明对每个顶点$v$，$P - v$存在一个包含4条边的匹配，并且对任意两个顶点$u$和$v$，$P - u - v$存在一个完美匹配。
:::

::: exercise exr:gmat-edge-through {level=2}
设$G$是无桥的3正则图，设$xy$是$G$的一条边。证明$G$的某个完美匹配包含$xy$。将@thm:gmat-tutte应用于$G - x - y$，并依照@cor:gmat-petersen-again的证明。
:::

::: exercise exr:gmat-blossom-run {level=2}
在顶点为$1, \dots, 9$、边为$12$、$23$、$34$、$37$、$45$、$56$、$67$、$48$和$89$的图上手工运行@alg:gmat-blossom。从匹配$\{45, 67, 89\}$开始。队列保持先入先出，每个顶点按升序检查它的邻居。记录每个新出现的奇顶点、每次收缩和每次增广。最后给出屏障$A$，并用它检验@eq:gmat-tutte-berge。
:::

::: exercise exr:gmat-cube-gallai {level=2}
求立方体$Q_3$及彼得森图的$\alpha$、$\beta$、$\nu$和$\beta'$，并验证@thm:gmat-gallai-identities。
:::

::: exercise exr:gmat-factor-critical-condition {level=2}
证明：一个图$G$是因子临界图，当且仅当$\operatorname{odd}(G - S) \le \lvert S \rvert - 1$对任意非空顶点集$S$成立。
:::

::: exercise exr:gmat-tutte-berge-from-tutte {level=3}
完成@thm:gmat-tutte-berge的证明。设$d = \operatorname{def}(G)$，并设$G'$为$G$加上$d$个新顶点，每个新顶点与其他所有顶点相邻。证明$G'$满足@thm:gmat-tutte的条件。
:::

::: exercise exr:gmat-factor-critical-ears {level=3}
设$H$是因子临界图，设$P$是$H$的一个耳或闭耳，且边数为奇数。证明$H \cup P$是因子临界图。这完成了@thm:gmat-factor-critical-ears的证明。
:::

::: exercise exr:gmat-stability {level=3}
证明@lem:gmat-stability。对于$D(G - a) \subseteq D(G)$，取$v \in D(G - a)$，取一个不覆盖$v$的$G - a$的最大匹配$M'$，取一个与$a$相邻的顶点$b \in D(G)$，再取一个不覆盖$b$的$G$的最大匹配$N$。研究$M' \mathbin{\triangle} N$中包含$b$的连通分量。
:::

::: exercise exr:gmat-dulmage-mendelsohn {level=3}
设$G$为二部图，两部分别为$X$和$Y$，集合为$D$、$A$和$C$。

1. 证明$D$是一个独立集。
2. 证明$A \cup (C \cap X)$是一个包含$\nu(G)$个顶点的顶点覆盖。由此推导出柯尼格定理（@thm:konig）。
:::

::: exercise exr:gmat-nested-blossoms {level=3}
证明：被@alg:gmat-blossom收缩为一个顶点的那些顶点，在$G$中诱导出一个因子临界子图，即使该花包含其他花[@edmonds1965]。与@thm:gmat-gallai-edmonds第1部分比较。
:::

::: exercise exr:gmat-tutte-matrix {level=4}
设$G$的顶点为$1, \dots, n$。它的Tutte矩阵$T$对每条满足$i < j$的边$ij$，取$T_{ij} = x_{ij}$和$T_{ji} = -x_{ij}$，每条边有一个新变量$x_{ij}$，其余元素取$T_{ij} = 0$。证明：$\det T$不是零多项式，当且仅当$G$有完美匹配[@tutte1947]。将每个含奇圈的置换与该奇圈反向运行的置换配对。
:::

::: exercise exr:gmat-anderson {level=4}
像安德森那样[@anderson1971]，由霍尔定理证明@thm:gmat-tutte。设$G$满足Tutte条件，且$S$是满足$\operatorname{odd}(G - S) = \lvert S \rvert$的最大集合。证明$G - S$没有偶分量，每个奇分量都是因子临界图，并且霍尔条件在$S$与奇分量之间成立。
:::

::: exercise exr:gmat-blocks {level=4}
证明：一个图是因子临界图当且仅当它连通，并且它的每一个块都是因子临界图 [@lovasz1986]。
:::

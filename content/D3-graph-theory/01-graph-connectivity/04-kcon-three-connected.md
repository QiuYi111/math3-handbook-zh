---
title: 收缩与3连通图
---

耳分解从一个环出发，构建出一个2连通图。对于3连通图，也有类似的方法，即收缩一条边，使得图仍保持3连通。第12章利用该方法通过归纳法证明了Kuratowski定理。

## 收缩

::: definition def:kcon-contraction (边的收缩)
设$e = xy$是图$G$的一条边。对$e$进行**收缩**得到图$G/e$。它删除$x$和$y$，添加一个新顶点$v_e$，并将$v_e$与$G$中与$x$或$y$相邻的每一个顶点连接起来。
:::

::: lean def:kcon-contraction
:::

所以$G/e$有$n - 1$个顶点和$m - 1 - t$条边，其中$t$是包含$e$的$G$中的三角形的数量。收缩不会连接两个连通分量，因此当$G$连通时，$G/e$也连通。集合$S$是$G/e$中不含$v_e$的顶点集合，也是$G$中的顶点集合，且$(G - S)/e = G/e - S$。

收缩可能导致连通性丢失。@fig:kcon-contraction展示了棱柱，由两个三角形$abc$和$a'b'c'$通过边$aa'$、$bb'$和$cc'$连接而成。它是一个3-连通图，其关于$aa'$的收缩仍是3-连通的，但关于$ab$的收缩则不是。

::: figure fig:kcon-contraction {fig=d3-kcon-contraction width=1.0}
左：棱柱，它是3-连通的。中：对$aa'$进行收缩得到一个轮图，包含中心节点$w$和外环$b\,c\,c'\,b'$，以及$\kappa = 3$。右：对$ab$进行收缩后得到$c$，其度数为2，因此$\kappa = 2$。
:::

第一步找出什么样的收缩是不良的。

::: lemma lem:kcon-bad-contraction (一个不良的收缩会产生一个分离三元组。) {lean="none: Mathlib has no edge contraction and no vertex connectivity; to move separating sets through a contraction is long"}
设$G$是3连通的，且至少有五个顶点，设$e = xy$是一条边，使得$G/e$不是3连通的。则$G$存在一个顶点$z \notin \{x, y\}$，使得$\{x, y, z\}$是$G$的一个分离集。
:::

::: proof
图$G/e$有$n - 1 \ge 4$个顶点，所以它有一个至多含两个顶点的分离集$S$。如果$v_e \notin S$，那么$G - S$收缩为不连通图$G/e - S$，于是$G - S$不连通，这是不可能的。所以$v_e \in S$。如果$S = \{v_e\}$，那么$G - \{x, y\} = G/e - v_e$不连通，同样不可能。所以$S = \{v_e, z\}$，且$G - \{x, y, z\} = G/e - S$不连通。
:::

## 托马森引理

至多含四个顶点的3-连通图是$K_4$，且$K_4$的每一次收缩都得到$K_3$，它不是3-连通的。其他每个3-连通图都有一条好边［@thomassen1980］。

::: theorem thm:kcon-contractible-edge (托马森引理) {lean="none: needs edge contraction and 3-connectivity, which Mathlib does not have; the proof is long"}
每个不是$K_4$的3-连通图$G$，都有一条边$e$，使得$G/e$仍是3-连通的。
:::

::: proof
图至少有五个顶点。我们先用一个注记：如果$T$是3-连通图中大小为3的分离集，那么每个顶点$t \in T$在$G - T$的每个连通分量中都有一个邻点。确实，如果$t$在连通分量$C$中没有邻点，那么$T \setminus \{t\}$就把$C$与其他连通分量分开，形成一个大小为2的分离集。

假设没有一条边是好的。由@lem:kcon-bad-contraction知，每条边$xy$都有一个顶点$z$，使得$\{x, y, z\}$把$G$分开。在所有边$xy$和相应的顶点$z$中，选取使$G - \{x, y, z\}$有一个顶点数尽可能少的连通分量$C$的一对。根据上面的注记，$z$有一个邻点$v \in C$。边$zv$也是坏的，所以存在一个顶点$w$，使得$\{z, v, w\}$把$G$分开。

不进$w$的顶点$x$和$y$位于$G - \{z, v, w\}$的同一个连通分量中，因为$xy$是一条边。所以$G - \{z, v, w\}$有一个连通分量$D$，它既不含$x$也不含$y$。根据上面的注记，$v$有一个邻点$u \in D$。这个$u$不是$x$、$y$或$z$，所以它在$G - \{x, y, z\}$中，并且与$v \in C$相邻；因此$u \in C$。现在$D$是$G - \{x, y, z\}$的一个连通子图，且与$C$相交，所以$D \subseteq C$。而$v \in C$不在$D$中。所以$D$的顶点数比$C$少，这与$C$的选择矛盾。
:::

所以，收缩好边会将任意一个3连通图收缩至$K_4$。回溯的过程是[顶点分裂]{.idx}，即收缩的逆操作，它保持图的3连通性。

::: corollary cor:kcon-from-k4 (每个3连通图都源自$K_4$) {lean="none: rests on thm:kcon-contractible-edge"}
一个图$G$是3-连通的，当且仅当存在一系列图$G_0 = K_4, G_1, \dots, G_k = G$，使得每个$G_{i+1}$都有一条边$xy$，其两端点的度数至少为3，且满足$G_{i+1}/xy = G_i$。
:::

::: proof
如果$G$是3-连通的，@thm:kcon-contractible-edge就给出向下的序列。3-连通图的好边$xy$的两个端点度数都至少为3，因为每个顶点的度数都至少为3。

反向地，设$G_i$是3-连通的，且$H = G_{i+1}$，$H/xy = G_i$。设$S$是$H$中至多两个顶点的集合；我们证明$H - S$是连通的。若$S$避开$x$和$y$，则$(H - S)/xy = G_i - S$是连通的，因此$H - S$是连通的。若$S = \{x, y\}$，则$H - S = G_i - v_{xy}$，它是连通的。若$S$包含$x$但不包含$y$，令$S'$为$S$，其中$x$被$v_{xy}$所替代。则$H - S$是$G_i - S'$与$y$的并集。第一部分是连通的，且$y$在其中有一个邻点，因为$y$的度数至少为3。当$y$代替$x$的情况也相同。
:::

## 轮图

::: definition def:kcon-wheel (轮图)
对于$n \ge 3$，**轮**图$W_n$就是圈$C_n$，即[轮缘]{.idx}，再加一个顶点，即[中心点]{.idx}，它与轮缘上的所有顶点都相邻。从中心点出发的边称为[辐条]{.idx}。
:::

::: lean def:kcon-wheel
:::

轮图$W_3$就是$K_4$，@fig:kcon-contraction的中间图是$W_4$。每个轮图都是3-连通的：去掉中心点后还剩一个圈，而中心点连接其余所有顶点。对$W_n$的一条轮缘边进行收缩，当$n \ge 4$时，得到$W_{n-1}$。收缩辐条后得到的图不是3-连通的。

Tutte要求更多：一种不合并任何边的收缩，使得$e$不在任何三角形上。轮图正是这种性质不成立的图。在$W_n$中当$n \ge 4$时，删去任何一条边都会留下一个度数为2的顶点，而且每条轮缘边都与中心点构成一个三角形。

::: theorem thm:kcon-tutte-wheel (Tutte的轮定理) {lean="none: needs wheels, edge contraction and 3-connectivity, which Mathlib does not have; the proof is long"}
设$G$是一个不是轮图的3连通图。则$G$存在一条边$e$，使得$G - e$是3连通的，或者$e$不在任何三角形上且$G/e$是3连通的。
:::

Tutte的证明见@tutte1961。因此，每个3-连通图都可以从一个轮图通过加边和分裂顶点得到。@cor:kcon-from-k4从$K_4 = W_3$出发，只用分裂操作，但它的一次分裂可能同时加几条边。

::: check chk:kcon-three-connected
1. 收缩边 $K_{3,3}$。结果是 3-连通的吗？
2. 立方体$Q_3$的哪些边是好的，按照@thm:kcon-contractible-edge的标准？
3. 为何$W_n$在$n \ge 4$处收缩一条辐条，会留下两个度数为2的顶点？
:::

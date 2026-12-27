---
title: 局部连通性
---

连通性是整个空间的一个性质。另一个性质则要求在每个点附近存在连通集，且我们可以使其任意小。

::: definition def:tcon-locally-connected (局部连通空间)
一个拓扑空间$X$是**局部连通的**，当且仅当对每个$x \in X$和$x$的每个邻域$N$，都存在一个连通开邻域$V$，使得$x \in V \subseteq N$。
:::

::: lean def:tcon-locally-connected
:::

::: definition def:tcon-locally-path-connected (局部路径连通空间)
一个拓扑空间$X$是**局部路径连通的**，当对于每一个$x \in X$和每一个$N$邻域$x$，都存在一个路径连通的开集$V$，使得$x \in V \subseteq N$。
:::

::: lean def:tcon-locally-path-connected
:::

由@thm:tcon-paths可知，局部路径连通的空间是局部连通的。空间$\mathbb{R}^n$是局部路径连通的，因为它的开球是凸的，而$\mathbb{R}^n$的每一个开子集也是凸的。离散空间是局部路径连通的，因为每个点都是开集，但当点数多于两个时，它就不连通了。因此，局部性质不能推出全局性质。

空间$K$是路径连通的，但它在点$x = (0, \tfrac12)$处不是局部连通的（@prop:tcon-comb）。设$N$为$K$中到$x$的距离小于$\tfrac14$的点集，并设$V \subseteq N$是满足$x \in V$的开集。则$V$含有某个点$(1/n, \tfrac12)$，其中$n$取某个值。取$c$，使得$1/(n + 1) < c < 1/n$。$N$中没有点的第一坐标为$c$，因此$V$是其第一坐标小于$c$的点与第一坐标大于$c$的点的并。这两个集合在$V$中都是开的且非空，所以$V$不连通。由@fig:tcon-local可知集合$N$。

::: figure fig:tcon-local {fig=g1-tcon-local width=0.75}
$x = (0, \tfrac12)$附近的梳状空间。以$x$为圆心、半径为$\tfrac14$的圆盘与梳状空间的交是一个由竖直的线段构成的集合$N$。在$N$中围绕$x$的开集包含两条线段的部分，而在$c$处介于两者之间的竖直线把它分开。
:::

::: theorem thm:tcon-open-path-connected (开集的连通分支)
设$X$是一个拓扑空间。

1. 空间$X$是局部连通的，当且仅当对$X$的每个开集$U$，$U$的每个连通分支都是开集。
2. 设$X$是局部路径连通的，且$U$是$X$中的开集。则$U$的路径连通分支是开集，且它们就是$U$的连通分支。特别地，$X$的每个开连通子集都是路径连通的。
:::

::: proof
*第一部分.* 设$X$是局部连通的，设$C$是$U$的一个连通分支，且设$x \in C$。存在一个连通的开集$V$，满足$x \in V \subseteq U$，且$V \subseteq C$，因为$C$是$U$中包含$x$的最大连通子集。所以$C$是开集。反之，设$N$是$x$的一个邻域，且设$U \subseteq N$是满足$x \in U$的开集。$x$在$U$中的连通分支是开集且连通，它满足$x$，并且位于$N$内。

*第 2 部分.* 设$P$是$U$的一个路径分支，且设$x \in P$。存在一个路径连通的开集$V$，满足$x \in V \subseteq U$，且$V$中的每一点都在$V$中与$x$相连，所以$V \subseteq P$。因此$P$是开集。$U$的其他路径分支也都是开的，所以$P$在$U$中也是闭集。设$C$是$U$中$x$所在的分支。则由@thm:tcon-paths得$P \subseteq C$。集合$P \cap C = P$在$C$中既是开的又是闭的，且非空，所以它就是$C$。
:::

::: lean thm:tcon-open-path-connected
:::

对于$X = \mathbb{R}^n$，第2部分再次给出@thm:mcon-open-path-connected。平面的一个开集分解为若干个开连通分量，在每个连通分量内，任意两点之间都存在一条路径，如@fig:tcon-open-set所示。

::: figure fig:tcon-open-set {fig=g1-tcon-open-set width=0.8}
平面中的一个开集$U$，包含三个分支$C_1$、$C_2$和$C_3$。$C_1$中的一条路径连接其中的两个点。$U$中没有路径把$C_1$和$C_2$连接起来。
:::

::: check chk:tcon-local
1. 兰兰的子空间$\{ 0 \} \cup \{ 1/n : n \ge 1 \}$是否是$\mathbb{R}$的局部连通子空间？
2. 证明$\mathbb{Q}$不具有局部连通性。
3. 设$X$连通且局部路径连通。证明$X$是路径连通的。
:::

---
title: Chvátal-Erdős 定理
---

到目前为止的条件都只考察度数。一个图的度数可以很小，却仍因结构上的原因而成为哈密顿图：它很难被分割，而且没有很大的互不相邻的顶点集。Chvátal和Erdős比较了两个数[@chvatal1972]。第1章的连通度$\kappa(G)$是分离集大小的最小值。D1中的独立数$\alpha(G)$是独立集大小的最大值。

::: theorem thm:ham-chvatal-erdos (Chvátal–Erdős定理) {lean="none: rests on Menger's theorem, which is not in Mathlib"}
设$G$有$n \ge 3$个顶点。若$\kappa(G) \ge \alpha(G)$，则$G$是哈密顿图。
:::

::: proof
令$k = \kappa(G)$。若$\alpha(G) = 1$，则$G = K_n$，它是哈密顿图。所以设$\alpha(G) \ge 2$。此时$k \ge 2$，所以$G$中有圈。设$C$为最长圈。由@prop:kcon-dirac-cycle，任意$k$个顶点都在同一个圈上，所以$C$至少有$k$个顶点。

假设某个顶点$x$不在$C$上。由扇形引理（@lem:kcon-fan），存在$k$条路径$P_1, \dots, P_k$，从$x$连到$V(C)$，它们只交于$x$，且只在端点$u_1, \dots, u_k$处与$C$相交。固定$C$的一个绕行方向，令$u_i^+$为$u_i$之后的下一个顶点。下面证明三个事实，每个事实都说明存在比$C$更长的圈。

1. 没有$u_i^+$是端点$u_j$。否则，把$C$中的边$u_i u_j$替换为：从$u_i$沿$P_i$反向走到$x$，再沿$P_j$正向走到$u_j$的路径。这样得到的新圈也包含$x$。
2. 没有$u_i^+$与$x$相邻。否则，把边$u_i u_i^+$替换为：沿$P_i$反向走到$x$，再加上边$x u_i^+$。
3. 没有两个顶点$u_i^+$和$u_j^+$相邻。否则考虑如下圈：从$x$沿$P_i$走到$u_i$，沿$C$反向从$u_i$走到$u_j^+$，经过边$u_j^+ u_i^+$，沿$C$正向从$u_i^+$走到$u_j$，再沿$P_j$回到$x$。这个圈经过$C$的所有顶点，并且也包含$x$。

顶点$u_1^+, \dots, u_k^+$互不相同，因为端点$u_i$互不相同，且其中没有一个等于$x$。由事实2和事实3，集合$\{x, u_1^+, \dots, u_k^+\}$是独立集。它有$k + 1 > \alpha(G)$个顶点，矛盾。所以$C$包含所有顶点。
:::

@fig:ham-chvatal-erdos说明了第三个事实。若存在那条虚线边，就可以沿一条扇形路径从圈上出去，沿$C$的两个方向绕行，再沿另一条扇形路径回到圈上，得到一个圈。

::: figure fig:ham-chvatal-erdos {fig=d3-ham-chvatal-erdos width=0.6}
@thm:ham-chvatal-erdos的证明（$k = 3$）。圈$C$是那个圆，$x$在圆外。三条扇形路径把$x$连到$u_1, u_2, u_3$，空心顶点是沿$C$顺时针方向的下一批顶点。如果有虚线边，那么圈$x$、$u_1$，沿$C$回到$u_2^+$，$u_1^+$，沿$C$到$u_2$，$x$就会比$C$更长。
:::

这个定理是紧的。图$K_{k,k+1}$满足$\kappa = k$和$\alpha = k + 1$，但它不是哈密顿图。彼得森图满足$\kappa = 3$和$\alpha = 4$。对$K_{k,k}$，这两个数都是$k$，而定理保证存在哈密顿圈。这个条件完全不看度数。

与$K_1$做联运算，就得到关于路径的版本。

::: corollary cor:ham-path-chvatal-erdos (路径) {lean="none: rests on thm:ham-chvatal-erdos"}
若$\kappa(G) \ge \alpha(G) - 1$，则$G$是可追踪的。
:::

::: proof
如果$G$有一个顶点，则它是可迹的。否则设$G' = G \vee K_1$，新增顶点$y$。$G'$的每一个分离集都包含$y$，因为$y$与所有其他顶点相邻，并且在移除$y$后能分离$G$。因此$\kappa(G') \ge \kappa(G) + 1$，这在$G'$为完全图时也成立。$G'$中任意一个包含两个或更多顶点的独立集都不包含$y$，所以$\alpha(G') = \alpha(G)$。故$\kappa(G') \ge \alpha(G')$，且$G'$至少有三个顶点。由@thm:ham-chvatal-erdos知$G'$是哈密顿图，@prop:ham-traceable完成证明。
:::

`examples/D3/hamilton`的检验在随机图上验证了@thm:ham-chvatal-erdos。它用第一章的流程序计算$\kappa$，并通过搜索计算$\alpha$，并发现超过200个具有$\kappa \ge \alpha$的图，它们都是哈密顿图。

::: check chk:ham-chvatal-erdos
1. 计算循环$C_n$、轮图$W_n$（由一个循环$C_n$和一个与它所有顶点相连的顶点组成）以及立方体$Q_3$的$\kappa$和$\alpha$。定理适用于哪些情况？
2. 为什么证明中的顶点$u_i^+$与$x$不同？
3. 彼得森图有一个哈密顿路径。本节中的哪个陈述说明了这一点？
:::

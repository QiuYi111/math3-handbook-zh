---
title: 最短的巡回路线
---

一架无人机每天随机访问正方形城镇中的$N$个地点后返回起点。每日最短路径的长度如何变化？其长度随$N$增长，但波动并不随之变化。

访问$[0, 1]^2$中点$x_1, \ldots, x_N$的巡回路线以某个循环顺序$i_1, i_2, \ldots, i_N, i_1$访问各点。其各步为距离$\lvert x_{i_{k+1}} - x_{i_k} \rvert$，总长度是这些距离之和。设$T(x)$为巡回路线的最小长度。当$N = 1$时，它为$0$；当$N = 2$时，它是两点距离的两倍。

哪些权重能证明$T(x)$很大？我们需要估计其平方和，因此要找一条巡回路线，使所有$N$的步长平方和都有界。

::: lemma lem:tcd-squares (步长很小的一条巡回路线) {lean="none: a recursion on triangles in the plane, not in Mathlib"}
所有点$x_1, \ldots, x_N \in [0, 1]^2$（其中$N \ge 1$）都有一条巡回路线，其步长平方和至多为$4$。
:::

用一条对角线将正方形切成两个直角三角形。在每个三角形中，都有一条路径，从斜边的一端出发，经过其中所有点$x_i$，到达斜边的另一端。我们可以使它各步长的平方和至多为斜边长的平方。@exr:tcd-squares给出了各步长。常数$4$是最优的：当正方形两个对角顶点唯一的两步巡回路线步长为$\sqrt2$时，取最大值。

::: theorem thm:tcd-tour (最短路径的长度) {lean="none: rests on thm:tcd-weights"}
设$X_1, \ldots, X_N$为$[0, 1]^2$中的独立随机点，分布任意，并设$M$为$T(X)$的中位数。则对每个$t \ge 0$，
$$ \mathbb{P}\big( \lvert T(X) - M \rvert \ge t \big) \le 4e^{-t^2/64} . $$ {#eq:tcd-tour}
:::

如果$x$和$y$中有一些点重合，我们就沿$y$的最佳巡回路线走，并绕道去访问$x$中缺少的点。绕道的长度就是权重。

::: proof
函数$T$是连续的，作为有限个连续函数的最小值。对每个$x \in ([0, 1]^2)^N$，选择一条@lem:tcd-squares的路径，并令$s_i(x)$为到达$x_i$这一步的步长。则$\sum_i s_i(x)^2 \le 4$。我们证明了
$$ T(x) \le T(y) + 2 \sum_{i=1}^N s_i(x) \, \mathbf{1}_{x_i \ne y_i} \qquad \text{for all } y . $$ {#eq:tcd-tour-weights}
所以@thm:tcd-weights适用于$\alpha_i = 2s_i$和$\sigma^2 = 16$，两个尾部部分给出@eq:tcd-tour。

设$J$为索引$i$的集合，且满足$x_i = y_i$。若$J$为空，则右边至少为$\sum_i s_i(x)$。这是$x$的一条路径长度，因此至少为$T(x)$。

设$J$非空。从一条长度为$T(y)$的$y$的路径出发，它访问了所有满足$i \in J$的点$x_i$。所选的$x$路径被分割成若干段弧。每一段弧从一个满足$j \in J$的点$x_j$出发，经过所有索引不在$J$中的点$x_{i_1}, \ldots, x_{i_m}$，最终到达下一个索引在$J$中的点。当$y$的路径到达$x_j$时，沿该弧走至$x_{i_m}$，再原路返回。此绕行的长度为$2(s_{i_1} + \cdots + s_{i_m})$。完成所有绕行后，得到一条经过$x$中所有点的闭合路径，其长度等于@eq:tcd-tour-weights的右边。

现在按照行走首次到达的顺序访问$x$中的点，并省略其他停靠点。由三角不等式可知，这条经过$x$的路径长度不超过原行走路径。
:::

若一个点移动，路径可能会改变一个常数。因此，有界差值仅能给出量级$\sqrt N$，而这正是路径长度的量级。

::: proposition prop:tcd-tour-mean (路径长度的阶) {lean="none: a computation with a nearest neighbor"}
每一个$x \in ([0, 1]^2)^N$都有$T(x) \le 2\sqrt N$。如果$X_i$相互独立且均匀分布，并且$N \ge 2$，那么$\mathbb{E} \, T(X) \ge \frac12 \sqrt N$。
:::

上界为@lem:tcd-squares，由柯西-施瓦茨不等式得到。下界则将每一步与到最近其他点的距离进行比较（@exr:tcd-tour-mean）。@fig:tcd-tour给出了这两个界。

::: figure fig:tcd-tour {fig=p8-tcd-tour width=1.0 panels=2}
左图：通过局部搜索找到的$200$个随机点构成的路径，路径长度为$10.77$。右图：同一搜索方法对$40$个不同随机点集（点数分别为$N = 25$、$50$、$100$和$200$）所得到的路径长度（以点表示），以及@prop:tcd-tour-mean的上下界$\frac12 \sqrt N$和$2 \sqrt N$（虚线表示）。
:::

搜索不一定能找到最短路径，因此这些长度都是上界。

Jillian Beardwood、John Halton 和 John Hammersley 对长度进行了进一步研究。对于独立均匀的点，$T(X)/\sqrt N$以概率$1$收敛到一个常数[@beardwood1959]。该常数的公式目前未知。

::: check chk:tcd-tour
设$N = 4$，且这些点是正方形的顶点。求$T(x)$和步长的平方和。
:::

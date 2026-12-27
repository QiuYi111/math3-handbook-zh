---
title: 练习
---

::: exercise exr:kcon-small-values {level=1 compute=true}
求每幅图形的$\kappa$、$\kappa'$和$\delta$，并用`examples/D3/flow`的`Kappa`和`EdgeKappa`检验答案。

1. $K_{2,4}$.
2. 立方体 $Q_3$。
3. 轮子 $W_5$。
4. @fig:kcon-opening的网络。
5. @fig:kcon-fan的图像。
:::

::: exercise exr:kcon-blocks-example {level=1}
图$G$的顶点是$1, \dots, 10$，边是$12$、$13$、$23$、$34$、$45$、$46$、$56$、$67$、$78$、$79$、$89$和$5\,10$。求它的割点、桥和块，并画出它的块-割点树。哪些块是叶块？
:::

::: exercise exr:kcon-cube-ears {level=1}
写出立方体的耳分解 $Q_3$。它有多少条路径？能否选择一条路径，使得每一条在 $P_0$之后的耳的长度为1或3？
:::

::: exercise exr:kcon-cube {level=2}
证明对所有 $d \ge 1$ 成立 $\kappa(Q_d) = d$。利用 $Q_d$ 是两个 $Q_{d-1}$ 通过一个完美匹配连接而成这一事实。
:::

::: exercise exr:kcon-leaf-block {level=2}
设$G$与$\delta(G) \ge 2$相连，且假设$G$有一个割点。证明$G$的每一个叶块都是2-连通的，因此$G$至少包含两个2-连通块。给出一个例子，其中某个其他块是桥。
:::

::: exercise exr:kcon-line-graph {level=2}
图$L(H)$是图$H$的边图，其顶点是$H$的边，若两条边有公共端点则它们相邻。由@thm:kcon-menger的第二部分推导出@thm:kcon-menger-edge。在$G$中添加一个与$x$相邻的新顶点$x'$，以及一个与$y$相邻的新顶点$y'$，并在$L(G')$中对顶点$x'x$和$yy'$应用Menger定理。
:::

::: exercise exr:kcon-diameter-two {level=2}
证明一个图$G$中任意两个顶点之间的距离不超过2，则该图具有$\kappa'(G) = \delta(G)$。取一个最小边割集$[X, \overline{X}]$，其边数少于$\delta(G)$，说明$\lvert X \rvert > \delta(G)$，并找出两个距离至少为3的顶点。
:::

::: exercise exr:kcon-dirac-sharp {level=2}
设 $k \ge 2$。证明 $K_{k, k+1}$ 是 $k$-连通的，但没有一个环经过其较长边上的所有 $k + 1$ 个顶点。因此 $k$ 不能被 $k + 1$ 替代于 @prop:kcon-dirac-cycle 中。
:::

::: exercise exr:kcon-block-tree {level=3}
完成@thm:kcon-block-tree的证明：说明块-割点图中没有环。假设它存在一个环$B_1\,c_1\,B_2\,c_2 \dots B_r\,c_r\,B_1$，并证明$B_1 \cup \dots \cup B_r$是连通的且没有割点。
:::

::: exercise exr:kcon-closed-ears {level=3}
证明@thm:kcon-closed-ears。对于一个方向，说明将一个耳或一个闭合耳添加到一个不含桥的图中，得到的仍是不含桥的图。对于另一个方向，参照@thm:kcon-whitney-two-connected中（1）推出（3）的证明过程。
:::

::: exercise exr:kcon-robbins {level=3}
一个图的$G$给出每条边$uv$一个方向$uv$和$vu$。当所得的有向图中从任意顶点到其他任意顶点都存在有向路径时，称为强有向图。证明罗宾斯定理@robbins1939：一个连通图存在强有向图当且仅当它没有桥。使用@thm:kcon-closed-ears。
:::

::: exercise exr:kcon-halin-two {level=3}
一个2连通图$G$是[最小2连通图]{.idx}，当且仅当移除每条边$e$后图$G - e$不再2连通。证明：最小2连通图中存在一个度数为2的顶点。考察一个耳分解中的最后一个耳。
:::

::: exercise exr:kcon-edge-mader {level=3}
设 $k \ge 1$。证明：每个具有 $n \ge 2$ 个顶点且边数超过 $(k - 1)(n - 1)$ 的图，都包含一个 $k$-边连通的子图。取一个顶点数为 $m_H > (k - 1)(n_H - 1)$ 且顶点数尽可能少的子图 $H$。推得当平均度至少为 $2k - 2$ 时，若 $k \ge 2$，则存在一个 $k$-边连通的子图，并与 @thm:kcon-mader 比较。
:::

::: exercise exr:kcon-whitney-sharp {level=3}
证明@thm:kcon-whitney-inequality是最优的：对所有整数$1 \le a \le b \le c$，存在一个图，其具有$\kappa = a$、$\kappa' = b$和$\delta = c$。从两个不相交的$K_{c+1}$的副本出发，并在它们之间添加$b$条边。
:::

::: exercise exr:kcon-fewer-pairs {level=3}
设$v_1, \dots, v_n$为图$G$的顶点，该图不是完全图，且$\kappa(G) = k$。证明：$\kappa(G)$是在满足$i \le k + 1$、$j > i$且$v_iv_j$不是边的一切顶点对上的最小局部数$\kappa(v_i, v_j)$。把这一方法改写成对`Kappa`的改动，使改动事先不知道$k$，并且运行`Local`的次数更少。
:::

::: exercise exr:kcon-konig-menger {level=3}
由@thm:kcon-menger的第一部分推导出柯尼格定理（@thm:konig），再由柯尼格定理推导出霍尔定理（@thm:hall）。
:::

::: exercise exr:kcon-goring-directed {level=4}
Göring 的证明 [@goring2000] 适用于无向图。解释当$G$是有向图、$e$是一条弧、且$A$-$B$路径是有向路径时，哪个步骤会失败。然后由@thm:kcon-menger-directed证明@thm:kcon-menger第一部分的有关有向形式，方法是将每个顶点拆成一条弧。
:::

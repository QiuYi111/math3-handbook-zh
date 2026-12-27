---
title: 练习
---

::: exercise exr:line-points-on {level=1}
直线$\ell$的向量方程为$\mathbf{r} = (2, -1) + t(3, 2)$。

（a）求直线$\ell$上满足$t = 0$、$t = 1$和$t = -2$的点。

(b) 点$(8, 3)$在$\ell$上吗？点$(5, 2)$在$\ell$上吗？
:::

::: exercise exr:line-through-two {level=1}
设$A = (1, 4)$和$B = (3, -2)$。写出直线$AB$的向量方程和参数方程。当$t$取什么值时，得到线段$AB$的中点？哪个点对应$t = 2$？
:::

::: exercise exr:line-normal-read {level=1}
对于直线$2x - 5y = 7$，给出一个法向量、一个方向向量和一个点。然后写出该直线的向量方程。
:::

::: exercise exr:line-to-normal-form {level=1}
把每条直线写成方程$n_1 x + n_2 y = c$。

(a) $\mathbf{r} = (1, 2) + t(3, -1)$

(b) $\mathbf{r} = (0, -2) + t(1, 4)$
:::

::: exercise exr:line-parallel-perp {level=1}
有四条直线：$\ell_1$是$\mathbf{r} = (0, 1) + t(2, 3)$，$\ell_2$是$3x - 2y = 5$，$\ell_3$是$\mathbf{r} = (4, 0) + t(-3, 2)$，$\ell_4$是$2x + 3y = 1$。哪些直线对互相平行？哪些直线对互相垂直？
:::

::: exercise exr:line-distance-compute {level=1}
（a）求点$(1, 2)$到直线$5x - 12y = 6$的距离。

(b) 求原点到直线 $x + y = 4$的距离。
:::

::: exercise exr:line-meet-compute {level=2}
求直线$\mathbf{r} = (1, 0) + t(1, 2)$与$\mathbf{r} = (0, 5) + s(1, -1)$的交点，并在两条直线上验证该交点。
:::

::: exercise exr:line-same-or-not {level=2}
设$\ell$为直线$\mathbf{r} = (1, 1) + t(2, -1)$。判断每条直线是否是$\ell$，是否与$\ell$平行且不同，或与$\ell$相交于一点。

(a) $\mathbf{r} = (5, -1) + s(-4, 2)$

(b) $\mathbf{r} = (3, 1) + s(-4, 2)$

(c) $\mathbf{r} = (3, 1) + s(1, 1)$
:::

::: exercise exr:line-angle-compute {level=2}
证明两条直线的夹角等于它们法向量的夹角，该夹角取至多$90^\circ$。然后求直线$x - 2y = 3$和$3x + y = 1$的夹角。
:::

::: exercise exr:line-ship-speed {level=2}
一艘船于12:00从$(2, -1)$点出发，每小时沿向量$(3, 4)$移动，单位为千米。

14:30 时船在何处？

它每小时行驶多少千米？

（c）海岸是直线$y = 11$。船何时、在哪里到达海岸？

（d）写出路径的向量方程，参数为行驶的距离（单位：公里）。
:::

::: exercise exr:line-foot-compute {level=2}
求点$P = (5, 0)$到直线$\mathbf{r} = (0, 1) + t(1, 1)$的垂足。用两种方法求点$P$到这条直线的距离：用垂足的方法，以及用@thm:distance-point-line的方法。
:::

::: exercise exr:line-parallel-distance {level=2}
（a）求平行直线 $3x + 4y = 2$ 和 $3x + 4y = 17$ 之间的距离，即从一条直线上的一点到另一条直线的距离。

（b）证明两条直线$n_1 x + n_2 y = c_1$与$n_1 x + n_2 y = c_2$之间的距离为$|c_1 - c_2| / \lVert \mathbf{n} \rVert$。
:::

::: exercise exr:line-reflect {level=2}
点$P$关于一条直线的镜像点$P'$，是与该点具有相同垂足$F$、且满足$\overrightarrow{FP'} = -\overrightarrow{FP}$的点。求点$P = (5, 0)$关于直线$x - y = -1$的镜像点。
:::

::: exercise exr:line-two-ships {level=3}
两艘船做匀速运动。在时刻$t$（自中午起算的小时数），船1位于$(0, 0) + t(3, 1)$，船2位于$(6, -2) + t(1, 3)$，单位为千米。

路径相交吗？如果相交，交点在哪里？

船会相遇吗？

（c）两艘船什么时候距离最近？最近距离是多少？
:::

::: exercise exr:line-bisectors {level=3}
找出到直线$3x + 4y = 12$和到$x$轴距离相等的所有点。证明这些点构成两条直线，且这两条直线互相垂直。
:::

::: exercise exr:line-triangle-area {level=3}
（a）求顶点为$A = (1, 1)$、$B = (5, 2)$和$C = (2, 6)$的三角形的面积，等于底边$AB$乘以点$C$到直线$AB$的距离，再除以2。

（b）证明：以$\overrightarrow{AB} = (u_1, u_2)$和$\overrightarrow{AC} = (v_1, v_2)$为两边的三角形，面积为$\tfrac{1}{2}|u_1 v_2 - u_2 v_1|$。
:::

::: exercise exr:line-sides {level=3}
不在直线$\ell$上的两点$P$和$Q$，当线段$PQ$与$\ell$不相交时，位于$\ell$的同一侧。设$\ell$为直线$\mathbf{n} \cdot \mathbf{r} = c$。证明：$P$和$Q$位于$\ell$的同一侧，当且仅当数$\mathbf{n} \cdot \mathbf{p} - c$和$\mathbf{n} \cdot \mathbf{q} - c$同号。
:::

::: exercise exr:line-perp-bisector {level=3}
设$A$和$B$是不同的点。证明：满足$PA = PB$的点$P$构成直线
$$ 2(\mathbf{b} - \mathbf{a}) \cdot \mathbf{r} = \lVert \mathbf{b} \rVert^2 - \lVert \mathbf{a} \rVert^2, $$
这条直线经过$AB$的中点，并且垂直于$AB$。求$A = (1, 2)$和$B = (5, 4)$对应的这条直线。
:::

::: exercise exr:bisectors-meet {level=4 source=coxeter1967}
证明：三角形$ABC$三条边的垂直平分线交于一点$M$，且以$M$为圆心、经过$A$的圆也经过$B$和$C$。求$M$对应$A = (0, 0)$、$B = (4, 0)$和$C = (0, 2)$的值。
:::

## 谈谈它

1. 一条直线可以用向量方程或用方程$n_1 x + n_2 y = c$表示。在本章的哪些任务中，哪种形式更合适？与同伴一起列出清单。
2. 用画图、不用公式的方式向朋友解释：为什么$3x + 4y = 12$中的数3和4给出的方向是横穿直线的，而不是沿着直线的。
3. 两条航线相交的船只未必会相遇。雷达操作员必须计算什么才能预警碰撞？为什么仅知道两条路径的交汇点还不够？
4. 项目：在城市地图上，选一条笔直的道路和附近的一栋房子。在地图上画网格，把道路写成向量方程，并计算房子到道路的最短距离。在地图上量出该距离并进行比较。

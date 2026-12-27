---
title: 练习
---

::: exercise exr:space-plot-points {level=1}
设$P = (3, 1, 2)$。写出以$O$和$P$为对角顶点、棱沿坐标轴方向的长方体的八个顶点的坐标。哪些顶点在坐标轴上？按图@fig:space-box画出这个长方体。
:::

::: exercise exr:space-lengths {level=1}
（a）求$(2, 3, 6)$和$(1, -4, 8)$的长度。

(b) 求$A = (1, 2, 3)$与$B = (3, -1, 9)$之间的距离。

(c) 求与$(2, 3, 6)$同方向的单位向量。
:::

::: exercise exr:space-dot {level=1}
设 $\mathbf{u} = (1, 2, 2)$、$\mathbf{v} = (2, 1, -2)$ 和 $\mathbf{w} = (2, -2, 1)$。证明其中任意两个向量互相垂直，且这三个向量长度相等。
:::

::: exercise exr:space-line-eq {level=1}
设 $A = (2, 0, -1)$ 和 $B = (4, 3, 1)$。写出直线 $AB$ 的向量方程和参数方程。点 $(8, 9, 5)$ 在这条线上吗？这条线与地板 $z = 0$ 的交点在哪里？
:::

::: exercise exr:space-plane-read {level=1}
对于平面$3x - y + 2z = 6$，给出一个法向量，并验证$(2, 2, 1)$在该平面上。求平面与三个坐标轴的交点。
:::

::: exercise exr:space-right-handed {level=1}
给右手坐标系的各坐标轴重新命名。新坐标系仍是右手坐标系吗？

（a）新的$x$轴是旧的$y$轴，新的$y$轴是旧的$z$轴，新的$z$轴是旧的$x$轴。

(b) 旧的$x$轴和$y$轴互换名称，$z$轴保持不变。

(c) $x$轴和$y$轴保持不变，新的$z$轴指向下方。
:::

::: exercise exr:space-face-diagonals {level=2}
在单位立方体中，两个面的对角线从顶点$V = (1, 1, 1)$延伸到$A = (1, 0, 0)$，再到$B = (0, 1, 0)$；见@fig:space-face-diagonals。用点积求角$AVB$。再从三角形$AVB$出发，不使用向量求出该角。
:::

::: figure fig:space-face-diagonals {fig=s23-space-face-diagonals width=0.45}
两个面的对角线在$V$处相交。虚线段$AB$是另一个面的对角线。
:::

::: exercise exr:space-lines-classify {level=2}
对于每一对直线，判断它们是否相交、平行或为异面直线。如果它们相交，求出交点。

（a）$\mathbf{r} = (1, 2, 0) + t(1, 0, 1)$和$\mathbf{r} = (2, 3, 0) + s(1, -1, 2)$

（b）$\mathbf{r} = (1, 0, 2) + t(2, -1, 1)$和$\mathbf{r} = (0, 1, 0) + s(-4, 2, -2)$

（c）$\mathbf{r} = (0, 0, 1) + t(1, 2, 0)$和$\mathbf{r} = (1, 0, 0) + s(0, 1, 1)$
:::

::: exercise exr:space-distance-plane-compute {level=2}
求点$P = (1, 2, 3)$到平面$2x - y + 2z = 1$的距离，并求平面$P$上最接近该点的点。
:::

::: exercise exr:space-line-plane-parallel {level=2}
直线$\ell$是$\mathbf{r} = (1, 2, 3) + t(1, 0, -1)$。证明$\ell$不与平面$x + y + z = 0$相交，且$\ell$位于平面$x + y + z = 6$内。$\ell$与平面$x + 2y + 3z = 8$的交点在哪里？
:::

::: exercise exr:space-direction-cosines {level=2}
设$\alpha$、$\beta$和$\gamma$分别为非零向量$\mathbf{v}$与向量$\mathbf{e}_1$、$\mathbf{e}_2$和$\mathbf{e}_3$之间的夹角。

（a）对$\mathbf{v} = (1, 2, 2)$，求$\cos\alpha$、$\cos\beta$和$\cos\gamma$，再求这三个角。

（b）证明：对每个非零向量$\mathbf{v}$，都有$\cos^2\alpha + \cos^2\beta + \cos^2\gamma = 1$。
:::

::: exercise exr:space-sphere {level=2}
写出到$C = (1, -2, 2)$距离为 3 的点的方程。这些点构成一个球面。证明原点在此球面上，并求出球面与$z$轴的交点。
:::

::: exercise exr:space-shadow {level=2}
光垂直落下。向量$\mathbf{v} = (x, y, z)$在地面上的投影是$\mathbf{s} = (x, y, 0)$，如图@ex:space-string-angle所示。

（a）证明$\mathbf{s} = \mathbf{v} - \operatorname{proj}_{\mathbf{e}_3} \mathbf{v}$，并证明$\mathbf{s} \cdot \mathbf{e}_3 = 0$。

（b）在过$O$、法向量为$\mathbf{n}$的平面上，投影是$\mathbf{v} - \operatorname{proj}_{\mathbf{n}} \mathbf{v}$。求$(1, 2, 3)$在平面$x + y + z = 0$上的投影，并验证它在平面上。
:::

::: exercise exr:space-reflect-plane {level=2}
求点$P = (1, 1, 3)$关于平面$2x - y - 2z = 4$的对称点$P'$。也就是说，该平面垂直于$PP'$，并且经过线段$PP'$的中点。
:::

::: exercise exr:space-cube-diagonals-angle {level=3}
立方体有四条体对角线，它们连接相对的顶点。求其中两条之间的夹角。并说明为什么四条中任意两条的夹角都相同。
:::

::: exercise exr:space-plane-normal {level=3}
设$A = (1, 0, 1)$、$B = (2, 1, 1)$和$C = (1, 2, 3)$。通过解两个方程，求一个非零向量$\mathbf{n}$，使它垂直于$\overrightarrow{AB}$和$\overrightarrow{AC}$。然后写出平面$ABC$的方程，并用三个点验证这个方程。
:::

::: exercise exr:space-line-foot {level=3}
求直线$\mathbf{r} = (1, 1, 0) + t(1, 1, 2)$上距离$P = (5, 1, 1)$最近的点$F$，以及点$P$到该直线的距离。说明为何在空间中，带有法向量的公式@thm:distance-point-line不适用，而通过垂足$F$的方法却有效。
:::

::: exercise exr:space-two-planes-angle {level=3}
两个平面相交于一条直线时，它们之间的夹角是其法向量之间的夹角，取值在$0^\circ$和$90^\circ$之间。求平面$x + y = 3$与$y + z = 5$之间的夹角。也求出它们交线的方向向量，并说明该方向向量为何垂直于两个法向量。
:::

::: exercise exr:space-skew-distance {level=4 source=strang2016}
在单位立方体中，长对角线$\mathbf{r} = s(1, 1, 1)$与一条棱$\mathbf{r} = (1, t, 0)$位于异面直线上。求出第一条直线上的点$P$和第二条直线上的点$Q$，使得$\overrightarrow{PQ}$同时垂直于这两条直线。证明$PQ$是两条直线之间的最短距离，并求出该距离。
:::

## 讨论

1. 在平面中，一个方程$n_1 x + n_2 y = c$表示一条直线。在空间中，$n_1 x + n_2 y + n_3 z = c$表示一个平面。和同伴讨论：空间中的一条直线需要几个方程？为什么？
2. 向朋友解释：为什么平面内两条不相交的直线一定平行，而空间中两条不相交的直线不一定平行。用两支铅笔演示。
3. 观察房间的一个角落。哪些墙面、棱和地面上的直线互相垂直？哪些直线是异面的？在房间里找出两条异面直线。
4. 项目：像@fig:space-axes那样举起右手。然后转动手，使大拇指指向自己。你看到的手指是否仍沿逆时针方向弯曲？用左手重复这个测试，并记录你的发现。

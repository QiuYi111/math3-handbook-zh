---
title: 本章小结
---

- 光滑映射$F$在$p$处的秩就是$dF_p$（@def:sie-rank）的秩。浸入在每一点都有单射的微分；淹没在每一点都有满射的微分（@def:sie-immersion，@def:sie-submersion）。在一点附近，秩只能上升，不能下降（@prop:sie-rank-semicontinuous）。竖直环面上的高度函数在四个点处秩下降；八字形$(\sin 2t, \sin t)$是单射浸入。
- 秩定理：常秩映射$r$在适当的坐标卡中是$(x^1, \dots, x^m) \mapsto (x^1, \dots, x^r, 0, \dots, 0)$（@thm:sie-rank-theorem）。证明使用了两次反函数定理。浸入局部上是包含，淹没局部上是投影（@cor:sie-local-forms）。
- 光滑嵌入是浸入，并且是到其像上的同胚（@def:sie-smooth-embedding）。开区间上的八字形，以及环面上斜率为无理数的稠密直线，都是单射浸入，但不是嵌入（@prop:sie-figure-eight，@prop:sie-dense-line）。恰当的单射浸入一定是嵌入，例如从紧致流形出发的单射浸入（@thm:sie-proper-embedding）。
- 嵌入子流形是一个子集，它有子空间拓扑，并且有使包含映射成为嵌入的光滑结构（@def:sie-embedded-submanifold）。一个子集是嵌入子流形，当且仅当它有切片坐标卡；此时它的结构是唯一的（@thm:sie-slice-chart）。光滑映射的图象和嵌入的像都是例子（@prop:sie-graph）。切空间$T_pS$是$T_pM$的子空间，也就是$S$中曲线的速度（@prop:sie-tangent-subspace）。
- $F$的临界点是$dF_p$在该点不是满射的点。正则值是指其水平集上没有临界点的值（@def:sie-critical-point，@def:sie-regular-value）。正则水平集$F^{-1}(c)$是闭嵌入子流形，维数为$m - n$，并且$T_pS = \ker dF_p$（@thm:sie-regular-level-set）。临界值$0$对应的锥面$x^2 + y^2 = z^2$不是子流形。
- 球面；维数为$n(n-1)/2$且$T_I O(n)$为斜对称矩阵的$O(n)$；$SO(n)$；维数为$n^2 - 1$的$SL(n, \mathbb{R})$；以及维数为$3$的$O(2, 1)$，都是正则水平集（@prop:sie-orthogonal-group，@prop:sie-lorentz）。$SO(3)$的凯莱坐标卡给出同样的结构（@prop:sie-so3）。
- 光滑映射是淹没，当且仅当它在每一点都有局部截面（@thm:sie-submersion-sections）。淹没是开映射（@prop:sie-open-map）。如果一个从淹没的靶空间出发的映射与这个淹没的复合是光滑的，那么这个映射也是光滑的（@cor:sie-characteristic）。
- 霍普夫映射$H(z_1, z_2) = (2 z_1 \bar{z}_2, |z_1|^2 - |z_2|^2)$是从$S^3$到$S^2$的淹没，其纤维是圆周$\lambda z$（@prop:sie-hopf-map）。在立体投影图中，任意两条纤维都是互相套连的圆周。
- 浸入子流形带有拓扑和光滑结构，使包含映射成为浸入（@def:sie-immersed-submanifold）。八字形有两个这样的结构。一个从$M$出发的光滑映射，如果取值在$S$中，且作为映入$S$的映射是连续的，那么作为映入$S$的映射是光滑的；当$S$是嵌入子流形时，它总是光滑的（@thm:sie-immersed-smooth）。
- G3的正则曲面是$\mathbb{R}^3$中维度为$2$的嵌入子流形，而G3的图与水平集定理是本章内容的特例（@sec:sie-link-g3）。
- 在计算机上，雅可比矩阵的秩是大于容差的奇异值个数（@alg:sie-rank）。霍普夫映射的微分在每一点的奇异值都是$2$、$2$和$0$（@alg:sie-hopf）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{rank}_{p} F$ | 光滑映射$F$在点$p$处的秩，即其微分$dF_p$的秩 | @sec:sie-rank |

---
title: 本章小结
---

- 一个正则区域是边界由有限个互不相交的曲线多边形构成的紧集（@def:ggb-regular-region）。一种三角剖分将它划分为三角形，这些三角形仅在顶点或整条边上相接，且每条内边属于两个三角形（@def:ggb-triangulation）。三角剖分存在（@thm:ggb-triangulations-exist）。环面具有一种$m, n \ge 3$的网格三角剖分，以及一种有$7$个顶点的三角剖分。
- 一个三角剖分的欧拉示性数是 $\chi = V - E + F$（@def:ggb-euler-characteristic）。在三角形内部或边上添加一个顶点不会改变它（@thm:ggb-refinement）。凸多面体具有 $V - E + F = 2$，由勒让德利用球面多边形的面积证明（@thm:ggb-euler-polyhedra）。
- 对于一个正则区域，$\sum \int_{C_i} \kappa_g\,ds + \iint_R K\,dA + \sum \theta_l = 2\pi\chi(\mathcal{T})$（@thm:ggb-gauss-bonnet-region）。对于一个紧致定向曲面，$\iint_S K\,dA = 2\pi\chi(S)$（@thm:ggb-gauss-bonnet）。所以$\chi$与三角剖分无关，微分同胚保持它（@thm:ggb-chi-invariant）。
- 每个同胚于球面的曲面具有总曲率$4\pi$，每个同胚于环面的曲面具有$0$，且存在曲率$K < 0$的点（@prop:ggb-torus-total）。沿光滑圆圈粘合的区域其欧拉示性数相加（@lem:ggb-gluing），带$k$个孔的球面具有$\chi = 2 - k$。
- 一个亏格为$g$的紧连通曲面，是一个带有$g$个柄的球面（@def:ggb-genus），具有$\chi = 2 - 2g$和$\iint K\,dA = 4\pi(1 - g)$（@prop:ggb-genus-chi）。亏格决定了该曲面在微分同胚意义下的唯一性（@thm:ggb-classification）。若$K > 0$，则$S$微分同胚于球面（@prop:ggb-positive-sphere），且两条简单闭测地线相交（@prop:ggb-closed-geodesics-meet）。
- 向量场在孤立零点处的索引是该场在某一局部坐标下的小圆上的绕数（@def:ggb-index）。它与所取的圆或坐标系无关（@prop:ggb-index-independent）。向量场在紧致定向曲面上各点的索引之和为$\chi(S)$（@thm:ggb-poincare-hopf）。因此，每个在具有$\chi \ne 0$的曲面上的向量场（例如球面）都有一个零点（@thm:ggb-hairy-ball），而环面则存在没有零点的向量场。
- 凸多面体的角亏之和为$4\pi$（@thm:ggb-descartes）。在闭网格上，它们之和为$2\pi(V - E + F)$（@thm:ggb-discrete-gauss-bonnet）。@alg:ggb-discrete算法统计$V$、$E$、$F$以及这些角亏，在亏格从$0$到$3$的网格上，它求得$\chi = 2, 0, -2, -4$以及误差在舍入范围内的各项和$2\pi\chi$。

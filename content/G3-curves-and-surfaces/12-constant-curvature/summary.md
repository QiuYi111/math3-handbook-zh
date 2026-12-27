---
title: 本章小结
---

- 以弧长为参数的轮廓$(\varphi, \psi)$给出的旋转曲面，其曲率$K$为常数当且仅当$\varphi'' + K\varphi = 0$（@eq:ccs-profile）。当$K = 1$时得到球面、纺锤面和凸起面；当$K = -1$时得到双曲型、圆锥型和伪球面（@thm:ccs-revolution）。伪球面是曳物线的旋转曲面，其$K = -1$，面积为$2\pi$（@prop:ccs-pseudosphere）。
- 在测地极坐标下，常曲率$K$的曲面，其度量只依赖于$K$（@eq:ccs-polar-metric）。因此，两个常曲率相同的曲面局部等距，并且存在一个在给定点具有任意指定微分的等距变换（@thm:ccs-minding）。
- 双曲平面是满足$ds^2 = (du^2 + dv^2)/v^2$的半平面$v > 0$。它的曲率是$K = -1$（@thm:ccs-hyperbolic-curvature），测地线沿竖直线和以$u$轴为圆心的半圆延伸，并且对所有时间都有定义（@thm:ccs-hyperbolic-geodesics），三角形的面积是$\pi - (\alpha + \beta + \gamma)$（@prop:ccs-hyperbolic-area）。伪球面是区域$v > 1$，其中$u$对$2\pi$取模（@ex:ccs-pseudosphere-map）。
- 若$k_1$在某点取局部极大值，$k_2$在同一点取局部极小值，且该点不是脐点，则该点处有$K \le 0$（@thm:ccs-hilbert-lemma）。因此，曲率$K$为常数的紧致连通曲面，或满足$K > 0$且平均曲率$H$为常数的紧致连通曲面，必是球面（@thm:ccs-liebmann，@thm:ccs-constant-mean）。
- 若曲面的测地线对所有时间都有定义，则称该曲面是完备的。霍普夫-林诺定理给出了等价条件（@def:ccs-complete，@thm:ccs-hopf-rinow）。当$K \le 0$时，指数映射在整个切平面上是局部微分同胚（@thm:ccs-hadamard）。
- 在满足$K = -1$的曲面上，渐近线构成切比雪夫网，满足$E = G = 1$和$F = \cos\theta$（@thm:ccs-chebyshev）。夹角满足正弦-戈登方程$\theta_{uv} = \sin\theta$（@thm:ccs-sine-gordon），因此该网中每个四边形的面积都小于$2\pi$（@prop:ccs-net-area）。双曲平面上的圆盘可以有任何面积，所以不存在满足$K = -1$的完备曲面能位于$\mathbb{R}^3$中（@thm:ccs-hilbert）。
- 在网格上求解正弦-戈登方程，再结合活动标架方程，可以用计算机得到满足$K = -1$的曲面（@alg:ccs-goursat，@alg:ccs-surface）。扭结给出伪球面。
- 空间中不存在满足$K \le -\delta < 0$的完备曲面（@thm:ccs-efimov），但每个短曲面的$C^1$类等距嵌入都存在（@thm:ccs-nash-kuiper），平坦环面也能嵌入。

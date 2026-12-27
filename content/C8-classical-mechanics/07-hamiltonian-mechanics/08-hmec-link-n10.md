---
title: N10 的保面积映射
---

N10研究保持面积的平面映射。本节展示本章中的流如何产生这类映射。

## 保面积映射 {#sec:hmec-link-n10-maps link=N10}

对一个自由度，固定时间内的流$\Phi_t$是@def:apm-area-preserving意义下的保面积映射。对不含$t$的$H$，@lem:apm-flow-omega是@thm:hmec-liouville在$\mathbb{R}^{2n}$中的第1部分。满足$X^{\mathsf T}JX = J$的矩阵$X$是@def:apm-symplectic-matrix的辛矩阵。如果$H$依赖于$t$，周期为$\tau$，那么映射$\Phi_{\tau,0}$也保持面积，它的各次迭代给出每个周期后的状态。

更重要的来源是二自由度系统。它的相空间维数为$4$，$H$的每个等值面维数为$3$。运动穿过这个等值面上的一个曲面，就得到一个映射：从一次穿过跟到下一次穿过。由@thm:apm-poincare-section，这个映射保持面积$dq_2\,dp_2$。所以平面图能显示某一能量下的整个系统。对球面单摆，常数$p_\varphi$把这个映射的点放在曲线上。对大多数二自由度系统，没有第二个常数，这些点可以填满区域。

N10 用与这里相同的方法，为此类映射证明了@thm:apm-recurrence和@prop:apm-no-attractor，后者说没有任何一点能吸引它的邻近点。N10 讲平均值的章节不只问是否返回，还问状态在每个区域中占多少时间（@sec:erg-recurrence及前面几节）。这个问题是统计力学的起点。

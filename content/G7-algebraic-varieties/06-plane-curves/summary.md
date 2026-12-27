---
title: 本章小结
---

- 代数平面曲线是一个非零齐次式$F$，只差一个常数倍；允许有重因式（@def:pcrv-curve）。次数为$d$的曲线构成一个维数为$\frac{1}{2}d(d + 3)$的射影空间。
- 方程在$p$处的最低次部分给出重数$m_p(F)$和切线（@def:pcrv-multiplicity）。它们与坐标的选取无关（@prop:pcrv-invariant）。
- 若一点在$F$上，则$m_p(F) = 1$成立。则其局部环是离散赋值环，且除切线外，通过$p$的每条直线都对应一个统一生成元（@thm:pcrv-dvr）。
- 一条经过$p$的直线与$F$相交于$p$，交点处的相交重数至少为$m_p(F)$；且当该直线是切线时，这个重数恰好更大（@prop:pcrv-lines）。
- 若$\operatorname{char} k \ne 2$，且一个二重点所在的分支没有重成分，则它形式等价于$y^2 = x^{n + 1}$上的原点，其中$n \ge 1$唯一确定（@thm:pcrv-double-points）。数$n$来自配方法。
- 若$2(d - 1) \ne 0$在$k$中成立，则拐点就是满足$0$的光滑点（@thm:pcrv-hessian）。于是次数至少为$3$的光滑曲线必有拐点（@cor:pcrv-flex）。
- 若$\operatorname{char} k \ne 2, 3$，则每个不可约三次曲线在适当的坐标下都化为$y^2z = x^3 + axz^2 + bz^3$；它光滑当且仅当$4a^3 + 27b^2 \ne 0$。在坐标变换意义下，含结点的不可约三次曲线恰有一个，含尖点的也恰有一个（@thm:pcrv-cubics）。
- 重数为$m$的一个点会消耗$\frac{1}{2}m(m + 1)$个条件。对于多个点，这个数只是上界（@prop:pcrv-conditions）。
- 次数为$d$且有一个重数为$d - 1$的点的不可约曲线是有理的（@prop:pcrv-monoid）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $m_p(F)$, $m_p(f)$ | 点$p$在曲线上的重数 | @sec:pcrv-multiplicity |
| $\operatorname{ord}_p(G)$ | 在曲线的一个光滑点处函数或微分形式的阶数 $p$ | @sec:pcrv-order |
| $A_n$ | 兰兰所说的双点类型看起来像 $y^2 = x^{n + 1}$ | @sec:pcrv-double |
| $H(F)$, $h_F$ | $F$的二阶导数矩阵，及其行列式 | @sec:pcrv-hessian |
| $S_d$ | $x, y, z$中次数为$d$的型的空间，带有$0$ | @sec:pcrv-systems |

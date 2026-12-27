---
title: 本章小结
---

- 在一条直线上，$C^2$类的每个解都是和$F(x + ct) + G(x - ct)$。达朗贝尔公式给出由给定数据确定的唯一解，并且在$[0, T]$上，它以稳定的方式依赖于这些数据（@thm:pwv-dalembert）。对于连续数据，该公式是解的极限（@prop:pwv-generalized）。
- $(x, t)$的值仅使用$[x - ct, x + ct]$中的数据（@def:pwv-domains）。平行四边形法则是一个不含导数的方程（@prop:pwv-parallelogram）。
- 固定端要求在那里满足$g = h = g'' = 0$。解由奇延拓得到，并且在$[0, L]$上具有周期$\frac{2L}{c}$（@prop:pwv-reflection）。
- 球面平均把波动方程变成关于$r$和$t$的方程，该方程一直成立到$r = 0$（@prop:pwv-epd）。当$n = 3$时，函数$rM_u$像弦一样运动（@cor:pwv-string）。
- 对于$g \in C^3$和$h \in C^2$，基尔霍夫公式给出$\mathbb{R}^3$中的唯一解（@thm:pwv-kirchhoff）。通过降维，泊松公式给出$\mathbb{R}^2$中的唯一解（@thm:pwv-poisson）。不需要对增长施加任何条件。
- 在$\mathbb{R}^3$中，数据只作用于球面$|y - x| = t$，声音有一个尖锐的前端。在$\mathbb{R}^2$中，波有尾部。在两种情况下，任何信号都不会比速度$c$更快（@prop:pwv-huygens）。
- 在焦点处，解可能失去一阶导数（@prop:pwv-focus）。对于在某个球外为$0$的数据，该解在$\mathbb{R}^3$中至多是$\frac1t$的常数倍（@prop:pwv-decay）。
- 一个$C^2$类源给出迟后势：一个点$y$对$x$产生作用，具有延迟$|y - x|$（@thm:pwv-retarded）。
- 跳跃格式在柯朗数$\lambda = 1$时精确，在$\lambda \le 1$时稳定，在$\lambda > 1$时不稳定，增长率为$\big( \lambda + \sqrt{\lambda^2 - 1} \, \big)^2$（@prop:pwv-leapfrog）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $M_u(x, r, t)$ | 兰兰在时间$t$上，以中心为$x$、半径为$r$的球面上$u$的平均值，也适用于$r$不超过0的情况 | @sec:pwv-spherical-means |
| $\gamma$ | 径向波在原点距离的偶函数形式的初值 | @sec:pwv-focus |
| $\eta$ | 径向波在原点距离的偶函数形式的初速度 | @sec:pwv-focus |
| $\delta$ | 格线在直线上的空间步长 | @sec:pwv-leapfrog |
| $U_j^k$ | 格式在$x = j\delta$处、时间步的$k$倍处算出的值 | @sec:pwv-leapfrog |
| $\lambda$ | 跳跃格式方案的柯朗数 | @sec:pwv-leapfrog |
| $q$ | 跳跃格式的增长率 | @sec:pwv-leapfrog |

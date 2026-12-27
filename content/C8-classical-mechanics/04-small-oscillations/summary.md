---
title: 本章小结
---

- 自然系统的平衡点是$U$（@prop:sosc-equilibria）的临界点。严格局部极小值是稳定的（@thm:sosc-lagrange-dirichlet）。Hessian为负定的临界点是不稳定的（@prop:sosc-maximum-unstable）。
- $T$与$U$的二次部分给出线性方程$T_0q'' + U_0q = 0$（@prop:sosc-linearized）。它们不能证明稳定性。
- 一个基底使二次部分对角化（@thm:sosc-normal-modes）。方程$\det(U_0 - \lambda T_0) = 0$的正根对应一个正常模，具有$\nu = \sqrt\lambda$；根$0$对应$a + bt$。
- 两个频率相近的模式会产生周期为$2\pi/(\nu_2 - \nu_1)$的拍现象。链的模式是正弦波（@prop:sosc-chain）。
- $\lambda_k$是$U_2/T_2$（@prop:sosc-minmax）的最小-最大值。刚度越大，这些数值也越高（@prop:sosc-stiffer）。一个约束条件会生成介于旧值之间的新值，且可能取等（@prop:sosc-interlace）。
- 一个周期性力分别激发每一个模态。在无摩擦的情况下，共振时没有周期性运动（@prop:sosc-forced）。
- 对于周期系数，monodromy 矩阵的迹决定稳定性，除非它等于$\pm2$（@prop:sosc-trace）。快速摆动的支点上的直立摆，当接近条件$d^2\Omega^2 > 2g\ell$时，对小量的$d/\ell$（@prop:sosc-kapitza），其线性方程是稳定的。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $T_0$, $U_0$ | 平衡点处二次部分的矩阵 | @sec:sosc-linearization |
| $T_2$, $U_2$, $L_2$ | 二次项部分和线性化拉格朗日量 | @sec:sosc-linearization |
| $\lambda_k$, $\nu_k$ | @eq:sosc-secular的根及正常频率 | @sec:sosc-normal-modes |
| $s_k$, $y_k$ | 形状与正常坐标 | @sec:sosc-normal-modes |
| $R(x)$ | 商 $U_2(x)/T_2(x)$ | @sec:sosc-rayleigh |
| $\Omega$, $\gamma$, $f$ | 力或支点的速率、摩擦力与作用力 | @sec:sosc-forced |
| $c$, $\tau$, $M$ | 周期系数、其周期及monodromy矩阵 | @sec:sosc-parametric |
| $z$, $d$ | 枢轴的高度及其振幅 | @sec:sosc-parametric |

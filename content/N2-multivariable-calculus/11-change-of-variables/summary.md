---
title: 本章小结
---

- $C^1$类映射把紧集中的容度为零的集合映成容度为零的集合（@lem:cov-lipschitz-content-zero）。矩阵$A$把体积乘以$|\det A|$，且$\int_{A(D)} f = |\det A| \int_D f \circ A$（@thm:linear-change-volume）。剪切保持面积，旋转保持圆盘上的积分。
- 微分同胚是两个开集之间的$C^1$类双射，其逆映射也是$C^1$类（@def:diffeomorphism）。其雅可比行列式$\det J_{\boldsymbol{\Phi}}$在任何点都不为0（@def:jacobian-determinant）。
- 变量替换定理：$\int_{\boldsymbol{\Phi}(D)} f = \int_D (f \circ \boldsymbol{\Phi}) \, |\det J_{\boldsymbol{\Phi}}|$适用于一个微分同胚、一个紧致的Jordan可测集$D$和一个连续函数$f$（@thm:change-of-variables）。证明基于这样一个事实：小立方体在变换后接近平行四边形（@lem:cov-near-parallelogram）。该映射在$D$的边界上可能不是一一对应，或其行列式可能为0（@cor:cov-boundary），但在内部不会出现这种情况（@pit:cov-covering-twice）。
- 在极坐标下，$dA = r \, dr \, d\theta$（@thm:polar-integral）。不要忘记因子$r$（@pit:cov-forgot-r）。函数$e^{-x^2 - y^2}$在整个平面上的积分是$\pi$，因此$\int e^{-x^2} \, dx = \sqrt\pi$（@prop:gaussian-integral-polar）。
- 在柱坐标下，$dV = r \, dr \, d\theta \, dz$；在球坐标下，$dV = \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta$（@thm:spherical-integral）。函数$r^{-p}$在平面原点附近可积，当且仅当$p < 2$；$\rho^{-p}$在空间原点附近可积，当且仅当$p < 3$。
- 单位球的体积满足$\omega_n = \frac{2\pi}{n} \omega_{n-2}$，因此$\omega_n = \pi^{n/2} / \Gamma(\frac{n}{2} + 1)$（@thm:volume-ball）。它在$n = 5$处取得最大值，并趋于0。在高维情况下，立方体的大部分体积位于其角附近，而球体的大部分体积则集中在表面附近。
- 对于对称正定矩阵$A$，有$\int_{\mathbb{R}^n} e^{-\mathbf{x} \cdot A\mathbf{x}} \, d\mathbf{x} = \pi^{n/2} / \sqrt{\det A}$（@prop:gaussian-integral-rn）。这给出了$n$维正态密度的常数。若$A$不是正定矩阵，则积分是无限的（@pit:cov-gauss-positive）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\frac{\partial(x, y)}{\partial(u, v)}$ | 映射$(u, v) \mapsto (x, y)$的雅可比行列式，即其雅可比矩阵的行列式 | @sec:cov-theorem |
| $\omega_n$ | 单位球在$\mathbb{R}^n$中的体积 | @sec:cov-ball |

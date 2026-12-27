---
title: 本章小结
---

- 参数曲线是从区间到$\mathbb{R}^n$的连续映射$\boldsymbol{\gamma}$。其速度$\boldsymbol{\gamma}'$是逐坐标求导得到的，速率是$\lVert \boldsymbol{\gamma}' \rVert$（@def:parametrized-curve，@def:cur-velocity）。$C^1$类曲线若其速度处处不为$\mathbf{0}$（@def:regular-curve），就是正则曲线。
- 弧长$L(\boldsymbol{\gamma})$是内接多边形长度的上确界（@def:arc-length）。细化会使多边形变长，相邻区间的长度相加（@prop:cur-length-additive）。
- $C^1$类曲线的长度是$\int_a^b \lVert \boldsymbol{\gamma}'(t) \rVert \, dt$（@thm:arc-length-integral）。证明用到$\lVert \int \mathbf{f} \rVert \le \int \lVert \mathbf{f} \rVert$（@lem:cur-integral-norm）以及$\boldsymbol{\gamma}'$的一致连续性。像$(t, t\sin(1/t))$这样的连续曲线可以有无限长度（@ex:cur-non-rectifiable）。
- 取$m$个等步长的内接多边形，误差为$h^2$阶；对速率使用辛普森法则，误差为$h^4$阶（@alg:arc-length）。
- 重参数化不会改变长度（@prop:cur-length-invariant）。每条正则曲线都能以弧长为参数重新参数化，且速度为单位速度（@thm:arc-length-parametrization）。
- 单位速度曲线的曲率是 $\kappa = \lVert \mathbf{T}' \rVert$（@def:curvature）。对于任意参数 $\kappa = \lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert / \lVert \boldsymbol{\gamma}' \rVert^3$，在平面中 $\kappa = |x'y'' - y'x''| / (x'^2 + y'^2)^{3/2}$（@prop:curvature-plane-formula）。半径为 $r$ 的圆的曲率是 $1/r$。
- 密切圆的半径为$1/\kappa$，圆心在法线上，并位于曲线弯曲朝向的一侧（@def:osculating-circle）。
- 当空间曲线满足$\kappa > 0$时，弗雷内标架为$\mathbf{T}, \mathbf{N}, \mathbf{B}$（@def:frenet-frame），挠率为$\tau$，满足$\mathbf{B}' = -\tau\mathbf{N}$（@def:torsion）。弗雷内方程为$\mathbf{T}' = \kappa\mathbf{N}$、$\mathbf{N}' = -\kappa\mathbf{T} + \tau\mathbf{B}$和$\mathbf{B}' = -\tau\mathbf{N}$（@thm:frenet-equations）。螺旋线的曲率和挠率都是常数；挠率满足$\tau = 0$的曲线位于一个平面内（@prop:cur-torsion-zero-planar）。
- 点$(\cos t, \sin t)$以单位速度运动，因此从$(1, 0)$到$(\cos\theta, \sin\theta)$的弧长为$\theta$，单位圆的周长为$2\pi$（@prop:circle-arc-length）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\ell(\boldsymbol{\gamma}, P)$ | 内接曲线的多边形的长度，该多边形的顶点位于划分$P$的各点处 | @sec:cur-arc-length |
| $L(\boldsymbol{\gamma})$ | 曲线的弧长，即其内接多边形长度的上确界 | @sec:cur-arc-length |
| $\kappa(s)$ | 曲线在参数 $s$ 处的曲率 | @sec:cur-curvature |
| $\mathbf{T}(s)$ | 正则曲线的单位切向量 | @sec:cur-frenet |
| $\mathbf{N}(s)$ | 曲线的主法向量（曲率大于零时） | @sec:cur-frenet |
| $\mathbf{B}(s)$ | 空间曲线的副法向量，是$\mathbf{T}$与$\mathbf{N}$的叉积 | @sec:cur-frenet |
| $\tau(s)$ | 空间曲线在参数$s$处的挠率 | @sec:cur-frenet |

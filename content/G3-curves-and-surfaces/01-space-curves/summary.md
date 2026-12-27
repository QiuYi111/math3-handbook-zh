---
title: 本章小结
---

- 对于任意参数的正则曲线，$\mathbf{T} = \boldsymbol{\gamma}'/v$，$\mathbf{B}$是$\boldsymbol{\gamma}' \times \boldsymbol{\gamma}''$，$\kappa = \lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert/v^3$和$\tau = \det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'', \boldsymbol{\gamma}''')/\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert^2$（@thm:scv-any-parameter，@alg:scv-frame）的单位向量。
- 框架贯穿密切平面、法平面和主法平面（@def:scv-osculating-plane）。在某点附近，$\boldsymbol{\beta}(s) - \boldsymbol{\beta}(0)$的坐标为$s - \kappa^2 s^3/6$、$\kappa s^2/2 + \kappa' s^3/6$和$\kappa\tau s^3/6$，直到$O(s^4)$（@prop:scv-canonical-form）。一条具有$\tau \ne 0$的曲线穿过其密切平面（@prop:scv-osculating-contact）。
- 刚运动是$\mathbf{x} \mapsto Q\mathbf{x} + \mathbf{b}$与$Q$正交的，当且仅当$\det Q = 1$（@prop:scv-rigid-form，@def:scv-rigid-motion）时为正则的。刚运动保持曲率。正则的保持挠率，非正则的改变其符号（@prop:scv-invariance）。
- 具有连续系数的线性系统$X' = A(s)X + \mathbf{c}(s)$，在整个区间上对每个初值都有唯一解，且皮卡迭代序列收敛至该解（@thm:scv-linear-ode）。
- 斜对称方程组使标架保持正交归一（@lem:scv-skew-orthonormal）。对满足$\kappa > 0$、属于类$C^1$且$\tau$连续的曲率和挠率，存在一条以之为曲率和挠率的单位速度曲线，它在正常刚体运动下唯一（@thm:scv-fundamental）。当$\kappa$和$\tau$为常数时，得到圆柱螺旋线（@cor:scv-helix-unique）；当它们为周期函数时，得到一条在一个刚体运动下重复的曲线（@cor:scv-periodic）。
- 一条具有$\tau \ne 0$的曲线位于球面上当且仅当$\rho\tau + (\rho'\sigma)' = 0$（@thm:scv-spherical）。它是一个广义螺旋线当且仅当$\tau/\kappa$为常数（@thm:scv-lancret）。伯特兰曲线具有$a\kappa + b\tau = 1$（@def:scv-bertrand-curve）。平面曲线的包络是其曲率中心的轨迹，该曲线是它的反演曲线（@prop:scv-evolute-centres）。
- 兰兰与本在点和框架上重建曲线，利用$\kappa$和$\tau$，误差为阶数$h^4$。若不进行修复，框架会像$Lh^5$（@alg:scv-rebuild）般漂移。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\kappa(s)$ | 曲线在参数 $s$ 处的曲率 | @sec:scv-any-parameter |
| $\tau(s)$ | 空间曲线在参数$s$处的扭率 | @sec:scv-any-parameter |
| $\mathbf{T}(s)$ | 曲线的单位切向量 | @sec:scv-any-parameter |
| $\mathbf{N}(s)$ | 曲线的主法向量（曲率大于零时） | @sec:scv-any-parameter |
| $\mathbf{B}(s)$ | 空间曲线的法向量，$\mathbf{T}$与$\mathbf{N}$的叉积 | @sec:scv-any-parameter |

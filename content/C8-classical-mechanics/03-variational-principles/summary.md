---
title: 本章小结
---

- $S(q) = \int L(q, q', t) \, dt$的一阶变分是$\int (L_q \cdot h + L_v \cdot h') \, dt$（@thm:varp-first-variation）。端点上取$0$的所有$h$都使它为零时，称曲线是驻定的。
- 驻定曲线是$\frac{d}{dt}L_v = L_q$（@thm:varp-euler-lagrange）的解。当$L$不依赖于$t$时，$q' \cdot L_v - L$为常数（@prop:varp-beltrami）。
- 摆线是最速降曲线，其时间为$\theta_1\sqrt{r/g}$（@prop:varp-brachistochrone）。细线的时间由@alg:varp-descent-time计算。
- 拉格朗日系统的运动是作用量在端点和时间固定时的驻定曲线（@thm:varp-hamilton-principle）。对振子来说，作用量在$T < \pi$时最小，而在$T > \pi$时不是（@prop:varp-short-minimum）。牛顿法求离散作用量的驻点（@alg:varp-discrete-action）。
- 在约束$G(q) = c$下，若$q$不是$G$的驻点（@prop:varp-isoperimetric），方程即为$L - \lambda K$的方程。半圆是直线上方围成面积最大的图形（@prop:varp-semicircle）。
- 自由运动是长度的驻定曲线，且以恒定速度运行（@prop:varp-free-motion）。能量为$E$的运动，就是长度在$g_E = 2(E - U)g$下的运动，其中$U < E$（@thm:varp-jacobi-metric）。
- 端点和能量固定时，运动使$\int \sum_i p_i \, dq^i$取驻值（@thm:varp-maupertuis）。这个积分是$g_E$的长度（@cor:varp-maupertuis-jacobi）。光走时间最短的路径，并遵循折射定律（@prop:varp-snell）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $S$ | 泛函，即作用量 | @sec:varp-first-variation、@sec:varp-hamilton |
| $h$、$\delta S(q)[h]$ | 变分场与一阶变分 | @sec:varp-first-variation |
| $I(h)$ | 振子的二阶变分 | @sec:varp-hamilton |
| $S_h$ | 离散作用量 | @sec:varp-hamilton |
| $\lambda$ | 约束的乘子 | @sec:varp-constraints |
| $g_E$、$Q_E$ | 雅可比度量及其定义域 | @sec:varp-geodesics |
| $S_0$ | 约化作用量 | @sec:varp-maupertuis |

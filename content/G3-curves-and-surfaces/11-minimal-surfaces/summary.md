---
title: 本章小结
---

- 由$\varphi$对一个区域作法向变分，面积的变化率为$-2\iint H\varphi\sqrt{EG - F^2} \, du \, dv$（@thm:msf-first-variation）。所以曲面是面积的临界点，当且仅当$H = 0$，这些就是极小曲面（@def:msf-minimal-surface、@cor:msf-critical）。图形$z = h(x, y)$是极小曲面，当且仅当$(1 + h_y^2)h_{xx} - 2h_x h_y h_{xy} + (1 + h_x^2)h_{yy} = 0$（@prop:msf-minimal-equation）。
- 悬链面是除平面外唯一的旋转极小曲面（@thm:msf-catenoid），螺旋面是唯一的直纹极小曲面（@thm:msf-catalan）。施尔克曲面$z = \log(\cos y/\cos x)$和恩奈珀曲面也是极小的（@def:msf-scherk、@def:msf-enneper）。
- 在等温坐标下，$\mathbf{x}_{uu} + \mathbf{x}_{vv} = 2\lambda^2 HN$，所以曲面是极小的当且仅当它的坐标函数是调和的（@thm:msf-harmonic）。每个极小曲面都有等温坐标（@thm:msf-isothermal），且不存在紧致极小曲面（@thm:msf-no-compact）。
- Weierstrass 数据$(f, g)$给出极小曲面$\operatorname{Re}\int \big( \frac12 f(1 - g^2), \frac{i}{2} f(1 + g^2), fg \big) \, dz$，其$\lambda = \frac12\lvert f \rvert(1 + \lvert g \rvert^2)$和高斯映射$g$由球极投影读出（@thm:msf-weierstrass）。数据$(1, z)$给出恩奈珀曲面。数据$(e^{it} f, g)$给出伴随族，其成员局部等距且法向量相同（@prop:msf-associate-family）。悬链面与螺旋面互为共轭。
- 极小曲面有$K = -k_1^2 \le 0$（@prop:msf-nonpositive），其高斯映射在$K \ne 0$处是共形的（@thm:msf-gauss-map-conformal）。对 Weierstrass 数据，有$K = -\big( 4\lvert g' \rvert / (\lvert f \rvert (1 + \lvert g \rvert^2)^2) \big)^2$（@prop:msf-curvature-data），恩奈珀曲面的总曲率是$-4\pi$（@prop:msf-enneper-total）。
- 每条有限长度的简单闭曲线都围出一个圆盘型的极小曲面（@thm:msf-douglas-rado）。两个半径为$1$、相距$2c$的圆环，当$c < c^* \approx 0.6627$时由两个悬链面连接，当$c > c^*$时则没有悬链面连接它们（@alg:msf-catenoid）。整个平面上的极小图是一个平面（@thm:msf-bernstein）。
- 松弛法在网格上解极小曲面方程，误差为$d^2$阶（@alg:msf-relax）。Weierstrass-Enneper 公式由多项式数据算出极小曲面（@alg:msf-weierstrass）。

---
title: 本章小结
---

- 圆反演将广义圆映射到广义圆（@thm:pdh-inversion-circles），保持角度并反转方向（@thm:pdh-inversion-angles）。复数形式为 $z \mapsto a + r^2/(\overline{z} - \overline{a})$（@prop:pdh-inversion-complex），且固定每一个与其反演圆正交的圆（@thm:pdh-orthogonal-fixed）。
- 反演群由莫比乌斯变换$z \mapsto (az + b)/(cz + d)$及其共轭（@thm:pdh-inversive-mobius）组成。三个点可确定一个莫比乌斯变换，当四个点的交叉比为实数时，这四个点位于一条广义圆上（@prop:pdh-three-points）。
- 从$(0, 0, -1)$的投影将双曲面映射到庞加莱圆盘（@def:pdh-disc），并保持真实角度。其直线是直径和垂直于单位圆的弧，其反射是反演（@thm:pdh-disc-isometric），其等距变换是$e^{i\theta}(z - a)/(1 - \overline{a} z)$及其共轭（@thm:pdh-disc-isometries）。
- 凯莱映射将圆盘映到半平面（@prop:pdh-cayley-map），其中$\cosh d = 1 + |z - w|^2/(2 \operatorname{Im} z \operatorname{Im} w)$（@thm:pdh-distance-half-plane）。等距变换是$\mathrm{PSL}_2(\mathbb{R})$，以及在$\overline{z}$上行列式为负的映射（@thm:pdh-half-plane-isometries），距离是交叉比的$|\ln|$（@prop:pdh-distance-cross-ratio）。
- 长度微元 $|dz|/y$ 使各线段成为最短曲线（@thm:pdh-geodesics-shortest）。三角形的面积是其亏量（@thm:pdh-area-defect），理想三角形的面积为 $\pi$（@prop:pdh-ideal-area）。
- 双曲圆是欧几里得圆（@thm:pdh-circles），其周长为$2\pi \sinh r$（@prop:pdh-circumference）。极限圆和等距曲线是与边界相切、或与边界在一条直线的两端相交的圆（@def:pdh-horocycle，@def:pdh-equidistant）。
- 正则铺砖$\{p, q\}$恰好存在于$1/p + 1/q < 1/2$（@thm:pdh-tilings）的情况下。@alg:pdh-geodesic和@alg:pdh-tiling通过反射画出它们。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\iota_C$, $\iota_{a,r}$ | 关于圆$C$的反演，或关于圆心为$a$、半径为$r$的圆的反演 | @sec:pdh-inversion |
| $(A, B, C)$ | 广义圆$A\lvert z\rvert^2 + \overline{B} z + B \overline{z} + C = 0$的三元组 | @sec:pdh-inversion |
| $(z_1, z_2; z_3, z_4)$ | 四个复数的交叉比 | @sec:pdh-inversive-group |
| $\mathbb{D}$ | 庞加莱圆盘 | @sec:pdh-disc |
| $\sigma$ | 从$\mathbf{H}^2$到$\mathbb{D}$的投影 | @sec:pdh-disc |
| $C_n$ | 直线$\sigma(L_n)$的三元组 | @sec:pdh-disc |
| $\varphi_a$ | $\mathbb{D}$的等距变换$z \mapsto (z - a)/(1 - \overline{a} z)$ | @sec:pdh-disc |
| $\mathbb{U}$ | 上半平面 | @sec:pdh-half-plane |
| $\psi$ | 凯莱映射$z \mapsto i(1 + z)/(1 - z)$ | @sec:pdh-half-plane |

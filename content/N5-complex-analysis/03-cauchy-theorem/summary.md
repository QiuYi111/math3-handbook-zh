---
title: 本章小结
---

- 平面上的一条曲线是分段光滑映射$z(t)$，其长度为$\int |z'(t)| \, dt$（@eq:cint-length）。
- 围道积分$\int_\gamma f(z) \, dz = \int f(z(t)) z'(t) \, dt$（@def:cint-contour-integral）是 N2 中的一对线积分。
- 在圆上，$\oint (z - c)^n \, dz$对于$n = -1$等于$2\pi i$，对于所有其他整数$n$等于$0$（@prop:cint-circle-powers）。
- 长度估计$|\int_\gamma f| \le M L(\gamma)$（@thm:cint-estimate）使一致极限和级数可以穿过积分号（@prop:cint-uniform-limit），而幂级数的系数是沿圆周的积分（@eq:cint-coefficients）。
- 在圆上使用梯形法则（@alg:cint-trapezoid），其误差随点数呈几何级数下降（@eq:cint-trapezoid-error）。
- 有了原函数，就有$\int_\gamma f = F(\text{end}) - F(\text{start})$（@thm:cint-primitive-integral）。设函数在一个区域上连续，则它有原函数，当且仅当它沿闭合曲线的积分恒为零（@thm:cint-primitive-exists）。
- Goursat 定理（@thm:cint-goursat）：全纯函数沿三角形边界的积分是$0$。允许有一个点，$f$在该点仅连续。
- 星形区域上的柯西定理（@thm:cint-cauchy-disc）：全纯函数有原函数，它沿任一闭合曲线的积分是$0$。
- 指标$n(\gamma, a) = \frac{1}{2\pi i} \oint \frac{dz}{z - a}$（@def:cint-index）是点关于N2的绕数。它是整数，在$\mathbb{C} \setminus \gamma^*$和$0$的各连通分支上保持不变，在无界分支上（@thm:cint-index-integer）也是如此。
- 同伦的闭曲线对全纯函数的积分相同（@thm:cint-homotopy）。
- 在单连通区域（@def:cint-simply-connected）上，每个全纯函数都有原函数（@thm:cint-simply-connected），每个没有零点的全纯函数都有对数和方根（@cor:cint-log-simply-connected）。星形区域是单连通的，环形区域不是。
- 一般形式（@thm:cint-general）：若沿闭链的积分，在闭链对区域外每一点的指标为$0$时等于$0$。在环形区域上，绕中心的两个圆周上的积分相等（@eq:cint-annulus）。

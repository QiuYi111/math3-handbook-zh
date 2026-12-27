---
title: 本章小结
---

- 一条平面曲线以弧长参数化时具有 $\mathbf{T}' = \kappa_s J\mathbf{T}$，其中 $J$ 是旋转量 $\pi/2$。对任意参数 $\kappa_s = \det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'')/\lVert \boldsymbol{\gamma}' \rVert^3$（@def:gpc-signed-curvature，@prop:gpc-signed-formula）。
- 沿一条曲线的连续单位向量场有一个连续的角度函数，该角度函数在相差$2\pi$的整数倍的意义下唯一（@thm:gpc-lifting）。单位切向量的角度函数的导数为$\kappa_s$，而$\kappa_s$在差一个恰当刚体运动的意义下确定一条平面曲线（@prop:gpc-angle-derivative，@thm:gpc-plane-fundamental）。
- 闭合曲线的旋转指数是其角度函数的变化量除以$2\pi$。它是一个整数，等于$\frac{1}{2\pi}\int_0^L \kappa_s\,ds$，且在正则同伦下不变（@thm:gpc-rotation-integer，@prop:gpc-homotopy-invariant）。根据怀特海-格劳斯坦定理，它是正则同伦的唯一不变量（@thm:gpc-whitney-graustein）。
- 一个简单闭合曲线的旋转指数为$\pm 1$（@thm:gpc-hopf）。具有顶点时，积分$\kappa_s$与外角之和为$\pm 2\pi$（@thm:gpc-hopf-piecewise）。
- 一条简单闭曲线是凸的，当且仅当$\kappa_s$不变号（@thm:gpc-convex）。一条闭空间曲线的总曲率至少为$2\pi$，平面凸曲线取等号（@thm:gpc-fenchel），而打结的曲线总曲率大于$4\pi$（@thm:gpc-fary-milnor）。
- 一条长度为$L$的简单闭合曲线围成一个面积$A \le L^2/4\pi$，仅当为圆时取等号（@thm:gpc-isoperimetric）。具有$n$条边的正多边形的比值为$\pi/(n\tan(\pi/n))$，该比值逐渐增大到$1$（@prop:gpc-polygons）。
- 一个$C^3$类的卵形至少有四个顶点，即满足$\kappa_s' = 0$的点（@thm:gpc-four-vertex）。圆上任意一个至少有两个局部极大值和两个局部极小值的连续函数，都是某条简单闭曲线的曲率（@thm:gpc-dahlberg）。
- 采样点可得到转向角、旋转指数、面积和等周比。当曲线在两个采样点之间转向角度达到$\pi$或更大时（@alg:gpc-angle、@alg:gpc-rotation-index、@alg:gpc-isoperimetric），该指数会出错。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\kappa_{s}(s)$ | 平面曲线在参数$s$处的有符号曲率 | @sec:gpc-signed |
| $\theta(s)$ | 平面曲线的单位切向量的角度函数 | @sec:gpc-signed |

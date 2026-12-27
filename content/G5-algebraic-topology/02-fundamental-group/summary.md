---
title: 本章小结
---

- 从$x_0$到自身的回路（loop）是一条以$x_0$为起点和终点的路径，同样也是从圆周出发的一个映射；回路$\omega_n$绕$S^1$转$n$圈（@def:fgrp-loop，@eq:fgrp-omega）。
- 路径同伦保持端点不动。它与路径乘积相容，并且由重参数化可知，路径的乘积在路径同伦意义下满足群律（@def:fgrp-path-homotopy，@lem:fgrp-product-classes，@prop:fgrp-path-laws）。
- $x_0$处的环路类构成基本群$\pi_1(X, x_0)$。从$x_0$到$x_1$的路径$h$给出同构$\beta_h$，凸集是单连通的（@thm:fgrp-group，@thm:fgrp-basepoint，@ex:fgrp-convex）。
- 映射$f$诱导同态$f_*$，且$(g f)_* = g_* f_*$。同伦只会通过改变基点来改变$f_*$，因此同伦等价诱导同构，并且$\pi_1(X \times Y) \cong \pi_1(X) \times \pi_1(Y)$（@def:fgrp-induced，@thm:fgrp-homotopy-invariance，@prop:fgrp-product）。
- 圆上的路径和同伦唯一提升到直线上。环路的度数是其提升的改变量，由此得到$\pi_1(S^1) \cong \mathbb{Z}$和$\pi_1(T^2) \cong \mathbb{Z}^2$（@prop:fgrp-path-lifting，@prop:fgrp-homotopy-lifting，@thm:fgrp-circle，@cor:fgrp-torus）。
- 两个映射$S^1 \to S^1$同伦，当且仅当它们的度数相同；复合映射的度数等于度数的乘积。八字形空间不是单连通的，也不与圆同伦等价（@prop:fgrp-circle-classes，@ex:fgrp-figure-eight）。
- 这个圆盘不能收缩到它的边界上，因此每个映射$D^2 \to D^2$都有一个不动点。每个正次数的复系数多项式都有根；当$n \ge 2$时，$S^n$是单连通的；当$n \ge 3$时，$\mathbb{R}^2 \not\cong \mathbb{R}^n$成立（@cor:fgrp-no-retraction，@thm:fgrp-brouwer，@cor:fgrp-algebra，@prop:fgrp-sphere，@cor:fgrp-plane-not-space）。
- 不动点定理对平面上每个非空紧凸集都成立。由它可以得到：元素为正的$3 \times 3$矩阵有正的特征向量；在圆盘上、边界处指向外侧的向量场必有零点（@ex:fgrp-positive-matrix，@ex:fgrp-vector-field）。
- 每个映射$S^2 \to \mathbb{R}^2$都在一对对径点上取相同的值（@thm:fgrp-borsuk-ulam-two）。
- 对于多边形环，绕度$0$是角度步长在$2\pi$上的总和，或是射线（@alg:fgrp-winding，@alg:fgrp-crossing）穿越次数的带符号计数。第2.7节表明，绕度$0$是N2的环绕数。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $c_x$ | 位于$x$处的常路径或常环路 | @sec:fgrp-examples |
| $\omega_n$ | 绕$S^1$$n$圈的环路 | @sec:fgrp-examples |
| $f \simeq_p g$ | 路径$f$和$g$是路径同伦的 | @sec:fgrp-path-homotopy |
| $[f]$ | 路径$f$的路径同伦类 | @sec:fgrp-path-homotopy |
| $f \cdot g$ | 路径的乘积：先$f$，再$g$ | @sec:fgrp-path-homotopy |
| $\bar{f}$ | 反向路径，$\bar{f}(s) = f(1 - s)$ | @sec:fgrp-path-homotopy |
| $\pi_1(X, x_0)$ | $X$在基点$x_0$处的基本群 | @sec:fgrp-group |
| $\beta_h$ | 沿路径$h$变换基点 | @sec:fgrp-group |
| $f_*$ | 由映射$f$诱导的同态 | @sec:fgrp-functor |
| $p$ | 映射$\mathbb{R} \to S^1$，$p(x) = (\cos 2\pi x, \sin 2\pi x)$ | @sec:fgrp-circle |
| $\tilde{f}$ | $f$到$\mathbb{R}$的提升 | @sec:fgrp-circle |
| $\deg(f)$ | 圆上环路或去原点的平面中环路的度数 | @sec:fgrp-circle |
| $\sigma(u, v)$ | 从$u$到$v$的有向角 | @sec:fgrp-circle |

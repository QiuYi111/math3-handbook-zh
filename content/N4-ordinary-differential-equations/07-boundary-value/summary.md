---
title: 本章小结
---

- 一个两点边值问题要求解一个二阶方程，在区间$[a, b]$（@def:bvp-problem）的两端各给一个条件，通常为狄利克雷、诺伊曼或罗宾型的分离条件（@def:bvp-separated）。它可能有一个解、没有解或有多个解，这取决于区间和给定的数据（@ex:bvp-three-cases）。
- 对于线性问题，以下两种情况恰有一种成立（@thm:bvp-alternative）。要么齐次问题只有零解，于是每个问题恰有一个解；要么齐次问题有非零解$z$，于是问题无解或有无穷多解。在第二种情形下，带狄利克雷条件的$y'' + q y = g$有解当且仅当$\int g z = 0$（@prop:bvp-solvability）。
- 在第一种情形中，$y(t) = \int G(t, s) g(s) \, ds$，其中格林函数@eq:bvp-green-formula由分别满足$a$处和$b$处条件的解$u$和$v$构造（@thm:bvp-green）。$G(\cdot, s)$在$s$两侧都满足齐次方程，且其斜率在$s$处跳跃$1$。当$-y''$取在$[0, 1]$上时，它是折线$t(1 - s)$与$s(1 - t)$（@ex:bvp-green-tent）。
- 自伴形式$(P y')' + Q y$中，拉格朗日恒等式@eq:bvp-lagrange使算子对称，格林函数也具有对称性（@prop:bvp-green-symmetric）。映射$g \mapsto y$是一个紧对称积分算子。
- 若一个函数满足$y'' + p y' \ge 0$，则它没有内部最大值，除非它是常数（@thm:bvp-maximum）。对$-y'' + q y = g$取$q \ge 0$并加上狄利克雷条件，由此可得下解与上解的比较、格林函数$G \ge 0$非负、解$y \ge 0$非负（对$g \ge 0$，见@prop:bvp-green-sign），以及估计式@eq:bvp-max-bound。
- $-y'' = \lambda y$在$[0, L]$上的特征值为$(n\pi/L)^2$，在狄利克雷条件下对应$\sin(n\pi t/L)$；在诺伊曼条件下，可能为空集$n = 0$，对应余弦函数；在周期条件下，特征值为$(2n\pi/L)^2$，每个特征值对应两个特征函数（@prop:bvp-dirichlet-eigen）。特征函数彼此正交，按它们展开就是傅里叶级数（@ex:bvp-sine-series）。
- 一个非线性问题$y'' = f(t, y)$是具有核$G_0$的不动点问题@eq:bvp-fixed-point。当$f$关于$L (b - a)^2 < 8$满足利普希茨条件时，该映射是压缩映射，解是唯一的（@thm:bvp-nonlinear）。在较长区间上，固定端点的单摆有多个解（@ex:bvp-pendulum），布拉图问题有两解、一解或无解（@eq:bvp-bratu-solution）。
- 射线法通过割线法（@alg:bvp-shooting）用$y(b; m) = \beta$求出$m$。对于线性方程，偏差在$m$中是仿射的，其导数来自变分方程（@prop:bvp-shooting）。当初值问题放大误差时，射线法会失效（@pit:bvp-shooting-unstable）。
- 差分法得到一个三对角方程组，可用托马斯算法在$O(n)$次运算内求解，且主元至少为$1$（@alg:bvp-tridiagonal）。离散最大值原理给出误差界$h^2 (b - a)^2 M_4 / 96$（@thm:bvp-finite-difference）；当$h$减半时，误差缩小为原来的$4$分之一（@fig:bvp-fd-error）。

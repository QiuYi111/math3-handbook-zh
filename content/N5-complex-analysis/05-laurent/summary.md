---
title: 本章小结
---

- 拉格朗日级数$\sum_{n \in \mathbb{Z}} c_n (z - a)^n$在环域$A(a; r, R)$上收敛，其和在此区域是全纯的（@def:laur-laurent-series）。
- 环域上的每个全纯函数都是某个洛朗级数的和，其中$c_n = \frac{1}{2\pi i} \oint f(\zeta) (\zeta - a)^{-n-1} d\zeta$（@thm:laur-laurent，@prop:laur-uniqueness）。系数满足$|c_n| \le M(\rho) \rho^{-n}$（@prop:laur-coefficients）。
- 洛朗级数可由已知级数得到（@ex:laur-three-annuli）。伯努利数是$z/(e^z - 1)$的系数，由此得到$\cot z$的级数（@prop:laur-bernoulli）。@alg:laur-coefficients由圆周上的值计算系数。
- 孤立奇点可分为可去奇点、极点或本质奇点，取决于主部为$0$、有限或无限（@def:laur-removable，@def:laur-pole，@def:laur-essential）。当$f$在该点附近有界时，它是可去奇点（@thm:laur-riemann-removable）。
- 在阶为$m$的极点处，$f = g/(z - a)^m$，其中$g(a) \ne 0$，且$|f| \to \infty$（@thm:laur-pole-order）。$f$的极点是$1/f$的同阶零点（@prop:laur-reciprocal）。
- 在本质奇点附近，函数值在$\mathbb{C}$中稠密（@thm:laur-casorati-weierstrass）；由皮卡定理，它至多遗漏一个值（@thm:laur-picard）。
- 在$\infty$处，正幂和负幂的作用互换（@def:laur-infinity）。在$\infty$处有极点的整函数是多项式（@thm:laur-entire-polynomial），球面上的亚纯函数是有理函数（@thm:laur-rational）。
- 有理函数是多项式加上其主部（@cor:laur-partial-fractions）。

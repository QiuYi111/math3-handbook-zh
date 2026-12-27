---
title: 本章小结
---

- 仿射平面中每组平行线各添加一个无穷远点后，就成为一个更大的平面，这些无穷远点构成无穷远线（@def:rpp-point-at-infinity）。对于$\mathbb{R}^2$，这就是$\mathbb{R}^3$中过$0$的直线之集。
- 射影空间$\mathbf{P}(V)$的点是$V$的$1$维子空间（@def:rpp-projective-space）。在$\mathbf{P}^2(F)$中，两点的连线与两直线的交点由叉积给出（@thm:rpp-join-meet），三点共线当且仅当某个行列式为$0$（@thm:rpp-collinear-det）。仿射坐标图覆盖整个平面（@def:rpp-affine-chart）。
- 射影平面满足 P1 到 P3（@def:rpp-projective-plane）。有限射影平面的阶为$n$，每条直线上有$n + 1$个点，共有$n^2 + n + 1$个点（@thm:rpp-counts、@def:rpp-order）。法诺平面是$\mathbf{P}^2(\mathbb{F}_2)$（@prop:rpp-fano）。
- 带有无穷远点的仿射平面是一个射影平面，去掉一条直线的射影平面是一个仿射平面（@thm:rpp-affine-completion）。
- 射影平面的对偶仍是射影平面，因此每个定理的对偶也是一个定理（@thm:rpp-duality）。
- 德沙格定理在$\mathbf{P}^2(F)$中成立（@thm:rpp-desargues），在空间中仅凭关联公理也成立（@prop:rpp-desargues-space），其逆定理同样成立（@cor:rpp-dual-desargues）。莫尔顿平面不满足德沙格定理（@thm:rpp-moulton）。
- 帕普斯定理在$\mathbf{P}^2(F)$中成立（@thm:rpp-pappus），且蕴涵德萨格定理（@thm:rpp-hessenberg）。在除环上，它成立的充要条件是除环可交换（@thm:rpp-pappus-commutative），因此在四元数上不成立。
- $\mathbb{RP}^2$是把圆盘边界上的对径点粘合得到的。一条直线不能把它分开（@prop:rpp-line-not-separating），而每条直线周围都有一个莫比乌斯带。
- @alg:rpp-join-meet和@alg:rpp-enumerate在$\mathbf{P}^2(\mathbb{F}_p)$中进行计算，测试对所有小射影平面的构形验证这两个定理。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbf{P}(V)$ | 向量空间 $V$ 的射影空间 | @sec:rpp-homogeneous |
| $\mathbf{P}^2(F)$ | 域$F$上的射影平面 | @sec:rpp-homogeneous |
| $[x : y : z]$ | 由$(x, y, z)$张成的$\mathbf{P}^2(F)$ | @sec:rpp-homogeneous |
| $\mathbb{RP}^2$ | 实射影平面 $\mathbf{P}^2(\mathbb{R})$ | @sec:rpp-homogeneous |
| $AB \cap A'B'$ | 直线$AB$与直线$A'B'$的公共点 | @sec:rpp-desargues-pappus |

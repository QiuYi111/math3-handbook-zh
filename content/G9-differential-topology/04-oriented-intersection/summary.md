---
title: 本章小结
---

- 先看法空间：$T_xX = H \oplus T_xW$对$W = f^{-1}(Z)$，其中$H$带有$Z$（@def:oint-preimage-orientation）的法空间定向。然后$\partial(f^{-1}(Z)) = (-1)^k (\partial f)^{-1}(Z)$，其中$k = \operatorname{codim} Z$（@lem:oint-boundary-sign）。
- 交点的符号和$I(f, Z)$是紧致无边$X$和闭子集$Z$的同伦不变量（@def:oint-intersection-number，@thm:oint-homotopy）。如果$f$可延拓到紧致有向的$V$且$\partial V = X$，则它为$0$（@thm:oint-boundary）。
- $I(g, f) = (-1)^{pq} I(f, g)$。所以奇数维$p$的闭有向子流形在$2p$维中满足$S \cdot S = 0$（@prop:oint-symmetry）。在环面上，类$(a, b)$和$(c, d)$的数是$ad - bc$（@ex:oint-torus）。
- 度数是$f$与一个点的交数。由积分它是 G4 的度数，由同调它是 G5 的度数（@lem:oint-degree-homology）。
- 设$M$是$n$维的闭连通有向流形。两个映射$M \to S^n$同伦，当且仅当它们的度数相等。映射$\partial W \to S^n$可延拓到紧致连通有向的$W$，当且仅当它的度数为$0$（@thm:oint-hopf-degree）。
- 孤立零点的指标是场在小球面上的方向映射的度数。它不需要定向，在非退化零点处等于$\det dV_p$的符号（@def:oint-index，@lem:oint-index-diffeo）。指标之和只取决于场在$\partial M$上的取值（@thm:oint-index-sum）。
- 对偶形式$\eta_S$是围绕$S$的管中的闭形式，沿每条纤维的积分为$1$。它满足$\int_S \omega = \int_M \eta_S \wedge \omega$，且$S \cdot T = \int_M \eta_S \wedge \eta_T$（@prop:oint-dual-form，@thm:oint-intersection-form）。
- 欧拉数$e(E)$是零截面的自交数，也是带符号的截面零点数（@def:oint-euler-number）。对于粘合函数$R_m$，它为$m$（@ex:oint-clutching）。
- 对于非退化不动点，$\sum \operatorname{sign} \det(1 - df_x) = L(f)$（@thm:oint-lefschetz-count）。
- 在闭流形上，只有有限个零点的场的指标之和为 $\chi(M)$（@thm:oint-poincare-hopf）。正维数连通闭流形上存在没有零点的场，当且仅当 $\chi(M) = 0$（@thm:oint-hopf-field）。
- 链接数是从$K$指向$L$的方向的度。对于曲线，它计算$L$穿过由$K$所围曲面的次数。它也是高斯积分，并且等于$K$与$L$的有向交叉数之和的一半（@def:oint-linking-number、@prop:oint-linking-bound、@prop:oint-crossings）。
- 两个顶点为整数坐标的多边形，其链接数可以按行列式的符号精确算出（@alg:oint-linking）。伯恩斯坦系数给出了多项式场的精确绕数（@alg:oint-planar-index）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $-M$ | 定向相反的流形$M$ | @sec:oint-orientation |
| $I(f, Z)$ | 映射$f$与子流形$Z$的有向相交数 | @sec:oint-number |
| $S \cdot Z$ | 同上，取紧子流形$S$的包含映射 | @sec:oint-number |
| $\deg(f)$ | 映射的度，即某点的原像个数，带符号计数 | @sec:oint-number |
| $\operatorname{ind}_p(V)$ | 向量场$V$的孤立零点$p$的指标 | @sec:oint-index |
| $\eta_S$ | 子流形$S$的一个对偶形式 | @sec:oint-duality |
| $e(E)$ | 定向向量丛$E$的欧拉数 | @sec:oint-duality |
| $\operatorname{lk}(K, L)$ | $K$与$L$的链接数 | @sec:oint-linking |

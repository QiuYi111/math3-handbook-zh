---
title: 本章小结
---

- 若映射在$a$处的导数保持角度及其方向（@def:conf-conformal），则称该映射在该点是共形的。具有可逆导数的映射恰好在复可微时是共形的，此时满足$f'(a) \ne 0$（@thm:conf-holomorphic-conformal）。
- 如果存在双射全纯映射将两个区域相连，且其反函数也全纯，则称这两个区域共形等价（@def:conf-equivalent，@prop:conf-inverse）。平面不与单位圆盘共形等价。
- 莫比乌斯变换$\frac{az + b}{cz + d}$是$\hat{\mathbb{C}}$上的双射，其矩阵在相差一个因子下唯一确定，复合对应矩阵乘积（@def:conf-mobius，@thm:conf-mobius-group）。它将$\hat{\mathbb{C}}$中的圆映射为$\hat{\mathbb{C}}$中的圆（@thm:conf-circles）。
- 一个莫比乌斯变换可将三个给定点映为三个给定点（@prop:conf-three-points，@alg:conf-three-points）。交比是不变量，且四个点共圆时交比为实数（@def:conf-cross-ratio，@thm:conf-cross-ratio）。莫比乌斯变换保持对称点（@def:conf-symmetric-points，@thm:conf-symmetry）。
- Cayley 变换 $\frac{z - i}{z + i}$ 将 $\mathbb{H}$ 映射到 $\mathbb{D}$（@def:conf-cayley）。$\mathbb{D}$ 的自同构是 $e^{i\theta} \frac{z - a}{1 - \bar a z}$（@thm:conf-disc-automorphisms），$\mathbb{H}$ 的自同构是行列式为 $1$（@prop:conf-half-plane-automorphisms）的实矩阵。
- 施瓦茨引理：全纯函数$f \colon \mathbb{D} \to \mathbb{D}$若满足$f(0) = 0$，则$|f(z)| \le |z|$和$|f'(0)| \le 1$，等号仅对旋转成立（@thm:conf-schwarz-lemma）。施瓦茨-皮克引理去掉了条件$f(0) = 0$（@thm:conf-schwarz-pick），且全纯映射不增大单位圆盘上的双曲距离（@def:conf-hyperbolic-distance，@cor:conf-hyperbolic-contraction）。
- 除恒等变换外，一个莫比乌斯变换有一个或两个不动点，其迹决定其类型：抛物型、椭圆型、双曲型或斜驶型（@thm:conf-types）。
- 幂函数将扇形映为扇形，指数函数将条带映为半平面，正弦函数将半条带映为$\mathbb{H}$。儒科夫斯基映射$z + \frac1z$将圆盘外部映为平面去掉$[-2, 2]$（@prop:conf-joukowski）。
- 将$\mathbb{H}$共形映射到多边形时，其导数为$A \prod (z - x_k)^{-\alpha_k}$（@thm:conf-schwarz-christoffel）。对于矩形，各边由椭圆积分表示，程序可计算这些积分（@alg:conf-schwarz-christoffel）。
- 调和函数在全纯映射下保持调和性（@prop:conf-harmonic-composition），因此共形映射可将一个区域中的狄利克雷问题转移到另一个区域（@cor:conf-dirichlet-transfer）。

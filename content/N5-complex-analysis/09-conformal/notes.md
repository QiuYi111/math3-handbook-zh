---
title: 补充阅读
---

## 历史

奥古斯特·费迪南德·莫比乌斯在1855年的《圆系理论》中研究了把圆映为圆的平面映射[@mobius1855]。他发现这些映射在复合下封闭，并保持四个点的交比。伯恩哈德·黎曼在1851年的论文中把共形映射纳入复分析[@riemann1851]。他断言，每个边界点多于一个的单连通区域都与圆盘共形等价，这就是第10章的定理。他的证明用了狄利克雷原理，后来需要修补。

埃尔温·布鲁诺·克里斯托费尔[@christoffel1867]与赫尔曼·阿曼杜斯·施瓦茨[@schwarz1869]几乎同时发现了把半平面映为多边形的映射。施瓦茨在共形映射的研究中，作为一步，为单射映射证明了@thm:conf-schwarz-lemma。康斯坦丁·卡拉泰奥多里将其表述为一般形式，并给它起了这个名字[@caratheodory1912]。乔治·皮克以@thm:conf-schwarz-pick的不变形式表述了它[@pick1916]。

## 后续内容

第10章证明：除$\mathbb{C}$外，每个单连通区域都与圆盘共形等价。施瓦茨引理说明，在$f(a) = 0$和$f'(a) > 0$已知时映射唯一，而映射存在的证明用到@thm:conf-schwarz-lemma的极值性质。第8章证明反射原理（@thm:conf-schwarz-christoffel的草图用到它），并解出圆盘上的狄利克雷问题，@cor:conf-dirichlet-transfer把它移到其他区域。第13章对@eq:conf-rectangle的积分求逆，得到雅可比椭圆函数。G2 讨论双曲平面，@def:conf-hyperbolic-distance的圆盘是它的一个模型。

## 其他书籍

[@ahlfors1979，第3章] 讨论共形性、莫比乌斯映射、交比、对称性以及本章的初等映射，[@ahlfors1979，第6章] 证明 Schwarz-Christoffel 公式。[@steinshakarchi2003，第8章] 证明 Schwarz 引理，求出圆盘和半平面的自同构，并计算矩形的映射。[@needham2023] 讲解莫比乌斯映射的几何，包括其类型以及与@exr:conf-lorentz中洛伦兹变换的联系。Tobin Driscoll 和 Lloyd Trefethen 的书[@driscolltrefethen2002] 讨论@sec:conf-schwarz-christoffel参数问题的数值解法。在 Mathlib 中，@def:conf-conformal是 `ConformalAt`，@thm:conf-holomorphic-conformal是 `DifferentiableAt.conformalAt`。圆盘是 `Complex.UnitDisc`，上半平面是 `UpperHalfPlane`。Schwarz 引理是 `Complex.norm_le_norm_of_mapsTo_ball` 和 `Complex.norm_deriv_le_one_of_mapsTo_ball`[@mathlib2026]。交比、@thm:conf-disc-automorphisms、@thm:conf-schwarz-pick、@thm:conf-types和@thm:conf-schwarz-christoffel在 Mathlib 中没有这些形式。

---
title: 补充阅读
---

## 历史

1911年，布劳威尔证明，每个从闭球到自身的连续映射都有不动点@brouwer1911，并使用了他在同一篇论文中定义的度数。在该文中，他还用单纯映射逼近连续映射。1915年，亚历山大@alexander1915用单纯逼近证明了复形的贝蒂数只依赖于它的空间。第12.3节的定理就是如今教科书中他们方法的表述形式。

1926年，兰零对闭的可定向流形证明了他的定理@lefschetz1926。他把不动点数看作$f$的图像与$M \times M$的对角线的交点，并通过同调上的迹计算该交数。1929年，霍普夫证明了@thm:lef-hopf-trace的迹公式@hopf1929，并借此按第12.4节的途径把定理推广到所有有限多面体。两年前，他已经证明闭流形上向量场的指数之和等于欧拉示性数@hopf1927。

Artin 与 Mazur 于1965年引入了映射周期点的 zeta 函数[@artin1965]。Smale 于1967年提出问题：对于 Axiom A 微分同胚，该 zeta 函数是否为有理函数[@smale1967]，Manning 于1971年证明了它是有理函数[@manning1971]。对于环面上的线性映射，第12.7节中的 Lefschetz 数已经给出一个有理函数。

## 它去了哪里

不动点指数是该定理的局部形式。对于孤立不动点，它是局部度数，其在所有不动点上的和为$f$。$L(f)$。霍普夫关于向量场的定理是映射接近恒等映射的情形，正如@thm:lef-euler之后引用的逆定理所暗示的那样。在闭流形上，莱夫谢茨数是图形与对角线的交数，这是莱夫谢茨本人证明的观点。庞加莱对偶性（@thm:pdual-closed）和交积（@def:pdual-intersection-form）使这一观点精确化。第12.5节中的尼尔森数是关于同伦类中最少不动点数理论的起点。

在 Mathlib [@mathlib2026] 中，不动点是`Function.IsFixedPt`，不动点集合是`Function.fixedPoints`，周期点是`Function.IsPeriodicPt`，其最小周期为`Function.minimalPeriod`。$2 \times 2$矩阵的行列式公式$\det A = a d - b c$是`Matrix.det_fin_two`，@exr:lef-lean-cat将其用于猫映射。单纯逼近、Lefschetz 数以及 Brouwer 和 Lefschetz 的不动点定理尚未收录于 Mathlib。

## 其他书籍

Hatcher [@hatcher2002, 第2.C节] 采用单纯逼近和迹公式证明该定理，与本章相同；他的附录说明紧致流形是有限单纯复形的 retract。Brown [@brown1971] 讨论了第12.5节的不动点指数与 Nielsen 数。

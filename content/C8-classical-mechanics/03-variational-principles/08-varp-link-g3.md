---
title: G3 的测地线
---

G3 讨论测地线时不借助力学，而是把它们看作曲面上沿曲面方向没有加速度的曲线。本节说明，这些曲线就是@sec:varp-geodesics的自由运动。

## 曲面上的测地线 {#sec:varp-link-g3-geodesics link=G3}

对于G3，曲面上的测地线$S \subseteq \mathbb{R}^3$是一条其速度为平行场（@def:geo-geodesic）的曲线。这意味着它的加速度垂直于$S$。在$S$上的自由运动也具有这一性质：只有表面的力作用于它。在局部坐标系中，两者满足相同的方程@eq:varp-geodesic-equation和@prop:geo-equations。@prop:varp-free-motion的第一部分是@prop:geo-constant-speed，而@ex:varp-great-circles是@prop:geo-sphere。

曲线在@def:geo-energy中的能量，就是我们取$U = 0$时的作用量。长度的第一变分（@thm:geo-first-variation）是@thm:varp-first-variation中取$L = \lvert v \rvert_g$的情形，用协变导数来写。G3 不只是证明了这些曲线是驻定的。最短曲线是测地线（@prop:geo-shortest-is-geodesic）；测地线的短段是连接其两端点的最短曲线（@thm:geo-locally-shortest）。这相当于@prop:varp-short-minimum的第一部分：在那里，振子在短时间内作用量最小。

@def:geo-exponential-map 的指数映射将 $\mathbf{p}$ 处的速度 $\mathbf{w}$ 映射到自由运动在时间 $1$ 时的位置。在单位球面上，所有从 $\mathbf{p}$ 出发的测地线在经过长度 $\pi$ 后再次相交于 $-\mathbf{p}$；正如从 $0$ 出发的所有振子运动，在经过时间 $\pi$ 后再次汇聚于 $0$。G8 把这类点称为共轭点。G8 证明，在任意维数的黎曼流形上，测地线经过其第一个共轭点之后就不再是最短曲线。

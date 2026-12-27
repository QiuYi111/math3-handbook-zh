---
title: 链接：环面作为亏格为一的曲面
---

G3 按亏格对紧致曲面进行分类。本节将三次曲线的复点列入该分类表；后续章节不再使用它。

## 环面作为亏格为一的曲面 {#sec:ctor-genus-surface link=G3}

G3 第 10 章定义了紧连通曲面的柄，并说明：若一个曲面是球面加上$g$个柄（@def:ggb-genus），它的亏格为$g$。它的欧拉示性数是$2 - 2g$（@prop:ggb-genus-chi）。在$\mathbb{R}^3$中，两个这样的曲面微分同胚，当且仅当它们的亏格相同（@thm:ggb-classification）。N2 的旋转环面（@eq:surf-torus，@fig:surf-torus）的亏格为 1。

写出$z = s\omega_1 + t\omega_2$，其中$s, t$为实数。把$z + \Lambda$映到@eq:surf-torus中满足$u = 2\pi s$和$v = 2\pi t$的点的映射有明确定义，是光滑的，并且有光滑的逆映射。所以$\mathbb{C}/\Lambda$是旋转环面（@fig:ctor-torus）。由@thm:ell-uniformization和@prop:ell-torus-curve可知，$\mathbb{C}$上每条椭圆曲线的复点构成一个同胚于环面的曲面，因此亏格为 1。从紧环面到$E(\mathbb{C})$的连续双射$\Phi$是同胚。亏格对$\mathbb{C}$上任何非奇异射影曲线都有定义。有一个我们不证明的古典公式：$d$次非奇异平面曲线的亏格为$(d - 1)(d - 2)/2$。因此直线或二次曲线给出球面，三次曲线给出环面。

::: definition def:ctor-genus-one (亏格为一的曲线)
设$K$是$\mathbb{C}$的子域。定义在$K$上的**亏格为一的曲线**是由$K$定义的$C$式非奇异平面三次曲线。
:::

在$\mathbb{C}$上，这样的曲线有一个拐点，因为它的 Hessian 曲线与它相交（@exr:cubc-nine-flexes）。由@thm:glaw-cubic-to-weierstrass，它在$\mathbb{C}$上有 Weierstrass 方程，所以$C(\mathbb{C})$是环面，这个名字名实相符。算术问题问的是$K$。如果$C$有$C(K)$点，那么$C$是$K$上的椭圆曲线。当这个点是拐点时，这就是@thm:glaw-cubic-to-weierstrass。对任意一点，结论为如下定理；我们只陈述，不加证明 [@silverman2009，命题 III.3.1]。

如果没有点，曲线在$K$上不一定是椭圆曲线。Selmer 三次曲线$3x^3 + 4y^3 + 5z^3 = 0$是$\mathbb{Q}$上的亏格为一的曲线，且没有有理点（@prop:tdsc-selmer-cubic）。在$\mathbb{C}$上它仍是环面，在$\mathbb{R}$上和每个$\mathbb{Q}_p$上都有点。

::: check chk:ctor-link-g3
1. $\mathbb{C}/\Lambda$的欧拉示性数是多少？
2. 费马三次曲线$x^3 + y^3 = z^3$是否是定义在$\mathbb{Q}$上的椭圆曲线？给出一个有理点。
:::

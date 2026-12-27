---
title: 有限积
---

N3用序列证明了两个紧度量空间的乘积是紧的（@prop:cpt-product-two）。在拓扑空间中，我们使用覆盖，所用的工具是管状引理。在乘积空间$X \times Y$中，包含切片$\{ x \} \times Y$的管状邻域是集合$W \times Y$，其中$W$是$X$中的开集，且$x \in W$。

::: theorem thm:tcpt-tube (管子引理)
设$X$为一个拓扑空间，设$Y$为紧致的，且设$x \in X$。则每个包含切片$\{ x \} \times Y$的$X \times Y$的开集$N$，都包含一个关于它的管状邻域$W \times Y$。
:::

::: lean thm:tcpt-tube
:::

证明的思路在于@fig:tcpt-tube：用$N$内的有限多个基本开集覆盖该切片，并取它们的第一个因子的交集作为$W$。@exr:tcpt-tube-proof要求详细说明。

::: figure fig:tcpt-tube {fig=g1-tcpt-tube width=0.85}
左图：$X \times Y$的一个包含切片$\{ x \} \times Y$的开集$N$，以及$N$内有限多个覆盖该切片的盒子$U_i \times V_i$。集合$U_i$的交$W$构成管状邻域$W \times Y$。右图：$\mathbb{R} \times \mathbb{R}$的开集$\{ (x, y) : |x y| < 1 \}$包含切片$\{ 0 \} \times \mathbb{R}$，但不包含它的任何管状邻域。
:::

图的右半部分显示，引理需要$Y$紧致。每条管子$(-\varepsilon, \varepsilon) \times \mathbb{R}$包含点$(\varepsilon/2, 2/\varepsilon)$，其中$|x y| = 1$。

::: theorem thm:tcpt-finite-product (有限积)
有限多个紧空间的积是紧的。
:::

::: proof
只需研究两个空间$X$和$Y$，通过归纳法。设$\mathcal{U}$是$X \times Y$的一个开覆盖。对每个$x \in X$，切片$\{ x \} \times Y$同胚于$Y$，因此是紧致的，且被$\mathcal{U}$中的有限多个集合覆盖。令$N_x$为其并集。由@thm:tcpt-tube，$N_x$包含一个管状区域$W_x \times Y$。开集$W_x$覆盖$X$，因此其中有限多个，即$W_{x_1}, \dots, W_{x_m}$，覆盖$X$。于是管状区域$W_{x_j} \times Y$覆盖$X \times Y$。每个管状区域被$\mathcal{U}$中的有限多个集合覆盖，因此$\mathcal{U}$中的有限多个集合覆盖$X \times Y$。
:::

::: lean thm:tcpt-finite-product
:::

利用这个定理，我们又得到了Heine-Borel定理。一个盒子$[a_1, b_1] \times \dots \times [a_n, b_n]$是紧集，因为它是由若干紧区间乘积构成的。$\mathbb{R}^n$中的任意闭有界子集都包含在这样的盒子中，因此由@thm:tcpt-closed-subset可知它是紧集。反之，$\mathbb{R}^n$中的任意紧集是闭集，由@thm:tcpt-compact-closed可知；它也是有界的，因为以$0$为中心、半径为$k$的开球族覆盖了它。

这个定理也有逆定理。如果$X \times Y$是紧致且非空的，那么$X$和$Y$都是紧致的，因为它们是投影的像（@thm:tcpt-image）。第九章证明了任意多个紧致空间的乘积都是紧致的。管形引理做不到这一点，因为它每次只增加一个因子。

::: check chk:tcpt-products
1. 证明环面 $S^1 \times S^1$ 和圆柱面 $S^1 \times [0, 1]$ 是紧致的。
2. $[0, 1] \times \mathbb{R}$是否紧致？平面上的集合$\{ (x, y) : x^2 + y^4 \le 1 \}$是否紧致？
3. 设$X$为紧集。证明投影$X \times Y \to Y$是闭映射。（可在闭集的补集上使用管形引理。）
:::

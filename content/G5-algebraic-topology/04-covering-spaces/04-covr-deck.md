---
title: 覆盖变换与群作用
---

本节研究覆叠空间的对称性，例如$\mathbb{R}$在$S^1$上的平移。然后说明：一个良好作用在单连通空间上的群，正是该空间轨道空间的基本群。

## 覆盖变换群

本节中，$p \colon \tilde{X} \to X$是覆叠映射，$X$路径连通且局部路径连通，$\tilde{X}$路径连通。我们固定$x_0 \in X$和$\tilde{x}_0 \in p^{-1}(x_0)$，并记$H = p_* \pi_1(\tilde{X}, \tilde{x}_0)$。

::: definition def:covr-deck (覆盖变换)
$p$的**覆盖变换**是满足$p \circ \varphi = p$的同胚$\varphi \colon \tilde{X} \to \tilde{X}$。覆盖变换在复合下构成一个群，称为覆盖变换群$\operatorname{Deck}(\tilde{X})$。
:::

一个deck变换是$p$通过$p$的提升。因此，根据@prop:covr-unique-lift，deck变换由一个点的像所确定，且仅有单位元具有不动点。如果$\tilde{f}$提升了$f$，那么$\varphi \circ \tilde{f}$也提升它，因此在作用@eq:covr-fiber-action方面，
$$ \varphi(\tilde{x} \cdot [f]) = \varphi(\tilde{x}) \cdot [f] \quad \text{for } \tilde{x} \in p^{-1}(x_0), \ [f] \in \pi_1(X, x_0) . $$ {#eq:covr-deck-commutes}

::: example ex:covr-deck-examples (覆盖变换群)
对于圆上的直线，平移$x \mapsto x + n$是覆盖变换。每个覆盖变换都把$0$映成某个整数$n$，所以它就是平移$n$，并且$\operatorname{Deck}(\mathbb{R}) \cong \mathbb{Z}$。对于$z \mapsto z^n$，覆盖变换群是由满足$\zeta^n = 1$的旋转$z \mapsto \zeta z$组成的群，这是一个$n$阶循环群。对于环面上的平面，覆盖变换群是整数平移群$\mathbb{Z}^2$；对于$S^n \to \mathbb{R}P^n$，它是$\{ \mathrm{id}, -\mathrm{id} \}$。对于8字形上的树，每个$g \in F_2$都给出一个覆盖变换。它把从$w$到$w a$的边映到从$g w$到$g w a$的边，对$b$也是如此，覆盖变换群是$F_2$。
:::

在这些例子中，覆盖变换群在每个纤维上的作用都是传递的。但这并不总是成立。

::: definition def:covr-normal (正规覆盖空间)
覆叠空间$\tilde{X}$是$X$的**正规覆叠空间**，如果$\operatorname{Deck}(\tilde{X})$在$p$的每个纤维上的作用都是传递的。
:::

有些书称之为正则覆叠。由于覆盖变换把路径的提升映为路径的提升，所以只需覆盖变换群在一个纤维上的作用是传递的。回忆A3中关于子群$H$的正规化子$N(H) = \{ g : g H g^{-1} = H \}$（@def:act-centralizer）的内容：它是$\pi_1(X, x_0)$中包含$H$为正规子群的最大子群。

::: theorem thm:covr-deck-group (覆盖变换群) {lean="none: Mathlib has the deck group, but not its description by the normalizer"}
设$p \colon (\tilde{X}, \tilde{x}_0) \to (X, x_0)$如上所述，满足$H = p_* \pi_1(\tilde{X}, \tilde{x}_0)$，令$N(H)$为$H$在$\pi_1(X, x_0)$中的正规化子。

1. 覆叠空间是正规的，当且仅当$H$是$\pi_1(X, x_0)$的正规子群。
2. 对于$[g] \in N(H)$，设$\varphi_g$为满足$\varphi_g(\tilde{x}_0) = \tilde{x}_0 \cdot [g]$的覆盖变换。映射$[g] \mapsto \varphi_g$是满射同态$N(H) \to \operatorname{Deck}(\tilde{X})$，其核为$H$。所以
$$ \operatorname{Deck}(\tilde{X}) \cong N(H) / H . $$ {#eq:covr-deck-group}

如果$\tilde{X}$是正规的，那么$\operatorname{Deck}(\tilde{X}) \cong \pi_1(X, x_0) / H$。如果$\tilde{X}$是单连通的，那么$\operatorname{Deck}(\tilde{X}) \cong \pi_1(X, x_0)$。
:::

::: proof
由@prop:covr-sheets的证明，$x_0$上方纤维中的每个点都可写成$\tilde{x}_1 = \tilde{x}_0 \cdot [g]$，其中$g$是某个回路。满足$\tilde{x}_0 \mapsto \tilde{x}_1$的覆盖变换，是把基点$\tilde{x}_0$移到$\tilde{x}_1$的覆叠空间到自身的同构。由@prop:covr-isomorphic，它存在当且仅当$p_* \pi_1(\tilde{X}, \tilde{x}_1) = H$。由@lem:covr-conjugate，这意味着$[g]^{-1} H [g] = H$，即$[g] \in N(H)$。所以$\varphi_g$恰好对$[g] \in N(H)$存在，并且它是唯一的。

1. 覆叠空间是正规的，当且仅当$\varphi_g$对所有$[g]$存在，即当且仅当$N(H) = \pi_1(X, x_0)$。这意味着$H$是正规的。

2. 对于$[g], [h] \in N(H)$，由@eq:covr-deck-commutes可知，
$$ \varphi_g \varphi_h (\tilde{x}_0) = \varphi_g(\tilde{x}_0 \cdot [h]) = \varphi_g(\tilde{x}_0) \cdot [h] = \tilde{x}_0 \cdot [g] [h] . $$
所以$\varphi_g \varphi_h$和$\varphi_{gh}$在$\tilde{x}_0$处相等，从而二者相等。该映射是满射：任一覆盖变换$\varphi$把$\tilde{x}_0$映到某个$\tilde{x}_0 \cdot [g]$，于是$[g] \in N(H)$，且$\varphi = \varphi_g$。它的核是所有满足$\tilde{x}_0 \cdot [g] = \tilde{x}_0$的$[g]$组成的集合，由@prop:covr-injective可知它是$H$。同构@eq:covr-deck-group由第一同构定理（@thm:hom-first-isomorphism）得出。如果$H$是正规的，那么$N(H)$是整个群；如果$\tilde{X}$是单连通的，那么$H$是平凡的。
:::

基本群从右侧作用于纤维，而覆盖变换群从左侧作用于纤维。定理中的同构把一种作用变成另一种：$\varphi_g(\tilde{x}_0) = \tilde{x}_0 \cdot [g]$。

## 覆叠空间作用

现在我们从群$G$出发，它通过同胚作用于空间$Y$（@def:act-action），而$q \colon Y \to Y / G$是@def:spq-orbit-space的商映射。

::: definition def:covr-action (覆叠空间作用)
设群$G$通过同胚作用于空间$Y$。如果每个点$y \in Y$都有一个开邻域$V$，使得集合$g V$（$g \in G$）两两不相交，那么这个作用称为**覆叠空间作用**。
:::

由于$g V \cap h V = g (V \cap g^{-1} h V)$，只需对每个$g \ne 1$，$V \cap g V$都是空集。覆叠空间作用是自由的：$g y = y$迫使$g = 1$。有些书称之为“真不连续作用”，但这个名称还有其他含义。

::: lemma lem:covr-finite-free (有限群的自由作用) {lean="none: this library has not stated it yet"}
有限群$G$在Hausdorff空间$Y$上的自由作用是覆盖空间作用。
:::

::: proof
设$y \in Y$，且设$G = \{ g_1, \dots, g_k \}$。点$g_1 y, \dots, g_k y$互不相同，因为该作用是自由的。由于$Y$是豪斯多夫空间，存在成对不相交的开集$W_i$，满足$g_i y \in W_i$：分别分离每一对点，并取$W_i$为围绕$g_i y$的$k - 1$个开集的交集。设$V = g_1^{-1} W_1 \cap \dots \cap g_k^{-1} W_k$。它是$y$的一个开邻域，且$g_i V \subseteq W_i$，因此集合$g_i V$两两不相交。
:::

::: theorem thm:covr-orbit (覆盖空间作用的轨道空间) {lean="none: this library has the covering map of part 1 and part 3, but not the normality and the deck group of part 1, and not part 2"}
设群$G$以覆叠空间作用作用于空间$Y$，并设$q \colon Y \to Y / G$为商映射。

1. 映射$q$是一个覆叠映射。如果$Y$是路径连通的，那么它是正规覆叠映射，其覆盖变换群是$G$。
2. 如果$Y$是路径连通且局部路径连通的，则$G \cong \pi_1(Y / G) / q_* \pi_1(Y)$。
3. 若$Y$是单连通且局部路径连通的，则$\pi_1(Y / G) \cong G$。
:::

::: proof
1. 映射$q$连续且是开映射（@prop:spq-orbit-open）。设$y \in Y$，$V$如@def:covr-action中所设，并设$U = q(V)$为开集。它的原像$q^{-1}(U)$是诸集合$g V$的并，这些集合都是开的，且两两不交。映射$q$在$g V$上连续且是开映射，并把$g V$映满$U$。它在$g V$上是单射：若$q(g v) = q(g v')$且$v, v' \in V$，则对某个$h \in G$有$g v' = h g v$，于是$g v'$落在$g V \cap h g V$中，从而有$h g = g$和$v = v'$。所以$q$把每个$g V$同胚地映满$U$，且$U$被均匀覆盖。

每个$g \in G$都是$Y$到自身的同胚，满足$q \circ g = q$，所以是覆盖变换。$q$的纤维就是轨道，所以$G$在每个纤维上作用传递，并且$q$是正规的。设$Y$是路径连通的，设$\varphi$是一个覆盖变换。固定$y_0 \in Y$。则$\varphi(y_0)$在$y_0$的轨道中，所以对某个$g$有$\varphi(y_0) = g y_0$。覆盖变换$\varphi$和$g$在$y_0$处一致，所以$\varphi = g$。该作用是自由的，所以$G$中不同的元素给出不同的覆盖变换，且$G = \operatorname{Deck}(Y)$。

2. 轨道空间是路径连通的，因为它是$Y$的像。它是局部路径连通的，因为$q$是局部同胚，并且是开映射。由第1部分和@thm:covr-deck-group，得$G = \operatorname{Deck}(Y) \cong \pi_1(Y / G) / q_* \pi_1(Y)$。

3. 如果$Y$是单连通的，则$q_* \pi_1(Y)$是平凡的。
:::

第3部分的同构把$q(y_0)$处回路$f$的同伦类映为满足$g y_0 = \tilde{f}(1)$的元素$g$，其中$\tilde{f}$是$f$从$y_0$出发的提升。

::: corollary cor:covr-rpn (射影空间的群) {lean="none: the proof needs that the spheres are simply connected, which this library has not stated yet"}
对于$n \ge 2$，$\pi_1(\mathbb{R}P^n) \cong \mathbb{Z}/2$。生成元是$S^n$中一条路径从一点到其反点的像的类。
:::

::: proof
群$\{ 1, -1 \}$自由作用于豪斯多夫空间$S^n$，所以由@lem:covr-finite-free，它是覆叠空间作用。球面$S^n$在$n \ge 2$时（@prop:fgrp-sphere）是单连通的，并且是局部路径连通的。由@thm:covr-orbit，$\pi_1(\mathbb{R}P^n) \cong \{ 1, -1 \} \cong \mathbb{Z}/2$。从$x$到$-x$的路径的像是回路，它从$x$出发的提升止于$-x$，所以该回路的类映到$-1$。
:::

这证明了G2的断言：$\pi_1(\mathbb{R}P^2)$的阶为$2$，且与@prop:svk-surfaces一致。对于$n = 1$则不成立，因为$S^1$不单连通。

## Klein瓶与透镜空间

::: example ex:covr-klein (克莱因瓶作为轨道空间)
设$a$和$b$为平面的映射
$$ a(x, y) = (x + 1, y) , \qquad b(x, y) = (-x, y + 1) , $$ {#eq:covr-klein-maps}
并设$G$为它们生成的那群同胚。简单计算可得$b a b^{-1} = a^{-1}$，以及
$$ a^m b^n (x, y) = ((-1)^n x + m, y + n) \quad \text{for } m, n \in \mathbb{Z} . $$
这个关系让我们能把词语中的每个$b^{\pm 1}$移到每个$a^{\pm 1}$的右边，所以$G$中的每个元素都是某个$a^m b^n$，并且这些映射互不相同。$G$中的每个$g \ne 1$都把每个点移动至少$1$的距离：如果$n \ne 0$，它把$y$改变$n$；如果$n = 0$，它把$x$改变$m \ne 0$。因此，对于半径为$\frac12$的开圆盘$V$，圆盘$g V$与$V$不相交，该作用是覆叠空间作用。

单位正方形$[0, 1]^2$与每条轨道都相交，只在它的两条边上会与同一条轨道相交不止一次。映射$a$把$(0, y)$与$(1, y)$粘合在一起，$a b$把$(x, 0)$与$(1 - x, 1)$粘合在一起。这些正是克莱因瓶$K$的粘合方式，所以$\mathbb{R}^2 / G \cong K$，而由@thm:covr-orbit得到$\pi_1(K) \cong G$。关系$b a b^{-1} = a^{-1}$是@prop:svk-surfaces的关系$a b a b^{-1} = 1$。
:::

设 $m \ge 2$，设 $r$为与 $m$互素的整数。令 $\zeta = e^{2 \pi i / m}$，并将 $S^3$视为由满足 $|z_1|^2 + |z_2|^2 = 1$的有序对 $(z_1, z_2) \in \mathbb{C}^2$组成的集合。循环群 $\mathbb{Z}/m$作用于 $S^3$上。
$$ k \cdot (z_1, z_2) = (\zeta^k z_1, \zeta^{k r} z_2) . $$ {#eq:covr-lens-action}
轨道空间$L(m, r) = S^3 / (\mathbb{Z}/m)$就是**透镜空间**。当$m = 2$且$r = 1$时，作用是$x \mapsto -x$，并且$L(2, 1) = \mathbb{R}P^3$。

::: proposition prop:covr-lens (透镜空间的群) {lean="none: the proof needs that the spheres are simply connected, which this library has not stated yet"}
作用@eq:covr-lens-action是覆叠空间作用，并且$\pi_1(L(m, r)) \cong \mathbb{Z}/m$。
:::

::: proof
设 $k \cdot (z_1, z_2) = (z_1, z_2)$。$z_1$ 和 $z_2$ 中有一个不是 $0$。若 $z_1 \ne 0$，则 $\zeta^k = 1$，所以 $m$ 整除 $k$。若 $z_2 \ne 0$，则 $\zeta^{k r} = 1$，所以 $m$ 整除 $k r$。又因为 $r$ 与 $m$ 互素，所以 $m$ 整除 $k$。因此该作用是自由的。群是有限的，且 $S^3$ 是豪斯多夫空间，所以该作用是覆叠空间作用（@lem:covr-finite-free）。球面 $S^3$ 是单连通的，也是局部路径连通的，而 @thm:covr-orbit 给出 $\pi_1(L(m, r)) \cong \mathbb{Z}/m$。
:::

对固定的 $m$，透镜空间 $L(m, r)$ 具有相同的基本群，但它们不一定同胚。例如 $L(7, 1)$ 和 $L(7, 2)$ 同伦等价，但不同胚[@reidemeister1935]。

::: check chk:covr-deck
1. 求环面上方平面中对应于 $\pi_1(T^2) \cong \mathbb{Z}^2$ 中类 $g = (2, -1)$ 的覆叠变换 $\varphi_g$。
2. 让 $G = \mathbb{Z}$ 通过 $n \cdot x = 2^n x$ 作用在 $\mathbb{R}$ 上。这是覆叠空间作用吗？同样的作用在 $(0, \infty)$ 上又如何？
3. 在 @prop:covr-lens 的同构下，回路 $t \mapsto (e^{2 \pi i t / m}, 0)$（在 $L(m, r)$ 中读取）对应 $\mathbb{Z}/m$ 中的哪个元素？
:::

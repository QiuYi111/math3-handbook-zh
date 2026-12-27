---
title: Švarc-Milnor 引理
---

群$\mathbb{Z}^2$通过平移作用于平面。在@ex:qiso-plane中，我们用$(0, 0)$的像把它与平面进行了比较。同样的比较适用于每个良好作用于空间的群。我们先说明“良好”是什么意思。

::: definition def:qiso-proper-space (恰当度量空间)
**恰当度量空间**是指其中每个闭球$B(x, r)$都是紧的度量空间。
:::

空间$\mathbb{R}^n$是恰当的，边长为$1$的有限价图也是。开区间$(0, 1)$不是恰当的，因为它自身是一个闭球。恰当空间是完备的，因为柯西序列落在一个球内。

::: definition def:qiso-geometric-action (几何作用)
群$G$在度量空间$X$上的作用是**几何作用**，如果

1. 每一个$g \in G$都作为等距变换；
2. 对每个球$B$，满足$gB \cap B \neq \emptyset$的$g \in G$只有有限多个；
3. 存在紧集$K$，使得$X = \bigcup_{g \in G} gK$。
:::

性质2说明作用是恰当的，性质3说明作用是余紧的。一点的稳定子有限，但不必平凡。有限生成群在其凯莱图上几何作用。有限群在一个点上几何作用。

::: theorem thm:qiso-svarc-milnor (Švarc–Milnor 引理)
设$X$是恰当测地度量空间，群$G$几何作用于$X$。那么$G$是有限生成的。对每个$x_0 \in X$和$G$的每个词度量，映射$G \to X$$g \mapsto g x_0$都是准等距映射。
:::

这个定理称为 **Švarc-Milnor 引理**。证明把测地线分成长度为$1$的若干段，并在每个分割点旁放一个轨道点（@fig:qiso-lemma）。

::: figure fig:qiso-lemma {fig=g17-qiso-lemma width=0.95}
$G = \mathbb{Z}^2$在平面上的证明，其中$x_0 = (0, 0)$、$g = (6, 3)$。线段上相邻的点$p_i$之间的距离为$1$，最后一段除外。每个$p_i$旁都有一个点$g_i x_0$，距离不超过$D = \frac{\sqrt2}{2}$。长箭头表示步骤$s_i$。
:::

::: proof
性质3中的集合$K$是紧的，所以包含在一个球$B(x_0, D)$中。因此，$X$中每个点与轨道$G x_0$的距离至多为$D$。设$S$为$G$中所有满足$d(x_0, s x_0) \leq 2D + 1$的$s \neq 1$组成的集合。对$s \in S$，球$B = B(x_0, 2D + 1)$与$sB$相交于$s x_0$。由性质2，$S$是有限的。

设$g \in G$和$d = d(x_0, g x_0)$。若$d = 0$，则$g \in S \cup \{ 1 \}$。设$d > 0$，再设$n$是满足$d \leq n < d + 1$的整数。在从$x_0$到$g x_0$的测地线上，有若干点$x_0 = p_0, p_1, \dots, p_n = g x_0$，满足$d(p_{i-1}, p_i) \leq 1$。取$g_i \in G$，使$d(p_i, g_i x_0) \leq D$，其中$g_0 = 1$且$g_n = g$。令$s_i = g_{i-1}^{-1} g_i$。由于$g_{i-1}$是等距变换，所以$d(x_0, s_i x_0) = d(g_{i-1} x_0, g_i x_0) \leq D + 1 + D$。于是$s_i \in S \cup \{ 1 \}$，且$g = s_1 s_2 \cdots s_n$。因此$S$生成$G$，并且在两种情况下都有$|g|_S \leq d(x_0, g x_0) + 1$。

反过来，设$g = s_1 \cdots s_m$，其中$m = |g|_S$且$s_i \in S \cup S^{-1}$。点$x_0, s_1 x_0, s_1 s_2 x_0, \dots$之间的步长至多为$2D + 1$，所以$d(x_0, g x_0) \leq (2D + 1) |g|_S$。因此
$$ |g^{-1}h|_S - 1 \leq d(g x_0, h x_0) \leq (2D + 1) \, |g^{-1}h|_S \qquad \text{for all } g, h \in G , $$ {#eq:qiso-orbit}
因为$d(g x_0, h x_0) = d(x_0, g^{-1}h x_0)$。所以轨道映射是双等距映射，关于$S$的度量，常数为$L = 2D + 1$和$C = \max(1, D)$。对于另一个有限生成集，可用@prop:qiso-first的第1部分。
:::

看每个假设用在哪里。测地线给出了这些步，所以有限生成是结论，不是假设。性质2使$S$是有限的，性质3使轨道靠近每个点。没有用到“$X$是适当”这一性质，因为性质2说的是球。

::: example ex:qiso-hypotheses (可能出现的问题)
群$\mathbb{Z}$通过$n \cdot (x, y) = (x + n, y)$作用在平面上。性质1和性质2成立，但没有紧集与每个轨道相交；当$y$很大时，$(0, 0)$的轨道不靠近$(0, y)$。群$\mathbb{R}$通过平移作用在直线上。性质1和性质3成立，性质2不成立。这个群不可数，因此不是有限生成的。
:::

## 紧空间的万有覆盖

基本群作用在万有覆盖上，我们需要在上面定义度量。度量空间中一条路径$c \colon [0, 1] \to Y$的长度，是对所有$0 = t_0 < t_1 < \dots < t_n = 1$所得和$\sum_i d(c(t_{i-1}), c(t_i))$的上确界。这个长度可以是无穷大。

::: corollary cor:qiso-universal-cover (紧空间的万有覆盖)
设$Y$是紧致测地空间，有万有覆盖$q \colon X \to Y$。定义$c$这条路径在$X$中的长度为$q \circ c$的长度，并令$d(x, x')$为从$x$到$x'$的所有路径长度的下确界。则

1. $d$是$X$拓扑的度量，且$q$在固定半径的每个球上是等距映射；
2. $X$是适当的测地空间；
3. 覆盖变换群同构于$\pi_1(Y)$，在$X$上做几何作用。

所以$\pi_1(Y)$是有限生成的，且与$X$准等距。
:::

::: proof
*一个标度。* 写出$B^\circ$表示开球。它们在$Y$中是路径连通的，因为包含从中心到每个点的测地线。$Y$是紧致的，因此存在$\epsilon > 0$，使得每个球$B^\circ(y, \epsilon)$都被均匀覆盖。对于$x \in X$和$y = q(x)$，存在唯一的$\sigma_x \colon B^\circ(y, \epsilon) \to X$作为$q$的截面，满足$\sigma_x(y) = x$，且其像在$X$中是开集。

设$c$是从$x$到$x'$、长度小于$\epsilon$的路径。则$q \circ c$保持在$B^\circ(y, \epsilon)$内，所以由路径的唯一提升得$c = \sigma_x \circ q \circ c$，且$x' = \sigma_x(q(x'))$。反过来，设$d(y, y') < \epsilon$。从$y$到$y'$的测地线可提升为一条从$x$到$\sigma_x(y')$的路径，长度相同。由于$Y$中的路径长度不小于端点间的距离，故得
$$ d(x, x') < \epsilon \implies x' = \sigma_x(q(x')) \text{ and } d(x, x') = d(q(x), q(x')) , $$ {#eq:qiso-sheet}
且$\sigma_x$把$B^\circ(y, r)$映到$B^\circ(x, r)$上，其中$r \leq \epsilon$。

*1.* 到$x$距离有限的点的集合是开集，其补集也是开集，这由我们找到的球得到。$X$是连通的，所以$d$是有限的。若$d(x, x') = 0$，则由@eq:qiso-sheet得$x' = \sigma_x(q(x)) = x$。球$\sigma_x(B^\circ(y, r))$是$x$的邻域基，所以$d$给出$X$的拓扑。对于$B^\circ(x, \frac{\epsilon}{2})$中距离小于$\epsilon$的任意两点，$q$保持它们的距离。

*2.* 球$B(x, \frac{\epsilon}{2})$是$Y$中一个闭球在$\sigma_x$下的像，所以是紧的。设$B(x, R)$是紧的。用有限多个球$B(z_i, \frac{\epsilon}{8})$覆盖它，其中$z_i \in B(x, R)$。令$R < d(x, w) \leq R + \frac{\epsilon}{4}$。取一条从$x$到$w$、长度至多为$R + \frac{3\epsilon}{8}$的路径，并在其上取一点$z$，使$d(x, z) = R$。从$z$到$w$的那段长度至多为$\frac{3\epsilon}{8}$。若$z \in B(z_i, \frac{\epsilon}{8})$，则$w \in B(z_i, \frac{\epsilon}{2})$。所以$B(x, R + \frac{\epsilon}{4})$是有限个紧集的并的闭子集，因而紧。归纳可知，所有球都是紧的。

设$d = d(x, x')$。对每个$n$，取一条从$x$到$x'$、长度小于$d + \frac1n$的路径，并在其上取一点$m_n$，使$d(x, m_n) = \frac{d}{2}$。则$d(m_n, x') \leq \frac{d}{2} + \frac1n$。一个子列收敛到一点$m$，它到两端的距离都是$\frac{d}{2}$。对两个半段重复此过程，依此类推。对每个二进$t \in [0, 1]$，$d(\gamma(s), \gamma(t)) = |s - t| \, d$，我们得到点$\gamma(t)$。$X$是完备的，所以$\gamma$可延拓为测地线。

*3.* $Y$的球是路径连通的，所以$Y$是局部路径连通的。覆盖变换群$G$同构于$\pi_1(Y)$，并且在每个纤维上传递（@thm:covr-deck-group）。它保持$q$，所以保持长度和$d$。设$D$是$Y$的直径，并取$x_0 \in X$。对$x \in X$，从$q(x)$到$q(x_0)$的测地线的提升终止于点$g x_0$，且$d(x, g x_0) \leq D$。所以紧球$B(x_0, D)$与每个轨道相交。设$B = B(x, R)$且$gB \cap B \neq \emptyset$。则$d(x, gx) \leq 2R$。不同的$g$给出同一纤维中不同的点$gx$，因为固定一点不动的覆盖变换是恒等变换。由@eq:qiso-sheet，纤维中任意两点的距离至少为$\epsilon$。紧球只含有限多个这样的点，所以性质2成立。其余部分见@thm:qiso-svarc-milnor。
:::

紧致连通黎曼流形带上距离是紧致测地空间；G8 证明了这一点。所以它的基本群与其万有覆盖准等距。对于平坦环面$\mathbb{R}^2/\mathbb{Z}^2$，这就是@ex:qiso-plane。下一节不用这个推论，直接处理其他闭可定向曲面。

::: check chk:qiso-svarc-milnor
1. 证明@thm:qiso-svarc-milnor为$\mathbb{Z}$在$\mathbb{R}$和$x_0 = 0$上提供了哪些$D$$S$$L$，且所需$D$最少？
2. 圆的弧长对应直径$\pi$。求在@cor:qiso-universal-cover证明中成立的最大$\epsilon$。
3. 无限循环群是否与紧致环带的万有覆盖准等距？环带带有长度度量。
:::

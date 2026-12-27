---
title: 纤维的维数
---

## 一个把直线压扁的映射

::: example ex:vdim-crush (映射 (x, y) ↦ (x, xy))
设 $\varphi : \mathbb{A}^2 \to \mathbb{A}^2$, $\varphi(x, y) = (x, xy)$ (@fig:vdim-fibres)。纤维是什么？

- 若$a \ne 0$，则$(a, b)$上的纤维是单点$(a, b/a)$。
- 在$(0, 0)$上，纤维是整条直线$x = 0$。
- 在$(0, b)$处（其中$b \ne 0$），它是空集。

所以像集是$\{ a \ne 0 \} \cup \{ (0, 0) \}$。它稠密，但不是开集。包含原点的开集包含直线$a = 0$上除有限多个点之外的所有点，因此也包含点$(0, b)$（其中$b \ne 0$）。所以它既不是开集也不是闭集。
:::

::: figure fig:vdim-fibres {fig=g7-vdim-fibres width=0.95}
映射 $(x, y) \mapsto (u, v) = (x, xy)$。水平线 $y = c$ 映射到过原点且斜率为 $c$ 的直线。垂直线 $x = 0$ 映射到原点。右侧垂直轴的其余部分不在像中。
:::

大多数纤维的维数是$0 = 2 - 2$。有些特殊纤维更大。非空纤维不会更小，因为这需要负维数。这些说法一般成立。

::: theorem thm:vdim-fibres (纤维维数定理) {lean="none: Mathlib has no morphisms of quasi-projective varieties as maps with the Zariski topology, so the dimension of fibres has no statement there"}
设$\varphi : X \to Y$是不可约拟射影簇之间的主导态射，且$r = \dim X$、$s = \dim Y$。则$s \le r$。

1. 对于每一个$q \in \varphi(X)$，$\varphi^{-1}(q)$的每个分量的维数至少为$r - s$。
2. 存在一个非空开集 $V \subseteq Y$，满足 $V \subseteq \varphi(X)$，且对所有 $q \in V$，$\varphi^{-1}(q)$具有纯维数 $r - s$。
:::

我们称之为**纤维维数定理**。第1部分计算方程个数。$s$维簇上的一点，在这点附近由$s$个方程给出，它们的拉回为纤维给出$s$个方程。在第2部分中，$X$在某个开集上至多差一个有限态射，就是一个与仿射空间的乘积。

::: proof
同态$\varphi^* : k(Y) \to k(X)$是单射（@thm:mrat-function-fields），故由@thm:vdim-trdeg得$s \le r$。

*第1部分。* 把$Y$换成$q$的一个仿射开邻域，并把$X$换成它的原像。维数不变。由诺特正规化，存在有限满射$(g_1, \dots, g_s) : Y \to \mathbb{A}^s$。函数$g_i - g_i(q)$在$Y$中的公共零点为有限多个点$q = q_1, q_2, \dots, q_t$。所以$s$个函数$\varphi^*(g_i - g_i(q))$在$X$中的公共零点集是互不相交的闭集$\varphi^{-1}(q_1), \dots, \varphi^{-1}(q_t)$的并。因此$\varphi^{-1}(q)$的一个分支，是$X$上$s$个函数的零点集的一个分支。由@cor:vdim-many-equations可知，它的维数至少为$r - s$。

*第2部分，仿射$X$和$Y$的情形。* 令$e = r - s$。由于$\varphi$是主导的，$\varphi^*$是单射，我们把$A = k[Y]$看作$B = k[X]$的子环。设$K = k(Y)$，再设$B_K \subseteq k(X)$是由分式$b/a$组成的环，其中$b \in B$、$a \in A \setminus \{ 0 \}$。它是有限生成的$K$-代数，分式域为$k(X)$，且$\operatorname{trdeg}_K k(X) = r - s = e$，因为超越次数在扩张塔中相加（A5，@exr:aclo-tower-additive）。在域$K$上做诺特正规化（A7，@prop:nlst-finite-field-normalization），可知存在$t_1, \dots, t_e \in B_K$，它们在$K$上代数无关，使得$B_K$在$K[t_1, \dots, t_e]$上是有限扩张。把$t_i$乘以$A$中的一个公分母，于是$t_i \in B$。

设$b_1, \dots, b_l$生成$k$-代数$B$。每个$b_j$都满足一个系数在$K[t_1, \dots, t_e]$中的首一方程。出现于其中的$K$的元素只有有限多个，所以它们有公分母$f \in A$，$f \ne 0$。现在让分母$f$在$A$和$B$中可逆。环$B_f$是它的子环——多项式环$A_f[t_1, \dots, t_e]$——上的有限代数。在几何上，这是一个有限态射
$$ \psi = (\varphi, t_1, \dots, t_e) : \ D(\varphi^*f) \longrightarrow D(f) \times \mathbb{A}^e , $$ {#eq:vdim-generic-fibre}
且它主导且闭，因此是满射。故$D(f) \subseteq \varphi(X)$。对$q \in D(f)$，映射$\psi$限制为有限满射$\varphi^{-1}(q) \to \{ q \} \times \mathbb{A}^e$。所以由@prop:vdim-finite得$\dim \varphi^{-1}(q) = e$。由第1部分，没有分支的维数更小。

*第2部分，一般情形。* 设$Y' \subseteq Y$为非空仿射开集，用非空仿射开集$X_1, \dots, X_l$覆盖$\varphi^{-1}(Y')$。每个$X_i$在$X$中稠密，因此$X_i \to Y'$是主导的，且存在如上所述的集合$V_i \subseteq Y'$。令$V = V_1 \cap \dots \cap V_l$。对$q \in V$，集合$X_i \cap \varphi^{-1}(q)$是纤维的一个开覆盖，且每个都有纯维数$e$。
:::

对映射$(x, y) \mapsto (x, xy)$沿用第2部分的做法。这里$A = k[u, v]$和$B = k[x, y]$与$u = x$和$v = xy$一起成立，因此$e = 0$。我们有$B_K = K$，因为$x = u$和$y = v/u$。公分母是$f = u$，并且在$D(u)$上，每个纤维都是一个点。

## 图像的形状

::: definition def:vdim-constructible (可构造集)
拟射影簇$X$的子集$C$称为**可构造集**，如果它是有限多个集合$U \cap Z$的并，其中$U$在$X$中为开集而$Z$为闭集。
:::

::: lean def:vdim-constructible
:::

@ex:vdim-crush中的图像是可以构造的：它是开集$a \ne 0$与闭集$\{ (0, 0) \}$的并集。下一个结论说明，没有任何图像会更差。

::: proposition prop:vdim-image (图像是可以构造的) {lean="none: Mathlib has Chevalley's theorem for finitely presented morphisms of schemes, not for morphisms of quasi-projective varieties as sets of points"}
设$\varphi : X \to Y$是拟射影簇之间的态射。若$C \subseteq X$可构造，则$\varphi(C)$在$Y$中可构造。若$X$和$Y$不可约，且$\varphi$是支配的，则$\varphi(X)$包含$Y$的一个非空开子集。
:::

::: proof
第二个断言是@thm:vdim-fibres的一部分。对于第一个，$C$是拟射影簇$U \cap Z$的有限并，而这些簇只有有限多个不可约分支。因此只需证明对不可约的$X$，$\varphi(X)$是可构造的。我们对$Y' = \overline{\varphi(X)}$的维数作归纳，它也是不可约的。存在$Y'$的非空开子集$V$，使得$V \subseteq \varphi(X)$，并且
$$ \varphi(X) = V \cup \varphi(\varphi^{-1}(Y' \setminus V)) . $$
闭集的每个分量$\varphi^{-1}(Y' \setminus V)$的像都在$Y' \setminus V$中，其维数小于$\dim Y'$。因此这些有限多个像可由归纳法构造，而$V$在$Y$.
:::

## 纤维只能向上跳

::: corollary cor:vdim-semicontinuous (纤维维数的跃变) {lean="none: Mathlib has no theorem on the dimension of fibres of morphisms of varieties, so the semicontinuity of the fibre dimension has no statement there"}
设$\varphi : X \to Y$是准射影簇间的态射。对于$p \in X$，设$e(p)$为纤维$\varphi^{-1}(\varphi(p))$中包含$p$的最大维成分的维数。设$m \ge 0$。

1. 集合$\{ p \in X : e(p) \ge m \}$在$X$中是闭集。
2. 如果$\varphi$把闭集映成闭集，例如当$X$是射影的（@cor:mrat-image）时，那么集合$\{ q \in Y : \dim \varphi^{-1}(q) \ge m \}$在$Y$中是闭集。
:::

证明见@exr:vdim-semicontinuous。对于映射$(x, y) \mapsto (x, xy)$，在直线$x = 0$上$e(p) = 1$，在直线外$e(p) = 0$，因此第1部分在@fig:vdim-fibres中看得很清楚。第2部分对这个映射不成立，取$m = 0$【m = 0】时，因为它的像不是闭集。

::: check chk:vdim-fibres
1. 设 $\varphi : \mathbb{A}^3 \to \mathbb{A}^2$, $\varphi(x, y, z) = (xy, z)$。求所有纤维及其组成部分的维数。
2. 一个支配态射从不可约曲面映到不可约曲线。它的纤维可以是有限集吗？可以是空集吗？
3. $\mathbb{A}^2 \to \mathbb{A}^2$的映射$(x, y) \mapsto (x, xy)$的像是拟射影簇吗？也就是说，是某个闭集的开子集吗？
:::

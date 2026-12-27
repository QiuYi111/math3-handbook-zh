---
title: 射影空间与格拉斯曼簇
---

## 看直线的两种方式

一个态射$T \to \mathbb{P}^n$是指$T$上一个可逆层$\mathcal{L}$，连同$n + 1$个生成它的截面，差一个同构（@thm:lbd-maps）。这些截面给出满射映射$q : \mathcal{O}_T^{n + 1} \to \mathcal{L}$。所以
$$ \mathbb{P}^n(T) = \{ \text{quotients } \mathcal{O}_T^{n + 1} \to \mathcal{L} \text{ with } \mathcal{L} \text{ invertible} \} , $$ {#eq:fop-projective-space}
其中两个商相等当且仅当它们的核相同。

在域上$K$，点$(a_0 : \dots : a_n)$给出映射$q(v) = \sum_i a_iv_i$到$K$。但我们把该点视为$K^{n + 1}$中的一个直线，即过$(a_0, \dots, a_n)$的直线。两种观点是互为对偶的。对偶映射$\mathcal{L}^\vee \to \mathcal{O}_T^{n + 1}$将$\mathcal{L}^\vee$的一个局部生成元映射为截面$s_i$在$\mathcal{L}$的对偶基中的向量。因此$\mathcal{L}^\vee$局部上是由一个单模向量张成的直线。我们采用这种观点，因为此时点是子空间。

::: definition def:fop-grassmannian (格拉斯曼函子)
设 $0 \le r \le n$。一个子模 $\mathcal{W} \subseteq \mathcal{O}_T^n$ 是 *局部秩为 $r$ 的直接和项*，如果 $T$ 有一个由集合 $V$ 构成的开覆盖，使得 $\mathcal{W}|_V$ 在秩为 $r$ 的情形下是自由的，并且 $\mathcal{O}_V^n = \mathcal{W}|_V \oplus \mathcal{W}'$ 包含一个秩为 $\mathcal{W}'$ 的自由子模。设 $\operatorname{Gr}(r, n)(T)$ 为这些子模的集合。一个态射 $g : T' \to T$ 将 $\mathcal{W}$ 映射到 $g^\ast\mathcal{W}$。**格拉斯曼方案** $\operatorname{Gr}(r, n)$ 是表示该函子的方案。它由 @thm:fop-grassmannian 存在。
:::

::: lean def:fop-grassmannian
:::

拉回是由直和定义的：$g^\ast\mathcal{O}_T^n = \mathcal{O}_{T'}^n$是各个拉回的直和，因此$g^\ast\mathcal{W}$仍然是一个子模。只需要求$\mathcal{O}_T^n/\mathcal{W}$在局部是秩为$n - r$的自由模即可。那么商映射在局部分裂，且$\mathcal{W}$在局部是直和因子，因此也是局部自由的（@prop:flt-projective）。对于域$K$，$K$-值点是$K^n$中维数为$r$的子空间，如同G7（@def:grsm-variety）所述。

::: pitfall pit:fop-submodule (自由子模不一定是点)
设$W = 2\mathbb{Z} \subseteq \mathbb{Z}$。它是秩为$1$的自由模，但映射$W/2W \to \mathbb{Z}/2$为$0$。所以在$\mathbb{F}_2$上，这个子模消失了。同样，$\mathbb{Z}(2, 4)$不是$\operatorname{Gr}(1, 2)(\mathbb{Z})$的点，而$\mathbb{Z}(1, 2)$是。
:::

由上面的对偶性，在这种约定下$\mathbb{P}^n = \operatorname{Gr}(1, n + 1)$。许多书和 Mathlib 把秩为$r$的局部自由商当作格拉斯曼方案的点。对应关系是$\mathcal{W} \mapsto \mathcal{O}_T^n/\mathcal{W}$，它把$r$变为$n - r$。

## 所有平面的方案

设$I \subseteq \{ 1, \dots, n \}$是一个有$r$个元素的集合，令$\pi_I : \mathcal{O}_T^n \to \mathcal{O}_T^I$为到$I$中坐标的投影。若$w_1, \dots, w_r$是$\mathcal{W}$的一组局部基，写成$n \times r$矩阵的各列，则$p_I(\mathcal{W})$表示由$r$的第$I$行所对应子式的行列式。这些就是*普吕克坐标*。换一组基会使它们全部乘以同一个单位。

::: theorem thm:fop-grassmannian (格拉斯曼方案是一个方案) {lean="none: Mathlib has no Grassmannian as a scheme"}
设 $0 \le r \le n$。

1. 函子$\operatorname{Gr}(r, n)$可由$\mathbb{Z}$上的一个方案表示。它有$\binom{n}{r}$个开集构成的覆盖$U_I \cong \mathbb{A}^{r(n - r)}_{\mathbb{Z}}$，每个开集对应一个$I$。
2. 方案$\operatorname{Gr}(r, n)$是相对维数为$r(n - r)$的光滑方案，并且在$\operatorname{Spec}\mathbb{Z}$上是紧合的。
3. 规则$\mathcal{W} \mapsto \Lambda^r\mathcal{W}$是一个闭浸入$\operatorname{Gr}(r, n) \to \mathbb{P}^N_{\mathbb{Z}}$，其中$N = \binom{n}{r} - 1$，这就是*普吕克嵌入*。
:::

::: proof
1. *层。* 在重叠处一致的$\mathcal{O}_{T_i}^n$的子模$\mathcal{W}_i$，恰好是$\mathcal{O}_T^n$的某一个子模的限制；而"局部是直和项"是一个局部条件。

   *坐标卡。* 设$\operatorname{Gr}_I(T)$为满足$\pi_I|_{\mathcal{W}} : \mathcal{W} \to \mathcal{O}_T^I$是同构的全体$\mathcal{W}$组成的集合。在局部基下，这个映射的矩阵行列式为$p_I(\mathcal{W})$。所以它恰好在开集$T_I$上是同构，而在该开集上$p_I(\mathcal{W})$是单位。对$g : T' \to T$，函数$p_I(g^\ast\mathcal{W})$是$p_I(\mathcal{W})$的拉回，它是单位当且仅当$g(T') \subseteq T_I$。所以$\operatorname{Gr}_I$是一个开子函子。

   设$\mathcal{W} \in \operatorname{Gr}_I(T)$，并设$I'$是$I$的补集。$\pi_I|_{\mathcal{W}}$的逆把$u \in \mathcal{O}_T^I$映到一个向量，它在$I$中的坐标为$u$，在$I'$中的坐标为$Xu$，其中$X$是$\Gamma(T, \mathcal{O}_T)$上大小为$(n - r) \times r$的矩阵。所以$\mathcal{W}$是$X$的图像。反过来，每个这样的矩阵的图像都是秩为$r$的自由模，且$\mathcal{O}_T^{I'}$是它的补。因此$\operatorname{Gr}_I(T) = \Gamma(T, \mathcal{O}_T)^{r(n - r)}$，且$\mathbb{A}^{r(n - r)}_{\mathbb{Z}}$表示$\operatorname{Gr}_I$。

   *覆盖。* $K^n$中维数为$r$的子空间有一个秩为$r$的矩阵，所以某个$p_I$不为$0$。由@lem:fop-field-test可知，$\operatorname{Gr}_I$覆盖了它，而@thm:fop-representable给出该方案。
2. 这些坐标卡是仿射空间，所以该方案是相对维数为$r(n - r)$的光滑方案（@def:smo-smooth）。关于紧合性，我们用@thm:vlc-proper。这样的坐标卡只有有限多个，每个都是有限型的，而$U_I \cap U_J$是仿射方案$U_I$中的集合$D(p_J)$，所以它是拟紧的。因此$\operatorname{Gr}(r, n)$是有限型且拟分离的。设$R$是一个赋值环，分式域为$K$，赋值为$v$，并设$W_K \subseteq K^n$是维数为$r$的子空间。我们需要的恰好是一个$W \in \operatorname{Gr}(r, n)(R)$，它在$K$上张成$W_K$。

   *存在性。* 设$M$是$n \times r$矩阵，其各列是$W_K$的一组基，其子式为$p_J$。选取$I$，使得$v(p_I)$是所有$v(p_J)$中最小的。则$p_I \ne 0$。我们换一组基，并假设$I$中的各行构成单位矩阵。这会把$p_J$换成$p_J/p_I \in R$。$M$在第$l \notin I$行、第$j$列的元素是$\pm p_J/p_I$，其中$J$是$I$，但把它的第$j$个元素换成$l$。所以$M$的元素都在$R$中，且它的各列张成$R$上一个矩阵的图像。这就是$W$。

   *唯一性。* 我们证明$W = W_K \cap R^n$。模$W$包含在右边。若$x \in W_K \cap R^n$，则对某个非零的$a \in R$有$ax \in W$。模$R^n/W$同构于$R^n$的一个子模，所以它无挠。因此$x \in W$。
3. 若$\mathcal{O}_V^n = \mathcal{W} \oplus \mathcal{W}'$，则$\Lambda^r\mathcal{W}$是$\Lambda^r\mathcal{O}_V^n = \mathcal{O}_V^{N + 1}$的直和项。它是秩为$1$的自由模，由$p_J(\mathcal{W})$的向量张成。这对$T$是自然的，所以我们得到一个到$\operatorname{Gr}(1, N + 1) = \mathbb{P}^N_{\mathbb{Z}}$的态射。是否为闭浸入是$\mathbb{P}^N_{\mathbb{Z}}$上的局部条件。标准开集$D_+(p_I)$的原像是$U_I$，它是仿射的。所以由@thm:fpr-closed-affine，只需到坐标卡$U_I$的环的映射$\mathbb{Z}[p_J/p_I] \to \mathbb{Z}[x_{lj}]$是满射。每个分量$x_{lj}$都是$\pm p_J/p_I$，其中$J$是第 2 部分的集合，所以它在像中。
:::

所以$\operatorname{Gr}(r, n)$在$\mathbb{Z}$上是射影的（@def:prj-projective），而@thm:prj-projective-proper是紧合性的第二个证明。$\mathbb{Q}$上的平面可以对每个素数取模：像证明中那样在$\mathbb{Z}_{(p)}$上选一组基。在代数闭域上，点和嵌入与 G7（@thm:grsm-embedding）中的相同，其中第一个下标是$0$。

::: example ex:fop-gr24 (四维空间中的平面)
方案$\operatorname{Gr}(2, 4)$有六个维数为$4$的坐标卡（@fig:fop-grassmannian）。在坐标卡$U_{12}$中，平面的各列由以下矩阵给出
$$ \begin{pmatrix} 1 & 0 \\ 0 & 1 \\ a & b \\ c & d \end{pmatrix} , \qquad p_{12} = 1, \quad p_{13} = b, \quad p_{14} = d, \quad p_{23} = -a, \quad p_{24} = -c, \quad p_{34} = ad - bc . $$ {#eq:fop-chart}
所以$U_{12} \cap U_{13}$是元素$b$为单位的那组点，而$U_{12} \cap U_{34}$是矩阵$a, b, c, d$可逆的那组点。坐标满足$p_{12}p_{34} - p_{13}p_{24} + p_{14}p_{23} = 0$。

在$\mathbb{F}_2$上，每个坐标卡有$16$个点。$\mathbb{F}_2^4$中的一个平面有$6$组基，而线性无关的向量对有$15 \cdot 14$对。所以共有$15 \cdot 14/6 = 35$个平面。在$\mathbb{F}_3$上有$80 \cdot 78/48 = 130$个。
:::

::: figure fig:fop-grassmannian {fig=g13-fop-grassmannian width=0.95}
$\operatorname{Gr}(2, 4)$的六个坐标卡。在$\mathbb{F}_2$上，每个有$16$个点。两个下标集恰好共享一个数字的坐标卡有$8$个公共点。下标集不相交的两个坐标卡有$6$个公共点，即大小为$2$的可逆矩阵。
:::

## 投影丛

一个关于$S$的向量空间族是一个局部自由层$\mathcal{E}$。我们可以同时对每个纤维形成射影空间。

::: definition def:fop-projective-bundle (射影丛) {lean="none: Mathlib has no projective bundles"}
设$\mathcal{E}$是定义在$S$上的有限秩局部自由层。**射影丛**$\mathbb{P}(\mathcal{E})$是定义在$S$上的方案，它表示该函子。
$$ (t : T \to S) \mapsto \{ \text{quotients } t^\ast\mathcal{E} \to \mathcal{L} \text{ with } \mathcal{L} \text{ invertible} \} . $$ {#eq:fop-projective-bundle}
:::

它存在。该函子是一个 Zariski 层，因为商由它的核给出。若$\mathcal{E}$在开集$S_i$上是秩为$n + 1$的自由模，那么在$S_i$上该函子就是@eq:fop-projective-space，由$\mathbb{P}^n_{S_i}$来表示。现在可以应用@cor:fop-local-base。$\mathbb{P}(\mathcal{E})$的恒等映射是一个万有商，它对应的线丛称为$\mathcal{O}(1)$。《代数几何原理》构造的是同一个方案，即$\mathcal{E}$的对称代数的相对$\operatorname{Proj}$。

::: pitfall pit:fop-bundle (直线或超平面)
设$s \in S$是坐标为$\kappa(s) = k$的点，并设$E$是$\mathcal{E}$在$s$处的纤维。$k$-点是$\mathbb{P}(\mathcal{E})$在$s$上的商，即商$E \to k$模去因子。这些就是$E$中的超平面，以及$E$的对偶空间中的直线。其他书用$\mathbb{P}(\mathcal{E})$表示$\mathcal{E}$中直线的丛，而这就是我们的$\mathbb{P}(\mathcal{E}^\vee)$。当$\mathcal{E} = \mathcal{O}_S^{n + 1}$时，标准基会掩盖这种区别。
:::

::: check chk:fop-grassmannian
1. $\operatorname{Gr}(2, 5)$有多少张图，它的相对维数是多少？哪一个其他$K^5$的子空间格拉斯曼流形具有相同的数值？
2. $\mathbb{Z}(2, 3)$是$\operatorname{Gr}(1, 2)(\mathbb{Z})$的一个点吗？$\mathbb{Z}(4, 6)$呢？
3. 设$W_K \subseteq \mathbb{Q}^2$由$(4, 6)$张成。求它约化到$\mathbb{F}_2^2$中的直线。
4. 若$\mathcal{W}$只是子模而非直和因子，则证明$\operatorname{Gr}_I$是开集的过程在哪里失效？
:::

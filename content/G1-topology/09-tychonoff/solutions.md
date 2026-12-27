---
title: 答案与解法
---

## 自我检测

::: answer chk:tych-statement
1. 在乘积拓扑下它不是开集：关于某点的每个基本开集都会让某个坐标$n$自由，因此它包含一个满足$x_n = 0$的点，该点在$\prod_n (0, 1)$之外。在盒拓扑下它是开集，因为它是一个盒。
2. 写出$[0, 1]^{\mathbb{N}} = [0, 1] \times Y$需要$Y$是紧致的，而$Y$又是可数多个区间的乘积。因此这一步使用了它本应证明的命题。
3. 否。一个非空的基本开集仅固定有限多个坐标，因此包含无穷多个点，而没有任何点集是开集。
:::

::: answer chk:tych-proof
1. 在逆命题中：基本开集$B$是$n$个集合$p_{i_k}^{-1}(U_{i_k})$的交集，而滤子对有限交封闭。无限多个成员的交集不一定属于该滤子。
2. 在不可分空间中，每个滤子都收敛于每个点。因此，$X_i$中的每个点都是$p_i(\mathcal{U})$的极限，证明可以任意选择乘积中的一个点$x$。
3. 由@thm:fil-closure-filters的第3部分可知，豪斯多夫空间上的滤子至多有一个极限。因此每个$x_i$都是唯一的，$x$也是唯一的。
:::

::: answer chk:tych-choice
1. 证明同时为所有$i$在$X_i \setminus \bigcup \mathcal{C}_i$中选取$x_i$。这些集合非空，但没有规则为每个集合选出一个点，因此这个选择是无限族上的一个选择函数。
2. 它们只有$n$种。逻辑规则从一个非空集合中选择一个元素，而对$n$进行归纳则给出有限多个选择。
3. 闭集是开集的补集：$\varnothing$的补集是$Y_i$，$\{ \infty \}$的补集是$X_i$，具有有限补集的集合的补集是有限集。每个点集都是有限的，因此是闭集。
:::

::: answer chk:tych-uses
1. 包含$0$且不包含$2$的集合，例如$\{ 0 \}$和$\{ 0, 1 \}$。
2. 依假设，$F$上的子图有一个$k$-染色，而在$F$之外的任意取值都能让它延拓为$C_F$的一个点。
3. 三个顶点组成的集合$F$：其中两个顶点颜色相同。
:::

::: answer chk:tych-stone-cech
1. 空间$X$本身，配以恒等映射。由@thm:sax-compact-normal可知它完全正则，并且对于$f \colon X \to K$，映射$\bar{f} = f$具有该性质。由@thm:tych-stone-cech的唯一性部分可知，$X$的每个石陶-切赫紧化都与$X$同胚。
2. 是的。包含$\{ 0 \} \cup \{ 1 \} \cup \{ 2 \}$的超滤子必包含这三部分之一，因此是主超滤子。故$\hat{A} = \{ \iota(0), \iota(1), \iota(2) \}$。
3. 像超滤子$x(\mathcal{U})$包含偶数集的像，即集合$\{ 1 \}$。因此它是位于$1$的主超滤子，且$\bar{x}(\mathcal{U}) = 1$。
:::

## 练习题

::: solution exr:tych-basic-open
1. 开集：它是基本开集$p_0^{-1}([0, \tfrac12)) \cap p_3^{-1}((\tfrac13, 1])$。
2. 不是开集。它包含点$0$，而关于$0$的每个基本开集都会让某个坐标$n$自由，因此它包含一个满足$x_n = 1$的点。
3. 开集：它是集合$p_n^{-1}((0, 1])$的并集。
:::

::: solution exr:tych-no-subcover
设$U_k = p_0^{-1}((-k, k))$对$k = 1, 2, \dots$成立。这些开集覆盖$\mathbb{R}^{\mathbb{N}}$。其中有限多个开集中有一个最大的$k$，它遗漏了满足$x_0 = k$且其余坐标全为$0$的点。失败来自坐标$0$处的因子$\mathbb{R}$，它不紧致。每个因子都同样如此。
:::

::: solution exr:tych-cantor-words
这样的集合有$2^4 = 16$个，每个对应一个长度为4的词。每个集合都是闭集，因为它的补集是另外15个集合的并集，而该并集是开集。对于词$0110$，$h(a) = \tfrac29 + \tfrac{2}{27} + \sum_{k \ge 4} 2 a_k 3^{-(k + 1)}$。第一部分是$\tfrac{8}{27} = \tfrac{24}{81}$，求和把$C$的取值按比例缩放到$[0, 3^{-4}]$中。因此像是$C \cap [\tfrac{24}{81}, \tfrac{25}{81}]$。
:::

::: solution exr:tych-factors-compact
投影 $p_i$是连续的。它是满射：给定 $t \in X_i$，在积空间中取一点 $y$，将其第 $i$ 个坐标改为 $t$。因此 $X_i = p_i(\prod_j X_j)$ 是紧致的，由 @thm:tcpt-image 可知。点 $y$ 存在，因为积空间非空。若不存在该点，则论证失败：如果某个因子为空，则积空间为空，因而对任意 $X_i$ 都是紧致的。
:::

::: solution exr:tych-cantor-set
$h(a)$的三进制数字是$2 a_0, 2 a_1, \dots$，全都属于$\{ 0, 2 \}$。由@prop:cpt-cantor-digits的第2部分，$C$中的点恰好是这种形式的和，且各位数字唯一。因此$h$是到$C$的双射。若$a$与$b$在坐标$0, \dots, n - 1$上一致，则$|h(a) - h(b)| \le \sum_{k \ge n} 2 \cdot 3^{-(k + 1)} = 3^{-n}$。给定$\varepsilon > 0$，选取$n$使得$3^{-n} < \varepsilon$。与前$n$个坐标和$a$一致的基本开集映入$(h(a) - \varepsilon, h(a) + \varepsilon)$，因此$h$连续。立方体紧致，$C$是豪斯多夫空间，故由@thm:tcpt-homeomorphism可知$h$是同胚。
:::

::: solution exr:tych-decreasing
对每个$n$，映射$x \mapsto x_n - x_{n + 1}$连续，因为$p_n$和$p_{n + 1}$连续。因此$\{ x : x_n \ge x_{n + 1} \}$作为$[0, \infty)$的逆像，是闭集。递减序列的集合是这些闭集的交，所以在立方体中是闭集。由@thm:tych-tychonoff可知立方体紧致，故由@thm:tcpt-closed-subset可知该集合紧致。
:::

::: solution exr:tych-pointwise
对$x < 1$，$x^n \to 0$，且$1^n = 1$。因此$(f_n)$逐点收敛，从而在$[0, 1]^{[0, 1]}$中收敛到函数$f$，它在$x < 1$处有$f(x) = 0$，且$f(1) = 1$。每个$f_n$连续而$f$不连续。集合中一列点的极限属于该集合的闭包（@thm:fil-closure-nets），所以连续函数集合不是闭集。
:::

::: solution exr:tych-hausdorff-needed
设$g_1$为常数$1$，并设$g_2(0) = 0$，且对$x > 0$有$g_2(x) = 1$。在$g_2$下$\{ 1 \}$的逆像是$(0, 1]$，它在$[0, 1]$中是开集，因此$g_2$连续。两个映射在稠密集$(0, 1]$上一致，在$0$处不同。@thm:tych-stone-cech的证明在其第一处说明中需要豪斯多夫性质，这使两个映射一致的集合为闭集。该说明给出$\bar{f}$的唯一性和$\beta X$的唯一性。
:::

::: solution exr:tych-lean
```lean
import Mathlib

theorem tychonoff_univ {ι : Type*} {X : ι → Type*} [∀ i, TopologicalSpace (X i)]
    {s : ∀ i, Set (X i)} (h : ∀ i, IsCompact (s i)) : IsCompact (Set.pi Set.univ s) :=
  isCompact_univ_pi h

example {ι : Type*} {X : ι → Type*} [∀ i, TopologicalSpace (X i)] [∀ i, CompactSpace (X i)] :
    CompactSpace (∀ i, X i) := inferInstance

#print axioms tychonoff_univ
```

最后一行打印：

```text
'tychonoff_univ' depends on axioms: [propext, Classical.choice, Quot.sound]
```

该证明使用了`Classical.choice`。由@thm:tych-kelley可知，该一般命题的任何证明都无法避开选择公理。
:::

::: solution exr:tych-alexander-proof
1. 设$\mathcal{P}$为$X$的所有无有限子覆盖的开覆盖集合，按包含关系排序。该集合非空，因为$X$不满足紧致性。链在$\mathcal{P}$中的并集是一个开覆盖。若其有有限子覆盖，则其有限多个成员将全部属于该链中的某个覆盖，而该覆盖本身无有限子覆盖。因此，并集属于$\mathcal{P}$，由Zorn引理可知存在一个极大$\mathcal{C} \in \mathcal{P}$。
2. 如果$\mathcal{C} \cap \mathcal{S}$覆盖$X$，它就是由$\mathcal{S}$中的成员构成的覆盖。按假设，它有一个有限子覆盖，这同时也是$\mathcal{C}$的一个有限子覆盖。
3. 满足（$x$）的$\mathcal{S}$中的集合都不在$\mathcal{C}$中，所以没有$S_k$属于$\mathcal{C}$。由$\mathcal{C} \cup \{ S_k \}$的极大性，它有有限子覆盖，因此$X = S_k \cup A_k$，其中$A_k$是$\mathcal{C}$中有限个成员的并。于是$X = (S_1 \cap \dots \cap S_n) \cup A_1 \cup \dots \cup A_n \subseteq U \cup A_1 \cup \dots \cup A_n$。这是$\mathcal{C}$的有限子覆盖，与假设矛盾。所以$X$是紧的。
:::

::: solution exr:tych-beta-n-extension
设$\mathcal{U} \in \beta \mathbb{N}$，令$y = \bar{f}(\mathcal{U})$，并设$V$是$y$的开邻域。由@thm:sax-compact-normal，空间$K$是正规的，因而是正则的；@prop:sax-regular-nbhd给出$y$的一个闭邻域$W$，满足$W \subseteq V$。由$f(\mathcal{U}) \to y$，有$W \in f(\mathcal{U})$，所以$A = f^{-1}(W) \in \mathcal{U}$且$\mathcal{U} \in \hat{A}$。令$\mathcal{V} \in \hat{A}$，其极限为$z = \bar{f}(\mathcal{V})$。于是$W \in f(\mathcal{V})$。若$z \notin W$，则$K \setminus W$是$z$的邻域，所以它在$f(\mathcal{V})$中，且与$W$不相交，矛盾。所以$\bar{f}(\hat{A}) \subseteq W \subseteq V$，且$\bar{f}$在$\mathcal{U}$处连续。
:::

::: solution exr:tych-linear-extension
$X = \{ 0, 1 \}^{P \times P}$中的点$R$是$P$上的一个关系，其中当$R(p, q) = 1$时$p \mathrel{R} q$。由@thm:tych-cantor-cube可知空间是紧的。对有限集$F \subseteq P$，令$C_F$为这样的关系组成的集合：它在$F$上的限制是一个线性序，该线性序在$F$上包含$\le$。这个条件只用到$F \times F$中的坐标，所以$C_F$是闭集。它非空：有限集上的偏序有线性扩张，可以反复取极小元来构造，而$F \times F$以外的取值可任意补全。由于$C_{F_1 \cup \dots \cup F_n} \subseteq C_{F_1} \cap \dots \cap C_{F_n}$，这些集合具有有限交性质。由@thm:tcpt-fip，某个$R$属于所有这些集合。对任意$p, q, r \in P$，$R \in C_{\{ p, q, r \}}$给出这三个点上的线性序公理，$p \le q$给出$p \mathrel{R} q$。所以$R$是延拓$\le$的线性序。
:::

::: solution exr:tych-not-sequential
设$n_0 < n_1 < \dots$，令$A = \{ n_k : k \text{ even} \}$。则当$k$为偶数时$f_{n_k}(A) = 1$，当$k$为奇数时$0$。投影到坐标$A$连续，若$(f_{n_k})$收敛，则$(f_{n_k}(A))$在离散空间$\{ 0, 1 \}$中也收敛。但它不收敛，因为它反复取到两个值。由@thm:tych-cantor-cube，空间$X$是紧的。
:::

::: solution exr:tych-bounded-sequences
设$g \colon \beta \mathbb{N} \to \mathbb{R}$连续。由@thm:tcpt-image，其像是紧的，因此有界，$g \circ \iota$也有界。若两个连续函数在稠密集$\iota(\mathbb{N})$上相等，则它们相等（见@thm:tych-stone-cech的证明中的备注），因此$g \mapsto g \circ \iota$是单射。若序列有界且满足$|x_n| \le M$，则映射$n \mapsto x_n$映入紧的 Hausdorff 空间$[-M, M]$。@thm:tych-beta-n的第3部分把它延拓为连续映射$\bar{x} \colon \beta \mathbb{N} \to [-M, M]$，因此该映射是满射。
:::

::: solution exr:tych-tychonoff-papers
导读。文中把 compact 称为“bicompact”，并给函数空间赋予乘积拓扑。用本章的话说，关于乘积的结论就是@thm:tych-tychonoff。从集合$J$到紧空间$K$的所有函数之集，在这种拓扑下就是乘积$K^J$，因此由该定理可知它是紧的。Tychonoff 的证明直接作用于乘积中的点。可以把它与第2节的证明对比，那里用的是超滤子。
:::

::: solution exr:tych-kelley-note
导读。写出 Kelley 空间的开集和闭集。@thm:tych-kelley的证明用到三个事实：每个空间$Y_i$都是紧的，集合$X_i$在它是闭的，且乘积$Y_i$含有无需选择即可确定的点。对两种拓扑逐一验证这三个事实。然后证明的其余部分相同。
:::

::: solution exr:tych-cech
导读。设$x \in X$。由于$X$局部紧，存在开集$U$和紧集$K$，满足$x \in U \subseteq K$。集合$\iota(K)$是紧的，因此在$\beta X$中是闭的。由于$\iota$是嵌入，对$\beta X$的开集$V$，有$\iota(U) = V \cap \iota(X)$。由于$\iota(X)$稠密，$V$的每一点都在$V \cap \iota(X) \subseteq \iota(K)$的闭包中，所以$V \subseteq \iota(K) \subseteq \iota(X)$。因此$V$是$\beta X$中的开集，它包含$\iota(x)$且包含于$\iota(X)$，故$\iota(X)$是开集。
:::

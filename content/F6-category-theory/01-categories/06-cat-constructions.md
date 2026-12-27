---
title: 由旧范畴构造新范畴
---

群有子群、积和商，每种构造都从已有的群构造出新的群。范畴也有各种构造。本节介绍四种：反范畴、两个范畴的积、某对象上的切片范畴和子范畴。第一种构造还给出一条规则，使本书其余部分的工作量减半。

## 反范畴

::: definition def:cat-opposite (反范畴)
设$\mathcal{C}$是一个范畴。**反范畴**$\mathcal{C}^{\mathrm{op}}$与$\mathcal{C}$有相同的对象，其 hom 集为$\mathcal{C}^{\mathrm{op}}(X, Y) = \mathcal{C}(Y, X)$。把$\mathcal{C}^{\mathrm{op}}$中由$f \colon X \to Y$得到的态射记作$f^{\mathrm{op}} \colon Y \to X$。复合式为$f^{\mathrm{op}} \circ g^{\mathrm{op}} = (g \circ f)^{\mathrm{op}}$，$X$的恒等态射为$1_X^{\mathrm{op}}$。
:::

::: lean def:cat-opposite
:::

$\mathcal{C}^{\mathrm{op}}$的公理是$\mathcal{C}$的公理倒过来读。例如，$\mathcal{C}^{\mathrm{op}}$中的结合律是
$$ f^{\mathrm{op}} \circ (g^{\mathrm{op}} \circ h^{\mathrm{op}}) = (h \circ g \circ f)^{\mathrm{op}} = (f^{\mathrm{op}} \circ g^{\mathrm{op}}) \circ h^{\mathrm{op}} . $$
取两次反范畴会还原为$\mathcal{C}$：$(\mathcal{C}^{\mathrm{op}})^{\mathrm{op}} = \mathcal{C}$。

::: example ex:cat-opposite (反范畴的例子)
1. 预序$\le$的范畴的反范畴是反向序$\ge$的范畴。@fig:cat-opposite画出了$\mathsf{3}$和$\mathsf{3}^{\mathrm{op}}$。
2. $\mathsf{B}M$的反范畴是反幺半群$M^{\mathrm{op}}$的$\mathsf{B}$，其乘法为$a * b = ba$。对于群$G$，映射$g \mapsto g^{-1}$把$G^{\mathrm{op}}$与$G$对应起来，因为$(gh)^{-1} = h^{-1} g^{-1}$。
3. $\mathrm{Mat}_K$的反范畴把矩阵$A \colon m \to n$映到$A^{\mathrm{op}} \colon n \to m$。转置$A \mapsto A^{T}$也是从$n$到$m$的映射，并且$(BA)^T = A^T B^T$。所以$\mathrm{Mat}_K^{\mathrm{op}}$与$\mathrm{Mat}_K$具有相同的结构。
4. $\mathsf{Set}^{\mathrm{op}}$中的态射$X \to Y$是函数$Y \to X$。这个范畴与$\mathsf{Set}$的结构不同。第3章表明，$\mathsf{FinSet}^{\mathrm{op}}$与有限布尔代数范畴具有相同的结构：它把$X$映到它的幂集。
:::

::: figure fig:cat-opposite {fig=f6-cat-opposite width=0.85}
范畴$\mathsf{3}$及其反范畴。左图：$a \colon 0 \to 1$、$b \colon 1 \to 2$和$b \circ a$。右图：相同的对象，所有箭头都反向；先$b^{\mathrm{op}}$后$a^{\mathrm{op}}$的复合是$a^{\mathrm{op}} \circ b^{\mathrm{op}} = (b \circ a)^{\mathrm{op}}$。该程序验证了：把$\mathsf{3}$的所有箭头反向，得到的正是序$2 < 1 < 0$对应的范畴。
:::

## 对偶性

关于范畴的陈述是由对象、态射、源、目标、复合和恒等构成的陈述。它的*对偶陈述*是把每条箭头都反向得到的陈述：把源与目标互换，并把每个复合$g \circ f$换成$f \circ g$。例如：

| 命题 | 对偶命题 |
| --- | --- |
| $f$ 是单同态 | $f$ 是满同态 |
| $f$ 是分裂单同态 | $f$ 是分裂满同态 |
| $f$ 是同构 | $f$ 也是同构 |
| $r$是$m$的收缩 | $s$是$e$的截面 |
| 三角形 $h = g \circ f$ 交换 | 三角形 $h = f \circ g$ 交换 |

关于$\mathcal{C}^{\mathrm{op}}$中的态射$f^{\mathrm{op}}$的陈述$S$为真，当且仅当其对偶陈述关于$\mathcal{C}$中的$f$为真。例如，$f^{\mathrm{op}}$是$\mathcal{C}^{\mathrm{op}}$的单同态，当且仅当$f$是$\mathcal{C}$的满同态，因为$f^{\mathrm{op}} \circ g^{\mathrm{op}} = f^{\mathrm{op}} \circ h^{\mathrm{op}}$说明$g \circ f = h \circ f$。

::: theorem thm:cat-duality (对偶原理) {lean="none: the principle speaks about all statements in the language of categories, and Lean has no object for such statements, only the opposite category itself"}
若某个关于范畴的命题在每一个范畴中成立，则其对偶命题在每一个范畴中也成立。
:::

::: proof
设$S$在每个范畴中成立，$\mathcal{C}$是一个范畴。则$S$在$\mathcal{C}^{\mathrm{op}}$中成立。$\mathcal{C}^{\mathrm{op}}$中的命题正是$\mathcal{C}$中的对偶命题。所以$S$的对偶在$\mathcal{C}$中成立。
:::

这条规则就是**对偶原理**。只用到范畴公理的每个证明，因此都证明了两条定理。@thm:cat-split-iso在最后一行用到了它。@sec:cat-mono-epi中“分裂单同态是单同态”以及“若$m' \circ m$是单同态，则$m$也是单同态”这些事实，都有关于满同态的对偶命题，无需重新证明。第5章中，极限的对偶是余极限；第6章中，左伴随的对偶是右伴随。

该原理只适用于在所有范畴中都成立的命题。“$\mathsf{Set}$的每个满同态都可分裂”是关于一个具体范畴的命题，而其反例映射$\varnothing \to \{0\}$表明，它的对偶命题“$\mathsf{Set}$的每个单同态都可分裂”不成立。

## 两个范畴的积

::: definition def:cat-product-category (积范畴)
设$\mathcal{C}$和$\mathcal{D}$为两类。**积类**$\mathcal{C} \times \mathcal{D}$以$(X, Y)$与$X$在$\mathcal{C}$和$Y$在$\mathcal{D}$的对作为对象，以$(f, g)$与$f \colon X \to X'$在$\mathcal{C}$和$g \colon Y \to Y'$在$\mathcal{D}$的对作为态射$(X, Y) \to (X', Y')$。合成与恒等态射分别在每一坐标中进行：$(f', g') \circ (f, g) = (f' \circ f, g' \circ g)$和$1_{(X, Y)} = (1_X, 1_Y)$。
:::

::: lean def:cat-product-category
:::

::: example ex:cat-product-category (积范畴)
1. 对于预序关系$P$和$Q$，积$P \times Q$是具有$(p, q) \le (p', q')$的预序范畴，当且仅当$p \le p'$和$q \le q'$。
2. $\mathsf{2} \times \mathsf{2}$有四个对象，即$(0, 0)$、$(0, 1)$、$(1, 0)$和$(1, 1)$，以及$9$个态射。它是一个交换方块：从$(0, 0)$到$(1, 1)$的两条路径给出同一个态射。所以，范畴$\mathcal{C}$中的一个交换方块是$\mathsf{2} \times \mathsf{2}$在$\mathcal{C}$中的一幅图。
3. 对于群$G$和$H$，有$\mathsf{B}G \times \mathsf{B}H$是$\mathsf{B}(G \times H)$。
4. $\mathsf{Grp} \times \mathsf{Set}$的一个态射由一个同态和一个函数组成。第二章用这样的乘积来表示二元映射，例如把$(G, S) \mapsto$$S \to G$的映射集合。
:::

## 切片范畴

以$X$为索引的集合族是一个集合$A$，配有一个映射$p \colon A \to X$：索引为$x$的成员是纤维$p^{-1}(x)$。集合族之间的映射必须保持索引。切片范畴把这一点用箭头来表示。

::: definition def:cat-slice (切片范畴)
设 $X$ 是范畴 $\mathcal{C}$ 中的一个对象。**截面范畴** $\mathcal{C}/X$ 的对象是 $\mathcal{C}$ 中的态射 $p \colon A \to X$。从 $p \colon A \to X$ 到 $q \colon B \to X$ 的态射是 $\mathcal{C}$ 中具有 $q \circ f = p$ 的态射 $f \colon A \to B$。复合和恒等态射来自 $\mathcal{C}$。
:::

::: lean def:cat-slice
:::

条件$q \circ f = p$表示三角形可交换（@fig:cat-slice，图(a)）。如果$f$和$f'$是$\mathcal{C}/X$中的态射，分别从$p$到$q$和从$q$到$r$，那么$r \circ (f' \circ f) = (r \circ f') \circ f = q \circ f = p$，所以复合仍是$\mathcal{C}/X$中的态射。

::: example ex:cat-slice (切片范畴)
1. $\mathsf{Set}/X$是按$X$索引的集合族的范畴。从$p$到$q$的态射$f$将每个$x$的纤维$p^{-1}(x)$映射到对应的纤维$q^{-1}(x)$。
2. $\mathsf{Top}/X$是以$X$为底的空间范畴。@fig:cat-slice展示了$\mathbb{R}$作为底空间时的情形，底为圆$S^1$，映射为$t \mapsto e^{2\pi i t}$；也展示了$S^1$作为它自己底空间的情形，所得空间也以它为底，映射为$z \mapsto z^2$。映射$t \mapsto e^{\pi i t}$是它们之间的态射，因为$(e^{\pi i t})^2 = e^{2 \pi i t}$。覆盖空间就在这个范畴中。
3. 对于一个偏序集$P$和一个元素$x$，切片$P/x$是元素的范畴$y \le x$，其顺序为$P$。最多只有一个箭头$y \to x$，因此$P/x$中的对象是位于$x$之下的元素。
4. 对于域$K$，切片$\mathsf{CRing}/K$的对象是配有到$K$的同态的环。由（A4，@prop:pring-universal），同态$\mathbb{Z}[t] \to K$相当于选取$K$中的一个元素。
:::

::: figure fig:cat-slice {fig=f6-cat-slice width=1}
切片范畴。 (a) 从 $p \colon A \to X$ 到 $q \colon B \to X$ 的态射 $f$ 是带有 $q \circ f = p$ 的箭头。 (b) 由 $t \mapsto e^{2 \pi i t}$ 给出的直线作为圆上的空间，画成螺旋线覆盖圆。 (c) 由 $z \mapsto z^2$ 给出的圆在自身上的结构。映射 $f(t) = e^{\pi i t}$ 是从 (b) 到 (c) 的态射。程序在许多点上检查 $(e^{\pi i t})^2 = e^{2 \pi i t}$。
:::

切片范畴具有对象 $1_X \colon X \to X$，每个对象 $p \colon A \to X$ 恰好有一个到它的态射，即 $p$ 本身。第五章将这样的对象称为终对象。

## 子范畴

::: definition def:cat-subcategory (子范畴与满子范畴)
范畴$\mathcal{C}$的一个**子范畴**$\mathcal{D}$由$\mathcal{C}$的一类对象，以及每两个对象之间的一个子集$\mathcal{D}(X, Y) \subseteq \mathcal{C}(X, Y)$组成。这些必须满足一个条件：$\mathcal{D}$包含自身对象的恒等态射，以及其可复合态射的复合。当对$\mathcal{D}$的所有对象$X$和$Y$都有$\mathcal{D}(X, Y) = \mathcal{C}(X, Y)$时，它是**满子范畴**。
:::

::: lean def:cat-subcategory
:::

一个子范畴是一个范畴，其合成与$\mathcal{C}$相同。满子范畴仅由它的对象决定。

::: example ex:cat-subcategories (子范畴)
1. $\mathsf{Ab}$是$\mathsf{Grp}$的满子范畴，因为阿贝尔群的同态也是群的同态。$\mathsf{CRing}$是$\mathsf{Ring}$的满子范畴，$\mathsf{Grp}$是$\mathsf{Mon}$的满子范畴。
2. $\mathsf{Haus}$是$\mathsf{Top}$的满子范畴；$\mathsf{FinSet}$（即有限集及其之间所有函数构成的范畴）是$\mathsf{Set}$的满子范畴。
3. 集合与单射函数构成$\mathsf{Set}$的一个子范畴，且不是满的。
4. 一个范畴的核心，即它的对象及其同构，构成一个子范畴。该子范畴不是满的，除非该范畴是广群。
5. $\mathsf{Grp}$不是$\mathsf{Set}$的子范畴。群是带有乘法的集合，而不是集合。第二章通过一个忽略乘法的函子将它们联系起来。
:::

::: pitfall pit:cat-mono-in-subcategory (答案取决于所在的范畴)
子范畴$\mathcal{D}$中的态射可以是$\mathcal{D}$中的满态射（epimorphism），却不是$\mathcal{C}$中的满态射，因为$\mathcal{D}$中需要检验的数对$g$、$h$更少。包含映射$\mathbb{Q} \to \mathbb{R}$是$\mathsf{Haus}$的满态射，但不是$\mathsf{Top}$的满态射。同样地，$\mathcal{C}$中$\mathcal{D}$的对象之间的同构不一定属于$\mathcal{D}$，除非$\mathcal{D}$是满的。说一个态射是单态射、满态射还是同构时，总要指明所在的范畴。
:::

::: check chk:cat-constructions
1. “$g \circ f$是单态射，所以$f$是单态射”的对偶命题是什么？
2. $\mathsf{2} \times \mathsf{3}$有多少个态射？
3. 在$12$的因子的范畴中，列出$6$上方的切片的对象。
:::

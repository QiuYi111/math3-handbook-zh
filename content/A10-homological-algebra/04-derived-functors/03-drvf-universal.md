---
title: 泛δ函子
---

## 带长正合序列的理论

@sec:drvf-opening中的群$T^1(A)$来自一个公式，而不变量$R^1$来自单射分解。两者都取走了丢失的元素。要比较它们，我们利用它们的共同点：长正合序列。

::: definition def:drvf-delta-functor (Δ函子) {lean="none: Mathlib has no delta functors and their universality"}
从$\mathcal{A}$到$\mathcal{B}$的**δ函子**$T$，由加性函子$T^i\colon \mathcal{A} \to \mathcal{B}$（$i \geq 0$）以及对每个$i$和每个短正合序列$0 \to A \to B \to C \to 0$的态射$\delta\colon T^i(C) \to T^{i+1}(A)$组成，使得：

1. 序列$0 \to T^0(A) \to T^0(B) \to T^0(C) \xrightarrow{\delta} T^1(A) \to T^1(B) \to \cdots$正合；
2. 对短正合序列的每个态射，含有$\delta$的方块都交换。

δ函子的态射$T \to S$是一族自然变换$f^i\colon T^i \to S^i$，它们与每个$\delta$交换。δ函子$T$称为*泛*的，如果对每个δ函子$S$，每个自然变换$T^0 \to S^0$都恰好唯一地延拓为态射$T \to S$。
:::

所以$T^0$是左正合的。如果两个泛δ函子有同构的函子$T^0$，那么它们同构，且恰好有一个同构延拓给定的同构。由@thm:drvf-long-exact知，函子$R^iF$构成一个δ函子。我们要证明它是泛的，并为其他δ函子找一个判别法。

::: definition def:drvf-effaceable (可消去函子) {lean="none: the definition uses delta functors and their universality, which Mathlib does not have"}
加性函子$T\colon \mathcal{A} \to \mathcal{B}$称为**可消函子**，如果对每个对象$A$，都存在单射$u\colon A \to B$，使得$T(u) = 0$。
:::

这个名字是说，$T(A)$中每个元素都在一个更大的对象中被消掉。如果对每个单射对象$I$都有$T(I) = 0$，且$\mathcal{A}$具有足够多的单射对象，那么$T$是可消的。所以每个满足$i > 0$的$R^iF$都是可消的。

::: theorem thm:drvf-universal (可消δ函子是泛的) {lean="none: the statement uses delta functors and their universality, which Mathlib does not have"}
设$T$是从$\mathcal{A}$到$\mathcal{B}$的δ函子。如果对每个$i > 0$，$T^i$都是可消的，那么$T$是泛的。
:::

::: proof
设$S$是δ函子，并给定自然变换$f^0, \dots, f^i$，它们与$\delta$交换到次数$i$为止。我们证明恰好有一个$f^{i+1}$延拓它们。

*定义。* 设$u\colon A \to B$是满足$T^{i+1}(u) = 0$的单射，并设$C$是它的余核。下列各行的
$$ \begin{array}{ccccccc} T^i(B) & \to & T^i(C) & \xrightarrow{\delta_u} & T^{i+1}(A) & \to & 0 \\ \downarrow f^i & & \downarrow f^i & & & & \\ S^i(B) & \to & S^i(C) & \xrightarrow{\delta_u} & S^{i+1}(A) & & \end{array} $$
正合。复合$T^i(B) \to T^i(C) \to S^i(C) \to S^{i+1}(A)$是$0$。所以恰好有一个$g_u\colon T^{i+1}(A) \to S^{i+1}(A)$满足$g_u \delta_u = \delta_u f^i$。这是$f^{i+1}$在$A$处唯一可能的值，如@fig:drvf-universal所示。

*自然性。* 设$a\colon A \to A'$，并设$u\colon A \to B$和$u'\colon A' \to B'$是满足$T^{i+1}(u) = 0$和$T^{i+1}(u') = 0$的单射。令$w = (u, u'a)\colon A \to B \oplus B'$。那么$w$是单射，且$T^{i+1}(w) = 0$。投影$B \oplus B' \to B$给出从$w$的短正合序列到$u$的短正合序列的态射，它在$A$上是$1_A$。到$B'$的投影给出到$u'$的序列的态射，它在$A$上是$a$。设$c'\colon C_w \to C_{u'}$是它在余核上的部分。所有含有$\delta$的方块都交换，且$f^i$是自然的，所以
$$ g_{u'}\, T^{i+1}(a)\, \delta_w = g_{u'}\, \delta_{u'} T^i(c') = \delta_{u'} f^i T^i(c') = \delta_{u'} S^i(c') f^i = S^{i+1}(a)\, \delta_w f^i = S^{i+1}(a)\, g_w\, \delta_w . $$
由于$\delta_w$是满射，故$g_{u'} T^{i+1}(a) = S^{i+1}(a) g_w$成立。用$u$和$1_A$代替$u'$和$a$做同样的计算，得到$g_u = g_w$。所以$g_{u'} T^{i+1}(a) = S^{i+1}(a) g_u$成立。对于$a = 1_A$，这说明$g_u$不依赖于$u$，我们称它为$f^{i+1}$。一般地，这说明$f^{i+1}$是自然的。

*每个序列。* 设$0 \to A \xrightarrow{u_0} B_0 \to C_0 \to 0$正合。选取满足$T^{i+1}(v) = 0$的单射$v\colon B_0 \to B$，并令$u = v u_0$。那么$T^{i+1}(u) = 0$，且$v$给出从给定序列到$u$的序列的态射，在$A$上是$1_A$，在余核上是某个$c\colon C_0 \to C$。所以$f^{i+1} \delta_{u_0} = f^{i+1} \delta_u T^i(c) = \delta_u f^i T^i(c) = \delta_u S^i(c) f^i = \delta_{u_0} f^i$。
:::

::: figure fig:drvf-universal {fig=a10-drvf-universal width=0.95}
证明的一步。上面一行正合，且以$0$结束，因为$T^{i+1}(u) = 0$。所以$T^{i+1}(A)$中的一个类来自$T^i(C)$，其中$f^i$已知，而彩色箭头是确定的。
:::

::: corollary cor:drvf-universal (按性质刻画导出函子) {lean="none: the statement uses delta functors and their universality, which Mathlib does not have"}
设$\mathcal{A}$具有足够多的单射对象，且$F\colon \mathcal{A} \to \mathcal{B}$是左正合的。函子$R^iF$连同态射$\delta$构成一个泛δ函子。若δ函子$T$满足$T^0 \cong F$，且对所有$i > 0$，$T^i$都可消，则它与它同构，且恰好有一个同构延拓$T^0 \cong F$。
:::

::: proof
由@thm:drvf-universal知，这两个δ函子都是泛的。所以同构$T^0 \cong F$及其逆都延拓为态射，它们的复合延拓恒等态射。由唯一性，这些复合就是恒等态射。
:::

简而言之，两个δ函子若在度$0$处一致，且在正度上均可消去，则二者一致。这是识别来自其他来源的导函子的方法。

::: example ex:drvf-c2 (不变量函子的导出函子)
设$T^i(A)$为复形@eq:drvf-c2-complex的上同调。域$\mathbb{Z}[C_2]$上模的短正合序列给出这些复形的短正合序列，因此由@thm:lexh-long-exact可知$T$是一个δ函子，且$T^0(A) = A^{C_2}$。

它是可消去的。对阿贝尔群$M$，令$E(M) = M^2$，其中$s$交换两个坐标。在$E(M)$上，映射$s - 1$为$(x, y) \mapsto (y - x, x - y)$，而映射$s + 1$为$(x, y) \mapsto (x + y, x + y)$。$s + 1$的核与$s - 1$的像都是$(-z, z)$群。$s - 1$的核与$s + 1$的像都是$(z, z)$群。因此对$i > 0$有$T^i(E(M)) = 0$。而$A \to E(A)$（$a \mapsto (a, sa)$）是模的单态射。

因此$T^i$是求不变量的第$i$阶导函子。对$\mathbb{Z}^-$，复形为$\mathbb{Z} \xrightarrow{-2} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{-2} \cdots$。偶数阶的上同调是$0$，奇数阶是$\mathbb{Z}/2$。第六章把这些群称为$H^i(C_2, \mathbb{Z}^-)$，并对任意群做同样的处理。
:::

该定理比较两个函子，也构造自然变换。若$S$是任意δ函子，且$F \to S^0$是自然变换，则它能以唯一方式延拓到所有$R^iF \to S^i$。@sec:drvf-sheaf借此把上同调类从一个空间搬到另一个空间。

左导函子有一个对偶概念。形如$\delta$的态射从$T_{i+1}(C)$指向$T_i(A)$，当每个对象$A$都有一个满射$P \to A$将其映射到$0$时，该函子称为*可消去的*。

::: check chk:drvf-universal
1. 设$F$是精确的。哪些满足$T^0 = F$的δ函子$T$，对所有$i > 0$都有可消去的函子$T^i$？
2. 在@ex:drvf-c2中，$\mathbb{Z}$上的具有平凡作用的导函子是什么？
3. 在证明@thm:drvf-universal时，哪里用到了$S$的正合性？
:::

---
title: 左伴随何时存在？
---

一个右伴随函子保持极限（@thm:adj-preserves-limits）。本节展示两个保持所有极限且没有左伴随的函子。在这两个例子中，障碍在于大小问题。本节随后将这个问题转化为关于初始对象的问题。

## 序数

序数构成一个范畴 $\mathsf{Ord}$，当 $\alpha \le \beta$ 时，它是一个仅有一个态射 $\alpha \to \beta$ 的前序。这实际上是 @def:cat-preorder，只不过将集合替换为类。其对象构成一个真类，但每个同态集合至多包含一个元素，因此 $\mathsf{Ord}$ 是局部小的。在反范畴 $\mathsf{Ord}^{\mathrm{op}}$ 中，当 $\beta \le \alpha$ 时，也只有一个态射 $\alpha \to \beta$。

一个预序中的图的锥是位于该图所有对象之下的一个对象，因为其所有三角都成立。因此，预序中的极限是该图对象的最大的下界。在$\mathsf{Ord}^{\mathrm{op}}$中，最大的下界是$\mathsf{Ord}$中的最小上界。每一个ordinal的集合$S$都有最小上界$\bigcup S$，这是一个ordinal。所以$\mathsf{Ord}^{\mathrm{op}}$是完备的。空图的极限是$0$，即$\mathsf{Ord}^{\mathrm{op}}$的终对象。

设$\mathbf{1}$为只有一个对象$\ast$和一个态射的范畴，设$G \colon \mathsf{Ord}^{\mathrm{op}} \to \mathbf{1}$为唯一的函子。在$\mathbf{1}$中的每一个锥都是极限锥，因为任意两个对象之间都存在一个态射。因此$G$保持所有极限。

一个左伴随$F$ of $G$ 会为每个序数$\alpha$给出一个双射$\mathsf{Ord}^{\mathrm{op}}(F(\ast), \alpha) \cong \mathbf{1}(\ast, \ast)$。因此$F(\ast)$会到每个对象恰好有一个态射，并且它是$\mathsf{Ord}^{\mathrm{op}}$的初始对象。这是一个序数$\gamma$，对所有序数$\alpha$满足$\alpha \le \gamma$。这样的$\gamma$不存在，因为$\gamma < \gamma + 1$。这就是布尔利-福尔蒂（@thm:wo-burali-forti）的论证。所以$G$没有左伴随。@fig:aft-question展示了有限截断，每个截断都有一个初始对象。

问题是：$\mathsf{Ord}^{\mathrm{op}}$中的所有图示的极限都以集合为索引，但初始对象将是所有对象的图示的极限，这是一个真类。伴随函子定理增加了条件，将这种极限转化为一个集合上的极限。

## 完备布尔代数

一个完备布尔代数是其中每个子集都有最小上界和最大下界的布尔代数。一个完备同态是保持所有最小上界和所有最大下界的布尔代数同态。这些构成一个范畴$\mathsf{CBA}$，并有一个遗忘函子$U \colon \mathsf{CBA} \to \mathsf{Set}$。

范畴$\mathsf{CBA}$是完备的，且$U$保持极限。一族完备布尔代数的乘积是乘积集合，其运算在各个坐标上取值。两个完备同态$f, g \colon A \to B$的相等化是集合$\{ a \in A : f(a) = g(a) \}$。它关于补运算和所有上确界、下确界封闭，因为$f$和$g$保持这些运算。因此它是一个完备布尔代数，且包含关系是$\mathsf{CBA}$中的相等化。由@thm:lim-products-equalizers可知，所有极限都存在，且$U$保持这些极限，因为它保持乘积和相等化。

$A$的一个完备子代数是闭合于补运算以及在$A$中所有上确界和下确界的子集。完备子代数的交集仍是完备子代数，因此每个子集$T$属于$A$的至少一个，即由$T$生成的完备子代数。以下定理由Gaifman和Hales于1964年证明[@gaifman1964; @hales1964]。其证明较长，我们不给出证明。

::: theorem thm:aft-gaifman-hales (Gaifman 与 Hales) {lean="none: Mathlib has no free complete Boolean algebras and no theorem of Gaifman and Hales"}
对于每一个基数$\kappa$，都存在一个包含超过$\kappa$个元素的完备布尔代数$B$，它由一个可数集生成，作为完备布尔代数。
:::

所以$U$没有左伴随。假设$F \dashv U$，并设$\eta \colon \mathbb{N} \to U(F(\mathbb{N}))$是$\mathbb{N}$处的单位。设$\kappa = |F(\mathbb{N})|$，并设$B$如@thm:aft-gaifman-hales中所述，由$b_0, b_1, \dots$生成。映射$n \mapsto b_n$是某个完备同态$h \colon F(\mathbb{N}) \to B$的$U(h) \circ \eta$。$h$的像是$B$的一个完备子代数，因为$h$保持补元以及所有最小上界和最大下界。它包含每个$b_n$，因此它就是整个$B$的子代数。于是$|B| \le \kappa$，矛盾。

在序数中，缺失的对象是最大序数。这里的问题不同：由可数集生成的代数，其大小没有上界。一个在$\mathbb{N}$上的自由对象必须能满射到所有这些代数上。

## 左伴随作为初始对象

这些例子提示了应如何寻找。由@thm:adj-universal-arrows可知，一个函子$G \colon \mathcal{D} \to \mathcal{C}$有左伴随，当且仅当$\mathcal{C}$中的每个对象$X$都有一个到$G$的万有箭头$(A, \eta)$。由@def:adj-universal-arrow可知，这是一条态射$\eta \colon X \to G(A)$，每个$f \colon X \to G(Y)$都恰好以一种方式通过它分解。因此，万有箭头是某个范畴的初始对象，这个范畴的对象是所有形如$X \to G(Y)$的态射。@sec:aft-general称这个范畴为$X$关于$G$的逗号范畴。

所以问题变为：一个范畴何时有初始对象？初始对象是该范畴恒等函子的极限（@exr:aft-initial-limit）。当范畴完备且小时，这个极限存在。但@sec:aft-initial表明，小的完备范畴是前序，所以这种情况很少见。有用的条件是：有一个对象集合，它能起到所有对象的作用。在$\mathsf{Ord}^{\mathrm{op}}$和$\mathsf{CBA}$中，不存在这样的集合。

::: check chk:aft-question
1. 设$S = \{2, 5, \omega\}$是$\mathsf{Ord}^{\mathrm{op}}$中的一个图，其中只有恒等态射，没有其他态射。$S$的极限是什么？它的各条投影又是什么？
2. 在$\mathsf{Ord}^{\mathrm{op}}$的截断$\{0, 1, \dots, n\}$中，哪个对象是初始对象，哪个是终端对象？
3. 设$f \colon A \to B$是两个完备布尔代数之间的完备同态。为何$f$在$B$中的像对所有最小上界封闭？
:::

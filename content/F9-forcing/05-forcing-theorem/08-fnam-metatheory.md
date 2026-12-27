---
title: 强迫论证证明了什么
---

假设你找到一个偏序集，使得$M[G]$总是包含一个由$\aleph_2$个实数组成的集合。你的证明以“设$M$是ZFC的可数传递模型”开头。但若ZFC一致，ZFC就不能证明这样的模型存在（@prop:absm-no-model）。你究竟证明了什么？

## 从模型到一致性

看一个可能的矛盾。如果ZFC加上CH的否定不一致，那么就存在$\bot$的证明。它是有限的文本，只用到有限多条公理，比如说20条。因此，我们需要一个扩张$M[G]$，使这20条公理和$\neg$CH在其中为真。@thm:fnam-zfc的第2部分给出了一个有限的列表$\Lambda$，它足以满足$M$，而对于有限列表，存在模型。

::: theorem thm:fnam-consistency (强迫与一致性)
设$\psi$是集合论的一个语句。假设存在一个ZFC公理的有限列表$\Lambda_0$，使得ZFC能证明：

> 对每个$\Lambda_0$的可数传递模型$M$，都存在一个强迫偏序集$\mathbb{P} \in M$，以及一个在$\mathbb{P}$上关于$M$的脱殊滤子$G$，使得$\psi$在$M[G]$中为真。

若ZFC一致，则加上公理$\psi$的ZFC也一致。

假设成立，当且仅当ZFC证明了“存在一个强迫偏序集$\mathbb{P}$，满足$\mathbb{1} \Vdash^* \psi$”。
:::

::: proof
假设从ZFC和$\psi$可以推出矛盾。设$\Delta$是这个证明中用到的ZFC公理的有限列表。@thm:fnam-zfc的第2部分给出了适合$\Delta$的有限列表$\Lambda_1$。设$\Lambda$为$\Lambda_0$与$\Lambda_1$的并。

现在我们在ZFC中论证。由@thm:absm-ctm可知，存在$\Lambda$的可数传递模型$M$。由假设，存在$\mathbb{P}$和$G$，使得$\psi$在$M[G]$中为真。由$\Lambda_1$的选取，$\Delta$中的所有语句在$M[G]$中为真。于是我们得到一个非空集合，在其中$\Delta$和$\psi$为真。逻辑规则把在集合中为真的语句推出在集合中为真的语句。我们逐步跟随给定的证明，得到$\bot$在$M[G]$中为真。这是荒谬的。所以ZFC证明了矛盾。

对于最后一个断言，设$\Lambda_0$包含证明该语句所用的公理，以及$\psi$的强迫定理证明在$M$中所用的公理。若$M$是$\Lambda_0$的可数传递模型，则存在一个$\mathbb{P} \in M$，使得$\mathbb{1} \Vdash^* \psi$在$M$中为真。取一个脱殊滤子$G$。由@lem:fnam-star-truth可知，$\psi$在$M[G]$中为真。
:::

这个证明用了什么？它把一个理论的矛盾证明转化为另一个理论的矛盾证明。每一步都是对有限文本的有限操作。因此，该定理是关于有限证明的陈述，一个弱的有限对象理论就能证明它。它不需要ZFC的模型，本章中“ZFC的可数传递模型”的说法只是一种简写，正如第1.7节所说。

基础理论可以比ZFC更强大。设$\chi$是一个语句，例如关于大基数的语句。如果ZFC加上$\chi$能证明这个假设（针对满足ZFC的有限公理列表加上$\chi$的模型），那么ZFC加上$\chi$的一致性推出ZFC加上$\psi$的一致性。证明相同。

## 哪些陈述保持不变

$M$和$M[G]$是传递的，且$M \subseteq M[G]$。因此第一章告诉了我们什么不能改变。表中$x$和$\alpha$都在$M$中。

| 命题 | 从$M$到$M[G]$ | 从$M[G]$到$M$ |
|---|---|---|
| $\Delta_0$ 关于 $x$ 的陈述 | 是 | 是 |
| $\alpha$ 是序数，$\alpha = \omega$ | 是 | 是 |
| $x$可数 | 是 | 否 |
| $\alpha$ 是基数 | 否 | 是 |
| CH | 不 | 不 |

*可数性。* $x$与$\omega$之间在$M$中的双射，在$M[G]$中仍然存在。但$M[G]$可能有新的双射。设$\mathbb{P} = \operatorname{Fn}(\omega, \omega_1^M)$。由@prop:fpos-generic-function，脱殊滤子给出从$\omega$到$\omega_1^M$上的映射。所以$M$称为$\omega_1$的序数在$M[G]$中可数，在那里不再是基数。

*基数。* 如果$M$中的一个映射表明$\alpha$不是基数，那么同一个映射在$M[G]$中。所以$M[G]$的基数至多与$M$的基数一样多。

*CH。* 两个“否”都来自第六章。第6.4节在一个扩张中使CH为假，第6.6节使它为真。

::: pitfall
“$M[G]$与$M$有相同的序数”并不意味着它们有相同的基数。在强迫论证中，$\aleph_1$和$2^{\aleph_0}$必须在某个模型中理解。若有疑问，就写$\omega_1^M$或$\omega_1^{M[G]}$。
:::

## 布尔值

强迫语言的一个语句$\varphi$可能被某些条件强迫，而不被另一些条件强迫。把所有这些条件合在一起，就得到一个对象。

::: definition def:fnam-boolean-value (布尔值)
设$\mathbb{B} = \operatorname{RO}(\mathbb{P})$，在$M$中计算。强迫语言中一个语句$\varphi$的**布尔值**（其名称在$M^{\mathbb{P}}$中）是
$$ \lVert \varphi \rVert = \{p \in \mathbb{P} : p \Vdash \varphi\} . $$
:::

由@cor:fnam-rules，集合$U = \lVert \varphi \rVert$是开集，并且若$U$在$p$下方稠密，则$p \in U$。所以$U = \neg \neg U$，而$\lVert \varphi \rVert$是正则开集，即$\mathbb{B}$的元素。回顾@thm:fpos-completion中映入完备化的映射$e: \mathbb{P} \to \mathbb{B}$。这里$\neg U = \{q : q \perp u \text{ for all } u \in U\}$。

::: proposition prop:fnam-boolean-rules (布尔值的规则)
设$\varphi$和$\psi$是强迫语言中的语句。

1. $e(p) \le \lVert \varphi \rVert$当且仅当$p \Vdash \varphi$。
2. $\lVert \neg \varphi \rVert = \neg \lVert \varphi \rVert$，$\lVert \varphi \wedge \psi \rVert = \lVert \varphi \rVert \wedge \lVert \psi \rVert$和$\lVert \varphi \vee \psi \rVert = \lVert \varphi \rVert \vee \lVert \psi \rVert$。
3. $\lVert \forall x\, \varphi(x) \rVert = \bigwedge_\tau \lVert \varphi(\tau) \rVert$，以及$\lVert \exists x\, \varphi(x) \rVert = \bigvee_\tau \lVert \varphi(\tau) \rVert$，其中$\tau$遍历$M^{\mathbb{P}}$。
4. 如果$G$在$\mathbb{P}$上关于$M$是脱殊的，那么$\varphi$在$M[G]$中为真，当且仅当$G \cap \lVert \varphi \rVert \ne \emptyset$。
:::

::: proof
*第1部分。* 集合$\lVert \varphi \rVert$是正则开集。所以它包含$e(p) = \neg \neg \mathord{\downarrow} p$当且仅当它包含$\mathord{\downarrow} p$，而这正意味着$p \Vdash \varphi$。

*第2和第3部分。* 由@cor:fnam-rules，$p \Vdash \neg \varphi$当且仅当没有$q \le p$在$\lVert \varphi \rVert$中。由于$\lVert \varphi \rVert$是开集，这说明$p$与它的所有成员都不相容。在$\mathbb{B}$中，交就是交集，所以$\wedge$和$\forall$的规则就是@lem:fnam-forces-rules的规则。一族正则开集的并是并集的$\neg \neg$，即所有使该并集在$p$下方稠密的$p$组成的集合。这就是$\vee$和$\exists$的规则。集合$\lVert \varphi(\tau) \rVert$在$M$中构成一个集合，因为它们是$\mathbb{B}$的元素。

*第4部分。* 这就是@thm:fnam-truth。
:::

对于$\mathbb{P} = \{\mathbb{1}, a, b\}$，代数$\mathbb{B}$有四个元素$\emptyset$、$\{a\}$、$\{b\}$和$\mathbb{P}$。名称$\tau = \{(\emptyset, a)\}$的值是$\lVert \tau = \check{0} \rVert = \{b\}$和$\lVert \tau = \check{1} \rVert = \{a\}$。两者的并是$\mathbb{P}$，尽管除了$a$和$b$之外，没有条件决定这两个等式中的哪一个成立。

所以“$\varphi$被$p$强迫”是代数中的一个不等式，每个语句在$\mathbb{B}$中都有一个真值。介于$0$和$1$之间的值属于$\mathbb{1}$无法判定的语句。

## 在宇宙上进行强迫

书上常写“设$G$关于$\mathbf{V}$是脱殊的”。如果$\mathbb{P}$的每个条件都有两个不相容的扩张，那么这样的滤子不存在：集合$\mathbb{P} \setminus G$是稠密的（见@prop:fpos-not-in-model的证明）。但关系$\Vdash^*$和布尔值在$\mathbf{V}$中是有意义的。它们只谈论名称和条件。

::: proposition prop:fnam-universe (在宇宙上进行强迫)
对于 ZFC 的每一个公理 $\sigma$，ZFC 证明：$\mathbb{1} \Vdash^* \sigma$对每一个forcing偏序集 $\mathbb{P}$成立。如果 $\mathbb{1} \Vdash^* \varphi$ 和 $\psi$ 由 $\varphi$ 通过逻辑推导得出，那么 $\mathbb{1} \Vdash^* \psi$。
:::

::: proof
假设对于某个偏序集，$\mathbb{1} \Vdash^* \sigma$不成立。由@lem:fnam-star-rules的第3部分可知，存在一个条件$p$满足$p \Vdash^* \neg \sigma$。因此，“存在$\mathbb{P}$和$p \in \mathbb{P}$满足$p \Vdash^* \neg \sigma$”这一命题为真。由@cor:absm-ctm-parameters可知，该命题在任意我们希望的长度的有限列表所描述的可数传递模型$M$中为真。取这样的$\mathbb{P}, p \in M$以及一个具有$p \in G$的通用滤子$G$。那么$\sigma$在$M[G]$中为假，与@thm:fnam-zfc的第2部分矛盾。第二个命题的证明类似：否则将存在一个模型$M[G]$满足$\varphi$和$\neg \psi$。
:::

所以“设$G$在$\mathbf{V}$上为通用的，并在$\mathbf{V}[G]$中工作”可以理解为关于$\Vdash^*$的证明。该证明中的每句话都由$\mathbb{1}$所强制，或由文本在$G$中所设定的条件所决定。第12.4节构建了属于这种解读的具有布尔值的名称模型。在本卷中我们继续使用可数模型，因为在可数模型中，滤子是一个你可以持有的集合。

::: check chk:fnam-metatheory
1. 一个学生说：“强迫法表明，ZFC 无法证明连续统假设（CH），但这是在假设存在一个可数的传递模型的情况下。” 你如何回答？
2. “$x$ 是有限的”在 $M$ 和 $M[G]$ 中是一样的吗？“$x$ 是 $\omega$ 的所有子集的集合”吗？
3. 对于$\operatorname{Fn}(\omega, 2)$，描述集合$\lVert \check{0} \in \dot{c} \rVert$及其在$\mathbb{B}$中的补集。
4. 假设$\mathbb{1}$既不导致$\varphi$，也不导致$\neg \varphi$。你对$\lVert \varphi \rVert$知道什么？
:::

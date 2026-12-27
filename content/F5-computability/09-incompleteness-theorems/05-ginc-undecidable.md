---
title: 不可判定理论
---

@thm:ginc-undecidable讨论的是包含$\mathsf{Q}$的理论。本节把不可判定性推进得更远：推广到仅仅与$\mathsf{Q}$相容的理论，并通过解释推广到整数和有理数。

::: definition def:ginc-essentially-undecidable (不可判定理论) {lean="none: Mathlib has no proof system for first order logic"}
一个理论$T$被称为**不可判定**，当它的定理集合是不可判定的。一个一致的理论$T$被称为**本质上不可判定**，当同一语言中的每一个一致的理论$T' \supseteq T$都是不可判定的。
:::

::: proposition prop:ginc-q-essentially ($\mathsf{Q}$本质上是不可判定的) {lean="none: Mathlib has no proof system for first order logic"}
$\mathsf{Q}$是本质不可判定的。此外，$\mathcal{L}_A$中每个满足$T \cup \mathsf{Q}$一致的理论$T$都是不可判定的。特别地，$\mathcal{L}_A$的永真句子集合是不可判定的。
:::

::: proof
第一个断言是@thm:ginc-undecidable的第1部分。对于第二个，令$\bigwedge \mathsf{Q}$为$\mathsf{Q}$的八条公理的合取。那么$T \cup \mathsf{Q} \vdash \sigma$当且仅当$T \vdash \bigwedge \mathsf{Q} \to \sigma$。如果$T$是可判定的，那么$T \cup \mathsf{Q}$也是可判定的，它是相容的并且包含$\mathsf{Q}$。对于最后一个断言，取$T = \emptyset$。
:::

最后一个结论是语言$\mathcal{L}_A$上的丘奇定理（@thm:rice-church）。第7章用图灵机的运行把它证明了，而这里则像@cor:inc-church那样从算术推出它。这个证明需要$\mathsf{Q}$是有限的。它同样涵盖$\mathsf{PA}$，因为与$\mathsf{PA}$一致的理论也与$\mathsf{Q}$一致。

## 解释

$\mathfrak{N}$在结构$\mathfrak{A}$中的解释（@def:dfn-interpretation）把$\mathcal{L}_A$中的每个句子$\sigma$翻译成关于$\mathfrak{A}$的句子$\sigma^*$，并且这个翻译是可计算的。@prop:dfn-interpretation-transfer说：$\mathfrak{N} \models \sigma$当且仅当$\mathfrak{A} \models \sigma^*$。

::: proposition prop:ginc-interpretation (解释保持不可判定性) {lean="none: Mathlib has no proof system for first order logic and no interpretations of one theory in another"}
设$\mathfrak{N}$在$\mathfrak{A}$中可解释。那么每个满足$\mathfrak{A} \models T$的理论$T$都不可判定。特别地，$\operatorname{Th}(\mathfrak{A})$不可判定。
:::

::: proof
设$\chi$是$\mathsf{Q}$的八个公理的翻译的合取。再加上这样的句子：它们说明，解释中的公式定义了一个论域、一个与其余公式相容的等价关系，以及函数。设$C$是由所有满足$T \vdash \chi \to \sigma^*$的$\sigma$组成的集合。如果$\mathsf{Q} \vdash \sigma$，那么$T$和$\chi$的每个模型$\mathfrak{M}$都解释$\mathsf{Q}$的一个模型，该模型满足$\sigma$，所以$\mathfrak{M} \models \sigma^*$。因此$\sigma \in C$。如果$\mathsf{Q} \vdash \neg \sigma$，那么$\mathfrak{N} \models \neg \sigma$，所以$\mathfrak{A} \models \chi \wedge \neg \sigma^*$；又因为$\mathfrak{A} \models T$，所以$\sigma \notin C$。如果$T$可判定，那么$C$也可判定，这与@thm:ginc-undecidable矛盾。
:::

由拉格朗日四平方和定理，自然数就是能写成$a^2 + b^2 + c^2 + e^2$的整数。所以公式$\exists a \, \exists b \, \exists c \, \exists e \, (x = a \cdot a + b \cdot b + c \cdot c + e \cdot e)$在$(\mathbb{Z}, +, \cdot)$中定义了$\mathbb{N}$。这个解释还需要不带参数的$0$、$S$和$<$（@def:dfn-interpretation）。这里$0$是满足$x + x = x$的$x$，$1$是单位，$S(x) = x + 1$，而$x < y$说的是$\exists a \, \exists b \, \exists c \, \exists e \, (y = x + 1 + a \cdot a + b \cdot b + c \cdot c + e \cdot e)$。该命题给出如下结论。

- $\operatorname{Th}(\mathbb{Z}, +, \cdot)$是不可判定的。
- 交换环的理论是不可判定的，因为$\mathbb{Z}$是它的一个模型。

::: proposition prop:ginc-robinson-q (J. 罗宾逊，已陈述) {lean="none: the book states this result without a proof"}
集合$\mathbb{Z}$在域$(\mathbb{Q}, +, \cdot)$中是可定义的。因此$\operatorname{Th}(\mathbb{Q}, +, \cdot)$以及域的理论是不可判定的[@robinson1949]。
:::

罗宾逊的公式用到$\mathbb{Q}$上二次型的算术，本章不证明它。@fig:ginc-interpretations汇集了本节的理论。

::: figure fig:ginc-interpretations {fig=f5-ginc-interpretations width=1.0}
不可判定理论和可判定理论。从$\mathfrak{B}$指向$\mathfrak{A}$的箭头表示$\mathfrak{B}$在$\mathfrak{A}$中可解释，并且不可判定性沿着箭头传递。$\mathfrak{N}$通过四平方和位于$\mathbb{Z}$；$\mathbb{Z}$通过罗宾逊公式位于$\mathbb{Q}$。普雷斯伯格算术$\mathsf{Pr}$和实数域是可判定的。
:::

另一边是普雷斯伯格算术$\mathsf{Pr}$，它的语言是$(\mathbb{N}, 0, S, +, <)$，它是可判定的（@thm:pa-presburger-complete）；还有$(\mathbb{R}, +, \cdot)$的理论，塔斯基用消去量词的方法判定了它[@tarski1951]。在$\mathbb{N}$中，乘法不能从加法定义（@prop:pa-mul-not-definable）；在$\mathbb{R}$中，整数不能定义。所以，正是整数上$+$和$\cdot$的结合，使算术不可判定。@thm:ginc-undecidable的证明在$\mathsf{Pr}$的@prop:ginc-graph处失效：那里的$\beta$函数需要乘法。

::: check chk:ginc-undecidable
1. $\mathcal{L}_A$中的空理论本质上是不可判定的吗？
2. 在$\mathcal{L}_A$中举出一个包含$\mathsf{Q}$的可判定理论，或者说明为什么不存在这样的理论。
3. 为什么$\mathfrak{N}$在$\mathbb{Z}$中的解释需要乘法？
:::

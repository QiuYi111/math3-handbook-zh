---
title: 塔斯基定理
---

第五章通过公式递归定义了结构中的真（@def:fol-satisfaction）。要这样定义，是在元语言中进行的。语言$\mathcal{L}_A$本身能否借助哥德尔数定义$\mathfrak{N}$中的真？令
$$ \mathrm{Tr} = \{ \ulcorner \sigma \urcorner : \sigma \text{ is a sentence of } \mathcal{L}_A \text{ and } \mathfrak{N} \models \sigma \} . $$
问题是：$\mathrm{Tr}$是否是$\mathfrak{N}$中可定义的集合（@def:dfn-definable）。

::: theorem thm:inc-tarski (塔斯基定理)
集合$\mathrm{Tr}$在$\mathfrak{N}$中不可定义：不存在$\mathcal{L}_A$中的公式$\mathrm{True}(y)$，使得对每个$n$，$\mathfrak{N} \models \mathrm{True}[n]$当且仅当$n \in \mathrm{Tr}$。
:::

::: proof
假设$\mathrm{True}(y)$定义了$\mathrm{Tr}$。把对角线引理（@thm:inc-diagonal）用于$\neg \mathrm{True}(y)$，得到一个句子$\lambda$，使得
$$ \mathsf{Q} \vdash \lambda \leftrightarrow \neg \mathrm{True}(\overline{\ulcorner \lambda \urcorner}) . $$
$\mathsf{Q}$的每个公理在$\mathfrak{N}$中都为真，所以由可靠性（@thm:fnd-soundness），这个双条件在$\mathfrak{N}$中也为真。数字符号$\overline{\ulcorner \lambda \urcorner}$在$\mathfrak{N}$中的值是$\ulcorner \lambda \urcorner$。所以
$$ \mathfrak{N} \models \lambda \iff \mathfrak{N} \not\models \mathrm{True}[\ulcorner \lambda \urcorner] \iff \ulcorner \lambda \urcorner \notin \mathrm{Tr} \iff \mathfrak{N} \not\models \lambda , $$
第二步利用了$\mathrm{True}$定义了$\mathrm{Tr}$，第三步使用了$\mathrm{Tr}$的定义。这导致矛盾。
:::

句子$\lambda$说的是“我不是真的”。这就是说谎者悖论“这句话是假的”，借助哥德尔数把它变得精确（@fig:inc-tarski）。在自然语言中，这个悖论表明“真”这个词不能随便使用。在算术中，这个论证是一个证明，它表明公式$\mathrm{True}$不存在。这一结果称为**真的不可定义性**。

::: figure fig:inc-tarski {fig=f2-inc-tarski width=0.95}
说谎句。把对角线引理用于$\neg \mathrm{True}(y)$，得到一个句子$\lambda$，它等价于$\neg \mathrm{True}(\overline{\ulcorner \lambda \urcorner})$。如果$\lambda$为真，那么它的编号不在$\mathrm{Tr}$中，所以$\lambda$为假；如果$\lambda$为假，那么它的编号在$\mathrm{Tr}$中，所以$\lambda$为真。因此没有公式$\mathrm{True}$能定义$\mathrm{Tr}$。
:::

该证明仅使用对角引理和$\mathfrak{N}$中$\mathsf{Q}$的正确性。因此，它适用于每个存在固定点的结构。一种语言的真值可以在更强的语言中定义，如同元语言在@def:fol-satisfaction中所做，但不能在该语言自身中定义。

塔斯基定理已经给出了不完全性的一种形式。每个在 $\mathsf{Q}$ 中表示的集合，都由 $\mathfrak{N}$ 中的同一个公式来定义。因此 $\mathrm{Tr}$ 是不可表示的，且根据 @prop:inc-representability，不存在程序能判定它。设 $T$ 是一个具有可判定公理集合的理论，其公理在 $\mathfrak{N}$ 中为真。$T$ 所证明的句子的哥德尔数集合，可以通过在 $\mathfrak{N}$ 中由 @sec:inc-statements 的公式 $\mathrm{Prf}_T$ 构造出的公式来定义。该集合包含于 $\mathrm{Tr}$ 中，由正确性保证，且不等于 $\mathrm{Tr}$。因此，存在某个真命题不是 $T$ 的定理。@sec:inc-statements 找到这样的句子，并放弃 $T$ 在 $\mathfrak{N}$ 中为真的假设。

::: check chk:inc-tarski
1. @thm:inc-tarski的证明中，哪里用到了$\mathfrak{N}$是$\mathsf{Q}$的模型？
2. 由@alg:pa-delta-zero可知，真有界句子的哥德尔数集合是可判定的。这为什么不与@thm:inc-tarski矛盾？
3. 设$X$为在$\mathfrak{N}$中为假的句子的哥德尔数的集合。$X$在$\mathfrak{N}$中可定义吗？
:::

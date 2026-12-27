---
title: 定理的局限与未来之路
---

不完全性定理常被引用成它们并不能支持的形式。本节先列出它们实际上没有说的内容。然后推出另一个结论——可证性的不可判定性，并列出F5可计算性证明了什么。

## 定理没有说的内容

@thm:inc-first的每一个假设都是必需的。@fig:inc-map说明了本卷中理论的位置。

1. 并非每个算术理论都不完备。普雷丝堡算术是完备且可判定的（@thm:pa-presburger-complete）。它的语言中没有乘法，所以它不包含$\mathsf{Q}$，因此@thm:inc-first不适用于它。
2. 理论$\operatorname{Th}(\mathfrak{N})$包含$\mathsf{Q}$，并且是完备的（@prop:dfn-th-complete）。因此它的公理集不可判定，也没有程序能列出它（@exr:inc-th-not-listable）。不完备性是程序可以检验的理论的性质，不是算术本身的性质。
3. 句子$G_T$在绝对意义上并不是“真但不可证”的。它在$\mathfrak{N}$中为真，在$T$中不可证。理论$T \cup \{G_T\}$能证明它，而这个理论自身也有一个它不能判定的句子$G_{T \cup \{G_T\}}$。
4. 第二个定理并没有怀疑$\mathsf{PA}$的一致性。它说的是$\mathsf{PA}$不能证明$\mathrm{Con}_{\mathsf{PA}}$。更强的理论可以证明它。集合论证明了$\mathfrak{N}$是$\mathsf{PA}$的模型，所以由可靠性可知它证明了$\mathrm{Con}_{\mathsf{PA}}$。F13证明论在弱理论中加入一个原理——沿序数$\varepsilon_0$的归纳法——就能证明$\mathrm{Con}_{\mathsf{PA}}$。
5. 这些定理需要一个程序可以检验的理论，但只要一个列表就够了。如果有一个程序列出$T$的公理$\alpha_0, \alpha_1, \dots$，就把$\alpha_n$换成$n + 1$个$\alpha_n$的合取。新的公理集与原来的公理集有相同的定理，并且是可判定的：先数出是第几个，再把列表运行到这个序号。

::: figure fig:inc-map {fig=f2-inc-map width=0.95}
算术理论。普雷丝堡算术$\mathsf{Pr}$是完备且可判定的，它不包含$\mathsf{Q}$。理论$\mathsf{Q} \subseteq \mathsf{PA} \subseteq \mathsf{PA} \cup \{\mathrm{Con}_{\mathsf{PA}}\}$具有可判定的公理集，但不完备。理论$\operatorname{Th}(\mathfrak{N})$包含所有这些理论，并且是完备的，没有程序能列出它。
:::

## 可证性不可判定

塔尔斯基定理的对角论证适用于每一个在$\mathsf{Q}$中表示的集合。对$T$的定理集合，它给出下一个结果。这里的理论$T$不必具有可判定的公理集。

::: corollary cor:inc-church (可证性的不可判定性)
1. 设$T$是$\mathcal{L}_A$中一个包含$\mathsf{Q}$的一致理论。那么不存在程序能对每个句子$\sigma$判定$T \vdash \sigma$是否成立。
2. 不存在程序能对$\mathcal{L}_A$的每个句子$\sigma$判定$\sigma$是否有效。
:::

::: proof
1. 假设有程序能判定$T \vdash \sigma$。那么就有程序能判定集合$D$的成员关系，这个集合是$T$的定理的哥德尔数构成的集合：先用@alg:inc-decode把这个数解码，检验它是不是句子，然后运行第一个程序。由@prop:inc-representability的第2部分，公式$\theta(y)$在$\mathsf{Q}$中表示$D$。把对角线引理应用于$\neg \theta(y)$，得到满足$\mathsf{Q} \vdash \sigma \leftrightarrow \neg \theta(\overline{\ulcorner \sigma \urcorner})$的$\sigma$。如果$T \vdash \sigma$，那么$\ulcorner \sigma \urcorner \in D$，所以$\mathsf{Q} \vdash \theta(\overline{\ulcorner \sigma \urcorner})$，所以$\mathsf{Q} \vdash \neg \sigma$，于是$T$不一致。如果$T \nvdash \sigma$，那么$\mathsf{Q} \vdash \neg \theta(\overline{\ulcorner \sigma \urcorner})$，所以$\mathsf{Q} \vdash \sigma$，并且$T \vdash \sigma$。两种情况都不可能。
2. 设$\kappa$是$\mathsf{Q}$的八条公理的合取。句子$\sigma$是$\mathsf{Q}$的定理，当且仅当由${\to}\mathrm{I}$和${\to}\mathrm{E}$可得$\vdash \kappa \to \sigma$，也当且仅当由可靠性和完备性定理（@thm:henk-completeness）可知$\kappa \to \sigma$有效。所以一个能判定有效性的程序也能判定$\mathsf{Q}$中的可证性。理论$\mathsf{Q}$是一致的，因为$\mathfrak{N} \models \mathsf{Q}$，所以第1部分适用。
:::

第2部分是丘奇定理（@thm:henk-church）在语言$\mathcal{L}_A$上的形式@church1936；@turing1937。利用@prop:henk-listable，它表明没有程序能列出$\mathcal{L}_A$中所有无效的句子。第1部分也给出了@cor:inc-rosser的结论的第二种证明。具有可列出公理集的完备理论是可判定的（@rem:dfn-complete-decidable），而由第1部分，包含$\mathsf{Q}$的一致理论$T$是不可判定的。所以这样的$T$不是完备的。这个证明并没有指出一个$T$不能判定的句子。

## F5 证明了什么

本章给出了两个结果：可表示性定理（@prop:inc-representability）和可导出条件（@prop:inc-derivability-conditions）。两者都需要对程序作出精确的定义。F5可计算性给出了这个定义，@fig:inc-road说明了各部分如何配合。

::: figure fig:inc-road {fig=f2-inc-road width=0.95}
本章的结果。虚框中的内容在这里陈述、在F5中证明：可表示性和可导出条件。其他方框中的内容则由本章基于它们、基于@sec:inc-numbering的编码以及$\beta$函数的@sec:inc-beta来证明。
:::

F5用机械和递归等多种方式定义可计算函数，并证明这些定义是等价的。它证明一个集合可判定当且仅当它和它的补集都可列出，也证明最终会停机的程序的集合是可列出但不可判定的。它证明了@prop:inc-representability，其中用到了@sec:inc-beta的$\beta$函数。F8模型论又回到$\mathsf{PA}$的非标准模型，其中$\neg G_{\mathsf{PA}}$为真，而$\mathrm{Prov}_{\mathsf{PA}}$的见证是非标准数。F13证明论衡量$\mathsf{PA}$的强度，并如上所述证明了$\mathrm{Con}_{\mathsf{PA}}$。

::: check chk:inc-road
1. 普雷丝堡算术具有可判定的公理集，并且是一致的。对它来说，@thm:inc-first的哪一个假设不成立？
2. 设$\mathfrak{M}$是$\mathsf{PA} \cup \{\neg G_{\mathsf{PA}}\}$的模型。解释为什么满足$\mathfrak{M} \models \mathrm{Prf}_{\mathsf{PA}}[c, \ulcorner G_{\mathsf{PA}} \urcorner]$的元素$c$不是某个数字符号的值。
3. 为什么@cor:inc-church的第1部分不需要可判定的公理集，而@thm:inc-first需要？
:::

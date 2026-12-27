---
title: 任何规模的语言
---

## 用 Zorn 引理代替列表 {#sec:henk-uncountable-link link=A2}

本节将本章与A2中的扎恩引理（@thm:fld-zorn）联系起来，其余部分并不依赖它。到目前为止，语言$\mathcal{L}$是可数的。这一点曾用于@thm:henk-lindenbaum中，将$\mathcal{L}^{+}$的句子列成一个列表。实际应用中会出现任意大小的语言。第八章为结构的每一个元素增加一个新的常量，而该结构可能是不可数的。

看其他步骤中任意规模的语言$\mathcal{L}$。见证语言$\mathcal{L}^{+}$和见证公理集合$W$的定义如@def:henk-witness所示，每阶段每个句子$\exists x \, \varphi$对应一个新常量。证明@thm:henk-witness-conservative每次仅使用有限多个见证公理，且不依赖语言的规模。项模型@prop:henk-well-defined和@thm:henk-truth-lemma也不需要句子列表。因此只有林德鲍姆引理需要修改，而齐尔诺引理取代了列表，如同第四章末尾部分所述。

::: proposition prop:henk-any-language (任何语言的完备性)
设$\mathcal{L}$为任意大小的语言。$\mathcal{L}$中的每一个一致理论$T$都包含于$\mathcal{L}^{+}$中的一个极大一致亨金理论。因此$T$有一个模型，且对$\mathcal{L}$中的每一个公式$\varphi$，$T \models \varphi$蕴含$T \vdash \varphi$。
:::

::: proof
设$P$为包含$T \cup W$的$\mathcal{L}^{+}$中所有相容理论的集合，按$\subseteq$排序。该集合非空，因为$T \cup W \in P$由@thm:henk-witness-conservative得出。设$C$是$P$（@def:fld-chain）中的一个非空链，令$U$为其所有成员的并集。从$U$推出$\bot$的推导将有有限多个开放假设。每个假设都属于$C$中的某个成员，由于$C$是链，其中必有一个成员包含所有这些假设。该成员将导致矛盾。因此$U \in P$，且$U$是$C$的一个上界。由Zorn引理，$P$存在一个极大元$T^{*}$。若$T^{*} \cup \{\sigma\}$对某句式$\sigma \notin T^{*}$相容，则它将是$P$中的一个更大的成员。所以$T^{*}$是极大相容的，且它是Henkin理论，因为$W \subseteq T^{*}$。其余部分是@thm:henk-model-existence和@thm:henk-completeness的证明，其中以$T^{*}$代替@thm:henk-lindenbaum中的那个。
:::

证明并未列出所有情况，而是使用了齐尔诺定理，这是选择公理的一种形式。对于可数语言，@lem:henk-formulas-countable所列出的选择由一个规则完成，因此无需任何形式的选择。

模型的大小取决于语言的大小。它的宇宙是 $\mathcal{L}^{+}$ 的闭项集合的像，这些闭项是有限的符号串。如果 $\mathcal{L}$ 是无限的，那么 $\mathcal{L}$ 的符号有限串集合的大小与 $\mathcal{L}$ 相同，而 $\mathcal{L}^{+}$ 的每个阶段最多增加那么多常量。因此，项模型最多有 $|\mathcal{L}| + \aleph_0$ 个元素，其中 $|\mathcal{L}| + \aleph_0$ 是 $|\mathcal{L}|$ 和 $\aleph_0$ 中较大的那个大小。关于字符串的事实是基数算术的一个定理，本卷不证明它。F3 集合论证明了它，第8章使用了这个界限。

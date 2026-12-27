---
title: 完备性定理
---

我们现在有一个极大一致的亨金理论$T^{*}$及其项模型。最后一步表明，项模型恰好使$T^{*}$中的句子为真。前面的三个步骤就得到了定理。

## 真理引理

::: theorem thm:henk-truth-lemma (真值引理)
设$T^{*}$是语言$\mathcal{L}'$中的极大一致亨金理论，且该语言至少有一个常量符号，并设$\mathfrak{A} = \mathfrak{A}_{T^{*}}$是它的项模型。对$\mathcal{L}'$中的每个句子$\sigma$，
$$ \mathfrak{A} \models \sigma \quad \text{if and only if} \quad \sigma \in T^{*} . $$
:::

::: proof
按$\sigma$中联结词和量词的个数$k$作归纳。我们假设所有联结词和量词少于$k$个的句子都已成立，并使用@prop:henk-maximal-properties中的各部分结论。归纳的对象是$k$，而不是$\sigma$的构造，因为量词这一情形要用到句子$\varphi[t/x]$。这些句子不是$\sigma$的部分，但它们的联结词和量词比$\exists x \, \varphi$和$\forall x \, \varphi$少。

1. 原子句。$\mathfrak{A} \not\models \bot$，并且由第 2 部分得$\bot \notin T^{*}$。设$\sigma$为$t = u$或$R(t_1, \dots, t_n)$。由@prop:henk-well-defined的第 3 部分，$\mathfrak{A} \models \sigma$当且仅当$T^{*} \vdash \sigma$；再由第 1 部分，这当且仅当$\sigma \in T^{*}$。
2. $\neg \sigma$. $\mathfrak{A} \models \neg \sigma$当且仅当$\mathfrak{A} \not\models \sigma$，当且仅当$\sigma \notin T^{*}$，当且仅当$\neg \sigma \in T^{*}$，由第3部分得出。
3. $\sigma \wedge \tau$、$\sigma \vee \tau$和$\sigma \to \tau$仿照@lem:psc-truth-lemma的证明，由第 4、5、6 部分和三个联结词的满足条件得到。句子$\sigma \leftrightarrow \tau$和句子$(\sigma \to \tau) \wedge (\tau \to \sigma)$按第 3 章的规则互相推导，真值相同。因此由第 1 部分，$\leftrightarrow$的情形可由$\wedge$和$\to$的情形推出。
4. $\exists x \, \varphi$。由@prop:henk-well-defined的第 2 部分，$\mathfrak{A}$的每个元素都是某个闭项$t$的类$[t] = t^{\mathfrak{A}}$。闭项可替换$x$，所以由替换引理（@thm:fol-substitution），当$x$取值为$[t]$时，$\mathfrak{A} \models \varphi[t/x]$当且仅当$\varphi$在$\mathfrak{A}$中成立。因此$\mathfrak{A} \models \exists x \, \varphi$当且仅当对某个闭项$t$，$\mathfrak{A} \models \varphi[t/x]$成立。由归纳假设，这当且仅当对某个闭项$t$，$\varphi[t/x] \in T^{*}$成立；再由第 7 部分，这又当且仅当$\exists x \, \varphi \in T^{*}$。
5. $\forall x \, \varphi$。同理，$\mathfrak{A} \models \forall x \, \varphi$当且仅当对每个闭项$t$，$\mathfrak{A} \models \varphi[t/x]$成立；这当且仅当对每个闭项$t$，$\varphi[t/x] \in T^{*}$成立；再由第 8 部分，这当且仅当$\forall x \, \varphi \in T^{*}$。
:::

$\exists$的情形正是见证元发挥作用之处，正如@fig:henk-truth-lemma所示。若没有见证元，第 7 部分就会失效，理论中可能包含$\exists x \, \varphi$，但项模型中没有任何元素满足$\varphi$。$\forall$的情形利用了项模型中每个元素都由一个闭项命名这一事实。一个含有未被任何闭项命名的元素的结构，可以使每个$\varphi[t/x]$为真而$\forall x \, \varphi$为假。

::: figure fig:henk-truth-lemma {fig=f2-henk-truth-lemma width=0.9}
真值引理中$\exists x \, \varphi$的情形，先看从右到左方向。句子$\exists x \, \varphi$在$T^{*}$中。它的见证公理给出$\varphi[c/x] \in T^{*}$。归纳假设给出$\mathfrak{A} \models \varphi[c/x]$。替换引理说明元素$[c]$满足$\varphi$，所以$\mathfrak{A} \models \exists x \, \varphi$。从右到左的方向则用${\exists}\mathrm{I}$代替见证公理。
:::

## 定理

::: theorem thm:henk-model-existence (模型存在性)
设$\mathcal{L}$为一个可数语言。$\mathcal{L}$中的每一个一致理论都有一个模型。
:::

::: proof
设$T$一致。由@thm:henk-lindenbaum知，对$\mathcal{L}^{+}$中的极大一致亨金理论$T^{*}$，有$T \subseteq T^{*}$。语言$\mathcal{L}^{+}$含有常量符号，例如$\exists x \, (x = x)$的见证元。设$\mathfrak{A}$为$T^{*}$的项模型。由@thm:henk-truth-lemma知，对每个$\sigma \in T^{*}$，有$\mathfrak{A} \models \sigma$，特别地，对每个$\sigma \in T$成立。结构$\mathfrak{A}$是$\mathcal{L}^{+}$的一个结构。它的$\mathcal{L}$-约化$\mathfrak{A}_0$去掉了见证元（@sec:fol-structures）。$\mathcal{L}$中公式的满足条件只用到$\mathcal{L}$的符号，所以对公式作归纳可得，在每种赋值下，$\mathfrak{A}_0$和$\mathfrak{A}$满足$\mathcal{L}$中相同的公式。因此$\mathfrak{A}_0$是$T$的模型。
:::

这就是**模型存在定理**：一致的理论有模型。它是@sec:henk-statement中的形式（B），而形式（A）可由该形式推出，证明如文中所示。

::: theorem thm:henk-completeness (哥德尔完备性定理)
设$\mathcal{L}$为可数语言，$T$是$\mathcal{L}$中的一个理论，$\varphi$是$\mathcal{L}$中的一个公式。若$T \models \varphi$，则$T \vdash \varphi$。
:::

::: proof
对于句子$\varphi$，假设$T \nvdash \varphi$。则$T \cup \{\neg \varphi\}$是一致的，且由@thm:henk-model-existence可知它有一个模型$\mathfrak{B}$。于是$\mathfrak{B} \models T$和$\mathfrak{B} \not\models \varphi$，所以$T \not\models \varphi$。对于含有自由变量的公式，使用其全称闭包，如@sec:henk-statement所示。
:::

这就是**哥德尔完备性定理**。结合可靠性，可得下面的推论，即@cor:psc-strong-completeness的一阶形式。

::: corollary cor:henk-strong-completeness (正确性与完备性)
设$\mathcal{L}$可数。对每个理论$T$和$\mathcal{L}$中的每个公式$\varphi$，$T \vdash \varphi$当且仅当$T \models \varphi$。一个理论一致当且仅当它有模型。特别地，$\vdash \varphi$当且仅当$\varphi$有效。
:::

::: proof
第一个结论由@thm:fnd-soundness和@thm:henk-completeness得到。第二个结论由@cor:fnd-consistent-if-model和@thm:henk-model-existence得到。最后一个结论是情形$T = \varnothing$。
:::

关系$T \models \varphi$涉及各种大小的所有结构，无法逐一检查。关系$T \vdash \varphi$只涉及有限的符号树。推论说这两个关系是相同的。所以关于蕴涵的每个事实都有一个可写下、并可由程序（例如第 6 章的检查器）检查的证明。

## 模型的大小

这个证明不只给出一个模型，还给出一个由符号构造的模型，其大小受符号数量的限制。

::: corollary cor:henk-countable-model (可数模型)
设$\mathcal{L}$可数。$\mathcal{L}$中每个一致的理论都有一个论域可数的模型。
:::

::: proof
在@thm:henk-model-existence的证明中，模型$\mathfrak{A}_0$的论域是$\mathcal{L}^{+}$中闭项集合的商集。闭项是$\mathcal{L}^{+}$的符号串，因此由@lem:henk-formulas-countable的证明，它们构成一个可数集。映射$t \mapsto [t]$到论域上是满射，所以由@cor:card-image-countable，论域是可数的。
:::

该推论有一个令人惊讶的结果。令 $\mathfrak{R}$ 为带有其序关系的实数域，在语言 $\{0, 1, +, \cdot, <\}$ 中，并令 $T$ 为在 $\mathfrak{R}$ 中为真的所有语句的集合。那么 $T$ 是一致的，因为它有一个模型，因此它有一个可数论域的模型。该模型满足 $\mathbb{R}$ 所满足的每个一阶语句，但它不是 $\mathbb{R}$，后者是不可数的（F1，第 10 章）。所以在 $\mathbb{R}$ 中为真的一阶语句不能在同构意义下确定 $\mathbb{R}$：另一个大小的结构满足所有这些语句。第 8 章展开论述这一点，即勒文海姆–斯科伦定理。

该模型也可能是有限的。对于$T = \{\forall x \, \forall y \, (x = y)\}$，每个模型有一个元素，且“模型”这一术语对应一个类。对于仅存在无限模型的理论，推论可给出一个可数无限的模型。

::: check chk:henk-completeness
1. 在@thm:henk-truth-lemma的证明中，情况$\forall x \, \varphi$使用了@prop:henk-maximal-properties的第8部分。第8部分在其证明中使用了哪一部分？
2. 设$T$是在一个无常量符号的可数语言中一致的。在证明@thm:henk-model-existence时，闭项从何处来？
3. 一个可数语言的句子$\sigma$在每个可数结构中都为真。使用@cor:henk-countable-model证明$\sigma$是有效的。
:::

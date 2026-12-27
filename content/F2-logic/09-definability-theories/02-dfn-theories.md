---
title: 理论
---

在第六章中，理论是指一组句子（@def:fnd-consistent-theory）。两个不同的集合可能有相同的模型，此时它们表达相同的内容。本节使理论的概念不再依赖于所选公理，并探讨理论何时能决定每一个句子。

## 演绎封闭理论

对$\mathcal{L}$的句子集合$\Sigma$，设$\operatorname{Cn}(\Sigma)$是$\mathcal{L}$中满足$\Sigma \models \sigma$的句子$\sigma$的集合，设$\operatorname{Mod}(\Sigma)$是$\Sigma$的模型构成的类。由可靠性与完备性，$\Sigma \models \sigma$成立当且仅当$\Sigma \vdash \sigma$（@thm:henk-completeness）。所以$\operatorname{Cn}(\Sigma)$也是$\Sigma$能推出的句子集合。

::: definition def:dfn-theory (演绎封闭理论)
当每个满足$T \models \sigma$的句子$\sigma$都属于$T$时，即当$\operatorname{Cn}(T) = T$时，理论$T$是**演绎封闭**的。当$\operatorname{Cn}(\Sigma) = \operatorname{Cn}(T)$时，集合$\Sigma$是理论$T$的一组*公理*。
:::

对每个$\Sigma$，集合$\operatorname{Cn}(\Sigma)$是演绎封闭的。$\Sigma$的每个模型都满足$\operatorname{Cn}(\Sigma)$的每个句子，因此$\Sigma$和$\operatorname{Cn}(\Sigma)$有相同的模型，从而有相同的推论。同一理论的两组公理有相同的模型。所以演绎封闭的理论由其模型类决定；反过来的问题是，哪些结构类可以这样得到。

::: definition def:dfn-axiomatizable (可公理化类)
当存在句子集合$\Sigma$使$\mathcal{K} = \operatorname{Mod}(\Sigma)$时，$\mathcal{L}$-结构的类$\mathcal{K}$是**可公理化的**。如果有限的$\Sigma$就能做到，它就是*有限可公理化的*。
:::

有限的公理集可以用一个单句代替，即其各元素的合取。线性序在$\{<\}$中是有限可公理化的，由以下三个句子给出：
$$
\forall x \, \neg (x < x) , \qquad \forall x \, \forall y \, \forall z \, ((x < y \wedge y < z) \to x < z) , \qquad \forall x \, \forall y \, (x < y \vee (x = y \vee y < x)) .
$$
域由第八章的集合$F$有限公理化。特征为$0$的域构成类$\operatorname{Mod}(F \cup \{\neg \chi_n : n \geq 1\})$，它可公理化，但不能有限公理化（@exr:lsk-char-zero）。有限结构的类不可公理化（@prop:lsk-finite-not-axiomatizable）。

如果系数在$K$中的每个次数至少为$1$的多项式在$K$中都有根，域$K$就称为*代数闭的*。对每个$n \geq 1$，这是一句话：
$$
\alpha_n = \forall y_0 \, \cdots \, \forall y_{n - 1} \, \exists x \, (x^n + y_{n - 1} \cdot x^{n - 1} + \cdots + y_1 \cdot x + y_0 = 0) ,
$$
其中$x^k$表示$k$个因子$x$的乘积。只需考虑首一多项式，因为可以除以首项系数。令$\mathrm{ACF}$为$\operatorname{Cn}(F \cup \{\alpha_n : n \geq 1\})$，即代数闭域的理论。对素数$p$，令$\mathrm{ACF}_p = \operatorname{Cn}(\mathrm{ACF} \cup \{\chi_p\})$，并令$\mathrm{ACF}_0 = \operatorname{Cn}(\mathrm{ACF} \cup \{\neg \chi_n : n \geq 1\})$。由代数基本定理，域$\mathbb{C}$是$\mathrm{ACF}_0$的模型。

## 一个结构的理论

::: definition def:dfn-theory-of-structure (结构的理论)
结构$\mathfrak{A}$的**理论**是$\mathcal{L}$中所有满足$\mathfrak{A} \models \sigma$的句子$\sigma$的集合$\operatorname{Th}(\mathfrak{A})$。对结构类$\mathcal{K}$，$\operatorname{Th}(\mathcal{K})$是在$\mathcal{K}$的每个成员中都为真的句子集合。
:::

::: lean def:dfn-theory-of-structure
:::

第八章已经用过$\operatorname{Th}(\mathfrak{A})$。它是演绎封闭的：如果$\operatorname{Th}(\mathfrak{A}) \models \sigma$，那么$\mathfrak{A}$，即$\operatorname{Th}(\mathfrak{A})$的模型，满足$\sigma$，所以$\sigma \in \operatorname{Th}(\mathfrak{A})$。同样，$\operatorname{Th}(\mathcal{K})$也是演绎封闭的。如果$\mathcal{K} = \operatorname{Mod}(\Sigma)$，那么$\operatorname{Th}(\mathcal{K}) = \operatorname{Cn}(\Sigma)$。

## 完备理论

::: definition def:dfn-complete-theory (完备理论)
当理论$T$有模型，且对$\mathcal{L}$的每个句子$\sigma$，$T \models \sigma$或$T \models \neg \sigma$时，它是**完备的**。
:::

::: lean def:dfn-complete-theory
:::

完备理论对其模型不留下任何句子能问的问题。对每个句子$\sigma$，演绎封闭的完备理论恰好包含$\sigma$和$\neg \sigma$中的一个。

::: proposition prop:dfn-th-complete (一个结构的理论是完备的)
对于每一个结构$\mathfrak{A}$，理论$\operatorname{Th}(\mathfrak{A})$是完备的。
:::

::: proof
结构$\mathfrak{A}$是$\operatorname{Th}(\mathfrak{A})$的模型。由@def:fol-satisfaction，对每个句子$\sigma$，要么$\mathfrak{A} \models \sigma$，要么$\mathfrak{A} \models \neg \sigma$。所以$\sigma$或$\neg \sigma$属于$\operatorname{Th}(\mathfrak{A})$，且$\operatorname{Th}(\mathfrak{A})$蕴含它。
:::

::: lean prop:dfn-th-complete
:::

::: proposition prop:dfn-complete-iff-equivalent (完备理论与初等等价)
设$T$有模型。那么$T$完备，当且仅当$T$的任意两个模型初等等价。这时，对$T$的每个模型$\mathfrak{A}$，都有$\operatorname{Cn}(T) = \operatorname{Th}(\mathfrak{A})$。
:::

::: proof
设$T$是完全的，并设$\mathfrak{A}$和$\mathfrak{B}$是$T$的模型。对语句$\sigma$，若$T \models \sigma$，则两个结构都满足$\sigma$；若$T \models \neg \sigma$，则两者都不满足。因此它们满足相同的语句，且$\mathfrak{A} \equiv \mathfrak{B}$。

反过来，设任意两个$T$的模型是初等等价的，并固定一个模型$\mathfrak{A}$。$\operatorname{Cn}(T)$中的每一个句子在$\mathfrak{A}$中成立，所以$\operatorname{Cn}(T) \subseteq \operatorname{Th}(\mathfrak{A})$。令$\mathfrak{A} \models \sigma$。每个$T$的模型$\mathfrak{B}$都有$\mathfrak{B} \equiv \mathfrak{A}$，所以$\mathfrak{B} \models \sigma$。因此$T \models \sigma$，且$\operatorname{Th}(\mathfrak{A}) \subseteq \operatorname{Cn}(T)$。现在$\operatorname{Cn}(T) = \operatorname{Th}(\mathfrak{A})$，它由@prop:dfn-th-complete可知是完备的。
:::

::: lean prop:dfn-complete-iff-equivalent
:::

线性序理论不完整。句子$\exists x \, \forall y \, (x = y \vee x < y)$说存在最小元，在$(\mathbb{N}, <)$中为真，在$(\mathbb{Z}, <)$中为假。域的理论也不完整：$\chi_2$在$\mathbb{F}_2$中成立，在$\mathbb{Q}$中不成立。@fig:dfn-theory-models展示了这两种情形。

::: figure fig:dfn-theory-models {fig=f2-dfn-theory-models width=0.95}
左：一个完整理论的模型 $T$。它们不必同构，但都满足相同的句子，因此构成一组初等等价结构。右：线性序理论的模型。断言 $\sigma$说存在最小元，将这些模型分为两类，因此既不能推出 $\sigma$，也不能推出 $\neg \sigma$。
:::

一个完备理论具有第二个性质，F5对此作了精确说明。称一个句子集合是“可列举的”，当某个程序能够依次打印出它的每一个元素。设$T$以一个可列举的公理集合为完备理论。由于每个推导都是一个有限对象，因此程序可以列举出所有从这些公理出发的推导。对于给定的$\sigma$，该程序会等待直到出现$\sigma$或$\neg \sigma$的一个推导，而根据$T$和@thm:henk-completeness的完备性，这样的推导最终一定会出现。因此，该程序可以对每个$\sigma$判断$T \models \sigma$是否成立。

::: remark rem:dfn-complete-decidable (完备理论是可判定的)
一个具有可列公理集合且语言可数的完备理论是可判定的：对于每个句子，程序可以决定它是否为逻辑后果。F5 通过定义程序来证明这一点。
:::

::: check chk:dfn-theories
1. 设 $\mathcal{L} = \{<\}$。空句集是否是演绎封闭的？什么是 $\operatorname{Cn}(\emptyset)$？
2. $\operatorname{Th}(\mathbb{Z}, <)$是否完备？线性序理论是否完备？
3. 设 $T \subseteq T'$，其中 $T$是完备的，且 $T'$有模型。证明 $\operatorname{Cn}(T') = \operatorname{Cn}(T)$。
:::

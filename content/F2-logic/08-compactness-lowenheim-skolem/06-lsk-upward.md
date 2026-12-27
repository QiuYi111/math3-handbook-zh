---
title: 向上洛文海姆-斯科伦定理
---

向下定理使结构变小。本节则使结构变大。紧致性给出一个包含许多不同元素的模型，而为 $\mathfrak{A}$ 中每个元素都赋予一个名称的一组句子，使 $\mathfrak{A}$ 成为该模型的一个初等子结构。两个定理合起来表明，具有无穷模型的一阶理论并不固定其模型的大小。

## 基本图示

设 $\mathfrak{A}$ 是一个 $\mathcal{L}$-结构。设 $\mathcal{L}_A$ 是 $\mathcal{L}$，为每个 $a \in A$ 增加一个新的常量符号 $c_a$，且设 $\mathfrak{A}_A$ 是 $\mathcal{L}_A$-结构，即 $\mathfrak{A}$ 中将 $c_a$ 解释为 $a$。$\mathfrak{A}$ 的*初等图*是理论 $\operatorname{Th}(\mathfrak{A}_A)$。它列出了关于 $\mathfrak{A}$ 中元素的所有可由公式表达的事实。对于 $\mathcal{L}$ 中的公式 $\varphi(x_1, \dots, x_n)$ 和 $a_1, \dots, a_n \in A$，我们将 $\varphi(c_{a_1}, \dots, c_{a_n})$ 定义为 $\mathcal{L}_A$ 中将 $c_{a_i}$ 替换所有自由出现的 $x_i$ 所得到的句子。

::: lemma lem:lsk-diagram (初等图式的模型)
设 $\mathfrak{B}'$ 是 $\operatorname{Th}(\mathfrak{A}_A)$ 的一个模型，且 $\mathfrak{B}$ 是去掉常量 $c_a$ 后的 $\mathcal{L}$-结构 $\mathfrak{B}'$。那么映射 $h(a) = c_a^{\mathfrak{B}'}$ 是 $\mathfrak{A}$ 到 $\mathfrak{B}$ 的初等嵌入。
:::

::: proof
设$\varphi(x_1, \dots, x_n)$是$\mathcal{L}$和$a_1, \dots, a_n \in A$的公式，设$\sigma$是句子$\varphi(c_{a_1}, \dots, c_{a_n})$。由代入引理（@thm:fol-substitution）分别对每个变量应用一次，得$\mathfrak{A} \models \varphi[a_1, \dots, a_n]$当且仅当$\mathfrak{A}_A \models \sigma$，且$\mathfrak{B}' \models \sigma$当且仅当$\mathfrak{B} \models \varphi[h(a_1), \dots, h(a_n)]$。若$\mathfrak{A}_A \models \sigma$，则$\sigma \in \operatorname{Th}(\mathfrak{A}_A)$，所以$\mathfrak{B}' \models \sigma$。若$\mathfrak{A}_A \models \sigma$不成立，则$\neg \sigma \in \operatorname{Th}(\mathfrak{A}_A)$，所以$\mathfrak{B}' \models \neg \sigma$。因此$\mathfrak{A}_A \models \sigma$当且仅当$\mathfrak{B}' \models \sigma$，这两个等价关系得出结论。
:::

$\mathfrak{A}$ 到 $\mathfrak{B}$ 的初等嵌入$h$使 $\mathfrak{A}$ 与 $h[A]$ 上的初等子结构同构。把 $h[A]$ 的元素重新命名为 $A$ 的元素，并为 $B$ 中的其他元素另取对象。这得到 $\mathfrak{B}$ 的一个同构副本，它是 $\mathfrak{A}$ 的初等扩张。所以，到给定大小的结构中的初等嵌入给出同大小的初等扩张。

## 定理

在下一个定理中，“$K$至少等于$A$”意味着从$A$到$K$（@def:card-at-most）存在一个单射。

::: theorem thm:lsk-upward (向上洛文海姆-斯科伦定理)
设$\mathfrak{A}$为一个无限的$\mathcal{L}$-结构，设$K$为一个不小于$A$、也不小于$\mathcal{L}$的公式集合的集合。则存在一个$\mathcal{L}$-结构$\mathfrak{B}$，以及从$K$到$B$的双射，还有从$\mathfrak{A}$到$\mathfrak{B}$的初等嵌入。
:::

::: proof
在$\mathcal{L}_A$中为每一个$k \in K$添加一个新的常量符号$d_k$，并让
$$ \Sigma = \operatorname{Th}(\mathfrak{A}_A) \cup \{ \neg \, d_k = d_l : k, l \in K, \ k \neq l \} . $$
$\Sigma$的有限子集$\Sigma_0$只提及有限多个常量$d_k$。由于$A$是无限的，我们可以在$\mathfrak{A}_A$中把它们解释为$A$中互不相同的元素，而把其他$d_k$解释为任一元素。这个结构是$\Sigma_0$的模型。由@thm:lsk-compactness，$\Sigma$有一个模型$\mathfrak{C}'$。常量$d_k$的取值互不相同，所以$D = \{ d_k^{\mathfrak{C}'} : k \in K \}$是$C$的子集，并与$K$成双射。

$\Sigma$ 的语言包含 $\mathcal{L}$ 的符号，以及每个 $A$ 和 $K$ 元素各一个符号。集合 $K$ 是无限的，且至少与 $A$ 和 $\mathcal{L}$ 的公式集合一样大。因此，根据 F3 的基数算术，其公式的集合不会大于 $K$。根据 @rem:lsk-downward-general，$\mathfrak{C}'$ 有一个以 $D \subseteq B$ 为元素的初等子结构 $\mathfrak{B}'$，并且存在从 $K$ 到 $B$ 的双射。于是 $\mathfrak{B}' \equiv \mathfrak{C}'$，因此 $\mathfrak{B}'$ 是 $\Sigma$ 的模型。根据 @lem:lsk-diagram，去掉新常量后的 $\mathfrak{B}'$ 构成的 $\mathcal{L}$-结构 $\mathfrak{B}$，具有 $\mathfrak{A}$ 的初等嵌入。
:::

::: lean thm:lsk-upward
:::

@fig:lsk-sizes展示了两个定理如何在大小之间移动。二者合起来给出下一个推论。我们针对可数语言陈述它，此时关于公式集合的假设对每个无限的$K$都成立。

::: corollary cor:lsk-no-fixed-size (每个无限大小的模型)
设 $\mathcal{L}$ 是可数的，$T$ 是 $\mathcal{L}$ 中具有无穷模型的理论。那么对每个无穷集合 $K$，$T$ 有一个模型，其论域与 $K$ 成双射。
:::

::: proof
设$\mathfrak{A}$是$T$的一个无限模型。由@thm:lsk-downward，$\mathfrak{A}$有一个可数个初等子结构$\mathfrak{A}_0$，它是无限的，因为它满足$\mathfrak{A}$满足的句子$\lambda_n$。若$K$是可数的，$\mathfrak{A}_0$就是所求的模型。否则，$K$不小于$A_0$，也不小于可数的公式集合，而@thm:lsk-upward给出$\mathfrak{B}$，其中 $\mathfrak{A}_0$ 初等嵌入到它里面。于是$\mathfrak{B} \equiv \mathfrak{A}_0 \equiv \mathfrak{A}$，所以$\mathfrak{B}$是$T$的模型。
:::

::: lean cor:lsk-no-fixed-size
:::

::: figure fig:lsk-sizes {fig=f2-lsk-sizes width=0.95}
可数语言中，有无限模型的理论其模型的大小。紧致性由大的有限模型得到无限模型。向下定理把任意模型变到可数的初等子结构。向上定理把可数模型变到每个更大尺寸的初等扩张。所有这些模型都满足同样的句子。
:::

所以，任何具有无穷模型的一阶理论都无法将其模型在同构意义下唯一确定：不同大小的模型不互为同构。例如，$\operatorname{Th}(\mathfrak{N})$有不可数模型，而$\operatorname{Th}(\mathfrak{R})$有可数模型（@ex:lsk-countable-reals）。有些理论能确定某一特定大小的模型。稠密线性序且无最小元也无最大元的理论，在同构意义下恰好有一个可数模型，即$(\mathbb{Q}, <)$。第九章利用康托尔的“来回论证”证明了这一点。

::: check chk:lsk-upward
1. 在证明@thm:lsk-upward时，为何有限子集$\Sigma_0$需要$A$是无限的？当$\mathfrak{A}$为有限时会出什么问题？
2. 设$\mathfrak{A}$为有限结构，且$\mathfrak{A} \preccurlyeq \mathfrak{B}$。证明$\mathfrak{A} = \mathfrak{B}$。
3. $\operatorname{Th}(\mathbb{Z}, <)$是否有不可数模型？它是否有与$(\mathbb{Z}, <)$不同构的可数模型？
:::

---
title: 两种皮亚诺公理
---

F1 用起点$z$和后继函数$s$描述自然数。皮亚诺系统（@def:peano-system）是一个集合$P$，带有$z \in P$和$s \colon P \to P$，使得$s$是单射，$z$不是$s$的值，并且归纳公理成立：

$$ \text{for each } A \subseteq P \text{: if } z \in A \text{ and } s(n) \in A \text{ for each } n \in A \text{, then } A = P . $$

任意两个皮亚诺系统都同构（@exr:nq-peano-unique）。该同构通过递归构造（@thm:recursion-theorem），而归纳公理说明它是满射。因此这些公理没有留下自由余地：每个满足它们的结构都是$(\mathbb{N}, 0, n \mapsto n + 1)$的一个副本。

## 可定义集合的归纳法

归纳公理说的是“对$P$的每个子集$A$”。关于一个结构的一阶句子只有表示元素的变量，没有表示子集的变量。所以一阶语言无法陈述这条公理。它最多只能做到为每个公式写一个句子。设$\varphi(x)$是一个公式，句子

$$ \bigl( \varphi(0) \wedge \forall x \, (\varphi(x) \to \varphi(S(x))) \bigr) \to \forall x \, \varphi(x) $$

表达的是归纳对$\varphi$所定义的集合成立。把所有公式合起来，就得到对每个可定义集合的归纳。在@sec:pa-axioms中，公式还可以带参数。

这远少于对所有子集的归纳。设$\mathfrak{M}$是可数语言的一个无限结构。公式只有可数多个，而每个公式配合参数的每种选择定义一个集合。当论域可数时，参数元组的集合也可数，因此$M$中只有可数多个可定义子集。但$\mathcal{P}(M)$是不可数的（@cor:card-power-nat-uncountable）。所以一阶公理只对不可数多个子集中的可数部分陈述了归纳。

## 一种能将它们区分开的结构

第 8 章给出了$\operatorname{Th}(\mathfrak{N})$的一个模型$\mathfrak{M}$，其中有一个元素$c$大于所有数词（@prop:lsk-nonstandard-n）。上面这种形式的每个句子在$\mathfrak{N}$中都成立，因为$\mathbb{N}$满足对所有子集的归纳。所以它们在$\mathfrak{M}$中也成立。

现在设$A$为数词在$\mathfrak{M}$中的取值$\bar{n}^{\mathfrak{M}}$的集合。该集合包含$0^{\mathfrak{M}}$，且若含有$\bar{n}^{\mathfrak{M}}$，就含有$S^{\mathfrak{M}}(\bar{n}^{\mathfrak{M}}) = \overline{n + 1}^{\mathfrak{M}}$。但$c \notin A$，因此$A \neq M$。F1的归纳公理对$A$不成立。所以$(M, 0^{\mathfrak{M}}, S^{\mathfrak{M}})$不是皮亚诺系统，尽管其中每个一阶归纳句子都成立。因此没有公式能在$\mathfrak{M}$中定义$A$。@fig:pa-two-peanos展示了这两种情形，而@sec:pa-overspill对皮亚诺算术的每个非标准模型证明了同一事实。

::: figure fig:pa-two-peanos {fig=f2-pa-two-peanos width=0.95}
左：在皮亚诺系统中，任何包含起点且对后继封闭的集合就是全集。右：在非标准模型$\mathfrak{M}$中，数词取值组成的集合$A$包含$0$，且对$S$封闭，但不含$c$及其附近的元素。一阶归纳不能用于$A$，因为没有公式能定义它。
:::

两类公理各有不同的用途。F1 的公理精确地刻画了$\mathbb{N}$，但它的语言有集合变量，而这种语言没有完备的证明系统。一阶公理用的是第 6 章的证明系统，该系统由第 7 章证明是完备的。但由紧致性，它们有与$\mathbb{N}$不同构的模型。本章研究一阶公理及其模型。

::: check chk:pa-two-kinds
1. 设$\mathfrak{A} = (\mathbb{N} \cup \{\infty\}, 0, s)$，其中$s(n) = n + 1$，$s(\infty) = \infty$。@def:peano-system的哪些公理不成立？
2. 设 $\varphi(x)$为 $x = 0 \vee \exists y \, (x = S(y))$。写出关于 $\varphi$的归纳句，并验证它在 $\mathfrak{N}$中成立。
3. 为什么上面的论证能说明，即使允许参数，数词取值的集合在$\mathfrak{M}$中也不可定义？
:::

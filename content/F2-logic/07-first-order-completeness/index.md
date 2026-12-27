---
title: 用亨金方法证明哥德尔完备性定理
---

第6章证明了可靠性：理论推出的每个公式，在该理论的每个模型中都为真。本章证明其逆命题：如果一个句子在理论的每个模型中都为真，那么该理论能推出它。证明所用的形式是：每个一致的理论都有模型。因此，第6章的推理规则已经足够：没有别的推理规则能推出它们推不出的结论。

要证明一个理论存在模型，我们必须构造一个模型，而唯一可用的材料就是该理论本身。证明过程利用语言中的闭项（不含变量的项）构建论域，并在理论证明两个项相等时将它们视为同一个对象。@fig:henk-opening展示了这一方法在一个小规模理论中的应用。

::: figure fig:henk-opening {fig=f2-henk-opening width=0.95}
理论$\{f(f(f(c))) = c\}$在只含一个常量$c$和一个一元函数符号$f$的语言中的项模型。闭项$c$、$f(c)$、$f(f(c))$等用方框标出。该理论对每个$n$都证明了$f^{n + 3}(c) = f^{n}(c)$，它所证明相等的项位于同一个方框中。共有三个方框，$f$将每个方框映射到下一个方框。这三个方框连同这个映射，构成该理论的一个模型。
:::

会出现两个问题。首先，一个证明了$\exists x \, \varphi$的理论，可能在它的定理中找不到闭项$t$使$\varphi[t/x]$成立，于是项模型中没有元素能使$\varphi$为真。为此，我们在语言中为每个这样的句子添加一个新的常量，即亨金见证常量。其次，一个理论可能既不证明$\sigma$，也不证明$\neg \sigma$，于是这些项无法告诉我们$\sigma$是否应当为真。我们将该理论扩展为一个极大理论，就像第4章中林德鲍姆引理所做的那样。经过这两步后，项模型就是该理论的模型，真值引理则说明，它恰好使该理论中的句子为真。

这种方法由L. Henkin于1949年提出 [@henkin1949]。K. Gödel于1930年用另一条路径首次证明了该定理 [@godel1930]。本章的证明方案与第4章逐项对应，新增的部分是见证常量和项；@fig:henk-plan展示了这四个步骤。@sec:henk-statement陈述定理和方案。@sec:henk-witnesses至@sec:henk-term-model构建模型，@sec:henk-completeness汇总证明。@sec:henk-uncountable去掉语言可数的条件，@sec:henk-consequences说明该定理能给出什么、不能给出什么。

## 目标

学完本章后，你可以：

- 陈述哥德尔完备性定理和模型存在定理，并解释二者为何等价；
- 给一个理论添加亨金见证，并证明这不会使理论变得不一致；
- 将一个一致的理论扩展为一个最大一致的亨金理论；
- 构建一个理论的项模型，证明其定义良好，并对一组有限的闭项之间的方程计算该模型。
- 证明真值引理和完备性定理，并由此导出可数模型及完备性的强形式。
- 解释为什么有效句子可以被程序逐一列出，以及为什么这并不意味着有效性是可判定的。

## 预备知识

你需要第4章来理解证明方案：极大一致集、林德鲍姆引理和真值引理（@def:psc-maximal-consistent、@prop:psc-maximal-properties、@thm:psc-lindenbaum、@lem:psc-truth-lemma）。从第5章你需要项、句子、结构、满足关系以及代入引理（@def:fol-term、@def:fol-sentence、@def:fol-structure、@def:fol-satisfaction、@def:fol-model、@thm:fol-substitution）。从第6章你需要量词规则和相等规则、可靠性以及理论（@def:fnd-derivable、@def:fnd-eigenvariable、@prop:fnd-equality-derived、@prop:fnd-quantifier-negation、@thm:fnd-soundness、@def:fnd-consistent-theory、@prop:fnd-closure）。从F1你需要商集（@def:quotient-set）和有限自然数序列集合的可数性（@prop:card-finite-sequences）。

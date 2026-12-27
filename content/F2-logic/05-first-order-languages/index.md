---
title: 一阶语言与结构
---

命题逻辑将一个陈述视为一个整体。公式$p \to q$包含两个陈述和一个连接词，但其中不包含任何内部结构。数学需要更丰富的表达方式。陈述“每个数都有更大的数”涉及所有数以及它们之间的顺序关系，其真假取决于我们所讨论的具体数。在自然数及其通常顺序下该陈述为真，而在四个数$0, 1, 2, 3$具有相同顺序的情况下则为假。F1将其写成$\forall x \, \exists y \, (x < y)$，使用了F1第二章中的量词。本章将这类公式本身作为研究对象，正如第一章将命题公式作为对象一样，并明确指出某个公式在给定对象集合中何时为真。

::: figure fig:fol-opening {fig=f2-fol-opening width=0.95}
一个句子，$\forall x \, \exists y \, (x < y)$，在三种结构中解读。在自然数和有理数中，每个元素都有更大的元素，所以该句子为真。在序$0 < 1 < 2 < 3$中，元素$3$没有更大的元素，所以该句子为假。字符串不变，其真假随结构而变。
:::

@fig:fol-opening展示了本章的主要思想。公式是一串符号，本身没有意义，而结构赋予这些符号意义。在所有结构中为真的句子是有效的；由一组公理推出的句子，在每个使这些公理为真的结构中也为真。

本章分为三部分。@sec:fol-terms和@sec:fol-formulas确定语法：语言、项与公式，它们的唯一可读性，以及变量的自由出现和约束出现。@sec:fol-structures至@sec:fol-models介绍语义：结构、塔斯基的满足定义、模型与语义后承。@sec:fol-substitution和@sec:fol-isomorphism证明后文各章反复使用的三个工具：替换引理、真值在同构下的不变性，以及前束范式。

## 目标

学完本章后，你可以：

- 写出一阶语言的项与公式，把它们唯一地读出来，并找出每个变量的自由出现与约束出现；
- 描述一种语言的结构，包括它的论域以及每个符号的含义，并用表格和图示给出有限结构；
- 按满足的定义判断一个公式在给定赋值下是否在某结构中成立，并为有限结构编写程序来判定；
- 用句子表达诸如“恰好有三个元素”或“是全序”这样的性质，并判断一个句子是否由其他句子推出；
- 用不含捕获的项替换变量，并重命名约束变量；
- 用同构说明两个结构满足相同的句子，并用一个句子说明两个结构不同构；
- 把每个公式化为前束范式。

## 预备知识

你需要本书第1章的内容：公式作为字符串、构造序列与唯一可读性（@def:plf-formula，@thm:plf-unique-readability），对公式的归纳与递归（@thm:plf-induction-formulas，@thm:plf-recursion-formulas），真值指派（@def:plf-truth-assignment）以及替换（@def:plf-substitution）。

从F1中你需要谓词和两个量词（@def:predicate，@def:universal-quantifier，@def:existential-quantifier），量词的否定律（@prop:negate-forall，@prop:negate-exists），关系与函数（@def:relation，@def:function）。你还需要笛卡尔积（@def:cartesian-product）、双射（@def:bijective），以及偏序、全序和等价关系（@def:partial-order，@def:total-order，@def:equivalence-relation）。第2至4章用不到。

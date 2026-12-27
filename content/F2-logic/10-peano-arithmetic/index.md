---
title: 皮亚诺算术及其非标准模型
---

兰兰证明了任意两个皮亚诺系统都是同构的，因此皮亚诺公理描述了自然数在同构意义下的本质。第八章发现了一个满足所有关于$(\mathbb{N}, 0, S, +, \cdot, <)$的真实句子的结构，但该结构与之不相同构。这两个结果都是正确的。区别在于归纳公理。在F1中，归纳公理涉及所有数集。而一阶句子只能谈论元素本身，因此一阶理论只能对公式所定义的集合陈述归纳。

本章写出一阶皮亚诺公理，并研究它们能证明什么、不能确定什么。含有一个大于所有数词的元素的模型称为*非标准模型*。它的元素从$\mathbb{N}$的一个副本开始，其余元素分成若干块，每块都像$\mathbb{Z}$那样排序。当模型可数时，这些块的顺序像$\mathbb{Q}$。@fig:pa-opening展示了这种顺序。

::: figure fig:pa-opening {fig=f2-pa-opening width=0.95}
可数非标准皮亚诺算术模型的序。它从标准数$0, 1, 2, \dots$开始，这是$\mathbb{N}$的一个副本。其上是一些块，每块都是$\mathbb{Z}$的一个副本，围绕$c$、$2c$和$c^2$这样的元素。这些块没有第一个，也没有最后一个，任意两块之间都有第三块，因此这些块像$\mathbb{Q}$那样排序。
:::

@sec:pa-two-kinds比较F1的归纳公理与它的一阶形式。@sec:pa-axioms给出罗宾逊算术$\mathsf{Q}$和皮亚诺算术$\mathsf{PA}$。@sec:pa-proves在$\mathsf{PA}$中推导出算术定律，并表明$\mathsf{Q}$能计算每个带受限量词的句子的真值。@sec:pa-nonstandard构造非标准模型并确定它们的序。@sec:pa-overspill证明溢出原理：若一个公式在每个标准数上都成立，则它也在某个非标准数上成立。@sec:pa-presburger研究只有加法、没有乘法的数，其中每个句子都由公理判定。@sec:pa-independent陈述关于自然数的定理，这些定理为真，但$\mathsf{PA}$不能证明。

## 目标

学完本章后，你可以：

- 解释为什么一阶归纳只覆盖可定义的集合，以及为什么这允许非标准模型存在；
- 陈述$\mathsf{Q}$和$\mathsf{PA}$的公理，并从这些公理推导出算术法则；
- 用反例模型证明$\mathsf{Q}$不能推出一个命题；
- 用手和程序判断带有受限量词的句子的真假；
- 描述可数非标准模型$\mathsf{PA}$的序，并证明它具有这种形式；
- 用溢出原理找出具有给定性质的非标准元素；
- 计算好斯泰因序列，并说明皮亚诺算术无法证明关于它们的内容。

## 先决条件

你需要第八章：紧致性（@thm:lsk-compactness）、可数模型（@cor:henk-countable-model）和@prop:lsk-nonstandard-n的非标准模型。从第九章你需要：可定义集合（@def:dfn-definable）、可数稠密序的康托定理（@thm:dfn-cantor）和普雷斯堡算术的周期集（@prop:dfn-presburger-periodic）。从第七章你需要以@cor:henk-strong-completeness的形式给出的完备性定理。从F1你需要皮亚诺系统（@def:peano-system）、归纳法证明和带余除法（@thm:division-algorithm）。

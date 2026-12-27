---
title: 紧致性与勒文海姆–斯科伦定理
---

第七章证明了：每个一致的理论都有模型。本章探讨理论的模型是什么样子，这些答案显示出一阶逻辑能说什么、不能说什么。有两件工具给出了大部分答案。紧致性定理说：一个句子集只要每个有限部分都有模型，它就有模型。勒文海姆-斯科伦定理说：一个理论若有无限模型，就有多种无限大小的模型。

第一个例子说明这个方法。取所有在自然数中为真的句子，加入一个新常量$c$，再加入句子$c > 0$、$c > 1$、$c > 2$等。这个集合的每个有限部分都有模型：自然数，其中$c$取为比该有限部分提到的有限多个数都大的一个数。由紧致性，整个集合有模型。在这个模型中，$c$比每个数$0, 1, 2, \dots$都大，所以这个模型不是自然数。但它满足自然数满足的每个句子。@fig:lsk-opening展示了这一图景。

::: figure fig:lsk-opening {fig=f2-lsk-opening width=0.95}
所有在$\mathbb{N}$中为真的句子的一个模型，多一个元素。数词$\bar{0}, \bar{1}, \bar{2}, \dots$的值在左侧构成$\mathbb{N}$的一个副本。元素$c$位于它们之上。理论的每个有限部分，例如$\{\bar{0} < c, \bar{1} < c, \bar{2} < c\}$，都在$\mathbb{N}$中有模型，其中$c = 3$；而紧致性给出一个同时满足所有部分的模型。
:::

@sec:lsk-compactness由完备性定理证明紧致性，@sec:lsk-uses应用它。@sec:lsk-ultraproducts给出另一种证明，它不用推导：借用第二章的超滤子来决定哪些句子成立，由有限部分的模型构造出整个集合的模型。@sec:lsk-elementary按结构所满足的公式比较两个结构。@sec:lsk-downward和@sec:lsk-upward证明勒文海姆-斯科伦定理的两部分，@sec:lsk-limits列出一阶逻辑不能表达的内容。

## 目标

学完本章后，你可以：

- 陈述紧致性定理，并由完备性定理证明它；
- 用紧致性构造无限模型、由大特征的模型构造特征为$0$的模型，以及含无穷元的算术模型；
- 定义超积，证明沃希定理，并用它再一次证明紧致性；
- 定义初等等价、初等子结构和初等嵌入，并应用塔斯基-沃夫特判别法；
- 用斯科伦函数证明向下的勒文海姆-斯科伦定理，并解释斯科伦悖论；
- 用新常量和紧致性证明向上的勒文海姆-斯科伦定理。
- 说明有穷性、良序性和自然数的结构都不能由一阶句子表达。

## 先决条件

你需要第七章：模型存在定理和完备性定理（@thm:henk-model-existence、@thm:henk-completeness、@cor:henk-countable-model），以及适用于任意大小语言的@prop:henk-any-language。从第六章你需要@cor:fnd-consistent-if-model。从第五章你需要结构、满足关系与模型（@def:fol-structure、@def:fol-satisfaction、@thm:fol-coincidence、@def:fol-model、@prop:fol-at-least-n），子结构与同构（@def:fol-substructure、@prop:fol-substructure-qf、@def:fol-isomorphism、@thm:fol-isomorphism-invariance）。从第二章你需要滤子与超滤子（@def:bool-filter、@def:bool-ultrafilter、@prop:bool-ultrafilter-char）以及超滤子引理（@thm:bool-ultrafilter-lemma）。从F1你需要可数集及其并集（@prop:card-product-countable、@prop:card-countable-union）以及集合大小的比较（@def:card-at-most）。

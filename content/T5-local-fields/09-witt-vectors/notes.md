---
title: 补充阅读
---

## 历史

Hasse 和 Schmidt 在 1934 年问：具有离散赋值的完备域如何依赖于它的剩余域 [@hasseschmidt1934]。1936 年，Teichmüller 用乘法代表元研究这个问题 [@teichmuller1936]。一年后，Witt 发表了本章的多项式 [@witt1937b]。他的论文包含两方面的应用：特征为$0$、剩余域为完美域的完备域，以及特征为$p$、次数为$p^n$的循环扩张。@lem:lwit-dwork归功于 Dwork。它使@thm:lwit-integral的证明变得简短。

2021 年，Commelin 和 Lewis 在 Lean 中描述了他们的 Witt 向量形式理论 [@commelinlewis2021]。形式证明不能对提升到多项式环这一步闭口不谈，因此他们为这一步编写了策略。Scholze 2012 年的完美空间理论是@sec:lwit-view中的倾斜的现代应用 [@scholze2012]。

## 本章内容的位置

T6 描述局部域的交换扩张，而在特征$p$下，@thm:lwit-artin-schreier的扩张也在其中。T14 讲述@sec:lwit-view的理论：倾斜、环$W(R)$及其映射$\theta$。此外还有一种同时适用于所有素数的 Witt 向量。它的幽灵分量用所有自然数代替$p$的幂，[@hazewinkel2009] 论述了它。

## 其他书籍

环$W(A)$及其完备环的分类在[@serre1979，第二章，第5节和第6节]中有简明阐述。[@neukirch1999，第二章，第4节]的习题逐步发展了该理论。一篇包含许多其他构造的详尽综述是[@hazewinkel2009]。

Mathlib 为每个交换环 $R$ 包含环 `WittVector p R` [@mathlib2026]。定理 `wittStructureInt_existsUnique` 是 @thm:lwit-integral。规则 $FV = p$ 和 $VF = p$ 分别是 `WittVector.frobenius_verschiebung` 和 `WittVector.verschiebung_frobenius`，而 `WittVector.equiv` 是同构 $W(\mathbb{F}_p) \cong \mathbb{Z}_p$。对于完美域，离散赋值环是 `WittVector.isDiscreteValuationRing`。映射 $\theta$ 是 `WittVector.fontaineTheta`。@thm:lwit-mixed 和 @thm:lwit-artin-schreier 是本手册 Lean 文本中的未完成工作。

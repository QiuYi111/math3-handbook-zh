---
title: 补充阅读
---

## 历史

贝纳布于1963年定义了带有乘法的范畴。同年，麦克莱恩提出了五边形和六边形，并证明它们蕴含所有其他图示@maclane1963natural。凯利于1964年证明，麦克莱恩的一些公理可由其余公理推出，从而留下了五边形和@def:mcc-monoidal的三角公理。

艾林伯格与凯利于1966年定义了闭范畴，其中内部 hom 是关于两个变量的函子@eilenbergkelly1966。劳维尔将伴随函子置于逻辑的基础之上，并把笛卡尔闭范畴中的指数解读为蕴涵@lawvere1969。兰贝克在随后几年证明，带类型的$\lambda$-演算与笛卡尔闭范畴描述的是同一事物；他与斯科特合著的著作对此作了完整阐述@lambek1986。

## 后续内容

F14 卷论述幺半范畴：弦图、作为幺半对象的霍普夫代数、来自辫群的辫化以及充实范畴。第12章回到预层，研究空间的开集。F10 卷研究托波斯，它们都是笛卡尔闭的。A6 卷证明交换环上模的闭结构，即张量-Hom 伴随。

包`monoidal`实现了@alg:mcc-kronecker、@alg:mcc-pentagon和@alg:mcc-curry。其测试检查$\mathbb{Q}^2 \otimes \mathbb{Q}^3$的交换、维度为$1$、$2$、$2$和$3$的五边形，以及从 $4$ 元集合到 $3$ 元集合的$81$个映射。

## Mathlib（玛斯利布）

在 Mathlib [@mathlib2026] 中，幺半范畴是类 `MonoidalCategory`，包含 `tensorObj`、`tensorUnit`、`associator`、`leftUnitor` 和 `rightUnitor`。公理是`MonoidalCategory.pentagon`和`MonoidalCategory.triangle`。相干定理位于自由幺半范畴 `FreeMonoidalCategory` 中，其中 `FreeMonoidalCategory.subsingleton_hom` 表示两个字之间至多有一个态射。松弛幺半函子和强幺半函子分别是 `Functor.LaxMonoidal` 和 `Functor.Monoidal`。

辫范畴和对称范畴分别是`BraidedCategory`和`SymmetricCategory`。幺半对象是`MonObj`，而@thm:mcc-endofunctor-monads是`Monad.monadMonEquiv`。闭幺半范畴是`MonoidalClosed`，具有`ihom`、`ihom.adjunction`和`ihom.ev`。@thm:mcc-vect-closed的向量空间给出`ModuleCat.monoidalClosedHomEquiv`。

Mathlib 没有单独的笛卡尔闭范畴类。它使用`CartesianMonoidalCategory`（积的幺半结构）和`MonoidalClosed`，可指数化的对象是`Closed`。实例有`Cat.cartesianClosed`、`Type`的闭结构，以及用于@thm:mcc-presheaf-ccc的`FunctorToTypes.monoidalClosed`。分配律是`isMonoidalDistrib.of_symmetric_monoidal_closed`。

## 其他书籍

[@maclane1998，第七章和第十一章]论述幺半范畴、相干性、幺半对象和闭范畴。[@lambek1986，第一部分]证明带类型的$\lambda$-演算与笛卡尔闭范畴等价。

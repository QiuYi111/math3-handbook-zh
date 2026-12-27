---
title: 补充阅读
---

## 历史

极限概念源自拓扑学。Eilenberg 和 Steenrod 把空间的 Čech 同调构造为该空间有限开覆盖的神经的同调群的逆极限。他们还系统地处理了群和空间的逆极限与正极限 [@eilenbergsteenrod1952]。这些是塔的极限和有向系统的极限，其形状分别是@sec:lim-general和@sec:lim-filtered。$p$-进整数作为环$\mathbb{Z}/p^n$的逆极限，是这一思想的早期例子。

Kan 在引入伴随函子的论文中 [@kan1958] 定义了从任意小范畴出发的函子的极限与余极限。他把极限描述为对角函子的右伴随，如@exr:lim-kan所示，并把余极限描述为对角函子的左伴随。积、等化子、拉回及其对偶情形都成为同一个概念的特例，而@thm:lim-products-equalizers则成为一般性结论。Mac Lane 的著作确立了本章使用的锥、极限与完备范畴的语言，并证明了集合的滤过余极限与有限极限可交换 [@maclane1998]。

## 它去了哪里

第六章定义伴随函子，并证明：右伴随保持极限，左伴随保持余极限。这解释了@prop:lim-grp-creates的遗忘函子为何保持极限，也解释了@sec:lim-preservation为何不成立。第七章用完备范畴构造伴随函子：伴随函子定理需要极限，Freyd 定理表明，小的完备范畴是预序。第九章研究阿贝尔范畴中的核与余核，其中有限积也是余积，如@sec:lim-products所示。第十二章用等化条件定义层，用@sec:lim-filtered的滤过余极限定义其茎。G5 把两个开集的并集的基本群计算为群的推出，即@ex:lim-pushouts的合并自由积。

程序包`finlim`通过搜索相容族并用并查集，计算有限集合的有限图的极限与余极限。它用穷举法检验锥的万有性质，其测试在小例子上验证了@thm:lim-products-equalizers和@thm:lim-filtered-commute。

在 Mathlib [@mathlib2026] 中，`F : J ⥤ C`上的锥是`CategoryTheory.Limits.Cone F`，余锥是`Cocone F`。证明一个锥是极限，就是给出`IsLimit c`的一个项，而`IsLimit.uniqueUpToIso`就是@thm:lim-unique。类型类`HasLimit F`断言极限存在，于是`limit F`是一个选定的极限。特殊形状各有名称：`prod X Y`和`coprod X Y`，`equalizer f g`和`coequalizer f g`，`pullback f g`和`pushout f g`。谓词`IsPullback`表示一个方格是拉回，`IsPullback.paste_horiz`是@prop:lim-pasting的一半。终对象是`IsTerminal T`，其中态射为`IsTerminal.from`，唯一性为`IsTerminal.hom_ext`。完备范畴满足`HasLimits C`，而`has_limits_of_hasEqualizers_and_products`是@thm:lim-products-equalizers。保持与创造是类型类`PreservesLimit K F`和`CreatesLimit K F`，`CreatesLimit`把极限的反射推广到更一般的情形，如@def:lim-preserves所示。滤过范畴是`IsFiltered J`，@thm:lim-filtered-commute是实例`colimitLimitToLimitColimit_isIso`。对于空间，`TopCat.limitCone`构造@thm:lim-top的极限，`TopCat.limit_topology`和`TopCat.colimit_topology`分别把相应的拓扑确定为初始拓扑和最终拓扑。

## 其他书籍

[@maclane1998，第III章] 定义了极限与余极限，并证明积和等化子能给出所有极限；第IX章讨论滤过余极限及其与有限极限的交换性。[@riehl2016，第3章] 介绍极限、余极限、保持与创造，配有大量例子，并讨论了@exr:lim-compactly-generated的方便范畴。[@leinster2014，第5章] 是初等介绍，例子与集合、群和空间中的例子相同。

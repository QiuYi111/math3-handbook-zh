---
title: 补充阅读
---

## 历史

Kan于1958年定义了伴随函子[@kan1958]，并把极限与余极限描述为对角函子的伴随。一个保持极限的函子何时有伴随？Freyd在其关于阿贝尔范畴的著作中回答了这个问题[@freyd1964]。Freyd证明了带解集条件的广义伴随函子定理，以及带余分离集的特例定理，并用它们一次构造出许多范畴中的自由对象。@thm:aft-freyd-preorder也是他的。它表明解集条件是一种形式正确的条件：完备范畴不能是小的，除非它是偏序集。

同年，Gaifman和Hales独立证明了完备布尔代数在可数集上没有自由对象[@gaifman1964; @hales1964]。他们的结果给出了最早的一批自然函子，它们保持极限却没有左伴随。后来对@thm:aft-gaifman-hales的证明使用了集合论中的力迫法，而且更简短。

## 读到哪里去

第八章从一个伴随出发，在右伴随的余域上构造一个单子。由本章的定理，每个保持极限且满足大小上界的代数遗忘函子都给出一个单子。对自由群而言，这个单子的代数就是群。第十二章把预层构造为反射，即包含函子的一个左伴随。

程序包`aft`用@alg:aft-poset计算有限格之间映射的左伴随，用@alg:aft-initial从弱初始集求初始对象，用@alg:aft-solution-set求到有限群的映射的解集。其测试检查$3$个点上的全部$29$个拓扑是否关于补运算封闭，把随机单调映射在小格之间的结果与程序包`galois`对比，并检查$S_3$和$S_4$中由一个或两个元素生成的子群。

## Mathlib形式化

在Mathlib [@mathlib2026] 中，@def:aft-solution-set的解集条件是`CategoryTheory.SolutionSetCondition`，其中索引集位于一个作为参数的宇宙`w`中。该定理需要$\mathcal{D}$中大小至多为`w`的极限，以及在`w`中小的hom集。@thm:aft-general是`isRightAdjoint_of_preservesLimits_of_solutionSetCondition`，其逆命题是`solutionSetCondition_of_isRightAdjoint`。逗号范畴$(X \downarrow G)$是`CategoryTheory.StructuredArrow X G`，证明经过`isRightAdjointOfStructuredArrowInitials`，它是@lem:aft-comma-initial。@thm:aft-initial是两个引理：从集合到一个对象的`has_weakly_initial_of_weakly_initial_set_and_hasProducts`，以及从一个对象到初始对象的`hasInitial_of_weakly_initial_and_hasWideEqualizers`。子对象是`CategoryTheory.Subobject`，良幂范畴是类`CategoryTheory.WellPowered`，余分离集是`CategoryTheory.ObjectProperty.IsCoseparating`。@thm:aft-special是`isRightAdjoint_of_preservesLimits_of_isCoseparating`，而@exr:aft-cocomplete是`hasColimits_of_hasLimits_of_isCoseparating`。伴随`stoneCechAdjunction`从类型到Stonean空间，即极不连通的紧豪斯多夫空间；空间到紧豪斯多夫空间的反射是`topToCompHaus`。

## 其他书籍

[@maclane1998，第V章] 证明了广义和特殊的伴随函子定理，步骤与@thm:aft-general和@thm:aft-special相同，并讨论了可表性定理。[@riehl2016，第4章] 用许多例子陈述了这些定理。[@leinster2014，第6章] 讨论了伴随、可表函子和极限的相互作用，并陈述了广义定理。

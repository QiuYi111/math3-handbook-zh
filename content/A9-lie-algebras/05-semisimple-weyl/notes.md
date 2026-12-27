---
title: 补充阅读
---

## 历史

韦伊于1925年用紧群上的积分和酉技巧证明了所有半单群的完全可约性 [@weyl1925]。该定理是代数命题，而第一个证明用了分析。1931年，学物理的学生卡西米尔把该算子作为群上的微分算子引入了它 [@casimir1931]。1935年，卡西米尔和范德瓦尔登把它用于第一个代数证明 [@casimirwaerden1935]。第5.5节的证明是后来一些书中更简短的证明，它先处理余维数为$1$的子模。第5.6节的第一个引理和第5.7节的第二个引理都以 J. H. C. 怀特海德命名。

## 后续用途

第六章需要本章的三个结果。抽象若尔当分解给出由半单元素组成的子代数。由@thm:ssla-preserve-jordan可知，这些元素在每个模上都以可对角化算子作用。由@cor:ssla-integer-eigenvalues可知，$L$中的三元组给出整数，这些整数成为嘉当矩阵的元素。第十一章和第十二章用韦伊定理把对一般模的研究归结为对不可约模的研究，并用卡西米尔元得到特征标公式。

在 Mathlib [@mathlib2026] 中，若尔当-谢瓦莱分解是`Module.End.exists_isNilpotent_isSemisimple`。对于完美域上具有非退化基灵形式的李代数，`LieAlgebra.IsKilling.isSemisimple_ad_of_mem_isCartanSubalgebra`表明嘉当子代数中的元素都是半单元素。卡西米尔元、@thm:ssla-weyl和@prop:ssla-whitehead目前还不在 Mathlib 中。

## 其他书籍

[@humphreys1972，第二章] 在第六章中沿相同思路证明韦伊定理，并在那里给出@prop:ssla-parts-in-l。[@erdmannwildon2006，第9章] 介绍抽象的乔丹分解，并在附录中证明韦伊定理。[@jacobson1962，第三章] 在特征为$0$的任意域上证明怀特黑德引理和利维定理。

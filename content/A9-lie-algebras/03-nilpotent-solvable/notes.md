---
title: 补充阅读
---

## 历史

李（Sophus Lie）通过无穷小变换研究变换群，这就是现在由李代数刻画的向量场。他与恩格尔合著的专著第一卷于1888年出版[@lie1888]。李把一个群称为可积的，如果它有一个子群链，使相应的微分方程可以用求积法求解。这类群正是本章所讲的可解群。李证明了这样的复变换群可以化为三角形式，这正是@thm:nsol-lie和@cor:nsol-triangular的内容。他还发现，直线上的向量场的李代数维数至多为$3$，即@exr:nsol-vector-fields的结果[@hawkins2000]。

基灵于1888年[@killing1888]开始对$\mathbb{C}$上的单李代数进行分类。他研究代数的最大可解理想，这是根的思想和@sec:nsol-semisimple中半单代数的起点。恩格尔在1890年7月写信给基灵，概述了@thm:nsol-engel的证明；他的学生乌姆劳夫在其1891年的博士论文中给出了完整证明[@hawkins2000]。

雅各布森把恩格尔定理推广到一般形式，适用于弱闭的幂零映射集合[@jacobson1962, 第二章]。@exr:nsol-weakly-closed沿用他的证明。

## 后续内容

第4章给出卡当判别法，用迹形式$\operatorname{tr}(xy)$检验可解性与半单性。其中一条说，在特征$0$下，$L$是半单的当且仅当其基灵型非退化，证明中用到@prop:nsol-no-abelian。第4章还证明，每个半单代数都是若干单理想的直和。第5章证明韦伊定理（完全可约性），并回到列维定理。第6章构造卡当子代数。它们是幂零子代数，因此会用到恩格尔定理和李定理中的权空间。

在 Mathlib [@mathlib2026] 中，这两个列分别是`LieAlgebra.derivedSeries`和`LieModule.lowerCentralSeries`。可解代数和幂零代数是`LieAlgebra.IsSolvable`和`LieRing.IsNilpotent`，根是`LieAlgebra.radical`。@lem:nsol-ad-of-nilpotent是`LieAlgebra.isNilpotent_ad_of_isNilpotent`，@thm:nsol-engel是`LieAlgebra.isNilpotent_iff_forall`。@thm:nsol-lie是`LieModule.exists_nontrivial_weightSpace_of_isSolvable`。本章意义下的半单代数是`LieAlgebra.HasTrivialRadical`，而`LieAlgebra.IsSemisimple`是第4章意义下的半单（单理想之和）。此外，@prop:nsol-no-abelian是`LieAlgebra.hasTrivialRadical_iff_no_abelian_ideals`。@prop:nsol-char-p和@prop:nsol-dim-three尚未收入 Mathlib。

## 其他书籍

[@humphreys1972, 第I、II章] 讨论可解代数和幂零代数，并在第3节和第4节中用与本章相同的归纳法证明恩格尔定理和李定理。[@erdmannwildon2006] 在第3章对低维代数进行分类，第4章讨论可解代数和幂零代数，第6章证明恩格尔定理和李定理。[@jacobson1962, 第II章] 在任意域上讨论相同的结果，包括弱闭集上的恩格尔定理。

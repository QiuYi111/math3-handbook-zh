---
title: 补充阅读
---

## 历史

弗罗贝尼乌斯于1898年引入诱导特征，并用特征的语言证明了@prop:hadj-frobenius-reciprocity的互反律[@frobenius1898]。1910年，他根据给定矩阵的初等因子，求出了与该矩阵可交换的矩阵空间的维数[@frobenius1910]。这正是@eq:hadj-commutant和@exr:hadj-frobenius1910的个数。艾伦伯格与麦克莱恩于1945年定义了函子和自然变换，以说明映射$V \to V^{**}$是自然的，而$V \cong V^*$不是[@eilenbergmaclane1945]。他们的例子包括特征群。对有限群$A$，特征群就是$\operatorname{Hom}(A, \mathbb{Q}/\mathbb{Z})$这个群，其中的元素是@exr:hadj-pontryagin。坎于1958年定义了伴随函子，并以阿贝尔群的张量积与 Hom 作为第一个例子[@kan1958]。他的论文发表后，诸如@thm:hadj-scalars和弗罗贝尼乌斯互反律这样的结果，都成了同一个思想的具体情形。

## 后续内容

第七章研究使这些函子正合的模：$P$是投射的，如果$\operatorname{Hom}(P, -)$正合；$E$是内射的，如果$\operatorname{Hom}(-, E)$正合；$N$是平坦的，如果$- \otimes N$正合。伴随关系把后两者联系起来：$\operatorname{Hom}(N, \mathbb{Q}/\mathbb{Z})$是内射的，当且仅当$N$是平坦的。A8 用诱导模和弗罗贝尼乌斯互反律，从子群的特征构造有限群的特征。$\operatorname{Ext}$是同调代数中的群，用来衡量$\operatorname{Hom}$不正合的程度。

在 Mathlib 中，@mathlib2026是`Module.Dual R M`的对偶模，@def:hadj-dual-module是`Module.Dual.eval`，$\mathrm{ev}$是`Module.evalEquiv`，即@prop:hadj-double-dual第二部分的同构。`dualTensorHom`是$\theta$在@thm:hadj-dual-tensor上的映射，`dualTensorHomEquiv`是有限生成投射$M$的同构。对于交换$R$，`TensorProduct.lift.equiv`、`TensorProduct.curry`和`TensorProduct.uncurry`给出@thm:hadj-adjunction。`ModuleCat.extendRestrictScalarsAdj`是交换环上的@thm:hadj-scalars，`Rep.indResAdjunction`是@prop:hadj-frobenius-reciprocity。`LinearMap.exact_lcomp_of_exact_of_surjective`是@thm:hadj-left-exact的一部分。@thm:hadj-commuting-dimension不在 Mathlib 中。

## 其他参考书

[@dummitfoote2004，10.5节] 讨论了 Hom、左正合性和投射模，并给出了$\mathbb{Z}$上的许多例子。[@lang2002，第 XVI 章] 给出了交换环上的张量-Hom 伴随关系，[@lang2002，第 III 章] 讨论了对偶模。[@lam1999，第 2 节和第 3 节] 研究了投射模和内射模，主要工具是 Hom 的正合性。

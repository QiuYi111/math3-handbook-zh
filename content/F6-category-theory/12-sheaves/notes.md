---
title: 补充阅读
---

## 历史

勒雷在1946年关于连续映射同调的笔记中引入了层（当时称 faisceaux），并提出了谱序列[@leray1946]。他的层把模分配给空间的闭集。卡坦的研讨班把定义转移到开集上，而@sec:shv-etale中的 étalé 空间成为定义层的一种标准方法。

塞尔关于凝聚层的论文把层引入代数几何，使用了扎里斯基拓扑以及正则函数层上的模范畴[@serre1955]。戈德曼的书使层理论及其上同调成为标准工具[@godement1958]。@prop:shv-exponential中的正合列是该上同调的长正合列的一个标准例子。

## 后续内容

G13 用空间上的环层构造概形，G7 研究代数簇上的正则函数，它们构成层。G4 研究流形上的光滑函数，它们也构成层；G5 把局部常值层与覆叠空间联系起来。层条件只依赖于覆盖。把开集换成具有覆盖概念的范畴中的对象，就得到位点上的层以及 Grothendieck 拓扑斯。

包`sheaf`实现了本章的算法，其测试检验了 Sierpiński 空间和跨度空间上@sec:shv-sheaves的计数。对于$3$个点上的全部$29$种拓扑，测试检验层化结果是一个层，且茎保持不变。

## Mathlib（玛斯利布）

在 Mathlib [@mathlib2026] 中，空间的开集是`TopologicalSpace.Opens`，预层是`TopCat.Presheaf`，层是`TopCat.Sheaf`，满足条件`TopCat.Presheaf.IsSheaf`。@thm:shv-equalizer 的等化子形式是`TopCat.Presheaf.isSheaf_iff_isSheafEqualizerProducts`。粘合形式是`TopCat.Presheaf.IsSheafUniqueGluing`，包含`TopCat.Sheaf.existsUnique_gluing`和`TopCat.Sheaf.eq_of_locally_eq`。

茎与元是`TopCat.Presheaf.stalk`和`TopCat.Presheaf.germ`，@prop:shv-germs-equal是`TopCat.Presheaf.section_ext`。@thm:shv-stalks-iso是`TopCat.Presheaf.isIso_iff_stalkFunctor_map_iso`和`TopCat.Presheaf.app_injective_iff_stalkFunctor_map_injective`。层空间是`TopCat.Presheaf.EtaleSpace`。层化是`TopCat.Presheaf.sheafify`，由元构成，具有`TopCat.Presheaf.toSheafify`、`TopCat.Presheaf.sheafifyStalkIso`，对于位面，还有`CategoryTheory.sheafificationAdjunction`。

连续映射的层是@prop:shv-continuous，以及`TopCat.sheafToTypes`和`TopCat.continuousLocal`。摩天楼层是`skyscraperSheaf`。直接像和逆像分别是`TopCat.Presheaf.pushforward`和`TopCat.Presheaf.pullback`，满足伴随关系`TopCat.Presheaf.pullbackPushforwardAdjunction`。@prop:shv-finite在预序的Alexandrov拓扑下的右Kan扩展是`Topology.IsUpperSet.isSheaf_of_isRightKanExtension`。

## 其他书籍

@tennison1975是预层、层、茎、étalé空间和层化的简要介绍。@maclanemoerdijk1992第二章讨论了空间上的集合层，包括直接像和逆像，这是通往拓扑斯的第一步。

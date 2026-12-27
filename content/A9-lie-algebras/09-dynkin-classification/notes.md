---
title: 补充阅读
---

## 历史

基灵发现了单李代数的列表。他的系列论文始于1888年[@killing1888]。第二篇 [@killing1888b]用到了基的整数，现在称为卡坦整数，并得到了代数$G_2$。他的证明有漏洞，他的列表中有两个秩为$4$的例外代数，其实是同一个代数。他在1894年的学位论文中给出了完整的证明，并发现这两个代数同构[@cartan1894]。霍金斯详细讲述了这段历史[@hawkins2000]，科尔曼描述了那篇关于分类的论文[@coleman1989]。

这些图到四十年后才出现。科克斯特用它们来研究由反射生成的群[@coxeter1934]。范德瓦尔登在1933年用几何方法分类了根系[@waerden1933]。丹金引入了单根，并画出了基的图[@dynkin1947]。有了这些，分类变得简短，定理@thm:dynk-diagrams的证明也遵循他的方法。

基灵和卡坦不得不分别处理每个例外代数。塞尔在1966年证明，@def:dynk-serre-relations中的关系式对每个卡坦矩阵都定义了一个代数[@serre1966]。格克在2017年用矩阵给出了一个简短的构造[@geck2017]。加布里埃尔在关于有向图的定理中再次发现了 A、D、E 这三种图[@gabriel1972]。贝兹解释了八元数如何与全部五个例外代数相联系[@baez2002]。

## 后续内容

第11章找出列表中各代数的模，第12章计算它们的特征和维数。两章都用到卡坦矩阵。对于更一般的整数矩阵，类似的关系导出无限维代数，即 A20 中的卡茨-穆迪代数。A19 证明了加布里埃尔定理。

在 Mathlib [@mathlib2026] 中，@def:dynk-cartan-matrix 的矩阵是 `RootPairing.Base.cartanMatrix`，索引顺序相同。Mathlib 将 @thm:dynk-cartan-determines 表述为 `RootPairing.Base.equivOfCartanMatrixEq`。矩阵 `CartanMatrix.A`、`CartanMatrix.B`、`CartanMatrix.C`、`CartanMatrix.D`、`CartanMatrix.E` 和 `CartanMatrix.F₄` 与我们的结果一致，只是数值上偏移了 $1$，因为 Lean 从 $0$ 开始计数。矩阵 `CartanMatrix.G₂` 是我们矩阵的转置，因此其第一个根是长根。

`Matrix.ToLieAlgebra`用矩阵$A$的塞尔关系定义李代数，但用的是$[H_i, E_j] = A_{ij}E_j$。在我们的记号中，这对应$A$的转置$C$的$L(C)$。因此，满足$n \geq 3$的`CartanMatrix.B`给出了我们这里类型$C_n$的关系。`RootPairing.GeckConstruction.lieAlgebra`是格克的构造。在我们使用的版本中，Mathlib 还没有图的分类、塞尔定理和单李代数的分类。之后的版本包含了图的分类，即`Matrix.IsFiniteCartan.hasDynkinType`。

## 其他书籍

[@humphreys1972，第III章]对图的分类给出了相同的证明，第18节证明了塞尔定理。[@erdmannwildon2006]详细给出了图的分类，但只陈述塞尔定理而不证明。[@serre1966]是这些关系式的来源。[@fultonharris1991]包含图的分类以及例外代数的构造。[@bourbaki1968]中的表格列出了每种类型对应的根、最高根和卡坦矩阵。

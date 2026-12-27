---
title: 补充阅读
---

## 历史

凯莱在 1854 年通过@thm:yon-cayley的左乘法证明了每个群都是一个置换群 [@cayley1854]。关于一个对象由映入它的映射所确定的证明，在一般范畴中是同一个论证。Yoneda 在 20 世纪 50 年代初发现了它。他 1954 年关于模的同调的论文用正合序列的类定义了群$\operatorname{Ext}^n$，如@exr:yon-ext；@thm:yon-lemma中的双射也在那里对模上的函子出现 [@yoneda1954]。Mac Lane 在巴黎听 Yoneda 讲了这条引理，并给它起了名字；他的书以@thm:yon-lemma的形式陈述了它 [@maclane1998]。Grothendieck 把可表示函子变成代数几何的主要工具，在那里空间是通过它的点函子来研究的。Kelly 证明了这条引理对充实范畴的情形成立，例如@exr:yon-enriched的线性范畴 [@kelly1982]。

泛性质比这条引理更早。自由群、张量积以及@ex:yon-universal中的分式域都是在 1950 年之前由人各自定义的，每一种的唯一性证明都一次次重新写出来。@thm:yon-unique是一个能涵盖它们全部的证明。

## 它去了哪里

第 5 章把极限和余极限定义为表示：一个图的极限表示它的锥的预层。@sec:yon-elements的元素范畴是那个从可表示预层构造一个预层的余极限的索引。第 6 章用 hom 集之间的自然双射定义伴随函子，而 Yoneda 引理表明伴随函子在相差自然同构的意义下唯一。第 12 章研究层，即带粘合条件的预层，例如@ex:yon-presheaves的连续函数预层。第 13 章解读本章的 Mathlib 名称。

包`yoneda`构建有限范畴上的预层，通过搜索列出自然变换，并构建元素范畴。借助它，@thm:yon-lemma和@thm:yon-elements变为有限测试。

在 Mathlib [@mathlib2026] 中，Yoneda 同构是 `CategoryTheory.yoneda : C ⥤ Cᵒᵖ ⥤ Type v`，`Yoneda.fullyFaithful` 表明它是满射且忠实的，如 @thm:yon-embedding 所示。@thm:yon-lemma 的双射是 `yonedaEquiv`，它将变换映射到其在 `𝟙 X` 处的值，且其在两个变量上的自然性是同构 `yonedaLemma`。协变版本分别是 `coyoneda` 和 `coyonedaEquiv`。一个预层 `F` 通过 `X` 的表示是结构 `F.RepresentableBy X`，带有自然双射 `homEquiv`，且 `F.IsRepresentable` 表明这样的表示存在。@thm:yon-unique 等于 `RepresentableBy.uniqueUpToIso`。元素范畴是 `Functor.Elements`，其字段为 `obj` 和 `val`。Mathlib 将箭头方向反过来：对于一个预层，从 `F.Elements` 到 `(X, x)` 的 `(Y, y)` 的态射是 `Y ⟶ X` 的 `C` 的态射。因此，@thm:yon-elements 的终对象在 Mathlib 中是初始对象，该定理是 `Functor.Elements.hasInitial_iff_isRepresentable`，带有 `Functor.Elements.isInitialOfRepresentableBy`。

## 其他书籍

[@maclane1998] 第三章第2节证明了Yoneda引理并讨论了普遍元素，第三章第1节则处理普遍箭头。[@riehl2016] 第二章详细介绍了可表函子、Yoneda引理以及范畴的元素，包含许多例子。[@leinster2014] 第四章以初等方法给出了相同例子的说明。[@kelly1982] 给出了富集范畴中的引理。

---
title: 补充阅读
---

## 历史

庞加莱在1900年研究了连续群的无穷小变换。他指出，这些关系能把它们中的每个多项式化为唯一的标准形[@poincare1900a]。他的标准形是@exr:pbw-poincare的对称张量。1937年，伯克霍夫和维特证明了域上李代数的这个定理，没有提及更早的工作[@tonthattran1999]。伯克霍夫像@alg:pbw-rewrite那样重写词，并证明两种重写方式总会重合[@birkhoff1937]。维特利用了对称群中对换之间的关系。在同一篇论文中，他把自由李代数嵌入自由结合代数，得到了第10.6节的公式[@witt1937a]。1956年，嘉当和艾伦伯格称其为庞加莱-维特定理；三人全名的叫法似乎来自1960年布尔巴基的著作[@tonthattran1999]。格里维尔详细讲述了这段历史[@grivel2004]。

## 它去了哪里

第11章用PBW基构造Verma模，它们是$U(L)$对左理想取商得到的。A10同调代数用它来计算李代数的上同调。

在 Mathlib [@mathlib2026] 中，代数是 `UniversalEnvelopingAlgebra`，对应的映射是 `UniversalEnvelopingAlgebra.ι`。@thm:pbw-universal 等于 `UniversalEnvelopingAlgebra.lift`，带有 `UniversalEnvelopingAlgebra.ι_comp_lift` 和 `UniversalEnvelopingAlgebra.lift_unique`。自由李代数是 `FreeLieAlgebra`，具有性质 `FreeLieAlgebra.lift`。@thm:pbw-free-envelope 的第一部分是 `FreeLieAlgebra.universalEnvelopingEquivFreeAlgebra`。@thm:pbw-theorem、@prop:pbw-witt 和 @prop:pbw-center-sl2 尚未包含在 Mathlib 中。

## 其他书籍

[@humphreys1972]第V章第17节借助对多项式的同一作用证明了PBW定理。第18节用该定理处理Serre关系。[@jacobson1962]第V章处理任意域上的包络代数和自由李代数，包括特征$p$的情形。

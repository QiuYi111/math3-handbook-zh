---
title: 补充阅读
---

## 历史

克鲁尔于1928年在一篇关于素理想链的论文中证明了主理想定理@krull1928b。他的证明使用了符号幂，正如@sec:kpit-principal中的证明一样。十年后，他引入了局部环，称之为 Stellenringe，并研究了它们的维数@krull1938。Beachy 和 Weakley 在不必是诺特环的环中沿用了克鲁尔的论证@beachyweakley1984，正如@exr:kpit-krull-argument所做的那样。@sec:kpit-examples中的无限维诺特环是 Nagata 构造的@nagata1962。

## 后续内容

第9章证明，诺特局部环的维数等于一个定义理想所需的最少生成元个数。它把@thm:kpit-converse第2部分中的元素称为参数系。第11章研究@eq:kpit-embedding-bound中取等号的局部环，也就是正则局部环。第12章证明，对平坦映射，@prop:kpit-fibre-dimension中的等号成立。

在 Mathlib [@mathlib2026] 中，理想的高度是 `Ideal.height`，其值属于 `ℕ∞`。素理想的高度是相同的函数，因为素理想的定义本身是私有的。`Ideal.finiteHeight_of_isNoetherianRing` 给出了诺特环中的有限高度。@prop:kpit-avoidance 等于 `Ideal.subset_union_prime`，以更强形式的 @exr:kpit-avoidance 表示。@thm:kpit-principal 等于 `Ideal.height_le_one_of_isPrincipal_of_mem_minimalPrimes`，@exr:kpit-nonzerodivisor 等于 `Ideal.height_span_singleton_eq_one_of_mem_nonZeroDivisors`。@thm:kpit-height 等于 `Ideal.height_le_card_of_mem_minimalPrimes_span_finset`，其中 `Ideal.height_le_spanFinrank` 和 `Ideal.height_le_spanRank` 表示生成元的个数 `Submodule.spanFinrank`。@cor:kpit-local-finite 等于 `ringKrullDim_le_spanFinrank_maximalIdeal`，伴有 `IsLocalRing.maximalIdeal_height_eq_ringKrullDim`。@exr:kpit-converse-ideals 的情况 $i = n$ 是 `Ideal.exists_spanRank_eq_and_height_eq`。@thm:kpit-polynomial 等于 `Polynomial.ringKrullDim_of_isNoetherianRing`，且主理想域若不是域，则其维数为 $1$（由 `IsPrincipalIdealRing.ringKrullDim_eq_one` 得出）。@prop:kpit-fibre-dimension 的不等式为 `Ideal.height_le_height_add_of_liesOver`，且在向下传递时取等号为 `Ideal.height_eq_height_add_of_liesOver_of_hasGoingDown`。@prop:kpit-ufd 等于 `UniqueFactorizationMonoid.iff_forall_isPrincipal_of_height_eq_one`。我们在 Mathlib 中未找到关于 @prop:kpit-height-dim 的理想陈述。

## 其他书籍

@atiyahmacdonald1969将该定理作为诺特局部环维数理论的一部分来讲。@eisenbud1995有一章讲主理想定理和参数系。@matsumura1986有一章讲维数理论。

---
title: 补充阅读
---

## 历史

Remak 于1911年证明，有限群分解为不可分解群的直积在同构意义下是唯一的 [@remak1911]。Krull 于1925年将此结果推广到满足链条件的带算子的阿贝尔群，用本章的语言说，这就是有限长度的模 [@krull1925]。Schmidt 于1928年给出了对不必是阿贝尔的带算子的群情形的证明 [@schmidt1928]。Noether 早在1921年就已使用了理想上的升链条件 [@noether1921]，链条件从此成为该理论的基本框架。

Fitting 于1933年在其关于群的自同态环的研究中证明了@thm:flen-fitting的引理 [@fitting1933]。Azumaya 于1950年发现，唯一性证明只需假设各个直和项的自同态环是局部环；他证明了该定理在这种形式下对任意大小的直和都成立 [@azumaya1950]。

## 它去了哪里

第10章研究简单模和半单模，即其合成列分裂的模。第11章利用环作为自身模的长度来证明 Artin–Wedderburn 定理，第12章证明左阿廷环是左诺特环。在 A7 中，诺特局部环上的模的长度用来度量重数，而阿廷环是维数为零的环。A8 分解有限群的表示。当域的特征整除群的阶时，直和项不可分解但不一定是简单的，而@thm:flen-krull-schmidt仍保证它们的唯一性。

在 Mathlib [@mathlib2026] 中，`IsArtinian` 等于 @def:flen-artinian-module，`IsNoetherian` 是诺特条件。`Module.length` 等于 @def:flen-length，值在 $\mathbb{N} \cup \{\infty\}$ 上，`isFiniteLength_iff_isNoetherian_isArtinian` 等于 @thm:flen-finite-length，用于谓词 `IsFiniteLength`。`Module.length_eq_add_of_exact` 等于 @thm:flen-length-additive。`CompositionSeries.jordan_holder` 等于 @thm:flen-jordan-holder，适用于每个具有结构 `JordanHolderLattice` 的格。`LinearMap.eventually_isCompl_ker_pow_range_pow` 等于 @thm:flen-fitting，`IsLocalRing` 等于 @def:flen-local-ring，以 @exr:flen-local-one-minus 第一部分的形式出现。我们在该 Mathlib 中未找到克鲁尔-施密特定理，因此 @thm:flen-krull-schmidt 是该处的新内容。

## 其他书籍

@lam2001第19节讨论局部环、菲廷引理以及 Krull–Schmidt–Azumaya 定理。@andersonfuller1992第3章讨论链条件、长度以及模的分解。

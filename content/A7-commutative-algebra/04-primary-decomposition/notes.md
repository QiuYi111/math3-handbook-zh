---
title: 补充阅读
---

## 历史

Lasker于1905年证明，复系数或整数系数多项式环中的每个理想都是有限个准素理想的交 [@lasker1905]。Macaulay 1916年的专著研究了多项式理想的这类分解，他称之为模系统 [@macaulay1916]。该书给出了Lasker定理的一个新证明：秩为$r$、由$r$个多项式生成的理想是无混杂的，这是@exr:pdec-macaulay的主题。Noether 1921年的论文使这一理论不再局限于多项式 [@noether1921]。她由升链条件推出理想可分解为不可约理想，并证明不可约理想是准素的。她的论文还证明了：在最短分解中，根与孤立成分是唯一的。

## 它在书中的位置

第7章利用@def:pdec-symbolic-power的符号幂和第3章的长度证明了克鲁尔主理想定理。第13章用格罗布纳基计算理想的交，这是通用分解算法的基础步骤。@sec:prsp-irreducible的极小素理想在这里再次出现，作为孤立素理想；而@sec:lclz-support的支撑则表现为关联素理想的闭包。

在 Mathlib [@mathlib2026] 中，准素理想是`Ideal.IsPrimary`，满足`Ideal.isPrimary_iff`，并且由`Ideal.isPrime_radical`知其根为素理想。两个理想的@lem:pdec-intersection是`Ideal.IsPrimary.inf`，且@prop:pdec-maximal-radical是`Ideal.isPrimary_of_isMaximal_radical`。准素子模是`Submodule.IsPrimary`，不可约的满足`InfIrred`。@prop:pdec-irreducible-primary的第2部分是`InfIrred.isPrimary`，第1部分由`exists_infIrred_decomposition`推出。分解的存在性是`IsLasker`，对诺特模是`Submodule.isLasker`，而`Submodule.IsLasker.exists_isMinimalPrimaryDecomposition`使其极小，其意义见`Submodule.IsMinimalPrimaryDecomposition`。@thm:pdec-first-uniqueness以@cor:pdec-modules的形式是`Submodule.IsMinimalPrimaryDecomposition.image_radical_eq_associated_primes`。该库给出了@exr:pdec-second-uniqueness针对孤立集合的版本，即`Submodule.IsMinimalPrimaryDecomposition.comap_localized₀_eq_iInf`。关联素理想是`IsAssociatedPrime`和`associatedPrimes`，并有`associatedPrimes.nonempty`和`associatedPrimes.finite`。其中的$\mathfrak{p}$是零化子$\operatorname{Ann}(x)$的根。在诺特环上，由`isAssociatedPrime_iff`可知，这就是@def:pdec-associated-prime的概念。@thm:pdec-zero-divisors是`biUnion_associatedPrimes_eq_zero_divisors`，而@prop:pdec-ass-exact的第1部分是`associatedPrimes.subset_of_injective`，满足`associatedPrimes.subset_union_of_exact`。@prop:pdec-ass-decomposition的一个特例是`associatedPrimes.eq_singleton_of_isPrimary`。对于@thm:pdec-ass-supp，`Ideal.IsMinimalPrimaryDecomposition.minimalPrimes_subset_image_radical`给出了理想的一个包含关系。

## 其他书籍

@atiyahmacdonald1969第4章讨论准素分解及两个唯一性定理，且不假定链条件；@atiyahmacdonald1969第7章补充了诺特环的情形。@eisenbud1995中“关联素理想与准素分解”一章从关联素理想出发，并始终以模为研究对象。@matsumura1986用几页篇幅讨论了模的关联素理想和准素分解。

---
title: 补充阅读
---

## 历史

希尔伯特1890年的论文包含基定理和他的合冲理论[@hilbert1890]。作为应用，它给出了本章背后的定理。对齐次理想$I$，数出使次数为$n$的形式属于$I$的独立线性条件。当$n$很大时，它们的个数是$n$的多项式。这个数是商环模$I$的希尔伯特函数。他的证明用自由模来分解理想，A10沿这条路线继续。这里使用的对生成元的归纳更短，并且对阿廷环也适用。克鲁尔于1938年从素理想链建立了局部环维数理论[@krull1938]。谢瓦莱1943年的论文研究了局部环的拓扑和完备化[@chevalley1943]。萨缪尔通过定义理想的各次幂的商环的长度来定义该理想的乘数，并把它用于簇的交[@samuel1951]。塞尔的演讲把这些数写成同调模长度的交错和，并用Tor定义了交乘数[@serre1965]。

## 它去了哪里

A6 在长度一章结尾时提到，长度衡量的是重数。@prop:hsam-plane-curve延续了这一观点。第11章研究满足@eq:hsam-embedding中等号成立的局部环，即正则环，它们的重数为$1$。第13章通过初理想计算希尔伯特函数。A16 研究Cohen-Macaulay环，在这些环中，对于由参数系生成的理想$\mathfrak{q}$，有$e(\mathfrak{q}, A) = \ell(A/\mathfrak{q})$。射影变种的次数以及G7中的贝祖定理来自希尔伯特多项式。

在 Mathlib [@mathlib2026] 中，分次环是 `GradedRing`，并且是基环上的 `GradedAlgebra`。齐次理想是 `Ideal.IsHomogeneous`，或是 `HomogeneousIdeal` 的一个项，而形式是 `MvPolynomial.IsHomogeneous`。级数的多项式是 $p(t)/(1 - t)^d$，即 `Polynomial.hilbertPoly`，并满足 `Polynomial.existsUnique_hilbertPoly`。该文件还给出了它的次数，`Polynomial.natDegree_hilbertPoly_of_ne_zero_of_rootMultiplicity_lt`，如 @thm:hsam-hilbert 的第 3 部分所述。长度是 `Module.length`，取值于 `ℕ∞`，且由 `Module.length_eq_add_of_exact` 可知它具有可加性。极大理想和剩余域分别是 `IsLocalRing.maximalIdeal` 和 `IsLocalRing.ResidueField`。不等式 @eq:hsam-embedding 是 `ringKrullDim_le_spanFinrank_maximalIdeal`，其中右边是 $\mathfrak{m}$ 的最小生成元个数。等式 $\dim A = \delta(A)$ 以高度的语言表述。将 `Ideal.exists_finset_card_eq_height_of_isNoetherianRing` 和 `Ideal.height_le_iff_exists_minimalPrimes` 应用于 $\mathfrak{m}$，并满足 `IsLocalRing.maximalIdeal_height_eq_ringKrullDim`。@prop:hsam-hypersurface 的第 3 部分是 `ringKrullDim_quotient_span_singleton_succ_eq_ringKrullDim`。我们在库中没有找到关于模的希尔伯特定理、希尔伯特-萨姆函数、局部环的参数系或重数的结果，因此这些将是新的。

## 其他书籍

[@atiyahmacdonald1969] 在几页内容中也采用了相同的方法。[@eisenbud1995] 第十一章“维数与希尔伯特-萨姆塞尔多项式”提供了许多来自几何学的例子。[@matsumura1986] 第14节进一步探讨了参数系与乘性，并将一个理想与其中包含的参数理想的集合进行比较。

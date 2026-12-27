---
title: 补充阅读
---

## 历史

希尔伯特于1893年在一篇关于不变量的论文中证明了零点定理 [@hilbert1893]。他针对齐次多项式陈述该定理，并用结式逐个消去变量，正如@exr:nlst-hilbert所做的那样。同一篇论文还包含诺特正规化的齐次形式。@stevens2023详细讨论了这一证明和其他早期证明。

拉比诺维奇在一篇仅十三行的论文中从弱形式推出了强形式 [@rabinowitsch1930]。诺特在特征 $p$ 下使用正规化方法研究有限群的不变量 [@noether1926]。1947年，扎里斯基给出了一个证明，它依赖于他自己的引理 [@zariski1947b】。1951年，克鲁尔 [@krull1951] 和戈德曼 [@goldman1951] 各自独立研究了每个素理想都是极大理想之交的环，并证明了 @prop:nlst-jacobson。克鲁尔以雅各布森的名字命名这些环，戈德曼则称它们为希尔伯特环。[@goelpatilverma2018] 综述了这些定理，并给出了 @exr:nlst-uncountable 的证明。

赫尔曼1926年的论文首次给出了证书中次数的上界 [@hermann1926]。传记 [@reid1970] 讲述了希尔伯特及其时代的故事。

## 它去了哪里

第七章通过定义素理想的方程个数来研究其高度。第九章再用两种方法测度局部环的维数，第十三章用格罗布纳基代替 @alg:nlst-certificate 中的搜索。

在 Mathlib [@mathlib2026] 中，仿射代数是 `Algebra.FiniteType`；对任意雅各布森基环，@thm:nlst-zariski 是 `finite_of_finite_type_of_isJacobsonRing`。@thm:nlst-weak 的第 1 部分是 `MvPolynomial.isMaximal_iff_eq_vanishingIdeal_singleton`，@thm:nlst-strong 是 `MvPolynomial.vanishingIdeal_zeroLocus_eq_radical`。@prop:nlst-finite-field-normalization 是 `exists_finite_inj_algHom_of_fg`。超越次数是 `Algebra.trdeg`，雅各布森环是 `IsJacobsonRing`。@thm:nlst-noether-normalization 中的线性变量替换，以及此处列出的 @thm:nlst-dimension、@prop:nlst-catenary 和 @prop:nlst-z-residue，都是库里的新内容。

## 其他书籍

[@atiyahmacdonald1969] 在正文中证明了扎里斯基引理，把正规化和强形式留作习题。[@eisenbud1995] 的“整依赖与零点定理”一章从一开始就使用雅各布森环。[@matsumura1986] 将该定理与仿射代数的维数放在一起讨论。

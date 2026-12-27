---
title: 补充阅读
---

## 历史

诺特1921年关于环的理想论论文将交换环的理想及其链条件作为主要研究对象[@noether1921]。克鲁尔以素理想作为基本概念。1928年，他研究了素理想的链，并证明了主理想定理，这标志着维数理论的开端[@krull1928b]。1929年，他通过环的良序性证明了每个真理想都包含在一个极大理想中[@krull1929]。@thm:prsp-nilradical的证明采用了同样的思想，形式为扎恩引理。所有素理想的集合作为拓扑空间是后来从代数几何中引入的。穆福德的《红皮书》将$\operatorname{Spec}\mathbb{Z}[x]$描绘为一条直线$\operatorname{Spec}\mathbb{Z}$上的平面，即@fig:prsp-opening的图示[@mumford1999]。1969年，霍奇斯特发现哪些拓扑空间是环的谱[@hochster1969]。

## 后续内容

第2章为谱中的每个点赋予一个局部环，并求出分式环的素理想。第6章证明零点定理，它刻画了代数闭域$k$上$\operatorname{Spec} k[x_1, \dots, x_n]$的闭点，并计算出$\dim k[x_1, \dots, x_n] = n$。第7章证明主理想定理，并说明诺特环的素理想具有有限的高度。

在 Mathlib [@mathlib2026] 中，谱是 `PrimeSpectrum`，其拓扑是 `PrimeSpectrum.zariskiTopology`。集合 $V(I)$ 和 $D(f)$ 分别是 `PrimeSpectrum.zeroLocus` 和 `PrimeSpectrum.basicOpen`。@prop:prsp-functorial 的映射是 `PrimeSpectrum.comap`，而 @thm:prsp-nilradical 是 `nilradical_eq_sInf`。@thm:prsp-correspondence 与 `PrimeSpectrum.vanishingIdeal_zeroLocus_eq_radical` 由 `PrimeSpectrum.zeroLocus_vanishingIdeal_eq_closure` 刻画。@thm:prsp-irreducible 是 `PrimeSpectrum.isIrreducible_iff_vanishingIdeal_isPrime`。极小素理想是 `Ideal.minimalPrimes`，克鲁尔维数是 `ringKrullDim`，高度是 `Ideal.height`；对素理想 `p : PrimeSpectrum R`，其高度是 `Order.height p`，可由 `PrimeSpectrum.height_eq_orderHeight` 得到。@prop:prsp-dim-zx 目前尚未以这种形式出现在 Mathlib 中。

## 其他书籍

［@atiyahmacdonald1969，第1章］证明了根零理想与根理想的相关性质，其第1章的习题发展了 Zariski 拓扑。［@eisenbud1995，第1章］将该主题追溯到数论与几何，并把理想与代数簇联系起来。［@matsumura1986，第2章］讨论了谱，并涉及维数理论的初步内容。

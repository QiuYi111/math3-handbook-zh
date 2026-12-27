---
title: 补充阅读
---

## 历史

莫利安于1893年研究了$\mathbb{C}$上有限维的超复数系[@molien1893]。他证明：简单系（没有真同态像）是全矩阵代数。卡坦于1898年用其他方法得到了相同结果，也处理了实数情形[@cartan1898]。在$\mathbb{C}$上，这就是@cor:artw-closed。

韦德伯恩于1908年证明：任意域上的有限维代数都有最大幂零理想，如@exr:artw-wedderburn1908所示。商环是简单代数的乘积，每个简单代数都是除环上的矩阵代数[@wedderburn1908]。阿廷于1927年把有限维条件换成左理想上的两个链条件@artin1927。这一步把@thm:artw-wedderburn和@thm:artw-artin-wedderburn推广到了环。霍普金斯于1939年证明：降链条件推出升链条件@hopkins1939，所以降链条件就足够了。@lem:artw-brauer中借助幂等元的证明沿用布劳尔的思路。里费尔于1965年给出了@prop:artw-rieffel的简短证明@rieffel1965。

## 后续内容

第12章介绍雅各布森根$J(R)$。对左阿廷环，它就是最大幂零理想，且$R/J(R)$是半单的，这推广了@exr:artw-wedderburn1908。A8证明每个有限群的马施克定理，并用特征标研究$\mathbb{C}[G]$的因子$M_{n_i}(\mathbb{C})$。在那里，@thm:artw-sum-of-squares变成了$|G| = \sum \chi_i(1)^2$。

在 Mathlib [@mathlib2026] 中，`IsSimpleRing`即@def:artw-simple-ring，实例`IsSimpleRing.matrix`配以`DivisionRing.isSimpleRing`证明了@thm:artw-matrix-simple的第一部分。`TwoSidedIdeal.orderIsoMatrix`即@prop:artw-matrix-ideals。`IsSimpleRing.tfae`和`IsSimpleRing.isSemisimpleRing_iff_isArtinianRing`表明，单环为半单环当且仅当它是阿廷环。`IsSimpleRing.exists_ringEquiv_matrix_divisionRing`和`IsSimpleRing.exists_ringEquiv_matrix_end_mulOpposite`即@thm:artw-wedderburn。`IsSemisimpleRing.exists_ringEquiv_pi_matrix_divisionRing`、`IsSemisimpleRing.exists_algEquiv_pi_matrix_divisionRing`和`isSemisimpleRing_iff_pi_matrix_divisionRing`即@thm:artw-artin-wedderburn，而`IsSemisimpleRing.exists_algEquiv_pi_matrix_of_isAlgClosed`即@cor:artw-closed。`IsArtinianRing.isSemisimpleRing_of_isReduced`证明了@thm:artw-commutative的第二部分；`IsArtinianRing.equivPi`把既约交换阿廷环写成本身剩余域的乘积$R/\mathfrak{m}$。`IsArtinianRing.isSemisimpleRing_iff_jacobson`是用雅各布森根表述的@thm:artw-no-nilpotent的一种形式。Mathlib 中没有：里费尔定理、布劳尔引理、韦伊代数，以及以幂零左理想形式表述的@thm:artw-sum-of-squares和@thm:artw-no-nilpotent。

## 其他书籍

[@lam2001] 在第3节证明了韦德伯恩定理和阿廷-韦德伯恩定理，给出布劳尔引理和许多例子。[@andersonfuller1992] 用模的方法处理该定理，涉及基座和半单模的自同态环。

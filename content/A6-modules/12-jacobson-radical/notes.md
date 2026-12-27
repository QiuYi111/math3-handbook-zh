---
title: 补充阅读
---

## 历史背景

雅各布森于1945年对任意环（无论是否有$1$）用拟正则元定义了根[@jacobson1945]，如@exr:jrad-jacobson1945所述。对于有$1$的环，这个根是极大右理想的交；该论文证明了左、右两种形式一致。这就是@thm:jrad-characterizations的最后一部分。早期的根是代数或阿廷环的幂零理想，如@exr:artw-wedderburn1908所述。

霍普金斯在1939年[@hopkins1939]、莱维茨基在1940年[@levitzki1940]独立证明了：当环有$1$时，单边理想上的极小条件蕴含极大条件。这就是@thm:jrad-hopkins-levitzki。@exr:jrad-hopkins1939说明了为什么需要$1$。

中山1951年的笔记[@nakayama1951]指出，对于不必交换的环，@thm:jrad-nakayama成立。该笔记指出克鲁尔和阿祖马亚曾给出早期形式。同年阿祖马亚的论文[@azumaya1951]在一般情形下使用了这个引理。有些书把这一结果称为克鲁尔–阿祖马亚–中山引理。

## 后续内容

A7 经常在交换局部环上使用中山引理。它用于界定生成元的个数，证明局部环上的有限生成投射模是自由的（@prop:jrad-local-free），并导出局部环的维数$\dim_k \mathfrak{m}/\mathfrak{m}^2$。A8 研究群代数$k[G]$，其中$\operatorname{char} k$整除$|G|$。在那里，根不是$0$，而@def:jrad-principal-indecomposable的主不可分解模是模表示论中的投射模。

在 Mathlib [@mathlib2026] 中，`Ring.jacobson R`是@def:jrad-jacobson-radical，定义为`Module.jacobson R R`，即极大左理想的交。对任意环，`Ideal.jacobson I`是包含$I$的极大左理想的交。`Ideal.mem_jacobson_iff`说，$x \in \operatorname{jacobson}(I)$当且仅当对每个$y$都存在$z$使得$zyx + z - 1 \in I$，这是@thm:jrad-characterizations的条件 3 的一种形式。对任意环，`IsNilpotent.isUnit_one_sub`是@prop:jrad-unit-criterion的第 1 部分。对交换环，`Ideal.isUnit_of_sub_one_mem_jacobson`说，如果$r - 1 \in J(R)$，则$r$是单位，这是第 2 部分的情形。`IsLocalRing.ringJacobson_eq_maximalIdeal`说，交换局部环的`Ring.jacobson R`是它的极大理想。

`Submodule.FG.eq_bot_of_le_jacobson_smul`是@thm:jrad-nakayama的第一部分，对任意环成立。

`IsArtinianRing.isNilpotent_jacobson`是@thm:jrad-artinian-nilpotent的第一部分。类型`IsSemiprimaryRing`要求$R/J(R)$半单且$J(R)$幂零。`IsSemiprimaryRing.isNoetherian_iff_isArtinian`说，这样的环上的模是诺特的当且仅当它是阿廷的。`IsArtinianRing.tfae`补充说，在左阿廷环上，这当且仅当该模是有限生成的，或具有有限长度。这就是@thm:jrad-hopkins-levitzki；其中一个实例给出最后一部分，即$R$是左诺特环。`IsArtinianRing.isSemisimpleRing_iff_jacobson`说，左阿廷环是半单的当且仅当$J(R) = 0$，这与@thm:jrad-semisimple-quotient相符。

对于核由幂零元组成的环映射$f$，`exists_isIdempotentElem_eq_of_ker_isNilpotent`提升像中的幂等元，如@thm:jrad-lifting-idempotents所述。`CompleteOrthogonalIdempotents.lift_of_isNilpotent_ker`是@prop:jrad-lift-orthogonal，而`existsUnique_isIdempotentElem_eq_of_ker_isNilpotent`是@exr:jrad-lift-conjugate的第一部分。Mathlib 中没有的是：对不必交换的环成立的@prop:jrad-minimal-generators、@prop:jrad-finite-dimensional的迹判别法、$a \mapsto 3a^2 - 2a^3$这一步骤本身，以及@prop:jrad-pim-simple。

## 其他书籍

[@lam2001]在第2章讨论根，例子很多；在第7章讨论幂等元的提升。[@andersonfuller1992]讨论环和模的根，并在幂等元可提升的环上建立主不可分解模的理论。

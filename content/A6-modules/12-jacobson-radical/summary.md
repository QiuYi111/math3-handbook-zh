---
title: 本章小结
---

- 雅各布森根$J(R)$是所有极大左理想的交（@def:jrad-jacobson-radical）。它等于使每个简单模都为零的$x$的集合，也等于使每个$r$都满足$1 - rx$为单位元的元素集合；它是一个双边理想，右雅各布森根也相同（@thm:jrad-characterizations）。例如$J(\mathbb{Z}/72) = (6)$与$J(\mathbb{Z}) = 0$。
- 如果$x$是幂零元，$1 - x$是单位，且$u$是单位当且仅当它在$R/J(R)$中的像为一（@prop:jrad-unit-criterion）。$J(R/J(R)) = 0$（@prop:jrad-quotient）。
- 一个零理想包含在$J(R)$（@def:jrad-nil-ideal，@prop:jrad-nil-in-radical）中。$J(T_n(k))$是严格上三角矩阵（@prop:jrad-triangular），且$J(k[C_n]) = (t^m - 1)$对于$n = qm$，当$q$是$p = \operatorname{char} k$的幂时，以及$p \nmid m$（@prop:jrad-group-algebra）。
- 中山引理：若有限生成模$M$满足$J(R)M = M$，则$0$（@thm:jrad-nakayama）。$M/J(R)M$的生成元可提升为$M$的生成元（@cor:jrad-lift-generators）。在局部环上，最小生成集是$M/\mathfrak{m}M$的基的提升（@prop:jrad-minimal-generators），且有限生成射影模是自由模（@prop:jrad-local-free）。
- 对于左阿廷环，$J(R)$是幂零的（@thm:jrad-artinian-nilpotent），且$R/J(R)$是半单的（@thm:jrad-semisimple-quotient）。对于有限维代数，$x \in J(A)$当且仅当每个$ax$幂零；当特征为$0$时，可用迹检验判定$J(A)$（@prop:jrad-finite-dimensional，@alg:jrad-radical）。
- 简单模之和是阿廷模或诺特模，当且仅当它是有限和（@lem:jrad-semisimple-chains）。因此，在左阿廷环上一个模是阿廷模当且仅当它是诺特模，此时它具有有限长度。特别地，该环是左诺特环（@thm:jrad-hopkins-levitzki）。
- 幂等元可模一个幂零理想提升，提升公式为$a \mapsto 3a^2 - 2a^3$（@thm:jrad-lifting-idempotents，@alg:jrad-lift），完全正交集也可提升（@prop:jrad-lift-orthogonal）。对于左阿廷环，映射$P \mapsto P/J(R)P$把主不可分解模与简单模一一对应（@def:jrad-principal-indecomposable，@prop:jrad-pim-simple）。

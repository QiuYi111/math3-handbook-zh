---
title: 补充阅读
---

## 历史

拉格朗日和高斯研究了二次型在整数点处的最小值。1831年，高斯评论了 Seeber 关于三元形式的书。他用一个代数恒等式证明了约化形式三个对角系数的乘积至多是行列式的两倍。这给出了空间中格的精确界，即@exr:geon-dense的类似物。他还赋予这些形式几何意义，把它们看作空间中等距的点[@gauss1831a]。

埃尔米特发现了任意多个变量的形式的界。在1857年的一封信中，他用这些界证明了：给定次数和判别式的方程只产生有限多个无理数[@hermite1857]。他的方程系数在$\mathbb{Z}[i]$中。@sec:geon-hermite以他的名字命名。

闵可夫斯基用体积代替了形式。1891年，他在格的每个点周围放置全等的体，如@sec:geon-opening所示，并证明了每个域$K \neq \mathbb{Q}$的判别式都有素因子。他指出 Kronecker 已经陈述过这一点，但没有人发表过证明[@minkowski1891]。他的书 *Geometrie der Zahlen* 包含关于凸体的定理、关于线性形式的定理及其在判别式上的应用[@minkowski1896]。他在序言中说，关于椭球的证明只用到它的表面处处不凹，并且有中心。

Blichfeldt 发现了现在通常作为第一步的引理[@blichfeldt1914]。他的表述针对的是区域经过适当平移后覆盖的格点数目。

## 它通向哪里

第6章将@thm:geon-small-element与类群结合起来。于是每个类都包含一个范数至多为$M_K$的理想，所以类群是有限的。第7章使用体积固定、在一个方向上很长的长方体（如@sec:geon-hermite所示）来找单位。第10章会在$K$的ζ函数的留数中再次遇到共体积$2^{-r_2}\sqrt{\lvert d_K \rvert}$，因为它计算大区域中的格点，如@exr:geon-circle所示。

在 Mathlib [@mathlib2026] 中，格是生成类 `IsZLattice` 的离散子群。@lem:geon-blichfeldt 等于 `MeasureTheory.exists_pair_mem_lattice_not_disjoint_vadd`，@thm:geon-minkowski 等于 `MeasureTheory.exists_ne_zero_mem_lattice_of_measure_mul_two_pow_lt_measure`。两者均使用勒贝格测度。对于数域，存在 `NumberField.mixedEmbedding.covolume_integerLattice` 和 `NumberField.mixedEmbedding.covolume_idealLattice`，分别对应 @thm:geon-covolume 的两个部分，以及 `NumberField.exists_ne_zero_mem_ideal_of_norm_le_mul_sqrt_discr` 对应 @thm:geon-small-element。`NumberField.abs_discr_gt_two` 和 `NumberField.finite_of_discr_bdd` 表示关于判别式的两个定理。第一个定理说明 $\lvert d_K \rvert > 2$ 对于 $K \neq \mathbb{Q}$，这也可由 @eq:geon-lower 推出。

## 其他书籍

[@stewarttall2015] 是一本面向本科生的教材，内容从代数数开始，直至类群，并将其应用于费马大定理。[@marcus2018, Chapter 5] 从数环的格出发，推导到类群和单位。[@neukirch1999, Chapter I] 使用了另一种体积的归一化方式（@pit:geon-normalization）。

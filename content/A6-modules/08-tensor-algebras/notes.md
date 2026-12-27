---
title: 补充阅读
---

## 历史

格拉斯曼1844年的扩张理论构造了反交换的向量积，由此得到空间的外代数 [@grassmann1844]。哈密顿于1843年发现四元数，并于1844年发表，其中$i^2 = j^2 = k^2 = ijk = -1$ [@hamilton1844]。克利福德于1878年将这两个思想结合起来 [@clifford1878]。他的代数$\operatorname{Cl}(\mathbb{R}^n, -x_1^2 - \dots - x_n^2)$由$\mathbb{R}$、$\mathbb{C}$和$\mathbb{H}$构成，如@exr:talg-clifford1878所示。

Fitting于1936年引入了子式理想，用于史密斯标准形不成立的那些环 [@fitting1936]。布尔巴基把交换环上模的张量代数、对称代数和外代数写成本章的形式，用泛性质代替基 [@bourbaki1989]。

## 后续内容

分卷A9把李代数$\mathfrak{g}$的普遍包络代数构造为$T(\mathfrak{g})$的商代数，如@def:talg-symmetric-algebra所示，其中把$0$换成括号运算。分卷A10在科斯居尔复形中使用外幂，第3章曾对$k[x, y]$介绍过外幂。分卷A18研究@def:talg-free-algebra的自由代数及其商代数，即由生成元和关系给出的代数。Fitting理想在分卷A7中再次出现，其中$\operatorname{Fitt}_j$检验一个模在素理想附近是否由$j$个元素生成。

在Mathlib [@mathlib2026]中，`TensorAlgebra`是@def:talg-tensor-algebra，`TensorAlgebra.lift`是@thm:talg-universal。`FreeAlgebra`是@def:talg-free-algebra，并且`TensorAlgebra.equivFreeAlgebra`。`SymmetricAlgebra`是@def:talg-symmetric-algebra，`SymmetricAlgebra.equivMvPolynomial`是@thm:talg-polynomials的第2部分。`ExteriorAlgebra`是@def:talg-exterior-algebra，其中`ExteriorAlgebra.ι_sq_zero`对应$x \wedge x = 0$，`ExteriorAlgebra.ι_add_mul_swap`对应@eq:talg-anticommute，而`Module.Basis.exteriorPower`是@thm:talg-exterior-basis的基。`Matrix.mul_adjugate`和`Matrix.adjugate_mul`是@prop:talg-adjugate，`Matrix.isUnit_iff_isUnit_det`是@prop:talg-det-unit，`Matrix.aeval_self_charpoly`是@thm:talg-cayley-hamilton。`OrzechProperty.injective_of_surjective_endomorphism`给出交换环上的@prop:talg-surjective-injective。`CliffordAlgebra`是@def:talg-clifford-algebra，其中`CliffordAlgebra.ι_sq_scalar`对应$v^2 = q(v)$。`CliffordAlgebraComplex.equiv`是$\operatorname{Cl}(\mathbb{R}, -x^2) \cong \mathbb{C}$，而`CliffordAlgebraQuaternion.equiv`在$c_1 = c_2 = -1$时是@prop:talg-clifford-quaternions。我们在本版Mathlib中没有找到Fitting理想，因此@def:talg-fitting-ideal在那里是新增内容。

## 其他书籍

[@bourbaki1989，第III章]讨论了这三个代数和环上的行列式。[@eisenbud1995，第20章]讨论了Fitting理想。[@lang2002，第XVI章和第XIX章]以及[@dummitfoote2004，第11.5节]给出了这三个代数和许多例子。

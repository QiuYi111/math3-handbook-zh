---
title: 补充阅读
---

## 历史

特征标源于狄德金的群行列式，这是他在1896年致弗罗贝尼乌斯信件中的主题@hawkins1971，也是@exr:chor-group-determinant的主题。同年，弗罗贝尼乌斯通过类和乘积的常数$a_{CDE}$定义了有限群的特征标（见@prop:chor-class-sums），并证明了正交关系@frobenius1896b。他后来才把特征标理解为矩阵的迹。1893年，莫利安发现$\mathbb{C}$上的半单代数是矩阵代数的乘积@molien1893。将其应用于$\mathbb{C}[G]$，便得到@thm:chor-basis的个数。1905年，舒尔用平均法和他自己的引理给出了@thm:chor-orthogonality的证明@schur1905。伯恩赛德1911年第二版的著作@burnside1911使特征标成为研究有限群的工具。

## 后续章节

第4章用本章的结果构造小群的特征标表，并用@prop:chor-virtual-irreducible完成$A_5$的特征标表。第5章从子群诱导特征标，并用@def:chor-inner-product的内积证明弗罗贝尼乌斯互反律。第7章证明@def:chor-central-character的取值$\omega_\chi(z_C)$是代数整数，并推出$\chi(1)$整除$|G|$。第11章说明当域的特征整除$|G|$时，理论会有多大程度失效。

在 Mathlib [@mathlib2026] 中，表示的特征由 `Representation.character` 给出；对有限维表示范畴，由 `FDRep.character` 给出。@prop:chor-basic 是 `Representation.char_one`、`Representation.char_conj` 和 `Representation.char_mul_comm`。@prop:chor-constructions 是 `Representation.char_tensor`、`Representation.char_dual` 和 `Representation.char_linHom`。@thm:chor-orthogonality 是 `Representation.char_orthonormal` 和 `FDRep.char_orthonormal`。@prop:chor-hom-dim 是 `Representation.card_inv_mul_sum_char_mul_char_eq_finrank`，不可约情形对应 `FDRep.finrank_hom_simple_simple`；$\dim V^G$ 的公式是 `FDRep.average_char_eq_finrank_invariants`。@thm:chor-irreducibility 是 `FDRep.simple_iff_char_is_norm_one`。@thm:chor-basis、@thm:chor-central-idempotents 和 @thm:chor-fourier-inversion 目前尚未以这种形式出现在 Mathlib 中。

## 其他书籍

@serre1977第2章简明地证明了正交关系、基定理和正则表示的分解，第2.6节给出了到同型分量上的投影。@fultonharris1991第2讲结合大量例子讲解特征标，其中包括$S_4$以及对称平方和外平方。@jamesliebeck2001第13章至第16章详细地讲解特征标、内积和正则特征，并配有大量实例计算。@isaacs1976第2章从群代数出发，在 $\mathbb{C}$ 上建立理论，涉及类和与中心幂等元。

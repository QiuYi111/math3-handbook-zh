---
title: 补充阅读
---

## 历史

马什克（Maschke）在 1898 年一篇关于有限线性变换群系数的论文中证明了完全可约性的特例@maschke1898，1899 年又在复数域上证明了一般情形@maschke1899。他的标题意思是：有限群的矩阵若共有一个零系数块，该群就是不传递的，也就是会分裂，如@exr:msk-maschke1899所示。1898 年，摩尔（Moore）和勒维（Loewy）各自独立证明：有限线性变换群保持一个正定埃尔米特型@moore1898，这就是@thm:msk-invariant-inner-product。更早一年，胡尔维茨（Hurwitz）通过群 $SO(n)$ 和 $U(n)$ 上的积分生成不变量@hurwitz1897。1924 年，舒尔（Schur）用胡尔维茨的积分证明了旋转群的完全可约性。1925 年，外尔（Weyl）把它推广到紧半单李群，又用他的酉技巧推广到复半单群@weyl1925。1905 年，舒尔基于他的引理重建了特征标理论，主要工具是群上的求和@schur1905。

## 它去了哪里

第三章把@sec:msk-averaging的平均方法用于$\operatorname{Hom}(V, W)$，并证明特征标的正交性。3.5 节对@def:msk-fourier的傅里叶变换求逆，3.6 节用特征标给出到同型分量的投影。第十章对实表示分类，第十一章研究特征整除$|G|$的情形。A6 第十、十一章的半单环是@cor:msk-semisimple的背景。A2 第八、九章的内积、酉算子和谱定理是@sec:msk-unitary的工具。

在 Mathlib@mathlib2026中，已有@thm:msk-maschke，即`MonoidAlgebra.Submodule.exists_isCompl`。它给出实例`IsSemisimpleModule`，适用于`MonoidAlgebra k G`上的每个模。@cor:msk-semisimple是实例`IsSemisimpleRing`。平均元素是`GroupAlgebra.average`，平均算子是`Representation.averageMap`，而`Representation.isProj_averageMap`说明它是到不变子空间上的投影。@prop:msk-invariants-dim是`FDRep.average_char_eq_finrank_invariants`。@thm:msk-invariant-inner-product、@thm:msk-regular和@prop:msk-converse目前尚未以这种形式包含在 Mathlib 中。

## 其他书籍

@serre1977第1章用两种平均——投影的平均和经过内积的平均——证明了马斯克定理。@serre1977第2章给出正则表示。@fultonharris1991第1讲用几行证明了完全可约性，随即转向特征标。@jamesliebeck2001第8章用许多例子证明了马斯克定理，并说明当特征整除$|G|$时该定理失效。

---
title: 补充阅读
---

## 历史

表示论始于一个行列式。狄德金取正则表示的矩阵，每个元素$x_g$对应一个变量，并研究它的行列式如何分解。他在1896年的信中告诉弗罗贝尼乌斯这件事[@hawkins1971]。受这个行列式启发，弗罗贝尼乌斯在同一年从类乘积的常数定义了有限群的特征，并证明了它们的正交性[@frobenius1896b]。1896年的第二篇论文把特征与行列式的因子联系起来。直到第二年，他才把特征描述为矩阵表示的迹。伯恩赛德的1897年著作[@burnside1897]给出了特征之前的有限群理论。1911年的第二版[@burnside1911]增加了表示和特征，并用它们证明群本身的结果。舒尔在1905年用他的引理[@schur1905]重建了这一理论，如@exr:rgal-schur1905所示。诺特在1929年把表示变成群代数上的模[@noether1929]，也就是@thm:rgal-modules。

## 它通向哪里

第二章证明了马斯切克定理：在 $\mathbb{C}$ 上，以及在特征不整除 $|G|$ 的每个域上，每个子表示都有一个不变补空间，因此每个表示都可以分解为不可约表示的和。@sec:rgal-small 的剪切操作说明了为何需要特征条件。第三章将 @sec:rgal-opening 的迹转化为特征，并证明它们在 $\mathbb{C}$ 上决定了表示的等价性。其第一个工具是 @exr:rgal-schur1905 的平均化。

在 Mathlib [@mathlib2026] 中，表示是`Representation k G V`，即一个幺半群同态`G →* (V →ₗ[k] V)`。交织映射是`Representation.IntertwiningMap`。@thm:rgal-modules的对应词典是`Representation.asModule`，对应`Representation.ofModule`，而不可约性对应`Representation.IsIrreducible`，对应`Representation.irreducible_iff_isSimpleModule_asModule`。@thm:rgal-abelian-degree-one是`Representation.IsIrreducible.finrank_eq_one_of_isMulCommutative`。置换表示是`Representation.ofMulAction`，对偶是`Representation.dual`，张量积是`Representation.tprod`，不变量是`Representation.invariants`。对于@thm:rgal-hom-invariants，Mathlib 有`Representation.linHom`和`Representation.invariantsEquivIntertwiningMap`。@prop:rgal-linear-abelianization的形式尚未收入 Mathlib。

## 其他书籍

@serre1977第1章用几页介绍了表示、子表示、不可约表示和张量积。同一本书的第6.1节把表示当作模来处理。@fultonharris1991从相同的定义出发，求出了阿贝尔群和$S_3$的表示，与@sec:rgal-small相同。@jamesliebeck2001第3至9章循序渐进，从群表示讲到$FG$-模、群代数、同态、马施克定理和舒尔引理，并配有许多例题。

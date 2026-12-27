---
title: 实表示与四元数表示，以及弗罗贝尼乌斯-舒尔指示量
---

第四章发现$D_4$和$Q_8$有相同的特征标表（@prop:ctab-d4-q8）。两者的特征标$\psi$（次数为$2$）都是$2, -2, 0, 0, 0$。对$D_4$，正方形的对称给出由实矩阵组成的$\psi$。对$Q_8$，任何基都不能做到这一点。所以特征标表不能说明哪些表示是实表示，但数一数平方就能说明：在$D_4$中有六个元素的平方是$1$，在$Q_8$中有两个。

::: figure fig:fsi-opening {fig=a8-fsi-opening width=0.95}
左：$D_4$用实矩阵作用在正方形上。右：$Q_8$的八个元素$\pm 1, \pm i, \pm j, \pm k$。两者有相同的特征标$\psi = (2, -2, 0, 0, 0)$。平方为$1$的元素已标出：$D_4$中有六个，$Q_8$中有两个。
:::

本章将$\mathbb{C}$上的不可约表示分为三类：实表示、复表示和四元数表示。一个不变的双线性型可区分它们：它是对称的、消失的或交错的。弗罗贝尼乌斯-舒尔指示量$\nu(\chi) = \frac{1}{|G|}\sum_g \chi(g^2)$是$1$、$0$或$-1$，它根据表格和平方映射确定表示类型。相同的数值也计算$G$中的平方根个数，并给出$\mathbb{R}[G]$的因式分解。

## 目标

学完本章后，你可以：

- 求不可约表示的类型，可使用不变形式或指示函数；
- 计算群中每个元素的平方根，以及平方为$1$的置换的个数；
- 计算群的实类个数和实值特征标的个数。
- 将$\mathbb{R}[G]$写成$\mathbb{R}$、$\mathbb{C}$和$\mathbb{H}$上矩阵环的乘积，并在小情形下计算舒尔指数。

## 预备知识

你需要对偶（@def:rgal-dual）、不变内积（@thm:msk-invariant-inner-product）、构造的特征标以及两种平方的特征标（@prop:chor-constructions、@prop:chor-sym-alt）和中心幂等元（@thm:chor-central-idempotents）。从 A2 中你需要双线性型（@def:form-bilinear）以及$V \otimes V$的分解（@prop:wedge-tensor-square）。@sec:fsi-real-algebra用到 A6：@thm:artw-artin-wedderburn、@thm:csa-frobenius和@thm:csa-skolem-noether。@sec:fsi-square-roots也用到@sec:symr-lattice。

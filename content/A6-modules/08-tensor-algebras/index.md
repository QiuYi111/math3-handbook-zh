---
title: 张量、对称与外代数
---

本章把模 $M$ 的所有张量幂 $M \otimes \dots \otimes M$ 放进一个代数 $T(M)$ 中，其乘积就是把一个张量接一个张量地写出来。对于以$x, y$为基的$M = R^2$，乘积是由$x$和$y$组成的词，并且满足$xy \neq yx$（@fig:talg-opening）。令$xy = yx$成立，就得到多项式环$R[x, y]$。令$x^2 = 0$成立，就得到外代数，它给出了任意交换环上的行列式和Fitting理想。令$x^2 = q(x)$成立，就得到克利福德代数，其中包括$\mathbb{C}$和四元数。

::: figure fig:talg-opening {fig=a6-talg-opening width=0.95}
$R^2$的张量代数。第$k$行包含长度为$k$的$2^k$个词，是$T^k(R^2)$的一个基。箭头表示乘积$x \cdot yx = xyx$。
:::

## 目标

学完本章后，你可以：

- 利用张量代数和自由代数的普遍性质；
- 在$S(M)$和$\Lambda(M)$中计算，即使$M$不是自由模。
- 使用在交换环上的行列式：伴随矩阵、凯利-哈密顿定理以及满射内态；
- 由呈现矩阵计算Fitting理想。
- 在克利福德代数中计算。

## 先决条件

你需要模与代数的张量积（@def:tnsm-tensor-product、@def:tnsm-algebra），多项式环（@prop:pring-universal），呈现矩阵（@def:modh-presentation），向量空间的外代数（@thm:wedge-basis），二次型，以及分卷A1中的行列式和伴随矩阵（@prop:adjugate）。

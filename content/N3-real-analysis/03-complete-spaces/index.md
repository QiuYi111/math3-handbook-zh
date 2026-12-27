---
title: 完备性与完备化
---

有理数之间存在空隙。$\sqrt 2$的十进制近似值$1$、$1.4$、$1.41$、$1.414$、$\dots$都是有理数，且从某一位起，任意两个近似值都可以任意接近。然而，没有有理数是它们的极限，因为$\sqrt 2$不是有理数。在 N1 中，完备性公理填补了这些空隙，柯西准则可由它推出：各项彼此靠近的实数序列有极限。

::: figure fig:cmpl-opening {fig=n3-cmpl-opening width=1}
$\sqrt 2$的小数近似值可以看作逐次放大的过程。每一行把一个区间分成十份，并给包含$\sqrt 2$的那一份涂色，下一行再放大这一份。左端点$1$、$1.4$、$1.41$、$1.414$都是有理数且彼此靠近，但它们所趋近的点不是有理数。
:::

本章在每一个度量空间中提出相同的问题。各项彼此接近的序列称为柯西序列，若每个柯西序列都收敛，则该空间称为完备空间。图中的@fig:cmpl-opening展示了$\mathbb{Q}$的一个柯西序列，它在$\mathbb{Q}$中没有极限。度量空间$\mathbb{R}^m$、$\ell^1$、$\ell^2$、$\ell^\infty$、$B(X)$和$C[a, b]$配备一致距离时是完备的，而$C[a, b]$配备$L^1$距离则不是。在完备空间中，一个嵌套的闭集序列，若其直径趋于$0$，则恰好有唯一公共点。每个度量空间都可以作为完备空间的一个稠密子集，这个完备空间称为它的完备化，且一致连续映射可以延拓到完备化上。$\mathbb{Q}$的完备化是$\mathbb{R}$，$\mathbb{Q}$在$p$-进距离下的完备化是一个新的域，即$p$-进数，在其中$-1$可以有平方根。

## 目标

学完本章后，你可以：

- 证明一个度量空间中的序列是柯西序列，并说明柯西序列没有极限；
- 判断一个度量空间是否完备，并利用“完备空间的闭子集也是完备的”这一性质；
- 证明$B(X)$、$C[a, b]$、$\ell^2$和$\ell^\infty$是完备的，而$C[a, b]$配备$L^1$距离则不是。
- 利用完备空间中的嵌套闭集找出一个点；
- 由柯西序列的等价类构造度量空间的完备化，并将一致连续映射延拓到其上；
- 在$p$-进数中计算平方根的各位数字。

## 预备知识

从第一章你需要了解度量空间、有界集、直径、序列空间、$B(X)$、$L^1$距离、$p$-进距离以及等距映射（@def:ms-metric-space、@def:ms-bounded、@def:ms-diameter、@def:ms-sequence-spaces、@thm:ms-uniform-distance、@prop:ms-l1-distance、@def:ms-p-adic、@def:ms-isometry）。从第二章你需要了解极限、闭集及其序列、闭包和稠密集（@def:mtop-limit、@thm:mtop-closed-sequential、@thm:mtop-closure-limits、@def:mtop-dense）。从N1你需要了解实数的柯西序列及其柯西准则（@def:cauchy-sequence、@thm:cauchy-criterion）、完备性公理（@def:reals-complete-field）、嵌套区间（@prop:reals-nested-intervals）、一致连续性（@def:uniformly-continuous）以及连续函数的一致极限（@thm:uniform-limit-continuous）。从F1你需要了解等价关系和商集（@def:equivalence-relation、@def:quotient-set、@prop:well-defined-quotient-map）。

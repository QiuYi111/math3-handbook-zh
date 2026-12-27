---
title: 本章小结
---

- 一个平衡映射$M \times N \to A$，具有$M$一个右模和$N$一个左模$R$，在每个变量上是可加的，并能将标量移到另一边：$\beta(mr, n) = \beta(m, rn)$（@def:tnsm-balanced-map）。当有两个关于非交换环的左模时，这样的映射都可以是$0$。
- $M \otimes_R N$是以$M \times N$为基的自由阿贝尔群，再取平衡映射的关系作商（@def:tnsm-tensor-product）。每个平衡映射恰好通过一个同态来分解（@thm:tnsm-universal）。在交换环上，它是$R$-模；双模则给出模（@prop:tnsm-commutative，@prop:tnsm-bimodule）。$R \otimes_R N \cong N$（@prop:tnsm-unit）。
- 在$\mathbb{Z}$上：$\mathbb{Z}/m \otimes \mathbb{Z}/n \cong \mathbb{Z}/\gcd(m, n)$，对挠群$T$有$\mathbb{Q} \otimes T = 0$，且$\mathbb{Q} \otimes \mathbb{Q} \cong \mathbb{Q}$。一般情况下，$R/I \otimes_R M \cong M/IM$（@thm:tnsm-quotient）。$A \otimes B$的不变因子来自这些数：$\gcd(a_i, b_j)$（@alg:tnsm-groups）。
- 张量是右精确但不是左精确：$\mathbb{Z} \xrightarrow{2} \mathbb{Z}$在与$\mathbb{Z}/2$张量后变为$0$（@thm:tnsm-right-exact）。它保持直和，且在交换环上满足$R^m \otimes R^n \cong R^{mn}$（@prop:tnsm-direct-sums，@thm:tnsm-free）。
- 标量扩张$S \otimes_R M$把一个模移到更大的环上。在自由模上，它对矩阵的元素施加$R \to S$；它保持余核，但不保持核（@def:tnsm-extension-of-scalars）。
- 两个$R$-代数的张量积是一个代数，具有$(a \otimes b)(a' \otimes b') = aa' \otimes bb'$（@thm:tnsm-algebra）。$k[x] \otimes k[y] \cong k[x, y]$、$M_m(k) \otimes M_n(k) \cong M_{mn}(k)$和$\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C} \cong \mathbb{C} \times \mathbb{C}$（@prop:tnsm-matrix-algebras、@prop:tnsm-cc）。
- $k[x]/(f) \otimes_k L \cong L[x]/(f)$是环$L[x]/(g_i^{e_i})$在$f$的因式分解上的乘积，定义于$L$（@thm:tnsm-fields）。当$e_i$为$1$时，它是域的乘积；否则含有幂零元。在$\mathbb{Q}$上，这些因式来自一个多项式，即克罗内克和的特征多项式（@lem:tnsm-kronecker-sum，@alg:tnsm-fields）。

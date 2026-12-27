---
title: 本章小结
---

- 当阿贝尔群能写成有限个元素的整系数组合的集合$\langle g_1, \dots, g_n \rangle$时，它就是有限生成的（@def:fab-finitely-generated）。这样的群是一个商群$\mathbb{Z}^n / K$，其中$K$是关系子群（@prop:fab-quotient-of-zn）。
- 挠子群$T(G)$是有限阶元素的集合（@def:fab-torsion），并且$G / T(G)$是无挠的。
- 自由阿贝尔群有基，并且同构于$\mathbb{Z}^n$（@def:fab-free-abelian）。方阵的行构成$\mathbb{Z}^n$的基，当且仅当它的行列式是$\pm 1$（@prop:fab-unimodular）。基中元素的个数，即秩，是良定义的（@thm:fab-rank-invariant）。$\mathbb{Z}^n$的每个子群都是自由群，且秩至多为$n$（@thm:fab-subgroup-free）。
- 整数行、列变换可把每个整数矩阵化为它的史密斯标准形$PAQ = \operatorname{diag}(d_1, \dots, d_r)$，其中$d_1 \mid d_2 \mid \dots$（@thm:fab-smith，@alg:fab-smith）。乘积$d_1 \cdots d_k$是$k \times k$阶子式的最大公因数，所以这种形式是唯一的（@prop:fab-smith-minors）。
- 每个有限生成阿贝尔群都同构于$\mathbb{Z}^s \times \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_t$，其中$d_1 \mid \dots \mid d_t$；秩$s$和不变因子$d_i$由该群唯一确定（@thm:fab-structure）。它们可以从关系矩阵的史密斯标准形中读出（@alg:fab-structure）。由$A$的行张成的子格的指数是$|\det A|$（@prop:fab-index-det）。
- 中国剩余定理把每个不变因子分解成素数幂，即初等因子（@def:fab-elementary-divisors）。它们由$|G[p^j]|$决定，后者等于被$p^j$零化的元素个数（@thm:fab-uniqueness）。阶为$p^n$的阿贝尔群有$p(n)$个，$n$的每个划分对应一个（@prop:fab-count-p-power）。
- 有限阿贝尔群的指数是它最大的不变因子，并且存在元素具有这个阶（@prop:fab-exponent-element）。域的乘法群的有限子群是循环群（@prop:fab-field-cyclic）。当$p$为奇数时，群$U(p^k)$是循环群；当$k \geq 3$时，$U(2^k) \cong \mathbb{Z}/2 \times \mathbb{Z}/2^{k-2}$（@prop:fab-units-structure）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $T(G)$ | 阿贝尔群的挠子群 $G$ | @sec:fab-additive |

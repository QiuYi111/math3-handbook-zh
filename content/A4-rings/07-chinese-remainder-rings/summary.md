---
title: 本章小结
---

- 两个理想$I$和$J$在交换环中互素，当且仅当$I + J = R$，即当且仅当$a + b = 1$对某些$a \in I$和$b \in J$（@def:rcrt-coprime）成立。在$\mathbb{Z}$中，这表示$\gcd(m, n) = 1$；在$F[x]$中，这意味着没有公因式。在$\mathbb{Z}[x]$中，元素$2$和$x$的最大公因数是$1$，但$(2)$和$(x)$不是互素的。
- 不同的极大理想互素，且对每个$J_1, \dots, J_k$互素的理想也与它们的乘积@lem:rcrt-coprime-product互素。对于两两互素的理想，其乘积等于交集@prop:rcrt-product-inter。
- 中国剩余定理：对于两两互素的理想，$R/(I_1 \cdots I_k) \cong R/I_1 \times \dots \times R/I_k$（@thm:rcrt-crt）。证明构造元素$e_i$，使其在$I_i$模下为$1$，在其他理想模下为$0$。这些类是幂等元，满足$e_i e_j = 0$且和为$1$。没有互素理想时，该定理不成立：$\mathbb{Z}/4 \not\cong \mathbb{Z}/2 \times \mathbb{Z}/2$。
- 当$R = \mathbb{Z}$时，该定理就是 F1 中的中国剩余定理，它给出环的同构（@cor:rcrt-f1）。元素$e_i = u_i M/m_i$给出了模数相同的每个方程组的解（@alg:rcrt-integers）。对于模数$3$、$5$、$7$，它们分别是$70$、$21$和$15$。
- 在环的积中，单位、理想和幂等元是各因子中的单位、理想和幂等元的元组（@def:rcrt-product-ring，@prop:rcrt-units-product）。一个幂等元$e \neq 0, 1$将环分裂为$R \cong R/(1 - e) \times R/(e)$（@prop:rcrt-idempotent-split）。域中不存在这样的幂等元。
- 对于$F[x]$及理想$(x - a_i)$，该定理是拉格朗日插值，而$e_i$是拉格朗日基多项式（@thm:rcrt-interpolation，@alg:rcrt-polynomials）。理想$(x - a_i)^{m_i}$对应于埃尔米特插值，具有指定的导数值（@cor:rcrt-hermite）。
- 在$\mathbb{Z}$中的计算可以对多个素数取模，并在结果位于$0$与$M$之间，或位于$-M/2$与$M/2$之间时进行重建。重建过程需要$k^2$个字操作的倍数，用于$k$个素数，而Garner方法则逐位重建该数。
- 由$n = p_1^{k_1} \cdots p_r^{k_r}$可知，$(\mathbb{Z}/n)^\times$是群$(\mathbb{Z}/p_i^{k_i})^\times$的乘积，从而得到$\varphi(n)$的公式。$\mathbb{Z}/n$有$2^r$个幂等元（@prop:rcrt-idempotents-zn）。当$n$为奇数时，它有$2^r$个$1$的平方根，而$2$的幂增加一个因子$1$，$2$或$4$（@prop:rcrt-square-roots）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $I + J = R$ | 兰兰的理想 $I$ 和 $J$ 互素 | @sec:rcrt-coprime |
| $R_1 \times \dots \times R_k$ | 环$R_1, \dots, R_k$的直积，每个位置上的运算分别进行 | @sec:rcrt-products |
| $e_i$ | 满足$1$模$I_i$且$0$模其他理想 | @sec:rcrt-theorem |
| $R^\times$ | 环的单位群 $R$ | @sec:rcrt-products |
| $l_i$ | 节点 $a_i$ 的拉格朗日基多项式 | @sec:rcrt-interpolation |

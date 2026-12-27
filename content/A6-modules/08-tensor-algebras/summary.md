---
title: 本章小结
---

- 张量代数$T(M) = \bigoplus_k T^k(M)$通过把张量依次写下相乘（@def:talg-tensor-algebra）。从$M$到任意$R$-代数的每个线性映射都可扩张到它（@thm:talg-universal），且$T(R^n)$是自由代数$R\langle x_1, \dots, x_n \rangle$（@def:talg-free-algebra）。
- 对称代数$S(M)$使$M$中元素可交换。$S(R^n) \cong R[x_1, \dots, x_n]$（@thm:talg-polynomials），且$S(\mathbb{Z}/2) \cong \mathbb{Z}[x]/(2x)$（@ex:talg-sym-z2）。
- 外代数$\Lambda(M)$使$x \wedge x = 0$。在每个交换环上，$\Lambda^k(R^n)$是秩为$\binom{n}{k}$的自由模，基为$e_S$（@thm:talg-exterior-basis）。
- 最高次项给出了关于环的行列式（@prop:talg-det-top）、伴随矩阵恒等式（@prop:talg-adjugate）、凯利-哈密顿定理（@thm:talg-cayley-hamilton），以及有限生成模的满射自同态是单射的事实（@prop:talg-surjective-injective）。
- 拟合理想，即呈现矩阵的子式构成的理想，不依赖于呈现（@thm:talg-fitting-invariant），且$\operatorname{Fitt}_0(M) \subseteq \operatorname{Ann}(M)$（@prop:talg-fitting-annihilator）。
- 在克利福德代数$\operatorname{Cl}(V, q)$中，$v^2 = q(v)$（@def:talg-clifford-algebra）。它的维数为$2^{\dim V}$（@thm:talg-clifford-dimension），且$\operatorname{Cl}(\mathbb{R}^2, -x^2 - y^2) \cong \mathbb{H}$（@prop:talg-clifford-quaternions）。

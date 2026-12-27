---
title: 本章小结
---

- 从自由模出发的映射可穿过每个满射提升（@lem:proj-free-lift）；每个模都是自由模的商模，并有一个表示$R^{(I)} \to R^{(J)} \to M \to 0$（@eq:proj-presentation）。
- 一个模是投射的，如果从它出发的映射可穿过满射提升（@def:proj-projective）。这等价于：每个到它的满射都分裂；它是自由模的直和项；它是自由模上某个幂等元的像（@thm:proj-equivalent）。投射模的直和与直和项是投射的（@prop:proj-direct-sum），而子模和商模不一定（@pit:proj-sub-quotient）。
- $R$中的幂等元$e$给出$R = Re \oplus R(1 - e)$（@eq:proj-ring-split）。所以$\mathbb{Z}/2$和$\mathbb{Z}/3$是$\mathbb{Z}/6$上的投射模而非自由模（@prop:proj-crt-summands），而列$k^n$是$M_n(k)$上的投射模而非自由模（@prop:proj-columns）。在主理想整环上，每个有限生成投射模都是自由的（@thm:proj-pid-free）。
- $\mathbb{Z}[\sqrt{-5}]$的理想$I = (2, 1 + \sqrt{-5})$是投射的但非自由的，且$I \oplus I \cong R^2$可经由一个显式的幂等元$2 \times 2$矩阵看出（@thm:proj-ideal-not-free，@eq:proj-ideal-idempotent）。施泰尼茨定理描述了数域整数环上所有这类模（@thm:proj-steinitz）。
- 有限生成投射模就是具有$R^n e$的模，其中$e^2 = e$在$M_n(R)$中（@thm:proj-idempotent）。在域上，幂等元相似于$\operatorname{diag}(1, \dots, 1, 0, \dots, 0)$，其迹为$r \cdot 1$，其中$r$是它的秩（@prop:proj-trace-rank）。@alg:proj-idempotent检验幂等元在$\mathbb{Z}$、$\mathbb{Q}$和$\mathbb{Z}[\sqrt{-5}]$上的情形。
- 一个模$P$若满足$P \oplus R^m \cong R^n$，则是稳定自由的（@def:proj-stably-free）。单模行的核是稳定自由的（@eq:proj-unimodular）；在球面上，$(x, y, z)$的核是稳定自由的但不自由，这由毛球定理得出（@prop:proj-sphere）。在$k[x_1, \dots, x_n]$上，每个有限生成投射模都是自由的（@thm:proj-quillen-suslin）。
- 投射分解用投射模的正合复形来替代一个模（@def:proj-resolution）。在主理想整环上，史密斯标准形给出一个长度至多为$1$的分解，因为自由模的子模是自由的（@thm:snf-submodule-free，@alg:proj-resolution）。科斯复合解在$k[x, y]$上给出$k$的长度为$2$的分解（@thm:proj-koszul）；希尔伯特定理把$k[x_1, \dots, x_n]$上的长度限制为$n$（@thm:proj-syzygy），而在$k[x]/(x^2)$上，$k$的分解永不终止（@prop:proj-periodic）。

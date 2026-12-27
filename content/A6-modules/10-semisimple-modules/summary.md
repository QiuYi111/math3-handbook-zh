---
title: 本章小结
---

- 一个模是简单的，当它不是 $0$，并且除了 $0$ 和自身（@def:ssm-simple-module）外没有子模。简单的模是那些 $R/\mathfrak{m}$，其中 $\mathfrak{m}$ 是一个极大左理想（@prop:ssm-simple-cyclic）：$\mathbb{Z}/p$ 对 $\mathbb{Z}$，$k[x]/(p)$ 对 $k[x]$，以及 $D^n$ 对 $M_n(D)$（@prop:ssm-matrix-simple）。每个非零循环模都有一个简单商（@cor:ssm-simple-quotient）。
- 一个简单模之间的映射要么是 $0$，要么是同构，因此简单模的自同态环是一个除环（@thm:ssm-schur）。在代数闭域上，有限维情况下，它就是该域本身（@prop:ssm-schur-closed）。在 $\mathbb{R}$ 上，它可以是 $\mathbb{C}$。
- 一个模是半单的，当且仅当它是若干简单子模的和。这等价于它是若干简单子模的直和，也等价于每个子模都有补子模（@thm:ssm-equivalent）。半单模的子模、商模和直和仍然是半单模（@prop:ssm-sub-quotient）。
- 算子的模$V_A$是半单的，当且仅当其最小多项式没有平方因子（@thm:ssm-operator）。@alg:ssm-test在$\mathbb{Q}$上通过$\gcd(m_A, m_A')$来判断这一点。大小至少为$2$的若尔当块不是半单的。
- $k[C_n] \cong k[x]/(x^n - 1)$是半单的当且仅当$\operatorname{char} k \nmid n$。在$\mathbb{Q}$上，其单模因子是域$\mathbb{Q}[x]/(\Phi_d)$、$d \mid n$，维数为$\varphi(d)$（@thm:ssm-cyclic-group、@alg:ssm-cyclic）。$\mathbb{F}_2[C_2]$有三个子模，不是半单的（@prop:ssm-f2-c2）。
- 半单模是其同型分量的直和（@prop:ssm-isotypic），且$\operatorname{End}(S_1^{n_1} \oplus \dots \oplus S_r^{n_r}) \cong \prod M_{n_i}(D_i)$（@thm:ssm-end-isotypic）。$S$的重数是$\dim_D \operatorname{Hom}_R(S, M)$（@prop:ssm-multiplicity）。基座是最大的半单子模（@def:ssm-socle）。$\mathbb{Z}/n$的基座是循环模，其阶为整除$n$的素数的乘积（@prop:ssm-socle-zn）。
- 一个环作为自身的左模是半单的，就称它是半单环（@def:ssm-semisimple-ring）。这时，每个模都是半单的、投射的（@thm:ssm-ring-modules），该环是有限个简单左理想的和，并且它只有有限多个简单模（@cor:ssm-ring-finite）。除环上的矩阵环及其有限积是半单的（@prop:ssm-matrix-ring），而$\mathbb{Z}$和$k[x]$不是。

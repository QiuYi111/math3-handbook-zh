---
title: 本章小结
---

- $M_n(D)$的左理想对应于行空间$D^{1 \times n}$（@prop:artw-left-ideals）的左子空间。环$M_n(D)$是单的、阿廷环且半单的，其唯一的单模$D^n$的自同态环是$D^{\mathrm{op}}$（@thm:artw-matrix-simple，@def:artw-simple-ring）。
- $M_n(R)$的双边理想是$M_n(I)$（@prop:artw-matrix-ideals）。特征为$0$的Weyl代数$A_1(k)$是单的且不是阿廷环（@prop:artw-weyl-simple）。具有最小左理想的单环是半单环（@lem:artw-minimal-semisimple，@def:artw-minimal-left-ideal）。
- 一个单的左阿廷环是$M_n(D)$，其中$n$和$D$唯一确定（@thm:artw-wedderburn）。对于单环$R$和非零左理想$L \neq 0$，Rieffel 定理给出$R \cong \operatorname{End}_E(L)$，其中$E = \operatorname{End}_R(L)$（@prop:artw-rieffel）。
- 半单环是$\prod_{i=1}^{r} M_{n_i}(D_i)$，唯一到重新排列因子的顺序，其中$r$是单模的个数（@thm:artw-artin-wedderburn）。在代数闭域上，每个$D_i$都是该域本身，且$\dim R = \sum n_i^2$（@cor:artw-closed）。
- 带有$L^2 \neq 0$的极小左理想$L$形如$Re$，其中$e$是幂等元（@lem:artw-brauer）。一个左阿廷环是半单的，当且仅当它没有除$0$以外的幂零左理想（@thm:artw-no-nilpotent）。$T_2(k)$不满足这一条件。
- $\mathbb{Q}[C_n] \cong \prod_{d \mid n} \mathbb{Q}(\zeta_d)$，而$\mathbb{C}[S_3] \cong \mathbb{C}^2 \times M_2(\mathbb{C})$（@prop:artw-cs3），$\mathbb{R}[Q_8] \cong \mathbb{R}^4 \times \mathbb{H}$（@prop:artw-rq8）。在$\mathbb{C}$上，$|G| = \sum n_i^2$，每个共轭类对应一项（@thm:artw-sum-of-squares）。@alg:artw-center和@alg:artw-blocks计算中心和块。
- 一个可交换半单环是有限多个域的乘积，且$k[x]/(f)$是半单的当且仅当$f$没有平方因子（@thm:artw-commutative）。

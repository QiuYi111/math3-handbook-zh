---
title: 本章小结
---

- 交换环$R$上的模，是一个阿贝尔群，带有与$R$的元素相乘的乘法，并满足向量空间的规则（@def:modh-module）。域上的模是向量空间，$\mathbb{Z}$上的模是阿贝尔群，而把算子$T$作用在$V$上，使$V$成为$F[x]$上的模$V_T$。模同态保持加法，也保持与标量的乘法（@def:modh-homomorphism）。
- 子模是闭合于标量乘法的子群；商模$M/N$仍然是一个模（@def:modh-submodule，@def:modh-quotient）。模$V_T$的子模就是$T$-不变子空间。模的同构定理与群、环的同构定理形式相同（@thm:modh-isomorphism-theorems）。
- $\operatorname{Hom}_R(M, N)$是一个$R$-模，且$\operatorname{Hom}_R(R, M) \cong M$（@prop:modh-hom-from-r）。同态有核、像和余核。在$\mathbb{Z}$上，$\operatorname{Hom}(\mathbb{Z}/m, \mathbb{Z}/n) \cong \mathbb{Z}/\gcd(m, n)$（@prop:modh-hom-cyclic）。
- $M = N \oplus K$当且仅当$N \cap K = 0$且$N + K = M$（@prop:modh-internal）。子模是直和因子，当且仅当存在一个同态$M \to N$使$N$保持不变（@prop:modh-summand）。在$\mathbb{Z}$上，子模不一定有补模：$2\mathbb{Z}$在$\mathbb{Z}$中就没有补模。
- 自由模有基；从它出发的同态可以把基向量送到任何位置（@thm:modh-free-universal）。每一个模都是某个自由模的商模（@prop:modh-quotient-of-free）。在非零交换环上，$R^m \cong R^n$当且仅当$m = n$（@thm:modh-rank）。$R$上的矩阵可逆，当且仅当它的行列式是单位。模$\mathbb{Z}/n$和$\mathbb{Q}$在$\mathbb{Z}$上不是自由模（@prop:modh-q-not-free）。
- 短正合序列$0 \to N \to M \to P \to 0$分裂，当且仅当存在与映射相容的$M \cong N \oplus P$（@thm:modh-split）。终点是自由模的短正合序列都分裂（@prop:modh-free-splits）。序列$0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$不分裂。
- $Rm \cong R/\operatorname{Ann}(m)$（@prop:modh-cyclic）。在整环上，挠元素构成一个子模，且$M/M_{\mathrm{tors}}$是挠自由的（@prop:modh-torsion-submodule）。
- 矩阵$A$给出模$R^n / AR^k$的一个表示（@def:modh-presentation）。等价矩阵给出同构的模，而$xI - A$给出$F[x]$上的模$V_A$的一个表示。在$\mathbb{Z}$上，用列消元化为阶梯形后，可由主元之积得到$\mathbb{Z}^n / A\mathbb{Z}^k$的阶；对方阵有$|\det A|$（@alg:modh-quotient-order，@prop:modh-quotient-order）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $V_T$ | 兰兰关于$F[x]$的算子$T$在$V$上的模 | @sec:modh-modules |
| $\operatorname{Hom}_R(M, N)$ | 兰兰从$M$到$N$的同态模 | @sec:modh-homomorphisms |
| $\operatorname{coker} \varphi$ | $\varphi$的余核，其目标的商域由其像构成 | @sec:modh-homomorphisms |
| $M \oplus N$ | 两个模的直和 | @sec:modh-direct-sums |
| $\operatorname{Ann}(m)$ | $m$的消去子，标量 $r$ 满足 $rm = 0$ | @sec:modh-torsion |
| $M_{\mathrm{tors}}$ | 域上模的挠子模 | @sec:modh-torsion |

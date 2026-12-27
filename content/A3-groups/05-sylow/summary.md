---
title: 本章小结
---

- 设$|G| = p^k m$，其中$p \nmid m$。一个 Sylow $p$-子群是阶为$p^k$的子群，而它们的个数记为$n_p$（@def:syl-sylow-subgroup，@def:syl-number）。
- 二项式系数 $\binom{p^k m}{p^k}$同余于 $m$模 $p$（@lem:syl-binomial-mod-p），来自 $(1 + x)^{p} \equiv 1 + x^{p}$。
- 第一定理：Sylow $p$-子群存在（@thm:syl-first）。Wielandt 的证明让$G$作用在其大小为$p^k$的子集上，并取一个轨道中集合的稳定子；该轨道的大小与$p$互素。
- 第二定理：每个$p$-子群都包含在某个给定 Sylow $p$-子群的共轭中，因此所有 Sylow $p$-子群都共轭（@thm:syl-second）。
- 第三定理：$n_p = [G : N_G(P)]$，$n_p$整除$m$，且$n_p \equiv 1 \pmod p$（@thm:syl-third）。一个 Sylow 子群是正规的，当且仅当$n_p = 1$。
- $|\mathrm{GL}_n(\mathbb{F}_p)| = \prod_{i=0}^{n-1} (p^n - p^i)$，且上单位三角矩阵构成一个阶为$p^{n(n-1)/2}$的 Sylow $p$-子群$U_n(\mathbb{F}_p)$。
- 若$p < q$且$p \nmid q - 1$，则阶为$pq$的每个群都是循环群。阶小于 60 且不是素数的群都不是单群；证明的方法是数 Sylow 子群及其元素，或者让群作用在这些 Sylow 子群上。
- Frattini 引理：若$H$是$G$的正规子群，且$P$是$H$的 Sylow 子群，则$G = H \, N_G(P)$。一个 Sylow 子群的正规化子就是它自己。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{Syl}_p(G)$ | $G$的 Sylow $p$-子群的集合 | @sec:syl-question |
| $n_p$ | Sylow $p$-子群的个数 | @sec:syl-question |
| $U_n(\mathbb{F})$ | $\mathbb{F}$上的上单位三角$n$×$n$矩阵 | @sec:syl-matrix |

---
title: 本章小结
---

- $t_M(n)$是最坏情况；寄存器程序具有单位成本和对数成本（@def:pnp-time）。
- P 与模型无关，但带$\mathrm{mul}$的单位成本不是多项式（@thm:pnp-multitape、@thm:pnp-register-cost、@prop:pnp-unit-cost）。
- 有界停机问题在一进制下属于P，在二进制下不属于P，而Presburger算术需要双指数时间（@prop:pnp-bounded-halting-decidable，@thm:pnp-fischer-rabin）。
- NP 是多项式有界$\Sigma_1$集合类（@prop:pnp-np-sigma-one）。
- 一个$T$步的运行是具有$O(T^2)$个子句的CNF公式，它证明了Cook和Levin（@thm:pnp-bounded-tableau）的定理。
- 对角化可以相对化，并且存在预言机，使P与NP在两侧各占优势（@thm:pnp-baker-gill-solovay）。

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $t_M(n)$ | 输入长度为$n$时，$M$所用的最多步数 | @sec:pnp-time |
| $\ell(x)$ | $x$的二进制位数 | @sec:pnp-time |
| $\mathrm{TIME}(t)$ | 在一条磁带上用时间$O(t(n))$可判定的集合 | @sec:pnp-invariance |
| $\mathrm{BH}$, $\mathrm{BH}_2$ | 有界停机，以一进制和二进制表示的界限 | @sec:pnp-feasible |
| $z_{t, x, \sigma}$ | 经$t$步后，单元格$x$中为$\sigma$ | @sec:pnp-cook-levin |
| $\mathrm{P}^A$、$\mathrm{NP}^A$ | 带预言机$A$的$\mathrm{P}$和$\mathrm{NP}$ | @sec:pnp-relativize |

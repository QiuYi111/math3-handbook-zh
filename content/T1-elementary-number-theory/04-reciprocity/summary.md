---
title: 本章小结
---

- 对于不同的奇素数$p$和$q$，有$\left(\frac{p}{q}\right) \left(\frac{q}{p}\right) = (-1)^{\frac{p-1}{2} \cdot \frac{q-1}{2}}$（@thm:rcp-reciprocity）。两个符号相同，除非$p \equiv q \equiv 3 \pmod 4$。加上关于$-1$和 2 的补充律，互反律可以计算每个勒让德符号，并且$a$是否为模$p$的平方数只取决于$p$模$4|a|$。
- 爱森斯坦引理把奇$a$的$\left(\frac{a}{p}\right)$写成$(-1)^T$，其中$T = \sum_k \lfloor ka/p \rfloor$（@thm:rcp-eisenstein）。分别对$p$和$q$的两个和在计数一个有$\frac{p-1}{2} \cdot \frac{q-1}{2}$个点的矩形的对角线下方和上方的格点（@prop:rcp-lattice-count），这就证明了互反律。
- 高斯和$g = \sum_a \left(\frac{a}{p}\right) \zeta^a$满足$g^2 = \left(\frac{-1}{p}\right) p$（@thm:rcp-gauss-sum-square）。把$g$的$q$次方用模$q$和$\Phi_p$的多项式以两种方式计算，就得到第二个证明。
- 雅可比符号把勒让德符号推广到正奇模数（@def:rcp-jacobi）。它满足同样的互反律（@thm:rcp-jacobi-reciprocity），所以@alg:rcp-jacobi可以用大约欧几里得算法的步数计算它以及每个勒让德符号，而不需要分解因数。雅可比符号为 1 并不能说明$a$是平方数（@pit:rcp-jacobi-not-square）。
- 互反律决定哪些素数整除$n^2 + 1$、$n^2 - 2$和$n^2 + n + 1$（@prop:rcp-primes-n2-plus-1），并给出费马数的佩平判别法。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\left(\frac{a}{n}\right)$ | $a$模奇数正数$n$的 Jacobi 符号，即$n$的素因子上的 Legendre 符号之积 | @sec:rcp-jacobi |
| $\Phi_p(x)$ | 迦罗瓦多项式 $1 + x + \dots + x^{p - 1}$ 对于素数 $p$，其根是除 1 外的所有 $p$ 次单位根 | @sec:rcp-gauss-sums |

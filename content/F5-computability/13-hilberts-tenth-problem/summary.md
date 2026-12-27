---
title: 本章小结
---

- 丢番图集是使某个整系数多项式方程在$\mathbb{N}$中有解的那些参数组成的集合。这类集合在$\vee$、$\wedge$和$\exists$下封闭（@def:mrdp-diophantine、@prop:mrdp-closure、@fig:mrdp-examples）。
- 丢番图集都是可枚举的，而MRDP定理给出了逆命题。因此希尔伯特第十问题没有算法，并且存在一个通用方程，也存在着表示素数的多项式（@thm:mrdp-ce、@thm:mrdp-mrdp、@thm:mrdp-tenth、@prop:mrdp-primes）。
- $x^2 - (a^2 - 1) y^2 = 1$的解是佩尔序列。它们的同余式与降阶引理能从余数恢复出下标（@def:mrdp-pell-sequence、@thm:mrdp-pell-solutions、@prop:mrdp-congruences、@prop:mrdp-step-down）。
- $y = y_k(a)$和$m = n^k$是丢番图的，二项式、阶乘、乘积以及$\preceq$也是丢番图的（@thm:mrdp-exponential，@prop:mrdp-binomial）。
- 中国剩余定理把一个有界的$\forall$合并成一个数（@thm:mrdp-bounded，@cor:mrdp-bounded）。
- MRDP定理的两种证明：一种对有界公式归纳，另一种利用寄存器机运行的各位数字（@prop:mrdp-register，@alg:mrdp-arithmetize）。

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $x_n(a)$, $y_n(a)$ | 佩尔序列，$x_n + y_n \sqrt{a^2 - 1} = (a + \sqrt{a^2 - 1})^n$ | @sec:mrdp-pell |
| $a \preceq b$ | $a$的每个二进制位$1$都是$b$的二进制位$1$ | @sec:mrdp-exponential |

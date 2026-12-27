---
title: 本章小结
---

- $\operatorname{Tor}_i^R(M, N)$和$\operatorname{Ext}_R^i(M, N)$分别是$\otimes$和$\operatorname{Hom}$的导出函子。可以解析其中任一个变量（@thm:exto-tor-balance、@thm:exto-ext-balance）。
- $N$是平坦的，当且仅当对所有有限生成的右理想$I$都有$\operatorname{Tor}_1^R(R/I, N) = 0$（@thm:exto-flat）。同理，$\operatorname{pd} M \leq n$当且仅当$\operatorname{Ext}_R^{n+1}(M, -) = 0$（@prop:exto-dimension）。
- $\operatorname{Ext}^1(A, B)$是由$A$对$B$的扩张类构成的群，运算为 Baer 和（@thm:exto-extensions、@thm:exto-baer-sum）。$\operatorname{Ext}^n(A, B)$由含$n$个内项的正合序列类组成（@thm:exto-yoneda），其乘法是拼接（@prop:exto-yoneda-product）。
- 正则序列的Koszul复形是一个解析（@thm:exto-koszul-regular）。在$S = k[x_1, \dots, x_n]$上，它计算$\operatorname{Tor}_i^S(k, M)$，这在$0$中对$i > n$成立（@cor:exto-koszul-tor）。
- 循环模决定全局维数（@thm:exto-cyclic-test），并且$\operatorname{gl.dim} R[x] = \operatorname{gl.dim} R + 1$（@thm:exto-polynomial-ring）。
- $k[x_1, \dots, x_n]$上的每个有限生成模都有一个长度不超过$n$的有限生成自由分解（@thm:exto-hilbert）。极小分次分解满足$\beta_{ij} = \dim_k \operatorname{Tor}_i^S(k, M)_j$（@prop:exto-minimal-graded）。
- 在主理想整环上，$H(C \otimes D)$和$H(C \otimes M)$由$\otimes$和$\operatorname{Tor}_1$给出，$H(\operatorname{Hom}(C, M))$由$\operatorname{Hom}$和$\operatorname{Ext}^1$给出。这些序列是自然的，但它们的分裂不是（@thm:exto-kunneth、@thm:exto-universal-coefficients）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{Tor}_i^R(M, N)$ | 张量积的左导函子 | @sec:exto-tor |
| $\operatorname{Ext}^i_R(M, N)$ | Hom 的右导出函子 | @sec:exto-ext |
| $\varepsilon_n$ | $(-1)^{n(n+1)/2}$的符号 | @sec:exto-ext |
| $c(\xi)$ | 扩张的类 | @sec:exto-extensions |
| $K(x_1, \dots, x_n)$ | 序列的Koszul复形 | @sec:exto-koszul |
| $H_i(x_1, \dots, x_n; M)$ | 以$M$为系数的Koszul同调 | @sec:exto-koszul |
| $\operatorname{gl.dim} R$ | 环的全局维数 | @sec:exto-global |
| $S(-a)$ | 分次自由模，在次数$a$处有一个生成元 | @sec:exto-hilbert |
| $\beta_{ij}$ | 一个模的分次贝蒂数 | @sec:exto-hilbert |

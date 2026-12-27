---
title: 本章小结
---

- 一个模$n$的完全剩余系包含每个类中的一个整数，当$\gcd(a, n) = 1$（@prop:zn-shift-scale）时，$x \mapsto ax + b$将其移至另一类。具有其和与积的各类构成$\mathbb{Z}/n\mathbb{Z}$，F1将其记为$\mathbb{Z}_n$。
- 每个非零类$a$在$\gcd(a, n) = 1$时是单位，否则是零因子（@prop:zn-unit-iff-coprime）。$\varphi(n)$个单位构成$(\mathbb{Z}/n\mathbb{Z})^{\times}$，对乘积和逆元封闭，将约化剩余系乘以一个单位会使其重新排列。
- 同余式$ax \equiv b \pmod n$有解当且仅当$d = \gcd(a, n)$整除$b$，此时它有$d$个解，彼此相距$n/d$（@thm:zn-linear-congruence）。
- 对于互素的$m$和$n$，映射$x \mapsto (x \bmod m, x \bmod n)$是保持和、积以及单位（@thm:zn-crt-map）的双射。因此，根的个数在$n$的素数幂上相乘（@prop:zn-root-count）。对于任意模数，方程组$x \equiv a \pmod m$、$x \equiv b \pmod n$可解当且仅当$a \equiv b \pmod{\gcd(m, n)}$（@prop:zn-crt-general）。
- 对质数模而言，次数为$d$的多项式最多有$d$个根（@thm:zn-lagrange）；对模8而言，$x^2 \equiv 1$有四个根。因此可得$x^{p-1} - 1 \equiv (x - 1) \cdots (x - p + 1)$，以及威尔逊定理：$n \geq 2$是质数当且仅当$(n - 1)! \equiv -1 \pmod n$（@thm:zn-wilson）。
- 满足$p \nmid f'(a)$的模$p$的根$a$，恰好提升为模每个$p^k$的一个根，每次提升一位$p$进制数字（@thm:zn-hensel、@alg:zn-hensel）。当$p \mid f'(a)$时，一个根提升为$p$个根，或者不能提升。
- 重复平方法计算$a^e \bmod n$，至多用$2 \log_2 e$次乘法（@prop:zn-power-cost）。扩展欧几里得算法求逆元（@alg:zn-inverse），加纳尔方法一次解一个模数的同余方程组（@alg:zn-crt）。Go 语言包`modarith`实现了这三种方法以及亨泽尔提升。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbb{Z}/n\mathbb{Z}$ | 模$n$的整数，模$n$的剩余类及其加法与乘法 | @sec:zn-residues |
| $(\mathbb{Z}/n\mathbb{Z})^{\times}$ | 模$n$的单位，即有逆元的类 | @sec:zn-units |

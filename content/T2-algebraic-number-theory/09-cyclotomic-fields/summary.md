---
title: 本章小结
---

- 当$p$为奇数时，数$x^p + y^p$是$p$个因子$x + \zeta^i y$的乘积（@eq:cyfd-factor）。
- 对每个$n$，$\mathbb{Q}(\zeta_n)$的整数环都是$\mathbb{Z}[\zeta_n]$（@thm:cyfd-integers）。@eq:cyfd-discriminant给出了判别式；当$n \not\equiv 2 \pmod 4$时，分歧的素数是那些整除$n$的素数（@cor:cyfd-ramified）。
- 对于$n = p^am$，其中$p \nmid m$时，素数$p$满足$e = \varphi(p^a)$，并且$f$是$p$模$m$的阶（@prop:cyfd-splitting）。在子域中，要在商群中计算（@prop:cyfd-subfield）。
- $\mathbb{Z}[\zeta_p]$的每个单位都是$\zeta_p$的幂乘以一个实数单位（@lem:cyfd-kummer-units）。
- 如果$\mathbb{Q}(\zeta_p)$的类群中没有阶为$p$的元素，那么素数$p$是正则的（@def:cyfd-regular）。这时，一个$p$次幂为主理想的理想本身也是主理想（@lem:cyfd-regular）。
- $\mathbb{Z}[\zeta_3]$和$\mathbb{Z}[\zeta_5]$是欧几里得域（@prop:cyfd-euclidean）。$\mathbb{Z}[\zeta_{23}]$没有唯一分解性质（@prop:cyfd-twenty-three）。
- 若$p$为正规，则$x^p + y^p = z^p$在$p \nmid xyz$（@thm:cyfd-first-case）下无解。
- 方程$x^3 + y^3 = uz^3$带单位$u$在$\mathbb{Z}[\zeta_3]$中无解，具有$xyz \neq 0$（@thm:cyfd-three）。
- 已说明而未经证明：$p$是正则的，当且仅当它不能整除$B_2, \dots, B_{p-3}$（@thm:cyfd-criterion）中的任何分子。对于正则的$p$，第二种情况也成立（@thm:cyfd-regular-flt）。
- 对于$p \equiv 1 \pmod 3$，曲线$x^3 + y^3 = 1$在$\mathbb{F}_p$上有$p - 2 + A$个点，其中$4p = A^2 + 27B^2$且$A \equiv 1 \pmod 3$（@thm:cyfd-cubic-count）。
- 施蒂克尔贝格定理给出了每个$p$的共轭理想的主乘积（@thm:cyfd-stickelberger，已陈述）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\zeta_n$, $\zeta$ | 单位根 $e^{2\pi i/n}$, 和 $\zeta_p$ 对于奇素数 $p$ 的文本 | @sec:cyfd-opening |
| $\lambda$ | 兰兰在$1 - \zeta$上的素元$p$ | @sec:cyfd-integers |
| $\sigma_a$ | 自同构 $\zeta_n \mapsto \zeta_n^a$ | @sec:cyfd-splitting |
| $\omega$ | 单位根 $\zeta_3$ | @sec:cyfd-exponent-three |
| $B_k$ | 指数为$k$的伯努利数 | @sec:cyfd-criterion |
| $\chi_0$ | $\mathbb{F}_p^\times$的平凡特征 | @sec:cyfd-jacobi |
| $g(\chi)$ | 一个特征的高斯和 $\chi$ | @sec:cyfd-jacobi |
| $J(\chi, \psi)$ | Jacobi 和 $\chi$ 与 $\psi$ | @sec:cyfd-jacobi |
| $C_i$ | 订单为$1$或$p$的类上，$\sigma_a$是乘以$a^i$ | @sec:cyfd-after |

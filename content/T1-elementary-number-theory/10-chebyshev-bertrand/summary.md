---
title: 本章小结
---

- 素数计数函数$\pi(x)$统计不超过$x$的素数个数（@def:cheb-prime-counting）。切比雪夫函数$\theta(x)$和$\psi(x)$给每个素数或素数幂赋权$\log p$（@def:cheb-theta-psi）。高斯和勒让德猜测$\pi(x)$接近$x/\log x$。
- 素数在$n!$中的指数是$\sum_k \lfloor n/p^k \rfloor = (n - s_p(n))/(p - 1)$（@def:cheb-valuation,@thm:cheb-legendre-formula）。素数在$\binom{m + n}{m}$中的指数是$m + n$在底数为$p$时的进位次数（@prop:cheb-kummer）。
- $\binom{2n}{n}$介于$4^n/(2n)$与$4^n$之间（@prop:cheb-central-bounds）。它的素因数幂都不超过$2n$，它恰好包含$(n, 2n]$中的每个素数一次，不包含$(2n/3, n]$中的任何素数（@prop:cheb-central-primes）。
- 不超过$n$的所有素数之积小于$4^n$（@prop:cheb-primorial）。加上中间的系数，就得到$\frac12 \log 2 \cdot n/\log n \leq \pi(n) < 4n/\log n$（@thm:cheb-bounds）。素数定理即$\pi(x) \log x/x \to 1$，于 1896 年被证明（@rem:cheb-pnt）。
- 对每个$n \geq 1$，在$(n, 2n]$中都存在一个素数（@thm:cheb-bertrand），因此$p_{k + 1} < 2p_k$（@prop:cheb-gaps）。
- $\sum_{p \leq x} 1/p > \log \log x - 1$，所以$1/p$的和发散（@prop:cheb-reciprocals）。
- 若素数$q \nmid n$整除$\Phi_n(a)$，则该素数$\equiv 1 \pmod n$（@def:cheb-cyclotomic,@prop:cheb-cyclotomic-divisors），因此形如$\equiv 1 \pmod n$的素数有无穷多个（@thm:cheb-primes-one-mod-n）。狄利克雷定理说明，对每个满足$\gcd(a, n) = 1$的$a$，这类中都有无穷多个素数（@thm:cheb-dirichlet）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\pi(x)$ | 不超过$x$的素数$p$的个数，且$p$ | @sec:cheb-counting |
| $\theta(x)$ | 切比雪夫函数：对所有不超过$x$的素数$p$，求$\log p$之和 | @sec:cheb-counting |
| $\psi(x)$ | 切比雪夫函数：对所有不超过$x$的$n$，求$\Lambda(n)$之和 | @sec:cheb-counting |
| $v_p(n)$ | 非零整数$n$的$p$进赋值，即使$p^k$整除$n$的最大$k$ | @sec:cheb-legendre-formula |
| $s_p(n)$ | $n$以$p$为底的各位数字之和 | @sec:cheb-legendre-formula |
| $n\#$ | 素数阶乘：所有不超过$n$的素数$p$之积 | @sec:cheb-bounds |
| $\Phi_n(x)$ | 第$n$个分圆多项式，即所有本原$n$次单位根$\zeta$所对应的$x - \zeta$之积 | @sec:cheb-progressions |
| $\operatorname{li}(x)$ | 对数积分，即$1/\log t$从 2 到$x$的积分 | @sec:cheb-bounds |

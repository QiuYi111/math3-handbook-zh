---
title: 本章小结
---

- 一个乘性函数由其在素数幂处的取值决定。如果$f$是乘性的，那么$\sum_{d \mid n} f(d)$（@thm:arf-multiplicative-sum）也是乘性的，从而得到$\tau$和$\sigma$（@prop:arf-tau-sigma-formulas）的公式。
- 偶完美数恰好是$2^{p-1}(2^p - 1)$，且$2^p - 1$为梅森素数（@thm:arf-euclid-euler），而$2^p - 1$仅在$p$为素数时（@prop:arf-mersenne-prime-exponent）可能为素数。目前尚未发现奇完美数。
- 在狄利克雷卷积$f * g$下，一个函数有逆元当且仅当$f(1) \neq 0$（@thm:arf-convolution-group），而乘性函数构成一个子群（@prop:arf-convolution-multiplicative）。
- $\mathbf{1}$的逆是$\mu$。所以$g = f * \mathbf{1}$当且仅当$f = g * \mu$（@thm:arf-mobius-inversion）。例子是$\varphi = \mu * \mathrm{id}$（@prop:arf-phi-mobius）以及原始项链和不可约多项式的个数（@prop:arf-irreducible-count）。
- $\sum_{n \leq x} \tau(n)$是$x \log x$加上至多$x$（@thm:arf-divisor-sum）的误差，而双曲线法将误差改进为$O(\sqrt{x})$（@prop:arf-hyperbola）。$\sum_{n \leq x} \varphi(n)$是$3x^2/\pi^2$加上至多$x(2 + \log x)$（@prop:arf-phi-sum）的误差，因此两个整数互素的概率接近$6/\pi^2$。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\tau(n)$ | $n$的正约数的个数 | @sec:arf-functions |
| $\sigma(n)$ | $n$的正约数之和 | @sec:arf-functions |
| $\sigma_k(n)$ | $n$的正约数的$k$次幂之和 | @sec:arf-functions |
| $\omega(n)$ | $n$的不同质因数的个数 | @sec:arf-functions |
| $\Omega(n)$ | $n$的质因数个数（含重数） | @sec:arf-functions |
| $\mu(n)$ | Möbius函数，当大于1的平方数整除$n$时为0，当$n$是$k$个不同质因数的乘积时为$(-1)^k$ | @sec:arf-functions |
| $\lambda(n)$ | 李维函数 $(-1)^{\Omega(n)}$ | @sec:arf-functions |
| $\Lambda(n)$ | 冯·曼戈尔特函数：当$n$是质数$p$的幂时为$\log p$，否则为0 | @sec:arf-functions |
| $f * g$ | 两个数论函数的狄利克雷卷积，是$f(d) g(n/d)$在$n$的所有因数$d$上的和 | @sec:arf-convolution |

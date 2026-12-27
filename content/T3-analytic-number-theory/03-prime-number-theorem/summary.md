---
title: 本章小结
---

- 陈述$\pi(x) \sim \frac{x}{\log x}$、$\theta(x) \sim x$、$\psi(x) \sim x$和$p_n \sim n \log n$等价（@prop:anpt-equivalents）。
- $\psi(x)$的误差项给出$\pi(x) - \operatorname{li}(x)$的误差项（@prop:anpt-transfer），且$\operatorname{li}(x)$有按$\frac{1}{\log x}$的幂的展开（@prop:anpt-li-expansion）。
- $-\frac{\zeta'(s)}{\zeta(s)}$在直线$\sigma = 1$（@lem:anpt-log-derivative）上仅有一个极点位于1处。该处若存在零点，则会与$\psi(x) \sim x$（@prop:anpt-converse）相矛盾。
- 若一个有界函数在其拉普拉斯变换跨越直线$\operatorname{Re} z = 0$（@thm:anpt-newman）时连续，则该函数具有收敛积分。对于$a_n \ge 0$，这得到$A(x) \sim cx$（@thm:anpt-tauberian）。
- 素数定理是情形 $a_n = \Lambda(n)$（@thm:anpt-prime-number）。
- Wiener 和 Ikehara 的定理对$A(x)$不需要界（@thm:anpt-wiener-ikehara，@prop:anpt-ikehara-smooth）。
- $M(x) = o(x)$、$\sum \frac{\mu(n)}{n} = 0$和$\sum \frac{\Lambda(n) - 1}{n} = -2\gamma$（@thm:anpt-mobius）。
- 塞尔伯格公式有一个初等证明（@thm:anpt-selberg），它可导出无需复数的定理。
- 不超过$x$的两个素数的乘积大约有$\frac{x \log \log x}{\log x}$个（@prop:anpt-two-primes）。
- 勒让德递推在$O(x^{3/4})$步内得到$\pi(x)$（@alg:anpt-prime-count）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{li}(x)$ | 对数积分，即从 2 到 $x$ 的 $1/\log t$ 的积分 | @sec:anpt-opening |
| $M(x)$ | Möbius 函数 $\mu(n)$ 的和 $n$ 至多为 $x$ | @sec:anpt-mobius |

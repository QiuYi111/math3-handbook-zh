---
title: 本章小结
---

- 对$\sigma > 1$，$L(s, \chi)$的对数是$\frac{\chi(p)^k}{k p^{ks}}$的和，其中$k \ge 2$的项之和至多为$\frac12$（@lem:anpr-log-l）。
- 如果对所有模$q$的$\chi \ne \chi_0$都有$L(1, \chi) \ne 0$，那么每个与$q$互素的类都含有无穷多个质数（@prop:anpr-reduction）。
- 对$s > 1$，所有$L(s, \chi)$的乘积至少为1，因此对复$\chi$有$L(1, \chi) \ne 0$（@prop:anpr-complex）。
- 对实$\chi$，数$r(n) = \sum_{d \mid n} \chi(d)$$\ge 0$，且在平方数处$\ge 1$（@lem:anpr-positive）。由此得到$L(1, \chi) \ge \frac{c}{\sqrt q \log q}$，其中$c$是有效的（@thm:anpr-lower-bound），所以$L(1, \chi) \ne 0$总成立（@thm:anpr-nonvanishing）。
- 一个类中$\frac{\log p}{p}$之和为$\frac{\log x}{\varphi(q)} + O_q(1)$（@thm:anpr-dirichlet），而$\frac1p$之和有一个常数$B(q, a)$（@cor:anpr-mertens）。
- $L(1 + it, \chi) \ne 0$（@thm:anpr-line），因此所有与$q$互素的类在极限情况下拥有相同的素数份额（@thm:anpr-prime-number）。
- 质数的平方只出现在平方类中，其大小为$\frac{\sqrt x}{\log x}$（@prop:anpr-squares）。
- 存在具有任意给定勒让德符号的素数（@prop:anpr-prescribed-symbols）。一个在除有限多个素数外对所有素数都是平方的数本身是平方数（@cor:anpr-squares）。
- 一个筛法统计各类并找出领先者的全部变化（@alg:anpr-class-count，@alg:anpr-race）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\pi(x; q, a)$, $\theta(x; q, a)$, $\psi(x; q, a)$ | 模$q$的类$a$中的素数计数 | @sec:anpr-opening |
| $r(n)$ | 一个实特征在$n$的约数上的和 | @sec:anpr-real |
| $B(q, a)$ | 类中$1/p$之和的常数项 | @sec:anpr-dirichlet |
| $\Pi(x; q, a)$ | 一个类中的素数幂，带有权重 $1/k$ | @sec:anpr-races |
| $N_q(a)$ | 模 $q$ 下 $a$ 的平方根个数 | @sec:anpr-races |

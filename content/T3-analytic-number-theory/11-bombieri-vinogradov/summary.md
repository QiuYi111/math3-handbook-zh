---
title: 本章小结
---

- 模$q$的一个剩余类中的误差是模$q$的特征的均值。本原特征可以替代它们，代价为$O(\log^2 qy)$（@lem:anbv-reduction）。模$r$的本原特征随后以约$\frac{1}{\varphi(r)}$的权重计数，最多差一个对数项（@lem:anbv-phi-sum）。
- 导子不超过$\log x$的幂时，需要西格尔与瓦尔菲茨定理（@lem:anbv-small-conductors）。对更高的幂，其证明不给出计算误差项中常数的方法。
- 对更大的导子，沃恩恒等式和大筛法把$\max_y |\psi(y, \chi)|$的总和界定为$(x + x^{5/6} Q + x^{1/2} Q^2) \log^4 x$（@thm:anbv-vaughan-mean）。
- 所有$q \le \sqrt x \, (\log x)^{-A - 5}$的最大误差相加得到$O_A(x (\log x)^{-A})$（@thm:anbv-bombieri-vinogradov）。同样的情况适用于$\pi$（@cor:anbv-pi-form），权重为$\tau(q)^k$且幂次更大（@cor:anbv-weighted），以及$\mu$（@thm:anbv-mobius）。
- 所有类上的均方值在模不超过$x (\log x)^{-A}$（@thm:anbv-bdh）时都很小。它对最差的类或某个固定类没有任何说明。
- 满足$p \le x$的$p - 1$共有$1.9436 x$个除子，误差更小（@thm:anbv-titchmarsh）。
- 素数具有分布水平$\frac12$（@def:anbv-level）。Elliott 与 Halberstam 的猜想断言：每个高于$\frac12$的分布水平都能推出素数之间的有界间隔，而 Zhang 与 Maynard 在没有这一猜想的情况下也证明有界间隔。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $E(y; q, a)$ | $\psi(y; q, a) - \frac{y}{\varphi(q)}$ | @sec:anbv-opening |
| $E^*(x, q)$ | 在$1 \le y \le x$中的最大 $\lvert E(y; q, a) \rvert$，其中$a$与$q$互素 | @sec:anbv-opening |
| $\psi(y, \chi)$ | $\sum_{n \le y} \Lambda(n) \chi(n)$ | @sec:anbv-reduction |
| $C$ | $\prod_p \big( 1 + \frac{1}{p(p - 1)} \big) = 1.9436\ldots$ | @sec:anbv-reduction |
| $R_1$ | 小导子与大导子之间的界线，即$\log x$的幂 | @sec:anbv-theorem |
| $M(y, \chi)$ | $\sum_{n \le y} \mu(n) \chi(n)$ | @sec:anbv-forms |
| $\theta$ | $x$的指数，也是分布水平 | @sec:anbv-level |

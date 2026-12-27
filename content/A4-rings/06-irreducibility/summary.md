---
title: 本章小结
---

- 域上次数为 2 或 3 的多项式不可约，当且仅当它没有根（@thm:irrt-degree-three）。在$\mathbb{Q}$上，本原多项式的有理根是形如$r/s$的分数，其中$r \mid a_0$且$s \mid a_n$。从四次开始，没有根并不意味着不可约：$x^4 + 4 = (x^2 + 2x + 2)(x^2 - 2x + 2)$。
- 模素数$p$的约化把$\mathbb{Z}[x]$映到$\mathbb{F}_p[x]$（@def:irrt-reduction）。若$f$是本原的，$p$不整除它的首项系数，且$\overline{f}$在$\mathbb{F}_p$上不可约，则$f$在$\mathbb{Q}$上不可约（@thm:irrt-mod-p）。模若干素数的因式次数限制了$\mathbb{Z}$上的因式次数，而交集为空即可证明不可约（@prop:irrt-mod-p-degrees）。
- 艾森斯坦判别法：若$p$整除除首项系数外的所有系数，且$p^2$不整除常数项，则本原多项式$f$不可约（@thm:irrt-eisenstein）。证明是模$p$约化，此时$\overline{f} = \overline{a_n} x^n$。所以对每个$n$，$x^n - p$都不可约；平移$x \mapsto x + a$推广了这一判别法（@prop:irrt-shift）。利用平移，可证对每个素数$p$，$\Phi_p(x)$都不可约（@prop:irrt-cyclotomic-prime）。
- 在$\mathbb{F}_p$上，多项式$x^{p^n} - x$是所有次数整除$n$的首一不可约多项式的乘积，每个出现一次（@prop:irrt-frobenius-product）。所以$p^n = \sum_{d \mid n} d N_p(d)$，即高斯公式（@thm:irrt-count）。每个次数的不可约多项式都存在，且在$n$中，次数为$n$的首一多项式约有@cor:irrt-exists是不可约的。
- 多项式$x^4 + 1$在$\mathbb{Q}$上不可约，但模每个素数都可约（@prop:irrt-x4-plus-1）。模奇素数时，$-1$、$2$和$-2$中有一个是平方（@lem:irrt-squares），每种情形都给出一个因式分解。所以，模素数约化永远不能证明$x^4 + 1$不可约。
- 在$\mathbb{F}_p$上因式分解时，去除重复因子用$\gcd(f, Df)$，按次数拆分用$\gcd(f, x^{p^d} - x)$，相同次数的因子用Berlekamp方法拆分。在$\mathbb{Z}$上因式分解时，先模一个素数因式分解，再模$p^k$提升因子，并检验提升后因子的乘积。@prop:irrt-factor-bound的界限说明$p^k$必须多大。
- 对不整除$n$的素数$q$，$\Phi_n(x)$的每个不可约因式的次数都等于$q$模$n$的阶（@prop:irrt-cyclotomic-mod-q）。特别地，$\Phi_n$模$q$有根，当且仅当$q \equiv 1 \pmod n$。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\overline{f}$ | $\mathbb{Z}[x]$中$f$模$p$的约化 | @sec:irrt-mod-p |
| $\Phi_p(x)$ | 素数$p$的分圆多项式$x^{p-1} + \dots + x + 1$ | @sec:irrt-eisenstein |
| $N_p(n)$ | $\mathbb{F}_p$上次数为$n$的首一不可约多项式的个数 | @sec:irrt-finite-fields |
| $\Phi_n(x)$ | $n$的分圆多项式，来自T1 | @sec:irrt-cyclotomic |

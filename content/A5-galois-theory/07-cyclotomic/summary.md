---
title: 本章小结
---

- 域中的$n$次单位根构成一个循环群。当特征不整除$n$（@prop:cycl-roots-cyclic）时，$x^n - 1$的分裂域中有$n$个这样的单位根。分圆域$\mathbb{Q}(\zeta_n)$是$x^n - 1$在$\mathbb{Q}$上的分裂域（@sec:cycl-roots）。
- 分圆多项式$\Phi_n$是$x - \zeta$在所有本原$n$次单位根$\zeta$上的乘积（@def:cycl-cyclotomic-polynomial）。它满足$x^n - 1 = \prod_{d \mid n}\Phi_d$（@prop:cycl-product），且首一、系数为整数（@thm:cycl-integer-coeffs）。
- $\Phi_n$的系数为$0$和$\pm 1$（当$n < 105$时），但$\Phi_{105}$在$x^7$和$x^{41}$处的系数为$-2$（@prop:cycl-phi105）。
- $\Phi_n$在$\mathbb{Q}$上不可约，所以$[\mathbb{Q}(\zeta_n) : \mathbb{Q}] = \varphi(n)$（@thm:cycl-irreducible）。证明对每个满足$p \nmid n$的素数取模，并用弗罗贝尼乌斯映射证明$\zeta^p$是$\zeta$的共轭。
- $\operatorname{Gal}(\mathbb{Q}(\zeta_n)/\mathbb{Q}) \cong (\mathbb{Z}/n\mathbb{Z})^\times$，其中$\sigma_a(\zeta) = \zeta^a$（@thm:cycl-galois-group）。$\mathbb{Q}(\zeta_m)$与$\mathbb{Q}(\zeta_n)$的合成域是$\mathbb{Q}(\zeta_{\operatorname{lcm}(m,n)})$，它们的交是$\mathbb{Q}(\zeta_{\gcd(m,n)})$（@prop:cycl-compositum）。
- 高斯周期是$\zeta_p^a$在$(\mathbb{Z}/p\mathbb{Z})^\times$的某个子群$H$的一个陪集上的和（@def:cycl-gauss-period）。它生成$H$的不动域，它的共轭就是其余各周期（@prop:cycl-periods-fixed）。
- 对于$p = 17$，长度为 8、4 和 2 的周期由四个二次方程（@prop:cycl-periods-17）求得，这给出了高斯关于$16\cos(2\pi/17)$的公式（@ex:cycl-gauss-formula）。正$n$边形可构造当且仅当$\varphi(n)$是 2 的幂（@thm:cycl-gauss-wantzel）。
- 对奇素数$p$，平方数构成的周期减去非平方数构成的周期，其平方为$p^* = (-1)^{(p-1)/2}p$，所以$\mathbb{Q}(\zeta_p)$的二次子域是$\mathbb{Q}(\sqrt{p^*})$（@prop:cycl-quadratic-subfield）。每个二次域都包含在某个分圆域中（@cor:cycl-quadratic-cyclotomic）。
- 阿贝尔扩张是群为阿贝尔群的伽罗瓦扩张（@def:cycl-abelian-extension）。分圆域的每个子域在$\mathbb{Q}$上都是阿贝尔扩张；克罗内克-韦伯定理（不证明）给出其逆命题（@thm:cycl-kronecker-weber）。
- 对素数模$q \nmid n$，$\Phi_n$是$\varphi(n)/e$个互异不可约因式的乘积，次数为$e$，$q$对$n$的阶为@thm:cycl-mod-q。一个整除$\Phi_n(a)$的素数$q \nmid n$是$\equiv 1 \pmod n$，且这样的素数有无穷多个（@prop:cycl-primes-1-mod-n）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\Phi_n(x)$ | 第$n$个分圆多项式，即$x - \zeta$在所有本原$n$次单位根$\zeta$上的乘积 | @sec:cycl-polynomials |
| $\varphi(n)$ | 欧拉 φ 函数：满足$1 \le k \le n$且与$n$互素的$k$的个数 | @sec:cycl-roots |
| $(\mathbb{Z}/n\mathbb{Z})^{\times}$ | 模$n$的单位，即具有逆元的类 | @sec:cycl-galois |

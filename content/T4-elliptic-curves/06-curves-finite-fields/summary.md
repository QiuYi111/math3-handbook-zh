---
title: 本章小结
---

- 对于奇数 $p$，$\#E(\mathbb{F}_p) = p + 1 + \sum_x \left(\frac{f(x)}{p}\right)$，其计算点的数量大约需要 $p$ 步（@prop:ecff-legendre-count，@alg:ecff-count）。
- 弗罗贝尼乌斯自同态$\varphi(x, y) = (x^q, y^q)$是同态，而$E(\mathbb{F}_{q^n})$是$\varphi^n - 1$的核（@def:ecff-frobenius，@prop:ecff-frobenius-hom）。弗罗贝尼乌斯的迹是$a = q + 1 - \#E(\mathbb{F}_q)$（@def:ecff-trace）。
- 次数是在态射上的一种正定二次型，且$\#E(\mathbb{F}_q) = \deg(\varphi - 1)$。这给出了哈塞界$|a| \le 2\sqrt{q}$和$\varphi^2 - a\varphi + q = 0$（@thm:ecff-hasse，@lem:ecff-char-poly）。
- $E(\mathbb{F}_q) \cong \mathbb{Z}/n_1 \times \mathbb{Z}/n_2$满足$n_1 \mid n_2$和$n_1 \mid q - 1$（@thm:ecff-structure）。在哈塞区间内用大步小步法，约用$4q^{1/4}$步即可求出一点的阶（@prop:ecff-bsgs-order）。
- $E$是超奇异的，当且仅当$p \mid a$；对$q = p \ge 5$来说，这意味着$\#E(\mathbb{F}_p) = p + 1$。例如$y^2 = x^3 - x$对应$p \equiv 3 \pmod 4$，$y^2 = x^3 + 1$对应$p \equiv 2 \pmod 3$。每个满足$|a| \le 2\sqrt{p}$的$a$都会出现（@def:ecff-supersingular，@prop:ecff-x3-minus-x，@prop:ecff-x3-plus-1，@thm:ecff-deuring）。
- $\#E(\mathbb{F}_{q^n}) = q^n + 1 - \alpha^n - \bar{\alpha}^n$，且ζ函数是$(1 - aT + qT^2)/((1 - T)(1 - qT))$。它的零点位于$\operatorname{Re} s = \tfrac12$上，这再次是哈塞界（@thm:ecff-extension-count，@def:ecff-zeta，@thm:ecff-zeta-rational）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $E(\mathbb{F}_q)$ | 坐标在$\mathbb{F}_q$中的$E$的全体点，连同$O$构成的群 | @sec:ecff-counting |
| $a_p$ | 定义在$\mathbb{F}_p$上的椭圆曲线的弗罗贝尼乌斯迹$p + 1 - \#E(\mathbb{F}_p)$ | @sec:ecff-counting |
| $\varphi$ | 椭圆曲线在$\mathbb{F}_q$上的弗罗贝尼乌斯自同态 $(x, y) \mapsto (x^q, y^q)$ | @sec:ecff-frobenius |
| $\deg(\psi)$ | 自同态$\psi$的次数，当$\psi$可分离时为$\#\ker(\psi) = \deg(\psi)$ | @sec:ecff-hasse |
| $\alpha$ | $T^2 - aT + q$的根，即定义在$\mathbb{F}_q$上的曲线的弗罗贝尼乌斯自同态的特征多项式 | @sec:ecff-zeta |
| $Z(E/\mathbb{F}_q, T)$ | $E$在$\mathbb{F}_q$上的ζ函数$\exp\bigl(\sum_{n \ge 1} N_n T^n/n\bigr)$，其中$N_n = \#E(\mathbb{F}_{q^n})$ | @sec:ecff-zeta |

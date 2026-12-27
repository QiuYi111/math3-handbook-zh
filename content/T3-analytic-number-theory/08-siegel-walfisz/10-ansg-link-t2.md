---
title: 链接：类数公式
---

本节供读过T2的读者参考，后面的章节不依赖本节。

## 西格尔定理与二次域 {#sec:ansg-t2-link link=T2}

*一个域。* 设$D$为基本判别式，并设$K = \mathbb{Q}(\sqrt D)$。域$K$的ζ函数是$\zeta_K(s) = \zeta(s) L(s, \chi_D)$（@prop:dzet-quadratic-factorization）。T2的类数公式给出它在$s = 1$处的留数，该留数是$L(1, \chi_D)$。当$D < 0$时，结果为$L(1, \chi_D) = \frac{2 \pi h}{w \sqrt{|D|}}$，第 8.7 节引用了这一结果。这里$h$是$K$的理想类数，而以$a$为第一基元素、由$\frac{-b + \sqrt D}{2}$表示的理想属于约化形式$(a, b, c)$。T2还把该公式化为有限和（@thm:dzet-finite-formula）。

*两个域。* 设$D_1 \neq D_2$为互素的基本判别式，$M = \mathbb{Q}(\sqrt{D_1}, \sqrt{D_2})$是次数为$4$的域。则@lem:ansg-four-factors中四个函数的乘积是$M$的ζ函数。因此$b(n)$是$M$中范数为$n$的理想个数，这再次说明$b(n) \ge 0$。当$D_1 = -3$且$D_2 = -4$时，该域是$\mathbb{Q}(e^{2 \pi i / 12})$。素数$p \equiv 1 \pmod{12}$分裂成四个范数为$p$的理想，且$b(p) = 4$。

*实域。* 当$D > 0$时，公式为$L(1, \chi_D) = \frac{2 h \log \varepsilon_D}{\sqrt D}$，其中基本单位为$\varepsilon_D > 1$。这样，西格尔定理只能给出乘积$h \log \varepsilon_D$的一个下界。是否对无穷多个实二次域有$h = 1$，目前还没有解决。

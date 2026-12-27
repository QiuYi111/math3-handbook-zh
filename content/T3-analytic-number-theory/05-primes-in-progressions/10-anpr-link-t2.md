---
title: 链接：类数公式
---

本节是T2读者的内容。后续章节不依赖于此节。

## 实特征与二次域 {#sec:anpr-t2-link link=T2}

第5.4节使用了数$r(n) = \sum_{d \mid n} \chi_D(d)$。对基本判别式$D$，这些数有具体含义：$r(n)$是$K = \mathbb{Q}(\sqrt D)$的整数环中范数为$n$的理想个数。因此显然$r(n) \ge 0$，且理想$(m)$给出$r(m^2) \ge 1$。$K$的ζ函数是$\zeta_K(s) = \zeta(s)\, L(s, \chi_D)$。

T2的类数公式指出，$\zeta_K$在$s = 1$处有单极点，其留数是正数的乘积。由因式分解，留数为$L(1, \chi_D)$。所以$L(1, \chi_D) > 0$。对$D < 0$，公式为$L(1, \chi_D) = \frac{2 \pi h}{w \sqrt{|D|}}$，其中类数为$h$，$K$中单位根的个数为$w$。对$D = -4$，有$h = 1$和$w = 4$，值为$\frac\pi4$。对$D = -163$，有$h = 1$和$w = 2$，值为$\frac{\pi}{\sqrt{163}} = 0.246069\ldots$

由$h \ge 1$，对$D < -4$得到$L(1, \chi_D) \ge \frac{\pi}{\sqrt{|D|}}$。这比@thm:anpr-lower-bound好，因子量级为$\log |D|$。

T2 一步处理所有模 $q$ 的特征（@thm:dzet-factorization，@cor:dzet-nonvanishing）。域 $\mathbb{Q}(e^{2\pi i/q})$ 的ζ函数是所有模 $q$ 的原始特征对应的函数 $L(s, \chi)$ 的乘积。它在 $s = 1$ 处有一个单极点，且只有 $\zeta(s)$ 能产生该极点。因此，其他因子均不为零。Dirichlet定理的推导与第5.2节相同（@thm:dzet-dirichlet）。

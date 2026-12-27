---
title: 本章小结
---

- 有限域有$p^n$个元素，其中$p$是它的特征，$n$是它作为$\mathbb{F}_p$上扩张的次数（@prop:fld-finite-field-size）。若$f$在$\mathbb{F}_p$上不可约，次数为$n$，则$\mathbb{F}_p[x]/(f)$是有$p^n$个元素的域，例如$\mathbb{F}_8 = \mathbb{F}_2[x]/(x^3 + x + 1)$（@ex:ffld-f8）和$\mathbb{F}_9 = \mathbb{F}_3[i]$（@ex:ffld-f9）。$\mathbb{F}_4$不是$\mathbb{Z}/4$（@pit:ffld-not-zmod）。
- 有$q$个元素的域中，每个元素都满足$a^q = a$，且$x^q - x = \prod_a (x - a)$（@prop:ffld-roots-xq）。对每个素数幂$q$，都存在有$q$个元素的域（@thm:ffld-existence），且任意两个这样的域都同构（@thm:ffld-uniqueness）。
- 群$\mathbb{F}_q^\times$是循环群，有$\varphi(q - 1)$个生成元，且$a$是生成元，当且仅当对每个整除$\ell \mid q - 1$的素数$a^{(q-1)/\ell} \neq 1$（@prop:ffld-generators）。指数$\operatorname{ind}_g(a)$是离散对数（@def:ffld-generator）。在$\mathbb{F}_{16} = \mathbb{F}_2[x]/(x^4 + x + 1)$中，$x$所在的类是生成元（@ex:ffld-f16）。
- $\mathbb{F}_{p^n}$的子域是形如$\{a : a^{p^m} = a\}$的域，共有$p^m$个元素，每个$m \mid n$对应一个（@thm:ffld-subfields）。这些子域构成的格就是$n$的因数格。
- 弗罗贝尼乌斯映射$\operatorname{Fr}(a) = a^p$是$\mathbb{F}_{p^n}$的自同构（@def:ffld-frobenius）。它生成$\operatorname{Aut}(\mathbb{F}_{p^n}/\mathbb{F}_p)$，该群是阶为$n$的循环群；而$\operatorname{Fr}^m$生成固定$\mathbb{F}_{p^m}$的自同构（@thm:ffld-galois-cyclic）。
- $a$在$\mathbb{F}_p$上的共轭是$a, a^p, a^{p^2}, \dots$，也就是它在$\operatorname{Fr}$作用下的轨道；它的最小多项式是轨道上各$x - b$的乘积（@prop:ffld-conjugates）。
- $x^{p^n} - x$是$\mathbb{F}_p$上所有首一不可约多项式的乘积，这些多项式的次数整除$n$（@thm:ffld-factor-xq）。所以$\sum_{d \mid n} dN_p(d) = p^n$，由莫比乌斯反演可得$N_2(10) = 99$和$N_3(5) = 48$。
- 拉宾判别法：次数为$n$的$f$不可约，当且仅当$f$整除$x^{p^n} - x$，且对每个整除$\ell \mid n$的素数有$\gcd(f, x^{p^{n/\ell}} - x) = 1$（@prop:ffld-rabin）。
- 线性反馈移位寄存器在$\mathbb{F}_2[x]/(f)$（@def:ffld-lfsr）中乘以$x$。它的周期是$x$的阶，当且仅当$f$不可约且$x$生成单位群（@prop:ffld-lfsr-period）时，周期为$2^n - 1$。长度为 4 的八种寄存器中，有两种达到周期 15（@ex:ffld-lfsr-four）。
- AES 在$\mathbb{F}_{256} = \mathbb{F}_2[x]/(x^8 + x^4 + x^3 + x + 1)$中计算，以字节为元素。乘法由移位和异或实现（@alg:ffld-arith），$\texttt{53}$的逆是$\texttt{CA}$。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbb{F}_q$ | 有$q$个元素的有限域，其中$q$为素数幂 | @sec:ffld-order |
| $\operatorname{ind}_g(a)$ | 单位元以原根为底的指数，即它的离散对数 | @sec:ffld-cyclic |
| $\operatorname{Fr}$ | 特征为$p$的环上的弗罗贝尼乌斯映射$a \mapsto a^p$ | @sec:ffld-frobenius |

---
title: 本章小结
---

- 二次域由它的判别式 $d$ 命名，判别式是基本判别式（@def:qfld-fundamental）。这样的数只能是若干素判别式的乘积，且这种表示唯一（@lem:qfld-prime-discriminants）。
- 字符$\chi_d$说明一个素数如何分裂：$1$表示分裂，$-1$表示不变，$0$表示分裂（@def:qfld-character）。它仅取决于模$\lvert d \rvert$的余数（@thm:qfld-character）。
- 恰好有五个虚二次域具有范数分裂性质，即判别式为$d = -3, -4, -7, -8, -11$的域（@thm:qfld-norm-euclidean）。判别式为$d = -19$的域只有主理想，却没有欧几里得函数。
- 具有定向基的理想上的范数是一个形式，狭义理想类对应于形式类（@thm:qfld-forms）。形式的值是其类中理想的范数（@lem:qfld-values）。
- 对于$d < 0$，每个类都恰有一个约化型，$h(d)$是这些约化型的个数（@thm:qfld-reduced）。类的乘积在系数中有一个公式（@prop:qfld-composition）。
- 对于$d > 0$，单位是$\pm\varepsilon^k$（@prop:qfld-units）。约化型分成若干循环，每个狭义类对应一个循环；沿一个循环走一圈，得到单位$\eta$（@thm:qfld-cycles）。若$\operatorname{N}(\varepsilon) = -1$成立，则$h^+(d) = h(d)$；否则为$h^+(d) = 2h(d)$（@prop:qfld-narrow）。
- 勒让德条件足以保证$ax^2 + by^2 + cz^2 = 0$有解（@thm:qfld-legendre）。
- 如果$t$个素数整除$d$，则有$2^{t-1}$个族和$2^{t-1}$个模糊类，主族是平方类构成的群（@thm:qfld-genus）。同余关系决定取素数值的型属于哪个族（@cor:qfld-genus-primes）。对于$x^2 + 5y^2$，这就已经足够（@cor:qfld-five）。
- 同一族中的型，对每个$N$都取相同的余数（@prop:qfld-same-residues）。因此，$x^2 + 14y^2$不能仅靠同余关系判定。
- 多项式$n^2 + n + q$在$0 \leq n \leq q - 2$处取素数值，当且仅当$h(1 - 4q) = 1$（@thm:qfld-rabinowitsch）。类数为$1$的虚二次域有九个（@thm:qfld-class-number-one，已陈述）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $q^*$ | 带符号$(-1)^{(q-1)/2}$的素数$q$ | @sec:qfld-character |
| $\chi_d$ | 判别式为$d$的二次域的特征 | @sec:qfld-character |
| $[a, b, c]$ | 形式 $ax^2 + bxy + cy^2$ | @sec:qfld-forms |
| $\operatorname{Cl}^+(K)$ | $K$的狭义类群 | @sec:qfld-forms |
| $[\mathfrak{a}]^+$ | 分式理想$\mathfrak{a}$的狭义理想类 | @sec:qfld-forms |
| $h(d)$ | 判别式为$d$的二次域的类数 | @sec:qfld-forms |
| $h^+(d)$ | 狭义类群的阶 | @sec:qfld-forms |
| $\varepsilon$ | 实二次域的基本单位 | @sec:qfld-real |
| $\eta$ | 范数为$1$且大于$1$的最小单位 | @sec:qfld-real |
| $\psi_i$ | 狭义类的亏格特征 | @sec:qfld-genus |

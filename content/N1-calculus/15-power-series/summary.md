---
title: 本章小结
---

- 幂级数$\sum c_n (x - a)^n$在半径$R$内部绝对收敛，在其外部发散（@def:radius-of-convergence，@prop:ps-radius）。每个端点都需要单独检验。
- 半径是 $R = 1/\limsup \sqrt[n]{|c_n|}$ (@thm:cauchy-hadamard)，当此极限存在时为 $R = \lim |c_n/c_{n+1}|$ (@prop:ps-ratio-radius)。
- 在每个闭区间$[a - r, a + r]$上，当$r < R$成立时，级数一致收敛，因此其和函数在收敛区间的开区间（@thm:ps-uniform）上连续。
- 幂级数可以在其收敛半径内逐项求导和积分，所得新级数具有相同的收敛半径（@thm:power-series-differentiable，@prop:ps-integrate）。和函数是光滑的，且$c_n = f^{(n)}(a)/n!$（@cor:ps-smooth），因此系数是唯一的。
- 光滑函数$f$在$a$处的泰勒级数是$\sum f^{(n)}(a)(x - a)^n/n!$（@def:taylor-series）。当导数至多按$M K^n$的速度增长时，它收敛到$f$（@thm:taylor-series-converges）。光滑函数不一定解析：$e^{-1/x^2}$在0处的泰勒级数为0（@ex:ps-flat）。
- 对于有理数$\alpha$和满足$|x| < 1$的情况，$(1 + x)^\alpha = \sum \binom{\alpha}{n} x^n$（@thm:binomial-series）。它计算平方根的收敛很快，例如$\sqrt 2 = \frac75 \sqrt{1 + 1/49}$。
- 如果$\sum c_n$收敛，那么当$x \to 1^-$时，$\sum c_n x^n \to \sum c_n$（@thm:abel）。所以$1 - \frac12 + \frac13 - \cdots = \ln 2$和$1 - \frac13 + \frac15 - \cdots = \frac{\pi}{4}$。反过来不成立。
- 马钦公式结合整数运算和已证明的误差界，用934项算出$\pi$的1000位数字（@alg:machin，@prop:ps-machin-correct）。
- 在较小半径内，两个幂级数的乘积是具有柯西乘积系数（@prop:ps-product）的幂级数，而$1/g$的系数由@eq:ps-reciprocal得出。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\binom{\alpha}{n}$ | 实数 $\alpha$ 与整数 $n \ge 0$ 的二项式系数 | @sec:ps-binomial |

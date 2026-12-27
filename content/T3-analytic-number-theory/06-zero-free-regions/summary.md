---
title: 本章小结
---

- 一个零 $\beta + i\gamma$ 会产生相对大小 $\frac{x^{\beta - 1}}{|\rho|}$ 的波。一个没有零点的区域 $\sigma \ge 1 - \frac{c}{\log|t|}$ 会导致形状 $e^{-\sqrt{c \log x}}$ 的误差。
- 圆上$\operatorname{Re} f$的上界能控制圆内的$f$和$f'$（@lem:anzr-borel-caratheodory）。所以$f$的界把$\frac{f'}{f}$表示成近零点上的和加一个小误差（@lem:anzr-local）。
- $\zeta(s)$在$\sigma \ge 1 - \frac{c}{\log(|t| + 2)}$内没有零点（@thm:anzr-zeta）。在这个区域的内部，当$|t| \ge 2$时，$\frac{\zeta'}{\zeta}$和$\frac1\zeta$都是$O(\log|t|)$（@prop:anzr-bounds）。
- 模$q$的所有L-函数合起来，至多有一个零点满足$\sigma \ge 1 - \frac{c}{\mathcal{L}}$。它是实的单零点，其对应的特征是实特征（@thm:anzr-characters）。它称为例外零点。
- 对于不同实的本原特征的两个实零点，至多有一个接近$1$（@thm:anzr-landau）。所以对于所有不超过$Q$的模，至多有一个坏的实本原特征（@thm:anzr-page）。
- 例外零点满足$\beta_1 \le 1 - \frac{c_1}{\sqrt q \log^3 q}$，其中的常数是有效的（@prop:anzr-effective）。
- 一个关于 $\sigma \ge 1 - \theta$ 的界 $|\zeta| \le e^\varphi$ 给出一个宽度为 $\frac{c \theta}{\varphi}$（@thm:anzr-general-region）的区域。
- 有了$\zeta'$的界，矩形（@alg:anzr-certificate）内的零点个数可以由$\zeta$的有限个值来计数。同样地，也可证明$L(\sigma, \chi_D) > 0$在$[\frac12, 1]$上成立（@alg:anzr-real-zeros）。

## 符号

| 符号 | 含义 | 章节 |
|---|---|---|
| $\rho = \beta + i\gamma$ | $\zeta(s)$或$L(s, \chi)$的零点 | 6.1 |
| $s_0$ | 局部公式中圆盘的中心 | 6.2 |
| $R$ | 这个圆盘的半径 | 6.2 |
| $M$ | 局部公式中$\log\lvert f(s)/f(s_0) \rvert$的界 | 6.2 |
| $\delta$ | $\sigma - 1$，点到直线 $\sigma = 1$ | 6.3 |
| $\mathcal{L}$ | $\log(q (\lvert t \rvert + 2))$ | 6.5 |
| $C_1$ | L-函数局部公式中的常数项 | 6.5 |
| $c$ | 零自由区域的常数 | 6.5 |
| $\beta_1$ | 特殊零点 | 6.5 |
| $\theta(t)$ | 具有$\zeta$界的一条带状区域的宽度 | 6.8 |
| $\varphi(t)$ | 这个上界 的对数 | 6.8 |
| $S(x)$ | $\chi(n)$在$n \le x$上的和 | 6.9 |

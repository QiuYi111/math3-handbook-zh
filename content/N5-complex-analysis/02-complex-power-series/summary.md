---
title: 本章小结
---

- 幂级数$\sum a_n (z - c)^n$在其收敛圆盘$|z - c| < R$上绝对收敛，且$1/R = \limsup |a_n|^{1/n}$（@thm:cps-cauchy-hadamard）。在圆周上情况可能各不相同（@ex:cps-boundary）。
- 幂级数的和在其圆盘内是全纯的，且$a_n = f^{(n)}(c)/n!$（@thm:cps-holomorphic，@prop:cps-coefficients）。
- 指数函数满足$e^{z + w} = e^z e^w$和$e^{x + iy} = e^x(\cos y + i \sin y)$。它的周期为$2\pi i \mathbb{Z}$（@thm:cps-exp-add，@prop:cps-euler-formula，@thm:cps-exp-periodic）。@alg:cps-exp用于计算较大的$|z|$。
- 复正弦和复余弦函数的零点都是实数（@prop:cps-trig-zeros）。
- 在区域上，对数的任意两个分支相差$2\pi i k$，且$L'(z) = 1/z$（@thm:cps-branches）。主对数存在于割平面上，而在$\mathbb{C} \setminus \{0\}$上不存在任何分支（@prop:cps-no-global-log）。
- 对分支$L$，幂定义为$z^a = e^{a L(z)}$；而当$|z| < 1$时，有$(1 + z)^a = \sum \binom{a}{n} z^n$（@def:cps-power，@prop:cps-binomial）。
- 幂级数在其圆盘内是解析的（@thm:cps-recentering），而解析函数是全纯的（@cor:cps-analytic-holomorphic）。

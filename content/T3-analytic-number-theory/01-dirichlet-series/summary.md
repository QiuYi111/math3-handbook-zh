---
title: 本章小结
---

- 部分求和将和 $\sum a_n f(n)$ 变为一个带有 $A(x) = \sum_{n \le x} a_n$（@thm:ands-partial-summation）的积分。
- 一个狄利克雷级数在一个半平面$\sigma > \sigma_c$内收敛，且在每个以收敛点为顶点的角域内一致收敛（@thm:ands-convergence）。它在$\sigma > \sigma_a$处绝对收敛，也在$\sigma_c \le \sigma_a \le \sigma_c + 1$处收敛（@prop:ands-abscissas）。
- 对于$\sigma > \max(0, \sigma_c)$函数是$s \int_1^\infty A(x) x^{-s-1}\, dx$（@prop:ands-integral-formula）。
- 一个函数至多有一个狄利克雷级数（@thm:ands-uniqueness）。函数的乘积属于卷积（@thm:ands-product），一个乘性函数具有欧拉乘积（@thm:ands-euler-product）。
- $\mu$的级数是$\frac{1}{\zeta(s)}$，$\Lambda$的级数是$-\frac{\zeta'(s)}{\zeta(s)}$（@prop:ands-first-series）。
- 在系数$\ge 0$的情况下，于实点$\sigma_c$（@thm:ands-landau）处存在奇点，对积分（@cor:ands-landau-integral）也是如此。
- 若$f = \mathbf{1} * g$和$\sum \frac{\lvert g(n) \rvert}{n}$收敛，则$f$的平均值为$\sum \frac{g(n)}{n}$（@thm:ands-mean-value）。
- 双曲线法（@lem:ands-hyperbola）得到 $D(x) = x \log x + (2\gamma - 1)x + O(\sqrt x)$（@thm:ands-divisor）。
- 由梅滕斯定理$\sum_{p \le x} \frac1p = \log \log x + B + O(\frac{1}{\log x})$，且$\prod_{p \le x} (1 - \frac1p) \sim \frac{e^{-\gamma}}{\log x}$（@thm:ands-mertens）。
- $\frac{\varphi(n) \log \log n}{n}$的下限是$e^{-\gamma}$（@prop:ands-phi-minimal）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $f \sim g$ | $f$渐近于$g$，商$f(x)/g(x)$当$x$趋于无穷时趋近于1 | @sec:ands-partial-summation |
| $\sigma_c$ | 狄利克雷级数的收敛横坐标 | @sec:ands-convergence |
| $\sigma_a$ | Dirichlet级数的绝对收敛横坐标 | @sec:ands-convergence |
| $B$ | 梅滕斯常数，是$1/p$对不超过$x$的$p$求和后减去$\log \log x$的极限 | @sec:ands-mertens |
| $M(x)$ | 莫比乌斯函数$\mu(n)$对不超过$x$的$n$求和 | @sec:ands-computing |

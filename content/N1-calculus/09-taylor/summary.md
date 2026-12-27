---
title: 本章小结
---

- 泰勒多项式$T_n(x) = \sum_{k \le n} f^{(k)}(a)(x - a)^k/k!$是次数不超过$n$、且在$a$处与$f$前$n$阶导数相同的唯一多项式（@def:taylor-polynomial）。余项为$R_n = f - T_n$（@def:taylor-remainder）。
- 若函数$f$在$n + 1$阶可导，则存在$\xi$介于$a$与$x$之间，使得$R_n(x) = f^{(n+1)}(\xi)(x - a)^{n+1}/(n+1)!$成立（@thm:taylor-lagrange）。柯西形式为$R_n(x) = f^{(n+1)}(\xi)(x - \xi)^n (x - a)/n!$（@thm:taylor-cauchy）。
- 若在$a$与$x$之间$|f^{(n+1)}| \le M$，则$|R_n(x)| \le M |x - a|^{n+1}/(n+1)!$（@cor:tay-bound）。由此可得$e$，以及带有已证明误差的平方根和$\sin$的值。
- 若$f'(c) = 0$和$f''(c) > 0$，则$c$是严格局部极小值；若$f''(c) < 0$，则是严格局部极大值（@thm:second-derivative-test）。若$f''(c) = 0$，该检验无结论。
- $f(x) = o(g(x))$表示$x \to a$意味着$f$在$a$（@def:little-o-at-point）附近相对于$g$非常小。如果$f^{(n)}(a)$存在，则$f(x) = T_n(x) + o\big((x - a)^n\big)$（@thm:taylor-peano），且$T_n$是次数不超过$n$的唯一多项式，具有这一性质（@prop:taylor-uniqueness）。
- 函数$\exp(-1/x^2)$是光滑的，且它在0处的所有导数均为0（@ex:tay-flat）。它在0处的泰勒级数收敛，但不收敛于该函数。

## 记号

| 记号 | 含义 | 章节 |
| --- | --- | --- |
| $T_{n}$ | $f$在$a$处的$n$次泰勒多项式 | @sec:tay-polynomial |
| $R_{n}$ | 余项$f - T_n$ | @sec:tay-polynomial |
| $o(g)$ | 一个在某点附近与$g$相比非常小的函数 | @sec:tay-little-o |
| $O(g)$ | 一个在某点附近最多是常数倍于$g$的函数 | @sec:tay-little-o |

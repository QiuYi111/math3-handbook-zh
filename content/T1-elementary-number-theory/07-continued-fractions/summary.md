---
title: 本章小结
---

- 对$a$和$b$用欧几里得算法，得到展开式$a/b = [a_0; a_1, \dots, a_n]$（@alg:cfr-expand）。有理数恰好是有有限展开式的数，并且每个有理数恰好有两种展开（@prop:cfr-rational-finite）。
- 渐近分数$p_n/q_n$满足递推式$p_n = a_n p_{n-1} + p_{n-2}$、$q_n = a_n q_{n-1} + q_{n-2}$（@thm:cfr-recurrence）。恒等式$p_n q_{n-1} - p_{n-1} q_n = (-1)^{n-1}$（@prop:cfr-determinant）给出贝祖等式以及$ax - by = c$的解。
- 对无理数$x$，展开是无限连分数，渐近分数在$x$的两侧交替（@prop:cfr-alternating），并且$1/(q_n(q_n + q_{n+1})) < |x - p_n/q_n| < 1/(q_n q_{n+1})$（@thm:cfr-error）。
- 渐近分数是$x$的最佳逼近（@thm:cfr-best-approximation）。每个满足$|x - p/q| < 1/(2q^2)$的分数都是渐近分数（@thm:cfr-legendre-criterion），而$\sqrt 5$是$|x - p/q| < 1/(c q^2)$中的最佳常数（@prop:cfr-hurwitz）。分母有界的最近分数是渐近分数或中间分数（@alg:cfr-best）。
- 展开是周期性的，当且仅当$x$是二次无理数（@prop:cfr-euler-periodic，@thm:cfr-lagrange-periodic）；是纯周期性的，当且仅当$x$是约化的（@prop:cfr-galois）。因此，$\sqrt d = [a_0; \overline{a_1, \dots, a_{k-1}, 2a_0}]$，其中$2a_0$前是回文，可由@prop:cfr-sqrt-algorithm用整数计算得到。
- $e$的展开有$1, 2k, 1$的模式，$\pi$的展开没有已知的模式，而几乎所有数的部分商都遵循高斯-库兹明定律（@prop:cfr-gauss-kuzmin）。

## 符号

| 符号 | 含义 | 小节 |
| --- | --- | --- |
| $[a_0; a_1, \dots, a_n]$ | 连分数$a_0 + 1/(a_1 + 1/(\dots + 1/a_n))$ | @sec:cfr-finite |
| $x_k$ | $x$的第$k$个完全商，其中$x = [a_0; a_1, \dots, a_{k-1}, x_k]$ | @sec:cfr-finite |
| $p_n/q_n$ | 连分数的第$n$个渐近分数，已化为最简 | @sec:cfr-convergents |
| $x'$ | 二次无理数$x = (P + \sqrt d)/Q$的共轭$(P - \sqrt d)/Q$ | @sec:cfr-periodic |
| $\overline{a_m, \dots, a_{m+k-1}}$ | 周期连分数的周期 | @sec:cfr-periodic |

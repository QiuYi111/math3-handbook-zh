---
title: 本章小结
---

- 当对每个$x \in D$都有$f_n(x) \to f(x)$时，称$f_n \to f$在$D$上逐点收敛（@def:pointwise-convergence）。逐点极限保持和、积与不等式（@prop:fs-pointwise-keeps），但不保持连续性（$x^n$）、积分（帐篷函数$g_n$）或导数（$x^n/n$）。
- 若一个$N$对所有$x \in D$都适用，则称$f_n \to f$在$D$上一致收敛（@def:uniform-convergence）。也就是说，在一致范数$\lVert g \rVert_D = \sup_D |g|$下$\lVert f_n - f \rVert_D \to 0$（@def:uniform-norm、@prop:fs-uniform-norm）。要否定它，找出$x_n$，使$|f_n(x_n) - f(x_n)| \ge \varepsilon$成立。
- 柯西准则：$(f_n)$一致收敛，当且仅当对一切$m, n \ge N$和一切$x$都有$|f_n(x) - f_m(x)| < \varepsilon$（@prop:uniform-cauchy）。
- 连续函数的一致极限是连续的（@thm:uniform-limit-continuous）。迪尼定理：若连续函数列在$[a, b]$上单调，且其逐点极限连续，则它一致收敛（@prop:fs-dini）。
- 积分：$\big|\int_a^b f_n - \int_a^b f\big| \le (b - a)\lVert f_n - f \rVert$对连续的$f_n$成立（@thm:uniform-limit-integral）。导数：若$f_n' \to g$一致，且$(f_n(c))$收敛，则$f_n \to f$一致，并有$f' = g$（@thm:uniform-limit-derivative）。仅凭$f_n$一致收敛，并不能说明$f_n'$。
- M 判别法：若在$D$上有$|u_k| \le M_k$，且$\sum M_k$收敛，则$\sum u_k$一致收敛，且$s_n$的误差不超过$\sum_{k > n} M_k$（@thm:weierstrass-m-test）。于是可以逐项积分；若$u_k'$有界，也可以逐项求导（@cor:fs-termwise）。
- 高木函数$T(x) = \sum s(2^k x)/2^k$连续，且在每一点都没有导数（@thm:fs-takagi-nowhere）：每一步在二进区间上的斜率，都会改变一个奇数。
- 伯恩斯坦多项式$B_n f$（@def:bernstein-polynomial）在$[0, 1]$上一致收敛到每个连续的$f$，依据@lem:fs-bernstein-moments中的三个和式。因此，$[a, b]$上的每个连续函数都是一列多项式的极限，且该极限一致（@thm:weierstrass-approximation）。德卡斯特里奥算法通过反复取加权平均来算出$B_n f(x)$（@alg:bernstein）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\lVert g \rVert_D$ | 有界$g$的一致范数$\sup_{x \in D} \lvert g(x) \rvert$ | @sec:fs-uniform |
| $B_n f$ | $f$的$n$次伯恩斯坦多项式 | @sec:fs-approximation |
| $b_{n,k}$ | 伯恩斯坦基多项式$\binom nk x^k (1 - x)^{n-k}$ | @sec:fs-approximation |

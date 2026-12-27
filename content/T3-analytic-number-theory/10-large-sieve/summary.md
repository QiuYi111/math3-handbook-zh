---
title: 本章小结
---

- 大筛不等式用$(N + \frac1\delta) \sum |a_n|^2$来界定$\sum_r |S(\alpha_r)|^2$，适用于两两距离至少为$\delta$的点（@thm:anls-additive）。对于分母不超过$Q$的所有分数，常数为$N + Q^2$（@cor:anls-farey）。
- 矩阵的界也是其转置的界（@lem:anls-duality）。证明用到这一点和广义希尔伯特不等式（@thm:anls-hilbert）。
- 一个在模$p$下漏掉$\nu(p)$个剩余类的集合，在分数处有很大的和。这给出筛法（@thm:anls-sieve）、区间或剩余类中素数的因子 2（@thm:anls-brun-titchmarsh），以及孪生素数的布伦数量级（@cor:anls-twin）。
- 高斯和把不等式移到本原特征上（@thm:anls-multiplicative）。对$mn \le u$取最大值要付出一个对数的代价（@thm:anls-bilinear）。
- $\big|\sum a_n n^{-it}\big|^2$在长度为$T$的区间上的积分是$\sum |a_n|^2 (T + O(n))$（@thm:anls-mean-value）。所以$\int_0^T |\zeta(\frac12 + it)|^2 \, dt = T \log T + O(T)$（@thm:anls-zeta-mean-square）。
- 在不超过$N$的素数中，只有有限个在不超过$N^\varepsilon$的范围内没有二次非剩余（@thm:anls-linnik）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $S(\alpha)$ | $\sum a_n e(n\alpha)$在$M < n \le M + N$上的和 | @sec:anls-opening |
| $\Delta$ | 大筛法不等式中的一个常数 | @sec:anls-opening |
| $\delta$ | 圆上各点的最短距离 | @sec:anls-points |
| $\nu(p)$ | 一个集合遗漏模 $p$ 的类的数量 | @sec:anls-sieve |
| $h(q)$、$L$ | $\frac{\nu(p)}{p - \nu(p)}$对$p \mid q$的乘积，以及在无平方因子的$q \le Q$上的和 | @sec:anls-sieve |
| $\pi(x; q, a)$ | 满足$p \equiv a \pmod q$的素数$p \le x$的个数 | @sec:anls-sieve |
| $n_p$ | 模 $p$ 的最小二次非剩余 | @sec:anls-nonresidues |

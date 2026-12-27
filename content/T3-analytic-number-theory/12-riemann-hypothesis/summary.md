---
title: 本章小结
---

- 黎曼猜想尚未解决。它等价于$M(x) = O_\varepsilon(x^{1/2 + \varepsilon})$（@thm:anrh-mobius），以及$\psi(x)$、$\pi(x)$和$\log \operatorname{lcm}(1, \dots, n)$（@cor:anrh-equivalents）的强误差项。
- 临界线上有无穷多个零点（@thm:anrh-hardy）。对于大的$T$，在$T$以内的零点中超过$\frac{5}{12}$个。
- 利特尔伍德的引理按零点到一条直线的距离计数（@lem:anrh-littlewood）。它给出$N(\sigma, T) = O(T^{4\sigma(1 - \sigma)} \log^6 T)$（@thm:anrh-density）。
- 密度估计与零点自由区域可给出$(x, x + x^\theta]$中具有$\theta < 1$（@thm:anrh-hoheisel）的素数。渐近公式中的最佳指数为$\theta > \frac{17}{30}$，而该假设则给出$\theta > \frac12$。
- 黎曼猜想蕴含林德洛夫猜想（@thm:anrh-lindelof）。
- $S(t)$的积分增长至多像$\log T$那样（@thm:anrh-turing）。所以，由$Z(t)$的符号可以断定零点列表是完整的（@alg:anrh-turing）。所有高度不超过$3 \cdot 10^{12}$的零点都在这条直线上。
- 在广义假设下，模 $p$ 的最小二次非剩余是 $O(\log^2 p)$（@cor:anrh-nonresidue）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $Z(t)$ | 实函数 $e^{i\vartheta(t)} \zeta(\frac12 + it)$ | @sec:anrh-hardy |
| $N(\sigma, T)$ | 满足$\beta_\rho \ge \sigma$且$0 < \gamma_\rho \le T$的零点个数 | @sec:anrh-density |
| $\mu_\zeta(\sigma)$ | $\zeta(\sigma + it)$的增长指数 | @sec:anrh-lindelof |
| $g_n$ | 与 $\vartheta(g_n) = \pi n$ 对应的格拉姆点 | @sec:anrh-turing |
| $F(\alpha, T)$ | 蒙哥马利关于$T$以内零点的对关联函数 | @sec:anrh-consequences |
| $\delta_n$ | 两个零点的归一化间距 | @sec:anrh-computing |

---
title: 本章小结
---

- 有限维分布无法决定路径是否连续。一个修改在每个固定时间与过程一致，而不可区分的过程在整个路径上一致。对于几乎必然右连续路径的情况，这两种概念是相同的（@prop:bmc-indistinguishable）。
- 若$\mathbb{E} \lvert X_t - X_s \rvert^\alpha \le C_T \lvert t - s \rvert^{1 + \beta}$在每个$[0, T]$上关于$\beta > 0$成立，则$X$在$[0, T]$上具有连续修正，且在每阶低于$\beta/\alpha$（@thm:bmc-kolmogorov-chentsov）处为霍尔德连续。证明通过二进制网格进行。
- 布朗运动由扩展定理和四阶矩$3 \lvert t - s \rvert^2$（@thm:bmc-existence）存在。其路径在$[0, T]$上每条路径的霍尔德阶数均低于$\frac12$（@cor:bmc-holder），但在任何区间上都不具有$\frac12$阶或更高的霍尔德阶数（@prop:bmc-not-holder，@prop:bmc-half）。
- Weiner 级数具有相互独立的正态系数，几乎必然地在 $[0, 1]$ 上一致收敛，其和为布朗运动（@thm:bmc-wiener-series）。
- 一个正交矩阵将$d$维布朗运动映射为具有相同分布的布朗运动（@prop:bmc-rotation）。
- $C[0, \infty)$是一个波兰空间，其坐标生成其博雷尔集（@prop:bmc-borel-cylinder）。
- 在$[0, 1]^d$中，指数$d + \beta$取代了$1 + \beta$（@thm:bmc-chentsov-fields）。对于中心高斯场，增量方差至多为$c \lvert t - s \rvert^{2H}$时，每一阶低于$H$（@cor:bmc-continuous-examples）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $B$ | 一个布朗运动 | @sec:bmc-opening |
| $\tilde{X}$ | $X$过程的修改 | @sec:bmc-chentsov |
| $\alpha, \beta$ | 动量条件中的指数项 | @sec:bmc-chentsov |
| $\gamma$ | a 霍尔德阶 | @sec:bmc-chentsov |
| $D_n$ | 网格的二进制划分 $2^{-n}$ | @sec:bmc-chentsov |
| $M_n$ | 路径在$D_n$上的最大步长 | @sec:bmc-chentsov |
| $\xi_k$ | 温纳级数的正常系数 | @sec:bmc-wiener-series |
| $\rho$ | $C[0, \infty)$的度量 | @sec:bmc-dimensions |
| $\mathcal{C}$ | 兰兰在$C[0, \infty)$上的坐标σ代数 | @sec:bmc-dimensions |
| $H$ | 增量的有界性的指数 | @sec:bmc-fields |

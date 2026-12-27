---
title: 本章小结
---

- 对于一个次数为$n$的代数数$\alpha$，利奥乌维、图厄、西格尔、迪森和罗特的指数分别为$n$、$\frac n2 + 1$、$\min_s(\frac n{s+1} + s)$、$\sqrt{2n}$和$2$（@prop:dsie-liouville、@thm:dsie-thue、@thm:dsie-dyson）。
- $Ax = 0$的整数解构成一个余容积为$\sqrt{\det(AA^{\mathsf T})}/D$（@prop:dsie-kernel-lattice）的格点。存在$N - M$个线性无关的解，其长度乘积不超过$c(N)$倍于此余容积（@thm:dsie-siegel）。Bombieri和Vaaler将$c(N)$替换为$1$（@thm:dsie-bombieri-vaaler）。
- 索引对$x$和$y$中的各项赋予不同的权重。它对产品是可加的（@prop:dsie-index-rules）。
- 兰兰的多项式$P_0(x) - yP_1(x)$次数约为$\frac n2m$，系数最多为$c^m$，在$P(x, \alpha)$处有阶数为$m$的零点$\alpha$（@prop:dsie-thue-polynomial）。
- 行列式$P_0P_1' - P_0'P_1$不为零，因此根据高斯引理，$P$的低阶导数在两个分数（@lem:dsie-nonvanishing）处不为零。
- 一个大解排除了更庞大的解（@prop:dsie-two-solutions）。因此解的个数有有效界，但证明并未给出它们大小的界限（@cor:dsie-count，@lem:dsie-gap）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $H(P)$ | 一个具有整数系数的多项式中系数的绝对值的最大值 $P$ | @sec:dsie-opening |
| $c(\alpha)$ | 李ouville不等式中代数数的常数 $\alpha$ | @sec:dsie-opening |
| $\lvert x\rvert_2$ | 向量的欧几里得长度 $x$ | @sec:dsie-siegel |
| $c(N)$ | 西格尔引理中用连续极小值表示的常数 | @sec:dsie-siegel |
| $V_r$ | 单位球在$\mathbb{R}^r$中的体积 | @sec:dsie-siegel |
| $d_K$ | 数域 $K$ 的判别式 | @sec:dsie-siegel |
| $\partial_{ij}P$ | 多项式 $P$ 的阶数为 $(i, j)$ 的差分导数 | @sec:dsie-index |
| $i_{(d;\beta)}(P)$ | 多项式$P$在点$\beta$处的指数，权重为$1/d_1$和$1/d_2$ | @sec:dsie-index |
| $\operatorname{ind}P$ | 在给定变量权重下，多项式$P$在某点处的指数 | @sec:dsie-index |
| $W$ | 行列式 $P_0P_1' - P_0'P_1$ | @sec:dsie-wronskian |
| $V_m(t)$ | $[0, 1]^m$中坐标之和至多为$t$的部分的体积 | @sec:dsie-more |

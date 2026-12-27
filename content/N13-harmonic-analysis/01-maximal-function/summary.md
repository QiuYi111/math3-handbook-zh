---
title: 本章小结
---

- 均值大于$\alpha$的最大二进制立方体互不相交。这对每个拉东测度（@thm:hmx-dyadic）给出了常数为$1$的弱估计，以及常数为$p'$的$L^p$估计。
- 分布函数给出$|f|$的每个幂次的积分（@eq:hmx-power）。弱$L^p$由$d_f(\alpha) \le C \alpha^{-p}$（@def:hmx-weak-lp）定义，并且在有限测度集上属于$L^q$，对$q < p$成立（@prop:hmx-kolmogorov）。
- 中心立方体的均值大于$4^n \alpha$的集合包含在停止立方体的二倍中（@prop:hmx-compare）。使用$2^n$个移位网格时，每个点都有一个界（@lem:hmx-shifted-grids）。
- 在直线上，一侧平均值的弱界是一个等式（@lem:hmx-rising-sun）。因此，常数$2$足以适用于所有区间。
- 由贝西科维奇定理（@thm:hmx-besicovitch），每个拉东测度的中心极大函数具有通常的界（@thm:hmx-radon），并且我们可以用另一个拉东测度对一个拉东测度求导（@cor:hmx-differentiation）。
- 对于球$B$外的$f = 0$，$Mf$在$B$上可积当且仅当$|f| \log^+ |f|$可积（@thm:hmx-llogl）。
- 当左边是$w$、右边是$Mw$时，$M$对每个权重$w$有界（@thm:hmx-weighted）。
- 沿坐标轴方向的长方形上的均值在$L^p$上有界，对$p > 1$成立（@thm:hmx-strong），但在$p = 1$处没有弱界。对于平面内所有方向的长方形，对$p \le 2$没有界（@prop:hmx-all-directions）。
- 与$k_t$的卷积至多为$\lVert \psi \rVert_1 Mf$，其中$\psi$是$k$的径向控制函数（@thm:hmx-majorant）。$f \in L^p$的泊松延拓在每个勒贝格点处有非切向极限$f(x)$（@thm:hmx-fatou）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $Mf$ | $f$的哈代-利特伍德极大函数 | @sec:hmx-opening |
| $\widetilde{M}f$ | $f$的无中心最大函数 | @sec:hmx-opening |
| $\mathcal{D}$ | 所有二进制立方体的集合 | @sec:hmx-dyadic |
| $M_d f$, $M_d^\mu f$ | 二进制最大函数，对于勒贝格测度以及对于一个测度 $\mu$ | @sec:hmx-dyadic |
| $d_f$ | $f$的分布函数 | @sec:hmx-weak-spaces |
| $L^{p,\infty}$ | 弱 $L^p$空间 | @sec:hmx-weak-spaces |
| $M_c f$ | 中心立方体上的最大函数 | @sec:hmx-comparison |
| $M_+ f$, $M_- f$ | 直线上的一侧最大函数 | @sec:hmx-comparison |
| $M_\mu f$ | 兰兰对一个测度的中心最大函数 $\mu$ | @sec:hmx-besicovitch |
| $M_s f$ | 强最大函数 | @sec:hmx-strong |
| $P_t$ | 半空间的泊松核 | @sec:hmx-kernels |

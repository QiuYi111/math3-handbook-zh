---
title: 本章小结
---

- 若$p_1 < 1$，一条线要么消失，要么趋于无穷。它必然消失，当且仅当$m \le 1$（@thm:brp-criticality）。
- 从$0$出发迭代$s \mapsto f(s)$，可求出灭绝概率$q$。步长小并不意味着误差小，但$f$在$q$处的斜率给出了一个界（@alg:brp-extinction,@eq:brp-stop）。
- 一条关键线若满足$0 < \sigma^2 < \infty$，则在时刻$n$存活的概率约为$\frac{2}{\sigma^2 n}$。此时其规模约为$n$倍的均值$\frac{\sigma^2}{2}$的指数变量（@thm:brp-kolmogorov-critical，@prop:brp-yaglom）。
- 对于$1 < m < \infty$，比值$Z_n/m^n$收敛于一个极限$W$。若$\mathbb{E}[\xi \log^+ \xi] < \infty$，则在存活情况下有$W > 0$，否则为$W = 0$（@thm:brp-kesten-stigum）。证明使用一棵具有主干的树，其成员依照大小偏倚法则产生后代（@lem:brp-spine）。
- 总后代数$N$是指随机游走$S_j - j$首次到达$-1$的时间，且$\mathbb{P}(N = n) = \frac1n \mathbb{P}(S_n = n - 1)$（@prop:brp-dwass）。对于泊松子代分布，这就是博雷尔律（@cor:brp-borel）。
- 有多种类型时，设均值矩阵是原始的，且过程非奇异。则最大特征值$\rho$取代$m$（@prop:brp-multitype）。
- 传染病暴发初期接近一个均值为$R_0$的分支过程，前$k$例病例的误差至多为$(R_0 + R_0^2) k^2/n$（@thm:brp-epidemic）。因此，引发大规模暴发需要$R_0 > 1$，即便如此，仍以约$q$的概率失败。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\xi$, $p_k$ | 一个个体的子代数及其分布 | @sec:brp-criticality |
| $Z_n$ | 世代的规模 $n$ | @sec:brp-opening |
| $f$, $f_n$ | $\xi$的生成函数及其第$n$次迭代 | @sec:brp-criticality |
| $m$ | 子代的平均数目 | @sec:brp-criticality |
| $q$ | 灭绝概率 | @sec:brp-criticality |
| $W_n$, $W$ | 比值$Z_n/m^n$及其极限 | @sec:brp-martingale |
| $\hat p_k$ | 大小偏差定律 | @sec:brp-martingale |
| $\mathbb{Q}$ | 带脊树的分布 | @sec:brp-martingale |
| $S_j$ | 前$j$个个体各自的子代数 | @sec:brp-progeny |
| $L_j$ | 列表在$j$步之后的长度 | @sec:brp-progeny |
| $N$ | 总后代数 | @sec:brp-progeny |
| $M$, $\rho$, $u$ | 均值矩阵、其最大特征值及一个特征向量 | @sec:brp-multitype |
| $T$ | 传染病的最终规模 | @sec:brp-epidemics |
| $R_0$ | 基本再生数 | @sec:brp-epidemics |

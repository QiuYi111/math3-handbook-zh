---
title: 本章小结
---

- 傅里叶级数的部分和为 $S_N f = D_N * f$，狄利克雷核为 $D_N(t) = \frac{\sin ((N + \frac12) t)}{\sin (t/2)}$（@def:fejr-dirichlet-kernel，@prop:fejr-dirichlet-formula）。其勒贝格常数 $L_N$，即 $|D_N|$的平均值，增长趋势为 $\frac{4}{\pi^2} \log N$，且 $L_{10} = 2.2234$（@eq:fejr-lebesgue-bounds）。
- 在一点处的收敛性仅取决于该点附近$f$（@prop:fejr-localization）。迪尼判别法（@thm:fejr-dini）以及狄利克雷与约尔丹关于有界变差的判别法（@thm:fejr-jordan）可保证在跳跃间断点处收敛到左右极限的平均值。
- 好核的平均值为$1$，$|K_n|$的平均值有界，并且其质量会远离$0$的每个邻域（@def:fejr-good-kernel）。与好核作卷积后，对连续的$f$一致收敛，对$f \in L^p$在$L^p$中收敛，并在这个有界$f$的每个连续点处收敛到该点（@thm:fejr-good-kernel）。
- 费耶尔平均值$\sigma_N f$，即部分和的柯西平均值，为$F_N * f$，其正的费耶尔核为$F_N(t) = \frac{1}{N + 1} \frac{\sin^2 ((N + 1) t/2)}{\sin^2 (t/2)}$（@def:fejr-fejer-kernel，@prop:fejr-fejer-formula）。
- Fejér定理：连续函数的Fejér平均在一致意义下收敛于该函数（@thm:fejr-fejer）。因此，三角多项式是稠密的，连续函数由其系数唯一确定。这些平均在每个勒贝格点处收敛，因此几乎处处收敛（@cor:fejr-lebesgue-points）。
- 傅里叶级数的阿贝尔平均是其泊松积分，$P_r$是一个良好的核，因此泊松积分解决了圆盘上的狄利克雷问题（@prop:fejr-poisson-good，@cor:fejr-dirichlet-problem）。若一个级数是柯西可和的，则它也是阿贝尔可和的，且和相同（@prop:fejr-cesaro-abel）。
- 平方波的部分和会超过跃变处：它们的最大值趋近于$\frac{2}{\pi} \operatorname{Si}(\pi) = 1.17898$，位于点$\frac{\pi}{N + 1}$（@thm:fejr-gibbs）。在分段光滑函数的每个跃变处，超调约为跃变幅度的$9$百分比，而费耶尔平均不会超过。
- 带状互不相交的块$2 \sin (m\theta) \sum_{k \le n} \frac{\sin k\theta}{k}$给出一个在$0$（@thm:fejr-divergent）处傅里叶级数发散的连续函数。柯尔莫哥洛夫的可积函数，其级数几乎处处发散；而卡莱松证明了$L^2$（@rem:fejr-kolmogorov，@rem:fejr-carleson）几乎处处收敛。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $D_n$ | $n$ 阶的狄利克雷核，是 $e^{ikt}$ 在 $\lvert k \rvert \le n$ 上的和 | @sec:fejr-dirichlet |
| $L_n$ | 订单为 $n$ 的勒贝格常数 $L_n$，指圆周上 $\lvert D_n \rvert$ 的平均值 | @sec:fejr-dirichlet |
| $F_n$ | 订单为$n$的费耶核，是$D_0, \dots, D_n$的平均值 | @sec:fejr-fejer |
| $\sigma_N f$ | 第$N$个费耶尔平均值为$f$，即部分和$S_0 f, \dots, S_N f$的平均值 | @sec:fejr-fejer |
| $\operatorname{Si}$ | 正弦积分，$\operatorname{Si}(x)$ $\sin(t)/t$ 的积分从 0 到 $x$ | @sec:fejr-gibbs |

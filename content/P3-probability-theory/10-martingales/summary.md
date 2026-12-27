---
title: 本章小结
---

- 对赌注或停止时间没有任何规则能让公平游戏变得有利，除非出现无界的情形。加倍策略几乎必然赢$1$，但只有在赌注无界时才成立。
- 鞅是满足$\mathbb{E}[X_{n+1} \mid \mathcal{F}_n] = X_n$的适应可积过程（@def:mart-martingale）。部分和、减去方差后的平方、均值为$1$的因子之积，以及一个变量的条件期望，都给出鞅（@prop:mart-examples）。凸函数给出下鞅（@prop:mart-convex）。
- 经可预测过程变换得到的是鞅（@thm:mart-transform），停时后的鞅也是鞅（@prop:mart-stopped）。
- 可选停止定理保证期望在有界停时不变。对于无界停时，以下情形也成立：当$\mathbb{E}[\tau] < \infty$且增量有界时；或者当$\tau < \infty$几乎必然成立且停止过程有界时（@thm:mart-optional-stopping）。它给出破产概率和平均持续时间（@prop:mart-gambler-ruin），以及单词的等待时间$\sum_j m^j$（@prop:mart-abracadabra）。
- Wald的恒等式给出$\mathbb{E}[S_\tau] = \mathbb{E}[\xi_1] \mathbb{E}[\tau]$和$\mathbb{E}[S_\tau^2] = \sigma^2 \mathbb{E}[\tau]$（@thm:mart-wald），以及平均退出时间的界（@prop:mart-exit-time）。
- 每个适应可积过程都等于$X_0$加上一个鞅再加上一个可预测过程（@thm:mart-doob-decomposition）。杜布的极大不等式（@thm:mart-doob-maximal）和$L^p$不等式（@thm:mart-doob-lp）用终点来估计最大值。
- 增量被$c_k$所界的鞅具有高斯尾部$e^{-s^2/(2 \sum c_k^2)}$；每个有界差分的独立变量函数也具有高斯尾部（@prop:mart-azuma）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $(\mathcal{F}_n)$ | 一族滤子 | @sec:mart-martingales |
| $\mathcal{F}_\tau$ | 停止时间$\tau$处的过去σ-代数 | @sec:mart-stopping |
| $(H \cdot X)_n$ | $X$被$H$做鞅变换 | @sec:mart-transforms |
| $\tau \wedge n$, $\tau \vee \sigma$ | 最小值和最大值 | @sec:mart-stopping |
| $X_\tau$ | 在停时$\tau$处$X$的取值 | @sec:mart-stopping |
| $X^\tau$ | 过程$X$在$\tau$处停止，其中$X^\tau_n = X_{\tau \wedge n}$ | @sec:mart-stopping |
| $\rho$ | 赌徒破产问题中的比率$q/p$ | @sec:mart-optional-stopping |
| $r_i$, $k_i$ | 破产概率及从 $i$ 出发的平均持续时间 | @sec:mart-optional-stopping |
| $A_n$ | 杜布分解中的补偿项 | @sec:mart-doob |
| $\langle M \rangle_n$ | 可预测的二次变差 | @sec:mart-doob |
| $\bar X_n$ | 运行最大值$\max_{k \le n} X_k$ | @sec:mart-doob |

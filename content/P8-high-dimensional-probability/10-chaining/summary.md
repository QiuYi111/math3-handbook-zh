---
title: 本章小结
---

- 一个过程若满足$\lVert X_s - X_t \rVert_{\psi_2} \le K d(s, t)$（@def:chn-process），则称为具有子高斯增量。若$T$具有可数稠密子集，则该过程存在一个可分版本，其上确界是一个随机变量（@prop:chn-separable）。
- $\mathbb{E} \sup_t X_t \le 8K \int_0^\infty \sqrt{\log N(T, d, \varepsilon)} \, d\varepsilon$ 用于中心化过程，且在 @eq:chn-exponential（@thm:chn-dudley）中用 $4 \sqrt2$ 替代 $8K$。
- 最大的增量至多为$19 K (I + u \Delta(T))$，以概率$2 e^{-u^2}$（@thm:chn-tails）成立。
- 有限积分$I$给出连续版本，从$\delta$到的积分限制了其模连续性的均值（@thm:chn-continuity）。对布朗运动而言，其阶为$\sqrt{\delta \log(e/\delta)}$（@cor:chn-brownian）。
- 一个包含$N$个点的样本，对定义在$[0, 1]$上的所有$L$-Lipschitz函数，其均值的误差最多为$20 L/\sqrt N$。（@thm:chn-lipschitz-law）在$[0, 1]^n$上，当满足$n \ge 3$时，误差最多为阶数$N^{-1/n}$，且对于均匀分布律，误差也具有这一阶数（@prop:chn-higher-dimension）。
- 对于一个维数为$d$的VC类，其平均误差最多为$48 \sqrt{d/N}$（@thm:chn-vc）。
- 高斯过程的熵积分可能对有界过程为无穷大（@prop:chn-gap）。在$\mathbb{R}^n$中，其值至多大到一个数量级为$\log n$的因子（@prop:chn-two-sided）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\Delta(T)$ | $T$的直径对应距离$d$ | @sec:chn-dudley |
| $\pi_k(s)$ | 网格$s$中点$k$在网格$k - 1$中的父点 | @sec:chn-dudley |
| $I$ | 熵积分 | @sec:chn-tails |
| $\omega(\delta)$ | 可数稠密集上的连续模 | @sec:chn-continuity |
| $S$ | $\varepsilon \sqrt{\log N(T, \varepsilon)}$的最大值 | @sec:chn-gap |

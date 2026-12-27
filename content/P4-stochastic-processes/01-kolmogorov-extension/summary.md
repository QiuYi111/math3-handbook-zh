---
title: 本章小结
---

- 随机过程是以集合$T$为指标的一族随机元，因此是乘积σ-代数（@def:kext-process）下$E^T$中的一个随机元。可测柱集构成一个代数，它生成这个σ-代数（@def:kext-cylinder-sigma，@prop:kext-cylinder-product）。
- 有限维分布决定过程的分布（@def:kext-fdd，@prop:kext-fdd-determine）。它们构成投射族（@def:kext-projective-family）。协方差半正定的高斯分布和马尔可夫链的分布都是例子（@prop:kext-gaussian-consistent，@ex:kext-markov-family）。
- 在Polish空间上，每个投射族恰好是一个$S^T$上概率的像族（@thm:kext-extension）。证明中，由Ulam引理得到紧集，使$\mu_0$成为预测度（@lem:kext-ulam，@lem:kext-compact-class）。
- 典范过程在$S^T$上实现这个族（@def:kext-canonical-process）。这给出独立族、高斯过程和马尔可夫链（@cor:kext-existence）；具有相同分布的每个过程，典范过程都是它的一个模型（@prop:kext-unique）。
- 乘积σ-代数中的每个事件只依赖于可数多个坐标（@thm:kext-countable-coordinates）。所以当$T = [0, 1]$时，连续路径集和有界路径集不是事件（@prop:kext-continuous-not-measurable，@exr:kext-not-measurable-sets）。
- 起始分布和利用整个过去的核，在序列上定义唯一一个分布，使这些核成为条件分布（@thm:kext-ionescu-tulcea）。波利亚坛模型是一个例子。
- 由de Finetti定理，可交换序列是独立同分布序列的混合（@prop:kext-de-finetti）。

## 符号

| 符号 | 含义 | 章节 |
|---|---|---|
| $T$ | 过程的索引集 | @sec:kext-processes |
| $(E, \mathcal{E})$ | 过程的状态空间 | @sec:kext-processes |
| $E^T$ | 所有从 $T$ 到 $E$ 的函数集合 | @sec:kext-processes |
| $\pi_t$, $\pi_J$ | $t$处的坐标，以及在$J \subseteq T$上的限制 | @sec:kext-processes |
| $\pi_{JI}$ | 由$I \subseteq J$时的限制，从$E^J$到$E^I$ | @sec:kext-processes |
| $\mathcal{E}^{\otimes T}$ | $E^T$上的乘积σ-代数 | @sec:kext-processes |
| $\mu_X$ | 过程在$E^T$上的分布 | @sec:kext-processes |
| $\mu_J$ | $E^J$上的有限维分布，或投影族中的一个成员 | @sec:kext-processes |
| $\nu_{t_1 \ldots t_k}$ | $E^k$上关于不同时间列表$t_1, \ldots, t_k$的分布 | @sec:kext-projective |
| $K$, $K_J$ | 协方差函数，其在$J$上的矩阵为$K_J$ | @sec:kext-projective |
| $S$ | 一个波兰状态空间 | @sec:kext-extension |
| $\mathcal{A}$, $\mu_0$ | 可测柱集的代数及该代数上的函数 | @sec:kext-extension |
| $X_t$ | 典型过程，$X_t(\omega) = \omega(t)$ | @sec:kext-canonical |
| $T_0$ | 一个事件只依赖的可数坐标集 | @sec:kext-countable |
| $P_n$ | 第$n$步的核，从$E^{n+1}$到$E$ | @sec:kext-ionescu |
| $\lambda_n$ | 一个序列前$n + 1$项的分布 | @sec:kext-ionescu |
| $\mathcal{E}_X$ | 一个序列的可交换σ代数 | @sec:kext-uses |
| $\Lambda_\omega$ | 德菲内蒂定理中的随机分布 | @sec:kext-uses |

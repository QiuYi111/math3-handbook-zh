---
title: 链接：N10中的平稳链
---

本节将第2.6节与N10的遍历理论进行比较。后续内容不受其影响。

## 把平稳链看作动力系统 {#sec:cmc-stationary-shift link=N10}

N10 研究了紧度量空间 $X$ 上的连续映射 $f$，以及函数 $\varphi$ 沿 $x$ 的轨道（@def:erg-birkhoff-average）的比尔霍夫平均 $A_n \varphi(x)$。至少有两个状态的有限集 $S$ 上的链就给出这样的映射。令 $X = S^{\mathbb{N}}$ 为路径空间，两条路径之间的距离 $2^{-k}$ 按它们首次在时刻 $k$ 不同的时间来定义。这个空间是紧的。移位 $\theta(\omega)_n = \omega_{n+1}$ 是连续的，$\theta^k \omega$ 是从时刻 $k$ 起的路径。对于 $\varphi(\omega) = f(\omega_0)$，比尔霍夫平均 $A_n \varphi(\omega)$ 是 @thm:cmc-ergodic 的时间平均 $\frac1n \sum_{k<n} f(\omega_k)$。

设 $\pi$ 是平稳分布。在 $\mathbb{P}_\pi$ 下，从时间 $1$ 起的路径是初始分布为 $\pi P = \pi$ 的链，所以 $\theta$ 不改变 $\mathbb{P}_\pi$ 在 $X$ 上的分布。因此 $J(\varphi) = \int \varphi \, d\mathbb{P}_\pi$ 是 $\theta$ 的不变积分（@def:erg-invariant-integral）。移位还有许多其他不变积分。位于常路径 $(x, x, \ldots)$ 上的点质量是一个；$S$ 上任意另一个具有平稳分布 $\nu$ 的链的分布 $\mathbb{P}_\nu$ 也是。所以移位不是唯一遍历的（@def:erg-uniquely-ergodic），其平均也不一致收敛。对于雨链，没有湿日的路径的湿润比例是 $0$，但这条路径在 $\mathbb{P}_\pi$ 下的概率是 $0$。链的遍历定理对几乎每条路径成立，而不是对每条路径成立。

N10 给出了 Birkhoff 点态遍历定理，并把它与 N6 联系起来。它表明：对每个关于整条路径的可积函数 $\varphi$，在 $\mathbb{P}_\pi$ 下，$A_n \varphi$ 几乎处处收敛到一个经 $\theta$ 不变的极限。对 @thm:cmc-ergodic 的游走证明只处理单个状态或少数连续状态的函数，如 @exr:cmc-pairs 中的情形。作为回报，它允许任意初始分布，不只是 $\pi$，并表明极限是常数 $\pi(f)$。用 N10 的话说，当链不可约时，$\mathbb{P}_\pi$ 对移位是遍历的。Kac 公式 @eq:cmc-kac 是 Kac 引理在这一联系中的特例，对应路径集 {ω : $\omega_0 = x$}，其质量为 $\pi(x)$。

Krylov 与 Bogolyubov 定理（@thm:erg-krylov-bogolyubov）对有限集上的每条链给出移位的不变积分，作为沿轨道的平均的极限。对可数无限集上的链，路径空间不紧，这一结论不成立。有 $p > \frac12$ 的反射游走漂向无穷，$X_0, \ldots, X_{n-1}$ 的分布的平 均使每个状态获得趋于 $0$ 的质量，且不存在平稳分布。正 recurrence 是使质量留在 $S$ 上的条件。

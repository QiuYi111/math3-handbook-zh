---
title: 本章小结
---

- 若 $X \ge 0$ 且 $\operatorname{Var} X = o((\mathbb{E} X)^2)$，则 $\mathbb{P}(X = 0) \le \operatorname{Var} X / (\mathbb{E} X)^2 \to 0$，且 $X / \mathbb{E} X \to 1$ 依概率成立。对于事件的计数，$\operatorname{Var} X \le \mu + \Delta$。
- Paley–Zygmund 不等式 $\mathbb{P}(X > \theta \, \mathbb{E} X) \ge (1 - \theta)^2 (\mathbb{E} X)^2 / \mathbb{E}[X^2]$ 在方差与均值平方同阶时适用。它给出了随机排列不动点个数的 $\mathbb{P}(F \ge 1) \ge 1/2$。
- 对每个 $g(N) \to \infty$，几乎所有的 $n \le N$ 都满足：不同的质因数个数 $\omega(n)$ 与 $\ln \ln N$ 相差不超过 $g(N) \sqrt{\ln \ln N}$（哈代与拉马努金的结果，图兰的证明）。埃尔德什与卡茨证明了正态分布律。
- 在 $[n]$ 中选 $k$ 个整数，若其子集和互不相同，则 $n \ge (2^{k + 1} - 3)/(3 \sqrt{3k})$；这由随机子集和的切比雪夫不等式得到。
- $K_4$在$G(n, p)$中的阈值是$n^{-2/3}$。
- $G(n, 1/2)$的团数取两个连续值中的一个，以高概率为$k_0 - 1$和$k_0$，或$k_0$和$k_0 + 1$。此处为$k_0 = 2 \log_2 n - 2 \log_2 \log_2 n + O(1)$，对于大多数$n$，其团数以高概率为$k_0$。
- 对于带一条悬挂边的 $K_4$ 和 $p = n^{-a}$，当 $2/3 < a < 5/7$ 时，副本数的期望趋于无穷，但以高概率不存在副本。

## 符号

| 符号 | 含义 | 节 |
| --- | --- | --- |
| $i \sim j$ | 下标 $i$ 和 $j$ 可能给出相关事件 | @sec:smm-opening |
| $\mu$ | 事件 $A_i$ 的概率之和，即其计数的均值 | @sec:smm-opening |
| $\Delta$ | 对所有满足 $i \sim j$ 的有序对求和 $\mathbb{P}(A_i \cap A_j)$ 的结果 | @sec:smm-opening |
| $\Omega(n)$ | $n$ 的质因数个数，计重数 | @sec:smm-hardy-ramanujan |
| $X_H$ | 图 $H$ 在 $G(n, p)$ 中的副本数 | @sec:smm-k4 |
| $a_H$ | 图 $H$ 的自同构数 | @sec:smm-k4 |
| $X_k$ | $G(n, 1/2)$ 中大小为 $k$ 的团数 | @sec:smm-clique |
| $f(k)$ | $G(n, 1/2)$ 中大小为 $k$ 的团的平均个数 | @sec:smm-clique |
| $k_0$ | 使 $f(k)$ 至少为 1 的最大 $k$ | @sec:smm-clique |
| $\omega(G)$ | 图 $G$ 的团数 | @sec:smm-clique |

---
title: 本章小结
---

- 转移矩阵为$P$的马尔可夫链，是可数集合$S$上的随机序列$X_0, X_1, \dots$，其中在给定全部过去的情况下，下一个状态的分布为$P(X_n, \cdot)$（@def:markov-chain）。一条路径的概率等于初始概率乘以沿路径各步的转移概率（@prop:markov-path）。
- $n$步概率是长度$n$的游走概率之和，它们满足 Chapman-Kolmogorov 方程$P^{m+n}(i, j) = \sum_k P^m(i, k) P^n(k, j)$（@thm:chapman-kolmogorov）。时刻$n$的分布为$\mathbb{P}(X_n = j) = \sum_i \mu(i) P^n(i, j)$。
- 能相互到达的状态组成互通类（@def:communicating-class）。只有一个类的链是不可约的（@def:irreducible-chain）。状态的周期是各返回时刻的最大公约数，同一类中所有状态的周期相同（@def:period，@prop:markov-period-class）。有限不可约非周期链对所有$P^n(i, j) > 0$和所有充分大的$i, j$都满足$n$（@prop:markov-positive-power）。
- 命中概率和平均命中时间满足第一步方程，命中概率是其中最小的非负解（@thm:first-step-analysis）。在$\rho = \frac{q}{p} \ne 1$的赌徒破产问题中，从$i$出发的破产概率为$\frac{\rho^i - \rho^N}{1 - \rho^N}$（@prop:gamblers-ruin）。
- 如果链以概率1返回一个状态，就称它是常返的；这恰好等价于$\sum_n P^n(i, i) = \infty$（@thm:recurrence-criterion）。常返性是类的性质。在$\mathbb{Z}^d$上的简单随机游走，当$d \le 2$时是常返的，当$d \ge 3$时是暂留的（@thm:polya-recurrence）。
- 平稳分布$\pi$对每个$j$满足$\sum_i \pi(i) P(i, j) = \pi(j)$（@def:stationary-distribution）。有限不可约链恰有一个平稳分布，并且$\pi(i) = \frac{1}{\mathbb{E}_i[T_i]}$，即平均返回时间的倒数（@thm:stationary-exists-unique）。
- 对有限不可约非周期链，对每个初始分布$\mu$，$d_{TV}(\mu P^n, \pi) \le C \alpha^n$都成立，其中$\alpha < 1$（@thm:markov-convergence）。证明让链的两份副本运行直到相遇，耦合不等式把距离控制为它们尚未相遇的概率（@lem:coupling-inequality）。
- 遍历定理：有限不可约链在前$n$步中处于$i$的比例，以概率1收敛到$\pi(i)$；周期链也成立（@thm:markov-ergodic）。如果对所有$i, j$都有$\pi(i) P(i, j) = \pi(j) P(j, i)$，那么$\pi$是平稳分布，且链是可逆的（@prop:detailed-balance-stationary）。连通图上的随机游走具有$\pi(v) = \frac{\deg v}{2|E|}$，PageRank 是阻尼因子为$0.85$的随机浏览者的平稳分布。

## 符号表

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $P(i, j)$ | 马尔可夫链的转移概率$P(i, j)$，即从状态$i$一步到达状态$j$的概率 | @sec:markov-property |
| $P^n(i, j)$ | $n$步转移概率$P^n(i, j)$，即从$i$出发经过$n$步后位于$j$的概率 | @sec:markov-n-step |
| $\pi$ | 马尔可夫链的平稳分布，即状态上的一个分布律，满足$\sum_i \pi(i) P(i, j) = \pi(j)$ | @sec:markov-stationary |
| $d_{TV}(\mu, \nu)$ | 两个分布律之间的总变差距离，即任一事件概率之差的最大值 | @sec:markov-convergence |

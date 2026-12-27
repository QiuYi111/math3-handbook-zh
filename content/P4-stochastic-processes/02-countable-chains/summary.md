---
title: 本章小结
---

- 洛杉矶的冬季降雨适合用$\{\text{dry}, \text{wet}\}$上的链来拟合，参数为$a = 269/2148$和$b = \frac12$，由记录拟合得到。由于拟合，它的平稳湿润比例$269/1343$接近记录值，记录中的旱期对该模型来说是典型的。$\mathbb{N}$上的反射游走是瞬态的、零常返的还是正常返的，取决于$p$与$\frac12$的大小关系（@sec:cmc-opening）。
- 命中时间和返回时间都是停时，强马尔可夫性质在这些时刻重新启动链。常返类是闭的（@def:cmc-hitting-time，@def:cmc-return-time，@prop:cmc-recurrent-closed）。
- 平稳状态的返回将路径分割为独立同分布的游走段，处于$x$的时间占比趋于$1/m_x$（@prop:cmc-excursions-iid,@eq:cmc-visit-fraction）。
- 从$x$出发的一次游程中访问$y$的平均次数构成一个不变测度；对常返链，它在差一个倍数意义下是唯一的。瞬态链可以有多个不变测度（@thm:cmc-invariant-measure，@prop:cmc-transient-invariant）。
- 不可约链有平稳分布，当且仅当它是正常返的，此时$\pi(x) = 1/m_x$。$\mathbb{Z}$上的简单随机游走是零常返的（@thm:cmc-positive-recurrence，@eq:cmc-kac，@prop:cmc-srw-null）。
- 对正常返链，不管从哪里出发，$\pi$可积函数的时间平均都趋于$\pi(f)$。否则，每个状态得到的时间占比为$0$（@thm:cmc-ergodic，@prop:cmc-null-fraction）。
- 由耦合可知，非周期的正常返链在总变差意义下收敛到$\pi$。周期为$d$的链循环经过$d$个类，且$P^{nd+j}$在每个类上都收敛（@thm:cmc-convergence，@prop:cmc-cyclic）。

## 符号说明

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $S$ | 可数状态空间 | @sec:cmc-opening |
| $P$ | $S$ 上链的转移矩阵 | @sec:cmc-opening |
| $P^n(x, y)$ | 从 $x$ 到 $y$ 的 $n$ 步转移概率 | @sec:cmc-opening |
| $a$ | 从干到湿的一步概率 | @sec:cmc-opening |
| $b$ | 从湿到干的一步概率 | @sec:cmc-opening |
| $\mathbb{P}_x$ | 从$x$出发的规范链（canonical chain）的分布律 | @sec:cmc-hitting |
| $\mathbb{E}_x$ | 在$\mathbb{P}_x$下的期望 | @sec:cmc-hitting |
| $\mathbb{P}_\mu$ | 初始分布律为$\mu$的规范链的分布律 | @sec:cmc-hitting |
| $\theta_n$ | 将路径平移$n$步 | @sec:cmc-hitting |
| $\tau_A$ | 集合$A$的击中的时间 | @sec:cmc-hitting |
| $\tau_x^+$ | 首次返回$x$的时间 | @sec:cmc-hitting |
| $\tau_x^{(k)}$ | 第$k$次返回$x$的时间 | @sec:cmc-hitting |
| $m_x$ | 返回$x$的平均时间 | @sec:cmc-hitting |
| $E_k$ | 从某状态出发的第$k$次游程 | @sec:cmc-excursions |
| $L_k$ | 第$k$次游程的长度 | @sec:cmc-excursions |
| $V_x(n)$ | 在时刻$n$之前访问$x$的次数 | @sec:cmc-excursions |
| $\lambda$ | 链的一个不变测度 | @sec:cmc-invariant |
| $\mu_x$ | 游程测度，即从$x$出发的一次游程中的平均访问次数 | @sec:cmc-invariant |
| $\pi$ | 平稳分布律 | @sec:cmc-positive |
| $\pi(f)$ | $f$在平稳分布律下的期望 | @sec:cmc-ergodic |
| $p_k$ | 生灭链中从$k$向上走一步的概率 | @sec:cmc-positive |
| $q_k$ | 生灭链中从$k$向下走一步的概率 | @sec:cmc-positive |
| $w_k$ | 生灭链的不变测度 | @sec:cmc-positive |
| $\tilde P$ | 由$P$的两份拷贝构成的乘积链 | @sec:cmc-convergence |
| $d_{TV}(\mu, \nu)$ | 总变差距离 | @sec:cmc-convergence |
| $d$ | 链的周期 | @sec:cmc-convergence |
| $C_r$ | 周期为$d$的链的一个循环类 | @sec:cmc-convergence |

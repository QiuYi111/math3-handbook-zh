---
title: 本章小结
---

- 马尔可夫核为每个状态 $x$ 给出一个分布 $P(x, \cdot)$。核作用于函数和分布，并且可以复合（@def:mkv-kernel，@prop:mkv-kernel-compose）。
- 初始分布与核决定了链在路径上的分布（@thm:mkv-ionescu-tulcea）。给定$\mathcal{F}_n$，从时刻$n$开始的路径具有分布$\mathbb{P}_{X_n}$（@eq:mkv-simple-markov），在停时处同样成立（@thm:mkv-strong-markov）。
- $f(X_n)$减去其漂移之和$(Pf - f)(X_k)$是一个鞅，调和函数给出击中概率（@prop:mkv-chain-martingale，@prop:mkv-harmonic-hitting）。
- 指数间隔产生泊松过程，其增量是相互独立的泊松增量（@thm:mkv-poisson-increments）。给定$N_t = n$，到达时刻是排好序的均匀分布的点（@prop:mkv-order-statistics）。
- 稀疏化（thinning）得到相互独立的泊松过程，合并时速率相加（@thm:mkv-thinning，@prop:mkv-superposition）。覆盖固定时刻的那个间隔偏向于较长的间隔（@prop:mkv-inspection）。
- Q矩阵通过跳跃链和指数停留时间定义连续时间链（@def:mkv-continuous-chain）。在有限集合 $P(t) = e^{tQ}$ 上，有前向方程和后向方程（@thm:mkv-matrix-exponential，@prop:mkv-forward-backward）。
- 一个分布是生灭链的平稳分布，当且仅当它满足细致平衡（@prop:mkv-birth-death-stationary）。参数 $\rho < 1$ 的 M/M/1 队列具有分布 $(1 - \rho) \rho^k$（@thm:mkv-mm1），利特尔定律给出 $W = 1 / (\mu - \lambda)$（@prop:mkv-little）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $P(x, A)$ | 一个马尔可夫核，从 $x$ 转移到 $A$ 的概率 | @sec:mkv-kernels |
| $Pf$ | 函数 $x \mapsto \int f(y) \, P(x, dy)$ | @sec:mkv-kernels |
| $\mu P$ | 分布 $B \mapsto \int P(x, B) \, \mu(dx)$ | @sec:mkv-kernels |
| $PQ$ | 两个核的复合 | @sec:mkv-kernels |
| $\mathcal{N}(ax, 1)$ | AR(1) 链的核 | @sec:mkv-kernels |
| $\mathbb{P}_\mu$ | 初始分布为 $\mu$ 的规范链的分布 | @sec:mkv-canonical |
| $\mathbb{P}_x$ | 从 $x$ 出发的规范链的分布 | @sec:mkv-canonical |
| $\mathbb{E}_x$ | 在$\mathbb{P}_x$下的期望 | @sec:mkv-canonical |
| $\theta_n$ | 将路径平移 $n$ 步 | @sec:mkv-canonical |
| $\mathcal{F}_\tau$ | 停时 $\tau$ 之前事件的 σ-代数 | @sec:mkv-strong-markov |
| $T_y$, $H_A$ | 时刻 $0$ 之后首次到达 $y$ 的时刻，以及首次进入 $A$ 的时刻 | @sec:mkv-strong-markov |
| $N_t$, $T_n$, $G_n$ | 泊松过程的计数、到达时刻和间隔 | @sec:mkv-poisson |
| $\lambda$ | 泊松过程的速率，或队列的到达率 | @sec:mkv-poisson |
| $A_t$ | 时刻 $t$ 的年龄 | @sec:mkv-poisson-operations |
| $R_t$ | 时刻 $t$ 的剩余时间 | @sec:mkv-poisson-operations |
| $L_t$ | 覆盖$t$的间隙 | @sec:mkv-poisson-operations |
| $Q$ | Q矩阵 | @sec:mkv-continuous-time |
| $q(x, y)$, $q(x)$ | 从 $x$ 跳到 $y$ 的速率，以及离开 $x$ 的速率 | @sec:mkv-continuous-time |
| $\Pi$, $Y_n$, $S_n$, $J_n$ | 跳跃矩阵，跳跃链，停留时间与跳跃时间 | @sec:mkv-continuous-time |
| $e^{tQ}$ | 连续时间链的转移矩阵 $P(t)$ | @sec:mkv-continuous-time |
| $\pi$ | 平稳分布 | @sec:mkv-kernels |
| $\Pi_\infty$ | 行等于平稳分布的矩阵 $\pi$ | @sec:mkv-continuous-time |
| $\lambda_k$, $\mu_k$ | 出生率与死亡率 | @sec:mkv-continuous-time |
| $\mu$, $\rho$ | 一个队列的服务速率和负载$\lambda / \mu$ | @sec:mkv-queue |
| $L$, $W$ | 系统中的平均顾客数和系统中的平均时间 | @sec:mkv-queue |

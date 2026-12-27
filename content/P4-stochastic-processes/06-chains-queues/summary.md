---
title: 本章小结
---

- 可数集上的连续时间链由它的跳跃链和指数时钟构成。最小链在爆炸时刻$\zeta$停止，因此它的转移矩阵的行和可能低于$1$（@def:ctq-explosion-time、@def:ctq-minimal-chain、@lem:ctq-markov）。
- 该链爆炸，当且仅当沿跳跃链的平均停留时间之和有限。有界速率、常返的跳跃链或漂移条件都排除了这种情况（@thm:ctq-explosion、@prop:ctq-nonexplosion、@exr:ctq-explosion-drift）。
- 矩阵$P_t$由第一次跳跃可知是后向方程的最小非负解，由最后一次跳跃可知是前向方程的最小非负解。在不爆炸的情况下，它们是行和至多为$1$的唯一解（@thm:ctq-backward、@prop:ctq-forward、@prop:ctq-uniqueness）。
- 对于有界速率，$P_t$是一个随机矩阵的幂的泊松混合（@prop:ctq-uniformization）。
- 常返性只依赖于跳跃链。一个不可约的非爆炸链是正常返的，当且仅当$\pi Q = 0$有一个解是一个概率分布，并且此时$\pi(x) = 1/(q(x) m_x)$。对于爆炸链，这样的分布什么也证明不了（@prop:ctq-recurrence、@thm:ctq-invariant、@ex:ctq-false-law）。
- 对于正常返链，时间占比趋于$\pi(x)$，时刻$t$的分布趋于$\pi$，无需非周期条件（@thm:ctq-ergodic）。
- M/M/c 队列在$\rho < 1$时具有平稳分布。厄朗公式给出等待的顾客比例（@prop:ctq-mmc、@prop:ctq-erlang-c）。
- 反向平稳链是速率为$\pi(y) q(y, x) / \pi(x)$的链。因此，平稳 M/M/c 队列的离去构成一个泊松过程（@prop:ctq-reversal、@thm:ctq-burke）。
- 在开放型杰克逊网络中，每个站点都能服务自己的流量，平稳分布是各 M/M/c 队列分布的乘积（@prop:ctq-jackson）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $q(x, y)$, $q(x)$ | 从$x$到$y$的跳跃速率，以及离开$x$的速率 | @sec:ctq-construction |
| $\Pi$, $Y_n$ | 跳跃矩阵和跳跃链 | @sec:ctq-construction |
| $S_n$, $J_n$ | 停留时间与跳跃时刻 | @sec:ctq-construction |
| $\zeta$ | 爆炸时间 | @sec:ctq-explosion-time |
| $\partial$ | 最小链在$\zeta$之后所在的、位于$S$之外的点 | @sec:ctq-explosion-time |
| $P_t$ | 最小链在时刻$t$的转移矩阵 | @sec:ctq-explosion-time |
| $R$ | 沿跳跃链的平均停留时间之和；在第 6.8 节中是路由矩阵 | @sec:ctq-explosion |
| $N_t$ | 尤尔过程 | @sec:ctq-markov |
| $\theta$, $K$ | 速率的上界，以及矩阵 $I + Q/\theta$ | @sec:ctq-uniformization |
| $H_x$, $m_x$ | 首次返回$x$的时间及其均值 | @sec:ctq-return |
| $\lambda_x$ | 每次返回$x$前在各个状态上所花费的平均时间 | @sec:ctq-return |
| $\lambda$, $\mu$, $c$ | 到达率、服务率和服务器数量 | @sec:ctq-mmc |
| $a$, $\rho$ | 提供的负载$\lambda/\mu$和单个服务器的负载$a/c$ | @sec:ctq-mmc |
| $C(c, a)$ | 厄朗等待概率 | @sec:ctq-erlang |
| $\hat Q$, $\hat X$ | 反转的 Q 矩阵和反转的链 | @sec:ctq-reversal |
| $\alpha_i$, $\lambda_i$, $r_{ij}$ | 网络的外部速率、总速率和路由概率 | @sec:ctq-jackson |

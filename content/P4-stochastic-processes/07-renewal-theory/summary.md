---
title: 本章小结
---

- 更新过程有独立同分布的正间隙，其均值为$\mu$。其计数几乎必然满足$N_t / t \to 1/\mu$，且更新函数$U(t) = \mathbb{E}[N_t]$有限（@def:renw-process，@prop:renw-finite）。
- 在$t$之后第一次更新处使用Wald等式，可把平均计数与平均等待时间联系起来：$U(t) = \frac t\mu - 1 + \frac{\mathbb{E}[R_t]}{\mu}$（@eq:renw-count-residual）。它给出$U(t)/t \to 1/\mu$（@thm:renw-elementary）。
- 对第一个间隙取条件，得到一个更新方程。它唯一的局部有界解是$Z(t) = \mathbb{E}[\sum_{n \le N_t} z(t - S_n)]$（@prop:renw-equation）。
- 对于非算术分布，远离起点的一个长度为$h$的窗口平均包含$h/\mu$次更新（@thm:renw-blackwell）。
- 若分布是非算术的，且$z$直接黎曼可积，则解趋于$\frac1\mu \int_0^\infty z(s) \, ds$（@thm:renw-key）。
- 对于非等差规律，覆盖晚期时间$t$的间隙在极限下服从大小偏倚规律，且$t$一致地落在其中。平均剩余寿命趋于$\mathbb{E}[X^2]/(2\mu)$（@prop:renw-age-limit）。
- 长期平均单位时间收益等于一个周期的平均收益除以一个周期的平均长度（@thm:renw-reward，@prop:renw-regenerative）。
- 在反复清空的队列中，无论服务顺序如何都有$L = \lambda W$（@thm:renw-little）。在 M/G/1 队列中，$L = \rho + \frac{\lambda^2 \mathbb{E}[B^2]}{2(1 - \rho)}$，因此服务时间越不规则，队列越长（@prop:renw-pollaczek-khinchine）。
- 对于一条链，各游走段的和是独立同分布的，由此可得中心极限定理。其方差等于单个块和的平方均值除以平均返回时间（@thm:renw-chain-clt）。当链有两个状态时，它为$\pi_0 \pi_1 \frac{1 + \lambda}{1 - \lambda}$（@eq:renw-two-state-variance）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mu$ | 平均间隔 | @sec:renw-process |
| $S_n$ | 更新时刻 | @sec:renw-process |
| $N_t$ | 到$t$为止的更新次数 | @sec:renw-process |
| $U(t)$ | 再生函数 $\mathbb{E}[N_t]$ | @sec:renw-process |
| $u_n$ | $n$为再生时刻的概率 | @sec:renw-key |
| $A_t, R_t$ | 年龄及此时的剩余寿命 $t$ | @sec:renw-age |
| $L_t$ | $t$所覆盖的间隙长度 | @sec:renw-age |
| $Q_t$ | 一个再生过程，或系统中的数值 | @sec:renw-reward |
| $L, W$ | 系统中的平均数量，以及系统中的平均停留时间 | @sec:renw-queues |
| $\lambda, \rho$ | 到达率与队列的负载 | @sec:renw-queues |

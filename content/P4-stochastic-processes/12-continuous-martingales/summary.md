---
title: 本章小结
---

- 对于一个连续的适应过程，闭集的击中时间是$(\mathcal{F}_t)$的停时，开集的击中时间是$(\mathcal{F}_{t+})$的停时（@prop:ctm-hitting-times）。每个停时都是dyadic网格上的停时的上极限（@lem:ctm-dyadic）。
- 在通常条件下，每个鞅都有一个右连续路径的修改（@thm:ctm-cadlag）。对于右连续路径，Doob不等式及收敛定理与离散时间情形相同（@prop:ctm-doob，@prop:ctm-convergence）。
- 对于右连续的鞅和有界的停时，$\sigma \le \tau$，$\mathbb{E}[M_\tau \mid \mathcal{F}_{\sigma+}] = M_\sigma$几乎必然成立（@thm:ctm-optional-stopping）。对于$\tau < \infty$无上界的情况，$(M_{\tau \wedge t})$的统一可积性给出$\mathbb{E}[M_\tau] = \mathbb{E}[M_0]$（@cor:ctm-unbounded）。
- $B_t + \mu t$ 与 $\mu \ne 0$ 共同使 $(-b, a)$ 转移到 $a$ 的概率为 $\frac{e^{2 \mu b} - 1}{e^{2 \mu b} - e^{-2 \mu a}}$ (@prop:ctm-wald)。
- 在几乎必然有限的时间后，布朗运动重新开始，与$\mathcal{F}_{\tau+}$（@thm:ctm-strong-markov）独立。因此几乎必然没有孤立的零点（@cor:ctm-zero-set-perfect）。
- 停止时间之后的路径是布朗运动（@thm:ctm-reflection）。这给出了$(M_t, B_t)$（@cor:ctm-maximum）的分布，经过时间（@prop:ctm-first-passage）以及最后一个零点的弧线定律（@prop:ctm-arcsine-last-zero）。
- 对于$f \in C^2$具有紧支集且$\mathbb{E}_x[\tau] < \infty$时，Dynkin公式给出$f(B_\tau)$（@thm:ctm-dynkin）的期望。布朗运动在任意大的时间下会访问每一个非空开集，对$d \le 2$成立，且趋向无穷，对$d \ge 3$成立，几乎必然地（@prop:ctm-recurrence）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{F}_\tau$ | 标准时间停止前事件的σ-代数 $\tau$ | @sec:ctm-filtrations |
| $\mu$ | 布朗运动的漂移 | @sec:ctm-opening |
| $X_t$ | 带漂移的运动 | @sec:ctm-opening |
| $W$ | 停止时间之后的运动 | @sec:ctm-strong-markov |
| $\mathbb{P}_x$, $\mathbb{E}_x$ | 布朗运动从起点$x$出发的概率与期望值 | @sec:ctm-strong-markov |
| $M_t$ | 一个鞅，而在 @sec:ctm-reflection 中是布朗运动在 $[0, t]$ 上的最大值 | @sec:ctm-filtrations |
| $T_a$ | 第一次路径到达水平 $a$ | @sec:ctm-reflection |
| $K_t$ | 兰兰在时间$t$时完成的往返次数 | @sec:ctm-reflection |
| $g$ | 布朗运动在时间 $1$ 之前的最后一个零点 | @sec:ctm-reflection |
| $S_\rho$ | 第一次在距离 $\rho$ 处 $0$ | @sec:ctm-dynkin |
| $N_t$ | 动差公式中的Dynkin公式的鞅 | @sec:ctm-dynkin |
| $p_t(z)$ | 布朗运动在时间$t$上的增量的密度 | @sec:ctm-dynkin |

滤过过程 $\mathcal{F}_{t+} = \bigcap_{s > t} \mathcal{F}_s$、过去过程 $\mathcal{F}_{\tau+}$ 以及在 $\tau$ 之后的网格时间 $\tau_n$ 在 @sec:ctm-filtrations 中定义。反射路径 $\widetilde{B}$ 在 @eq:ctm-reflected 中定义。

---
title: 本章小结
---

- 有限变差过程是连续的、适应的，并且在每个$[0, t]$（@def:qvs-finite-variation）上具有有界变差。沿路径逐条积分，就得到$\int H \, dA$，其路径连续且有界变差（@prop:qvs-stieltjes-pathwise）。连续适应过程是@def:qvs-progressive意义下的循序过程；对循序过程$H$积分，得到的仍是一个有限变差过程（@prop:qvs-continuous-progressive）。
- 连续局部鞅沿局部化序列停止后成为鞅（@def:qvs-local-martingale）。有界的局部鞅是鞅，从下方有界的局部鞅是上鞅（@prop:qvs-supermartingale）。有限变差的连续局部鞅是常数（@thm:qvs-fv-constant）。
- 设布朗运动在$\mathbb{R}^3$中从距$0$为$1$处出发，则$1 / \lvert B_t \rvert$是严格局部鞅，均值为$2\Phi(1/\sqrt t) - 1$（@def:qvs-strict，@ex:qvs-inverse-norm）。
- 每个连续局部鞅$M$都有一个唯一的连续递增适应过程$\langle M \rangle$，满足$\langle M \rangle_0 = 0$，且$M^2 - \langle M \rangle$也是连续局部鞅。沿着网格趋于$0$的分划，平方增量之和在$\langle M \rangle$中以概率收敛，并且在紧时间集上一致（@thm:qvs-bracket）。对布朗运动，有$\langle B \rangle_t = t$。若$\langle M \rangle = 0$，则$M$为常数（@cor:qvs-bracket-zero）。
- 协变$\langle M, N \rangle$是括号的双极化，且$MN - \langle M, N \rangle$是连续局部鞅（@def:qvs-covariation）。Kunita–Watanabe 不等式用$\langle M \rangle$和$\langle N \rangle$的积分来界定对$\langle M, N \rangle$的积分（@thm:qvs-kunita-watanabe）。
- 从$0$出发且在$L^2$中有界的连续鞅构成希尔伯特空间$\mathbb{H}^2$，其范数为$(\mathbb{E}[M_\infty^2])^{1/2}$（@thm:qvs-h2-complete）。满足$M_0 = 0$的连续局部鞅$M$属于$\mathbb{H}^2$当且仅当$\mathbb{E}[\langle M \rangle_\infty] < \infty$，此时有$\mathbb{E}[M_\infty^2] = \mathbb{E}[\langle M \rangle_\infty]$（@prop:qvs-h2-bracket）。
- 连续半鞅可写成$X = X_0 + M + A$，其中$M$是连续局部鞅，$A$是有限变差过程，两者在$0$处都从$0$开始（@def:qvs-semimartingale）。这两部分是唯一的（@prop:qvs-unique-decomposition），而$\langle X \rangle = \langle M \rangle$是$X$的平方和的极限（@thm:qvs-semimartingale-bracket）。
- 对于补偿泊松过程$M_t = N_t - \lambda t$，$M_t^2 - \lambda t$和$M_t^2 - N_t$都是鞅，平方和趋于$N_t$，而不是$\lambda t$（@prop:qvs-poisson-brackets）。有跳跃时，平方和的括号与连续括号不同。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $Q(x, \pi)$ | $x$沿划分$\pi$的平方增量之和 | @sec:qvs-opening |
| $V(x, \pi)$ | $x$沿划分$\pi$的绝对增量之和 | @sec:qvs-opening |
| $\lvert \pi \rvert$ | 划分$\pi$的网格，即其最长的一段 | @sec:qvs-opening |
| $A_t$ | 有限变差的过程，以及在 @sec:qvs-semimartingales 中 $X$ 的有限变差部分 | @sec:qvs-finite-variation |
| $V_t$ | $A$在$[0, t]$上的变差 | @sec:qvs-finite-variation |
| $H_s$ | 循序过程，被积函数 | @sec:qvs-finite-variation |
| $M_t$ | 连续局部鞅；在@sec:qvs-poisson中是补偿泊松过程 | @sec:qvs-local-martingales |
| $M^T$ | 在时刻$T$停止的过程$M$，在时刻$t$取值为$M_{T \wedge t}$ | @sec:qvs-local-martingales |
| $T_n$ | 局部化序列中的第$n$个时刻 | @sec:qvs-local-martingales |
| $\Phi$ | 标准正态分布的分布函数 | @sec:qvs-local-martingales |
| $\langle M \rangle_t$ | $M$的二次变差过程，即其括号 | @sec:qvs-bracket |
| $Q_s(M, \pi)$ | $M$沿$\pi$的平方增量之和，在时间$s$处停止 | @sec:qvs-bracket |
| $\langle M, N \rangle_t$ | $M$ 与 $N$ 的二次协变 | @sec:qvs-covariation |
| $\mathbb{H}^2$ | 连续鞅的空间，起始于$0$，在$L^2$有界 | @sec:qvs-h2 |
| $M_\infty$ | $M_t$作为$t \to \infty$的几乎必然极限 | @sec:qvs-h2 |
| $X_t$ | 一个连续半鞅 | @sec:qvs-semimartingales |
| $N_t$ | 一个连续局部鞅，以及在 @sec:qvs-poisson 中一个强度为 $\lambda$ 的泊松过程 | @sec:qvs-covariation |
| $\lambda$ | 泊松过程的速率 $N$ | @sec:qvs-poisson |

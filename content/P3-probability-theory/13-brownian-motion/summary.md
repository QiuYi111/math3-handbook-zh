---
title: 本章小结
---

- 缩放后的随机游走$W_n(t) = S_{\lfloor nt \rfloor}/\sqrt{n}$具有高斯有限维极限，协方差为$\min(s, t)$（@prop:brown-walk-fdd）。
- 一个高斯过程在有限多个时间点上具有高斯向量，其均值和协方差决定了这些分布（@def:brown-gaussian-process）。布朗运动是均值为$0$、协方差为$\min(s, t)$且路径连续的高斯过程（@def:brown-brownian）。等价地，它具有独立增量$B_t - B_s \sim N(0, t - s)$（@prop:brown-increments）。
- Lévy 构造通过在各中点加上正态修正来构建布朗运动。Schauder 函数级数由高斯尾界和 Borel–Cantelli 引理保证一致收敛，其和为布朗运动（@def:brown-schauder，@prop:brown-gaussian-tail，@thm:brown-levy-construction）。它在$C[0, \infty)$上的分布称为 Wiener 测度（维纳测度）（@def:brown-wiener-measure）。
- $\mathbb{E}\sup_{s \le T} B_s^2 \le 4T$ 和 $B_t/t \to 0$（@prop:brown-lln）。对称性、缩放$c^{-1/2} B_{ct}$、平移和时间反演$t B_{1/t}$都给出新的布朗运动（@thm:brown-invariance）。$\mathcal{F}_{0+}$中的事件的概率只能为$0$或$1$（@prop:brown-blumenthal）。
- 平方增量之和趋于$t$（@thm:brown-quadratic-variation）。因此路径在每个区间上变差无界（@prop:brown-unbounded-variation）。这些路径也处处不可导（@thm:brown-nowhere-differentiable）。
- $B_t$、$B_t^2 - t$ 和 $e^{\theta B_t - \theta^2 t/2}$ 都是鞅（@prop:brown-martingales）。过程从$(-a, b)$退出的位置是$-a$，概率为$b/(a + b)$；平均退出时间为$ab$（@prop:brown-exit）。
- 反射原理给出了随机游走最大值的分布：$\mathbb{P}(M_n \ge a) = \mathbb{P}(S_n \ge a) + \mathbb{P}(S_n > a)$（@thm:brown-walk-reflection）。取极限得$\mathbb{P}(\max_{s \le t} B_s \ge a) = 2\,\mathbb{P}(B_t \ge a)$（@prop:brown-maximum）。
- 网格上的路径在网格时刻具有精确分布，可由累积和、Lévy 中点法或桥公式@eq:brown-bridge得到。网格最大值与真实最大值之间有量级为$n^{-1/2}$的偏差。
- 缩放后的随机游走在$C[0, 1]$上依分布收敛到维纳测度（@prop:brown-donsker）。

## 符号

| 符号 | 含义 | 所在节 |
| --- | --- | --- |
| $S_k$, $W_n(t)$ | 简单随机游走及其缩放形式 | @sec:brown-scaling-walks |
| $B_t$ | 一个布朗运动 | @sec:brown-definition |
| $N(0, t)$ | 均值为$0$、方差为$t$的正态分布 | @sec:brown-scaling-walks |
| $\mu(t)$ | 过程的均值函数 | @sec:brown-definition |
| $c(s, t)$ | 过程的协方差函数 | @sec:brown-definition |
| $D_n$ | $[0, 1]$中型为$n$的二进点集$k 2^{-n}$ | @sec:brown-levy |
| $s_0$, $s_{n,k}$ | 施图姆函数 | @sec:brown-levy |
| $Z_0$, $Z_{n,k}$ | Lévy 级数的正态系数 | @sec:brown-levy |
| $F_n$ | Lévy 级数的第$n$层部分 | @sec:brown-levy |
| $\varphi$ | $N(0, 1)$的密度 | @sec:brown-levy |
| $\Phi$ | $N(0, 1)$的分布函数 | @sec:brown-martingales |
| $C$, $\mathcal{C}$, $\mathbb{W}$ | 连续路径、其坐标σ-代数以及维纳测度 | @sec:brown-levy |
| $\mathcal{F}_t$ | 路径到$t$的σ-代数 | @sec:brown-martingales |
| $\mathcal{F}_{0+}$ | $0$处的芽 σ-代数 | @sec:brown-invariance |
| $M_t$ | $B$在$[0, t]$上的最大值 | @sec:brown-invariance |
| $M_n$ | $S$到$n$的最大值 | @sec:brown-martingales |
| $Q(f, \pi)$, $\lvert \pi \rvert$ | 沿一分割的平方增量之和及其网径 | @sec:brown-paths |
| $\tau$ | 离开区间的时间 | @sec:brown-martingales |
| $\widetilde{W}_n$ | $[0, 1]$上缩放简单随机游走的折线 | @sec:brown-next |

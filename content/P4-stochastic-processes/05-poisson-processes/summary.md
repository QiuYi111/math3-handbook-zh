---
title: 本章小结
---

- 波兰空间上的点过程是随机计数测度（@def:ppp-point-process）。其计数的联合分布，或其拉普拉斯泛函，决定其分布（@prop:ppp-law）。
- 每个σ-有限测度$\Lambda$都是某个泊松点过程的强度，且该过程的分布唯一（@thm:ppp-existence）。给定$B$中点的个数，这些点相互独立，服从分布$\Lambda(\cdot \cap B)/\Lambda(B)$（@prop:ppp-conditional）。
- 限制、叠加、映射、稀疏化和标记保持泊松性质并改变强度（@prop:ppp-restriction，@thm:ppp-mapping，@prop:ppp-thinning，@thm:ppp-marking）。
- 所有点上的$f$之和的均值为$\int f \, d\Lambda$，方差为$\int f^2 \, d\Lambda$（@thm:ppp-campbell）。
- 速率$\lambda(t)$是一个时间变换（@prop:ppp-time-change）。似然@eq:ppp-likelihood用它来拟合数据。
- 复合泊松过程是莱维过程（@prop:ppp-compound，@def:ppp-levy）。对于指数型索赔，鞅可给出破产概率（@eq:ppp-ruin）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $N$, $N(A)$ | 一个点过程，一个随机计数测度；点过程在$A$中的计数 | @sec:ppp-point-processes |
| $\kappa$ | 点过程的点数 | @sec:ppp-point-processes |
| $\Lambda$ | 强度测度 | @sec:ppp-point-processes |
| $L_N(f)$ | 拉普拉斯泛函 | @sec:ppp-point-processes |
| $K$, $M$ | 标记的核与空间 | @sec:ppp-campbell |
| $\hat N$, $\hat\Lambda$ | 标记过程及其强度 | @sec:ppp-campbell |
| $h$, $I(t)$ | 一个电子的脉冲；时刻$t$的散粒噪声电流 | @sec:ppp-campbell |
| $\lambda(t)$, $m(t)$ | 非齐次泊松过程的速率函数；速率函数从 $0$ 到 $t$ 的积分 | @sec:ppp-nonhomogeneous |
| $\nu$ | 莱维过程的莱维测度，以及一种标记分布 | @sec:ppp-campbell, @sec:ppp-levy |
| $\rho$ | 跳跃分布 | @sec:ppp-levy |
| $\psi(u)$ | 莱维过程的指数 | @sec:ppp-levy |
| $U_t$, $R$ | 保险公司在时刻$t$的盈余；破产概率的调整系数 | @sec:ppp-levy |

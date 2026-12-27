---
title: 本章小结
---

- 主导模型有一个由它的分布构成的可数混合$P^*$，它与这些分布有相同的零测集（@lem:smod-halmos-savage）。
- $T$ 是充分的，如果一个核能对所有 $\theta$（@def:smod-sufficient）给出 $X$ 在 $T$ 下的分布规律。然后，$T$ 和一个随机数构成一个新的样本（@prop:smod-simulate）。
- 对于密度来说，这意味着 $p_\theta = g_\theta(T) \, h$（@thm:smod-factorization）。
- 密度比构成一个最小充分统计量，且每个在 $\mathbb{R}^m$ 的博雷尔集上的主导模型都有一个（@thm:smod-minimal-ratio，@prop:smod-minimal-exists）。
- 在指数族$\nabla A(\eta) = E_\eta T$和$\nabla^2 A(\eta) = \operatorname{Cov}_\eta T$中，且秩满时，均值映射在$\Xi$（@thm:smod-cumulants）内部是一对一的。
- 参数的开集使$T$完备（@thm:smod-full-rank-complete）。对于所有有密度的分布，有序样本是完备的（@thm:smod-order-complete）。
- 一个充分且有界完备的统计量是最小的（@thm:smod-bahadur），并且它与每一个辅助统计量独立（@thm:smod-basu）。
- 给定$T$，$U$的分布只有一个参数$\theta$，没有$\zeta$（@thm:smod-conditional-family）。
- 最大似然估计恰好存在于$\bar t$位于凸支撑集内部时，并且它满足$\nabla A(\eta) = \bar t$（@prop:smod-mle）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $P^*$ | 混合物 $\sum_j 2^{-j} P_{\theta_j}$ | @sec:smod-models |
| $P_\theta^T$ | $T$定律在$P_\theta$下 | @sec:smod-sufficiency |
| $\kappa(t, B)$ | $X$的定律给定 $T = t$ | @sec:smod-sufficiency |
| $\Xi$ | 自然参数空间，其内部 $\Xi^\circ$ | @sec:smod-exponential |
| $A(\eta)$ | 对数归一化常数 | @sec:smod-exponential |
| $K$ | $T$的凸支撑 | @sec:smod-computing |

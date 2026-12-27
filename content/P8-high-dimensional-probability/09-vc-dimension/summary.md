---
title: 本章小结
---

- 符号取代了法则：$\sup_f (P_N f - Pf)$的均值至多是Rademacher复杂度的两倍（@thm:vcu-symmetrization），最大误差接近其均值（@prop:vcu-tail）。
- 半直线的VC维是$1$，矩形是$4$，$\mathbb{R}^n$的半空间是$n + 1$（@prop:vcu-half-spaces），平面的紧凸集是$\infty$。
- 维数为$d$的类从$N$个点中至多划出$\sum_{k \le d} \binom Nk$个集合（@thm:vcu-sauer），因为它打散的集合数不少于其成员数（@lem:vcu-pajor）。
- 对每种法则，最大误差的均值至多为$2 \sqrt{2 \log(2\Pi(N))/N}$（@thm:vcu-uniform）。所有法则都适用的统一速率存在，当且仅当维数有限（@thm:vcu-characterization）。
- 一个有限维类的覆盖数仅以$1/\varepsilon$的幂增长，且对所有分布有一个统一的上界（@thm:vcu-covering）。
- Lipschitz函数至多按其常数增大Rademacher平均（@thm:vcu-contraction）。对线性函数，界$BR/\sqrt N$与维数无关（@prop:vcu-linear-functions）。
- 样本中的最佳成员几乎也是针对法则的最佳（@prop:vcu-learning），且很少有数据点同时属于所有大集合（@prop:vcu-net）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $P_N$ | 样本的经验测度 $X_1, \ldots, X_N$ | @sec:vcu-opening |
| $Pf$ | $f$对法则$P$的积分 | @sec:vcu-opening |
| $\varepsilon_i$ | 独立的随机符号，与样本无关 | @sec:vcu-symmetrization |
| $r(T)$ | 集合$T \subset \mathbb{R}^N$的Rademacher平均，带因子$\frac1N$ | @sec:vcu-symmetrization |
| $R_N(\mathcal{F})$ | $\mathcal{F}$的Rademacher复杂度，即$r(\mathcal{F}(X))$的平均值 | @sec:vcu-symmetrization |
| $\Pi(N)$ | 生长函数，该类在 $N$ 个点上所能表示的最大模式数 | @sec:vcu-dimension |
| $c(N)$ | 半平面从一般位置的$N$个点所截出的子集个数 | @sec:vcu-sauer |
| $d_P(A, A')$ | 两集合在$L^2(P)$中的距离，其对称差概率的平方根 | @sec:vcu-covering |

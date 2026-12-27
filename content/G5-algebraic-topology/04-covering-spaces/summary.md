---
title: 本章小结
---

- 覆盖映射是这样的映射：每一点都有均匀覆盖的开邻域。在连通的底空间上，所有纤维的点的个数相同（@def:covr-covering，@lem:covr-sheets-constant）。
- 从连通空间出发的提升若在一点相等，就处处相等。路径和同伦都可提升（@prop:covr-unique-lift，@thm:covr-homotopy-lifting，@cor:covr-path-homotopy）。
- 群$\pi_1(X, x_0)$从右侧作用在纤维上，$p_*$单射到$\tilde{x}_0$的稳定子群$H$，而层数等于$H$的指数。纤维中的其他点给出$H$的共轭子群（@prop:covr-injective，@prop:covr-sheets，@lem:covr-conjugate）。
- 从道路连通且局部道路连通的空间出发的映射$f$能提升，当且仅当$f_* \pi_1(Y) \subseteq p_* \pi_1(\tilde{X})$。所以每个映射$\mathbb{R}P^2 \to S^1$都是零伦的；两个覆盖空间同构，当且仅当它们的子群共轭（@thm:covr-lifting-criterion，@prop:covr-rp2-circle，@prop:covr-isomorphic）。
- 覆叠变换群是$N(H) / H$，而覆盖空间是正规的，当且仅当$H$是正规子群（@thm:covr-deck-group）。
- 对于$G$在简单连通且局部路径连通空间$Y$上的覆叠空间作用，$Y / G$群是$G$。这给出了$\pi_1(\mathbb{R}P^n) = \mathbb{Z}/2$对于$n \ge 2$，即克莱因瓶的群，以及$\pi_1(L(m, r)) = \mathbb{Z}/m$（@thm:covr-orbit，@cor:covr-rpn，@ex:covr-klein，@prop:covr-lens）。
- 道路连通、局部道路连通且半局部单连通的空间有万有覆叠，其点是$x_0$出发的路径类。它的连通覆盖空间对应于$\pi_1$的子群的共轭类，且顺序相反（@thm:covr-universal，@thm:covr-classification）。
- 圆的 bouquet（花束）的覆盖空间是 Schreier 图，有限覆盖空间由置换元组给出。所以自由群的每个子群都是自由群，当$F_k$中的指数为$n$时，其秩为$n (k - 1) + 1$（@prop:covr-schreier，@cor:covr-permutations，@cor:covr-nielsen-schreier）。
- 折叠法判定自由群的有限生成子群中哪些词属于该子群，并判断子群是否有有限指数；Hall 递推公式计算指数为$n$的子群个数（@prop:covr-folding，@prop:covr-hall-count）。
- 辫群是平面上$n$个不同点的空间的群，它以纯辫群为核满射到$S_n$（@prop:covr-braids）。
- 单位四元数两次覆盖$SO(3)$，所以$\pi_1(SO(3)) = \mathbb{Z}/2$，这就解释了带子技巧（第4.7节）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\tilde{X}$ | $X$的覆盖空间 | @sec:covr-lifting |
| $p^{-1}(x)$ | $p$在点$x$处的纤维 | @sec:covr-lifting |
| $\tilde{f}$ | 通过覆盖映射的提升映射$f$ | @sec:covr-lifting |
| $\tilde{x} \cdot [f]$ | 环路$f$从$\tilde{x}$出发的提升的终点 | @sec:covr-lifting |
| $H$ | 覆盖空间的子群 $p_* \pi_1(\tilde{X}, \tilde{x}_0)$ | @sec:covr-lifting |
| $\operatorname{Deck}(\tilde{X})$ | 覆盖空间的覆叠变换群 | @sec:covr-deck |
| $N(H)$ | $H$在$\pi_1(X, x_0)$中的正规化子 | @sec:covr-deck |
| $L(m, r)$ | 透镜空间，即$S^3$在$\mathbb{Z}/m$作用下的轨道空间 | @sec:covr-deck |
| $W$ | 夏威夷耳环 | @sec:covr-classification |
| $X_H$ | 属于子群$H$的覆盖空间 | @sec:covr-classification |
| $X_k$ | $k$个圆的 bouquet（花束） | @sec:covr-graphs |
| $\Sigma_H$ | 自由群的子群$H$的 Schreier 图 | @sec:covr-graphs |
| $\mathrm{Conf}_n$, $\mathrm{UConf}_n$ | 平面上$n$个互异点的有序组与无序组的空间 | @sec:covr-graphs |
| $B_n$, $P_n$ | $n$股辫群和纯辫群 | @sec:covr-graphs |

---
title: 本章小结
---

- 开球$B(\mathbf{a}, r)$是所有到$\mathbf{a}$的距离小于$r$的点的集合。如果一个集合对它的每一点都包含一个以该点为中心的球，则称它为开集。闭集是其补集为开集的集合（@def:open-set，@def:closed-set）。
- 开集的并集和有限个开集的交集仍是开集。闭集的交集和有限个闭集的并集仍是闭集（@prop:top-unions-intersections）。
- 内部$\operatorname{int} A$是包含在$A$中的最大开集，闭包$\overline{A}$是包含$A$的最小闭集，边界是$\partial A = \overline{A} \setminus \operatorname{int} A$（@prop:top-interior-closure）。
- 在$\mathbb{R}^n$中，序列收敛当且仅当每个坐标都收敛（@prop:coordinatewise-convergence）。一个集合是闭集当且仅当它包含其所有收敛序列的极限（@prop:top-closed-sequences），并且每个柯西序列都收敛（@prop:top-cauchy-complete）。
- $\mathbb{R}^n$中的每一个有界序列都有一个收敛的子序列（@thm:bolzano-weierstrass-rn）。若一个集合中每个序列都有一个在该集合内收敛的子序列，则称该集合为紧集，紧集正是闭且有界的集合（@thm:heine-borel）。
- 我们像在N1中那样，用范数定义极限与连续性。连续函数的和、积、商以及复合函数都是连续的（@prop:top-continuity-rules）。极限必须沿所有通向该点的路径都成立，而不仅是沿直线（@ex:top-limit-along-lines）。
- 连续映射下开集的原像仍是开集，闭集的情形也一样（@prop:top-preimages）。因此，像$\{g < c\}$这样的集合是开集，而连续函数$g$的等值集$\{g = c\}$是闭集。
- 在非空紧集上定义的连续函数必有最大值和最小值（@thm:extreme-value-rn），且是一致连续的（@thm:uniform-continuity-rn）。
- 如果一个集合中任意两点之间都有一条该集合内的路径相连，则称这个集合是路径连通的。每个凸集都具有这一性质，并且路径连通集上的连续函数会取到介于它的两个值之间的每个值（@prop:path-connected-ivt）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $B(\mathbf{a}, r)$ | 以$\mathbf{a}$为球心、半径为$r$的$\mathbb{R}^n$中的开球 | @sec:top-open-sets |
| $\overline{B}(\mathbf{a}, r)$ | 以$\mathbf{a}$为球心、半径为$r$的$\mathbb{R}^n$中的闭球 | @sec:top-open-sets |
| $\operatorname{int} A$ | $\mathbb{R}^n$中集合$A$的内部 | @sec:top-open-sets |
| $\overline{A}$ | $\mathbb{R}^n$中集合$A$的闭包 | @sec:top-open-sets |
| $\partial A$ | $\mathbb{R}^n$中集合$A$的边界 | @sec:top-open-sets |

---
title: 本章小结
---

- 一个集合$U$是开集，当它的每一点都是$U$内某个球的球心（@def:mtop-open-set）。每个开球都是开集，任意多个开集的并是开集，有限多个开集的交是开集（@thm:mtop-open-set-algebra）。在离散度量下，每个集合都是开集。
- 数列$x_n$收敛于$x$是指$d(x_n, x) \to 0$（@def:mtop-limit）。极限唯一，收敛数列有界。在$\ell^\infty$中，每个坐标都收敛并不推出数列收敛；在$B(X)$中，收敛就是一致收敛。
- 一个集合的补集是开集时，称它为闭集。它包含其收敛数列的极限（@thm:mtop-closed-sequential），当且仅当它是闭集；它包含其极限点，也当且仅当它是闭集。一个集合是否为闭集可能依赖于度量。
- $A$的内部是$A$内最大的开集，$\overline{A}$是$A$周围最小的闭集，且闭包是$A$中数列的极限组成的集合（@thm:mtop-closure-limits）。开球的闭包可能比闭球小。
- 一个集合的闭包是整个空间时，称它为稠密集；一个空间有可数的稠密集时，称它为可分空间。$\mathbb{R}^n$、$\ell^1$和$C[a, b]$都是可分空间，而$\ell^\infty$不是（@thm:mtop-linf-not-separable）。
- 两个度量有相同的开集时，称它们等价，这当且仅当它们有相同的收敛数列（@prop:mtop-equivalent-same-open）。可比的度量是等价的；度量$d$和$d/(1 + d)$等价，但未必可比。
- 一个集合在子空间$Y$中是开集，当且仅当它是$X$中某个开集在$Y$上的迹（@prop:mtop-relatively-open）。所以$[0, 1)$在$[0, 1]$中是开集，且$\mathbb{Z}$的每个子集在$\mathbb{Z}$中都是开集。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $x_n \to x$ | 数列 $x_n$ 在度量空间中收敛于 $x$，$d(x_n, x)$ 趋于 0 | @sec:mtop-convergence |
| $\operatorname{int} A$ | 度量空间中集合 $A$ 的内部，即位于 $A$ 内的球心构成的集合 | @sec:mtop-closure |
| $\overline{A}$ | 度量空间中一个集合 $A$ 的闭包，即到 $A$ 距离为 0 的所有点组成的集合 | @sec:mtop-closure |
| $\partial A$ | 度量空间中集合$A$的边界，即$A$的闭包去掉其内部 | @sec:mtop-closure |
| $B_Y(y, r)$ | 子空间$Y$中点$y$处半径为$r$的开球，即$X$中的球在$Y$上的迹 | @sec:mtop-subspaces |

---
title: 本章小结
---

- 在$\delta$-双曲空间中，三角形的每一边都位于另两边$\delta$以内（@def:hypg-hyperbolic）。树有$\delta = 0$，而$\mathbb{H}^2$有$\delta = \log(1 + \sqrt2)$（@prop:hypg-plane）。
- 对测地空间，四点的条件@eq:hypg-four-points说的是同一件事，只是常数不同（@prop:hypg-four-points）。
- 一条拟测地线始终靠近一条测地线（@thm:hypg-morse）。所以双曲性是拟等距不变量（@cor:hypg-invariant）。一条路径若在长度超过$8\delta$的各段上都是测地线，那么它就是拟测地线（@thm:hypg-local-geodesic）。
- 每个双曲群都有一个德恩呈现（@thm:hypg-dehn）。因此它是有限呈现的，其德恩函数至多是线性的，德恩算法可以解决它的词问题。对于一个曲面群，仅需一个关系式即可（@lem:hypg-surface-dehn）。
- 双曲群只有有限多个有限子群的共轭类（@thm:hypg-finite-subgroups），而无限双曲群含有无限阶元素（@prop:hypg-infinite-order）。
- 这样的元素$g$的幂构成一条拟测地线，且$\langle g \rangle$在$g$的中心化子中是指数有限的（@thm:hypg-centralizer）。所以$\mathbb{Z}^2$不是子群（@cor:hypg-no-plane）。
- 双曲群要么是有限群，要么有指数有限的子群$\mathbb{Z}$，要么包含秩为$2$的自由群（@thm:hypg-free-subgroup）。
- 边界是紧致且可度量的，拟等距给出边界间的同胚（@prop:hypg-boundary-compact，@thm:hypg-boundary-map）。曲面群的边界是圆周，自由群的边界是康托集（@ex:hypg-boundaries）。
- 对于较大的半径，Rips 复合体是合同的（@thm:hypg-rips）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $N_r(A)$ | 距离$A$至多为$r$的点 | @sec:hypg-slim |
| $(y \mid z)_o$ | $y$ 和 $z$ 在$o$处的格罗莫夫积 | @sec:hypg-slim |
| $E(g)$ | 所有满足$xg^mx^{-1} = g^n$（对某些整数$m, n$，它们不等于$0$）的$x$构成的群 | @sec:hypg-subgroups |
| $\partial X$, $\partial G$ | 双曲空间或双曲群的边界 | @sec:hypg-boundary |
| $P_r(Y)$ | 顶点集为$Y$的 Rips 复形 | @sec:hypg-common |

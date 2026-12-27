---
title: 本章小结
---

- 一个空间的分离是指一对不相交且非空的开集，它们的并集覆盖整个空间，而连通空间不存在这样的分离（@def:mcon-separation，@def:mcon-connected）。等价地，唯一既是开集又是闭集的集合是$\emptyset$和整个空间，或者每一个连续映射到$\{ 0, 1 \}$都是常值函数（@prop:mcon-two-values）。有理数集、具有两个点的离散空间和超度量空间都有分离（@ex:mcon-not-connected）。
- $\mathbb{R}$的连通子集是区间（@thm:mcon-intervals）。证明取一个分离中某集合的点$t$的上确界$[a, t]$。在连通空间中，每个连续实值函数取其两个值之间的所有值（@cor:mcon-ivt），而N1的中间值定理是情形$[a, b]$。
- 一个连续映射将连通集映为连通集（@thm:mcon-image），因此连通性是拓扑性质。具有公共点的连通集的并集仍是连通集（@prop:mcon-unions），且每个介于连通集与其闭包之间的集合也是连通集（@prop:mcon-closure）。这些工具表明，圆、$\mathbb{R}^n$和$\mathbb{R}^n$本身的球都是连通集。
- 一个点的成分是包含该点的所有连通集的并集（@def:mcon-component）。成分是闭的连通集，且它们构成空间的一个划分（@thm:mcon-components）。在完全不连通的空间中，成分是单个点（@def:mcon-totally-disconnected），例如$\mathbb{Q}$中的康托尔集和$\mathbb{Q}_p$（@ex:mcon-totally-disconnected）。
- ε链是一组有限点的列表，其步长小于 $\varepsilon$（@def:mcon-epsilon-chain）。在连通空间中，对于每个 $\varepsilon$（@prop:mcon-epsilon-chain），任意两点都可以通过一个 ε链连接。一个并查集森林可以计算有限集合的 ε-成分（@alg:mcon-epsilon-chains）。对于康托尔集，其数量随着 $\varepsilon$ 趋近于 $3^{-j}$ 时增长为 $2^j$。
- 一条路径是定义在$[0, 1]$（@def:mcon-path）上的连续映射，路径连通空间是指一个连通空间（@def:mcon-path-connected，@thm:mcon-path-connected）。拓扑正弦曲线是一个连通集，但它不是路径连通的（@prop:mcon-sine-curve）。$\mathbb{R}^n$的开连通子集中的任意两点之间存在折线路径（@thm:mcon-open-path-connected）。
- 割点是指其移除后使空间出现分离的点（@def:mcon-cut-point），而同胚映射保持割点及其移除后的连通分支数量（@prop:mcon-cut-points）。因此，$\mathbb{R}$ 和 $\mathbb{R}^2$ 不是同胚的（@ex:mcon-line-plane），圆与区间不互为同胚，字母 T、O 和 X 两两之间也不互为同胚（@ex:mcon-letters）。从一个连通空间到一个完全不连通空间的连续映射是常值映射（@prop:mcon-constant）。

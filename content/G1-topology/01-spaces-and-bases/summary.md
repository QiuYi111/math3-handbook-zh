---
title: 本章小结
---

- $X$上的拓扑是一族集合，即开集；它包含$\varnothing$和$X$，并且对任意并和有限交封闭（@def:tsp-topology）。度量空间的开集构成一个拓扑。离散拓扑、平凡拓扑、余有限拓扑、余可数拓扑和西尔宾斯基空间是其他例子，其中许多不是由任何度量产生的。
- 当集合的补集是开集时，这个集合称为闭集。闭包是包含该集合的最小闭集，内部是该集合中最大的开集，边界则是两者的差。一个点属于闭包，当且仅当它的每个开邻域都与该集合相交（@prop:tsp-closure-limit-points）。
- 闭包是一种库拉托夫斯基闭包算子，并且每一种这样的算子都恰好来自一个拓扑（@thm:tsp-closure-axioms）。对一个集合反复取闭包和补集，至多得到14个集合（@thm:tsp-fourteen）。
- 一个集合是开集，当且仅当它是其每个点的邻域。数列的极限不一定唯一，而在余可数拓扑中，数列不能用来确定闭包（@prop:tsp-cocountable-sequences）。
- 一个基生成一个拓扑，其开集是基元素的并（@thm:tsp-basis-criterion）。基可以用来比较拓扑（@prop:tsp-finer-bases）：Sorgenfrey 直线比$\mathbb{R}$严格更细。
- 有限拓扑由最小的开集$U_x$唯一确定。有一个程序数出六点集上共有 209 527 个拓扑（@alg:tsp-count）。
- 任意一族集合都可以作为某个拓扑的子基（@prop:tsp-subbasis-generates）。全序的开射线给出序拓扑，例如在$\mathbb{R}$上、在有序正方形上以及在$[0, \omega_1)$上的序拓扑。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{T}$ | $X$ 上的一个拓扑，即其开集构成的族 | @sec:tsp-axioms |
| $\overline{A}$ | 拓扑空间中集合$A$的闭包 | @sec:tsp-closed |
| $\operatorname{int} A$ | 拓扑空间中集合$A$的内部 | @sec:tsp-closed |
| $\partial A$ | 拓扑空间中集合$A$的边界 | @sec:tsp-closed |
| $\mathbb{R}_{\ell}$ | Sorgenfrey 直线，即以半开区间$[a, b)$为基的实数轴 | @sec:tsp-bases |

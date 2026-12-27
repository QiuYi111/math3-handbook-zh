---
title: 本章小结
---

- 完备性依赖于度量：$(0, 1)$和$\mathbb{R}$同胚，但只有$\mathbb{R}$是完备的（@prop:cplt-not-topological）。若一个空间存在相容的完备度量，就称它是完全可度量化的（@def:cplt-completely-metrizable）；此时它是贝尔空间（@cor:cplt-baire）。
- 完备度量空间的开子集是完全可度量化的，所用度量为$d(x, y) + |1/d(x, F) - 1/d(y, F)|$（@thm:cplt-open-subset）。完备可度量化空间的完全可度量化子空间正是它的$G_\delta$集（@thm:cplt-alexandrov，@thm:cplt-gdelta-converse）。所以无理数集是完全可度量化的，而$\mathbb{Q}$不是（@thm:cplt-irrationals，@prop:cplt-rationals）。
- 波兰空间是可分的完全可度量空间（@def:cplt-polish）。空间$\mathcal{N} = \mathbb{N}^{\mathbb{N}}$以柱集$N_s$作为由开闭集组成的基（@def:cplt-baire-sequence-space）。连分数使它同胚于无理数集（@thm:cplt-nn-irrationals），并且它连续地满射到每个非空波兰空间（@thm:cplt-polish-image）。
- 局部紧的豪斯多夫空间是贝尔空间（@thm:cplt-baire-lch），这可利用嵌套的紧闭包来证明（@lem:cplt-lch-closures）。因此，非空可数的局部紧豪斯多夫空间有孤立点（@prop:cplt-countable-lch）。
- 均匀结构是由对角线周围的均匀邻域构成的滤子，对取逆封闭，并对复合取半封闭（@def:cplt-uniform-space，@def:cplt-entourage）。度量和拓扑群都能给出均匀结构（@prop:cplt-metric-uniform，@prop:cplt-group-uniform）。柯西滤子对每个均匀邻域都含有小集；在度量空间中，用柯西滤子定义的完备性与用柯西序列定义的完备性等价（@def:cplt-cauchy-filter，@prop:cplt-metric-complete）。

## 记号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{N}$ | 序列的贝尔空间，即可数多个离散空间$\mathbb{N}$的乘积 | @sec:cplt-polish |
| $U[x]$ | 点$y$的集合，其中$(x, y)$属于均匀邻域$U$ | @sec:cplt-uniform |

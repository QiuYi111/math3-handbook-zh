---
title: 本章小结
---

- 集合的开覆盖是指并集包含该集合的一族开集。若每个开覆盖都有有限子覆盖，则称该集合是紧的（@def:cpt-compact）。有限集是紧的，而$(0, 1]$和$\mathbb{N}$在离散度量下不是紧的。紧集是闭且有界的（@prop:cpt-closed-bounded），紧集的闭子集是紧的（@prop:cpt-closed-subset），并且紧性不依赖于集合所在的空间（@prop:cpt-intrinsic）。
- 集合中的每个序列都有一个在该集合中收敛的子列时，就称该集合是序列紧的（@def:cpt-sequentially-compact）。$\mathbb{R}^m$中的闭有界子集具有这一性质（@prop:cpt-rm-sequential），并且每个序列紧空间都是完备的（@prop:cpt-sequential-complete）。
- 集合完全有界是指对每个$\varepsilon > 0$（@def:cpt-totally-bounded），它都有一个有限的$\varepsilon$-网。$\mathbb{R}^m$中的有界集都完全有界，而$\ell^2$的闭单位球不完全有界（@ex:cpt-l2-ball-not-tb）。贪心法@alg:cpt-greedy-net能为有限集找到至多含$N(A, \varepsilon/2)$个点的$\varepsilon$-网（@prop:cpt-greedy-net）。
- 每个序紧集的开覆盖都有一个勒贝格数（@thm:cpt-lebesgue-number）。有了它，度量空间中的集合是紧的，当且仅当它是序紧的，也当且仅当它是完备且完全有界的（@thm:cpt-sequential-equivalence）。在完备空间中，紧集就是闭的完全有界集（@cor:cpt-closed-totally-bounded），并且每个紧空间都是可分的（@prop:cpt-separable）。
- $\mathbb{R}^m$的子集是紧的，当且仅当它闭且有界（@thm:cpt-heine-borel），另有第二种证明用二分法。在$\ell^2$中，闭单位球是闭的、有界的，但不是紧的（@prop:cpt-l2-ball）；而希尔伯特立方体是紧的（@prop:cpt-hilbert-cube），因为对它的所有点同时来说，尾部都很小。
- 度量空间是紧的，当且仅当每个具有有限交性质的闭集族都有非空交集（@prop:cpt-fip）。因此，嵌套的非空紧集有公共点（@cor:cpt-nested-compact）。两个紧空间的积是紧的（@prop:cpt-product-two）。对角线论证表明，具有度量@eq:cpt-product-metric的可数个紧空间的积是紧的（@thm:cpt-countable-product）。
- 康托集$C$是反复去掉开中间三分之一后，从$[0, 1]$中剩下的部分（@def:cpt-cantor-set）。它的点就是三进制数字只有 0 和 2 的数（@prop:cpt-cantor-digits）。它是紧的，没有孤立点，不含任何区间，并且是不可数的（@thm:cpt-cantor-set）。它的盒维数是$\log 2 / \log 3$。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $N(A, \varepsilon)$ | 覆盖数，即$A$的$\varepsilon$-网（网中的点取自$A$）的最小基数 | @sec:cpt-totally-bounded |
| $H$ | 希尔伯特立方体，满足$0 \le x_n \le 1/n$的序列$x$，配有$\ell^2$的度量 | @sec:cpt-heine-borel |
| $C$ | 康托集，[0, 1] 中三进制数字只有 0 和 2 的点 | @sec:cpt-cantor-set |

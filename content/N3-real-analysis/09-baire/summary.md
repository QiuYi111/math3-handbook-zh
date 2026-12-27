---
title: 本章小结
---

- 若一个集合的闭包内部为空，则称它无处稠密（@def:baire-nowhere-dense）；若它是可数个无处稠密集的并，则称它贫集（@def:baire-meagre）；若它的补集是贫集，则称它剩余集（@def:baire-residual）。剩余集包含可数个稠密开集的交（@prop:baire-residual-dense-open）。康托尔集是无处稠密的，且$\mathbb{Q}$在$\mathbb{R}$中是贫集（@ex:baire-nowhere-dense，@ex:baire-meagre）。可数个开集的交是$G_\delta$集，可数个闭集的并是$F_\sigma$集（@def:baire-g-delta，@def:baire-f-sigma）。
- 在完备度量空间中，可数个稠密开集的交是稠密的（@thm:baire-category）。证明在每个开集内取一个闭球，这些闭球层层嵌套，再用康托尔交集定理。因此，剩余集是稠密的，没有非空开集是贫集，而且可数个闭集的覆盖中必有一个成员内部非空（@cor:baire-category）。具有这一性质的空间称为贝尔空间（@def:baire-space）。
- 非空的完备度量空间若无孤立点，则不可数（@prop:baire-perfect-uncountable）。集合$\mathbb{Q}$不是$G_\delta$集（@prop:baire-rationals）。任意映射的连续点构成一个$G_\delta$集（@thm:baire-continuity-points），因此没有函数恰好在有理数上连续（@cor:baire-no-rational-continuity）；而托马函数恰好在无理数上连续。
- 魏尔斯特拉斯函数$\sum a^k \cos(b^k \pi x)$是连续的，并且当$b$为奇数且$ab > 1 + \tfrac{3\pi}{2}$（@def:baire-weierstrass-function，@prop:baire-weierstrass-function）时，它在任何点都没有有限导数。在$C[0, 1]$中，在某个点差商有界的函数构成内部为空的闭集，因此处处不可导的函数构成剩余集（@thm:baire-nowhere-differentiable）。一个程序计算在尺度$2^{-k}$（@alg:baire-difference-quotients）上的最大差商。
- 连续函数的逐点极限是第一类拜尔函数（@def:baire-class-one）。在完备空间上，它在稠密的$G_\delta$集中的点处连续（@thm:baire-class-one）。导数是这样的极限，因此它在稠密的$G_\delta$集中的点处连续（@cor:baire-derivative），而狄利克雷函数不是导数。
- 在完备空间上，若一族连续函数在每一点有界，则它们在某个球上有界（@prop:baire-osgood）。对于巴拿赫空间上的有界线性映射，逐点有界可推出范数有界；若范数无界，则存在一个剩余集，其中的点上取值无界（@thm:baire-uniform-boundedness）。傅里叶级数部分和在一点的范数按$\log n$增长（@prop:baire-lebesgue-constants），因此存在连续函数，其傅里叶级数在$0$处发散（@cor:baire-fourier-divergence）。

---
title: 本章小结
---

- 对应$\lambda$的广义特征向量会被$T - \lambda$的某次幂变成零。$(T - \lambda)^k$的核随$k$增大而增大，并在$k = n$或之前停止，因此广义特征空间是$G_\lambda = \ker (T - \lambda)^n$（@lem:jor-kernel-chain）。它在$T$下不变，且$T$在其上只有特征值$\lambda$（@prop:jor-generalized-invariant）。
- 若$\chi_T$分裂，则$V$是广义特征空间的直和，且$\dim G_\lambda$是$\lambda$（@thm:jor-decomposition）的代数重数。这是第五章带有线性因子的主分解。
- 幂零算子有一组链基$N^{k-1} v, \dots, Nv, v$（@thm:jor-nilpotent-structure）。在点图中，第$k$行有$r_{k-1} - r_k$个点，其中$r_k = \operatorname{rank} N^k$（@prop:jor-dot-rows）。所以，各次幂的秩决定了链的长度。
- 每个特征多项式可分解的算子都有若尔当基，其矩阵是若干若尔当块的和 $J_k(\lambda) = \lambda I + N_k$（@thm:jor-existence）。$\lambda$的块数为其几何重数，最大的块是$x - \lambda$在$m_T$中的指数。
- 若尔当标准形除块的顺序外唯一：块$J_k(\lambda)$的个数为$r_{k-1} - 2r_k + r_{k+1}$，其中$r_k = \operatorname{rank}(T - \lambda)^k$（@thm:jor-uniqueness）。特征多项式可完全分解的两个矩阵相似，当且仅当这些秩相同（@thm:jor-similarity）。
- 若尔当标准形不具有连续性：$N_n + \varepsilon E$的$n$个不同特征值的大小为$|\varepsilon|^{1/n}$（@prop:jor-perturbation）。因此程序用精确算术计算它，数值计算则用舒尔形式。
- 块的幂和指数有闭式公式：$J_k(\lambda)^m$的元素为$\binom{m}{j} \lambda^{m-j}$，$e^{t J_k(\lambda)}$的元素为$t^j e^{\lambda t}/j!$（@prop:jor-power，@thm:jor-exp-block）。对每个$A$，方程组$x' = Ax$稳定当且仅当每个特征值的实部为负（@cor:jor-stability）。
- 一个实矩阵有实若尔当形：实特征值对应块$J_k(\lambda)$，每一对共轭复数$a \pm bi$各对应一个块$C_k(a, b)$（@thm:jor-real）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $G_\lambda(T)$ | $T$ 关于特征值$\lambda$的广义特征空间 | @sec:jor-generalized |
| $J_k(\lambda)$ | 大小为$k$、特征值为$\lambda$的 Jordan 分块 | @sec:jor-existence |
| $C_k(a, b)$ | 实 Jordan 块，包含$k$个对角块，对应复数对$a \pm bi$ | @sec:jor-functions |

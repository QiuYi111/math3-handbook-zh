---
title: 本章小结
---

- 若$T$保持有限测度，则$A$中几乎每个点都无穷多次返回到$A$（@thm:prc-poincare）。在紧度量空间中，几乎每个点都是回复的（@cor:prc-recurrent-points）。
- 诱导变换$T_A$保持$\mu_A$（@prop:prc-induced）。函数$r_A$在$A$上的积分等于曾进入$A$的点的集合的测度，因此在遍历系统中平均返回时间是$1/\mu(A)$（@thm:prc-kac）。
- 一个无原子的遍历系统对每个高度都有罗克林塔，除了一个小集合（@thm:prc-rokhlin）。
- 存在$n \le 1/\mu(A)$，使$A$与某个$T^{-n}A$的交具有正测度（@prop:prc-soon）。所有满足$\mu(A \cap T^{-n}A) > 0$的$n$构成相对稠密集（@thm:prc-difference）。
- 紧度量空间上的连续映射存在一些点，它们在时刻$n, 2n, \dots, kn$接近各自的出发位置（@thm:prc-multiple-recurrence）。这给出了范德瓦尔登定理（@thm:prc-vdw）。
- 一个保持σ-有限测度的映射可分解为保守部分和耗散部分（@thm:prc-hopf）。
- 返回时间的规律以及数值$W(r, k)$可以计算（@alg:prc-returns，@alg:prc-vdw）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $r_A$ | 返回到集合$A$的时间 | @sec:prc-return |
| $T_A$ | $T$在$A$上诱导的变换 | @sec:prc-return |
| $\mu_A$ | $\mu$在$A$上的测度，除以$\mu(A)$ | @sec:prc-return |
| $R_A$ | $A$中某个具有正测度的部分回到$A$的时刻集合 | @sec:prc-return-bounds |
| $W(r, k)$ | $r$种颜色、每段$k$项的范德瓦尔登数 | @sec:prc-vdw |

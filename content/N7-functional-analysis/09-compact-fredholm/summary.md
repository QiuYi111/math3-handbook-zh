---
title: 本章小结
---

- 秩为有限的核的积分方程是一个线性方程组（@alg:fred-degenerate）。它有唯一解，除非$\det(I - \lambda B) = 0$（@sec:fred-examples）。
- 有限秩算子是紧算子（@def:fred-finite-rank）。紧算子构成一个闭的双边理想（@prop:fred-ideal），且将弱收敛序列映射为范数收敛序列（@prop:fred-weak-to-norm）。$V$、$K$和$A$是紧算子，而$S$和$M$不是。在希尔伯特空间中，每一个紧算子都是有限秩算子的极限（@prop:fred-finite-rank-limit）。
- $T$是紧算子，当且仅当$T'$是紧算子（@thm:fred-schauder）。
- 对于紧算子$T$和$z \ne 0$，$z - T$的核有限维，值域是闭的（@thm:fred-riesz），并且它的各次幂的核与值域的链最终停止（@prop:fred-chains）。
- $z - T$是单射当且仅当它是满射，并且$\dim \ker(z - T) = \dim \ker(z - T')$（@thm:fred-alternative）。$(z - T) x = y$可解当且仅当对每个满足$T' f = z f$的$f$，都有$f(y) = 0$（@prop:fred-solvability）。Nyström 方法用数值方法求解这些方程（@alg:fred-nystrom）。
- 紧算子的谱是可数的，其非零点是特征值，对应的特征子空间维数有限，且$0$是其唯一的可能极限点（@thm:fred-spectrum）。$\sigma(A) = \{0, \frac13\}$（@prop:fred-kernel-xy），$\sigma(V) = \{0\}$，以及$K$的特征值是$1/(n^2 \pi^2)$。
- Fredholm 算子有一个有限维的核和一个有限维的余核（@def:fred-operator），它的指标是两者的维数之差（@def:fred-index）。$\operatorname{ind} S = -1$（@prop:fred-shift-index）。乘积的指标等于各因子的指标之和（@prop:fred-index-product）。小扰动和紧扰动都不改变指标（@prop:fred-open，@thm:fred-index-stable）。
- 从紧凸集到自身的连续映射必有不动点（@thm:fred-schauder-fixed-point）。这给出了佩亚诺定理（@cor:fred-peano）以及非线性积分方程的解（@cor:fred-nonlinear）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{coker} F$ | $F \in B(X, Y)$ 的上核 $Y / \operatorname{ran} F$ | @sec:fred-index |
| $\operatorname{ind} F$ | Fredholm 算子$F$的指标 | @sec:fred-index |

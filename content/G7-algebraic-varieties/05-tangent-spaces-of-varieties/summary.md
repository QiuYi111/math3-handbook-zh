---
title: 本章小结
---

- 切空间$T_pX$是所有被方程组$I(X)$中所有方程的线性部分在$p$处消去的向量组成的集合（@def:tspc-tangent）。仅以$X$为零集的那些多项式是不够的（@pit:tspc-generators）。
- $T_pX$是$\mathfrak{m}_p/\mathfrak{m}_p^2$的对偶空间，也是$p$处导子的空间，所以它不依赖于嵌入（@thm:tspc-cotangent）。总有$\dim T_pX \ge \dim_p X$。
- 一个态射具有一个微分$d_p\varphi$，由雅可比矩阵给出，满足链式法则（@prop:tspc-chain）。纤维的切空间位于其核中，且可能更小（@prop:tspc-fibre）。
- 若$\dim T_pX = \dim_p X$，则称该点光滑。此时它位于一个分支上（@prop:tspc-one-component）。在任意特征下，光滑点构成开稠密集（@thm:tspc-smooth-dense）。
- 在光滑点$r$处，局部参数给出每个函数的泰勒级数（@prop:tspc-power-series）。横截相交是光滑的，维数为预期维数（@prop:tspc-transversal）。
- 在$\mathbb{P}^n$中，形式的导数定义了射影切空间（@def:tspc-projective）。如果特征整除次数，则导数的公共零点不一定位于超曲面上（@pit:tspc-euler）。
- 光滑射影簇的一般超平面截面是光滑的（@thm:tspc-bertini）。次数为$d \ge 2$的奇异形式构成所有形式空间中的一个超曲面（@prop:tspc-general-hypersurface）。
- 若特征不为$2$，二次曲线矩阵$A$的对偶矩阵是$A^{-1}$（@prop:tspc-dual-conic）。在特征$2$时，光滑二次曲线的所有切线经过同一点。
- 在特征$0$时，从光滑簇出发的支配态射的一般纤维是光滑的（@thm:tspc-generic-smooth）。在特征$p$时，这一结论不成立（@ex:tspc-cusp-family）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $T_pX$ | 兰兰在点$p$处的切空间，对应$X$ | @sec:tspc-tangent |
| $\dim_p X$ | 兰兰经过点$p$的连通分量的最大维数，对应$X$ | @sec:tspc-tangent |
| $d_p\varphi$ | 兰兰在点$p$处映射$\varphi$的微分 | @sec:tspc-differential |
| $\operatorname{Sing} X$ | $X$的奇点集合 | @sec:tspc-smooth |
| $T(f)$ | 函数$f$在局部参数下的泰勒级数 | @sec:tspc-parameters |
| $\mathbb{T}_pX$ | 兰兰在点$p$处的射影切空间，对应$X \subseteq \mathbb{P}^n$ | @sec:tspc-bertini |
| $\check{\mathbb{P}}^n$ | 对偶射影空间，即$\mathbb{P}^n$的超平面构成的空间 | @sec:tspc-bertini |
| $X^*$ | $X$的对偶簇 | @sec:tspc-dual |

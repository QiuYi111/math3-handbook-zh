---
title: 本章小结
---

- 交点数$i_p(F, G)$是平面在$p$处的局部环对$F$和$G$（@def:bzt-number）的商空间的维数。当没有公共分支经过$p$（@prop:bzt-finite）时，该交点数是有限的。
- 它由七条规则决定，这些规则是一个算法（@thm:bzt-rules，@alg:bzt-number）。
- 在$F$的光滑点处，它是$G$的阶（@prop:bzt-order）。一般地，$i_p(F, G) \ge m_p(F)\,m_p(G)$，等号成立当且仅当没有公切线（@prop:bzt-multiplicities）。
- 两条次数分别为$d$和$e$且没有公共分支的曲线满足$\sum_p i_p(F, G) = de$（@thm:bzt-bezout）。结果式汇集了过同一点的所有直线上的数值（@prop:bzt-resultant）。
- 光滑曲线是不可约的（@cor:bzt-smooth-irreducible）。次数为$d$的不可约曲线满足$\sum_p \frac{1}{2}m_p(m_p - 1) \le \frac{1}{2}(d - 1)(d - 2)$（@prop:bzt-singular-bound）。
- 在特征 $0$下，一个次数为 $d \ge 2$的光滑曲线有 $3d(d - 2)$个屈点，计重数（@cor:bzt-flexes）。
- 一个形式$H$等于$AF + BG$，当且仅当在$F$和$G$的每个公共点处，它都属于这两个形式的理想（@thm:bzt-noether）。对于$F$的光滑点，这化为数值不等式（@cor:bzt-noether-smooth）。
- 如果两个三次曲线在九个不同的点相交，那么经过其中八个点的每一个三次曲线也必经过第九个点（@thm:bzt-cayley-bacharach）。
- 希尔伯特多项式$P_X$的次数为$\dim X$，首项系数为$\deg X/(\dim X)!$（@prop:bzt-hilbert-dimension，@def:bzt-degree）。
- 一种次数为$e$的代数形式，若在不可约$X$上不$0$，则将其割成若干成分，这些成分的次数（含重数）之和为$e \cdot \deg X$（@thm:bzt-hypersurface）。一个一般线性截面的维数为$0$时，有$\deg X$个点（@prop:bzt-linear-section）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $(F, G)_p$ | $F$与$G$在平面局部环$\mathcal{O}_p$中的理想 | @sec:bzt-number |
| $i_p(F, G)$, $i_p(f, g)$ | 在$p$处的交数 | @sec:bzt-number |
| $S_m$, $A_m$ | $S$和$S/(F, G)$的次数为$m$的部分 | @sec:bzt-theorem |
| $\operatorname{Res}_y(F, G)$ | 关于$y$的余式 | @sec:bzt-theorem |
| $P_X$ | $X$的希尔伯特多项式 | @sec:bzt-degree |
| $\deg X$ | $X$的次数 | @sec:bzt-degree |
| $M(-a)$ | 有格的模 $M$ 其次数由 $a$ 移动 | @sec:bzt-degree |
| $i_Z(X, F)$ | $X \cap V(F)$的分支$Z$的重数 | @sec:bzt-degree |

---
title: 本章小结
---

- 一个度量空间的压缩映射会把所有距离都缩小$L < 1$倍（@def:cmap-contraction）。在非空完备度量空间上，它恰好有一个不动点，从任一点出发的迭代都收敛到该点，先验界@eq:cmap-apriori给出了收敛速度（@thm:cmap-banach）。后验界$d(x, p) \le d(x, f(x))/(1 - L)$给出了停止判据（@prop:cmap-a-posteriori）。若空间不完备，或者只满足$d(f(x), f(y)) < d(x, y)$，不动点可能不存在（@ex:cmap-no-fixed-point）。
- 在巴拿赫空间中，当$\sum \lVert T^k \rVert < \infty$时，$I - T$有逆$\sum T^k$，特别地，当$\lVert T \rVert < 1$时也是如此（@prop:cmap-neumann）。具有有界逆的算子构成一个开集（@cor:cmap-invertible-open）。雅可比迭代法把严格对角占优系统的解作为压缩映射的不动点来求解（@ex:cmap-jacobi）。
- Fredholm 与 Volterra 积分方程是$C[a, b]$中的不动点问题（@def:cmap-integral-equation）。具有小$\lambda$的 Fredholm 方程有唯一解；Volterra 方程对每个$\lambda$都有唯一解，因为其算子幂的衰减如同$M^n (t - a)^n/n!$（@thm:cmap-volterra）。
- 初值问题$y' = f(t, y)$、$y(a) = y_0$对应积分方程@eq:cmap-ivp-integral。在加权范数$\max_t e^{-K(t - a)} |y(t)|$（其中$K = 2L$）下，皮卡算子是一个收缩映射，收缩常数为$\tfrac12$（@def:cmap-weighted-norm）。因此，关于$y$的利普希茨条件保证在整个区间上恰有一个解（@thm:cmap-picard-lindelof），局部利普希茨条件则保证在短区间上有一个解（@thm:cmap-picard-local）。在网格上，用梯形法则进行的迭代由后验界停止（@alg:cmap-picard）。
- 具有同一收缩常数的收缩映射族，其不动点连续依赖于参数（@prop:cmap-parameter）。两个初值问题的解之差至多为$(|y_0 - z_0| + \varepsilon (t - a)) e^{L(t - a)}$（@thm:cmap-dependence）。
- 豪斯多夫距离使度量空间的全体非空紧致子集构成度量空间（@def:cmap-hausdorff-distance、@prop:cmap-hausdorff-metric），当原空间完备时它也是完备的（@thm:cmap-hausdorff-complete）。迭代函数系统的哈钦森算子是该空间上的压缩映射（@def:cmap-ifs、@thm:cmap-hutchinson），其不动点是吸引子（@def:cmap-attractor）。康托尔集、谢尔宾斯基三角形和巴恩斯利蕨都是吸引子。混沌游戏和像素集合的迭代可以画出它们（@alg:cmap-chaos-game、@alg:cmap-set-iteration）。
- 在紧空间中，对$x \ne y$满足$d(f(x), f(y)) < d(x, y)$就足以保证不动点唯一（@prop:cmap-edelstein），尽管迭代可能收敛很慢（@ex:cmap-sine）。每个把$\mathbb{R}^n$的闭球连续映射到自身的映射都有一个不动点（@thm:cmap-brouwer），但证明并不能把它算出来。

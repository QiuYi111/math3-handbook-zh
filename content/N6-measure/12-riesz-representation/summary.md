---
title: 本章小结
---

- $X$是一个局部紧致的豪斯多夫空间。在$X$上的雷东测度（Radon measure）是有限于紧集的贝尔测度，对所有贝尔集外正则，对开集内正则（@def:rmk-radon）。
- $C_c(X)$是具有紧支集的连续函数的空间（@def:rmk-cc）。在紧集$K$与开集$U \supseteq K$之间存在函数$K \prec f \prec U$，有限开覆盖$K$携带划分单位（@thm:rmk-urysohn-lch，@prop:rmk-partition-unity）。
- 在$C_c(X)$上的正线性泛函对非负函数取非负值（@def:rmk-positive-functional）。它在支撑集固定于某一紧集的函数上是有界的（@eq:rmk-bound）。
- 每一个正线性泛函都恰好是针对一个Radon测度的积分，具有$\mu(U) = \sup \{\Lambda f : f \prec U\}$和$\mu(K) = \inf \{\Lambda f : K \prec f\}$（@thm:rmk-riesz，@eq:rmk-formulas）。@alg:rmk-measure利用这些公式求出区间的测度。
- 如果每个开集都是$\sigma$-紧的（如$\mathbb{R}^n$所示），那么每个在紧集上有限的博雷尔测度都是拉东测度，并且在所有博雷尔集上内正则（@thm:rmk-regular）。对拉东测度而言，对$1 \le p < \infty$，$C_c(X)$在$L^p(\mu)$中稠密（@thm:rmk-cc-dense）；并且博雷尔函数在小测度集上改变取值后是连续的（@prop:rmk-lusin）。
- $C_0(X)$上的有界线性泛函是关于带符号拉东测度的积分，且$\lVert \Lambda \rVert = |\nu|(X)$（@thm:rmk-dual）。当对所有有界连续函数的积分收敛时，有限测度弱收敛（@def:rmk-weak-convergence），黎曼和亦然（@prop:rmk-riemann-sums）。
- 局部紧群上的哈尔测度是在左平移下不变的拉东测度。它存在，并且除一个常数因子外唯一（@thm:rmk-haar）。例子包括$m_n$、$\mathbb{T}$上的弧长、$(0, \infty)$上的$dx/x$，以及$\mathrm{GL}_n(\mathbb{R})$上的$|\det X|^{-n} \, dX$（@prop:rmk-haar-examples）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $C_c(X)$ | $X$ 上具有紧支集的连续函数空间 | @sec:rmk-cc |
| $K \prec f$, $f \prec U$ | $f \in C_c(X)$, $0 \le f \le 1$和$f = 1$在$K$，或$\operatorname{supp} f \subseteq U$ | @sec:rmk-cc |
| $\Lambda$ | 在$C_c(X)$上的正线性泛函，或在$C_0(X)$上的有界线性泛函 | @sec:rmk-functionals |
| $\lVert f \rVert_X$ | $f$ 在 $X$ 上的统一范数 | @sec:rmk-functionals |
| $C_0(X)$ | 在$X$上连续且在无穷远处趋于零的函数空间 | @sec:rmk-dual |
| $\mathbb{T}$ | 复数模为1的圆群 | @sec:rmk-haar |
| $\mathrm{GL}_n(\mathbb{R})$ | 可逆的实$n$×$n$矩阵，一般线性群 | @sec:rmk-haar |

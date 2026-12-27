---
title: 本章小结
---

- 一个集合的测度为零，当且仅当它能被可数多个总长度任意小的开区间覆盖（@def:leb-measure-zero）。可数个这样的集合的并集仍具有测度零（@prop:leb-countable-union），因此可数集合的测度为零，康托尔集也具有测度零（@ex:leb-cantor-null）。由紧致性可知，一个区间$[a, b]$的测度不为零（@thm:leb-interval-not-null）。
- 振荡 $\omega_f(x)$ 是 $f$ 在 $x$（@def:leb-oscillation）附近小区间上的振荡的极限。它在连续点（@prop:leb-oscillation-continuity）处恰好等于 $0$，且其值至少为 $\varepsilon$ 的集合 $D_\varepsilon$ 是闭集（@prop:leb-oscillation-closed）。
- 勒贝格准则：定义在$[a, b]$上的有界函数黎曼可积，当且仅当其不连续点集的测度为零（@thm:leb-criterion）。等价地，振幅至少为$\varepsilon$的小区间总长度趋于$0$（@prop:leb-bad-length，@alg:leb-bad-intervals）。
- 可积函数的和、积、绝对值以及连续函数的组合都是可积的（@prop:leb-compositions）。单调函数和托马斯函数都是可积的。胖康托集是闭集，不包含任何区间，且测度不为零，因此其指示函数不可积（@prop:leb-fat-cantor）。沃尔泰拉函数的有界导数不可积（@rem:leb-volterra）。
- 当一个性质仅在测度为零的集合上不成立时，称该性质几乎处处成立（@def:leb-almost-everywhere）。一个几乎处处等于$0$的可积函数，其积分等于$0$（@prop:leb-ae-zero-integral）。区间上的阶梯函数（@def:leb-step-function）和黎曼可积函数，对于距离$d_1(f, g) = \int |f - g|$而言不构成完备空间（@prop:leb-l1-not-complete）。
- 若步函数递减序列几乎处处收敛于$0$，则其积分趋于$0$；若递增序列的积分有界，则它几乎处处收敛（@thm:leb-monotone-lemmas）。它们的极限称为上函数（@def:leb-upper-function），上函数的积分是良定义的（@thm:leb-well-defined）。上函数的差称为勒贝格可积函数，其积分称为勒贝格积分（@def:leb-integrable，@def:leb-integral）。
- 每个黎曼可积函数都是勒贝格可积的，且积分值相同（@thm:leb-riemann-agree）。新积分还能处理$[0, 1]$上的$x^{-1/2}$，其积分为$2$（@ex:leb-unbounded），也能处理胖康托集的指示函数，其积分为$\frac12$。
- 针对N6：单调收敛定理（@thm:leb-monotone-convergence）和控制收敛定理（@thm:leb-dominated-convergence），以及$L^1$的完备性，即阶梯函数的完备化（@thm:leb-l1-complete）。一个集合的勒贝格测度是其指示函数的积分。

---
title: 本章小结
---

- 韦尔斯特拉斯形式的非奇异三次曲线上的点，以无穷远点$O$为零元，构成一个阿贝尔群$E(K)$；且$P + Q$是$P * Q$的反射（@def:glaw-group，@thm:glaw-group-law）。在$y^2 = x^3 + 1$上，它是$\mathbb{Z}/6\mathbb{Z}$（@prop:glaw-e1-z6）。
- 斜率$\lambda$给出短式中的$x_3 = \lambda^2 - x_1 - x_2$和$y_3 = \lambda(x_1 - x_3) - y_1$（@eq:glaw-short-add、@prop:glaw-formulas、@alg:glaw-add）。
- 结合性基于凯莱-巴赫拉定理：一条三次曲线经过两个三次曲线相交的九个点中的八个时，也必经过第九个点（@thm:glaw-cayley-bacharach）。
- 魏尔斯特拉斯方程有量$b_i$、$c_4$、$c_6$，以及满足$1728\Delta = c_4^3 - c_6^2$的判别式；它非奇异恰好当$\Delta \neq 0$（@def:glaw-discriminant，@thm:glaw-nonsingular-delta，@alg:glaw-invariants）。
- 可容许变换把$c_4$乘以$u^{-4}$，把$\Delta$乘以$u^{-12}$，所以$j = c_4^3/\Delta$不变（@prop:glaw-delta-scale）。在代数闭域上，$j$分类曲线（@thm:glaw-j-classifies），但在$\mathbb{Q}$上，扭变互不相同（@ex:glaw-twists-j-zero）。
- 具有有理拐点的三次曲线有魏尔斯特拉斯形式（@thm:glaw-cubic-to-weierstrass），且$u^3 + v^3 = k$变为$y^2 = x^3 - 432k^2$（@prop:glaw-fermat-cubic）。
- 群 $E(\mathbb{R})$是一个或两个圆（@prop:glaw-real-components），而 $E(\mathbb{C})$是一个环面。在 $\mathbb{F}_5$上，曲线 $y^2 = x^3 + x + 1$有一个9点的循环群（@prop:glaw-f5-cyclic）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $E(K)$ | 椭圆曲线在域$K$上的点群，以无穷远点为零元 | @sec:glaw-group |
| $a_1$ | 魏尔斯特拉斯方程的系数$a_1, a_2, a_3, a_4, a_6$ | @sec:glaw-formulas |
| $b_2$ | 魏尔斯特拉斯方程的量$b_2, b_4, b_6, b_8$ | @sec:glaw-weierstrass |
| $c_4$ | 魏尔斯特拉斯方程的量$c_4, c_6$ | @sec:glaw-weierstrass |
| $\Delta$ | 魏尔斯特拉斯方程的判别式，是$a_1, \dots, a_6$的多项式 | @sec:glaw-weierstrass |
| $j$ | 魏尔斯特拉斯方程的 j-不变量$c_4^3/\Delta$ | @sec:glaw-j-invariant |

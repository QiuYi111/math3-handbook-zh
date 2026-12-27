---
title: 本章小结
---

- 在每个点附近，非常数全纯映射都形如$z \mapsto z^{e_p}$。紧致目标上各点的重数之和等于次数，且次数在复合下相乘。最简有理函数的次数为$\max(\deg p, \deg q)$；具有一个单极点的函数使曲面成为$\mathbb{P}^1$（@def:brc-multiplicity，@thm:brc-degree，@prop:brc-rational-degree，@cor:brc-simple-pole）。
- 分支覆盖在有限分支点集之外是覆盖映射。它的单值化置换一个纤维，分支点周围的循环型列出该点上方的纤维点的重数。围绕$\mathbb{P}^1$的全部分支点的局部单值化的乘积为$1$，并且它们生成一个传递群（@prop:brc-covering-off-branch，@def:brc-monodromy，@prop:brc-monodromy-product，@alg:brc-monodromy）。
- 黎曼-赫尔维茨公式$2g - 2 = n (2h - 2) + \sum_p (e_p - 1)$可由提升后的三角剖分推出。它使具有$\deg h = N$的$y^2 = h(x)$的亏格为$\lceil N/2 \rceil - 1$（@thm:brc-riemann-hurwitz，@prop:brc-hyperelliptic-genus，@alg:brc-genus）。
- 一个不可约的$F(x, y) = 0$定义了一个紧致黎曼面。通过在良好点上的延拓以及奇点处满足$t^k = x - s$的坐标图$t$，$x$和$y$在该曲面上是亚纯函数。次数为$d$的光滑平面曲线是连通的，其亏格为$(d - 1)(d - 2)/2$（@thm:brc-algebraic-function，@eq:brc-puiseux，@prop:brc-plane-curve-genus）。
- $\pi_1(\mathbb{P}^1 \setminus B)$在$n$点上的每个传递作用都是一个次数为$n$的唯一分支覆盖的单值化（@thm:brc-existence）。
- 一个有限的自同构群$G$具有循环稳定子群，$X / G$是一个黎曼面，且$2g - 2 = |G| (2h - 2 + \sum_i (1 - 1/m_i))$。对于$g \ge 2$，这得到$|G| \le 84 (g - 1)$，由克莱因四次曲面实现，具有$168$个自同构（@lem:brc-stabilizer-cyclic，@thm:brc-quotient，@thm:brc-hurwitz-bound，@prop:brc-klein-automorphisms）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $e_p$ | 全纯映射在 $p$ 处的重数 | @sec:brc-degree |
| $\deg(f)$ | 非常数全纯映射的紧致曲面的次数 | @sec:brc-degree |
| $\rho$ | 分支覆盖的单值化表示 | @sec:brc-coverings |
| $\sigma_i$ | 分支点周围的局部单值化 $b_i$ | @sec:brc-coverings |
| $X/G$ | 群 $G$ 作用在 $X$ 上的轨道空间 | @sec:brc-quotients |
| $G_x$ | 点 $x$ 的稳定子，即满足 $g \cdot x = x$ 的元素 $g$ | @sec:brc-quotients |
| $m_i$ | $X \to X / G$在分支点$y_i$上方的稳定子的阶 | @sec:brc-quotients |

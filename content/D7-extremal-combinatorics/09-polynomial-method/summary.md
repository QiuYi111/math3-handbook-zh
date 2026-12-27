---
title: 本章小结
---

- 帽集是$\mathbb{F}_3^n$中不含直线的集合。当$n \le 6$时，最大的大小$c(n)$是$2, 4, 9, 20, 45, 112$。我们证明了前四个（@prop:capm-small-caps，@prop:capm-twenty，@exr:capm-dimension-four）。
- 若多项式在某个最高次单项式上的系数非零，则它在任何每边都大于相应指数的网格上都不会恒为0（@thm:capm-nullstellensatz）。该系数是网格上各值的加权和。
- 如果$\mathbb{R}^n$中的超平面覆盖了立方体的所有顶点，恰好只漏掉一个，那么超平面至少有$n$个（@thm:capm-cube-cover）。
- $\mathbb{F}_p$上的多项式若不含常数项、且次数之和小于变量个数，则有非零公共零点（@thm:capm-chevalley）。因此，平均度大于4且最大度不超过5的图一定有3-正则子图（@thm:capm-regular-subgraph）。
- 只在$A \times A \times A$的对角线上非零的函数，其切片秩为$\lvert A \rvert$（@lem:capm-diagonal）。低次多项式是少数切片之和（@lem:capm-low-degree）。
- 所以对每个帽集$A \subseteq \mathbb{F}_3^n$，有$\lvert A \rvert \le 3M(n) \le 3 \cdot 2.7552^n$（@thm:capm-ellenberg-gijswijt）。
- $[n]$的一个子集族若不含三瓣向日葵，则至多有$3(n+1) \big( \frac{3}{2^{2/3}} \big)^n$个成员（@thm:capm-naslund-sawin）。底数为$1.8898\ldots$
- 帽集的乘积仍是帽集（@prop:capm-product）。因此速率$c(n)^{1/n}$有极限$\gamma$，且满足$c(n) \le \gamma^n \le 2.7552^n$（@cor:capm-limit）。取若干乘积的并集可得$\gamma \ge 2.2099$（@ex:capm-dimension-150）。已发表的最佳下界是$2.2202$。
- 三色列表也满足同样的上界（@prop:capm-three-colors），而且那里的底数$2.7551\ldots$是精确的（@rem:capm-sharp）。所以要想帽集的上界更好，就需要新思路。
- 具有对称性的搜索在1到3维中找到了最大的球盖（@alg:capm-search）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $c(n)$ | 兰兰在$\mathbb{F}_3^n$中所构造的帽集的最大点数 | @sec:capm-opening |
| $w_S(a)$ | 点$a$的有限集合$S$的权重 | @sec:capm-nullstellensatz |
| $F^A$ | 所有从 $A$ 到 $F$ 的函数构成的向量空间 | @sec:capm-slice-rank |
| $T(x, y, z)$ | 能“看见”直线或向日葵的多项式 | @sec:capm-cap-sets |
| $\lvert \alpha \rvert$ | 指数之和 $\alpha_1, \dots, \alpha_n$ | @sec:capm-cap-sets |
| $M(n)$ | 指数不超过2、次数不超过$\frac{2n}{3}$的单项式个数 | @sec:capm-cap-sets |
| $\gamma$ | 增量比的极限 $c(n)^{1/n}$ | @sec:capm-constructions |
| $\mathcal{B}$ | 含112个点的帽在$[6]$中的十个三元组 | @sec:capm-constructions |
| $\theta$ | $u^{-2/3}(1 + u + u^2)$的最小值$2.75510\ldots$ | @sec:capm-limits |

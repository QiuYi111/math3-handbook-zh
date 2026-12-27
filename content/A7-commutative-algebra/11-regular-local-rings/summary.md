---
title: 本章小结
---

- 诺特局部环的余切空间 $\mathfrak{m}/\mathfrak{m}^2$ 容纳线性项。它的维数 $\operatorname{edim} A$ 是 $\mathfrak{m}$ 的最少生成元个数，且 $\dim A \le \operatorname{edim} A$（@prop:rlr-dim-edim）。
- 在原点$\operatorname{edim} A = n - r$，其中$r$是方程线性部分的张成空间的维数（@lem:rlr-linear）。
- 诺特局部环 $\dim A = \operatorname{edim} A$ 成立时正则。在任何域上，$k[x_1, \dots, x_n]$ 在极大理想处的局部化都是维数为 $n$ 的正则环（@prop:rlr-polynomial-local）。在维数 $1$ 时，正则意味着离散赋值环（@prop:rlr-dimension-one）。
- 正则局部环是整环（@thm:rlr-domain）。
- $A$ 是维数为 $d$ 的正则环，当且仅当 $\operatorname{gr}_{\mathfrak{m}}(A)$ 是 $k$ 上 $d$ 元的多项式环（@thm:rlr-graded）。
- 用正则参数系的一部分作商，正则局部环仍是正则局部环；每个正则商环都这样得到（@prop:rlr-quotient）。$A$正则当且仅当$\hat A$正则（@prop:rlr-completion）。
- 在坐标为$k$中点$a$处，$\operatorname{edim} A = n - \operatorname{rank} J(a)$对每个方程组的理想成立（@lem:rlr-rank）。
- 设$X$是代数闭域上维数为$d$的不可约簇。它在$a$处正则当且仅当$\operatorname{rank} J(a) = n - d$（@thm:rlr-jacobian取自$I(X)$）。它的奇点构成闭集（@cor:rlr-singular-locus）。
- 正则环上的多项式环是正则的（@prop:rlr-polynomial）。关于局部化的塞尔定理和 Auslander–Buchsbaum 定理只陈述，不证明。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{edim} A$ | 诺特局部环$A$的嵌入维数$\dim_k \mathfrak{m}/\mathfrak{m}^2$ | @sec:rlr-cotangent |
| $J(a)$ | 兰兰在点$a$处函数$f_1, \dots, f_m$的雅可比矩阵 | @sec:rlr-jacobian |

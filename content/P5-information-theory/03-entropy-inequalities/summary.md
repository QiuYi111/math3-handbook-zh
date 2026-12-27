---
title: 本章小结
---

- 函数$S \mapsto H(X_S)$在空集处取值为0，单调不减，并且是次模函数（@thm:shea-submodular）。
- 汉不等式：$(n - 1) H(X_1, \ldots, X_n) \le \sum_i H(X_{\setminus i})$（@thm:shea-han）。$k$个变量的平均熵在$k$中不会增加，且当其他所有变量已知时，它也不会减少（@thm:shea-han-averages）。
- 谢勒不等式：若每个下标至少属于$t$个集合$S_j$，则$t H(X) \le \sum_j H(X_{S_j})$（@thm:shea-shearer）。有一个带权重的形式（@cor:shea-weighted）。
- 取集合中的均匀随机元素，就可把不等式转化成计数：$|A|^t \le \prod_j |A_{S_j}|$（@cor:shea-projections）。
- 一个有$m$条边的图至多有$\frac{\sqrt2}3 m^{3/2}$个三角形（@prop:shea-triangles），且至多有$(2m)^{\rho(F)}$个从$F$出发的同态（@thm:shea-friedgut-kahn）。
- 一个二部图，若它有$N$个度数为$d$的顶点，则至多有$(2^{d+1} - 1)^{N/(2d)}$个独立集（@thm:shea-kahn）。
- 各行行度为$r_i$的二部图至多有$\prod_i (r_i!)^{1/r_i}$个完美匹配（@thm:shea-bregman）。证明按随机顺序逐行揭示。
- 对阿贝尔群中相互独立的$X, Y, Z$，有$H(X - Z) + H(Y) \le H(X - Y) + H(Y - Z)$（@thm:shea-ruzsa）。这是熵鲁萨距离的三角不等式（@prop:shea-ruzsa-distance）。
- 对于四个变量，存在一些不能由次模性推出的不等式（@thm:shea-zhang-yeung，@prop:shea-not-entropic）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $X_S$ | 变量的列表 $X_i$ 与 $i \in S$ | @sec:shea-submodular |
| $X_{\setminus i}$ | 所有除$X_i$外的变量列表 | @sec:shea-han |
| $h_k$, $g_k$ | $k$个变量的平均熵，不考虑其他变量以及考虑其他变量作为条件的情况 | @sec:shea-han |
| $A_S$ | 向量集合$A$在坐标$S$上的投影 | @sec:shea-shearer |
| $\hom(F, G)$ | 从$F$的顶点到$G$的顶点的映射数量，使得边被映射为边 | @sec:shea-triangles |
| $\rho(F)$ | 分数边覆盖的最小总权重为 $F$ | @sec:shea-triangles |
| $i(G)$ | $G$的独立集个数 | @sec:shea-kahn |
| $N(v)$ | $v$的邻居集合 | @sec:shea-kahn |
| $q_v$ | 没有任何一个 $v$ 的邻居在随机集合中的概率 | @sec:shea-kahn |
| $N_i(\sigma, \tau)$ | 行$i$的自由列个数 | @sec:shea-bregman |
| $d(X, Y)$ | 熵熵的鲁萨距离 | @sec:shea-sums |

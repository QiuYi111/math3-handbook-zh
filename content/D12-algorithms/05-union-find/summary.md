---
title: 本章小结
---

- 并查集结构在执行 MakeSet、Find 和 Union 操作时保持一个划分（@def:dsu-disjoint-sets）。在链表中把较短列表的节点重新标号的代价是$O(m + n \log n)$（@prop:dsu-lists）。
- 一个使用按秩合并（@def:dsu-rank，@alg:dsu-union）的森林，其秩沿着路径增长，秩为$r$的根节点至少有$2^r$个节点，且秩最多为$\log_2 n$（@prop:dsu-rank-properties）。至多$n/2^r$个节点具有秩$r$（@lem:dsu-rank-count）。一次不压缩的查找操作耗时$O(\log n)$。
- 路径压缩（@alg:dsu-find）会将查找路径上的每个节点挂接到根节点下。结合迭代对数$\log^{*}$（@def:dsu-log-star）和秩的块，$m$次操作的时间复杂度为$O(m \log^{*} n)$（@thm:dsu-log-star）。
- 阿克曼函数$A_0(j) = j + 1$、$A_k(j) = A_{k-1}^{(j+1)}(j)$（@def:dsu-ackermann）满足$A_1(j) = 2j + 1$、$A_2(j) = 2^{j+1}(j + 1) - 1$、$A_3(1) = 2047$和$A_4(1) > 2^{2048}$（@prop:dsu-ackermann-values）。当$n \le 2^{2048}$时（@prop:dsu-alpha-small），其反函数$\alpha(n)$（@def:dsu-inverse-ackermann）至多为 4。
- 节点的 level 和 iter（@def:dsu-level）给出势$(\alpha(n) - \mathrm{level}(x)) \, \mathrm{rank}(x) - \mathrm{iter}(x)$，它在一个非根节点上从不增大（@lem:dsu-potential-drop）。一次链接操作至多花费$\alpha(n) + 1$，一次查找操作至多花费$\alpha(n) + 2$，这是摊销的，因此$m$次操作的代价是$O(m \, \alpha(n))$（@thm:dsu-alpha）。
- 路径折半（@alg:dsu-halving）和路径分割保持界限。指针算法和单元探测模型需要 $\Omega(m \, \alpha(m, n))$（@thm:dsu-lower-bound）。
- 并查集以$O(m \log m)$的时间运行 Kruskal 算法，以$O((n + q) \, \alpha(n))$的时间求离线最近公共祖先（@alg:dsu-offline-lca，@thm:dsu-lca），并用于网格上的渗流（@alg:dsu-percolation）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\log^{*} x$ | 迭代对数：让$\log_2$把$x$降到至多 1 所需的次数 | @sec:dsu-log-star |
| $A_k(j)$ | 阿克曼函数，$A_0(j) = j + 1$ 和 $A_k(j) = A_{k-1}^{(j+1)}(j)$ | @sec:dsu-ackermann |
| $\alpha(n)$ | 反阿克曼函数，满足$A_k(1) \geq n$的最小的$k$ | @sec:dsu-ackermann |

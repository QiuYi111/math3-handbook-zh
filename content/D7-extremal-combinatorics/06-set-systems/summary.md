---
title: 本章小结
---

- 在$\mathcal{P}([n])$中，Sperner家族满足$\sum_F 1/\binom{n}{\lvert F \rvert} \le 1$（@thm:sset-lym）。因此，它至多有$\binom{n}{\lfloor n/2 \rfloor}$个成员，且仅当取最大规模层级（@thm:sset-sperner）时才取等号。
- $\mathcal{P}([n])$分解为$\binom{n}{\lfloor n/2 \rfloor}$条对称链（@thm:sset-symmetric-chains）。同样的归纳法表明，至多存在这样数量的$n$个长度至少为1的向量之和，它们位于直径为1的开球内（@thm:sset-littlewood-offord）。
- 当$n \ge 2k$时，相交的$k$元集族至多有$\binom{n-1}{k-1}$个成员；当$n > 2k$时，只有星型族能达到这个数目（@thm:sset-ekr）。证明考虑圆周上的弧。
- 若没有公共元素，$n > 2k$时的界为$\binom{n-1}{k-1} - \binom{n-k-1}{k-1} + 1$（@thm:sset-hilton-milner）。证明用到平移（@def:sset-shift）和对$k$的归纳。
- 若任意两个成员至少有$t$个公共元素，答案是集合族$\mathcal{F}_r$中的最优者（@thm:sset-ahlswede-khachatrian，未给出证明）。
- 每个$m \ge 1$都有且只有一个级联$\binom{a_k}{k} + \dots + \binom{a_s}{s}$（@prop:sset-cascade）。按 colex 序的前$m$个$k$元集，其影子有$\partial_k(m)$个集合（@prop:sset-first-sets）；并且不存在有$m$个集合的族，其影子更小（@thm:sset-kruskal-katona）。
- 若$m = \binom{x}{k}$，其中$x \ge k$为实数，则影子至少有$\binom{x}{k-1}$个集合（@cor:sset-lovasz-form）。这给出了相交族界的第二个证明。
- $[n]$的一个子集族所打碎的集合数，至少等于它的成员数。成员多于$\sum_{i<d} \binom{n}{i}$个时，必有一个含$d$个元素的被打碎的集合（@thm:sset-sauer-shelah）。
- 立方体的顶点集$\mathcal{A}$若非空，其内部至多有$\frac{1}{2} \lvert \mathcal{A} \rvert \log_2 \lvert \mathcal{A} \rvert$条边（@thm:sset-edge-isoperimetry）。子立方体能达到这个界。
- 若干位运算可得到colex顺序中的下一个集合（@alg:sset-colex）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $[n]$ | 集合 $\{1, 2, \dots, n\}$ | @sec:sset-opening |
| $\binom{[n]}{k}$ | $[n]$中所有$k$元集构成的集合族 | @sec:sset-opening |
| $S_{ij}(\mathcal{F})$ | $\mathcal{F}$的平移，将$j$替换为$i$ | @sec:sset-intersecting |
| $\partial \mathcal{F}$ | $k$元集族的影子 | @sec:sset-shadows |
| $\partial_k(m)$ | 按 colex 序前$m$个$k$元集的影子大小 | @sec:sset-shadows |
| $D_x(\mathcal{F})$ | $\mathcal{F}$在$x$处的下移 | @sec:sset-traces |
| $e(\mathcal{A})$ | 立方体中两端都在$\mathcal{A}$内的边的数目 | @sec:sset-traces |
| $N(\mathcal{A})$ | 由$\mathcal{A}$的成员及其全部邻点构成的集合 | @sec:sset-traces |

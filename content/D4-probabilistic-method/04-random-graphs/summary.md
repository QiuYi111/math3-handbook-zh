---
title: 本章小结
---

- $G(n, p)$以概率$p$将每一对点视为一条边，且相互独立，$G(n, m)$在具有$m$条边的图上均匀分布。当$m$接近$pN$时，他们对单调性质达成一致。
- 对每个点对取同一个均匀随机数，就得到所有$G(n, p)$的耦合，因此当$Q$递增时，$\mathbb{P}_p(Q)$随$p$增大（原文此处截断）。每个非平凡的递增性质都有一个阈值函数。
- 固定图$H$会在$p = n^{-1/m(H)}$处出现，这可从一阶矩和方差看出。
- 在$p = (\ln n + c)/n$处，孤立顶点的数量趋于均值为$e^{-c}$的泊松分布，并且$\mathbb{P}(\text{connected}) \to e^{-e^{-c}}$。
- 当$c < 1$时，在$p = c/n$处，以高概率每个连通分量至多有一个圈，且顶点数为$O(\ln n)$。$k$-圈的数量趋于泊松分布，均值为$c^k/(2k)$。
- 当$c > 1$时，在$p = c/n$处，以高概率存在一个巨型连通分量，它有$(\beta + o(1)) n$个顶点，其中$1 - \beta = e^{-c\beta}$，其余连通分量有$O(\ln n)$个顶点。
- $G(\mathbb{N}, p)$几乎必然为Rado图。完美匹配出现在$(\ln n + c)/n$，哈密顿圈出现在$(\ln n + \ln \ln n + c)/n$。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $G(n, p)$ | $[n]$ 上的二项随机图，边概率为 $p$ | @sec:gnp-opening |
| $G(n, m)$ | 在 $[n]$ 上的均匀随机图，具有 $m$ 条边 | @sec:gnp-opening |
| $\mathbb{P}_p(Q)$ | $G(n, p)$ 具有性质 $Q$ 的概率 | @sec:gnp-monotone |
| $e_H$, $v_H$ | 图$H$的边数和顶点数 | @sec:gnp-subgraphs |
| $d(H)$ | 图$H$的密度$e_H / v_H$ | @sec:gnp-subgraphs |
| $m(H)$ | 子图$H$的最大密度 | @sec:gnp-subgraphs |
| $X_H$ | $H$在$G(n, p)$中的个数 | @sec:gnp-subgraphs |
| $\beta(c)$ | $c > 1$ 时，$1 - \beta = e^{-c\beta}$ 在 $(0, 1)$ 中的根 | @sec:gnp-giant |
| $G(\mathbb{N}, p)$ | 顶点为$0, 1, 2, \dots$的随机图 | @sec:gnp-beyond |

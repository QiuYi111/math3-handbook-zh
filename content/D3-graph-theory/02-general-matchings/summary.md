---
title: 本章小结
---

- 缺额$\operatorname{def}(G)$是$\operatorname{odd}(G - S) - \lvert S \rvert$的最大值。一个最大匹配恰好留下$\operatorname{def}(G)$个未匹配顶点（Tutte-Berge 公式），Tutte 定理就是$\operatorname{def}(G) = 0$的情形。
- 屏障是使缺额达到最大值的集合$S$。它可证明一个匹配是最大匹配，且每个最大匹配都覆盖它。
- 若对每个$v$，$G - v$都有完美匹配，则图是因子临界的。这类图就是有奇耳分解的图。
- Gallai-Edmonds 集$D$、$A$和$C$刻画了所有最大匹配：$G[D]$的连通分量都是因子临界的，$G[C]$有完美匹配，且$A$被匹配到$G[D]$的不同分量中。
- Edmonds 的花算法增长交错树，收缩奇环，并在与$n^3$成正比的时间内求得最大匹配和一个屏障。
- Gallai 恒等式：$\alpha + \beta = n$和$\nu + \beta' = n$。一个最大匹配可以扩充为一个最小边覆盖。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{def}(G)$ | 图$G$的缺额，即$\operatorname{odd}(G - S) - \lvert S \rvert$在一切顶点集$S$上的最大值 | @sec:gmat-odd-components |
| $\beta'(G)$ | 图$G$的边覆盖数，即边覆盖的最小大小 | @sec:gmat-gallai-identities |

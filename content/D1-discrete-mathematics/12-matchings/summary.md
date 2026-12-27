---
title: 本章小结
---

- 匹配是两两没有公共端点的边的集合，完美匹配覆盖每个顶点（@def:matching，@def:perfect-matching）。顶点覆盖是与每条边都相接的顶点集合（@def:vertex-cover）。总有$\nu(G) \le \beta(G)$，所以大小相同的匹配与顶点覆盖可以互相证明对方是最优的（@prop:match-weak-duality）。
- Hall定理：二部图的两部分为$X$和$Y$，存在覆盖$X$的匹配，当且仅当对每个$S \subseteq X$（@thm:hall）都有$\lvert N(S) \rvert \ge \lvert S \rvert$。每个$k$-正则二部图（$k \ge 1$）都有完美匹配，每个拉丁矩形都可扩充为拉丁方阵。
- Kőnig定理：在二部图中有$\nu(G) = \beta(G)$（@thm:konig）。在由0和1组成的表格中，两两不在同一行或同一列的最多1的个数，等于包含所有1的最少直线数。
- 增广路是两端都是自由顶点的交错路（@def:augmenting-path）。沿它切换可得更大的匹配，Berge定理指出，匹配是最大匹配当且仅当它没有增广路（@thm:berge）。
- 对二部图，@alg:bipartite-matching依次从$X$的每个顶点出发寻找增广路，并在与$n (n + m)$成正比的时间内找到最大匹配。其最后一次搜索给出最小顶点覆盖，或一个不满足Hall条件的集合。
- 一个稳定的匹配中，不存在一对人彼此都更喜欢对方，而不是各自现在的伴侣（@def:stable-matching）。盖尔与沙普利的算法在最多$n^2$次提议后找到这样一个匹配（@alg:gale-shapley，@thm:gale-shapley），并且它对提出方来说是最好的稳定匹配。
- 图有完美匹配，当且仅当对每个顶点集$S$，$\operatorname{odd}(G - S) \le \lvert S \rvert$都成立（@thm:tutte）。因此，每个没有桥的3正则图都有完美匹配（@thm:match-petersen）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\nu(G)$ | 匹配$G$的最大大小 | @sec:matchings-covers |
| $\beta(G)$ | $G$的最小顶点覆盖大小 | @sec:matchings-covers |
| $\operatorname{odd}(H)$ | $H$的奇数顶点组件个数 | @sec:tutte-theorem |

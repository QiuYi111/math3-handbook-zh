---
title: 本章小结
---

- 界$\omega(G) \le \chi(G)$和$n/\alpha(G) \le \chi(G) \le \Delta(G) + 1$来自D1。按最小最后顺序着色得到$\chi(G) \le \operatorname{col}(G) = 1 + \max_H \delta(H)$。区间图按左端点顺序贪心着色，得到$\chi = \omega$。
- 布鲁克斯定理：若连通图既不是完全图，也不是奇圈，则$\chi \le \Delta$。洛瓦斯的证明先给$x$的两个不相邻的邻居着色，最后给$x$着色。
- Mycielski 图$M(G)$满足$\chi(M(G)) = \chi(G) + 1$和$\omega(M(G)) = \omega(G)$。因此，对任意色数，都存在无三角形图。
- 埃尔德什定理：对任意的$k$和$g$，都存在一个图，其围长大于$g$，且$\chi > k$。证明方法是在随机图中为每个短圈删去一个顶点。
- $k$-临界图满足$\delta \ge k - 1$，没有分离团，并且是$(k - 1)$-边连通的。Hajós 和保持着$\chi \ge k$，并且由它可构造所有满足$\chi \ge k$的图。
- 染色多项式满足$P(G, k) = P(G - e, k) - P(G/e, k)$。它是次数为$n$的首一多项式，第二项系数为$-m$，且系数正负交替。树的染色多项式是$k(k - 1)^{n-1}$，圈的染色多项式是$(k - 1)^n + (-1)^n (k - 1)$。
- 若对$H$的所有诱导子图都有$\chi(H) = \omega(H)$，则称该图是完美的。二分图及其补图、弦图都是完美图。一个图是弦图，当且仅当它有完美消除顺序；字典序广度优先搜索能找到这样的顺序。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{col}(G)$ | 图$G$的着色数 | @sec:vcol-degeneracy |
| $g(G)$ | 图$G$的围长 | @sec:vcol-mycielski |
| $M(G)$ | $G$的 Mycielski 图 | @sec:vcol-mycielski |
| $P(G, k)$ | $G$在$k$处的染色多项式 | @sec:vcol-chromatic-polynomial |

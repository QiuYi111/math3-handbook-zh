---
title: 本章小结
---

- $m \times n$矩阵的坦纳图在元素不为 0 时，把位置$i$与校验$j$相连。该码的码率至少为$1 - m/n$；对于$(c, d)$-正则图，码率至少为$1 - c/d$。
- 在$(c, \gamma, \alpha)$双部扩张图中，每个非空的$S$位置集合只要不超过$\gamma n$个位置，就有超过$\alpha c|S|$个邻居。
- 当$\alpha \ge 1/2$时，这样的集合有唯一的邻居。因此，非零码字的权重大于$\gamma n$。
- 随机图在每个位置有$c$条边时，若$\alpha < 1 - 1/c$成立，则对某些$\gamma > 0$而言，以高概率是扩张图。
- 当$\alpha \ge 3/4$时，比特翻转算法能纠正至多$\gamma n/2$个错误的任何错误模式。使用队列时，需要$O(n)$次操作。
- 在$d$-正则图中，$S$与$T$之间的边数与$d|S||T|/N$相差至多为$\lambda \sqrt{|S||T|}$。
- 边上的码，每个顶点有一个内码，其速率至少为$2r_0 - 1$，相对距离至少为$\delta_0(\delta_0 - \lambda/d)$。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $C(G)$ | 坦纳图$G$的二进制码 | @sec:expc-opening |
| $c$, $d$ | 位置的度数，以及检查的度数或其上界 | @sec:expc-ldpc |
| $G_{1000}$ | 随机$(5, 10)$-正则图，共1000个位置，种子为1 | @sec:expc-ldpc |
| $N(S)$ | 与$S$的至少一个位置相连的检查集合 | @sec:expc-expanders |
| $\gamma$, $\alpha$ | 小集合的大小，作为$n$的分数及其扩张 | @sec:expc-expanders |
| $u$, $v$ | 未满足检查的数量和错误位置的数量 | @sec:expc-flipping |
| $\lambda$ | 除首个特征值外，其余特征值的最大模，$d$ | @sec:expc-spectral |
| $e(S, T)$ | 由一条边连接起来的$(s, t) \in S \times T$对的数量 | @sec:expc-spectral |
| $r_0$, $\delta_0$ | 内码的码率与相对距离 | @sec:expc-spectral |

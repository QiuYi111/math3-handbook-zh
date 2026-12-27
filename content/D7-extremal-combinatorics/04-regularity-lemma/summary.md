---
title: 本章小结
---

- 一对$(A, B)$是$\varepsilon$-正则的，如果对所有$X \subseteq A$和$Y \subseteq B$，它们至少包含顶点@def:szrl-regular-pair的$\varepsilon$份额，则$\lvert d(X, Y) - d(A, B) \rvert \le \varepsilon$成立。
- 一个$\varepsilon$-正则对的大部分子对是正则对，其参数较弱，但密度几乎相同（@lem:szrl-slicing）。$A$中几乎所有顶点在每个大集合$Y \subseteq B$中的邻接点数量都是典型的（@lem:szrl-degrees）。
- 一个划分的能量在$[0, 1]$中，并且不会随着细化而减少（@lem:szrl-energy-pair）。一个划分为$k$个部分且不是$\varepsilon$-正则的划分，可以细化为至多$k \, 2^{k+1}$个部分，其能量增加超过$\varepsilon^5$（@lem:szrl-energy-boost）。
- Szemerédi正则性引理：每个至多有$m_0$个部分的划分，都有一个$\varepsilon$-正则的细化划分，其部分数至多为$M(\varepsilon, m_0)$（@thm:szrl-regularity）。存在一种各部分相等的形式（@thm:szrl-equitable，@cor:szrl-equitable-weights）。
- 简化后的图保留了密度至少为$\delta$的正则对。图中仅丢失很少的边（@prop:szrl-cleaning）。
- 证明给出了一个高度约为$\varepsilon^{-5}$（@prop:szrl-tower）的二的塔，而且这样的塔是必要的。对于半图，任何划分成少数部分的划分都不可能只含有正则对（@prop:szrl-half-graph）。
- 弱正则引理至多需要$4^{1/\varepsilon^2}$个部分，并对所有数$e(X, Y)$给出误差至多为$\varepsilon n^2$的近似（@thm:szrl-weak）。至多$\frac{1}{\varepsilon^2}$个矩形的和也能做到同样的事（@prop:szrl-rectangles）。
- 对于具有$2e(G_n) = pn^2 + o(n^2)$的图，以下五个性质等价：偏差小，并且子图计数、4-圈计数、共同邻居数以及特征值都具有正确的值（@thm:szrl-quasirandom）。帕莱图具有这些性质（@prop:szrl-paley）。
- 共同邻居的数量可以表明一对是正则对，或者给出一个参数较弱的见证（@prop:szrl-codegree-test）。这使得该引理成为一个算法（@alg:szrl-partition）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $e(A, B)$ | 满足$a \in A$、$b \in B$的配对$(a, b)$的个数，其中这些配对是边 | @sec:szrl-regular-pairs |
| $d(A, B)$ | 这对的密度 $(A, B)$ | @sec:szrl-regular-pairs |
| $N(v)$ | 顶点 $v$ 的邻接点集合 | @sec:szrl-regular-pairs |
| $q(\mathcal{P})$ | 分区的能量 | @sec:szrl-energy |
| $t(j)$ | 塔函数，$t(0) = 1$ 和 $t(j + 1) = 2^{t(j)}$ | @sec:szrl-bounds |
| $e_{\mathcal{P}}(X, Y)$ | 一个划分所预测的计数$e(X, Y)$ | @sec:szrl-weak |
| $\hom(H, G)$ | 从$H$到$G$且把边映成边的映射个数 | @sec:szrl-quasirandom |
| $\sigma(A, B)$ | 公共邻居数量偏差的总和 | @sec:szrl-computing |

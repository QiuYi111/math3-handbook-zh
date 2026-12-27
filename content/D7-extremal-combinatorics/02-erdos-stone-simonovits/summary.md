---
title: 本章小结
---

- 商$\operatorname{ex}(n, \mathcal{H})/\binom{n}{k}$不随$n$增大而增大，所以Turán密度$\pi(\mathcal{H})$存在，且每个值$\operatorname{ex}(m, \mathcal{H})$都给出它的一个上界（@prop:esst-density-exists）。
- 超饱和：一个密度至少为$\pi(\mathcal{H}) + \varepsilon$的超图，当$n$较大时，至少含$\delta n^{v(\mathcal{H})}$个$\mathcal{H}$的副本，其中$\delta > 0$依赖于$\mathcal{H}$和$\varepsilon$（@thm:esst-supersaturation）。
- 当$n$足够大时，超过$n^{k - 1/t^{k-1}}$条边就迫使出现一个每部有$t$个顶点的完全$k$部超图（@thm:esst-erdos-partite）。所以$k$部超图的密度为0。
- 爆破的密度与原来超图相同（@thm:esst-blowup）。结合Turán定理，便得到Erdős-Stone定理（@thm:esst-erdos-stone），以及每个含边的图$H$都满足$\pi(H) = 1 - 1/(\chi(H) - 1)$。
- 有$(1 - \frac{1}{r} + \varepsilon) \frac{n^2}{2}$条边时，各部的规模可以取$c \log n$（@thm:esst-log），而随机图表明，阶$\log n$是最优的（@prop:esst-log-sharp）。
- 一个不含$C_4$的图与一个匹配的连接图不含八面体，所以$\operatorname{ex}(n, K_{2,2,2})$至少是$\frac{n^2}{4}$加上$n^{3/2}$的常数倍（@thm:esst-octahedron）。
- 对于$K_4^{(3)}$，Turán构造和de Caen的双重计数给出$\frac{5}{9} \le \pi(K_4^{(3)}) \le \frac{2}{3}$（@prop:esst-turan-construction和@thm:esst-decaen）。精确值仍未解决。
- 任何$k$-均匀超图的Turán密度都不会严格介于0和$k!/k^k$之间（@cor:esst-jump）。对于普通的图，$[0, 1)$中的每个数都是跳跃点。对于$k \ge 3$，这不再成立；而$\frac{2}{9}$是否为$k = 3$的跳跃点，仍未解决。
- 搜索小的$m$并取平均值再舍入（@alg:esst-average），可由$\operatorname{ex}(7, K_4^{(3)}) = 23$得出$\pi(K_4^{(3)}) < 0.6260$。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{ex}(n, \mathcal{H})$ | 具有$n$个顶点、不含$\mathcal{H}$的$k$-均匀超图的最大边数 | @sec:esst-density |
| $\pi(\mathcal{H})$ | 超图的Turán密度 | @sec:esst-density |
| $K^{(k)}(t)$ | 每部有$t$个顶点的完全$k$部超图 | @sec:esst-partite |
| $\mathcal{H}(t)$ | $\mathcal{H}$的吹胀，包含每个顶点的$t$个副本 | @sec:esst-blowup |
| $K_{r+1}(t)$ | 具有$r + 1$个部分且每部分大小为$t$的完全多重图 | @sec:esst-opening |
| $K_s^{(k)}$ | 具有所有$k$元子集作为边的$k$-正则超图，共$s$个顶点 | @sec:esst-tetrahedron |

---
title: 本章小结
---

- 一个图有$n$个顶点和$\lfloor n^2/4 \rfloor + 1$条边，则它至少含有$\lfloor n/2 \rfloor$个三角形（@thm:tstb-rademacher）。再多一条边的图兰图恰好含有这么多三角形。
- 若$k_s(G) > 0$且$s \ge 2$，则$\frac{k_{s+1}}{k_s} \ge \frac{1}{s^2 - 1} \left( \frac{s^2 k_s}{k_{s-1}} - n \right)$（@thm:tstb-moon-moser）。因此，一个图若比图兰上界多$\varepsilon \frac{n^2}{2}$条边，则它至少含有$c\, n^{r+1}$个$K_{r+1}$的副本，其中$c > 0$只依赖于$r$和$\varepsilon$（@cor:tstb-many-cliques）。
- 对于一个不含$K_{r+1}$的图$G$，存在一个完全部图$H$，其在相同顶点上至多有$r$个部分，且对每个$v$（@thm:tstb-degree-majorization）满足$d_H(v) \ge d_G(v)$。每个部分由其余顶点中度数最大的顶点及其在其余顶点中的非邻接点构成。由此可得Turán定理，包含其等号成立的情况。
- 一个不含$K_{r+1}$且边数为$t_r(n) - t$的图，至多删去$t$条边后就成为$r$部图（@thm:tstb-furedi）。
- 对每个$\varepsilon > 0$，一个不含$K_{r+1}$且至少有$t_r(n) - \delta n^2$条边的图，与$T_r(n)$的编辑距离至多为$\varepsilon n^2$，其中$\delta = \min \left( \frac{\varepsilon}{6}, \frac{\varepsilon^2}{2r} \right)$（@thm:tstb-stability）。
- 一个不含三角形但不是二部图的图至多有$\lfloor \frac{(n-1)^2}{4} \rfloor + 1$条边（@prop:tstb-nonbipartite）。对所有$r$，当$n \ge 2r + 1$时，该上界为$t_r(n) - \lfloor \frac{n}{r} \rfloor + 1$；这是布劳威尔的一个定理，我们只陈述了它。
- 一个具有$n$个顶点和$m$条边的图，若要变成二部图至少需要删除$D$条边，则它至少含有$\frac{n}{6} \left( m + D - \frac{n^2}{4} \right)$个三角形（@lem:tstb-far）。
- 一个不含$K_{r+1}$且$\delta(G) > \frac{3r - 4}{3r - 1}\, n$的图（当$r \ge 2$时）是$r$部图（@thm:tstb-aes）。五边形的膨胀与独立集的并图表明，这个数是最好的（@ex:tstb-join）。
- 一个不含三角形的图至多删除$\min \left( \frac{m}{2}, m - \frac{4m^2}{n^2} \right) \le \frac{n^2}{16}$条边后就能变成二部图（@thm:tstb-efps）。埃尔德什猜想这个上界为$\frac{n^2}{25}$，但这仍未解决。
- 各部分通过一个简单算法求得（@alg:tstb-partition）。删除的确切数量是一个最大割问题，程序对小图进行求解。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $e(G)$ | 图的边数 $G$；$e(V_i)$计算集合 $V_i$ 内部的边数 | @sec:tstb-furedi |
| $k_s(G)$ | $s$个顶点上的完全子图的数量 | @sec:tstb-supersaturation |
| $N(v)$ | 顶点的邻域 $v$ | @sec:tstb-supersaturation |
| $T_r(n)$ | 图兰图，有$r$个部分，共$n$个顶点 | @sec:tstb-supersaturation |
| $t_r(n)$ | 图兰图的边数 $T_r(n)$ | @sec:tstb-majorization |
| $t(v)$ | 包含顶点 $v$ 的三角形个数 | @sec:tstb-stability |
| $\delta(G)$ | 图$G$的最小度 | @sec:tstb-minimum-degree |

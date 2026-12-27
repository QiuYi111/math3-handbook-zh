---
title: 本章小结
---

- 极值数$\operatorname{ex}(n, H)$是不含$H$子图的、有$n$个顶点的图的最大边数。
- Mantel：$\operatorname{ex}(n, K_3) = \lfloor n^2/4 \rfloor$，且$K_{\lfloor n/2 \rfloor, \lceil n/2 \rceil}$是唯一的极值图。有$m$条边的图至少含$m(4m - n^2)/(3n)$个三角形。
- Turán 图$T_r(n)$是完全$r$部图，各部分大小几乎相等，且$t_r(n) \le (1 - \frac{1}{r}) \frac{n^2}{2}$。Turán：$\operatorname{ex}(n, K_{r+1}) = t_r(n)$，且$T_r(n)$是唯一的极值图。证明：对$K_r$归纳，以及 Zykov 对称化，即把一个顶点复制到度数更大的顶点上。
- Caro-Wei：$\alpha(G) \ge \sum_v 1/(\deg v + 1)$，证明用随机排序。在补图中，这给出 Turán 界。Motzkin-Straus：$\sum_{uv \in E} x_u x_v$在单纯形上的最大值为$\frac{1}{2}(1 - 1/\omega)$。
- 稳定性：一个不含三角形且$\delta > 2n/5$的图是二部图。$C_5$的吹胀图表明$2/5$是最好的。
- 柯维里-索斯-图兰定理：$\operatorname{ex}(n, K_{s,t}) = O(n^{2 - 1/s})$，通过双计星数法。极性图$\operatorname{ER}_p$中不含$C_4$，所以$\operatorname{ex}(n, C_4) = (\frac{1}{2} + o(1)) n^{3/2}$。
- Erdős-Stone：$(1 - \frac{1}{r} + \varepsilon) \frac{n^2}{2}$条边迫使出现$K_{r+1}(t)$。因此$\operatorname{ex}(n, H) = (1 - \frac{1}{\chi(H) - 1} + o(1)) \frac{n^2}{2}$，Turán 密度为$\pi(H) = 1 - \frac{1}{\chi(H) - 1}$。当$H$是二部图时，$\operatorname{ex}(n, H)$的阶通常仍是未解决的问题。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{ex}(n, H)$ | $H$的极值数 | @sec:tur-mantel |
| $T_r(n)$ | Turán 图 | @sec:tur-turan |
| $t_r(n)$ | $T_r(n)$的边数 | @sec:tur-turan |
| $\operatorname{ER}_p$ | $\mathbb{F}_p$上的极性图 | @sec:tur-bipartite |
| $\pi(H)$ | $H$ 的 Turán 密度 | @sec:tur-erdos-stone |

---
title: 本章小结
---

- $z(m, n; s, t)$是不含$s$×$t$全1块的$m$×$n$矩阵中1的最大个数（@def:zara-function）。对于宽矩阵$z(m, n; 2, 2) = n + \binom{m}{2}$（@prop:zara-wide）。
- Kővári、Sós 和 Turán：对任意$m, n, s, t \ge 1$都有$z(m, n; s, t) \le (t - 1)^{1/s} m \, n^{1 - 1/s} + (s - 1) n$（@thm:zara-kst-matrix）。由于$2 \operatorname{ex}(n, K_{s,t}) \le z(n, n; s, t)$，由此得到图的界（@prop:zara-graphs）。
- Reiman：$z(n, n; 2, 2) \le \frac{n}{2} (1 + \sqrt{4n - 3})$，取等当且仅当该矩阵是射影平面的关联矩阵（@thm:zara-reiman）。
- 对于奇素数$p$，范数图有$p^3 - p^2$个顶点，其度数为$p^2 - 1$或$p^2 - 2$，且任意三个顶点至多有2个公共邻点（@thm:zara-norm-graph）。因此$\operatorname{ex}(n, K_{3,3})$的阶为$n^{5/3}$（@cor:zara-k33）。
- 一个带弦的环，其顶点的两个部分之间都有各种长度的路径，除非这两个部分恰好是某个二分图的两个部类（@lem:zara-ab-paths）。
- Bondy 和 Simonovits：当$k \ge 2$时，任何有$n$个顶点且不含$C_{2k}$的图，其边数都少于$8k \, n^{1 + 1/k}$（@thm:zara-bondy-simonovits）。
- $\mathbb{F}_p^k$的点与方向为$(1, z, \dots, z^{k-1})$的直线构成一个图，它有$2p^k$个顶点和$p^{k+1}$条边。当$j \in \{2, 3, 5\}$且$j \le k$时，它不含$C_{2j}$（@thm:zara-wenger）。因此，指数$1 + 1/k$对于$k = 2, 3, 5$是正确的（@cor:zara-three-orders）。
- 一个至少有两条边的图，若不是二部图，则其指数为2；若是森林，则其指数为1。对于其他所有图，其阶位于两个$n$的幂之间，且指数严格介于1与2之间（@prop:zara-exponents）。
- 单位距离图不含$K_{2,3}$，所以$u(n) \le n^{3/2}$（@prop:zara-unit）。通过交叉数可得$u(n) \le 5 n^{4/3}$（@exr:zara-unit-four-thirds）。
- 一种搜索方法利用排好序的行、相等的列类以及对缺失行的界，对小$n$求出$z(n, n; 2, 2)$（@alg:zara-search）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $z(m, n; s, t)$ | 在一个$m$×$n$的矩阵中，不包含$s$×$t$全1子块时，最多可以有多少个1 | @sec:zara-opening |
| $\mathbb{F}_p[\sqrt d]$ | 由$x + y \sqrt d$组成的域，其中$x, y \in \mathbb{F}_p$，$d$是非剩余元 | @sec:zara-norm-graph |
| $\bar X$ | $X = x + y \sqrt d$的共轭$x - y \sqrt d$ | @sec:zara-norm-graph |
| $N(X)$ | $X \bar X = x^2 - d y^2$，即$X = x + y \sqrt d$的范数 | @sec:zara-norm-graph |
| $\theta_{k,\ell}$ | 两个顶点之间由$\ell$条长度为$k$的路径构成的θ图 | @sec:zara-even-cycles |
| $\gamma(z)$ | $\mathbb{F}_p^k$中的方向$(1, z, \dots, z^{k-1})$ | @sec:zara-wenger |
| $W_k(p)$ | 由$\mathbb{F}_p^k$的点以及方向为$\gamma(z)$的直线构成的图 | @sec:zara-wenger |
| $u(P)$ | $P$中距离为1的点对的数量 | @sec:zara-unit-distances |
| $u(n)$ | 平面上$n$个点时$u(P)$的最大值 | @sec:zara-unit-distances |

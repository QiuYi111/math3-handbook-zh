---
title: 本章小结
---

- 中心化的高斯向量是一族$\langle g, t_i \rangle$，其最大值的均值只依赖于标准度量$d(s, t) = \lVert X_s - X_t \rVert_{L^2}$（@def:gcp-canonical-metric）。
- 在路径 $Z_u = \sqrt u \, X + \sqrt{1-u} \; Y$ 上，$\mathbb{E} f(Z_u)$ 的导数是 $\frac12 \sum_{i,j} (\Sigma^X_{ij} - \Sigma^Y_{ij}) \, \mathbb{E} \, \partial_i \partial_j f(Z_u)$（@lem:gcp-interpolation）。
- 距离越小，最大值越小：若方差相同（@thm:gcp-slepian），则按分布成立；而对均值总是成立（@thm:gcp-sudakov-fernique）。
- 对最大值的极小值来说，一行内的距离与两行之间的距离作用方向相反（@thm:gcp-gordon）。
- $\sqrt m - \sqrt n \le \mathbb{E} s_n(G) \le \mathbb{E} s_1(G) \le \sqrt m + \sqrt n$在$m \ge n$时成立，上界为$e^{-\tau^2/2}$（@thm:gcp-gaussian-matrix）。
- 对每个$\varepsilon > 0$都有$\mathbb{E} \sup_t X_t \ge c \, \varepsilon \sqrt{\log N(T, d, \varepsilon)}$（@thm:gcp-sudakov）。
- 一个有$V$个顶点、直径至多为$1$的多胞形，在每个维度中都成立$N(K, \varepsilon) \le V^{\lceil 1/\varepsilon^2 \rceil}$（@lem:gcp-maurey）。
- 当$w(T) < a_m$时，$m \times n$高斯矩阵的核以$e^{-(a_m - w(T))^2/2}$的概率避开球面上的闭集$T$（@thm:gcp-escape）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $d(s, t)$ | 一个过程的典范度量，对于过程$X$，记作$d_X$ | @sec:gcp-opening |
| $Z_u$ | 从$Y$到$X$的路径，$0 \le u \le 1$ | @sec:gcp-interpolation |
| $F_\beta$ | 光滑最大值，$\frac1\beta \log \sum_i e^{\beta x_i}$ | @sec:gcp-sudakov-fernique |
| $a_k$ | $\mathbb{R}^k$中标准高斯向量的平均长度 | @sec:gcp-matrices |
| $w(T)$ | $T$的高斯宽度 | @sec:gcp-width |

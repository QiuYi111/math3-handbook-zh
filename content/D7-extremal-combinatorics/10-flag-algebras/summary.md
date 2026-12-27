---
title: 本章小结
---

- 旗帜是一个图，带有 $k$ 个编号的根，这些根张成一个类型 $\sigma$（@def:flga-flag）。它的密度是随机选取其余顶点时落到某一集合中的概率（@def:flga-density）。
- 链式法则用较大的旗帜表示小旗帜的密度（@lem:flga-chain）。乘积的密度等于各密度的乘积，误差为 $\frac1n$ 阶（@lem:flga-product）。
- 旗帜模链式法则构成一个代数 $\mathcal{A}^\sigma$，以 $1_\sigma$ 为单位元（@prop:flga-well-defined）。每个规模递增的图序列都有一个子序列，其极限是正同态（@prop:flga-limit-homomorphism）。
- 平均值 $[\![ \cdot ]\!]_\sigma$ 是对随机根的均值（@lem:flga-average）。平方的平均值在每种极限下都非负（@thm:flga-cauchy-schwarz）。
- 一个平方就证明了：不含三角形时 $\rho \le \frac12$（@ex:flga-mantel），以及所有图的极限都满足 $D_0 + D_3 \ge \frac14$（@thm:flga-goodman）。
- 半正定矩阵 $Q_j$ 给出上界：取遍 $m$ 个顶点的所有 $L$ 时 $v(L)$ 的最大值（@thm:flga-certificate）。紧致证书满足由最优构造得到的线性方程（@prop:flga-sharp）。
- 一个有 $n$ 个顶点的无三角形图，至多有 $(n/5)^5$ 个五边形（@thm:flga-pentagons）。七个平方证明了其极限形式（@lem:flga-pentagon-certificate），而吹胀可给出所有 $n$ 的情形。
- 给定边密度时，最小的三角形密度来自只有一个较小部分的完全多部图（@prop:flga-unequal-parts）。下界是 Razborov 定理（@thm:flga-razborov），这里只陈述，不证明。
- $\frac59 \le \pi(K_4^{(3)})$，而旗帜代数给出接近 $0.56$ 的上界。确切值尚是公开问题（@sec:flga-hypergraphs）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{G}$ | 图的类 | @sec:flga-flags |
| $\sigma$, $1_\sigma$ | 类型，以及它的最小旗帜 | @sec:flga-flags |
| $\mathcal{F}^\sigma_\ell$ | 大小为 $\ell$ 的 $\sigma$-旗帜 | @sec:flga-flags |
| $e$, $\alpha_i$ | 一个根及其一个邻点构成的旗帜；带一个根、大小为 3 的旗帜 | @sec:flga-flags |
| $p(F; G)$, $p(F_1, F_2; G)$ | 旗帜的密度；一对旗帜的密度 | @sec:flga-flags |
| $\mathcal{A}^\sigma$ | 旗帜代数 | @sec:flga-algebra |
| $[\![ f ]\!]_\sigma$ | $f$的平均值 | @sec:flga-averaging |
| $D_i$, $\rho$ | 有 $i$ 条边的 3 顶点图；边密度 | @sec:flga-averaging |
| $v(L)$, $B$ | 证书中图的值；界 | @sec:flga-semidefinite |
| $L_1, \dots, L_{14}$ | 5 个顶点的无三角形图 | @sec:flga-pentagons |

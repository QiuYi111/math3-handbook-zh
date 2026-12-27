---
title: 本章小结
---

- 一个LCA群（@def:pont-lca）具有哈尔测度，$L^1(G)$是一个交换巴拿赫代数，它有单位元当且仅当$G$是离散的（@prop:pont-l1-algebra）。
- 对偶群 $\hat G$ 由具有紧开拓扑的特征构成（@def:pont-dual）。它是一个LCA群，同时也是代数 $L^1(G)$ 的特征空间（@prop:pont-gelfand）。
- $\mathbb{R}$和有限群都与它们的对偶群同构，而$\mathbb{T}$与$\mathbb{Z}$互相对偶（@thm:pont-dual-examples）。紧群的对偶群是离散群，反之亦然（@thm:pont-compact-discrete）。乘积的对偶是乘积（@prop:pont-dual-product）。
- 变换 $\hat f(\chi) = \int f \overline{\chi}$（@def:pont-fourier）是 $L^1(G)$的格尔福德变换，且在无穷远处消失（@prop:pont-riemann-lebesgue）。
- 在$\hat G$上的有限正测度，其变换连续且正定（@prop:pont-positive-measure）。逆命题在$\mathbb{R}^n$上于@thm:pont-bochner中证明。
- 在双重测度下，反演和普朗歇尔定理没有其他因子（@thm:pont-inversion, @thm:pont-plancherel）。一个出现在$G$上的因子$c$，对应于$\hat G$上的因子$c^{-1}$。
- $G \cong \hat{\hat G}$由$x \mapsto e_x$给出（@thm:pont-duality）；这里对四个例子的乘积情形证明了它。$G$的子群对应于$\hat G$的商群（@prop:pont-subgroups）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbb{T}$ | 圆群，以角度或模1的数表示 | @sec:pont-lca |
| $f * g$ | 海尔测度的卷积 $G$ | @sec:pont-lca |
| $\hat G$ | $G$的对偶群 | @sec:pont-dual |
| $W(K, \varepsilon)$ | $\varepsilon$ 中在 $K$ 上为 1 的字符 | @sec:pont-dual |
| $\hat f(\chi)$ | 在$G$上的傅里叶变换 | @sec:pont-fourier |
| $e_x$ | 在$x$处的取值，对偶群的一个特征 | @sec:pont-duality |
| $H^\perp$ | 子群 $H$ 的消去子 | @sec:pont-duality |

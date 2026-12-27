---
title: 本章小结
---

- 对于$y^2 = (x - e_1)(x - e_2)(x - e_3)$，其中$e_i$为整数，下降映射把$P$映到$x - e_1$和$x - e_2$模平方的类对（@def:tdsc-descent-map）。它是一个同态，核为$2E(\mathbb{Q})$（@thm:tdsc-descent-hom）。
- 它的像包含在根之差的无平方因子除数的对之中（@thm:tdsc-image-finite），共有$2^{r+2}$个元素（@thm:tdsc-rank-formula）。
- 一对$(d_1, d_2)$被击中，当且仅当它的二覆盖——两个二次曲面的交集——存在有理点（@def:tdsc-covering，@prop:tdsc-covering-point）。搜索发现点（@alg:tdsc-search）。
- 没有实点或没有$p$进点的覆盖也没有有理点（@def:tdsc-locally-soluble）。$\mathbb{Q}_p$中的平方可以模$p$辨认，对$p = 2$则可模 8 辨认（@prop:tdsc-local-test），而@alg:tdsc-grid会执行所有检验。
- 在$y^2 = x^3 - n^2x$上，下降法对$n = 1, 2, 3$的秩为0，对$n = 5, 6, 7$的秩为1（@prop:tdsc-x3-minus-x，@prop:tdsc-n2-n3，@prop:tdsc-n6，@alg:tdsc-rank）。
- 有一个 2 阶有理点时，2-同源下降使用@prop:mord-alpha-hom中的映射$\alpha$和$\bar{\alpha}$、指标公式@prop:mord-index-formula以及四次曲线来代替覆盖。对$y^2 = x^3 + 3x$得到$r = 1$，对$y^2 = x^3 + px$得到$r \leq 2$。
- 塞尔默群是局部可解覆盖的集合（@def:tdsc-selmer）。它模$\delta$的像的商是 Ш$[2]$（@def:tdsc-sha），而$|S^{(2)}(E/\mathbb{Q})|$等于$2^{r+2}$乘以 Ш$[2]$的阶（@thm:tdsc-selmer-sequence）。当$n = 17$时，Ш$[2]$的阶为 4。
- 塞尔默三次曲线$3x^3 + 4y^3 + 5z^3 = 0$在处处局部都有点，但在$\mathbb{Q}$上没有点（@prop:tdsc-selmer-cubic）。一般情形下，目前没有已知算法可以计算秩。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\delta(P)$ | 对于有三个 2 阶有理点的曲线，从$E(\mathbb{Q})$到有理数模平方的类队的下降映射 | @sec:tdsc-map |
| $C_{d_1, d_2}$ | 椭圆曲线的 2-覆盖$C_{d_1, d_2}$，即射影三维空间中两个二次曲面的交 | @sec:tdsc-candidates |
| $S^{(2)}(E/\mathbb{Q})$ | 椭圆曲线的 2-塞尔默群$S^{(2)}(E/\mathbb{Q})$，即 2-覆盖在$\mathbb{R}$上以及每个$\mathbb{Q}_p$上都有点的对 | @sec:tdsc-selmer |

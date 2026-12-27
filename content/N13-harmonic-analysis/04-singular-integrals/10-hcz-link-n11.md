---
title: 链接：N11中的椭圆方程
---

本节展示 N11 如何应用本章的定理。后续内容不再依赖它。

## 系数、区域与边界值 {#sec:hcz-n11-link link=N11}

界@eq:hcz-second-derivatives是针对$\mathbb{R}^n$整个空间上的方程$\Delta u = f$的。对于$L u = \sum_{i,j} a_{ij} \, \partial_i \partial_j u = f$，N11 需要它，其中系数依赖于$x$。令$1 < p < \infty$，令$C = \lVert H \rVert_p^2$，并假设对所有$x$都有$|a_{ij}(x) - \delta_{ij}| \le \eta$，其中$\delta_{ij}$是单位矩阵的元素。对$u \in \mathcal{S}(\mathbb{R}^n)$，令$D$为各范数$\lVert \partial_i \partial_j u \rVert_p$中的最大值。由于$\Delta u = Lu - \sum (a_{ij} - \delta_{ij}) \, \partial_i \partial_j u$，
$$ D \le C \lVert \Delta u \rVert_p \le C \lVert Lu \rVert_p + n^2 \eta \, C D . $$
若$n^2 \eta C \le \frac12$，则$D \le 2C \lVert Lu \rVert_p$。这是N11的第一步。若$a_{ij}$连续，则它们在小球上几乎为常数，通过线性变量替换，可将常数正定矩阵变为单位矩阵。N11连接这样的小球，并处理区域及边界值。它从此取用奇异积分。

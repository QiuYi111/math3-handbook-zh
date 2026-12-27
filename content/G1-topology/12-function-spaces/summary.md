---
title: 本章小结
---

- 点态收敛在$Y^X$上的拓扑是积拓扑，一个网在此拓扑中收敛当且仅当它在每一点上都收敛（@def:fsp-pointwise，@prop:fsp-pointwise-product）。连续映射的点态极限不必连续，且$C([0, 1], \mathbb{R})$在$\mathbb{R}^{[0, 1]}$中稠密。
- 当目标空间是度量空间时，一致度量和紧收敛拓扑分别在整个$X$上和每个紧集上度量映射（@def:fsp-compact-convergence）。点态拓扑是这三种拓扑中最粗的，一致度量拓扑是最细的（@prop:fsp-comparison）。
- $C(X, Y)$上的紧开拓扑以集合$V(K, U)$为子基（@def:fsp-compact-open）。当目标空间是度量空间时，它就是紧收敛拓扑（@thm:fsp-compact-open-metric）；当$Y$是豪斯多夫空间时，它也是豪斯多夫空间（@prop:fsp-hausdorff）。
- 若$X$是局部紧豪斯多夫空间，则赋值映射$C(X, Y) \times X \to Y$是连续的（@def:fsp-evaluation，@thm:fsp-evaluation）。二元连续映射$f$给出到映射空间的连续映射$\hat{f}$；反过来，当第二个因子是局部紧豪斯多夫空间时，反之也成立（@thm:fsp-exponential-law）。
- 同伦把一个映射连续变形为另一个映射（@def:fsp-homotopy）。当$X$是局部紧豪斯多夫空间时，两个映射同伦，当且仅当$C(X, Y)$中有一条路径连接它们（@prop:fsp-homotopy-paths）。
- 在等度连续的函数族上，点态拓扑与紧开拓扑一致（@lem:fsp-equicontinuous-topologies）。当$X$是局部紧豪斯多夫空间时，$C(X, \mathbb{R}^n)$中的一个函数族的闭包是紧的，当且仅当它等度连续且点态有界（@thm:fsp-ascoli）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $C(X, Y)$ | 从 $X$ 到 $Y$ 的连续映射空间，配备紧开拓扑 | @sec:fsp-compact-open |
| $V(K, U)$ | 满足$f(K)$属于$U$的连续映射$f$组成的集合，是紧开拓扑的一个子基础集 | @sec:fsp-compact-open |
| $B_K(f, \varepsilon)$ | 在$K$上$d(f, g)$的上确界小于$\varepsilon$的映射$g$，是紧收敛拓扑的一个基础集 | @sec:fsp-uniform |
| $\operatorname{ev}$ | 赋值映射：$\operatorname{ev}(f, x) = f(x)$ | @sec:fsp-evaluation |
| $\hat{f}$ | 指数律中的映射：把$x$映到映射$y \mapsto f(x, y)$ | @sec:fsp-evaluation |

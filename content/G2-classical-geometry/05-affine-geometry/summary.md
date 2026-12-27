---
title: 本章小结
---

- 仿射空间是点的集合，配备有一组平移向量（@def:afg-affine-space）。点的加权和（权重之和为$1$）是一个点，而仿射基给出唯一的重心坐标（@prop:afg-combination-origin，@thm:afg-barycentric-unique）。
- 仿射子空间是一个点加上一个方向子空间，并且对仿射组合封闭（@def:afg-affine-subspace，@prop:afg-subspace-combinations）。平行的子空间，其方向子空间相互包含（@def:afg-parallel）。
- 仿射映射是线性映射加上一个平移，且仿射基的像能确定它（@def:afg-affine-map，@thm:afg-maps-basis）。$\mathrm{AGL}_n(F) \cong F^n \rtimes \mathrm{GL}_n(F)$（@prop:afg-semidirect），仿射映射保持平行线段的比值（@prop:afg-ratio-kept）。
- $\mathbb{R}^n$上的双射$n \ge 2$，如果它把直线映成直线，那么它是仿射的（@thm:afg-fundamental），因为$\mathbb{R}$的唯一自同构是恒等变换（@lem:afg-real-automorphism）。
- 三条塞瓦线相交或平行，当且仅当有向比的乘积为$1$（@thm:afg-ceva）；三条边所在直线上的点共线，当且仅当该乘积为$-1$（@thm:afg-menelaus）。
- 凸包是凸组合的集合（@def:afg-convex-hull），并且$n + 1$个点就够了（@thm:afg-caratheodory）。任意$n + 2$个点都有一个拉顿划分（@thm:afg-radon）；若一族凸集每$n + 1$个都有公共点，则所有这些凸集都有公共点（@thm:afg-helly）。
- @alg:afg-hull计算平面上$N$个点的凸包，时间复杂度与$N \log N$成正比。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $(x : y : z)$ | 重心坐标与$(x, y, z)$成比例的点 | @sec:afg-ceva-menelaus |
| $\operatorname{aff} X$ | $X$的仿射包 | @sec:afg-subspaces |
| $S \vee T$ | 两个仿射子空间的连接（生成的最小仿射子空间） | @sec:afg-subspaces |
| $\mathrm{AGL}_n(F)$ | $F^n$的仿射群 | @sec:afg-maps |
| $\operatorname{conv} X$ | $X$的凸包 | @sec:afg-convexity |

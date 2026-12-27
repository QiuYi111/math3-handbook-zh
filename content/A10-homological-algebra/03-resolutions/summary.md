---
title: 本章小结
---

- 投射对象与单射对象由态射的提升与延拓定义，且二者互为对偶（@def:resl-projective-injective）。一个精确函子的右伴随保持单射对象（@prop:resl-adjoint）。
- 一个分解用一个复形替换对象，并带一个拟同构。态射可提升到分解之间，且在同伦意义下唯一（@thm:resl-comparison）。因此，对每个加法函子$F$，$F(P)$的上同调只依赖于该对象（@prop:resl-invariant）。
- 短正合序列两端的分解可给出中间项的分解，其微分中多出一项$\theta$（@thm:resl-horseshoe）。
- 层有足够多的单射对象，这由摩天楼层的乘积得到（@thm:resl-sheaves）；但在直线上，层没有足够多的投射对象（@prop:resl-no-projectives）。
- 下有界复形存在到某个下有界的单射对象复形的拟同构（@thm:resl-complex-injective）。在这样的复形之间，拟同构是同伦等价（@thm:resl-injective-qis）。
- 投射维数可从任一分解读出（@thm:resl-syzygy）。域$k$在$k[x]$上的维数为$1$，在$k[x, y]$上的维数为$2$，在$k[x]/(x^2)$上的维数为$\infty$。
- 每个模都有单射包络，且在同构意义下唯一（@thm:resl-hull）。包络给出极小单射分解，它是其他任一单射分解的直接和项。

## 记号

| 记号 | 含义 | 节 |
| --- | --- | --- |
| $P_n$ | 投射分解中次数为$-n$的项 | @sec:resl-objects |
| $\mathbb{Z}_U$ | 常值层的一个子层，它在开集$U$外的茎为 0 | @sec:resl-enough-injectives |
| $\Omega_n(P)$ | 分解$P$中的第$n$个合冲 | @sec:resl-length |
| $\operatorname{pd} M$ | 模的射影维数 | @sec:resl-length |
| $\operatorname{id} M$ | 模的单射维数 | @sec:resl-length |
| $E(M)$ | 模的单射包络 | @sec:resl-hulls |

---
title: 本章小结
---

- 三角范畴有移位和区分三角形，满足公理 TR1 到 TR4（@def:tria-triangulated）。函子$\operatorname{Hom}(W, -)$和$\operatorname{Hom}(-, W)$从一个三角形导出长正合序列（@prop:tria-long-exact）。
- 三角形的第三个对象在同构意义下唯一，但同构不唯一（@prop:tria-five）。每个单态都可分裂（@prop:tria-mono-splits）。
- $\mathsf{K}(\mathcal{A})$由锥三角形给出三角结构，并给出了八面体的显式映射（@thm:tria-homotopy-category）。
- 一个三角函子的伴随也是三角的（@thm:tria-adjoint）。
- 有了分数演算，$\mathcal{C}[S^{-1}]$中的每个态射都是一条屋顶，而$Q(f) = 0$意味着对某个$t \in S$有$ft = 0$成立（@thm:tria-fractions）。
- $\mathcal{T}/\mathcal{N}$是三角范畴，而$\mathcal{N}$中对象的直和项恰好成为$0$（@thm:tria-verdier-quotient，@prop:tria-verdier-kernel）。
- 锥不是$\mathsf{K}(\mathsf{Ab})$上的函子（@prop:tria-cone-not-functor）。望远镜取代了序列的余极限（@def:tria-hocolim）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{T}$ | 三角范畴 | @sec:tria-axioms |
| $K_0(\mathcal{T})$ | 三角范畴的格罗滕迪克群 | @sec:tria-homological |
| $\mathcal{C}[S^{-1}]$ | $\mathcal{C}$在$S$处的局部化 | @sec:tria-fractions |
| $\mathcal{N}$, $S_{\mathcal{N}}$ | 一个三角子范畴，以及其中具有第三个对象的态射 | @sec:tria-verdier |
| $\mathcal{T}/\mathcal{N}$ | Verdier 商 | @sec:tria-verdier |
| $\operatorname{hocolim} X_n$ | 一个序列的同伦余极限 | @sec:tria-limits |

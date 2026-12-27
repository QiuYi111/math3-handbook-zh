---
title: 本章小结
---

- 一个不可数的$\kappa$若存在一个在$\kappa$上的非主超滤子，且该超滤子对少于$\kappa$个集合的交集封闭（@def:msbl-measurable），则称其为可测的。具有可数完全性的最小基数是可测的（@prop:msbl-least）。
- 每一个可测基数都是不可达的（@thm:msbl-inaccessible），在其之下有$\kappa$个不可达基数（@prop:msbl-many-inaccessibles）。
- 每一个可测基数都有一个正常超滤子（@thm:msbl-normal）。对于一个正常$U$，对$\kappa$的有限子集进行少于$\kappa$种颜色的着色，在$U$中的某个集合上是同质的（@thm:msbl-rowbottom）。
- 一个公式在$\operatorname{Ult}(\mathbf{V}, U)$中为真，当且仅当它在一大组点上为真（@thm:msbl-los）。超幂是良基础的，当且仅当$U$是可数完备的（@thm:msbl-ultrapower-wf）。
- 可测基数等同于初等嵌入的临界点$j : \mathbf{V} \to M$（@thm:msbl-embedding）。类$M$包含其所有长度为$\kappa$的序列，但不包含$U$（@prop:msbl-closure）。
- 如果存在可测基数，那么$\mathbf{V} \ne \mathbf{L}$（@thm:msbl-scott），只有可数多个实数属于$\mathbf{L}$（@thm:msbl-reals-of-l），且$\omega_1$在$\mathbf{L}$（@cor:msbl-omega-one）中是不可达的。
- 以少于 $\kappa$ 个条件进行强迫，会保持 $\kappa$ 可测（@thm:msbl-levy-solovay）。因此可测基数不会决定连续统假设（@cor:msbl-ch）。
- 强、伍德因和超可压缩基数要求 $M$ 更接近于 $\mathbf{V}$（@def:msbl-large）。最佳情形 $M = \mathbf{V}$ 是不可能的（@thm:msbl-kunen）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $f <_U g$ | $f(\xi) < g(\xi)$ 在 $U$ 的集合上 | @sec:msbl-normal |
| $[A]^n$ | $A$的包含$n$个元素的子集的集合 | @sec:msbl-normal |
| $[A]^{<\omega}$ | $A$的所有有限子集的集合 | @sec:msbl-normal |
| $[f]$ | 超幂中由$f$表示的元素 | @sec:msbl-ultrapower |
| $\operatorname{Ult}(\mathbf{V}, U)$ | 由$U$构造的宇宙超幂 | @sec:msbl-ultrapower |
| $c_x$ | 值为$x$的常数函数 | @sec:msbl-ultrapower |
| $j$ | 一个从$\mathbf{V}$到类$M$的初等嵌入 | @sec:msbl-embedding |
| $\operatorname{crit}(j)$ | 兰兰的临界点，$j$中$j$移动的最小序数 | @sec:msbl-embedding |
| $U_j$ | 超滤子 $\{X \subseteq \kappa : \kappa \in j(X)\}$ | @sec:msbl-embedding |
| $0^\#$ | 零尖，$\omega$不可区分序数的理论对于$\mathbf{L}$ | @sec:msbl-reals-of-l |

---
title: 本章小结
---

- 一个元素$f \in A$是定义在$\operatorname{Spec} A$上的函数，其值为$f(x) \in \kappa(x)$（@def:aff-residue-field）。它在所有点上取值为$0$，当且仅当它是幂零的。
- $\operatorname{Spec}\mathbb{Z}[x]$是从$\mathbb{Q}$到所有$\mathbb{F}_p$上的仿射直线组成的族（@fig:aff-zx）。
- $D(f)$上的函数是分数$a/f^n$。环$A_f$仅依赖于集合$D(f)$（@lem:aff-canonical）。
- 在重叠处相等的分数可以粘合，依据是关系$1 = \sum_i c_if_i^N$（@thm:aff-exact，@alg:aff-glue）。
- $\operatorname{Spec} A$是一个局部环空间，其全局函数为$A$，其茎为$A_{\mathfrak{p}}$（@thm:aff-structure-sheaf）。
- 态射$X \to \operatorname{Spec} A$就是环同态$A \to \Gamma(X, \mathcal{O}_X)$（@thm:aff-adjunction）。所以仿射概形与环是对偶的（@cor:aff-duality）。
- 闭子概形$\operatorname{Spec} A/I$记住的是理想，而不只是它的零点（@prop:aff-closed）。交集的理想是$I + J$，并且它保留了相切的信息（@ex:aff-tangent-line）。
- 不含原点的平面不是仿射的（@prop:aff-punctured）。
- $y$的纤维具有环$B \otimes_A \kappa(y)$（@prop:aff-fibre）。若$B$的秩为$n$，则每个纤维上的点，按长度和次数计数，得到$n$（@prop:aff-fibre-degree）。

## 符号

| 符号 | 含义 | 小节 |
| --- | --- | --- |
| $\kappa(x)$、$f(x)$ | $x$的剩余域，以及$f$在其中的值 | @sec:aff-points |
| $S(U)$ | $A$中在$U$上没有零点的元素 | @sec:aff-structure-sheaf |
| $\mathcal{O}_{\operatorname{Spec} A}$ | 结构层，在$D(f)$上取值$A_f$ | @sec:aff-structure-sheaf |
| $u_X$ | 典范映射$X \to \operatorname{Spec}\Gamma(X, \mathcal{O}_X)$ | @sec:aff-duality |
| $R[\varepsilon]$ | 对偶数，$\varepsilon^2 = 0$ | @sec:aff-nilpotents |

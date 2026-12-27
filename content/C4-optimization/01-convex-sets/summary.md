---
title: 本章小结
---

- 集合是凸的，指它包含任意两点之间的线段，从而包含其点的每个凸组合（@def:cvxs-convex-combination，@lem:cvxs-combinations）。交集、仿射像与原像、和与积都保持凸性（@prop:cvxs-operations）。
- 凸包是所有凸组合的集合；在$\mathbb{R}^n$中，$n + 1$个点的组合就够了（@def:cvxs-convex-hull，@prop:cvxs-hull-combinations，@thm:cvxs-caratheodory）。紧集的凸包是紧的（@prop:cvxs-hull-compact）。非空凸集在其仿射包中有非空的相对内部（@def:cvxs-affine-hull，@def:cvxs-relative-interior）。
- 有限生成的锥是闭的，其点是线性无关生成元的组合（@lem:cvxs-caratheodory-cone，@prop:cvxs-cone-closed）。对偶锥$K^*$由与$K$的内积非负的向量组成；正象限、二阶锥和半正定锥都是自对偶的（@def:cvxs-dual-cone，@prop:cvxs-self-dual）。
- 对非空闭凸集中的每个点，都有唯一最近点$P_C(y)$，其特征由钝角不等式$\langle y - P_C(y), z - P_C(y) \rangle \le 0$刻画，且$P_C$是非扩张的（@thm:cvxs-projection，@prop:cvxs-nonexpansive）。到盒子、球、半空间和仿射集的投影都有闭式表达，而到单纯形的投影是通过排序找到的阈值（@prop:cvxs-simplex-projection，@alg:cvxs-project-simplex）。
- 投影可把一点与闭凸集严格分离。因此，闭凸集是包含它的所有半空间的交集，闭凸锥等于它的二对偶（@thm:cvxs-separation，@prop:cvxs-intersection-halfspaces，@prop:cvxs-bidual-cone）。凸集在每个边界点处都有支撑超平面，两个不相交的凸集可以分离（@thm:cvxs-supporting，@prop:cvxs-disjoint-separation）。
- Farkas引理：$Ax = b$有解且$x \ge 0$，或存在$y$使$A^{\mathsf T} y \ge 0$且$b^{\mathsf T} y < 0$，二者从不同时成立（@thm:cvxs-farkas）。非负最小二乘可找出这个证书（@alg:cvxs-nnls-cone）。针对$Ax \le b$的形式和Gordan定理随之可得（@cor:cvxs-farkas-inequalities，@cor:cvxs-gordan）。
- 多面体$\{ Ax \le b \}$中的点是极点，当且仅当在该点有$n$个线性无关的约束是活跃的。因此极点有限多个，且不含直线的多面体至少有一个极点（@prop:cvxs-extreme-active，@prop:cvxs-pointed，@alg:cvxs-vertices）。紧凸集是其极点的凸包，有界多面体恰好是多胞形（@thm:cvxs-minkowski，@prop:cvxs-minkowski-weyl-bounded）。

## 符号表

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $[x, y]$ | 由满足$0 \le t \le 1$的点$(1 - t) x + t y$构成的线段 | @sec:cvxs-sets |
| $\Delta_n$ | 标准单纯形 $\{ x \in \mathbb{R}^n : x \ge 0 , \ x_1 + \dots + x_n = 1 \}$ | @sec:cvxs-sets |
| $\mathcal{Q}_n$ | 二阶锥$\{ (x, t) \in \mathbb{R}^{n} \times \mathbb{R} : \lVert x \rVert \le t \}$ | @sec:cvxs-sets |
| $\mathbb{S}^n$, $\mathbb{S}^n_+$ | 对称 $n \times n$ 矩阵，以及正半定矩阵构成的锥 | @sec:cvxs-sets |
| $\operatorname{conv} X$ | 一个集合的凸包 $X$ | @sec:cvxs-hulls |
| $\operatorname{aff} X$、$\operatorname{ri} C$ | 集合$X$的仿射包，以及凸集$C$的相对内部 | @sec:cvxs-hulls |
| $\operatorname{cone} S$ | 由一个集合生成的凸锥 $S$ | @sec:cvxs-cones |
| $K^*$ | 一个集合的对偶锥 $K$ | @sec:cvxs-cones |
| $P_C(y)$ | 点$y$在闭凸集$C$上的投影 | @sec:cvxs-projection |
| $\operatorname{ext} C$ | 凸集$C$的全体极点 | @sec:cvxs-polyhedra |

---
title: 本章小结
---

- $\mathbb{R}^n$中的一个点是一个实数列表$(x_1, \dots, x_n)$。像向量一样，我们逐坐标相加这些点，并将它们乘以数，每个点都是$x_1 \mathbf{e}_1 + \dots + x_n \mathbf{e}_n$。
- 欧几里得范数$\lVert \mathbf{x} \rVert = \sqrt{x_1^2 + \dots + x_n^2}$是向量的长度。柯西-施瓦茨不等式$|\mathbf{x} \cdot \mathbf{y}| \le \lVert \mathbf{x} \rVert \lVert \mathbf{y} \rVert$给出三角不等式（@prop:rn-cauchy-schwarz-sums）。
- 对于两个不同的点，距离$d(\mathbf{x}, \mathbf{y}) = \lVert \mathbf{x} - \mathbf{y} \rVert$是正的，并且具有对称性，即交换两个点后距离不变，并且满足三角不等式（@prop:rn-distance-rules）。每个坐标的差的绝对值都不超过该距离。
- 范数是满足长度三条规则的一个函数。最大范数$\lVert \mathbf{x} \rVert_\infty$和1-范数$\lVert \mathbf{x} \rVert_1$都是范数，并且$\lVert \mathbf{x} \rVert_\infty \le \lVert \mathbf{x} \rVert \le \lVert \mathbf{x} \rVert_1 \le n \lVert \mathbf{x} \rVert_\infty$（@prop:rn-norm-inequalities）。
- $\mathbb{R}^n$上任意两种范数都是等价的（@thm:norms-equivalent）。因此下一章中的极限、开集和连续性都不依赖于范数。在函数空间上，这一点不成立。
- 算子范数$\lVert T \rVert$是线性映射的最大拉伸$\lVert T\mathbf{x} \rVert / \lVert \mathbf{x} \rVert$。它不超过弗罗贝尼乌斯范数，且等于最大的奇异值。它满足$\lVert ST \rVert \le \lVert S \rVert \lVert T \rVert$（@prop:rn-operator-norm-rules）。
- 每一个从$\mathbb{R}^n$到$T$的线性映射都满足$\lVert T\mathbf{x} - T\mathbf{y} \rVert \le \lVert T \rVert \lVert \mathbf{x} - \mathbf{y} \rVert$，因此它是连续的（@prop:linear-maps-continuous）。
- 满足$\mathbf{a} \ne \mathbf{0}$的超平面$\mathbf{a} \cdot \mathbf{x} = b$的维数为$n - 1$，其法向量为$\mathbf{a}$。点$\mathbf{q}$到它的距离为$|\mathbf{a} \cdot \mathbf{q} - b| / \lVert \mathbf{a} \rVert$（@prop:rn-distance-hyperplane）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbb{R}^n$ | $n$个实数的列表的空间 | @sec:rn-points |
| $\mathbf{e}_i$ | $\mathbb{R}^n$的第$i$个标准基向量 | @sec:rn-points |
| $\lVert \mathbf{x} \rVert$ | 向量的欧几里得范数，其长度 | @sec:rn-norm |
| $d(\mathbf{x}, \mathbf{y})$ | 两点在$\mathbb{R}^n$中的欧几里得距离，即它们差的范数 | @sec:rn-norm |
| $\lVert \mathbf{x} \rVert_\infty$ | 向量的最大范数，坐标绝对值的最大值 | @sec:rn-other-norms |
| $\lVert \mathbf{x} \rVert_1$ | 向量的1-范数，坐标绝对值之和 | @sec:rn-other-norms |
| $\lVert T \rVert$ | 线性映射的算子范数，其最大的拉伸程度 | @sec:rn-linear-maps |

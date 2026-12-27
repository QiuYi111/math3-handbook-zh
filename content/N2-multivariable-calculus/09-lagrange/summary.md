---
title: 本章小结
---

- 约束极值是$f$在集合$S$中的最大或最小值，通常是一个等值线集$\{g = c\}$（@def:constrained-extremum）。在这样的点上，$f$的梯度不一定为零，但它与通过该点的$S$中每条曲线的速度方向垂直（@prop:lag-curve-velocity）。
- 若$f$在$\{g = c\}$上的$\mathbf{a}$处有局部极值，且$\nabla g(\mathbf{a}) \ne \mathbf{0}$，则存在一个数$\lambda$使$\nabla f(\mathbf{a}) = \lambda \nabla g(\mathbf{a})$成立，这个数叫拉格朗日乘子（@thm:lagrange-one-constraint，@def:lagrange-multiplier）。证明用隐函数定理把等值集写成一个函数的图像。
- 候选点是拉格朗日函数$L = f - \lambda (g - c)$的临界点，以及满足$\nabla g = \mathbf{0}$的点。该规则在第二种类型的点上不给出候选点，且这些点可能是极值点（@pit:lag-degenerate）。
- 有$m$个约束，且它们（这些约束）的梯度在$\mathbf{a}$处线性无关时，$\nabla f(\mathbf{a})$是这些梯度的线性组合（共有$m$个梯度）（@thm:lagrange-several-constraints）。证明表明$\nabla f(\mathbf{a})$与$D\mathbf{g}(\mathbf{a})$的零空间正交，因此它位于行空间中。
- 乘数是极值随水平$c$（@prop:lag-multiplier-rate）变化的速率。
- 乘子法用于求椭球内的最大长方体、求曲线上最近的点，并证明均值不等式（@prop:lag-am-gm）。$\mathbf{x} \cdot A\mathbf{x}$在单位球上的极值是对称矩阵$A$的最大和最小特征值，在相应的特征向量处取到（@prop:rayleigh-quotient-extremum）。
- 在区域$g \le c$上，极值点是内部的临界点或边界上的点。边界上的最大值满足$\lambda \ge 0$，最小值满足$\lambda \le 0$（@prop:lag-boundary-sign）。Karush、Kuhn 和 Tucker 条件把这一结论推广到多个不等式的情形（@rem:lag-kkt）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $L$ | $f$与约束$g = c$的拉格朗日函数 | @sec:lag-theorem |

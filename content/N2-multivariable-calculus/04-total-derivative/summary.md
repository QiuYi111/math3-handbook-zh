---
title: 本章小结
---

- 偏导数$\partial_i f(\mathbf{a})$是$t \mapsto f(\mathbf{a} + t\mathbf{e}_i)$在0处的导数，方向导数$D_{\mathbf{u}} f(\mathbf{a})$是$t \mapsto f(\mathbf{a} + t\mathbf{u})$在0处的导数（@def:partial-derivative，@def:directional-derivative）。你通过保持其他变量不变来计算$\partial f / \partial x$。
- 一个函数可以在某点处存在所有偏导数，却在该点不连续，例如$xy/(x^2 + y^2)$在原点（@ex:tot-bad-function）。它甚至可以存在所有方向导数却仍不连续，例如$x^2y/(x^4 + y^2)$（@ex:tot-all-directions）。
- 若存在线性映射$D\mathbf{f}(\mathbf{a})$，使得$\mathbf{f}(\mathbf{a} + \mathbf{h}) = \mathbf{f}(\mathbf{a}) + D\mathbf{f}(\mathbf{a})\mathbf{h} + \lVert \mathbf{h} \rVert \, \boldsymbol{\varepsilon}(\mathbf{h})$，其中$\boldsymbol{\varepsilon}(\mathbf{h}) \to \mathbf{0}$（@def:total-derivative），则称映射$\mathbf{f}$在$\mathbf{a}$处可微。这个线性映射是唯一的（@thm:total-derivative-unique），且可微映射是连续的（@prop:differentiable-continuous-rn）。
- 一个可微映射具有所有方向导数，且$D_{\mathbf{u}} \mathbf{f}(\mathbf{a}) = D\mathbf{f}(\mathbf{a})\mathbf{u}$关于$\mathbf{u}$（@prop:tot-directional-linear）是线性的。一个映射可微当且仅当每个坐标都可微（@prop:tot-coordinates）。
- $D\mathbf{f}(\mathbf{a})$的矩阵是雅可比矩阵$J_{\mathbf{f}}(\mathbf{a})$，其元素为$\partial_j f_i(\mathbf{a})$（@def:jacobian-matrix，@thm:jacobian-represents-derivative）。在极坐标下，其行列式为$r$。
- 如果所有偏导数在$U$上存在且连续，则该映射在$U$（@thm:c1-implies-differentiable）上可微。证明沿坐标轴进行，并在每一段上使用中值定理。逆命题不成立（@pit:tot-c1-not-necessary）。
- 梯度$\nabla f(\mathbf{a})$是偏导数的向量，且$D_{\mathbf{u}} f(\mathbf{a}) = \nabla f(\mathbf{a}) \cdot \mathbf{u}$（@def:gradient，@prop:directional-from-gradient）。梯度指向最陡上升方向，其斜率$\lVert \nabla f(\mathbf{a}) \rVert$（@thm:gradient-steepest），且与等值线垂直。
- 在曲面 $z = f(x, y)$ 上点 $(a, b, f(a, b))$ 处的切平面是 $z = f(a, b) + f_x(a, b)(x - a) + f_y(a, b)(y - b)$（@def:tangent-plane）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\partial_i f(\mathbf{a})$ | 点处$f$对第$i$个变量的偏导数 | @sec:tot-partial |
| $D_{\mathbf{u}} f(\mathbf{a})$ | 点处沿向量 $\mathbf{u}$ 的 $f$ 的方向导数 | @sec:tot-partial |
| $D\mathbf{f}(\mathbf{a})$ | 映射在一点的全导数，是线性映射 | @sec:tot-derivative |
| $J_{\mathbf{f}}(\mathbf{a})$ | 在一点处映射的雅可比矩阵，其偏导数组成的矩阵 | @sec:tot-jacobian |
| $\nabla f(\mathbf{a})$ | 实值函数在一点的梯度，其偏导数构成的向量 | @sec:tot-gradient |

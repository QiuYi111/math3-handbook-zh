---
title: 本章小结
---

- $\mathbf{F} = (P, Q, R)$ 的旋度是 $(R_y - Q_z, \ P_z - R_x, \ Q_x - P_y)$，散度是 $P_x + Q_y + R_z$（@def:curl，@def:divergence）。用 $\nabla = (\partial_x, \partial_y, \partial_z)$ 表示时，它们分别是 $\nabla \times \mathbf{F}$ 和 $\nabla \cdot \mathbf{F}$。角速度为 $\boldsymbol{\omega}$ 的旋转，其旋度是 $2\boldsymbol{\omega}$；场 $\mathbf{x}$ 的散度为 3。
- 旋度沿 $\mathbf{n}$ 的分量，是垂直于 $\mathbf{n}$ 的小圆盘上的单位面积环流；散度是从小立方体（@eq:sg-curl-limit，@eq:sg-div-limit）流出的单位体积通量。
- 斯托克斯定理对一个区域的表述：$\oint_{\partial S} \mathbf{F} \cdot d\mathbf{r} = \iint_S \operatorname{curl} \mathbf{F} \cdot d\mathbf{S}$，其中边界是矩形边界的像（@thm:stokes-patch）。证明将线积分拉回矩形并应用格林定理。
- 有向曲面的边界得到诱导方向：当法向量 $\mathbf{n}$ 指向你时，你沿边界行走，曲面始终在你的左侧（@def:sg-induced-orientation）。斯托克斯定理对由若干片拼成的曲面成立，因为内部边界相互抵消（@thm:stokes-surface）。边界相同的曲面，旋度的通量相同；旋度从闭合曲面流出的通量为 0。
- 长方体上的高斯定理可由微积分基本定理和富比尼定理得到（@thm:gauss-box）。同样的证明也适用于简单立体，即从三个方向看都夹在两个函数图像之间的区域（@thm:gauss-elementary）。
- 散度定理 $\iint_{\partial E} \mathbf{F} \cdot \mathbf{n} \, dS = \iiint_E \operatorname{div} \mathbf{F} \, dV$ 适用于边界由带外法向量的面片构成的立体，要求场在整个立体上属于 $C^1$ 类（@thm:gauss-general）。内部有奇点的场，例如反平方场，可能有散度看不到的通量。
- 高斯定律：电场从闭合曲面流出的通量，等于曲面内电荷的 $4\pi$ 倍（@prop:sg-gauss-law）。其局部形式为 $\operatorname{div} \mathbf{E} = 4\pi\rho$。质量守恒给出连续性方程 $\rho_t + \operatorname{div}(\rho \mathbf{u}) = 0$，热传导给出热方程 $\kappa T_t = k \Delta T$（@eq:sg-continuity，@eq:sg-heat）。
- 梯度的旋度是 $\mathbf{0}$，旋度的散度为 0（@prop:curl-grad-zero，@prop:div-curl-zero）。在长方体上，每个旋度为 $\mathbf{0}$ 的场都是某个梯度的场，每个散度为 0 的场都是某个旋度的场（@thm:poincare-lemma，@prop:sg-vector-potential）。在有孔的区域上这不成立，角度场和反平方场就是例子。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{curl} \mathbf{F}$ | 空间中向量场的旋度，$(R_y - Q_z, P_z - R_x, Q_x - P_y)$ | @sec:sg-curl-div |
| $\nabla \times \mathbf{F}$ | 空间中向量场 $\mathbf{F}$ 的旋度，用梯度算子表示 | @sec:sg-curl-div |
| $\nabla \cdot \mathbf{F}$ | 向量场的散度 $\mathbf{F}$，用梯度算子表示 | @sec:sg-curl-div |

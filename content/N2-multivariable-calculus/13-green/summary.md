---
title: 本章小结
---

- 区域$\partial D$的正向边界，是使路径左侧为$D$的方向：外边界逆时针，孔洞四周的曲线顺时针（@def:positively-oriented-boundary）。向量场$\mathbf{F} = (P, Q)$的标量旋度为$\operatorname{curl} \mathbf{F} = Q_x - P_y$（@def:scalar-curl）。
- 格林公式说，若向量场在包含$D$的开集上属于$C^1$类，则有$\int_{\partial D} P \, dx + Q \, dy = \iint_D (Q_x - P_y) \, dA$。对矩形而言，它可由对每条线应用微积分基本定理以及富比尼定理（@thm:green-rectangle）推出。
- 同样的证明适用于一个初等区域，该区域位于两个在$x$轴上的图形之间，且位于两个在$y$轴上的图形之间（@def:elementary-region，@thm:green-elementary）。
- 对于被分割成基本部分的区域，内边界的线积分相互抵消，因为两个部分沿同一条边方向相反（@prop:green-pieces）。对于环形区域，这得到$\int_{C_2} - \int_{C_1} = \iint_A \operatorname{curl} \mathbf{F} \, dA$。
- 一条简单的闭合曲线将平面分为内部和外部（@thm:jordan-curve），格林公式适用于一条分段$C^1$的简单闭合曲线所围成的内部区域，允许有孔洞（@thm:green-general）。
- 角度的向量场标量旋度为0，但绕原点每条简单闭合曲线的积分$2\pi$不为零；它在原点处没有定义，所以格林公式在那里不适用（@prop:green-angle-field）。
- 区域面积是 $\int_{\partial D} x \, dy = -\int_{\partial D} y \, dx = \tfrac{1}{2} \int_{\partial D} x \, dy - y \, dx$（@prop:area-line-integral）。对多边形，这给出鞋带公式 $\tfrac{1}{2} \sum (x_i y_{i+1} - x_{i+1} y_i)$（@prop:shoelace，@alg:shoelace）。求积仪用机械方式计算同一种线积分。
- 环量 $\int_{\partial D} \mathbf{F} \cdot \mathbf{T} \, ds$ 是标量旋度的积分，通量 $\int_{\partial D} \mathbf{F} \cdot \mathbf{n} \, ds$ 是散度 $\operatorname{div} \mathbf{F} = P_x + Q_y$ 的积分（@def:flux-plane、@def:divergence-plane、@prop:green-flux-form）。标量旋度是单位面积上的环量，散度是单位面积上的通量。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{curl} \mathbf{F}$ | 向量场 $\mathbf{F}$ 的旋度；在平面中，对 $\mathbf{F} = (P, Q)$，它是函数 $Q_x - P_y$ | @sec:green-rectangle |
| $\operatorname{div} \mathbf{F}$ | 向量场的散度 $\mathbf{F}$，其各坐标偏导数之和 | @sec:green-flux |

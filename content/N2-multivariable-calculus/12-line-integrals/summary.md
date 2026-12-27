---
title: 本章小结
---

- 开集$U \subseteq \mathbb{R}^n$上的向量场是一个映射$\mathbf{F} \colon U \to \mathbb{R}^n$，它在每一点处给出一个箭头（@def:vector-field）。流线是一条曲线，它在每个时刻的速度等于该位置上的箭头（@def:flow-line）。重力场是中心场：它指向中心，且其大小只取决于距离（@ex:li-gravity）。
- 如果一条曲线连续，并且在划分的每一段上属于$C^1$类，那么它是分段光滑的（@def:piecewise-smooth-curve）。关于弧长的线积分是$\int_{\boldsymbol{\gamma}} f \, ds = \int_a^b f(\boldsymbol{\gamma}(t)) \lVert \boldsymbol{\gamma}'(t) \rVert \, dt$（@def:line-integral-scalar）。它给出围栏的面积和细金属丝的质量。
- 向量场的线积分是$\int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = \int_a^b \mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) \, dt$（@def:line-integral-vector）。它是力$\mathbf{F}$沿曲线所做的功。它关于$\mathbf{F}$是线性的，并且可以按曲线的各段相加（@prop:li-rules）。端点相同的两条路径可能给出不同的值（@ex:li-two-paths）。不要混淆$ds$和$d\mathbf{r}$（@pit:li-ds-or-dr）。
- 参数变换若保持方向，则两个积分都不变。若改变方向，则$\int \mathbf{F} \cdot d\mathbf{r}$变号，而$\int f \, ds$不变（@thm:line-integral-reparametrization）。轨迹相同的两条不同曲线不一定给出相同的值（@pit:li-not-reparametrization）。
- 梯度定理：$\int_{\boldsymbol{\gamma}} \nabla f \cdot d\mathbf{r} = f(\boldsymbol{\gamma}(b)) - f(\boldsymbol{\gamma}(a))$（@thm:gradient-theorem）。中心场$g(\lVert \mathbf{x} \rVert) \, \mathbf{x} / \lVert \mathbf{x} \rVert$是梯度场（@prop:li-central）。对于有势能的力，动能加势能保持不变（@rem:li-energy）。
- 如果场是某个势函数的梯度，它就是保守场（@def:conservative-field）。在路径连通的开集上，这恰好等价于线积分只依赖于端点，或者每条闭合曲线的积分为0（@thm:conservative-iff-path-independent）。$C^1$类保守场是闭场：$\partial F_i / \partial x_j = \partial F_j / \partial x_i$（@prop:li-conservative-closed）。在星形集上，闭场是保守场，并且沿从中心出发的线段积分可得到势函数（@thm:poincare-lemma）。
- 角向量场$\mathbf{A} = (-y, x) / (x^2 + y^2)$在去掉原点的平面中是闭场，但它沿单位圆的积分为$2\pi$，所以它不是保守场（@prop:angle-form-not-exact）。当集合有洞时，闭场不一定是保守场（@pit:li-closed-not-enough）。
- 绕数$w(\boldsymbol{\gamma}, \mathbf{p}) = \frac{1}{2\pi} \oint_{\boldsymbol{\gamma}} \mathbf{A}_{\mathbf{p}} \cdot d\mathbf{r}$表示一条闭合曲线绕$\mathbf{p}$转了多少圈（@def:winding-number）。它是一个整数（@thm:winding-integer）。曲线反向时它变号；对于远离曲线的点，它为0（@prop:li-winding-rules）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $ds$ | 曲线的弧长元素，速度乘以 dt | @sec:li-integrals |
| $d\mathbf{r}$ | 曲线的向量线元，速度乘以 dt | @sec:li-integrals |
| $\oint$ | 沿闭合曲线的线积分 | @sec:li-reparametrization |
| $\mathbf{A}$ | 去掉原点的平面上的角向量场$(-y, x)/(x^2 + y^2)$ | @sec:li-winding |
| $w(\gamma, \mathbf{p})$ | 闭合曲线绕某点的绕数 | @sec:li-winding |

---
title: 变量替换
---

半径为$R$的圆盘面积是一个二重积分，由富比尼定理化为$\int_{-R}^{R} 2\sqrt{R^2 - x^2} \, dx$，而这个积分需要三角代换。在极坐标下，圆盘是矩形$0 \le r \le R$、$0 \le \theta \le 2\pi$，面积一行就写成$\int_0^{2\pi} \int_0^R r \, dr \, d\theta = \pi R^2$。新的东西是因子$r$。在$(r, \theta)$平面中，边长分别为$dr$和$d\theta$的小矩形映为$(x, y)$平面中的一个小曲边块，边长约为$dr$和$r \, d\theta$，所以面积增大了$r$倍（@fig:cov-polar-area-element）。

::: figure fig:cov-polar-area-element {fig=n2-polar-area-element width=0.6}
极坐标网格，由圆$r = \text{const}$和射线$\theta = \text{const}$组成。阴影的极坐标矩形$r \le \rho \le r + \Delta r$、$\theta \le \phi \le \theta + \Delta\theta$的两边约为$\Delta r$和$r \, \Delta\theta$，所以面积约为$r \, \Delta r \, \Delta\theta$。当$\Delta r$和$\Delta\theta$相同时，离原点越远的极坐标矩形越大。
:::

在一元情形下，代换法则为$\int_{\varphi(a)}^{\varphi(b)} f(x) \, dx = \int_a^b f(\varphi(t)) \, \varphi'(t) \, dt$。因子$\varphi'(t)$是$\varphi$在$t$附近拉伸长度的速率。在多元情形下，映射$\boldsymbol{\Phi}$把小盒子拉伸成近似平行体，衡量体积变化的因子是$|\det J_{\boldsymbol{\Phi}}|$，即雅可比行列式的绝对值。本章的定理说：
$$ \int_{\boldsymbol{\Phi}(D)} f = \int_D (f \circ \boldsymbol{\Phi}) \, |\det J_{\boldsymbol{\Phi}}| . $$

先从线性映射开始，A1 已证明其体积乘了$|\det A|$，再过渡到积分。然后陈述$C^1$类、且具有$C^1$逆的映射的定理并证明：小盒子映到接近导数的平行体的集合。本章其余部分都使用这个定理。极坐标用几行就给出$e^{-x^2 - y^2}$在整个平面上的积分，从而给出$\int e^{-x^2} \, dx = \sqrt\pi$的第二个证明。柱坐标和球坐标处理柱体、锥体和球。一个递推公式给出$\mathbb{R}^n$中球的体积，它随维数增大到 5 维，然后减到 0。最后，线性变换给出$e^{-\mathbf{x} \cdot A \mathbf{x}}$在$\mathbb{R}^n$上的积分，即$n$维正态分布的常数。

## 目标

学完本章后，你可以：

- 计算一个集合在线性映射下的像的体积，以及在积分中通过线性映射进行变量替换；
- 陈述变量替换定理，解释因子$|\det J_{\boldsymbol{\Phi}}|$，并理解证明过程。
- 在极坐标、柱坐标和球坐标下计算二重积分和三重积分。
- 用极坐标下的二重积分，计算$e^{-x^2}$在直线上的积分。
- 计算单位球在$\mathbb{R}^n$中的体积，并解释为何该体积趋于 0。
- 对对称正定矩阵，计算$\mathbb{R}^n$上的高斯积分。

## 前置知识

需要第 10 章的乔丹可测集上的积分与富比尼定理（@def:jordan-measurable、@def:integral-over-region、@thm:fubini-box、@thm:fubini-region），以及广义积分（@sec:mult-improper）。第 4 章需要雅可比矩阵（@def:jacobian-matrix）；第 5 章需要链式法则（@thm:chain-rule-rn）以及极坐标映射和球坐标映射（@def:polar-map、@def:spherical-map）。@sec:cov-theorem中的证明用到第 8 章的反函数定理（@thm:inverse-function）和中值不等式（@thm:mean-value-inequality）。A1 中需要把行列式看作体积（@thm:det-volume）以及实对称矩阵的对角形式（@thm:spectral-real）。

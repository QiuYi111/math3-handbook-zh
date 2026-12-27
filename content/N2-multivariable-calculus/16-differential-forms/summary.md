---
title: 本章小结
---

- 本卷的四个定理——线积分的微积分基本定理、格林定理、斯托克斯定理和高斯定理——具有同一形式：$\int_{\partial M} \omega = \int_M d\omega$（@eq:df-stokes-general）。
- 开集$U$上的 1-形式在每一点给出一个向量上的线性函数，$\omega = a_1 \, dx_1 + \dots + a_n \, dx_n$（@def:differential-1-form）。函数的微分是 1-形式$df = \sum_i \partial_i f \, dx_i$。1-形式沿曲线积分用@eq:df-line-integral，且$\int_{\boldsymbol{\gamma}} df = f(\boldsymbol{\gamma}(b)) - f(\boldsymbol{\gamma}(a))$。
- 一个$k$-形式是$\sum_I a_I \, dx_I$对递增列表$I$求和（@def:k-form）。$dx_I$在$k$个向量上的取值是一个$k \times k$行列式，即带符号的体积（@eq:df-dx-list）。楔积是双线性的且满足结合律，两个 1-形式交换位置时变号，因此对一个 1-形式$\alpha$，有$\alpha \wedge \alpha = 0$（@prop:df-wedge-rules）。
- 外微分是$d(a \, dx_I) = da \wedge dx_I$（@def:exterior-derivative）。在空间中，它给出梯度、旋度和散度（@eq:df-grad-curl-div）。它满足乘积法则@eq:df-d-product和$d(d\omega) = 0$（@thm:d-squared-zero），其中包含$\operatorname{curl} \nabla f = \mathbf{0}$和$\operatorname{div} \operatorname{curl} \mathbf{F} = 0$。
- 一个形式在满足$d\omega = 0$时称为闭形式，在满足$\omega = d\eta$（@def:closed-form，@def:exact-form）时称为恰当形式。每一个恰当形式都是闭形式。
- 拉回$\boldsymbol{\varphi}^{*} \omega$把系数中的$\boldsymbol{\varphi}$代入，并把$dy_i$替换为$d\varphi_i$（@def:pullback-form）。它与楔积以及$d$可交换（@thm:pullback-commutes-d）。在最高阶形式上，它乘以雅可比行列式（@eq:df-pullback-det），从而以形式语言给出变量替换公式（@eq:df-cov-forms）。
- 一个奇异$k$-立方体是$[0, 1]^k$上的光滑映射$c$，且满足$\int_c \omega = \int_{[0,1]^k} c^{*} \omega$（@def:singular-cube，@def:integral-form-cube）。边界$\partial c$是$2k$个面上的链，符号为$(-1)^{i + \alpha}$（@eq:df-cube-boundary）。
- 立方链上的斯托克斯定理：$\int_{\partial c} \omega = \int_c d\omega$（@thm:stokes-cube）。证明只用了富比尼定理、微积分基本定理和拉回。
- 庞加莱引理：在星形开集上，每个闭形式都是恰当形式。锥算子 $K$ 给出一个形式 $\eta$，满足 $d\eta = \omega$（@thm:poincare-lemma-forms，@eq:df-homotopy-formula）。在有孔的集合上，这不成立：在去心平面上的角形式 $d\theta$ 和在去心空间上的反平方场的通量形式都是闭形式，但不是恰当形式。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $dx_{i}$ | 把向量映到其第 $i$ 个坐标的 1-形式，记为 $dx_i$；对于递增列表 $I$，$dx_I$ 是 $dx_i$ 与 $i$ 在 $I$ 中的楔积 | @sec:df-one-forms |
| $\alpha \wedge \beta$ | 两个微分形式的楔积 | @sec:df-k-forms |
| $d\omega$ | 微分形式的外导数 $\omega$ | @sec:df-exterior-derivative |
| $\boldsymbol{\varphi}^{*} \omega$ | 光滑映射$\boldsymbol{\varphi}$对微分形式$\omega$的拉回 | @sec:df-pullback |
| $\partial A$ | 奇异立方体 $A$ 的边界，即各面按符号 $(-1)^{i + \alpha}$ 组成的链 | @sec:df-stokes-cubes |

---
title: 斯托克斯定理和高斯定理
---

第13章的格林定理有两种形式。第一种形式指出，平面场绕区域边界的环量等于该区域内标量旋度的积分。第二种形式指出，场穿过区域边界的通量等于该区域内散度的积分。本章将这两种形式推广到空间中。

第一种形式成为斯托克斯定理。空间中的一个曲面$S$有边界，是一条闭合曲线$\partial S$。该定理说明，场$\mathbf{F}$沿$\partial S$的环量等于一个新的场——$\mathbf{F}$的旋度——通过$S$的通量：
$$ \oint_{\partial S} \mathbf{F} \cdot d\mathbf{r} = \iint_S \operatorname{curl} \mathbf{F} \cdot d\mathbf{S} . $$
左边只依赖于边界。因此，所有边界相同的曲面，例如@fig:sg-same-boundary中的半球和圆盘，其$\operatorname{curl} \mathbf{F}$的通量相同。

::: figure fig:sg-same-boundary {fig=n2-stokes-same-boundary width=0.7}
两个曲面有相同的边界圆：单位球的上半球面和$xy$平面内的单位圆盘。两者都取向上的法向量，图中在若干点画出，并且从上方看，圆周按逆时针方向。由斯托克斯定理，旋度通过半球面的通量等于通过圆盘的通量。
:::

第二种形式称为高斯定理，也叫散度定理。一个立体$E$以闭合表面$\partial E$为边界。该定理说明，$\mathbf{F}$通过$E$的通量等于$E$上散度的三重积分：
$$ \iint_{\partial E} \mathbf{F} \cdot d\mathbf{S} = \iiint_E \operatorname{div} \mathbf{F} \, dV . $$
它解释了第14章中的数字：平方反比场的通量$4\pi$，以及单位正方体的通量3。

我们由格林公式和链式法则，证明曲面由一个矩形上的映射给出时的斯托克斯定理。我们由二重积分交换顺序的定理，证明长方体上的高斯定理，以及介于两个函数图像之间的立体的高斯定理。对由多块拼成的曲面和立体，我们陈述一般形式并给出其假设。它们的完整证明需要第G4卷中的流形语言。然后我们把这些定理用于物理：电场的高斯定律，以及质量和热量守恒的方程。

## 目标

学完本章后，你可以：

- 计算空间中一个场的旋度和散度，并将其解释为环量密度和源密度。
- 陈述并证明矩形上曲面片的斯托克斯定理，并给曲面边界定向；
- 用斯托克斯定理把线积分化为通量，或把一个曲面换成边界相同而更易计算的曲面；
- 陈述并证明长方体上和基本立体上的高斯定理，并用它计算通量；
- 推导电场的髙斯定律、连续性方程和热方程；
- 证明$\operatorname{curl} \nabla f = \mathbf{0}$和$\operatorname{div} \operatorname{curl} \mathbf{F} = 0$，并为一个散度为0的场找出矢量势。

## 先决条件

第4章需要偏导数和梯度（@def:partial-derivative，@def:gradient），第5章需要链式法则（@thm:chain-rule-rn）。第6章需要施瓦茨关于混合偏导数的定理和拉普拉斯算子（@thm:schwarz，@def:harmonic）。第10章需要长方体上和两图像之间立体上的二重积分交换顺序的定理（@thm:fubini-box，@thm:fubini-region）。

第12章需要线积分和梯度场（@def:line-integral-vector，@thm:gradient-theorem，@thm:poincare-lemma）。第13章需要格林公式（@thm:green-rectangle，@thm:green-general，@prop:green-flux-form）。第14章需要曲面片、定向和通量积分（@def:regular-surface-patch，@def:orientation-surface，@def:flux-integral）。

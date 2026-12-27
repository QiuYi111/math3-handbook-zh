---
title: 欧拉方程
---

自由刚体没有依赖于$R$的势能，所以它的拉格朗日量就是动能。本节分两步求刚体的运动：先求出空间系中的一个常向量，再求出它在机体系中的像。

## 拉格朗日量及其对称性

在$Q = SO(3)$上，设
$$ L(R, R') = T = \tfrac12\,\mathbb{I}\boldsymbol{\Omega} \cdot \boldsymbol{\Omega} , \qquad \hat{\boldsymbol{\Omega}} = R^{\mathsf T}R' . $$ {#eq:rigb-lagrangian}
由于$\mathbb{I}$是正定的，$2T$是在$SO(3)$上的黎曼度量，且$(SO(3), L)$是一个自然系统。根据@prop:lagm-second-order-field，每一个$R(0)$和$R'(0)$都恰好属于一个最大运动。

设$B$是一个常量旋转。则$(BR)^{\mathsf T}(BR)' = R^{\mathsf T}B^{\mathsf T}BR' = R^{\mathsf T}R'$。所以在左平移$R \mapsto BR$下，$\boldsymbol{\Omega}$和$L$都不变。先施加$R \mapsto RB$，会把$\boldsymbol{\Omega}$变为$B^{\mathsf T}\boldsymbol{\Omega}$，而一般而言，这会改变$L$。

::: theorem thm:rigb-euler-equations (欧拉方程)
设$\mathbb{I}$是正定矩阵。对于自由体@eq:rigb-lagrangian的每个运动，空间系中的角动量$\mathbf{M}_s = R\,\mathbb{I}\boldsymbol{\Omega}$都是常量，而机体系中的角动量$\mathbf{M} = \mathbb{I}\boldsymbol{\Omega}$满足
$$ \mathbf{M}' = \mathbf{M} \times \boldsymbol{\Omega} . $$ {#eq:rigb-euler}
在主轴上，
$$ \begin{aligned} I_1\Omega_1' &= (I_2 - I_3)\,\Omega_2\Omega_3 , \\ I_2\Omega_2' &= (I_3 - I_1)\,\Omega_3\Omega_1 , \\ I_3\Omega_3' &= (I_1 - I_2)\,\Omega_1\Omega_2 . \end{aligned} $$ {#eq:rigb-euler-components}
反之，若$\boldsymbol{\Omega}$使@eq:rigb-euler和$R' = R\hat{\boldsymbol{\Omega}}$成立，且与$R(0) \in SO(3)$一致，则$R$是自由体的运动。
:::

::: proof
固定$\mathbf{w} \in \mathbb{R}^3$。旋转$h_s(R) = e^{s\hat{\mathbf{w}}}R$构成一个单参数对称群（@def:symn-symmetry）。根据诺特定理（@thm:symn-noether），$L$沿速度方向$\frac{d}{ds}\big|_{s=0}h_s(R) = \hat{\mathbf{w}}R$的导数在运动过程中为常量。我们来计算它。由@eq:rigb-cross-rotation得，当$\mathbf{u} = R^{\mathsf T}\mathbf{w}$时，有$\hat{\mathbf{w}}R = R\hat{\mathbf{u}}$。因此，速度$R' + s\hat{\mathbf{w}}R$具有角速度$\boldsymbol{\Omega} + s\mathbf{u}$，且
$$ \frac{d}{ds}\Big|_{s=0}\tfrac12\,\mathbb{I}(\boldsymbol{\Omega} + s\mathbf{u}) \cdot (\boldsymbol{\Omega} + s\mathbf{u}) = \mathbb{I}\boldsymbol{\Omega} \cdot R^{\mathsf T}\mathbf{w} = \mathbf{M}_s \cdot \mathbf{w} . $$
这对每个$\mathbf{w}$都是常数，因此$\mathbf{M}_s$是常数。现在对$\mathbf{M}_s = R\mathbf{M}$求导：
$$ \mathbf{0} = R'\mathbf{M} + R\mathbf{M}' = R\bigl(\boldsymbol{\Omega} \times \mathbf{M} + \mathbf{M}'\bigr) . $$
因此$\mathbf{M}' = -\boldsymbol{\Omega} \times \mathbf{M} = \mathbf{M} \times \boldsymbol{\Omega}$。$\mathbf{M} \times \boldsymbol{\Omega}$的第一个分量是$M_2\Omega_3 - M_3\Omega_2 = (I_2 - I_3)\Omega_2\Omega_3$，其余分量由循环置换指标得到。

反过来，具有相同$R(0)$和$R'(0)$的运动给出一个$\boldsymbol{\Omega}$，它以相同的初值满足@eq:rigb-euler。由解的唯一性（@thm:exu-picard-lindelof），它就是给定的$\boldsymbol{\Omega}$。于是两个旋转都满足同一个线性方程$R' = R\hat{\boldsymbol{\Omega}}$，且初值相同，所以它们相等。
:::

::: lean thm:rigb-euler-equations
:::

这些就是**刚体的欧拉方程**[@euler1765; @arnold1989, §29]。它们不包含$R$。因此可以先求$\boldsymbol{\Omega}$，再求$R$。@exr:rigb-lagrange-so3中不借助诺特定理，而是从拉格朗日方程推出它们。

::: pitfall pit:rigb-sign (符号取决于参考系)
在空间中，$\mathbf{M}_s' = \mathbf{0}$。在物体坐标系中，同一个箭头满足$\mathbf{M}' = \mathbf{M} \times \boldsymbol{\Omega}$，因为物体正朝相反方向转动。用$\boldsymbol{\Omega} \times \mathbf{M}$代替$\mathbf{M} \times \boldsymbol{\Omega}$，就得到时间反向的运动。
:::

## 有扭矩时

设在空间坐标分量中，力$\mathbf{F}_i$作用于点$\mathbf{x}_i$，且刚体的约束为理想约束。则
$$ \mathbf{M}_s' = \sum_i\mathbf{x}_i \times \mathbf{F}_i , \qquad \mathbf{M}' = \mathbf{M} \times \boldsymbol{\Omega} + \mathbf{N} , \qquad \mathbf{N} = R^{\mathsf T}\sum_i\mathbf{x}_i \times \mathbf{F}_i . $$ {#eq:rigb-torque}
在@exr:rigb-torque中，你可以由达朗贝尔原理证明这一点。结合$\mathbf{F}_i = \mathbf{0}$，这给出$\mathbf{M}_s$为常数的另一种证明。@sec:rigb-top要用到它。

## 两个积分

::: proposition prop:rigb-integrals (能量与动量的大小)
设 $I_1, I_2, I_3 > 0$。这些函数
$$ 2E = I_1\Omega_1^2 + I_2\Omega_2^2 + I_3\Omega_3^2 , \qquad \lvert\mathbf{M}\rvert^2 = I_1^2\Omega_1^2 + I_2^2\Omega_2^2 + I_3^2\Omega_3^2 $$ {#eq:rigb-integrals}
都是欧拉方程的首次积分。所有解对一切$t \in \mathbb{R}$都存在。
:::

::: lean prop:rigb-integrals
:::

证明见@exr:rigb-integrals。$E$的值就是能量$T$。刚体不知道自己所在的方位，所以它只能看到常向量$\mathbf{M}_s$的大小$\lvert\mathbf{M}\rvert = \lvert\mathbf{M}_s\rvert$。

::: example ex:rigb-symmetric (对称的自由刚体)
设$I_1 = I_2$。则$\Omega_3' = 0$。其中$\kappa = \frac{I_3 - I_1}{I_1}\Omega_3$为常数，其余方程为$\Omega_1' = -\kappa\Omega_2$和$\Omega_2' = \kappa\Omega_1$。所以$\boldsymbol{\Omega}$在物体坐标系中绕第三轴以速率$\kappa$转动。

在空间中，由$\mathbf{M} = I_1\boldsymbol{\Omega} + (I_3 - I_1)\Omega_3\mathbf{e}_3$得$\boldsymbol{\Omega}_s = \mathbf{M}_s/I_1 - \kappa\,\mathbf{d}$，其中$\mathbf{d} = R\mathbf{e}_3$是刚体轴的方向。所以$\mathbf{d}' = \boldsymbol{\Omega}_s \times \mathbf{d} = (\mathbf{M}_s/I_1) \times \mathbf{d}$。该轴绕$\mathbf{M}_s$在一个圆锥面上以恒定速率$\lvert\mathbf{M}\rvert/I_1$运动。这种运动就是规则进动。@exr:rigb-precession把$R(t)$写成两个旋转的乘积。
:::

::: check chk:rigb-euler
1. 对于$I_1 = I_2 = I_3$的刚体，欧拉方程有哪些解？它在空间中怎样运动？
2. 设$I = (1, 2, 3)$，并在某个时刻设$\Omega_1\Omega_2\Omega_3 > 0$。此时三个数$\lvert\Omega_i\rvert$中哪些在增大？
3. 开头问题中的书本开始时$\boldsymbol{\Omega}$接近$(0, 1, 0)$，后来$\boldsymbol{\Omega}$接近$(0, -1, 0)$。在空间中，转动方向变化不大。是什么翻转了？
:::

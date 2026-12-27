---
title: 角速度
---

位置$R(t)$的速度是有九个元素的矩阵$R'(t)$。其中只有三个元素可以自由取值，因为$SO(3)$的维数是$3$。本节求这三个数。回顾G4中的反对称矩阵$\hat{\mathbf{w}}$，它满足$\hat{\mathbf{w}}\mathbf{x} = \mathbf{w} \times \mathbf{x}$（@prop:lgp-so3-cross）。

## 同一速度的两个向量

::: proposition prop:rigb-angular-velocity (两个角速度)
设$R(t) \in SO(3)$光滑。则$R^{\mathsf T}R'$和$R'R^{\mathsf T}$都是反对称的。所以在$\mathbb{R}^3$中恰有一个$\boldsymbol{\Omega}(t)$和一个$\boldsymbol{\Omega}_s(t)$，满足
$$ R' = R\,\hat{\boldsymbol{\Omega}} = \hat{\boldsymbol{\Omega}}_s\,R , \qquad \text{and} \qquad \boldsymbol{\Omega}_s = R\,\boldsymbol{\Omega} . $$ {#eq:rigb-angular-velocity}
:::

::: lean prop:rigb-angular-velocity
:::

证明见@exr:rigb-angular-velocity。证明对$R^{\mathsf T}R = I$求导，并用到法则
$$ R(\mathbf{a} \times \mathbf{b}) = R\mathbf{a} \times R\mathbf{b} \qquad \text{for } R \in SO(3) . $$ {#eq:rigb-cross-rotation}
这个法则成立，因为两边与每个$R\mathbf{c}$的标量积相同：两个标量积分别是$\det(\mathbf{a}, \mathbf{b}, \mathbf{c})$和$\det(R\mathbf{a}, R\mathbf{b}, R\mathbf{c})$，且$\det R = 1$。

::: definition def:rigb-angular-velocity (角速度)
@eq:rigb-angular-velocity中的向量$\boldsymbol{\Omega}$是物体中的**角速度**，$\boldsymbol{\Omega}_s = R\boldsymbol{\Omega}$是空间中的角速度。
:::

::: lean def:rigb-angular-velocity
:::

它们是同一箭头在两个坐标系中的分量。若$R(t) = R(\mathbf{n}, \nu t)$绕固定轴转动，则由罗德里格公式得$\boldsymbol{\Omega} = \boldsymbol{\Omega}_s = \nu\mathbf{n}$。这就是第二章中转动坐标系的向量。

::: proposition prop:rigb-velocities (物体中的速度)
点$\mathbf{x} = R\mathbf{b}$在空间坐标系中的速度为$\mathbf{x}' = \boldsymbol{\Omega}_s \times \mathbf{x}$，该速度的刚体分量为$R^{\mathsf T}\mathbf{x}' = \boldsymbol{\Omega} \times \mathbf{b}$。
:::

::: proof
由@eq:rigb-angular-velocity、$\mathbf{x}' = R'\mathbf{b} = \hat{\boldsymbol{\Omega}}_sR\mathbf{b} = \boldsymbol{\Omega}_s \times \mathbf{x}$和$\mathbf{x}' = R\hat{\boldsymbol{\Omega}}\mathbf{b} = R(\boldsymbol{\Omega} \times \mathbf{b})$可得。
:::

::: lean prop:rigb-velocities
:::

因此，在任一时刻，若$\boldsymbol{\Omega}_s \ne \mathbf{0}$，则该时刻静止的点位于$\boldsymbol{\Omega}_s$所表示的直线上，这条直线就是瞬时轴。其余各点的运动方向都垂直于该轴，速度大小与到该轴的距离成正比。

## 欧拉角中的角速度

设$R$如@eq:rigb-euler-angles所示。对$R^{\mathsf T}R'$应用乘积法则，展开得到三项，每一项对应一个角度。借助$R_1 = R(\mathbf{e}_1, \theta)$和$R_3 = R(\mathbf{e}_3, \psi)$，可得$\boldsymbol{\Omega} = \varphi' R_3^{\mathsf T}R_1^{\mathsf T}\mathbf{e}_3 + \theta' R_3^{\mathsf T}\mathbf{e}_1 + \psi'\mathbf{e}_3$。这里$R_1^{\mathsf T}\mathbf{e}_3 = (0, \sin\theta, \cos\theta)$，所以
$$ \boldsymbol{\Omega} = \begin{pmatrix} \varphi'\sin\theta\sin\psi + \theta'\cos\psi \\ \varphi'\sin\theta\cos\psi - \theta'\sin\psi \\ \varphi'\cos\theta + \psi' \end{pmatrix} . $$ {#eq:rigb-euler-omega}
特别地，有$\Omega_1^2 + \Omega_2^2 = \theta'^2 + \varphi'^2\sin^2\theta$，其中不含$\psi$。我们用这个结论来处理陀螺。

## 在物体内部运动的点

一只蚂蚁在旋转的物体上行走，因此它在物体坐标系中的位置$\mathbf{b}(t)$取决于$t$。

::: proposition prop:rigb-coriolis (转动参考系中的速度与加速度)
设$\mathbf{x}(t) = R(t)\mathbf{b}(t)$具有光滑$R$和$\mathbf{b}$。则
$$ \begin{aligned} \mathbf{x}' &= R\bigl(\mathbf{b}' + \boldsymbol{\Omega} \times \mathbf{b}\bigr) , \\ \mathbf{x}'' &= R\bigl(\mathbf{b}'' + 2\,\boldsymbol{\Omega} \times \mathbf{b}' + \boldsymbol{\Omega} \times (\boldsymbol{\Omega} \times \mathbf{b}) + \boldsymbol{\Omega}' \times \mathbf{b}\bigr) . \end{aligned} $$ {#eq:rigb-coriolis}
:::

::: proof
对每个光滑的$\mathbf{c}(t)$，乘积法则和@eq:rigb-angular-velocity给出$(R\mathbf{c})' = R(\mathbf{c}' + \boldsymbol{\Omega} \times \mathbf{c})$。取$\mathbf{c} = \mathbf{b}$，就得到第一个公式。再对$\mathbf{c} = \mathbf{b}' + \boldsymbol{\Omega} \times \mathbf{b}$重复这一步。于是得到$\mathbf{c}' = \mathbf{b}'' + \boldsymbol{\Omega}' \times \mathbf{b} + \boldsymbol{\Omega} \times \mathbf{b}'$，而$\boldsymbol{\Omega} \times \mathbf{c}$再加上另外两项。
:::

::: lean prop:rigb-coriolis
:::

设$m\mathbf{x}'' = \mathbf{F}_s$，并设$\mathbf{F} = R^{\mathsf T}\mathbf{F}_s$为机体系中的力。那么$m\mathbf{b}''$等于$\mathbf{F}$减去最后三项后再乘以$m$。当$\boldsymbol{\Omega}$为常量时，结果为@eq:lagm-frame-equation，其中包含科里奥利力$-2m\,\boldsymbol{\Omega} \times \mathbf{b}'$和离心力。当转动本身发生变化时，会出现新项$-m\,\boldsymbol{\Omega}' \times \mathbf{b}$[@arnold1989, §27]。

::: pitfall pit:rigb-derivative (在一个坐标系中求导)
设某矢量在机体系中的分量为$\mathbf{c}$，在空间系中的分量为$\mathbf{c}_s = R\mathbf{c}$。则$\mathbf{c}_s'$在机体系中的分量为$\mathbf{c}' + \boldsymbol{\Omega} \times \mathbf{c}$，而不是$\mathbf{c}'$。在空间中固定的矢量满足$\mathbf{c}' = \mathbf{c} \times \boldsymbol{\Omega}$。角速度是特殊的：它满足$\boldsymbol{\Omega}_s' = R\boldsymbol{\Omega}'$，因为$\boldsymbol{\Omega} \times \boldsymbol{\Omega} = \mathbf{0}$。
:::

::: check chk:rigb-angular-velocity
1. 设$R(t) = R(\mathbf{e}_3, t)R(\mathbf{e}_1, t)$。求$\boldsymbol{\Omega}_s$和$\boldsymbol{\Omega}$在$t = 0$处与$t = \pi/2$处的值。
2. 将$R(t)$换成$BR(t)$，其中$B$是一个常量旋转。此时$\boldsymbol{\Omega}$和$\boldsymbol{\Omega}_s$如何变化？
3. 一个物体以恒定的$\theta$和$\psi' = 0$转动。若有的话，$\boldsymbol{\Omega}$的哪些分量对所有$t$都为零？
:::

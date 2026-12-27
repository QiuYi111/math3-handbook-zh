---
title: 旋度与散度
---

本章中，空间向量场是从开集$U \subseteq \mathbb{R}^3$到$\mathbb{R}^3$的映射$\mathbf{F} = (P, Q, R)$。在平面中，第13章给出了场的两个函数：标量旋度$Q_x - P_y$，度量旋转；散度$P_x + Q_y$，度量扩散。在空间中，散度仍是一个函数。旋度变成一个向量，因为空间中的流体可以绕每个轴旋转，而旋转的程度取决于轴。

## 两个定义

::: definition def:curl (旋度)
设$\mathbf{F} = (P, Q, R)$是在开集$U \subseteq \mathbb{R}^3$上的$C^1$类向量场。$\mathbf{F}$的**旋度**是向量场
$$ \operatorname{curl} \mathbf{F} = \Big( \frac{\partial R}{\partial y} - \frac{\partial Q}{\partial z}, \ \frac{\partial P}{\partial z} - \frac{\partial R}{\partial x}, \ \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \Big) \quad \text{on } U . $$ {#eq:sg-curl}
:::

::: lean def:curl
:::

::: definition def:divergence (散度)
设$\mathbf{F} = (F_1, \dots, F_n)$是在开集$U \subseteq \mathbb{R}^n$上的$C^1$类向量场。$\mathbf{F}$的散度是函数
$$ \operatorname{div} \mathbf{F} = \frac{\partial F_1}{\partial x_1} + \dots + \frac{\partial F_n}{\partial x_n} \quad \text{on } U . $$
在空间中，对$\mathbf{F} = (P, Q, R)$，它是$P_x + Q_y + R_z$。
:::

::: lean def:divergence
:::

当$n = 2$时，它就是@def:divergence-plane的散度。旋度的第三个坐标是@def:scalar-curl的标量旋度。特别地，把平面场$(P(x, y), Q(x, y))$扩充为空间中的场$(P, Q, 0)$，其旋度为$(0, 0, Q_x - P_y)$：它只绕竖直轴旋转。

有一个规则可以记住这两个公式。把$\nabla = (\partial_x, \partial_y, \partial_z)$写成一个向量，其分量是偏微分算子。这个向量是**nabla 算子**。然后
$$ \operatorname{div} \mathbf{F} = \nabla \cdot \mathbf{F} , \qquad \operatorname{curl} \mathbf{F} = \nabla \times \mathbf{F} = \det \begin{pmatrix} \mathbf{e}_1 & \mathbf{e}_2 & \mathbf{e}_3 \\ \partial_x & \partial_y & \partial_z \\ P & Q & R \end{pmatrix} , $$
其中行列式沿第一行展开，如同 A1 中的叉积；$\partial_x$乘以$Q$表示$Q_x$。对函数$f$，梯度是$\nabla f$。许多书用$\nabla \cdot \mathbf{F}$和$\nabla \times \mathbf{F}$代替$\operatorname{div} \mathbf{F}$和$\operatorname{curl} \mathbf{F}$。

::: example ex:sg-rotation (刚体旋转)
一个物体绕$z$轴以角速度$\omega$转动。其上点$\mathbf{x} = (x, y, z)$的速度为$\mathbf{F} = (-\omega y, \ \omega x, \ 0)$。于是
$$ \operatorname{curl} \mathbf{F} = \big( 0 - 0, \ 0 - 0, \ \omega - (-\omega) \big) = (0, 0, 2\omega) , \qquad \operatorname{div} \mathbf{F} = 0 . $$
旋度沿旋转轴方向，其长度是角速度的两倍。一般地，以角速度向量$\boldsymbol{\omega}$旋转时，速度场为$\boldsymbol{\omega} \times \mathbf{x}$，其旋度为$2\boldsymbol{\omega}$（@exr:sg-compute）。
:::

::: example ex:sg-radial (径向场)
场$\mathbf{F}(\mathbf{x}) = \mathbf{x}$满足$\operatorname{div} \mathbf{F} = 1 + 1 + 1 = 3$，且$\operatorname{curl} \mathbf{F} = \mathbf{0}$。@ex:surf-inverse-square的反平方场$\mathbf{E}(\mathbf{x}) = \mathbf{x}/\lVert \mathbf{x} \rVert^3$定义在$\mathbf{x} \ne \mathbf{0}$上。记$\rho = \lVert \mathbf{x} \rVert$，于是$\partial \rho / \partial x = x/\rho$。然后
$$ \frac{\partial}{\partial x} \Big( \frac{x}{\rho^3} \Big) = \frac{1}{\rho^3} - \frac{3x^2}{\rho^5} , $$
同样的情形也适用于$y$和$z$。总和是$3/\rho^3 - 3(x^2 + y^2 + z^2)/\rho^5 = 0$。所以在每个点$\mathbf{x} \ne \mathbf{0}$上，有$\operatorname{div} \mathbf{E} = 0$，也在$\operatorname{curl} \mathbf{E} = \mathbf{0}$处。
:::

## 旋度作为环量密度

将一个小型旋桨轮放入流动的流体中，在点$\mathbf{p}$处，其轴线沿单位向量$\mathbf{n}$方向。流体对桨叶施加作用力，当一侧的推力大于另一侧时，旋桨会转动。在@sec:sg-stokes-patch中我们证明了
$$ \mathbf{n} \cdot \operatorname{curl} \mathbf{F}(\mathbf{p}) = \lim_{\rho \to 0} \frac{1}{\pi \rho^2} \oint_{C_\rho} \mathbf{F} \cdot d\mathbf{r} , $$ {#eq:sg-curl-limit}
其中$C_\rho$是围绕$\mathbf{p}$、半径为$\rho$的平面内垂直于$\mathbf{n}$的圆。当从$\mathbf{n}$的末端观察时，该圆逆时针方向运行。因此$\mathbf{n} \cdot \operatorname{curl} \mathbf{F}(\mathbf{p})$是围绕轴$\mathbf{n}$的单位面积环量，当轴的方向沿$\operatorname{curl} \mathbf{F}(\mathbf{p})$时，轮子转得最快。具有$\operatorname{curl} \mathbf{F} = \mathbf{0}$在$U$上的场是[无旋]{.idx}。

@fig:sg-curl-paddle比较了两个绕$z$轴流动的场。流线无法显示旋度。面板（b）的涡旋场呈圆周流动，但不会使轮子转动。

::: figure fig:sg-curl-paddle {fig=n2-curl-paddle width=0.95}
从上方看，两个围绕 $z$ 轴流动的旋流，其中放置了一个位于 $(1, 0, 0)$ 点的旋桨。 (a) 刚体旋转 $(-y, x, 0)$ 的旋度为 $(0, 0, 2)$，旋桨逆时针转动，如曲线箭头所示。 (b) 涡流 $(-y, x, 0)/(x^2 + y^2)$ 在轴附近流速更快，其旋度为 $\mathbf{0}$，方向远离轴。流体在内侧旋桨处的流速比在外侧旋桨处快，但流线也绕轴弯曲，这两种效应相互抵消：旋桨不转动。
:::

## 散度表示源的密度

散度衡量流体从一点附近的小区域流出的多少。设$Q_h$是边长为$h$、中心在$\mathbf{p}$的立方体。在@sec:sg-gauss-box中我们证明
$$ \operatorname{div} \mathbf{F}(\mathbf{p}) = \lim_{h \to 0} \frac{1}{h^3} \iint_{\partial Q_h} \mathbf{F} \cdot d\mathbf{S} , $$ {#eq:sg-div-limit}
其中$\partial Q_h$为外法向量。因此，散度是单位体积内的流出通量。在$\operatorname{div} \mathbf{F} > 0$处场有源，在$\operatorname{div} \mathbf{F} < 0$处有汇，而具有$\operatorname{div} \mathbf{F} = 0$的$U$场是[无散]{.idx}。@fig:sg-divergence-source展示了三种情况。

::: figure fig:sg-divergence-source {fig=n2-divergence-source width=0.95}
$xy$平面上的三个区域以及一个围绕点$(0.5, 0.5)$的小正方形。（a）区域$(x, y, 0)$的散度为2：有比进入更多的流体离开该正方形。（b）区域$(-x, -y, 0)$的散度为$-2$。（c）旋度$(-y, x, 0)$的散度为0：流体通过两条边进入，通过另外两条边以相同速率离开。
:::

@ex:sg-radial的反平方场是无散的，但通过任何一个围绕原点的球面向外的通量都是$4\pi$，这是由@ex:surf-inverse-square得出的。这并不矛盾。该场在原点处没有定义，所有通量的源都在原点。我们稍后在@sec:sg-applications中再讨论这个问题。

::: check chk:sg-curl-div
1. 计算$\mathbf{F} = (yz, \ xz, \ xy)$和$\mathbf{G} = (x^2, \ -2xy, \ z)$的旋度与散度。
2. 设$\mathbf{F} = (0, 0, f(x, y))$，其中$f$属于$C^1$类。证明$\operatorname{curl} \mathbf{F} = (f_y, -f_x, 0)$，且该向量与$\nabla f$垂直。
:::

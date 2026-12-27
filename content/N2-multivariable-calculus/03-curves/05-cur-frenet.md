---
title: Frenet 框架与扭率
---

空间曲线可以弯曲，也可以扭出平面。螺旋线二者兼有：它绕轴弯曲，同时上升。本节在空间曲线每一点处配上三个随曲线移动的正交单位向量，这些向量的转动方式给出两个数：曲率和挠率。

## 框架

设$\boldsymbol{\beta}$是$\mathbb{R}^3$中一条$C^3$类单位速度曲线，对每个$s$，曲率都是$\kappa(s) > 0$。与平面上一样，$\mathbf{T} = \boldsymbol{\beta}'$是单位切向量，$\mathbf{T}'$与$\mathbf{T}$垂直，且$\lVert \mathbf{T}' \rVert = \kappa$。

::: definition def:frenet-frame (Frenet 帧)
$\boldsymbol{\beta}$在$s$处的**Frenet 标架**是三个向量组成的三元组
$$ \mathbf{T} = \boldsymbol{\beta}' , \qquad \mathbf{N} = \frac{\mathbf{T}'}{\kappa} , \qquad \mathbf{B} = \mathbf{T} \times \mathbf{N} , $$
均在 $s$ 处取得。向量 $\mathbf{N}$ 是主法向量，$\mathbf{B}$ 是副法向量。
:::

::: lean def:frenet-frame
:::

向量$\mathbf{T}$和$\mathbf{N}$是单位向量，且互相正交。由@prop:cross-orthogonal，$\mathbf{B}$与二者都正交，且$\lVert \mathbf{B} \rVert^2 = \lVert \mathbf{T} \rVert^2 \lVert \mathbf{N} \rVert^2 - (\mathbf{T} \cdot \mathbf{N})^2 = 1$。因此，Frenet 标架在每一点都是$\mathbb{R}^3$的标准正交基，且与标准基定向相同。向量$\mathbf{T}$和$\mathbf{N}$张成[密切平面]{.idx}，即包含密切圆的平面。对任意参数化的正则曲线，在$t$处的 Frenet 标架，就是其按弧长重新参数化的曲线在$s(t)$处的标架。

标架需要$\kappa > 0$。在直线段上$\mathbf{T}' = \mathbf{0}$，法方向无法确定。

## 挠率

副法向量$\mathbf{B}$与密切平面垂直。如果曲线在一个平面内，那么$\mathbf{B}$是该平面的一个恒定法向量。因此$\mathbf{B}$的变化反映曲线离开密切平面的快慢。我们来计算它。由叉积的乘积法则@eq:cur-product-rules，
$$ \mathbf{B}' = \mathbf{T}' \times \mathbf{N} + \mathbf{T} \times \mathbf{N}' = \kappa \, \mathbf{N} \times \mathbf{N} + \mathbf{T} \times \mathbf{N}' = \mathbf{T} \times \mathbf{N}' . $$
所以$\mathbf{B}'$垂直于$\mathbf{T}$。它也垂直于$\mathbf{B}$，因为$\lVert \mathbf{B} \rVert = 1$。在正交基$\mathbf{T}, \mathbf{N}, \mathbf{B}$中，只剩下$\mathbf{N}$的方向，而$\mathbf{B}'$是$\mathbf{N}$的倍数。

::: definition def:torsion (挠率)
$\boldsymbol{\beta}$在$s$处的**挠率**是数$\tau(s)$，它满足
$$ \mathbf{B}'(s) = -\tau(s) \, \mathbf{N}(s) . $$
:::

::: lean def:torsion
:::

负号使像普通螺丝那样旋转的螺旋线的挠率为正，如@ex:cur-helix-frenet所示。与曲率不同，挠率有正负之分。曲线与其镜像的挠率符号相反。

::: theorem thm:frenet-equations (Frenet 方程) {lean="none: this library has only the first equation, not the equations for the normal and the binormal"}
设$\boldsymbol{\beta}$为$\mathbb{R}^3$中的一条单位速度曲线，属于$C^3$类，具有$\kappa > 0$。则
$$ \mathbf{T}' = \kappa \mathbf{N} , \qquad \mathbf{N}' = -\kappa \mathbf{T} + \tau \mathbf{B} , \qquad \mathbf{B}' = -\tau \mathbf{N} . $$ {#eq:cur-frenet}
:::

::: proof
第一个方程是$\mathbf{N}$的定义，第三个是$\tau$的定义。对第二个方程，把$\mathbf{N}'$写成标准正交基下的组合$\mathbf{N}' = (\mathbf{N}' \cdot \mathbf{T})\mathbf{T} + (\mathbf{N}' \cdot \mathbf{N})\mathbf{N} + (\mathbf{N}' \cdot \mathbf{B})\mathbf{B}$。对恒等于常数的内积$\mathbf{N} \cdot \mathbf{T} = 0$、$\mathbf{N} \cdot \mathbf{N} = 1$、$\mathbf{N} \cdot \mathbf{B} = 0$求导：
$$ \mathbf{N}' \cdot \mathbf{T} = -\mathbf{N} \cdot \mathbf{T}' = -\kappa , \qquad \mathbf{N}' \cdot \mathbf{N} = 0 , \qquad \mathbf{N}' \cdot \mathbf{B} = -\mathbf{N} \cdot \mathbf{B}' = \tau . $$
这三个式子分别给出三个系数。
:::

以矩阵形式表示，这些方程说明框架通过一个反对称矩阵发生转动：
$$ \frac{d}{ds} \begin{pmatrix} \mathbf{T} \\ \mathbf{N} \\ \mathbf{B} \end{pmatrix} = \begin{pmatrix} 0 & \kappa & 0 \\ -\kappa & 0 & \tau \\ 0 & -\tau & 0 \end{pmatrix} \begin{pmatrix} \mathbf{T} \\ \mathbf{N} \\ \mathbf{B} \end{pmatrix} . $$
矩阵是反对称的，因为标架始终保持标准正交。曲率是$\mathbf{T}$转向$\mathbf{N}$的速率，挠率是$\mathbf{N}$转向$\mathbf{B}$的速率，后者是绕切向量的旋转。

::: example ex:cur-helix-frenet (螺旋线的 Frenet 标架)
从@ex:cur-arc-length-examples处按弧长取螺线，到$\boldsymbol{\beta}(s) = (r\cos(s/w), \, r\sin(s/w), \, cs/w)$，其中$r > 0$且$w = \sqrt{r^2 + c^2}$。写出$\theta = s/w$。然后
$$ \mathbf{T} = \tfrac{1}{w}(-r\sin\theta, \, r\cos\theta, \, c) , \qquad \mathbf{T}' = \tfrac{1}{w^2}(-r\cos\theta, \, -r\sin\theta, \, 0) . $$
所以 $\kappa = r/w^2 = r/(r^2 + c^2)$，而$\mathbf{N} = (-\cos\theta, -\sin\theta, 0)$从曲线水平指向轴线。副法线为
$$ \mathbf{B} = \mathbf{T} \times \mathbf{N} = \tfrac{1}{w}(c\sin\theta, \, -c\cos\theta, \, r) , \qquad \mathbf{B}' = \tfrac{c}{w^2}(\cos\theta, \sin\theta, 0) = -\tfrac{c}{w^2}\mathbf{N} . $$
所以 $\tau = c/(r^2 + c^2)$。曲率和挠率都是常数。对于 $c > 0$，螺线一面上升一面逆时针旋转，像普通螺丝一样，其挠率为正。对于 $c = 0$，螺线是半径为 $r$的圆，其中 $\kappa = 1/r$ 且 $\tau = 0$。@fig:cur-helix-frenet 展示了三个点处的标架。
:::

::: figure fig:cur-helix-frenet {fig=n2-helix-frenet width=0.7}
螺线 $(\cos t, \sin t, 0.25\,t)$ 的两圈，以及三个点处的 Frenet 标架。切线 $\mathbf{T}$ 沿曲线方向，主法线 $\mathbf{N}$ 水平指向轴线，副法线 $\mathbf{B}$ 接近轴线方向。所有标架都全等，因为 $\kappa$ 和 $\tau$ 是常数。
:::

## 平面曲线

挠率衡量曲线偏离平面的程度。下一个命题在其中一个方向上精确说明了这一点，而 @exr:cur-planar-torsion 则要求说明另一个方向。

::: proposition prop:cur-torsion-zero-planar (零挠率给出平面曲线) {lean="none: the proof needs the second and third Frenet equations, which this library has not stated yet"}
设$\boldsymbol{\beta}$是$\mathbb{R}^3$中在区间上属于$C^3$类的单位速度曲线，且在每一点处具有$\kappa > 0$和$\tau = 0$。则$\boldsymbol{\beta}$位于一个平面内。
:::

::: proof
由于$\mathbf{B}' = -\tau \mathbf{N} = \mathbf{0}$，由@prop:zero-derivative-constant应用于每个坐标分量可知，副法线是常向量$\mathbf{B}_0$。固定参数$s_0$，令$g(s) = (\boldsymbol{\beta}(s) - \boldsymbol{\beta}(s_0)) \cdot \mathbf{B}_0$。则$g' = \mathbf{T} \cdot \mathbf{B}_0 = 0$，所以$g$是常数，且$g(s_0) = 0$。因此每个点$\boldsymbol{\beta}(s)$都位于过$\boldsymbol{\beta}(s_0)$、法向量为$\mathbf{B}_0$的平面内。
:::

对于任意参数的曲线，都存在一个类似@eq:cur-curvature-space的公式。
$$ \tau = \frac{(\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'') \cdot \boldsymbol{\gamma}'''}{\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert^2} , $$ {#eq:cur-torsion-formula}
它由@exr:cur-torsion-formula推出。分子是一个行列式，各列依次为$\boldsymbol{\gamma}'$、$\boldsymbol{\gamma}''$、$\boldsymbol{\gamma}'''$。当三个导数共面时，该行列式为 0，因此始终位于一个平面内的曲线挠率为 0。

::: remark rem:cur-fundamental-theorem (曲率与扭率决定曲线)
Frenet 方程@eq:cur-frenet是关于标架的线性微分方程组。关于这类方程组的定理表明：对区间上的连续函数$\kappa > 0$和$\tau$，存在一条以它们为曲率和挠率的单位速度曲线。任意两条这样的曲线只相差一个旋转再跟一个平移。这就是曲线局部理论的基本定理。特别地，具有常数$\kappa > 0$和常数$\tau \ne 0$的曲线是螺线。
:::

::: check chk:cur-frenet
1. 对于螺线 $(\cos t, \sin t, t)$，求 $\mathbf{T}$、$\mathbf{N}$、$\mathbf{B}$、$\kappa$ 和 $\tau$ 在 $t = 0$ 处的值。
2. 一条单位速度曲线在每一点都有$\mathbf{N}' = -\kappa\mathbf{T}$。它的扭率是什么？它的形状有什么特点？
:::

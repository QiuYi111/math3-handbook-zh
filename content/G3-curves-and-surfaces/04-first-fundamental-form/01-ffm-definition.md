---
title: 一阶基本形式
---

一个曲面在每一点的切平面中继承了$\mathbb{R}^3$的内积。在一个坐标图中，这个内积变成一个$2 \times 2$的函数矩阵，本章的所有测量都来源于它。

## 形式及其系数

由@def:rsf-tangent-plane，$T_{\mathbf{p}}S$是$\mathbb{R}^3$中过$\mathbf{0}$的平面，所以$\mathbb{R}^3$的内积$\langle \mathbf{w}_1, \mathbf{w}_2 \rangle = \mathbf{w}_1 \cdot \mathbf{w}_2$限制在它上面。

::: definition def:ffm-first-fundamental-form (第一基本形式)
设$S$为一个正则曲面，$\mathbf{p} \in S$。曲面$S$在点$\mathbf{p}$处的**第一基本形式**是定义在$T_{\mathbf{p}}S$上的二次型$I_{\mathbf{p}}(\mathbf{w}) = \langle \mathbf{w}, \mathbf{w} \rangle = \lVert \mathbf{w} \rVert^2$。
:::

::: lean def:ffm-first-fundamental-form
:::

形式$I_{\mathbf{p}}$通过$2\langle \mathbf{w}_1, \mathbf{w}_2 \rangle = I_{\mathbf{p}}(\mathbf{w}_1 + \mathbf{w}_2) - I_{\mathbf{p}}(\mathbf{w}_1) - I_{\mathbf{p}}(\mathbf{w}_2)$决定了$T_{\mathbf{p}}S$上的内积。我们称两者为第一基本形式。

设$\mathbf{x} \colon U \to S$是参数化，并且$\mathbf{x}(u, v) = \mathbf{p}$。由@thm:rsf-tangent-plane，每个$\mathbf{w} \in T_{\mathbf{p}}S$都等于$a\,\mathbf{x}_u + b\,\mathbf{x}_v$，其中$(a, b)$由唯一的数对给出，并且
$$ I_{\mathbf{p}}(a\,\mathbf{x}_u + b\,\mathbf{x}_v) = E a^2 + 2F ab + G b^2 , \qquad E = \langle \mathbf{x}_u, \mathbf{x}_u \rangle , \quad F = \langle \mathbf{x}_u, \mathbf{x}_v \rangle , \quad G = \langle \mathbf{x}_v, \mathbf{x}_v \rangle . $$ {#eq:ffm-efg}
在$U$上的三个光滑函数$E$、$F$、$G$是图表$\mathbf{x}$中第一基本形式的**系数**。以矩阵形式表示为：
$$ I_{\mathbf{p}}(\mathbf{w}) = \begin{pmatrix} a & b \end{pmatrix} M \begin{pmatrix} a \\ b \end{pmatrix} , \qquad M = \begin{pmatrix} E & F \\ F & G \end{pmatrix} = J^{\mathsf{T}} J , $$ {#eq:ffm-matrix}
其中$J$是列向量为$\mathbf{x}_u$和$\mathbf{x}_v$的$3 \times 2$矩阵。这些列向量线性无关，因此$M$是正定矩阵。其行列式为
$$ EG - F^2 = \lVert \mathbf{x}_u \rVert^2 \lVert \mathbf{x}_v \rVert^2 - \langle \mathbf{x}_u, \mathbf{x}_v \rangle^2 = \lVert \mathbf{x}_u \times \mathbf{x}_v \rVert^2 > 0 . $$ {#eq:ffm-gram}
中间等式是叉积的拉格朗日恒等式。@exr:ffm-lean在Lean中进行了验证。经典书籍将其写成形式$ds^2 = E\,du^2 + 2F\,du\,dv + G\,dv^2$，即参数的小步长的长度平方$(du, dv)$。

## 初步例子

::: example ex:ffm-plane (平面与圆柱面)
1. 平面的坐标图$\mathbf{x}(u, v) = \mathbf{p}_0 + u\,\mathbf{e}_1 + v\,\mathbf{e}_2$（其中$\mathbf{e}_1$、$\mathbf{e}_2$标准正交）有$E = 1$、$F = 0$、$G = 1$。
2. 极坐标下的平面为$\mathbf{x}(r, \theta) = (r\cos\theta, r\sin\theta, 0)$，其中$r > 0$，它有$\mathbf{x}_r = (\cos\theta, \sin\theta, 0)$和$\mathbf{x}_\theta = (-r\sin\theta, r\cos\theta, 0)$。因此$E = 1$，$F = 0$，且$G = r^2$。
3. 圆柱面$\mathbf{x}(u, v) = (\cos u, \sin u, v)$有$\mathbf{x}_u = (-\sin u, \cos u, 0)$和$\mathbf{x}_v = (0, 0, 1)$。所以$E = 1$、$F = 0$、$G = 1$，与平面相同。
:::

同一个曲面在不同坐标图中具有不同的系数，如平面所示。两个不同的曲面可以具有相同的系数，如平面和圆柱面所示。@sec:ffm-isometries说明了第二个事实。

::: example ex:ffm-sphere (球面)
由经度$\theta$和纬度$\varphi$给出的坐标图@eq:rsf-spherical有$\mathbf{x}_\theta = (-\cos\varphi\sin\theta, \cos\varphi\cos\theta, 0)$和$\mathbf{x}_\varphi = (-\sin\varphi\cos\theta, -\sin\varphi\sin\theta, \cos\varphi)$。因此
$$ E = \cos^2\varphi , \qquad F = 0 , \qquad G = 1 . $$ {#eq:ffm-sphere}
沿子午线走一步$d\varphi$的长度为$d\varphi$；沿纬线走一步$d\theta$的长度为$\cos\varphi\,d\theta$，因为纬线是半径为$\cos\varphi$的圆。球极投影坐标卡@eq:rsf-stereo-inverse由@eq:rsf-stereo-metric可得$E = G = 4/(1 + u^2 + v^2)^2$和$F = 0$。
:::

## 旋转曲面、螺旋面和悬链面

::: proposition prop:ffm-revolution (旋转曲面)
以轮廓曲线$(f(v), g(v))$生成的旋转曲面的坐标图@eq:rsf-revolution有
$$ E = f^2 , \qquad F = 0 , \qquad G = f'^2 + g'^2 . $$
若轮廓曲线具有单位速度，则 $G = 1$。
:::

::: proof
我们有$\mathbf{x}_u = (-f\sin u, f\cos u, 0)$和$\mathbf{x}_v = (f'\cos u, f'\sin u, g')$。所以$E = f^2$、$F = -ff'\sin u\cos u + ff'\sin u\cos u = 0$和$G = f'^2 + g'^2$。
:::

::: lean prop:ffm-revolution
:::

球面是情形$f = \cos v$，$g = \sin v$；具有$f = A + R\cos v$和$g = R\sin v$的环面有$E = (A + R\cos v)^2$，$F = 0$和$G = R^2$。

::: example ex:ffm-catenoid (悬链面与螺旋面)
悬链面$\mathbf{x}(u, v) = (\cosh v\cos u, \cosh v\sin u, v)$是以$f = \cosh v$和$g = v$为参数的旋转曲面。由@prop:ffm-revolution，它有$E = \cosh^2 v$、$F = 0$和$G = \sinh^2 v + 1 = \cosh^2 v$。

将$\mathbf{y}(u, v) = (\sinh v\cos u, \sinh v\sin u, u)$中的$c = 1$代入，并以参数$\sinh v$代替$v$，得到@ex:rsf-ruled的螺旋面。它有
$$ \mathbf{y}_u = (-\sinh v\sin u, \ \sinh v\cos u, \ 1) , \qquad \mathbf{y}_v = (\cosh v\cos u, \ \cosh v\sin u, \ 0) . $$
所以$E = \sinh^2 v + 1 = \cosh^2 v$、$F = 0$和$G = \cosh^2 v$。这两个坐标图有相同的系数。
:::

## 坐标变换

设$\bar{\mathbf{x}} = \mathbf{x} \circ \boldsymbol{\phi}$为第二个坐标图，其中$\boldsymbol{\phi}(\bar u, \bar v) = (u, v)$是@thm:rsf-change-of-parameters的参数变换，其雅可比矩阵为$D\boldsymbol{\phi}$。链式法则给出$\bar J = J\,D\boldsymbol{\phi}$关于偏导数矩阵的关系，因此由@eq:ffm-matrix
$$ \bar M = (D\boldsymbol{\phi})^{\mathsf{T}} M \, D\boldsymbol{\phi} , \qquad \bar E \bar G - \bar F^2 = (EG - F^2) \, (\det D\boldsymbol{\phi})^2 . $$ {#eq:ffm-change}
对于平面，$\boldsymbol{\phi}(r, \theta) = (r\cos\theta, r\sin\theta)$把单位矩阵$M$变为对角线为$1, r^2$的矩阵（@ex:ffm-plane）。@eq:ffm-change的第二个公式说明了面积为何与坐标图无关（@sec:ffm-area）。

::: check chk:ffm-definition
1. 求图表$\mathbf{x}(u, v) = (u, v, h(u, v))$的$E$、$F$、$G$。
2. 锥面 $\mathbf{x}(r, \theta) = (r\cos\theta, r\sin\theta, r)$、$r > 0$是旋转曲面。求其系数。
:::

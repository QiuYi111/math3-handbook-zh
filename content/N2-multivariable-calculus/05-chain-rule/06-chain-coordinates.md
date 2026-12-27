---
title: 极坐标、柱坐标和球坐标
---

雷达屏幕通过距离$r$和方位角$\theta$来确定飞机的位置，而不是通过$x$和$y$。这两种描述由同一个映射联系起来，链式法则把一种描述中的导数变成另一种描述中的导数。

::: definition def:polar-map (极坐标)
极坐标图是 $\mathbf{P} \colon (0, \infty) \times \mathbb{R} \to \mathbb{R}^2$，
$$ \mathbf{P}(r, \theta) = (r \cos\theta, \ r \sin\theta) . $$
满足$(x, y) = \mathbf{P}(r, \theta)$的数$r$和$\theta$是点$(x, y)$的**极坐标**。
:::

::: lean def:polar-map
:::

每个非原点的点都有极坐标$r = \sqrt{x^2 + y^2}$和角度$\theta$，它们除相差$2\pi$的整数倍外是唯一的。在带形区域$(0, \infty) \times (-\pi, \pi)$上，映射$\mathbf{P}$是到去掉半直线$\{(x, 0) : x \le 0\}$的平面上的双射。它的雅可比矩阵和行列式分别为
$$ J_{\mathbf{P}}(r, \theta) = \begin{bmatrix} \cos\theta & -r \sin\theta \\ \sin\theta & r \cos\theta \end{bmatrix}, \qquad \det J_{\mathbf{P}}(r, \theta) = r \cos^2\theta + r \sin^2\theta = r . $$ {#eq:chain-polar-jacobian}
两列是坐标曲线的速度：第一列$(\cos\theta, \sin\theta)$是沿射线的单位向量，第二列$r(-\sin\theta, \cos\theta)$是沿半径为$r$的圆周的速度。这两列互相垂直，长度分别为1和$r$。因此$\mathbf{P}$把边长为$\Delta r$和$\Delta\theta$的小矩形映为圆环的一部分，它近似于边长为$\Delta r$和$r \, \Delta\theta$的矩形。它的面积约为$r \, \Delta r \, \Delta\theta$，如@fig:chain-polar-grid所示。第11章在这个因子$r$的基础上建立二重积分的换元法。

::: figure fig:chain-polar-grid {fig=n2-polar-grid width=0.95}
极坐标映射。（a）在$(r, \theta)$平面中，矩形$0.5 \le r \le 2$、$0 \le \theta \le \pi/2$上的网格，其中一个小格子涂了色。（b）它在$\mathbf{P}$下的像：射线和四分之一圆弧。涂色的小格子映为圆环的一部分，两边长为$\Delta r$，另一边长约为$r \, \Delta\theta$，所以离原点越远的格子像越大。该因子是$\det J_{\mathbf{P}} = r$。
:::

## 极坐标中的导数

设$u(x, y)$可微，$v(r, \theta) = u(r\cos\theta, r\sin\theta)$是该函数在极坐标下的形式。由@eq:chain-classical，
$$ \frac{\partial v}{\partial r} = \cos\theta \, \frac{\partial u}{\partial x} + \sin\theta \, \frac{\partial u}{\partial y}, \qquad \frac{\partial v}{\partial \theta} = -r\sin\theta \, \frac{\partial u}{\partial x} + r\cos\theta \, \frac{\partial u}{\partial y} . $$ {#eq:chain-polar-partials}
用矩阵表示就是$\begin{bmatrix} v_r & v_\theta \end{bmatrix} = \begin{bmatrix} u_x & u_y \end{bmatrix} J_{\mathbf{P}}$。第一个公式说明，$\partial v / \partial r$是$u$沿射线上单位方向$(\cos\theta, \sin\theta)$的导数。第二个公式说明，$\frac{1}{r} \partial v / \partial \theta$是$u$沿与之垂直的单位方向$(-\sin\theta, \cos\theta)$的导数。这两个单位向量构成一组正交归一基，所以$\nabla u$的两个分量的平方和等于其长度的平方：
$$ \lVert \nabla u \rVert^2 = \Big( \frac{\partial v}{\partial r} \Big)^2 + \frac{1}{r^2} \Big( \frac{\partial v}{\partial \theta} \Big)^2 . $$ {#eq:chain-polar-gradient}
对于$u = x^2 + y^2$我们得到$v = r^2$、$v_r = 2r$、$v_\theta = 0$和$\lVert \nabla u \rVert^2 = 4r^2 = 4(x^2 + y^2)$，这与直接计算相符。对于$u = y/x$在$x > 0$上我们得到$v = \tan\theta$，它只依赖于$\theta$，以及$\lVert \nabla u \rVert^2 = \sec^4\theta / r^2$。

## 柱坐标系

在空间中，保留$z$，并在$(x, y)$平面中使用极坐标。柱坐标映射是
$$ \mathbf{C}(r, \theta, z) = (r\cos\theta, \ r\sin\theta, \ z), \qquad J_{\mathbf{C}} = \begin{bmatrix} \cos\theta & -r\sin\theta & 0 \\ \sin\theta & r\cos\theta & 0 \\ 0 & 0 & 1 \end{bmatrix}, \qquad \det J_{\mathbf{C}} = r . $$ {#eq:chain-cylindrical}
数$(r, \theta, z)$是该点的**柱坐标**。集合$r = \text{const}$是绕$z$轴的圆柱面，柱坐标因此得名；见@fig:chain-cylindrical-coordinates。

::: figure fig:chain-cylindrical-coordinates {fig=n2-cylindrical-coordinates width=0.6}
空间中点$\mathbf{p}$的柱坐标。该点位于绕$z$轴、半径为$r$的圆柱面上，高度为$z$，它在$(x, y)$平面上的投影的极角为$\theta$。
:::

## 球坐标系

地球上的点由纬度和经度确定。在数学中，我们不是从赤道量角，而是从北极量角。

::: definition def:spherical-map (球坐标系)
球面映射是 $\mathbf{S} \colon (0, \infty) \times (0, \pi) \times \mathbb{R} \to \mathbb{R}^3$，
$$ \mathbf{S}(\rho, \varphi, \theta) = (\rho \sin\varphi \cos\theta, \ \rho \sin\varphi \sin\theta, \ \rho \cos\varphi) . $$
数$(\rho, \varphi, \theta)$是点$\mathbf{S}(\rho, \varphi, \theta)$的**球坐标**：其中$\rho$是它到原点的距离，$\varphi$是它与正$z$轴的夹角。角$\theta$是它在$(x, y)$平面上的投影的极角。
:::

::: lean def:spherical-map
:::

@fig:chain-spherical-coordinates显示了这三个坐标。物理书常常把$\varphi$和$\theta$的名称互换，所以要看清每本书的约定。$\mathbf{S}$的雅可比矩阵是
$$ J_{\mathbf{S}} = \begin{bmatrix} \sin\varphi\cos\theta & \rho\cos\varphi\cos\theta & -\rho\sin\varphi\sin\theta \\ \sin\varphi\sin\theta & \rho\cos\varphi\sin\theta & \rho\sin\varphi\cos\theta \\ \cos\varphi & -\rho\sin\varphi & 0 \end{bmatrix} . $$

::: figure fig:chain-spherical-coordinates {fig=n2-spherical-coordinates width=0.6}
点$\mathbf{p}$的球坐标。从原点到$\mathbf{p}$的线段长度为$\rho$，与$z$轴的夹角为$\varphi$。它在$(x, y)$平面上的投影长度为$\rho\sin\varphi$，极角为$\theta$，$\mathbf{p}$的高度为$\rho\cos\varphi$。
:::

我们可以按最后一行展开行列式$J_{\mathbf{S}}$，但链式法则给出更简便的方法。点$\mathbf{S}(\rho, \varphi, \theta)$的柱坐标是$r = \rho\sin\varphi$，$\theta$不变，且$z = \rho\cos\varphi$。所以$\mathbf{S} = \mathbf{C} \circ \mathbf{Q}$，其中$\mathbf{Q}(\rho, \varphi, \theta) = (\rho\sin\varphi, \ \theta, \ \rho\cos\varphi)$按$(r, \theta, z)$的顺序排列。

::: proposition prop:chain-spherical-determinant (球坐标映射的行列式)
$\det J_{\mathbf{S}}(\rho, \varphi, \theta) = \rho^2 \sin\varphi$.
:::

::: proof
$\mathbf{Q}$的雅可比矩阵是
$$ J_{\mathbf{Q}} = \begin{bmatrix} \sin\varphi & \rho\cos\varphi & 0 \\ 0 & 0 & 1 \\ \cos\varphi & -\rho\sin\varphi & 0 \end{bmatrix} . $$
按第二行展开：第二行第三列的元素为1，其余元素均为0，其符号为$(-1)^{2+3} = -1$，所以
$$ \det J_{\mathbf{Q}} = -\det \begin{bmatrix} \sin\varphi & \rho\cos\varphi \\ \cos\varphi & -\rho\sin\varphi \end{bmatrix} = -(-\rho\sin^2\varphi - \rho\cos^2\varphi) = \rho . $$
由@eq:chain-det和@eq:chain-cylindrical得$\det J_{\mathbf{S}} = \det J_{\mathbf{C}}(\mathbf{Q}) \cdot \det J_{\mathbf{Q}} = \rho\sin\varphi \cdot \rho$。
:::

::: lean prop:chain-spherical-determinant
:::

因子$\rho^2\sin\varphi$可以用图形说明。一个边长为$\Delta\rho$、$\Delta\varphi$和$\Delta\theta$的小长方体，映为球壳的一部分，其三边分别约为$\Delta\rho$、$\rho\,\Delta\varphi$（沿经线方向）和$\rho\sin\varphi\,\Delta\theta$（沿纬线方向）。该纬线的半径为$\rho\sin\varphi$。三边长度之积为$\rho^2\sin\varphi \, \Delta\rho \, \Delta\varphi \, \Delta\theta$。

::: check chk:chain-coordinates
1. 求$(-1, \sqrt 3)$的极坐标和$(0, 1, 1)$的球坐标。
2. 设 $u(x, y) = x$。求 $v(r, \theta)$，并验证 @eq:chain-polar-gradient。
:::

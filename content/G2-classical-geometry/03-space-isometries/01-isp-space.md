---
title: 空间的等距变换
---

用螺丝刀转动螺丝。螺丝上的每个点同时绕轴旋转并沿轴移动，而螺丝的形状不变。这种运动在平面上没有对应形式。本节找出空间的所有等距变换，螺杆运动就是其中一种新类型。

空间的等距变换是映射 $f \colon \mathbb{R}^3 \to \mathbb{R}^3$，满足 $|f(x) f(y)| = |xy|$ 对所有点 $x$ 和 $y$ 成立，其中 $|xy| = \lVert x - y \rVert$。其定义是 @def:ipl-isometry，只不过将 $\mathbb{R}^2$ 替换为 $\mathbb{R}^3$。我们用 $E^3$ 表示具有此距离的 $\mathbb{R}^3$。

::: definition def:isp-orthogonal (空间的正交群)
$O(3)$是所有正交$3 \times 3$矩阵组成的群，$SO(3)$是其中行列式为$1$的矩阵组成的子群。$E(3)$是空间的等距变换群。
:::

::: lean def:isp-orthogonal
:::

一个正交矩阵 $A$具有 $A^{\mathsf{T}} A = I$，因此 $(\det A)^2 = 1$ 和 $\det A = \pm 1$。

::: proposition prop:isp-affine (空间的等距变换是仿射变换)
映射$f \colon \mathbb{R}^3 \to \mathbb{R}^3$是等距变换，当且仅当存在$O(3)$中的矩阵$A$和向量$b$，使$f(x) = Ax + b$。数对$(A, b)$是唯一的。
:::

::: proof
满足$A$中矩阵为正交矩阵的映射$x \mapsto Ax + b$保持距离，因为$\lVert Ax - Ay \rVert = \lVert A(x - y) \rVert = \lVert x - y \rVert$。

反之，设$f$是等距变换，令$b = f(0)$，$g(x) = f(x) - b$。则$g$是满足$g(0) = 0$的等距变换，所以对每个$x$，$\lVert g(x) \rVert = \lVert x \rVert$。由
$$\lVert x - y \rVert^2 = \lVert x \rVert^2 - 2\, x \cdot y + \lVert y \rVert^2$$
以及$g(x)$和$g(y)$的同一恒等式，得$g(x) \cdot g(y) = x \cdot y$。所以$g(\mathbf{e}_1)$、$g(\mathbf{e}_2)$、$g(\mathbf{e}_3)$是标准正交的。设$A$是以这些向量为列的正交矩阵，并设$h = A^{\mathsf{T}} g$。则$h$保持点积并固定每个$\mathbf{e}_i$，所以对每个$i$，有$h(x) \cdot \mathbf{e}_i = h(x) \cdot h(\mathbf{e}_i) = x \cdot \mathbf{e}_i$。$h(x)$和$x$的坐标相同，所以$h(x) = x$且$f(x) = Ax + b$。向量$b$是$f(0)$，而$A$的列是$f(\mathbf{e}_i) - b$，所以这个数对是唯一的。
:::

::: lean prop:isp-affine
:::

所以第二章的规则$(A, b)(A', b') = (AA', Ab' + b)$在空间中也成立，而$E(3)$是平移与$O(3)$的半直积。当$\det A = 1$时，等距变换是直接的；当$\det A = -1$时，是反向的，如@def:ipl-direct所示。

## 关于平面的反射

设$\Pi$是一个平面，$P$是$\Pi$中的一点，$\mathbf{n}$是$\Pi$的一个单位法向量。关于$\Pi$的反射是
$$\sigma_\Pi(x) = x - 2 \big( (x - P) \cdot \mathbf{n} \big) \mathbf{n}.$$
它的线性部分是 A1 的 Householder 矩阵$I - 2 \mathbf{n} \mathbf{n}^{\mathsf{T}}$（@def:householder-reflection），行列式为$-1$。@prop:ipl-reflection-facts的证明逐字适用。映射$\sigma_\Pi$是反向等距变换，它恰好固定$\Pi$上的点，且$\sigma_\Pi \sigma_\Pi = \mathrm{id}$。若$P \ne Q$，满足$|xP| = |xQ|$的点构成一个平面，即$PQ$的垂直平分面；关于此平面的反射交换$P$和$Q$。

::: theorem thm:isp-four-reflections (四次反射定理) {lean="none: the proof is long and is left to a later pass"}
空间中的每一个等距变换最多可以表示为四个平面反射的乘积。
:::

::: proof
设$f$为等距变换，设$p_0 = 0$、$p_1 = \mathbf{e}_1$、$p_2 = \mathbf{e}_2$、$p_3 = \mathbf{e}_3$。设$g_0 = f$。对于$k = 0, 1, 2, 3$依次考虑，若$g_k(p_k) = p_k$，则设$r_k = \mathrm{id}$。否则，设$r_k$为$g_k(p_k)$与$p_k$的垂直平分面的反射。设$g_{k+1} = r_k g_k$。

用归纳法证明$g_{k+1}$固定$p_0, \ldots, p_k$。假设$g_k$固定每个$j < k$对应的$p_j$。那么$|p_j\, g_k(p_k)| = |g_k(p_j)\, g_k(p_k)| = |p_j p_k|$，所以$p_j$到$g_k(p_k)$和到$p_k$的距离相等。它位于$r_k$的镜面上，并且$r_k$固定它。而且$r_k$把$g_k(p_k)$映到$p_k$。所以$g_{k+1}$固定$p_0, \ldots, p_k$。

现在 $g_4 = r_3 r_2 r_1 r_0 f$ 确定 $0$ 和三个基向量。由 @prop:isp-affine 知，它等于 $x \mapsto Ax + b$ 与 $b = g_4(0) = 0$ 和 $A \mathbf{e}_i = \mathbf{e}_i$，因此它是单位矩阵。故 $f = r_0 r_1 r_2 r_3$。
:::

证明表明，四次反射就够，因为不共面的四个点能确定一个等距变换。若两个等距变换在这四个点上取值相同，则它们相等，证明过程相同。

$k$次反射的乘积的行列式是$(-1)^k$。因此，直接等距变换是$0$次、$2$次或$4$次反射的乘积，反向等距变换则是$1$次或$3$次反射的乘积。@sec:isp-rotations表明，有些直接等距变换需要四次反射。

## 等距变换的类型

设$\ell$为一条方向单位向量为$\mathbf{u}$的直线，$P$是$\ell$上的一个点。绕直线$\ell$旋转角度$\theta$会固定$\ell$上的每一个点。在垂直于$\ell$的每一个平面内，该旋转以$\ell$与平面的交点为中心，将点绕该点旋转$\theta$，从$\mathbf{u}$的末端观察为逆时针方向。在正交归一基$\mathbf{v}, \mathbf{w}, \mathbf{u}$中，其中$\mathbf{v} \times \mathbf{w} = \mathbf{u}$，其形式为$x \mapsto P + R_{\mathbf{u}, \theta}(x - P)$，线性映射$R_{\mathbf{u}, \theta}$的矩阵为
$$\begin{pmatrix} \cos\theta & -\sin\theta & 0 \\ \sin\theta & \cos\theta & 0 \\ 0 & 0 & 1 \end{pmatrix}.$$
这个矩阵是正交矩阵，行列式为$1$，我们也将$R_{\mathbf{u}, \theta}$表示为同一变换在标准基下的矩阵。绕$\mathbf{u}$旋转$\theta$等于绕$-\mathbf{u}$旋转$-\theta$。

::: definition def:isp-screw (螺旋运动)
**螺旋运动**是先绕直线$\ell$旋转角度$\theta \ne 0$，再沿平行于$\ell$的向量$\mathbf{t} \ne 0$平移。直线$\ell$是它的轴。
:::

::: lean def:isp-screw
:::

::: definition def:isp-rotary-reflection (旋转反射)
**旋转反射**是先绕直线$\ell$旋转角$\theta \ne 0$，再关于垂直于$\ell$的平面$\Pi$作反射。满足$\theta = \pi$的旋转反射是绕点$C$的**点反射**，其中$\ell$与$\Pi$相交；这个映射为$x \mapsto 2C - x$。
:::

::: lean def:isp-rotary-reflection
:::

在第二个定义中，两个映射可交换；第一个定义中的旋转与平移也可交换。对于点反射，取$C = 0$，并取$\ell$为$z$轴：绕$\pi$旋转得到$(x, y, z) \mapsto (-x, -y, z)$，再关于$xy$平面反射得到$(-x, -y, -z)$。

空间中的滑移反射是先关于平面$\Pi$作反射，再沿平行于$\Pi$的向量$\mathbf{t} \ne 0$平移。@fig:isp-screw展示了一个螺旋运动和它的各次幂。图形每步旋转$\theta$，并上升$\mathbf{t}$，所以它的顶点位于围绕轴线的螺旋线上。

::: figure fig:isp-screw {fig=g2-isp-screw width=0.5}
一个三角形，以及它在螺旋运动$s$的各次幂$s, s^2, \ldots, s^6$下的像。这里$s$绕竖直轴$\ell$旋转$\pi/3$，并上升一个固定步长。灰色曲线是其中一个顶点的螺旋线。
:::

下一节末尾的@thm:isp-classification将表明，这个列表是完整的。空间的直接等距变换是恒等变换、平移、旋转或螺旋运动。空间的反向等距变换是反射、滑移反射或旋转反射。

::: check chk:isp-space
1. 求平面 $x + y + z = 3$ 的反射公式。
2. $(x, y, z) \mapsto (y, x, z)$是直接还是相反？请命名它。
3. 求关于$C = (1, 2, 3)$的点反射，并写成旋转反射。
:::

---
title: 练习
---

::: exercise exr:surf-normal-compute {level=1}
计算法向量 $\mathbf{N} = \mathbf{r}_u \times \mathbf{r}_v$ 及其长度。

1. 平面$\mathbf{r}(u, v) = (u, \ v, \ 2u + 3v)$。
2. 抛物面 $\mathbf{r}(u, v) = (u \cos v, \ u \sin v, \ u^2)$。
3. 螺面 $\mathbf{r}(u, v) = (u \cos v, \ u \sin v, \ v)$。
:::

::: exercise exr:surf-cone-area {level=1}
1. 利用@ex:surf-cylinder-cone中的曲面片，计算圆锥面$z = \sqrt{x^2 + y^2}$，（$0 \le z \le h$）的面积。
2. 沿从顶点出发的一条直线把圆锥面剪开并展平。它变成一个扇形，其半径是圆锥的斜高$\ell$。证明这个扇形的面积是$\pi \rho \ell$，其中$\rho$是底面圆的半径，并与第1小题比较。
3. 用旋转曲面的面积公式@eq:surf-revolution-area计算半径为$a$的球面的面积。
:::

::: exercise exr:surf-graph-area {level=1}
计算下列图形的面积。

1. $z = 1 + 2x + 2y$在正方形$[0, 1]^2$上。
2. $z = xy$ 在单位圆盘上。
3. $z = \tfrac{2}{3} \big( x^{3/2} + y^{3/2} \big)$在正方形上$[0, 1]^2$。
:::

::: exercise exr:surf-regular {level=1}
判断该映射是否为正则曲面片。如果不是，请说明哪个条件不满足，以及在何处不满足。

1. $\mathbf{r}(u, v) = (u + v, \ u - v, \ uv)$在$[0, 1]^2$上。
2. $\mathbf{r}(u, v) = (\cos u, \ \sin u, \ v)$在$[0, 4\pi] \times [0, 1]$上。
3. $\mathbf{r}(u, v) = (u^2, \ v, \ 0)$在$[-1, 1] \times [0, 1]$上。
:::

::: exercise exr:surf-torus-area {level=2}
环面@eq:surf-torus分内半部分（其中$-\pi/2 \le v \le \pi/2$）和外半部分（其中$\pi/2 \le v \le 3\pi/2$）。分别计算两部分的面积。哪一部分更大？为什么？检查两者之和是否为$4\pi^2 a R$。
:::

::: exercise exr:surf-radial-flux {level=2}
1. 设$p$为实数，且$\mathbf{F}(\mathbf{x}) = \mathbf{x} / \lVert \mathbf{x} \rVert^p$。计算$\mathbf{F}$穿出半径为$a$的球面的通量。对于哪些$p$，通量与$a$无关？
2. 计算$\mathbf{F}(x, y, z) = (x, y, z)$从闭合圆柱体$x^2 + y^2 \le a^2$（$0 \le z \le h$）流出的通量，包括侧表面和两个底面。再与圆柱体的体积比较。
:::

::: exercise exr:surf-integral-practice {level=2}
计算曲面积分。

1. $\iint_S (x^2 + y^2) \, dS$，其中$S$是半径为$a$的球面。使用@ex:surf-sphere中的参数化片，并与@chk:surf-integral比较。
2. $\iint_S z \, dS$，其中$S$是锥面$z = \sqrt{x^2 + y^2}$，$0 \le z \le 1$。
3. $\iint_S \sqrt{x^2 + y^2} \, dS$，其中$S$是由@exr:surf-normal-compute给出的螺旋面，$0 \le u \le 1$，$0 \le v \le 2\pi$。
:::

::: exercise exr:surf-flux-graph {level=2}
设$S$为抛物面$z = 1 - x^2 - y^2$中满足$z \ge 0$的部分，方向向上，并设$\mathbf{F}(x, y, z) = (x, y, z)$。

1. 按@eq:surf-graph-flux计算$\iint_S \mathbf{F} \cdot d\mathbf{S}$。
2. 计算$\mathbf{F}$通过平面$z = 0$上单位圆盘的通量，方向向下。
3. 两个表面共同围成一个立体。将总的向外通量与该立体的体积$\pi/2$进行比较。
:::

::: exercise exr:surf-helicoid-area {level=2}
计算螺旋面$\mathbf{r}(u, v) = (u \cos v, \ u \sin v, \ v)$的面积，其中$0 \le u \le 1$，$0 \le v \le 2\pi$。可以使用
$$ \int \sqrt{1 + u^2} \, du = \tfrac{1}{2} \Big( u \sqrt{1 + u^2} + \ln \big( u + \sqrt{1 + u^2} \big) \Big) . $$
:::

::: exercise exr:surf-area-compute {level=2 compute=true}
使用例子中的函数`Area`，或编写自己的中点法则。

1. 计算椭球面$x^2/4 + y^2/4 + z^2 = 1$用参数化片$(2 \sin\varphi \cos\theta, \ 2 \sin\varphi \sin\theta, \ \cos\varphi)$表示的面积，其中$m = n = 10, 20, 40, 80$。与精确值$34.6875\ldots$比较，并估计误差如何随$m$变化。
2. 计算函数$\sin x \sin y$在正方形$[0, \pi]^2$上的图像面积，精确到小数点后三位。再与正方形面积$\pi^2$比较。
:::

::: exercise exr:surf-schwarz-lantern {level=3}
设$A(m, n)$为@prop:schwarz-lantern的施瓦茨灯的表面积。

1. 证明$A(m, n) \ge 2mn \sin(\pi/m) (1 - \cos(\pi/m))$，并由此推出当$m \to \infty$时$A(m, m^3) \to \infty$。
2. 设$c > 0$，并设$n_m$为最接近$c m^2$的整数。证明$A(m, n_m) \to 2\pi \sqrt{1 + c^2 \pi^4/4}$。由此推出：每个数$\ge 2\pi$都是某个灯笼序列的面积极限，该序列中三角形的边长趋于零。
3. 设$\alpha_m$为$L(m, m^3)$中某个三角形的单位法向量与该三角形底边中点处圆柱法向量的夹角。证明$\alpha_m \to \pi/2$。
:::

::: exercise exr:surf-pappus {level=3}
设$(g(t), h(t))$（$c \le t \le d$）是$xz$平面中半平面$x \ge 0$内的$C^1$类正则曲线，长度为$\ell$。曲线重心到轴的距离为$\bar{g} = \frac{1}{\ell} \int_c^d g(t) \sqrt{g'^2 + h'^2} \, dt$。

1. 证明帕普斯定理：曲线绕轴旋转所得曲面的面积为$2\pi \bar{g} \, \ell$。
2. 用它求环面的面积，不用积分。
3. 求圆台（截锥）侧面的面积，已知两底面半径为$\rho_1$和$\rho_2$，斜高为$\ell$。
:::

::: exercise exr:surf-level-set-normal {level=3}
设$G$在$\mathbb{R}^3$的一个开集上属于$C^1$类，并设在某点附近，水平集$G(x, y, z) = 0$是$C^1$类函数$z = f(x, y)$的图像，且在该点$G_z \ne 0$。

1. 对$G(x, y, f(x, y)) = 0$求导，证明$f_x = -G_x/G_z$和$f_y = -G_y/G_z$。
2. 证明曲面的法向量$(-f_x, -f_y, 1)$是$\nabla G$的倍数，并且$dS = \lVert \nabla G \rVert / |G_z| \, dx \, dy$。
3. 将此方法应用于$G = x^2 + y^2 + z^2 - a^2$，并与@ex:surf-hemisphere-graph比较。
:::

::: exercise exr:surf-full-twist {level=3}
把莫比乌斯带@eq:surf-mobius改为让线段转一整圈：令
$$ \mathbf{r}(u, v) = \big( (2 + v \cos u) \cos u, \ (2 + v \cos u) \sin u, \ v \sin u \big) , \quad (u, v) \in [0, 2\pi] \times \big[ -\tfrac{1}{2}, \tfrac{1}{2} \big] . $$

1. 证明 $\mathbf{r}(2\pi, v) = \mathbf{r}(0, v)$，因此两端无扭转地粘合。
2. 在中心圆上计算$\mathbf{N}(u, 0)$，并证明$\mathbf{N}(2\pi, 0) = \mathbf{N}(0, 0)$。
3. 假设在定义域上$\mathbf{N}(u, v) \ne \mathbf{0}$。证明$\mathbf{N}/\lVert \mathbf{N} \rVert$是该带的一个定向。对于这个带，@prop:mobius-not-orientable的证明在哪里失效？
:::

::: exercise exr:surf-cross-lean {level=3 lean=true}
Mathlib 将向量`u v : Fin 3 → R`的叉积定义为`crossProduct u v`，记作`u ⨯₃ v`；点积定义为`u ⬝ᵥ v`[@mathlib2026]。利用定理`cross_anticomm`、`dot_self_cross`、`cross_dot_cross`和`crossProduct_ne_zero_iff_linearIndependent`，在 Lean 中对实分量向量表述并证明：

1. $\mathbf{v} \times \mathbf{u} = -(\mathbf{u} \times \mathbf{v})$和$\mathbf{u} \cdot (\mathbf{u} \times \mathbf{v}) = 0$；
2. $(\mathbf{u} \times \mathbf{v}) \cdot (\mathbf{u} \times \mathbf{v}) = (\mathbf{u} \cdot \mathbf{u})(\mathbf{v} \cdot \mathbf{v}) - (\mathbf{u} \cdot \mathbf{v})^2$，这是@prop:cross-orthogonal背后的恒等式；
3. $\mathbf{u} \times \mathbf{v} \ne \mathbf{0}$当且仅当$\mathbf{u}$和$\mathbf{v}$线性无关，这正是@def:regular-surface-patch的条件。
:::

::: lean exr:surf-cross-lean
:::

::: exercise exr:surf-hat-box {level=4 source=heath1897}
在《论球和圆柱》中，阿基米德证明了半径为$a$的球面与包围它的、半径为$a$、高为$2a$的圆柱侧面积相等[@heath1897]。证明下一定理的这种形式，它被称为“帽盒定理”。设$Z$为圆柱$x^2 + y^2 = a^2$，$-a \le z \le a$，并令$T$把球面上除两极外的每一点沿水平方向背离$z$轴映射到$Z$上：
$$ T(x, y, z) = \Big( \frac{a x}{\sqrt{x^2 + y^2}}, \ \frac{a y}{\sqrt{x^2 + y^2}}, \ z \Big) . $$
证明$T$保持面积：球面上每个区域的面积等于它在$Z$上的像的面积。由此推出球面上位于平面$z = c$和$z = d$之间的球带的面积为$2\pi a (d - c)$。
:::

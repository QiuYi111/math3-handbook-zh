---
title: 法向量与切平面
---

曲线上一点的速度$\boldsymbol{\gamma}'(t)$给出切线的方向。曲面上一点有两个速度，$\mathbf{r}_u$和$\mathbf{r}_v$，分别沿两条坐标曲线。当它们不平行时，它们张成一个平面，它们的叉积与这个平面垂直。

::: definition def:normal-vector (曲面片的法向量)
设$\mathbf{r}$是参数域为$D$的参数曲面。在$(u, v) \in D$处的**曲面片法向量**为
$$ \mathbf{N}(u, v) = \mathbf{r}_u(u, v) \times \mathbf{r}_v(u, v) . $$
:::

::: lean def:normal-vector
:::

由@prop:cross-orthogonal可知，向量$\mathbf{N}$与$\mathbf{r}_u$垂直，且与$\mathbf{r}_v$垂直，其长度等于以$\mathbf{r}_u$和$\mathbf{r}_v$为边的平行四边形的面积。同一命题说明，$\mathbf{N} = \mathbf{0}$成立当且仅当$\mathbf{r}_u$与$\mathbf{r}_v$平行，即其中一个向量是另一个的倍数。在坐标系中，
$$ \mathbf{N} = \big( y_u z_v - z_u y_v, \ z_u x_v - x_u z_v, \ x_u y_v - y_u x_v \big) . $$ {#eq:surf-normal-coordinates}
每个坐标都是雅可比矩阵$\mathbf{r}$中两行构成的行列式，阶数为$2 \times 2$，所以$\mathbf{N} \ne \mathbf{0}$成立当且仅当这个$3 \times 2$矩阵的秩为 2。

## 正则曲面片

参数化在某些点可能出现$\mathbf{N} = \mathbf{0}$，也可能把同一个点覆盖两次。我们在$D$的边界上允许这两种情况（球面和环面就是这样），但在$D$的内部不允许。

::: definition def:regular-surface-patch (正则曲面片)
参数曲面 $\mathbf{r}$，其参数域为 $D$，若 $\mathbf{r}$ 在 $D$ 内部是一对一的，且 $\mathbf{N}(u, v) \ne \mathbf{0}$ 对 $D$ 内部的每一个 $(u, v)$ 成立，则该参数曲面为一个**正则曲面片**。
:::

::: lean def:regular-surface-patch
:::

$D$的边界测度为零，所以不影响后面各节的积分。这就是我们在那里允许坏点的原因。

::: definition def:surf-tangent-plane (曲面片的切平面)
设$\mathbf{r}$为一个正则曲面片，设$(u_0, v_0)$为$D$内部的一点，设$\mathbf{p} = \mathbf{r}(u_0, v_0)$和$\mathbf{N} = \mathbf{N}(u_0, v_0)$。曲面片在$\mathbf{p}$处的切平面是经过$\mathbf{p}$且由$\mathbf{r}_u(u_0, v_0)$和$\mathbf{r}_v(u_0, v_0)$张成的平面。其方程为
$$ \mathbf{N} \cdot (\mathbf{x} - \mathbf{p}) = 0 . $$
:::

::: lean def:surf-tangent-plane
:::

两个描述给出了同一个平面。向量$\mathbf{r}_u$和$\mathbf{r}_v$都与$\mathbf{N}$垂直，因此点$\mathbf{p} + s\mathbf{r}_u + t\mathbf{r}_v$满足该方程。反之，平面$\mathbf{N} \cdot (\mathbf{x} - \mathbf{p}) = 0$是二维的，且包含由$\mathbf{r}_u$和$\mathbf{r}_v$张成的平面，该平面是二维的，因为$\mathbf{N} \ne \mathbf{0}$。

切平面包含表面中通过$\mathbf{p}$的每条曲线的速度。设$t \mapsto (u(t), v(t))$为定义在$D$上的$C^1$类曲线，且满足$(u(0), v(0)) = (u_0, v_0)$。由链式法则（@thm:chain-rule-rn）可知，该曲线$\boldsymbol{\gamma}(t) = \mathbf{r}(u(t), v(t))$在表面上的速度为
$$ \boldsymbol{\gamma}'(0) = u'(0) \, \mathbf{r}_u(u_0, v_0) + v'(0) \, \mathbf{r}_v(u_0, v_0) , $$ {#eq:surf-curve-velocity}
$\mathbf{r}_u$与$\mathbf{r}_v$的组合。@fig:surf-tangent-vectors展示了两个速度、它们张成的平行四边形以及法向量。

::: figure fig:surf-tangent-vectors {fig=n2-tangent-vectors width=0.65}
抛物面$z = 2 - (x^2 + y^2)/2$作为图形。在点$\mathbf{p} = \mathbf{r}(0.6, 0.4)$处，两条坐标曲线的速度$\mathbf{r}_x = (1, 0, -0.6)$和$\mathbf{r}_y = (0, 1, -0.4)$张成切平面的一块。它们的叉积$\mathbf{N} = (0.6, 0.4, 1)$垂直于两者。
:::

## 例题

::: example ex:surf-graph-normal (函数图像的法向量)
对于图形$\mathbf{r}(x, y) = (x, y, f(x, y))$，我们有$\mathbf{r}_x = (1, 0, f_x)$和$\mathbf{r}_y = (0, 1, f_y)$，而@eq:surf-normal-coordinates给出
$$ \mathbf{N} = \mathbf{r}_x \times \mathbf{r}_y = \big( -f_x, \ -f_y, \ 1 \big) . $$ {#eq:surf-graph-normal}
第三个坐标是 1，所以$\mathbf{N} \ne \mathbf{0}$处处成立。又因为它保持$x$和$y$不变，所以映射是一对一的。因此，每个$C^1$类函数的图像都是正则曲面片。向量$\mathbf{N}$竖直向上，它等于@def:tangent-plane的法向量$(f_x, f_y, -1)$乘以$-1$，所以曲面片的切平面就是第四章的切平面。
:::

::: example ex:surf-sphere-normal (球面的法向量)
对于球体@ex:surf-sphere，
$$ \mathbf{r}_\varphi = (a \cos\varphi \cos\theta, \ a \cos\varphi \sin\theta, \ -a \sin\varphi) , \qquad \mathbf{r}_\theta = (-a \sin\varphi \sin\theta, \ a \sin\varphi \cos\theta, \ 0) . $$
由@eq:surf-normal-coordinates，
$$ \mathbf{N} = \big( a^2 \sin^2\varphi \cos\theta, \ a^2 \sin^2\varphi \sin\theta, \ a^2 \sin\varphi \cos\varphi \big) = a \sin\varphi \, \mathbf{r}(\varphi, \theta) . $$ {#eq:surf-sphere-normal}
所以$\mathbf{N}$是位置向量的倍数，且$\lVert \mathbf{N} \rVert = a \sin\varphi \cdot a = a^2 \sin\varphi$。当$0 < \varphi < \pi$时，$\sin\varphi > 0$：法向量不是$\mathbf{0}$，且指向球面外。在两极$\varphi = 0$和$\varphi = \pi$处，它是$\mathbf{0}$，因为那里矩形的一整条边都收缩到一个点，且$\mathbf{r}_\theta = \mathbf{0}$。这些点在定义域的边界上，所以球面是正则曲面片。
:::

::: example ex:surf-torus-normal (环面的法向量)
对于环面@eq:surf-torus，令$w = R + a \cos v$。则
$$ \mathbf{r}_u = (-w \sin u, \ w \cos u, \ 0) , \qquad \mathbf{r}_v = (-a \sin v \cos u, \ -a \sin v \sin u, \ a \cos v) , $$
于是
$$ \mathbf{N} = a w \, \big( \cos u \cos v, \ \sin u \cos v, \ \sin v \big) . $$
括号中的向量长度为1，所以 $\lVert \mathbf{N} \rVert = a (R + a \cos v)$，其值至少为 $a(R - a) > 0$。环面是一个正则曲面片，其法向量永不为 $\mathbf{0}$，即使在正方形的边界上也是如此。
:::

::: example ex:surf-revolution-normal (旋转曲面的法向量)
对于旋转曲面@eq:surf-revolution，$\mathbf{r}_t = (g' \cos\theta, \ g' \sin\theta, \ h')$，$\mathbf{r}_\theta = (-g \sin\theta, \ g \cos\theta, \ 0)$，所以
$$ \mathbf{N} = g \, \big( -h' \cos\theta, \ -h' \sin\theta, \ g' \big) , \qquad \lVert \mathbf{N} \rVert = g \sqrt{g'^2 + h'^2} . $$ {#eq:surf-revolution-normal}
当轮廓曲线与轴相交（$g = 0$）或停止（$g' = h' = 0$）时，法向量为$\mathbf{0}$。@ex:surf-cylinder-cone中的圆锥面有$g(s) = h(s) = s$，所以$\mathbf{N} = (-s \cos\theta, -s \sin\theta, s)$。在顶点处它是$\mathbf{0}$，因为圆锥面在那里没有切平面。
:::

::: pitfall pit:surf-bad-parameters (法向量取决于映射)
法向量为零可能只是因为参数选得不好，而不是曲面本身有问题。映射$\mathbf{r}(u, v) = (u^3, v, 0)$在$[-1, 1]^2$上参数化$xy$平面内的一个正方形，但$\mathbf{r}_u = (3u^2, 0, 0)$当$u = 0$时为$\mathbf{0}$，所以$\mathbf{N} = \mathbf{0}$在定义域内的一整条直线上成立。映射$\mathbf{r}(u, v) = (u, v, 0)$参数化同一个正方形，此时$\mathbf{N} = (0, 0, 1)$。但是在圆锥的顶点处，任何参数化都无济于事，因为圆锥在那里没有切平面。
:::

## 曲面的光滑点

按照@sec:surf-parametrized的意义，一个曲面$S$可以由若干片覆盖，且一个点可能位于一个区域的边界上，同时又在另一个区域的内部。对于球面而言，半圆$\theta = 0$上的点位于@ex:surf-sphere区域的边界上，但它们在具有$\theta$在$[-\pi, \pi]$中的同一映射的区域内部。

若存在一个正则曲面片$\mathbf{r}$覆盖$S$中$\mathbf{p}$附近的全部点，并且对定义域的内点$(u_0, v_0)$满足$\mathbf{p} = \mathbf{r}(u_0, v_0)$，就称$S$中的点$\mathbf{p}$为光滑点。于是$S$在$\mathbf{p}$处有@def:surf-tangent-plane的切平面。两个这样的曲面片给出同一个切平面，正如@sec:surf-reparametrization中所证明的，因此切平面属于$S$。球面或环面上的每一点都是光滑点。锥的顶点和立方体的棱上的点则不是光滑点。

::: check chk:surf-normal
1. 计算$\mathbf{N}$在$\mathbf{r}(u, v) = (u, \ v, \ u^2 - v^2)$的$(1, 1)$处的值，并写出该点处切平面的方程。
2. 证明半径为 @ex:surf-cylinder-cone 的圆柱体具有 $\mathbf{N} = (a \cos\theta, a \sin\theta, 0)$。它的方向是指向圆柱体内部还是外部？
:::

---
title: 方向与通量
---

流体在空间中流动，速度场为 $\mathbf{F}$。把一个面积为 $\Delta S$ 的小平面网放在流体中。在很短的时间 $\Delta t$ 内，有多少流体穿过该网？若 $\mathbf{F}$ 是常向量，穿过的流体形成一个斜棱柱，该网是它的底面，棱边为 $\mathbf{F} \, \Delta t$。设 $\mathbf{n}$ 为该网的单位法向量。棱柱的高是棱边沿 $\mathbf{n}$ 方向的分量 $|\mathbf{F} \cdot \mathbf{n}| \, \Delta t$，因此体积为 $|\mathbf{F} \cdot \mathbf{n}| \, \Delta t \, \Delta S$。

$\mathbf{F} \cdot \mathbf{n}$的符号告诉我们方向。当流体流向指向$\mathbf{n}$的一侧时，符号为正；反之则为负。因此，通过网面的流量是$(\mathbf{F} \cdot \mathbf{n}) \, \Delta S$，带有符号；通过曲面的流量是$\mathbf{F} \cdot \mathbf{n}$的积分。这个数值依赖于$\mathbf{n}$的选择，所以我们必须先确定曲面的一侧。

## 方向

::: definition def:orientation-surface (曲面的方向)
设$S$为一个曲面。$S$的一个**定向**是连续映射$\mathbf{n}$，它为$S$的每个光滑点$\mathbf{p}$指定一个单位向量$\mathbf{n}(\mathbf{p})$，该向量垂直于$S$在$\mathbf{p}$处的切平面。带有定向的曲面称为[定向曲面]{.idx}，能赋予定向的曲面称为[可定向]{.idx}。
:::

::: lean def:orientation-surface
:::

在每个光滑点，与切平面垂直的单位向量有两个，定向就是连续地从中选取一个。若$\mathbf{n}$是定向，则$-\mathbf{n}$也是定向。

正则曲面片$\mathbf{r}$为满足$(u, v)$在$D$内的点$\mathbf{r}(u, v)$给出一个定向：
$$ \mathbf{n} = \frac{\mathbf{r}_u \times \mathbf{r}_v}{\lVert \mathbf{r}_u \times \mathbf{r}_v \rVert} . $$
我们称之为该曲面片的定向。对于@ex:surf-sphere-normal的球面，这个定向是向外的单位法向量$\mathbf{r}/a$，该公式在整个球面上连续，因此球面是可定向的。环面也是如此。对于图像，曲面片的定向$(x, y, f(x, y))$由@eq:surf-graph-normal可知是向上的。对于闭曲面，如球面、环面或立方体的边界，除非另有说明，我们使用[外法向量]{.idx}。

## 莫比乌斯带

取一条长纸带，一端扭转半圈，再把两端粘在一起，就得到**莫比乌斯带**。我们用一个长 1 的线段参数化它：线段的中点在$xy$平面内半径为 2 的圆上运动，中点绕圆一周时，线段转半圈：
$$ \mathbf{r}(u, v) = \Big( \big( 2 + v \cos\tfrac{u}{2} \big) \cos u, \ \big( 2 + v \cos\tfrac{u}{2} \big) \sin u, \ v \sin\tfrac{u}{2} \Big) , \quad (u, v) \in [0, 2\pi] \times \big[ -\tfrac{1}{2}, \tfrac{1}{2} \big] . $$ {#eq:surf-mobius}
当$u = 0$时，线段是水平的，从$(1.5, 0, 0)$伸到$(2.5, 0, 0)$。当$u$从 0 变到$2\pi$时，角度$u/2$从 0 变到$\pi$，所以线段上下颠倒。纸带两端带扭转地粘合：$\mathbf{r}(2\pi, v) = \mathbf{r}(0, -v)$。

该公式对所有实数$u$定义了$\mathbf{r}$，并以$\mathbf{r}(u + 2\pi, v) = \mathbf{r}(u, -v)$为周期重复。因此，同一映射作用于$[u_0 - \pi, u_0 + \pi] \times [-\tfrac12, \tfrac12]$时，也能覆盖带状区域，且缝线位于另一侧，带状区域中不在边缘的每一点都是光滑点。

::: proposition prop:mobius-not-orientable (莫比乌斯带没有定向)
莫比乌斯带 @eq:surf-mobius 不是可定向的。
:::

::: proof
在中心圆上，有$\mathbf{c}(u) = \mathbf{r}(u, 0) = (2\cos u, 2\sin u, 0)$、$\mathbf{r}_u = (-2\sin u, 2\cos u, 0)$和$\mathbf{r}_v = (\cos\tfrac{u}{2} \cos u, \ \cos\tfrac{u}{2} \sin u, \ \sin\tfrac{u}{2})$。它们的叉积是
$$ \mathbf{N}(u, 0) = 2 \Big( \cos u \sin\tfrac{u}{2}, \ \sin u \sin\tfrac{u}{2}, \ -\cos\tfrac{u}{2} \Big) , $$
一个长度为2的向量。所以$\mathbf{N}(0, 0) = (0, 0, -2)$，而$\mathbf{N}(2\pi, 0) = (0, 0, 2)$，在同一点$\mathbf{c}(0) = \mathbf{c}(2\pi) = (2, 0, 0)$。

假设$\mathbf{n}$是带子的一个定向。在点$\mathbf{c}(u)$处，向量$\mathbf{n}(\mathbf{c}(u))$是与切平面垂直的单位向量，因此它等于$\pm \mathbf{N}(u, 0)/2$。令
$$ \lambda(u) = \mathbf{n}\big( \mathbf{c}(u) \big) \cdot \frac{\mathbf{N}(u, 0)}{2} , \quad 0 \le u \le 2\pi . $$
则对每个$u$，$\lambda(u)$是$1$或$-1$，且$\lambda$连续，因为$\mathbf{n}$、$\mathbf{c}$和$\mathbf{N}$都连续。由介值定理，在区间上取值仅为 $\pm 1$ 的连续函数必为常数。但 $\mathbf{n}(\mathbf{c}(2\pi)) = \mathbf{n}(\mathbf{c}(0))$ 与 $\mathbf{N}(2\pi, 0) = -\mathbf{N}(0, 0)$，所以 $\lambda(2\pi) = -\lambda(0)$。这是矛盾。
:::

::: lean prop:mobius-not-orientable
:::

@fig:surf-mobius给出了证明过程：沿中心圆连续地移动一个法向量，绕一圈回到原处时，它指向了另一侧。带子只有一个面。蚂蚁沿中心圆走一圈回到起点时，会上下颠倒：它仍在纸上的同一位置，却站在原来背对它的那一面上。

::: figure fig:surf-mobius {fig=n2-mobius width=0.75}
莫比乌斯带 @eq:surf-mobius。箭头显示了中心圆上八个点处的法向量 $\mathbf{N}(u, 0)/2$，对于 $u = 0, \pi/4, \dots, 7\pi/4$，以及末端处的 $u = 2\pi$。法向量连续旋转，到达末端时方向与起始时相反，原本朝下的方向变为朝上。$u = 0$ 处的深色箭头和 $u = 2\pi$ 处的浅色箭头位于同一点。箭头中位于带子后方的部分透过带子显示，且变暗。
:::

## 通量

::: definition def:flux-integral (通量积分)
设$\mathbf{r}$为正则曲面片，参数域为$D$，设$S = \mathbf{r}(D)$，又设$\mathbf{F}$是包含$S$的开集上的连续向量场。$\mathbf{F}$穿过$S$的**通量积分**是
$$ \iint_S \mathbf{F} \cdot d\mathbf{S} = \iint_D \mathbf{F}\big( \mathbf{r}(u, v) \big) \cdot \big( \mathbf{r}_u \times \mathbf{r}_v \big) \, dA . $$ {#eq:surf-flux}
取一个由有限个曲面片组成的有向曲面，各曲面片的像只在边界处相交，并给每个曲面片赋予曲面的定向。那么，通量积分就是各曲面片上积分之和。
:::

::: lean def:flux-integral
:::

记$d\mathbf{S} = (\mathbf{r}_u \times \mathbf{r}_v) \, du \, dv$为[向量面积元]{.idx}。由于在$D$中$\mathbf{r}_u \times \mathbf{r}_v = \mathbf{n} \, \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert$，其中$\mathbf{n}$是该曲面片的定向，因此有$d\mathbf{S} = \mathbf{n} \, dS$，并且
$$ \iint_S \mathbf{F} \cdot d\mathbf{S} = \iint_S \mathbf{F} \cdot \mathbf{n} \, dS . $$ {#eq:surf-flux-normal}
通量是$\mathbf{F}$的法向分量的曲面积分，正如本节开头的流体图景所示。@fig:surf-flux-through-surface展示了一个穿过曲面的场，以及该场在几个点处的法向分量。

::: figure fig:surf-flux-through-surface {fig=n2-flux-through-surface width=0.7}
常向量场$\mathbf{F} = (0.4, 0.2, 1)$（灰色）穿过$f(x, y) = 0.3 \sin(x) \cos(y)$在正方形$[-1.5, 1.5]^2$上的图像。彩色箭头是向上定向的单位法向量$\mathbf{n}$。通过该曲面的通量是$\mathbf{F} \cdot \mathbf{n}$的积分，这里每一点处它都是正的，因为该场在各处都向上穿过曲面。
:::

若用$-\mathbf{n}$代替$\mathbf{n}$，通量变号。在可定向曲面上，只有先确定定向，通量才有意义。在莫比乌斯带上，通量根本没有意义。

## 例

::: example ex:surf-radial-flux (穿过球面的径向场)
设$\mathbf{F}(\mathbf{x}) = \mathbf{x}$，并设$S$为半径为$a$的球面，取外法向量。由@eq:surf-sphere-normal有$\mathbf{N} = a \sin\varphi \, \mathbf{r}$，所以
$$ \mathbf{F}(\mathbf{r}) \cdot \mathbf{N} = a \sin\varphi \, \lVert \mathbf{r} \rVert^2 = a^3 \sin\varphi , \qquad \iint_S \mathbf{F} \cdot d\mathbf{S} = \int_0^{2\pi} \int_0^\pi a^3 \sin\varphi \, d\varphi \, d\theta = 4\pi a^3 . $$
用@eq:surf-flux-normal更快：在球面上$\mathbf{F} \cdot \mathbf{n} = \mathbf{x} \cdot \mathbf{x}/a = a$，所以通量是面积$4\pi a^2$的$a$倍。
:::

::: example ex:surf-inverse-square (平方反比场)
原点处点电荷的电场是$\mathbf{E}(\mathbf{x}) = \mathbf{x} / \lVert \mathbf{x} \rVert^3$的倍数。其大小$1/\lVert \mathbf{x} \rVert^2$随距离的平方衰减。在半径为$a$的球面上，以向外为法向量，有$\mathbf{E} \cdot \mathbf{n} = (\mathbf{x}/a^3) \cdot (\mathbf{x}/a) = 1/a^2$，所以
$$ \iint_S \mathbf{E} \cdot d\mathbf{S} = \frac{1}{a^2} \cdot 4\pi a^2 = 4\pi . $$
通量对每个半径都相同。场强随距离减弱的速率，恰好等于球面面积增长的速率。在第15章中，高斯定理解释了这一点，并表明通过围绕原点的每一个闭合曲面的通量都是$4\pi$。
:::

对于具有向上方向的图形$z = f(x, y)$，定义在$D$上，@eq:surf-graph-normal给出$\mathbf{F} = (P, Q, R)$的通量为
$$ \iint_S \mathbf{F} \cdot d\mathbf{S} = \iint_D \big( -P f_x - Q f_y + R \big) \, dA , $$ {#eq:surf-graph-flux}
其中$P$、$Q$和$R$在$(x, y, f(x, y))$处求值。垂直落下的雨具有场$\mathbf{F} = (0, 0, -c)$，该公式对位于$D$上的每个屋顶$z = f(x, y)$给出$-c \operatorname{area}(D)$。屋顶接收的雨水只取决于它的投影区域，与屋顶的形状无关。

::: example ex:surf-cube-flux (立方体的出流)
设$S$是立方体$[0, 1]^3$的边界，取向外法向量，并设$\mathbf{F}(x, y, z) = (x, y, z)$。在每个面上，向外法向量是常向量$\pm \mathbf{e}_i$，我们逐面使用@eq:surf-flux-normal。在面$x = 1$上，有$\mathbf{n} = \mathbf{e}_1$和$\mathbf{F} \cdot \mathbf{n} = x = 1$，因此这个面贡献的面积 1。在面$x = 0$上，有$\mathbf{n} = -\mathbf{e}_1$和$\mathbf{F} \cdot \mathbf{n} = -x = 0$。其余四个面的情况相同，因此流出立方体的通量是$1 + 1 + 1 = 3$。这是立方体体积的 3 倍。第15章会告诉我们原因：数字 3 就是这个场的散度$\partial x/\partial x + \partial y/\partial y + \partial z/\partial z$。
:::

::: check chk:surf-flux
1. 计算$\mathbf{F} = (0, 0, z)$通过半径为$a$的球面的向外通量。使用@ex:surf-sphere-z2。
2. 计算向量场$\mathbf{F} = (y, -x, 0)$从半径为$a$的球面流出的通量。用场的方向解释结果。
:::

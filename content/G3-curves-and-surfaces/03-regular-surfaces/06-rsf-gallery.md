---
title: 旋转曲面、可展曲面与管状曲面
---

三种构造给出了后面各章中的大多数曲面：一条平面曲线绕轴旋转，一条直线沿曲线移动，或者一个小圆沿空间曲线移动。对每一种构造，我们都找出它在何处是正则的。

## 旋转曲面

设$\boldsymbol{\beta}(v) = (f(v), g(v))$（其中$v \in I$）是$xz$平面内半平面$f > 0$中的一条曲线。它绕$z$轴旋转时，扫出旋转曲面
$$ \mathbf{x}(u, v) = \big( f(v) \cos u, \ f(v) \sin u, \ g(v) \big) . $$ {#eq:rsf-revolution}
曲线$u = \text{const}$是[子午线]{.idx}，曲线$v = \text{const}$是[纬线]{.idx}。

::: proposition prop:rsf-revolution (旋转曲面是正则的)
设$\boldsymbol{\beta}$在开区间$I$上正则且一一对应，其反函数在其像集上连续。则@eq:rsf-revolution的像集$S$为一个正则曲面，且$\lVert \mathbf{x}_u \times \mathbf{x}_v \rVert = f\sqrt{f'^2 + g'^2}$。
:::

::: proof
这个范数是 N2 中的@eq:surf-revolution-normal，并且它是正的，因为$f > 0$和$\boldsymbol{\beta}' \ne \mathbf{0}$。取$\mathbf{x}$在$(0, 2\pi) \times I$上和$(-\pi, \pi) \times I$上的限制。它们覆盖$S$。在第一张限制坐标图上，像中的点$(x, y, z)$确定了$(0, 2\pi)$中的极角$u$，这个极角在半平面$\{y = 0, x \ge 0\}$之外连续；而$v = \boldsymbol{\beta}^{-1}\big( \sqrt{x^2 + y^2}, z \big)$也连续。所以这个限制是一一对应的，且逆映射连续；它的像是$S$去掉一条经线，在$S$中是开集。第二张坐标图同理。
:::

当$f = A + R\cos v$、$g = R\sin v$且$A > R > 0$时，环面有一条闭合的轮廓圆。把$v$限制在两个长度小于$2\pi$的开区间上，这两个区间覆盖整个圆，同样的证明对四张坐标图成立。它的面积元素为$R(A + R\cos v)$。[悬链面]{.idx}在$I = \mathbb{R}$上满足$f = \cosh v$和$g = v$。它是悬链线的旋转曲面，第11章将表明它是极小曲面。

## 直纹曲面

::: definition def:rsf-ruled-surface (直纹曲面)
设$\boldsymbol{\alpha}$和$\mathbf{w}$是开区间$J$到$\mathbb{R}^3$的光滑映射，且$\mathbf{w}(t) \ne \mathbf{0}$。**直纹曲面**是指这样一个正则曲面：它在每一点附近都由形如下式的坐标图给出：
$$ \mathbf{x}(t, v) = \boldsymbol{\alpha}(t) + v\,\mathbf{w}(t) . $$ {#eq:rsf-ruled}
直线$v \mapsto \boldsymbol{\alpha}(t) + v\,\mathbf{w}(t)$称为[直母线]{.idx}，而$\boldsymbol{\alpha}$称为[准线]{.idx}。
:::

::: lean def:rsf-ruled-surface
:::

由@eq:rsf-ruled得$\mathbf{x}_t = \boldsymbol{\alpha}' + v\,\mathbf{w}'$和$\mathbf{x}_v = \mathbf{w}$，所以该映射在下列位置是正则的：
$$ \mathbf{x}_t \times \mathbf{x}_v = \boldsymbol{\alpha}' \times \mathbf{w} + v\,\mathbf{w}' \times \mathbf{w} \ne \mathbf{0} . $$ {#eq:rsf-ruled-normal}

::: example ex:rsf-ruled (柱面、锥面和螺旋面)
1. [一般柱面]{.idx}的$\mathbf{w}$是常向量。对于位于$z = 0$中的正则平面曲线$\boldsymbol{\alpha}$，若$\mathbf{w} = \mathbf{e}_3$，则@eq:rsf-ruled-normal等于$\boldsymbol{\alpha}' \times \mathbf{e}_3 \ne \mathbf{0}$。
2. [一般锥面]{.idx}的顶点$\boldsymbol{\alpha}$是固定的。对于单位球面上的正则曲线$\mathbf{w}$，若$v > 0$，则@eq:rsf-ruled-normal等于$v\,\mathbf{w}' \times \mathbf{w} \ne \mathbf{0}$，因为$\mathbf{w}' \perp \mathbf{w}$。顶点$v = 0$不在曲面上，这正是@prop:rsf-cone所要求的。
3. 在$c \ne 0$时，[螺旋面]{.idx}$\mathbf{x}(t, v) = (v\cos t, v\sin t, ct)$有$\boldsymbol{\alpha} = (0, 0, ct)$和$\mathbf{w} = (\cos t, \sin t, 0)$。这里$\mathbf{x}_t \times \mathbf{x}_v = (-c\sin t, c\cos t, -v)$，其长度为$\sqrt{c^2 + v^2} > 0$。像中的点$(x, y, z)$能反解出$t = z/c$和$v = x\cos t + y\sin t$，二者都连续。所以$\mathbf{x}$是全部$\mathbb{R}^2$上的一张坐标图。
:::

一个曲面可以包含多个直线族。

::: definition def:rsf-doubly-ruled (双直纹面)
一个正则曲面是**双直纹曲面**，当通过其上每一点都存在两条不同的直线，且在该点附近这些直线的开线段位于曲面上。
:::

::: lean def:rsf-doubly-ruled
:::

::: proposition prop:rsf-hyperboloid-ruled (双曲面是双直纹的)
过双曲面$S \colon x^2 + y^2 - z^2 = 1$上的每一点$\mathbf{p}$，恰好有两条直线位于$S$内。以$\boldsymbol{\alpha}(t) = (\cos t, \sin t, 0)$为参考，它们就是直线$\boldsymbol{\alpha}(t) + v\,\big( \boldsymbol{\alpha}'(t) \pm \mathbf{e}_3 \big)$。
:::

::: proof
设 $\mathbf{d} \ne \mathbf{0}$。由于 $\mathbf{p} \in S$，点 $\mathbf{p} + s\mathbf{d}$ 在 $S$ 上当且仅当
$$ 2s\,(p_1d_1 + p_2d_2 - p_3d_3) + s^2\,(d_1^2 + d_2^2 - d_3^2) = 0 . $$
这对所有$s$成立当且仅当两个括号都是$0$。若$d_3 = 0$，则第二个式子给出$\mathbf{d} = \mathbf{0}$，因此可将$\mathbf{d}$缩放为$d_3 = 1$。于是$(d_1, d_2)$位于单位圆上，并且在直线$p_1x + p_2y = p_3$上。这条直线到原点的距离是$|p_3|/\sqrt{p_1^2 + p_2^2} = |p_3|/\sqrt{1 + p_3^2} < 1$，因此它与圆恰好有两个交点。

对于第二个命题，点$\boldsymbol{\alpha}(t) + v\,(\boldsymbol{\alpha}' \pm \mathbf{e}_3) = (\cos t - v\sin t, \ \sin t + v\cos t, \ \pm v)$具有$x^2 + y^2 = 1 + v^2 = 1 + z^2$，因此这些直线位于$S$中。它的前两个坐标是向量$(1, v)$绕角度$t$旋转得到的。设$\mathbf{p} \in S$和$v = \pm p_3$。向量$(1, v)$和$(p_1, p_2)$长度相同为$\sqrt{1 + p_3^2}$，因此存在某个角度$t$，使得一个向量可旋转到另一个。那么对于每种符号，$\mathbf{p}$位于具有该$t$的直线上。两条直线的方向分别为$\boldsymbol{\alpha}' \pm \mathbf{e}_3$，因此它们不同。
:::

::: lean prop:rsf-hyperboloid-ruled
:::

@fig:rsf-ruled展示了双曲面上的两个族，以及螺旋面和一个管面。双曲抛物面$z = xy$也是双重可直的（@exr:rsf-saddle-ruled），且每一个方向上，过其中每一点都有一条直线位于该平面内。

## 管状物

设$\boldsymbol{\beta}$为一条以弧长参数化的曲线，其曲率是$\kappa > 0$，因此它具有Frenet框架$\mathbf{T}, \mathbf{N}, \mathbf{B}$，且设$r > 0$。

::: definition def:rsf-tube (管状物)
关于$\boldsymbol{\beta}$、半径为$r$的**管状曲面**是下列映射的像：
$$ \mathbf{x}(s, \theta) = \boldsymbol{\beta}(s) + r\,\big( \cos\theta\,\mathbf{N}(s) + \sin\theta\,\mathbf{B}(s) \big) . $$ {#eq:rsf-tube}
:::

::: lean def:rsf-tube
:::

设 $\mathbf{n} = \cos\theta\,\mathbf{N} + \sin\theta\,\mathbf{B}$ 和 $\mathbf{e} = -\sin\theta\,\mathbf{N} + \cos\theta\,\mathbf{B}$。Frenet 方程 @eq:cur-frenet 给出
$$ \mathbf{x}_s = (1 - r\kappa\cos\theta)\,\mathbf{T} + r\tau\,\mathbf{e} , \qquad \mathbf{x}_\theta = r\,\mathbf{e} , \qquad \mathbf{x}_s \times \mathbf{x}_\theta = -r\,(1 - r\kappa\cos\theta)\,\mathbf{n} . $$ {#eq:rsf-tube-normal}
管子在$r\kappa\cos\theta \ne 1$处是正则的，在每个点当$r\kappa < 1$时成立。单位法向量为$\pm\mathbf{n}$，即从圆心指向该点的方向。若两条远处的弧段$\boldsymbol{\beta}$相互靠近，映射仍可能自交。对于一个没有重合点的闭合曲线，当$r$足够小时，该管子是一个正则曲面，若$\boldsymbol{\beta}$是结状的，则为结状环面。此处不予证明。

::: figure fig:rsf-ruled {fig=g3-rsf-ruled width=1.0}
左：螺旋面及其母线。中：双曲面$x^2 + y^2 - z^2 = 1$及其两条族的直线@prop:rsf-hyperboloid-ruled。右：关于螺线$(\cos t, \sin t, 0.4t)$的半径为$r = 0.3$的管面$0 \le t \le 4\pi$，其中$r\kappa = 0.26$。
:::

::: check chk:rsf-gallery
1. 求球面作为绕$f = \cos v$旋转的旋转曲面时的子午线与纬线，如$g = \sin v$所示。
2. 兰兰的曲面$\mathbf{x}(t, v) = (t, 0, 0) + v\,(0, \cos t, \sin t)$在哪些地方是正则的？
3. 证明以半径为$A > r$的圆为轴线的管状曲面，经变换$\theta \mapsto \pi - \theta$后，成为半径为@eq:surf-torus、具有$a = r$和$R = A$的托里拆利面。
:::

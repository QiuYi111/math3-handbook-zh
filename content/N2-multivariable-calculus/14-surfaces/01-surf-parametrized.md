---
title: 参数化曲面
---

一条曲线有一个参数$t$，它在某个区间内变化。一个曲面有两个参数$u$和$v$，它们在平面的一个区域$D$内变化。本章中所说的区域，是第十章所指的那种：一个闭合且有界的集合，且是乔丹可测的（@def:jordan-measurable），因此其上的连续函数存在积分。矩形、圆盘以及两图形之间的区域都属于此类。

::: definition def:parametrized-surface (参数化曲面)
设$D \subseteq \mathbb{R}^2$是闭且有界的若尔当可测集。以$D$为参数域的**参数曲面**是定义在包含$D$的开集$U$上的$C^1$类映射$\mathbf{r} \colon U \to \mathbb{R}^3$，我们使用它在$D$上的取值。我们记
$$ \mathbf{r}(u, v) = \big( x(u, v), \ y(u, v), \ z(u, v) \big) , $$
我们称其像$S = \mathbf{r}(D)$为$\mathbf{r}$参数化的曲面。
:::

::: lean def:parametrized-surface
:::

我们也称参数化曲面为一个[片]{.idx}，因为它的像常常只是更大曲面的一块。

我们要求一个包含$D$的开集$U$，理由与第13章相同。则偏导数$\mathbf{r}_u = \partial \mathbf{r} / \partial u$和$\mathbf{r}_v = \partial \mathbf{r} / \partial v$在$D$的边界上也存在，并且在$D$上连续。$\mathbf{r}_u$的每个坐标是$\mathbf{r}$坐标的偏导数，因此$\mathbf{r}_u = (x_u, y_u, z_u)$。

若固定$v = v_0$，映射$u \mapsto \mathbf{r}(u, v_0)$是曲面上的一条曲线，其速度为$\mathbf{r}_u(u, v_0)$。若固定$u = u_0$，得到第二条曲线，其速度为$\mathbf{r}_v(u_0, v)$。这些是参数化的**坐标曲线**。$D$上的网格线变为$S$上的坐标曲线网格，@fig:surf-patch展示了球面的一部分。

::: figure fig:surf-patch {fig=n2-surface-patch width=0.95}
参数化曲面。左图：$(\varphi, \theta)$平面中的参数域$D = [\pi/6, \pi/2] \times [0, \pi/2]$，带有网格线。右图：它在$\mathbf{r}(\varphi, \theta) = (\sin\varphi \cos\theta, \sin\varphi \sin\theta, \cos\varphi)$下的像，即单位球面的一块。每条竖直线变为一条纬线，每条水平线变为一条经线。点$\mathbf{r}(\varphi_0, \theta_0)$是标记点$(\varphi_0, \theta_0)$的像。
:::

本章中，[曲面]{.idx}是指一个参数化曲面的像，或有限多个这样的像的并集，例如立方体的六个正方形面。之所以需要并集，是因为有些曲面（如立方体的边界）不能由一个没有角点的$C^1$类映射作为其像得到。

## 函数图像

::: example ex:surf-graph (函数的图像)
设$f$是在包含区域$D$的开集上属于$C^1$类的函数。
$$ \mathbf{r}(x, y) = \big( x, \ y, \ f(x, y) \big) , \quad (x, y) \in D , $$
该映射参数化了$f$在$D$上的图像。这里参数就是坐标$x$和$y$本身。偏导数是$\mathbf{r}_x = (1, 0, f_x)$和$\mathbf{r}_y = (0, 1, f_y)$。坐标曲线是图形与平面$y = y_0$和$x = x_0$的交线，我们在第4章用它们定义了偏导数。
:::

非竖直的平面是函数的图像。也可以用平面上一点$\mathbf{p}$和两个不平行向量$\mathbf{a}$和$\mathbf{b}$，把平面参数化为$\mathbf{r}(u, v) = \mathbf{p} + u\mathbf{a} + v\mathbf{b}$，如 A1 中那样。这时每一点处都有$\mathbf{r}_u = \mathbf{a}$和$\mathbf{r}_v = \mathbf{b}$。

## 球面、圆柱面和圆锥面

::: example ex:surf-sphere (球面)
球坐标（@def:spherical-map）中固定半径$a > 0$，给出映射
$$ \mathbf{r}(\varphi, \theta) = \big( a \sin\varphi \cos\theta, \ a \sin\varphi \sin\theta, \ a \cos\varphi \big) , \quad (\varphi, \theta) \in [0, \pi] \times [0, 2\pi] . $$
它的像是一个球面 $x^2 + y^2 + z^2 = a^2$，因为 $a^2 \sin^2\varphi (\cos^2\theta + \sin^2\theta) + a^2 \cos^2\varphi = a^2$。角度 $\varphi$从正 $z$轴测量，如同第五章所述，而 $\theta$是 $xy$平面内的角度。坐标曲线是纬线，其中 $\varphi$为常数，以及经线，其中 $\theta$为常数。图 @fig:surf-sphere-parametrization展示了这两个角度。
:::

::: figure fig:surf-sphere-parametrization {fig=n2-sphere-parametrization width=0.55}
球坐标中半径为$a$的球面。点$\mathbf{r}(\varphi, \theta)$与正$z$轴的夹角为$\varphi$，与正$x$轴的夹角为$\theta$，后者在$xy$平面内测量。过该点有一条纬线（$\varphi$为常数）和一条经线（$\theta$为常数）。
:::

这个映射在矩形的边上不是一一对应的。整条边$\varphi = 0$映射到北极点$(0, 0, a)$，边$\varphi = \pi$映射到南极点，边$\theta = 0$和$\theta = 2\pi$都映射到同一个半圆。在矩形内部，映射是一一对应的。我们在@sec:surf-normal中会看到这些边不造成影响，因为它们的面积为0。

::: example ex:surf-cylinder-cone (一个圆柱和一个圆锥)
柱坐标中固定半径$a$，给出高度$0$和$h$之间的圆柱面$x^2 + y^2 = a^2$：
$$ \mathbf{r}(\theta, z) = (a \cos\theta, \ a \sin\theta, \ z) , \quad (\theta, z) \in [0, 2\pi] \times [0, h] . $$
圆锥面$z = \sqrt{x^2 + y^2}$（$0 \le z \le h$）的参数化为
$$ \mathbf{r}(s, \theta) = (s \cos\theta, \ s \sin\theta, \ s) , \quad (s, \theta) \in [0, h] \times [0, 2\pi] , $$
其中$s$是高度，也是到$z$轴的距离。整个边$s = 0$延伸至锥体的顶点$\mathbf{0}$。该锥体也是半径为$h$的圆盘上函数$f(x, y) = \sqrt{x^2 + y^2}$的图像。但$f$在原点处没有偏导数，因此该图形不是@def:parametrized-surface意义上的参数化曲面。
:::

## 环面

取半径为$a$、中心为$(R, 0, 0)$的圆，位于$xz$-平面内，其中$0 < a < R$，将其绕$z$-轴旋转。它扫过的表面是一个**环面**，即环的表面。该圆上一点的坐标为$x = R + a \cos v$和$z = a \sin v$。当该点绕$z$-轴旋转角度$u$时，它移动到
$$ \mathbf{r}(u, v) = \big( (R + a \cos v) \cos u, \ (R + a \cos v) \sin u, \ a \sin v \big) , \quad (u, v) \in [0, 2\pi] \times [0, 2\pi] . $$ {#eq:surf-torus}
固定$v$的坐标曲线是围绕$z$轴的水平圆，半径为$R + a \cos v$。固定$u$的坐标曲线是第一个圆的复制，半径为$a$。@fig:surf-torus展示了两者。该映射在正方形内部是一一对应的，在边界上将对边粘合：$\mathbf{r}(0, v) = \mathbf{r}(2\pi, v)$和$\mathbf{r}(u, 0) = \mathbf{r}(u, 2\pi)$。

::: figure fig:surf-torus {fig=n2-torus width=0.7}
兰兰画出一个具有@eq:surf-torus的环面，其中$R = 2$和$a = 0.7$。水平方向的彩色圆周有$v = 0$；它是外赤道，半径为$R + a$。小的彩色圆周有$u = 0$；它是半径为$a$、绕$z$轴旋转而成的圆周。
:::

## 旋转曲面

球面、圆柱面、圆锥面和环面都来自$xz$平面内的一条曲线，让这条曲线绕$z$轴旋转就得到它们。设$t \mapsto (g(t), h(t))$对$c \le t \le d$是一条$C^1$类曲线，且$g(t) \ge 0$。把点$(g(t), 0, h(t))$绕$z$轴旋转角度$\theta$，得到**旋转曲面**。
$$ \mathbf{r}(t, \theta) = \big( g(t) \cos\theta, \ g(t) \sin\theta, \ h(t) \big) , \quad (t, \theta) \in [c, d] \times [0, 2\pi] . $$ {#eq:surf-revolution}
曲线$(g, h)$是曲面的**轮廓曲线**，$g(t)$是点到轴的距离。固定$t$的坐标曲线是半径为$g(t)$、高度为$h(t)$的圆。固定$\theta$的坐标曲线是轮廓曲线的复制，如@fig:surf-revolution所示。

::: figure fig:surf-revolution {fig=n2-surface-of-revolution width=0.85}
旋转曲面。左图是$xz$平面内的轮廓曲线$(g(t), h(t))$，其中$g(t) = 1 + 0.4 \sin(2t)$和$h(t) = t$对应$0 \le t \le 3$。右图是这条曲线绕$z$轴旋转扫出的曲面。彩色圆周在高度$h(t)$处的半径为$g(t)$，对应$t = 2$。
:::

半径为$a$的球面的轮廓可取$g(t) = a \sin t$、$h(t) = a \cos t$，$0 \le t \le \pi$。圆柱面可取$g = a$和$h(t) = t$，圆锥面可取$g(t) = h(t) = t$，环面可取$g(v) = R + a \cos v$和$h(v) = a \sin v$。

::: check chk:surf-parametrized
1. 将平面$x + y + z = 1$中满足$x \ge 0$、$y \ge 0$和$z \ge 0$的部分写成$xy$平面上某个区域上的函数图像，并求它的参数化。
2. 以$z \le 4$为轴，将抛物面$z = x^2 + y^2$参数化为一个旋转曲面。$g$和$h$是什么？
:::

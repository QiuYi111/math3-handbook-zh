---
title: 平面上的曲线
---

N2第12章沿$\mathbb{R}^n$中的每条分段光滑曲线对向量场积分。在本章中，平面是$\mathbb{C}$，而曲线是以复数为值的实变量函数。本节固定后面各节所用的曲线记号与运算。

## 曲线作为复函数

$\mathbb{C}$中的曲线是连续映射$\gamma \colon [a, b] \to \mathbb{C}$。我们用实值函数$x$和$y$表示$\gamma(t) = x(t) + i y(t)$，因此$\gamma$是曲线$t \mapsto (x(t), y(t))$的$\mathbb{R}^2$。当$x$和$y$属于某类时，该曲线称为$C^1$类曲线，此时其导数为
$$ \gamma'(t) = x'(t) + i y'(t) = \lim_{h \to 0} \frac{\gamma(t + h) - \gamma(t)}{h} , $$ {#eq:cint-curve-derivative}
其中$h$为实数。它是N2中速度向量的复数写法。如果存在划分$a = t_0 < t_1 < \dots < t_k = b$，使得$\gamma$在每个$[t_{j-1}, t_j]$上属于$C^1$类，且在端点处有单侧导数（@def:piecewise-smooth-curve），则称该曲线为分段光滑的。当$\gamma(a) = \gamma(b)$时，称它为闭曲线。像$\gamma([a, b])$称为$\gamma$的迹（轨迹），我们把它记作$\gamma^*$。由@thm:mcont-compact-image，迹（轨迹）是紧集。

今后，除非另有说明，曲线都是分段光滑的。实变量复值函数的求导法则，就是把实函数的求导法则分别用于实部和虚部。乘积法则成立，链式法则$\frac{d}{dt} F(\gamma(t)) = F'(\gamma(t)) \gamma'(t)$也成立；其中$F$在$\gamma(t)$处有复导数，证明见N1。

四条曲线反复出现。

- 线段$[z_0, z_1]$由$\gamma(t) = z_0 + t(z_1 - z_0)$定义，其中$0 \le t \le 1$，且$\gamma'(t) = z_1 - z_0$。
- 以$c$为圆心、以$r > 0$为半径的圆$C(c, r)$由$\gamma(t) = c + r e^{it}$给出，其中$0 \le t \le 2\pi$，按逆时针方向绕行一周。这里$e^{it} = \cos t + i \sin t$，并且由第二章可知$\gamma'(t) = i r e^{it}$。
- 多边形$[z_0, z_1, \dots, z_m]$沿着线段$[z_{j-1}, z_j]$依次连接。当$z_m = z_0$时，它闭合。
- 当顶点为$z_0, z_1, z_2$时，三角形$T$的边界$\partial T$是闭合多边形$[z_0, z_1, z_2, z_0]$。

这里的一个三角形是一个闭合集合，即其三个顶点的凸包，因此它包含其内部和边界。$\partial T$的方向取决于顶点的顺序，顶点顺序的改变可能会使其方向反转。

## 反向曲线与连接曲线

$\gamma \colon [a, b] \to \mathbb{C}$的反向曲线是$-\gamma$，其中$(-\gamma)(t) = \gamma(a + b - t)$。它与原曲线有相同的迹，但方向相反。若$\gamma_1$的终点是$\gamma_2$的起点，则连接曲线$\gamma_1 + \gamma_2$先沿$\gamma_1$再沿$\gamma_2$运行，如N2所示。@fig:cint-curves展示了这两种运算。

::: figure fig:cint-curves {fig=n5-cint-curves width=1}
(a) 线段$\gamma_1 = [0, 2]$与圆$C(1, 1)$从$2$到$0$的上半圆$\gamma_2$；二者连接起来构成闭曲线$\gamma_1 + \gamma_2$，长度为$2 + \pi \approx 5.142$。(b) 同一段圆弧及其反向曲线$-\gamma_2$，后者沿同一迹从$0$到$2$。反向曲线画在弧的内侧稍靠里处，以便两条曲线都能看见。
:::

当$\gamma_1$和$\gamma_2$不相交时，对闭曲线我们也允许形如$\gamma_1 + \gamma_2$的形式和。@sec:cint-general中的闭链赋予这些和以意义。在此之前，曲线的和指的是连接后的曲线。

## 重参数化

设$\varphi \colon [c, d] \to [a, b]$是$C^1$类双射，且$\varphi' > 0$。则$\gamma \circ \varphi$是$\gamma$的重参数化。它以另一种速度按同一顺序经过同样的点。例如，$C(0, 1)$在$[0, 2\pi]$上是$e^{it}$，而$e^{2\pi i s}$在$[0, 1]$上的曲线是它的重参数化，其中$\varphi(s) = 2\pi s$。当$\varphi' < 0$时，复合曲线反向运行，是$-\gamma$的重参数化。

曲线$e^{2it}$在$[0, 2\pi]$上不是$C(0, 1)$的重参数化。它绕圆周两圈，而@sec:cint-index的指数能把这两条曲线区分开。

## 长度

分段光滑曲线的长度是
$$ L(\gamma) = \int_a^b |\gamma'(t)| \, dt = \sum_{j=1}^{k} \int_{t_{j-1}}^{t_j} \sqrt{x'(t)^2 + y'(t)^2} \, dt , $$ {#eq:cint-length}
即N2中的弧长。线段$[z_0, z_1]$的长度为$|z_1 - z_0|$，圆$C(c, r)$的长度为$\int_0^{2\pi} |i r e^{it}| \, dt = 2\pi r$。多边形的长度是其各线段长度之和。

重参数化不会改变长度，由代换$t = \varphi(s)$可知。反向曲线具有相同的长度，且$L(\gamma_1 + \gamma_2) = L(\gamma_1) + L(\gamma_2)$。

::: check chk:cint-curves
1. 把从$1$到$i$的线段以及以$-1$为圆心、半径为$2$的圆写成$t$的函数，并计算它们的导数。
2. $\gamma(t) = e^{-it}$在$[0, 2\pi]$上是否是$C(0, 1)$或$-C(0, 1)$的重参数化？
3. 求顶点为$0$、$3$和$4i$的三角形的边界长度。
:::

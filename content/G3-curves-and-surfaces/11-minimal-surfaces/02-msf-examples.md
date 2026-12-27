---
title: 例
---

本节汇集经典极小曲面：平面、悬链面、螺旋面、舍尔克曲面和恩内佩尔曲面。本节证明：除平面外，悬链面是唯一的旋转极小曲面；还陈述卡塔兰关于直纹极小曲面的定理。

## 平面

一个平面的法向量$N$是常数，所以每一点处都有$dN_p = 0$和$H = 0$。处处具有$k_1 = k_2 = 0$的连通曲面，由@thm:gmap-umbilical可知是平面的一部分。因此，处处是平面点的连通曲面，只有连通的平面片一种。

## 猫鼻面

**悬链面**是悬链线 $r = a\cosh(z/a)$（其中 $a > 0$）绕 $z$ 轴旋转所成的旋转曲面。在 @ex:ffm-catenoid 中，它有 $a = 1$ 和等温坐标图 $\mathbf{c}(u, v) = (\cosh v\cos u, \cosh v\sin u, v)$。为了看出它是极小曲面，并且这类曲面中只有它，我们对轮廓是图像 $r = \rho(z)$ 的旋转曲面计算 $H$：
$$ \mathbf{x}(u, z) = \big( \rho(z)\cos u, \ \rho(z)\sin u, \ z \big) , \qquad \rho > 0 . $$ {#eq:msf-revolution}

::: lemma lem:msf-revolution-mean (旋转曲面的平均曲率)
坐标图@eq:msf-revolution满足
$$ H = \frac{\rho\rho'' - 1 - \rho'^2}{2\rho \, (1 + \rho'^2)^{3/2}} $$
单位法向量 $N = (\cos u, \sin u, -\rho')/\sqrt{1 + \rho'^2}$。
:::

::: proof
我们有$\mathbf{x}_u = (-\rho\sin u, \rho\cos u, 0)$和$\mathbf{x}_z = (\rho'\cos u, \rho'\sin u, 1)$。因此$E = \rho^2$、$F = 0$、$G = 1 + \rho'^2$，由$\mathbf{x}_u \times \mathbf{x}_z = \rho \, (\cos u, \sin u, -\rho')$得$N$。取$w = \sqrt{1 + \rho'^2}$，由二阶导数$\mathbf{x}_{uu} = (-\rho\cos u, -\rho\sin u, 0)$、$\mathbf{x}_{uz} = (-\rho'\sin u, \rho'\cos u, 0)$和$\mathbf{x}_{zz} = (\rho''\cos u, \rho''\sin u, 0)$得$e = -\rho/w$、$f = 0$和$g = \rho''/w$。由@eq:msf-mean，
$$ H = \frac{eG + gE}{2EG} = \frac{-\rho w^2 + \rho''\rho^2}{2 w \rho^2 w^2} = \frac{\rho\rho'' - 1 - \rho'^2}{2\rho w^3} . $$
:::

::: lean lem:msf-revolution-mean
:::

所以旋转曲面是极小曲面，当且仅当$\rho\rho'' = 1 + \rho'^2$。悬链线$\rho = a\cosh((z - b)/a)$满足这个方程，因为
$$ \rho\rho'' = a\cosh\frac{z - b}{a} \cdot \frac1a \cosh\frac{z - b}{a} = \cosh^2\frac{z - b}{a} = 1 + \sinh^2\frac{z - b}{a} = 1 + \rho'^2 . $$
所以悬链面是极小曲面。它的一部分见@fig:msf-catenoid。

::: figure fig:msf-catenoid {fig=g3-msf-catenoid width=1.0}
左：悬链面$r = \cosh z$，其中$\lvert z \rvert \le 1.2$，画出了它的经线和纬线。右：经过两个半径为$1$、高度为$\pm c$的圆环的悬链面$r = a\cosh(z/a)$，取$c$的三个值。当$c$小于临界值$c^* \approx 0.6627$时，有两个悬链面，一个宽一个窄；当$c = c^*$时两者重合；$c$更大时则没有。
:::

::: theorem thm:msf-catenoid (猫鼻面) {lean="none: this library has only that the catenoid is minimal, not that a minimal surface of revolution is a plane or a catenoid"}
连通的旋转极小曲面，要么是垂直于轴的平面的一部分，要么是悬链面的一部分。
:::

::: proof
设轮廓是单位速度曲线$(r(s), z(s))$，满足$r > 0$，其中$s$属于开区间$I$。设$J$是由满足$z'(s) \ne 0$的$s \in I$组成的开集。

**第一步：各部分的$z' \ne 0$。** 设$(\alpha, \beta)$是$J$的一个区间。在这个区间上，$z$严格单调，轮廓是一个函数图象$r = \rho(z)$。由@lem:msf-revolution-mean得$\rho'' = (1 + \rho'^2)/\rho$。在一点$z_0$处，令$\rho_0 = \rho(z_0)$、$\rho_1 = \rho'(z_0)$、$a = \rho_0 / \sqrt{1 + \rho_1^2}$、$b = z_0 - a\operatorname{arsinh}\rho_1$。则$a\cosh((z - b)/a)$在$z_0$处的值为$\rho_0$，斜率为$\rho_1$，且满足同一个二阶方程。由@thm:scv-picard-lindelof，两个解在该区间上一致。所以轮廓在那里是悬链线，且$\lvert z' \rvert = 1/\cosh((z - b)/a) = a/r$。

**第二步：证明$J$在$I$中是闭集。** 假设$\beta \in I$是$J$中某区间的端点。在这个区间上由第一步得$\lvert z' \rvert = a/r$，且$r$在$\beta$附近有界。于是由连续性得$\lvert z'(\beta) \rvert = a/r(\beta) > 0$，从而$\beta \in J$。但开集$J$中区间的端点不可能如此。

**第三步.** 区间$I$是连通的，所以$J = I$或$J = \emptyset$。若$J = \emptyset$，则$z$为常数，曲面是垂直于轴的平面的一部分。若$J = I$，则$z$在$I$上单调，轮廓是某个区间上的一个函数图象，而在一点$z_0$处应用第一步可知它是一条悬链线。
:::

## 螺旋面

**螺旋面**是一条水平直线绕$z$轴匀速转动、同时匀速上升所扫出的曲面。在@ex:rsf-ruled中它是直纹曲面$(v\cos u, v\sin u, cu)$，其中$c \ne 0$；@eq:ffm-family用了$c = 1$的情形，采用等温坐标图$\mathbf{h}(u, v) = (\sinh v\sin u, -\sinh v\cos u, u)$。螺旋面是极小曲面：@exr:msf-helicoid在直纹坐标图中算出$H = 0$，@sec:msf-isothermal给出第二个证明。它的两圈见@fig:msf-helicoid。

::: figure fig:msf-helicoid {fig=g3-msf-helicoid width=0.55}
螺旋面$(v\cos u, v\sin u, u/4)$，其中$0 \le u \le 4\pi$、$\lvert v \rvert \le 1.2$，画出了它的直母线和两条螺旋线。每条直母线与轴垂直相交。
:::

螺旋面是直纹曲面，并且是除平面外唯一的直纹极小曲面。

::: theorem thm:msf-catalan (卡塔兰定理)
直纹极小曲面是平面的一部分或螺旋面的一部分。
:::

我们不证明这个定理。卡塔兰于1842年证明了它[@catalan1842]；证明中对带单位向量$\mathbf{w}(t)$的坐标图@eq:rsf-ruled写出$H = 0$，并发现$\mathbf{w}$在某个固定平面内匀速转动。

## 舍尔克曲面

舍尔克在1835年寻找形式为$h(x, y) = f(x) + g(y)$的方程@eq:msf-minimal-equation的解[@scherk1835]。这时$h_{xy} = 0$，方程$(1 + g'^2) f'' + (1 + f'^2) g'' = 0$可以分离变量：$f''/(1 + f'^2) = -g''/(1 + g'^2)$是常数。常数取$1$得$\arctan f' = x$，所以$f = -\log\cos x$和$g = \log\cos y$。

::: definition def:msf-scherk (舍尔克曲面)
**舍尔克曲面**是下面函数的图象
$$ h(x, y) = \log\frac{\cos y}{\cos x} , \qquad \lvert x \rvert < \frac{\pi}{2} , \quad \lvert y \rvert < \frac{\pi}{2} . $$ {#eq:msf-scherk}
:::

::: lean def:msf-scherk
:::

这里有$h_x = \tan x$、$h_y = -\tan y$、$h_{xx} = 1/\cos^2 x$、$h_{yy} = -1/\cos^2 y$和$h_{xy} = 0$。所以@eq:msf-minimal-equation的左边是
$$ \frac{1 + \tan^2 y}{\cos^2 x} - \frac{1 + \tan^2 x}{\cos^2 y} = \frac{1}{\cos^2 y\cos^2 x} - \frac{1}{\cos^2 x\cos^2 y} = 0 , $$
因此该曲面是极小曲面。高度在边$x = \pm\pi/2$处趋于$+\infty$，在边$y = \pm\pi/2$处趋于$-\infty$。同一公式在棋盘上每个满足$\cos x\cos y > 0$的方格上定义了图象。这些图象连同方格角上的竖直线，构成一个在两方向上重复的正则极小曲面，如@fig:msf-scherk所示。

::: figure fig:msf-scherk {fig=g3-msf-scherk width=1.0}
左：正方形上的舍尔克曲面@eq:msf-scherk，在高度$\pm 2$处截断。高度$0$处的两条对角线在曲面上。右：棋盘上四个方格上的图象，沿角上的竖直线连接。
:::

## 恩内佩尔曲面

::: definition def:msf-enneper (恩内佩尔曲面)
**恩内佩尔曲面**是下面映射的像
$$ \mathbf{x}(u, v) = \Big( u - \frac{u^3}{3} + uv^2, \ v - \frac{v^3}{3} + vu^2, \ u^2 - v^2 \Big) , \qquad (u, v) \in \mathbb{R}^2 , $$
的@eq:rsf-enneper。
:::

::: lean def:msf-enneper
:::

它的导数是$\mathbf{x}_u = (1 - u^2 + v^2, \ 2uv, \ 2u)$和$\mathbf{x}_v = (2uv, \ 1 - v^2 + u^2, \ -2v)$。经过简单计算可得$E = G = (1 + u^2 + v^2)^2$和$F = 0$，因此坐标图是等温的。二阶导数是
$$ \mathbf{x}_{uu} = (-2u, \ 2v, \ 2) , \qquad \mathbf{x}_{vv} = (2u, \ -2v, \ -2) = -\mathbf{x}_{uu} . $$
所以$g = -e$，而@eq:msf-mean给出$H = (e + g)/(2E) = 0$。恩奈珀极小曲面是极小曲面，但不是@def:rsf-regular-surface意义下的正则曲面。该映射在盘域$u^2 + v^2 < 3$上是一对一的；在该盘域之外，它会与自身相交。其中一部分是一对一的，更大的一部分见@fig:msf-enneper。

::: figure fig:msf-enneper {fig=g3-msf-enneper width=1.0}
左：满足$u^2 + v^2 \le 1.5^2$的恩奈珀曲面，它是一对一的。右：满足$u^2 + v^2 \le 2.4^2$的部分，曲面在这里沿两条黑线穿过自身。
:::

::: check chk:msf-examples
1. 为什么圆柱体$x^2 + y^2 = 1$不是极小曲面？求其$H$。
2. 对于哪些$a$，悬链面$r = a\cosh(z/a)$会经过圆$r = 2$（$z = 0$）？会经过圆$r = 2$（$z = 1$）吗？
3. 求 Scherk 函数 @eq:msf-scherk 的 $h(x, y) + h(y, x)$。
:::

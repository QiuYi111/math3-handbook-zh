---
title: 曲率
---

直线不弯曲，小圆弯得急，大圆弯得缓。曲率用一个数表示弯曲程度。对单位速度曲线，速度就是单位切向量，曲率是沿曲线移动时单位切向量转向的快慢。

## 单位速度曲线的曲率

设$\boldsymbol{\beta}$为单位速度的$C^2$类曲线，其单位切向量记为$\mathbf{T}(s) = \boldsymbol{\beta}'(s)$。由于$\mathbf{T} \cdot \mathbf{T} = 1$，乘积法则@eq:cur-product-rules给出$2\mathbf{T} \cdot \mathbf{T}' = 0$。所以单位速度曲线的加速度$\mathbf{T}' = \boldsymbol{\beta}''$与曲线垂直：它只改变运动方向，不改变速率。

::: definition def:curvature (曲率)
单位速度的$C^2$类曲线$\boldsymbol{\beta}$的**曲率**为$\kappa(s) = \lVert \boldsymbol{\beta}''(s) \rVert = \lVert \mathbf{T}'(s) \rVert$。正则曲线$\boldsymbol{\gamma}$（$C^2$类）在$t$处的曲率，是它按弧长重参数化（@thm:arc-length-parametrization）后在点$s(t)$处的曲率。
:::

::: lean def:curvature
:::

两种单位速度参数化只相差$s \mapsto \pm s + c$，所以它们的$\boldsymbol{\beta}''$仅对应点的顺序不同，曲率不依赖于选择。若反转方向，$\mathbf{T}$变号，而$\lVert \mathbf{T}' \rVert$不变。

::: example ex:cur-line-circle (直线与圆)
1. 直线 $\boldsymbol{\beta}(s) = \mathbf{a} + s\mathbf{u}$（满足 $\lVert \mathbf{u} \rVert = 1$）有 $\boldsymbol{\beta}'' = \mathbf{0}$，所以它的曲率是 0。反过来，如果 $\kappa = 0$ 在某个区间上成立，那么 $\mathbf{T}' = \mathbf{0}$，所以由 @prop:zero-derivative-constant 可知 $\mathbf{T}$ 是常数，曲线是一段直线。
2. 半径为$r$的圆按弧长参数化为$\boldsymbol{\beta}(s) = (r\cos(s/r), r\sin(s/r))$。于是$\boldsymbol{\beta}''(s) = -\tfrac{1}{r}(\cos(s/r), \sin(s/r))$，每一点的曲率都是$1/r$。小圆的曲率大。
:::

## 任何参数的公式

弧长参数很少能显式写出（@pit:cur-arc-length-explicit），所以我们需要用给定参数来表示曲率。在$\mathbb{R}^3$中，叉积给出了一个公式。平面曲线可以看作第三个坐标为 0 的空间曲线。

::: proposition prop:curvature-plane-formula (由任意参数求曲率) {lean="none: the proof needs the reparametrization by arc length, which this library has not stated yet"}
设$\boldsymbol{\gamma}$是$\mathbb{R}^3$中的一条$C^2$类正则曲线，其曲率为
$$ \kappa = \frac{\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert}{\lVert \boldsymbol{\gamma}' \rVert^3} . $$ {#eq:cur-curvature-space}
对于平面曲线 $\boldsymbol{\gamma}(t) = (x(t), y(t))$，曲率为
$$ \kappa = \frac{|x'y'' - y'x''|}{(x'^2 + y'^2)^{3/2}} . $$ {#eq:cur-curvature-plane}
:::

::: proof
设$v = \lVert \boldsymbol{\gamma}' \rVert$是速度，即弧长函数$s(t)$的导数。我们有$\boldsymbol{\gamma}(t) = \boldsymbol{\beta}(s(t))$，其中$\boldsymbol{\beta}$是按弧长参数化的曲线。由链式法则和乘积法则，
$$ \boldsymbol{\gamma}' = v \, \mathbf{T} , \qquad \boldsymbol{\gamma}'' = v' \, \mathbf{T} + v^2 \, \mathbf{T}' , $$
其中$\mathbf{T}$和$\mathbf{T}'$在$s(t)$处取值，$\mathbf{T}'$是关于$s$的导数。由于$\mathbf{T} \times \mathbf{T} = \mathbf{0}$（@prop:cross-rules），
$$ \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = v^3 \, \mathbf{T} \times \mathbf{T}' . $$
向量$\mathbf{T}$和$\mathbf{T}'$互相垂直，且$\lVert \mathbf{T} \rVert = 1$，所以拉格朗日恒等式@prop:cross-orthogonal给出$\lVert \mathbf{T} \times \mathbf{T}' \rVert = \lVert \mathbf{T}' \rVert = \kappa$。这就证明了@eq:cur-curvature-space。对于平面曲线，我们取$\boldsymbol{\gamma} = (x, y, 0)$。那么$\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = (0, 0, x'y'' - y'x'')$，@eq:cur-curvature-space就变为@eq:cur-curvature-plane。
:::

函数$f$是$C^2$类函数，其图形是曲线$(t, f(t))$，其中$x' = 1$，$x'' = 0$。所以它的曲率是
$$ \kappa = \frac{|f''|}{(1 + f'^2)^{3/2}} . $$ {#eq:cur-curvature-graph}
在$f' = 0$的点处，曲率是$|f''|$。N1 的二阶导数只反映切线为水平处的图形弯曲程度；在其他地方，斜率通过分母参与进来。

::: example ex:cur-curvature-examples (抛物线与椭圆的曲率)
1. 对于抛物线$y = x^2$，@eq:cur-curvature-graph给出$\kappa = 2/(1 + 4x^2)^{3/2}$。曲率在顶点处最大，为 2；抛物线远处越来越直，曲率趋于 0。
2. 对于椭圆$(a\cos t, b\sin t)$，其中$a, b > 0$，有$x'y'' - y'x'' = (-a\sin t)(-b\sin t) - (b\cos t)(-a\cos t) = ab$。所以
$$ \kappa(t) = \frac{ab}{(a^2\sin^2 t + b^2\cos^2 t)^{3/2}} . $$
当$a > b$时，曲率在长轴两端$(\pm a, 0)$处最大，为$a/b^2$；在短轴两端最小，为$b/a^2$。当$a = b = r$时，我们又得到圆，此时$\kappa = 1/r$。
:::

## 有向曲率与密切圆

对于平面曲线，我们还可以判断它向哪一侧弯曲。设$J(x, y) = (-y, x)$表示旋转一个直角。对于单位速度平面曲线，$\mathbf{T}'$与$\mathbf{T}$垂直，所以它是$J\mathbf{T}$的倍数：
$$ \mathbf{T}'(s) = k(s) \, J\mathbf{T}(s) , \qquad k = x'y'' - y'x'' . $$ {#eq:cur-signed-curvature}
数$k$称为[有向曲率]{.idx}，且$\kappa = |k|$。曲线向左转（逆时针）时它为正，向右转时为负。在[拐点]{.idx}处它改变符号。对于任意参数的曲线，由@prop:curvature-plane-formula的证明可知，有向曲率为$(x'y'' - y'x'')/(x'^2 + y'^2)^{3/2}$。

汽车和船体造型的设计者把曲率画成梳子：在曲线上许多点处，沿法线伸出一个齿，齿长与$|k|$成正比，如@fig:cur-curvature-comb所示。齿换到另一侧的地方，曲线上有拐点。齿长突变表示曲率突变，人眼在抛光表面的反光中会看出缺陷。

::: figure fig:cur-curvature-comb {fig=n2-curvature-comb width=0.9}
曲线$y = x^3 - x$在$-1.3 \le x \le 1.3$上的曲率梳。每根齿从曲线出发，到点$\boldsymbol{\gamma} - 0.1\,k\,J\mathbf{T}$结束，所以长度为$0.1\,|k|$，并指向曲线弯曲的反侧。齿在拐点$(0, 0)$处换到另一侧，在$x = \pm 1/\sqrt{3}$附近的两个弯曲处最长。
:::

在某一点最贴合曲线的圆，在该点与曲线有相同的切线和曲率，并位于曲线弯曲的一侧。

::: definition def:osculating-circle (吻合圆)
设$\boldsymbol{\gamma}$是平面上一条$C^2$类正则曲线，曲率为$\kappa(t) > 0$。设$\mathbf{N}(t) = \mathbf{T}'/\kappa$是沿$\mathbf{T}'$方向的单位向量，其中导数是关于弧长求的。$\boldsymbol{\gamma}$在$t$处的**密切圆**是半径为$\rho = 1/\kappa(t)$、圆心为$\boldsymbol{\gamma}(t) + \rho \, \mathbf{N}(t)$的圆。
:::

::: lean def:osculating-circle
:::

$\rho = 1/\kappa$ 称为曲率半径，密切圆的圆心称为曲率中心。这个名称来自拉丁语 osculari，意为“吻”。这个圆经过$\boldsymbol{\gamma}(t)$，在该点与曲线相切，曲率$1/\rho$等于曲线的曲率。@exr:cur-osculating-contact表明，没有别的圆能与曲线吻合得这样紧密。沿曲线距离$h$处，曲线到圆心的距离至多是$h^3$阶小量。对其他与曲线相切的圆，该距离是$h^2$阶小量。

::: example ex:cur-osculating-parabola (抛物线的密切圆)
对于$y = x^2$，在顶点处$\kappa = 2$，所以密切圆的半径为$1/2$，圆心为$(0, 1/2)$。在点$(1/2, 1/4)$处，$f' = 1$，$f'' = 2$，所以$\kappa = 2/2^{3/2} = 1/\sqrt{2}$，$\rho = \sqrt{2}$。曲线在那里向左转，所以$\mathbf{N} = J\mathbf{T} = (-1, 1)/\sqrt{2}$，圆心为$(1/2, 1/4) + (-1, 1) = (-1/2, 5/4)$。@fig:cur-osculating-circle显示了这两个圆。
:::

::: figure fig:cur-osculating-circle {fig=n2-osculating-circle width=0.6}
抛物线$y = x^2$及其密切圆：顶点处的半径为$1/2$，点$(1/2, 1/4)$处的半径为$\sqrt{2}$。每个圆在切点处与抛物线有相同的切线和曲率，其圆心在法线上，位于抛物线弯曲的一侧。
:::

::: check chk:cur-curvature
1. 求曲线$y = \ln x$在$x = 1$处的曲率和密切圆。
2. 求螺线 $(\cos t, \sin t, t)$ 的曲率，其中 @eq:cur-curvature-space。
:::

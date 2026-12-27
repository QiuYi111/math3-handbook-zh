---
title: 特殊曲线
---

由自然方程，可以只靠对$\kappa$和$\tau$的条件来描述各类曲线。本节介绍四类：球面上的曲线、切线与某个固定方向保持固定夹角的曲线、与另一条曲线有相同主法线的曲线，以及渐伸线和渐屈线。本节中，$\boldsymbol{\beta}$是一条单位速度曲线，$\kappa > 0$，且在需要求导$\kappa$和$\tau$之处具有$C^4$阶光滑性。

## 球面上的曲线

::: definition def:scv-spherical-curve (球面曲线)
如果一条曲线的轨迹在球面$\lVert \mathbf{x} - \mathbf{c} \rVert = r$上，且$r > 0$，就称它为**球面曲线**。
:::

::: lean def:scv-spherical-curve
:::

球面上的圆具有至少为$1/r$的常曲率，大圆的曲率为$1/r$。对于其他球面曲线，曲率会变化，且扭率必须相匹配。设$\rho = 1/\kappa$为曲率半径，$\sigma = 1/\tau$其中$\tau \ne 0$。

::: theorem thm:scv-spherical (球面上的曲线)
设$\tau \ne 0$在$\boldsymbol{\beta}$区间上。则$\boldsymbol{\beta}$是球面曲线当且仅当
$$ \rho\tau + (\rho'\sigma)' = 0 . $$ {#eq:scv-spherical}
在这种情况下，球的中心是$\mathbf{c} = \boldsymbol{\beta} + \rho\mathbf{N} + \rho'\sigma\mathbf{B}$，半径是$r$，且有$r^2 = \rho^2 + (\rho'\sigma)^2$。
:::

::: proof
设$\boldsymbol{\beta}$位于中心为$\mathbf{c}$、半径为$r$的球面上，且设$\mathbf{y} = \boldsymbol{\beta} - \mathbf{c}$。用弗雷涅方程对$\mathbf{y} \cdot \mathbf{y} = r^2$三次求导：
$$ \mathbf{T} \cdot \mathbf{y} = 0 , \qquad \kappa\,\mathbf{N} \cdot \mathbf{y} + 1 = 0 , \qquad \tau\,\mathbf{B} \cdot \mathbf{y} = -\rho' . $$
在第三个方程中我们使用了$(\mathbf{N} \cdot \mathbf{y})' = (-\kappa\mathbf{T} + \tau\mathbf{B}) \cdot \mathbf{y} + \mathbf{N} \cdot \mathbf{T}$和$\mathbf{N} \cdot \mathbf{y} = -\rho$。因此$\mathbf{y} = -\rho\mathbf{N} - \rho'\sigma\mathbf{B}$给出了圆心和半径。对$\mathbf{B} \cdot \mathbf{y} = -\rho'\sigma$再求一次导数：$-\tau\,\mathbf{N} \cdot \mathbf{y} = -(\rho'\sigma)'$，即$\tau\rho = -(\rho'\sigma)'$。

反之，设@eq:scv-spherical成立，且设$\mathbf{c} = \boldsymbol{\beta} + \rho\mathbf{N} + \rho'\sigma\mathbf{B}$。由Frenet方程，
$$ \mathbf{c}' = \mathbf{T} + \rho'\mathbf{N} + \rho(-\kappa\mathbf{T} + \tau\mathbf{B}) + (\rho'\sigma)'\mathbf{B} - \rho'\sigma\tau\mathbf{N} = \big(\rho\tau + (\rho'\sigma)'\big)\mathbf{B} = \mathbf{0} . $$
所以$\mathbf{c}$是一个固定点，且$\lVert \boldsymbol{\beta} - \mathbf{c} \rVert^2 = \rho^2 + (\rho'\sigma)^2$。右边的导数是$2\rho\rho' + 2\rho'\sigma(\rho'\sigma)' = 2\rho\rho' - 2\rho'\sigma\rho\tau = 0$。因此到$\mathbf{c}$的距离是常量。
:::

同一条曲线上四个临近点确定的球，趋于以$\boldsymbol{\beta} + \rho\mathbf{N} + \rho'\sigma\mathbf{B}$为球心的球，即[密切球]{.idx}（@exr:scv-osculating-sphere）。定理说，当密切球不动时，曲线位于一个球面上。密切球的球心位于过曲率中心$\boldsymbol{\beta} + \rho\mathbf{N}$、方向为$\mathbf{B}$的直线上，这条直线是[极轴]{.idx}。

::: example ex:scv-viviani-sphere (兰兰在球面上的维维亚尼曲线)
@ex:scv-viviani中的维维亚尼曲线位于球面$x^2 + y^2 + z^2 = 4$上，因为$(1 + \cos t)^2 + \sin^2 t + 4\sin^2(t/2) = 2 + 2\cos t + 2 - 2\cos t = 4$。在$t = 1.2$处，@fig:scv-spherical从该点画出$\rho\mathbf{N}$和$\rho'\sigma\mathbf{B}$。它们的和终止于原点，即球心。该公式在$\tau \ne 0$成立，即在$t = \pi$之外成立。在$t = \pi$处，挠率为$0$，$\rho'$也是如此，因为$\kappa$在该处取最大值。
:::

::: figure fig:scv-spherical {fig=g3-scv-spherical width=0.62}
兰兰在半径为$2$的球面上描绘的维维亚尼曲线。从点$t = 1.2$出发，向量$\rho\mathbf{N}$指向曲率中心，向量$\rho'\sigma\mathbf{B}$延伸至球心。
:::

## 广义螺旋线

::: definition def:scv-generalized-helix (广义螺旋线)
一条曲线是**广义螺旋线**，当且仅当存在一个单位向量$\mathbf{u}$和一个常数$c$，使得在每一点处都有$\mathbf{T} \cdot \mathbf{u} = c$：切向量与一个固定方向保持恒定夹角。
:::

::: lean def:scv-generalized-helix
:::

轴为$\mathbf{u}$的圆螺旋是一类广义螺旋。另一个例子是沿任意圆柱面缠绕且以恒定角度上升的曲线，其轴为$\mathbf{u}$。兰兰于1802年提出这类曲线的判别准则，该成果于1806年发表[@lancret1806]。

::: theorem thm:scv-lancret (兰克雷定理)
具有$\kappa > 0$的单位速度曲线是广义螺旋线当且仅当$\tau/\kappa$为常数。
:::

::: proof
设 $\mathbf{T} \cdot \mathbf{u} = c$。则 $0 = \mathbf{T}' \cdot \mathbf{u} = \kappa\,\mathbf{N} \cdot \mathbf{u}$，所以 $\mathbf{u}$位于 $\mathbf{T}$ 与 $\mathbf{B}$ 所在平面内：$\mathbf{u} = \cos\theta\,\mathbf{T} + \sin\theta\,\mathbf{B}$，其中 $\cos\theta = c$ 为常数。若 $\sin\theta = 0$，则 $\mathbf{T} = \pm\mathbf{u}$ 为常数且 $\kappa = 0$，这与前提矛盾。求导：
$$ \mathbf{0} = \mathbf{u}' = (\kappa\cos\theta - \tau\sin\theta)\,\mathbf{N} , $$
所以$\tau/\kappa = \cot\theta$是常数。反过来，设$\tau/\kappa = \cot\theta$满足$0 < \theta < \pi$，且设$\mathbf{u} = \cos\theta\,\mathbf{T} + \sin\theta\,\mathbf{B}$。相同的计算得到$\mathbf{u}' = \mathbf{0}$。因此$\mathbf{u}$是一个固定的单位向量，且$\mathbf{T} \cdot \mathbf{u} = \cos\theta$。
:::

曲线$(3t - t^3, 3t^2, 3t + t^3)$在每一点（@exr:scv-three-curves）处都有$\kappa = \tau$。它是一条具有$\theta = \pi/4$的广义螺旋线，但不是圆螺旋线，因为它的曲率发生变化。

## 伯特兰曲线

::: definition def:scv-bertrand-curve (伯特兰曲线)
一条曲线$\boldsymbol{\beta}$带有$\kappa > 0$，称为**伯特兰曲线**，当且仅当存在一个函数$a \ne 0$和另一条正则曲线$\bar{\boldsymbol{\beta}} = \boldsymbol{\beta} + a\mathbf{N}$带有$\bar\kappa > 0$，其在$\bar{\boldsymbol{\beta}}(s)$处的主法线为$\pm\mathbf{N}(s)$。曲线$\bar{\boldsymbol{\beta}}$是曲线$\boldsymbol{\beta}$的[伯特兰伴侣]{.idx}。
:::

::: lean def:scv-bertrand-curve
:::

两条曲线共享其主法线。伯特兰于1850年发现哪些曲线具有伴侣曲线@bertrand1850。函数$a$为常数，因为$\bar{\boldsymbol{\beta}}' = (1 - a\kappa)\mathbf{T} + a'\mathbf{N} + a\tau\mathbf{B}$必须垂直于$\mathbf{N}$。因此，伴侣曲线之间的距离为常数。@exr:scv-bertrand表明，若曲线具有$\tau \ne 0$，则当且仅当$a\kappa + b\tau = 1$成立时，该曲线是伯特兰曲线，其中$a \ne 0$和$b$为常数。每一个圆螺旋线都是伯特兰曲线，且有无穷多个伴侣曲线。

## 渐开线与渐屈线

把一根细绳缠绕在一条曲线上，再拉紧并展开。绳端画出一条曲线，叫做渐开线。

::: definition def:scv-involute (渐伸线)
设$\boldsymbol{\beta}$为单位速度曲线，$c$为常数。曲线$\boldsymbol{\iota}(s) = \boldsymbol{\beta}(s) + (c - s)\mathbf{T}(s)$是$\boldsymbol{\beta}$的**反演曲线**。
:::

::: lean def:scv-involute
:::

细绳从接触点$\boldsymbol{\beta}(s)$起长度为$c - s$，所以其末端在$\boldsymbol{\iota}(s)$处。由于$\boldsymbol{\iota}' = \mathbf{T} + (c - s)\kappa\mathbf{N} - \mathbf{T} = (c - s)\kappa\mathbf{N}$，渐开线在每一点都与$\boldsymbol{\beta}$的切线垂直相交。单位圆$(\cos s, \sin s)$在$c = 0$时的渐开线是$(\cos s + s\sin s, \, \sin s - s\cos s)$，见图@fig:scv-involute的左图。

::: definition def:scv-evolute (渐屈线)
设$\boldsymbol{\beta}$为平面单位速度曲线，且$\kappa > 0$。其曲率中心构成的曲线$\mathbf{e}(s) = \boldsymbol{\beta}(s) + \rho(s)\mathbf{N}(s)$叫做它的**渐屈线**。
:::

::: lean def:scv-evolute
:::

::: proposition prop:scv-evolute-centres (渐屈线)
设$\boldsymbol{\beta}$为平面单位速度曲线，且$\kappa > 0$、$\kappa' \ne 0$在某个区间上成立。则$\mathbf{e}' = \rho'\mathbf{N}$。因此渐屈线是正则曲线，它在$\mathbf{e}(s)$处的切线是$\boldsymbol{\beta}$在$\boldsymbol{\beta}(s)$处的法线，且它从$s_1$到$s_2$的长度为$\lvert \rho(s_2) - \rho(s_1) \rvert$。曲线$\boldsymbol{\beta}$是其渐屈线的渐开线。
:::

::: proof
对于平面曲线$\mathbf{N}' = -\kappa\mathbf{T}$，有$\mathbf{e}' = \mathbf{T} + \rho'\mathbf{N} - \rho\kappa\mathbf{T} = \rho'\mathbf{N}$。由于$\rho' = -\kappa'/\kappa^2 \ne 0$，$\rho'$具有单一符号，而且$\mathbf{e}$是正则的，长度为$\int_{s_1}^{s_2} \lvert\rho'\rvert = \lvert \rho(s_2) - \rho(s_1) \rvert$。设$\rho' > 0$；另一种情形相同，只需改变符号。曲线$\mathbf{e}$从$s_1$起的弧长为$u = \rho - \rho(s_1)$，其单位切向量为$\mathbf{N}$。以常数$c = -\rho(s_1)$记，$\mathbf{e}$的渐开线为$\mathbf{e} + (c - u)\mathbf{N} = \mathbf{e} - \rho\mathbf{N} = \boldsymbol{\beta}$。
:::

::: lean prop:scv-evolute-centres
:::

所以渐屈线是所有法线都相切的曲线，而原曲线是把绳子从它的渐屈线上展开时绳端的轨迹。在曲率满足$\kappa' = 0$处，即原曲线的顶点处，渐屈线有一个尖点。对于由$x = t$参数化的抛物线$y = x^2/2$，其曲率中心为$(-t^3, \, 1 + 3t^2/2)$（@exr:scv-evolute-parabola）。这是一条半立方抛物线，尖点在顶点$t = 0$处，见图@fig:scv-involute的右图。

::: figure fig:scv-involute {fig=g3-scv-involute width=1.0}
左图：单位圆的渐开线，画了五条与圆相切的细绳。右图：抛物线$y = x^2/2$、它的一些法线及其渐屈线$(-t^3, 1 + 3t^2/2)$，所有法线都与该渐屈线相切。
:::

::: check chk:scv-special
1. 半径为$r$的球面上的一条曲线具有常数曲率$\kappa$。证明它是圆，其半径为$\kappa \ge 1/r$。
2. 扭曲三次曲线$(t, t^2, t^3)$是一条广义螺旋线吗？
3. 求半径为$R$的圆的渐屈线。
:::

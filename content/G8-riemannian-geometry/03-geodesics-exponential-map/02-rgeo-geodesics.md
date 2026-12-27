---
title: 测地线及其流
---

设$M$为一个黎曼流形，其李维-奇维塔联络为$\nabla$，曲线上的导数为$D_t$。

::: definition def:rgeo-geodesic (测地线)
一条在区间$I$上的光滑曲线$\gamma \colon I \to M$是**黎曼测地线**，当且仅当$D_t \gamma' = 0$在$I$上成立。
:::

简称“测地线”。由@eq:lcc-along-chart，坐标表示为$x^k(t)$的曲线是测地线当且仅当
$$ \ddot{x}^k + \Gamma^k_{ij}(x) \, \dot{x}^i \dot{x}^j = 0 \qquad (k = 1, \dots, n) . $$ {#eq:rgeo-geodesic}
对于位于$\mathbb{R}^3$的曲面，这即是@def:geo-geodesic。有三条事实可由定义得出。

- *恒定速度。* 连接是度量的，所以 $\frac{d}{dt} \langle \gamma', \gamma' \rangle = 2 \langle D_t \gamma', \gamma' \rangle = 0$。速度为 $0$ 的测地线是一条常数曲线。
- *时间变换。* 如果$\gamma$是一条测地线，则$t \mapsto \gamma(at + b)$也是一条测地线，因为它的二阶导数是$a^2 D_t \gamma' = 0$。当$\gamma$不为常数时，不允许其他时间变换：对于$c = \gamma \circ \tau$我们会得到$D_t c' = \tau'' \gamma'(\tau)$。
- *等距。* 局部等距与$D_t$可交换（@sec:lcc-levi-civita）。因此它把测地线映成测地线，并且一条曲线是测地线，当且仅当它的像是测地线。

::: example ex:rgeo-half-plane (半平面内的一条直线)
在具有度量 $(dx^2 + dy^2)/y^2$ 的半平面中取 $\gamma(t) = (0, e^t)$。由 @eq:lcc-half-plane-gamma 可知，@eq:rgeo-geodesic 的第一个方程成立，因为 $\dot{x} = 0$，而第二个方程是
$$ \ddot{y} - \frac{\dot{y}^2}{y} = e^t - \frac{e^{2t}}{e^t} = 0 . $$
所以$\gamma$是一条测地线。它的速度是$\dot{y}/y = 1$。因此，在高度$1$与$2$之间的部分长度为$\log 2$，且这条线在两个方向上都是无限延伸的。
:::

## 存在性与流

方程@eq:rgeo-geodesic是二阶的。我们将它写成关于点及其速度的一阶方程。这一对构成$TM$上的一个点，因此测地线变成$TM$上一个向量场的积分曲线。

::: theorem thm:rgeo-geodesic-flow (测地线流动)
设$M$为一个黎曼流形。

1. 对于每一个$v \in T_pM$，都存在一条唯一的测地线$\gamma_v \colon I_v \to M$，使得$\gamma_v(0) = p$和$\gamma_v'(0) = v$位于一个尽可能大的开区间$I_v$上。在包含$0$的区间内，具有相同起点的每一条测地线都是$\gamma_v$的限制。
2. 集合$\{(t, v) : v \in TM, \, t \in I_v\}$在$\mathbb{R} \times TM$中是开集，且$(t, v) \mapsto \gamma_v'(t) \in TM$在其上光滑。它是定义在$TM$上的光滑向量场的流。
3. 对于$s, t \in \mathbb{R}$，当两边中的任意一侧有定义时，有$\gamma_{sv}(t) = \gamma_v(st)$。
4. 如果$M$是紧集，则$I_v = \mathbb{R}$对所有$v$成立。
:::

::: proof
$M$的坐标卡$U$给出了$TU$上的坐标$(x, y)$，其中$y^k \partial_k$是$x$处的向量。在$TU$上定义
$$ Z = y^k \frac{\partial}{\partial x^k} - \Gamma^k_{ij}(x) \, y^i y^j \frac{\partial}{\partial y^k} . $$ {#eq:rgeo-geodesic-field}
一条曲线$(x(t), y(t))$是$Z$的积分曲线，当且仅当$\dot{x} = y$且$\dot{y}^k = -\Gamma^k_{ij} y^i y^j$。因此，$Z$的积分曲线恰好是$\gamma'$，即$U$中的测地线$\gamma$。这一描述无需坐标系。设两个坐标系给出向量场$Z$和$\tilde{Z}$，设$\gamma$是一条测地线，且满足$\gamma'(0) = v$。在$v$处，这两个向量场都是曲线$\gamma'$在$TM$中的速度向量。因此，这两个向量场一致，且$Z$是在整个$TM$上光滑的向量场。

由@thm:vff-fundamental-flows可知，场$Z$在$\mathbb{R} \times TM$的一个开集上存在流动，且在此区域内是光滑的。从$v$出发的积分曲线定义在一个最大的开区间$I_v$上。其在$M$上的投影为$\gamma_v$。这证明了1和2。

对于3，曲线$t \mapsto \gamma_v(st)$在$0$处具有速度$sv$，因此它是$\gamma_{sv}$的限制。对于$s \ne 0$，将此结论应用于$sv$和$1/s$，可得另一方向。对于$s = 0$，两边在所有$t$上都等于$p$。

第4题，设$r = |v|$。若$r = 0$，则测地线为常量。若$r > 0$，集合$\{w \in TM : |w| = r\}$是紧集，因为$M$是紧集。曲线$\gamma_v'$保持在其内，因为速度恒定。停留在紧集中的积分曲线对所有时间都有定义（@prop:vff-escape）。
:::

第2部分的流动是$M$的**测地流**，而$Z$是测地场。由于测地线具有恒定速度，该流动将单位切丛$UM = \{v \in TM : |v| = 1\}$映射到自身。如果$M$不紧致，测地线可能停止。在具有$\mathbb{R}^2$度量的开单位圆盘中，从$0$出发、方向为$|v| = 1$的测地线是$tv$，其速度为$I_v = (-1, 1)$。第六章描述了每条测地线对所有时间都存在的流形。

## 模型空间

::: proposition prop:rgeo-model-geodesics (模型空间的测地线)
设$p \in M$和$v \in T_pM$满足$|v| = 1$。测地线$\gamma_v$是
$$ p + tv \ \text{ in } \mathbb{R}^n, \qquad \cos t \, p + \sin t \, v \ \text{ in } S^n, \qquad \cosh t \, p + \sinh t \, v \ \text{ in } \mathbb{H}^n , $$ {#eq:rgeo-models}
对所有 $t \in \mathbb{R}$成立。这里 $S^n \subset \mathbb{R}^{n+1}$是单位球面，$\mathbb{H}^n \subset \mathbb{R}^{n,1}$是@def:rmet-hyperbolic-space的双曲面。因此，$S^n$和$\mathbb{H}^n$的测地线位于通过$0$的平面截面内。
:::

::: proof
在$\mathbb{R}^n$中，所有$\Gamma^k_{ij}$都是$0$，且$\ddot{x} = 0$的解为$p + tv$。对于另外两个空间，我们使用反射。设$\langle \cdot, \cdot \rangle_*$为$\mathbb{R}^{n+1}$的内积，或$\mathbb{R}^{n,1}$的洛伦兹形式。设$P$为由$p$和$v$张成的平面。该形式在$P$上是非退化的，因为$\langle p, p \rangle_* = \pm 1$、$\langle v, v \rangle_* = 1$和$\langle p, v \rangle_* = 0$。因此存在一个线性映射$A$，在$P$上满足$A = 1$，在$P$的正交补空间上满足$A = -1$。该映射保持形式并固定$p$。因此它将$S^n$或叶$\mathbb{H}^n$映射到自身，且在此处是等距变换。

曲线$A \circ \gamma_v$是一条测地线，起点为$Av = v$。由唯一性$A \gamma_v(t) = \gamma_v(t)$可知，所以$\gamma_v$保持在$P$内。写出$\gamma_v = a p + b v$。在$S^n$上，有$a^2 + b^2 = 1$和$a'^2 + b'^2 = 1$，且满足$a(0) = 1$、$b(0) = 0$和$b'(0) = 1$。因此有$a = \cos t$和$b = \sin t$。在$\mathbb{H}^n$上，有$a^2 - b^2 = 1$、$a > 0$和$b'^2 - a'^2 = 1$。代入$b = \sinh \tau(t)$和$a = \cosh \tau(t)$。则得$\tau'^2 = 1$，所以$\tau = t$。这证明了$t \in I_v$的公式。@eq:rgeo-models中的曲线，当从其另一点出发时，形式相同，因此对所有$t$都是测地线。
:::

在半平面内，这些曲线是竖直线和以$y = 0$上的点为圆心的半圆（@thm:ccs-hyperbolic-geodesics）。

::: example ex:rgeo-torus-line (平面环面上的直线)
投影 $\mathbb{R}^2 \to T = \mathbb{R}^2/\mathbb{Z}^2$ 是局部等距映射。因此，正方形环面的测地线是直线的像。考虑斜率为 $m$ 的直线 $t \mapsto (t, mt)$。当某个 $t > 0$ 满足 $t \in \mathbb{Z}$ 和 $mt \in \mathbb{Z}$ 时，它会恰好回到起点，即当 $m$ 为有理数时。对于在最简形式下满足 $b > 0$ 的 $m = a/b$，首次闭合时间为 $t = b$，长度为 $\sqrt{a^2 + b^2}$。竖直直线也会闭合。

若$m$是无理数，则该直线在$T$中是稠密的。它与圆$x = 0$在高度$km$处相交，模$1$下这些高度为$k \in \mathbb{Z}$，且彼此不同。在$N + 1$个中，有两个之间的距离至多为$1/N$。因此，对某个$j \ne 0$，数$jm$到整数的距离为$\delta$，且满足$0 < \delta \le 1/N$。$jm$的倍数则会接近圆上的每一个点至多$1/N$。因此，这些高度是稠密的，当沿着直线移动圆时，可得到全部$T$。@fig:rgeo-torus-line展示了两种情形。
:::

::: figure fig:rgeo-torus-line {fig=g8-rgeo-torus-line width=0.9}
正方形环面上的测地线，画在边被粘合的正方形$[0, 1]^2$中。（a）斜率$\frac23$。测地线经过三次横穿后闭合，长度为$\sqrt{13} = 3.606$。（b）斜率$\frac{\sqrt5 - 1}{2} = 0.618\dots$，前$25$次横穿。它永不闭合，且较长的部分在正方形内越来越密集地填充。
:::

::: pitfall pit:rgeo-parameter (测地线是一条具有时间的曲线)
“半圆是上半平面的测地线”意为“以恒定速度的半圆是一条测地线”。存在另一种参数化方式，使曲线经过相同的点集，但不满足@eq:rgeo-geodesic。@exr:rgeo-reparametrize指明了哪一方程适用于每种参数。
:::

::: check chk:rgeo-geodesics
1. 求出度量 $e^{2x} dx^2$对应的曲线 $\mathbb{R}$的所有测地线。它们在哪些时间区间内有定义？
2. 设$\gamma$是一条测地线，且具有$\gamma(0) = \gamma(1)$。它必须是闭合的，即对所有$t$都有$\gamma(t + 1) = \gamma(t)$吗？
3. 在哪个时间区间上定义了$\gamma_{3v}$，如果$\gamma_v$在$(-1, 6)$上定义？
:::

---
title: 参数曲线
---

::: definition def:parametrized-curve (参数曲线)
$\mathbb{R}^n$中的**参数曲线**是定义在$\mathbb{R}$的一个区间$I$上的连续映射$\boldsymbol{\gamma} \colon I \to \mathbb{R}^n$。它的坐标是函数$\gamma_1, \dots, \gamma_n \colon I \to \mathbb{R}$，其中$\boldsymbol{\gamma}(t) = (\gamma_1(t), \dots, \gamma_n(t))$。集合$\boldsymbol{\gamma}(I)$是该曲线的[轨迹]{.idx}。
:::

::: lean def:parametrized-curve
:::

当$I = [0, 1]$时，参数曲线就是@def:path-connected意义下的路径。我们简称为曲线。变量$t$是参数；在许多例子中，它是时间。

一条曲线不只是它的轨迹。曲线$(\cos t, \sin t)$和$(\cos 2t, \sin 2t)$在$0 \le t \le 2\pi$中的轨迹相同，都是单位圆，但后者绕行了两圈且速度是前者的两倍。曲线$(\cos t, -\sin t)$则以相反方向绕行。

## 速度

由@prop:coordinatewise-convergence可知，$\mathbb{R}^n$中点的极限是逐个坐标取的。因此，曲线的导数就是N1（@def:derivative）的导数在每个坐标上的体现。

::: definition def:cur-velocity (速度)
若每个坐标$\gamma_i$都在$t$处可导，则称曲线$\boldsymbol{\gamma}$在$t \in I$处可导。此时，$\boldsymbol{\gamma}$在$t$处的**速度**是向量
$$ \boldsymbol{\gamma}'(t) = \lim_{h \to 0} \frac{\boldsymbol{\gamma}(t + h) - \boldsymbol{\gamma}(t)}{h} = \big( \gamma_1'(t), \dots, \gamma_n'(t) \big) , $$
它的范数$\lVert \boldsymbol{\gamma}'(t) \rVert$是速度。若每个坐标都是类$C^k$（$C^k$），则该曲线是类@def:class-ck的。
:::

::: lean def:cur-velocity
:::

商$(\boldsymbol{\gamma}(t + h) - \boldsymbol{\gamma}(t))/h$是弦向量除以两端之间的时间。因此，速度沿着曲线指向运动方向，其大小是点移动的快慢。N1的规则逐坐标成立：$(\boldsymbol{\gamma} + \boldsymbol{\delta})' = \boldsymbol{\gamma}' + \boldsymbol{\delta}'$、$(c\boldsymbol{\gamma})' = c\boldsymbol{\gamma}'$，以及对可微实函数$\varphi$的链式法则$(\boldsymbol{\gamma} \circ \varphi)'(u) = \varphi'(u) \, \boldsymbol{\gamma}'(\varphi(u))$。乘积法则对点积和叉积都成立：
$$ (\boldsymbol{\gamma} \cdot \boldsymbol{\delta})' = \boldsymbol{\gamma}' \cdot \boldsymbol{\delta} + \boldsymbol{\gamma} \cdot \boldsymbol{\delta}' , \qquad (\boldsymbol{\gamma} \times \boldsymbol{\delta})' = \boldsymbol{\gamma}' \times \boldsymbol{\delta} + \boldsymbol{\gamma} \times \boldsymbol{\delta}' . $$ {#eq:cur-product-rules}
两个乘积的每个坐标都是坐标乘积之和，因此N1的乘积法则（@thm:derivative-rules）适用于每一项。

第一个应用：若$\lVert \boldsymbol{\gamma}(t) \rVert$为常数，则$\boldsymbol{\gamma} \cdot \boldsymbol{\gamma}$为常数，因此$2\boldsymbol{\gamma} \cdot \boldsymbol{\gamma}' = 0$。在球面上运动的点，其速度与位置向量正交。

::: example ex:cur-examples (直线、圆和螺旋线)
1. 直线$\boldsymbol{\gamma}(t) = \mathbf{a} + t\mathbf{v}$具有恒定速度$\mathbf{v}$。
2. 圆$\boldsymbol{\gamma}(t) = (r\cos t, r\sin t)$的速度是$(-r\sin t, r\cos t)$，速率恒为$r$。速度与位置正交，就像在球面上一样。
3. 螺旋线$\boldsymbol{\gamma}(t) = (r\cos t, r\sin t, ct)$绕$z$轴旋转，并在每圈上升高度$2\pi c$。它的速度是$(-r\sin t, r\cos t, c)$，速率是$\sqrt{r^2 + c^2}$。
4. 可微函数$f \colon I \to \mathbb{R}$的图像是$\boldsymbol{\gamma}(t) = (t, f(t))$的轨迹，其速度为$(1, f'(t))$。
:::

::: definition def:regular-curve (正则曲线)
若$C^1$类曲线$\boldsymbol{\gamma} \colon I \to \mathbb{R}^n$满足对所有$t \in I$都有$\boldsymbol{\gamma}'(t) \ne \mathbf{0}$，则称该曲线是**正则**的。此时，曲线$\boldsymbol{\gamma}$在$t$处的切线是直线$\{\boldsymbol{\gamma}(t) + u\boldsymbol{\gamma}'(t) : u \in \mathbb{R}\}$，而$\mathbf{T}(t) = \boldsymbol{\gamma}'(t) / \lVert \boldsymbol{\gamma}'(t) \rVert$是单位切向量。
:::

::: lean def:regular-curve
:::

对于函数的图像，切线就是 N1（@def:tangent-line）中定义的切线，因为它的方向$(1, f'(t))$的斜率为$f'(t)$。函数图像、直线、圆和螺旋线都是正则曲线。一条曲线若在某时刻速度为$\mathbf{0}$，就可以在该处停下并转向。

::: example ex:cur-cycloid (摆线)
半径为1的轮子沿$x$轴无滑动地滚动。轮子边缘上的一点从原点出发。当轮子转过角度$t$时，其圆心位于$(t, 1)$，该点的位置为
$$ \boldsymbol{\gamma}(t) = (t - \sin t, \ 1 - \cos t) . $$ {#eq:cur-cycloid}
这条曲线是[摆线]{.idx}，如@fig:cur-cycloid所示。它的速度是$(1 - \cos t, \sin t)$，其速率是
$$ \lVert \boldsymbol{\gamma}'(t) \rVert = \sqrt{2 - 2\cos t} = 2 \left| \sin \tfrac{t}{2} \right| , $$
由$1 - \cos t = 2\sin^2(t/2)$可得。在$t = 0, 2\pi, 4\pi, \dots$处速率为 0，此时该点接触地面。在那里轨迹有一个尖点，即尖锐的转折点，摆线不是正则的。速率在顶部最大，为 2，此时该点以两倍于圆心的速度向前运动。
:::

::: figure fig:cur-cycloid {fig=n2-cycloid width=0.9}
@eq:cur-cycloid对应$0 \le t \le 4\pi$：两个拱形，尖点位于$x$轴上。图中画出了位于$t = 2.2$处的轮子，其圆心位于$(2.2, 1)$，轮缘上的点位于$\boldsymbol{\gamma}(2.2)$，并画出了该点处的速度。
:::

::: pitfall pit:cur-smooth-corner (光滑曲线也可能有角点。)
曲线$\boldsymbol{\gamma}(t) = (t^2, t^3)$的每个坐标都是多项式，因此对每个$k$都属于$C^k$类。它的轨迹是集合$y^2 = x^3$，在原点处有尖点。这不矛盾：在$t = 0$处，速度$(2t, 3t^2)$等于$\mathbf{0}$，所以该曲线不是正则的。正则曲线在每一点都有切线，而@exr:cur-regular-graph表明：在每个时刻附近，其轨迹都是某个坐标的$C^1$函数的图像。
:::

::: check chk:cur-parametrized
1. 求$\boldsymbol{\gamma}(t) = (e^t \cos t, e^t \sin t)$的速度与速率。曲线是否正则？
2. 求螺旋线$(\cos t, \sin t, t)$在$t = \pi/2$处的切线。
:::

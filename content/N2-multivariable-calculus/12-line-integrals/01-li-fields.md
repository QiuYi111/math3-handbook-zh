---
title: 向量场与流线
---

天气图用小箭头表示风向。在每一个位置，箭头指向风吹的方向，箭头的长度表示风速。这张图是一个函数，它在区域内的每一点给出一个向量。重力、管道中水流的流动以及温度梯度都是这种类型的函数。

## 向量场

::: definition def:vector-field (向量场)
设$U$是$\mathbb{R}^n$的一个开集。$U$上的一个**向量场**是映射$\mathbf{F} \colon U \to \mathbb{R}^n$。若映射$\mathbf{F}$连续，或属于类$C^1$，则称该向量场连续，或属于类$C^1$。
:::

::: lean def:vector-field
:::

我们通过箭头来绘制向量场：在点$\mathbf{p}$处，画出以$\mathbf{p}$为起点的向量$\mathbf{F}(\mathbf{p})$。实际场的箭头往往太长，无法在图中完整画出，因此我们对整个图采用一个固定因子$c > 0$，画出$c \, \mathbf{F}(\mathbf{p})$。在平面中我们写作$\mathbf{F} = (P, Q)$，其中有两个函数$P, Q \colon U \to \mathbb{R}$；在空间中写作$\mathbf{F} = (P, Q, R)$。

::: example ex:li-gallery (平面上的四个向量场)
@fig:li-gallery展示了$\mathbb{R}^2$上的四个向量场。

1. 常数场$\mathbf{F} = (1, \frac12)$在每一点都有相同的箭头，如同稳定的风。
2. 径向场$\mathbf{F}(x, y) = (x, y)$从原点向外指，其长度等于到原点的距离。
3. 旋转场$\mathbf{F}(x, y) = (-y, x)$与径向场垂直，因为$(-y, x) \cdot (x, y) = 0$，且长度相同。其箭头围绕原点逆时针旋转，如同转动轮子上各点的运动速度。
4. 场 $\mathbf{F}(x, y) = (x, -y)$ 沿 $x$ 轴向外推，沿 $y$ 轴向内推。它是 $f(x, y) = \frac12 (x^2 - y^2)$ 的梯度。
:::

::: figure fig:li-gallery {fig=n2-vector-field-gallery width=1}
平面上的四个向量场，每个都画成点阵$\mathbf{p}$上的箭头$0.18 \, \mathbf{F}(\mathbf{p})$。（a）恒定场。（b）径向场$(x, y)$。（c）旋转场$(-y, x)$。（d）场$(x, -y)$。在原点处，场（b）、（c）和（d）的值都为0，用一个点表示。
:::

可微函数$f \colon U \to \mathbb{R}$的梯度是$U$上的一个向量场$\nabla f$。由@thm:gradient-steepest可知，其箭头指向函数$f$增长最快的方向；由@prop:chain-gradient-level-set可知，它们与函数$f$的等值面垂直。梯度场是@sec:li-gradient和@sec:li-conservative的主要内容。

::: example ex:li-gravity (重力场)
位于空间原点的质量$M$对位于点$\mathbf{x} \ne \mathbf{0}$的质量$m$施加的力为
$$ \mathbf{F}(\mathbf{x}) = -\frac{G M m}{\lVert \mathbf{x} \rVert^3} \, \mathbf{x} , $$ {#eq:li-gravity}
其中$G$是引力常数。这是一个在开集$\mathbb{R}^3 \setminus \{ \mathbf{0} \}$上的$C^1$类向量场。它的箭头指向原点，长度$GMm / \lVert \mathbf{x} \rVert^2$随距离的平方而减小。形如$\mathbf{F}(\mathbf{x}) = g(\lVert \mathbf{x} \rVert) \, \mathbf{x} / \lVert \mathbf{x} \rVert$的场称为中心场。这里$g(r) = -GMm/r^2$。
:::

## 流线

把一个小软木塞放入河里。它随水流移动，因此在每个时刻，它的速度就是所在位置处场的向量。

::: definition def:flow-line (流线)
设$\mathbf{F}$是$U$上的向量场。$\mathbf{F}$的一条**流线**是开区间$I$上的$C^1$类曲线$\boldsymbol{\gamma} \colon I \to U$，且满足
$$ \boldsymbol{\gamma}'(t) = \mathbf{F}(\boldsymbol{\gamma}(t)) \quad \text{for all } t \in I . $$ {#eq:li-flow-line}
流线也称为积分曲线。
:::

::: lean def:flow-line
:::

所以流线是微分方程组的解。在平面中，令$\boldsymbol{\gamma} = (x, y)$，则方程组为$x' = P(x, y)$，$y' = Q(x, y)$。

::: example ex:li-flow-rotation (旋转场的流线)
对于$\mathbf{F} = (-y, x)$，系统是$x' = -y$，$y' = x$。曲线$\boldsymbol{\gamma}(t) = (r\cos(t + t_0), \, r\sin(t + t_0))$满足它，因为$x' = -r\sin(t + t_0) = -y$且$y' = r\cos(t + t_0) = x$。因此，流线是关于原点的圆，逆时针运行，角速度为1，如@fig:li-flow-lines(a)所示。对于$r = 0$，流线停留在原点，该处向量场为0。
:::

::: example ex:li-flow-saddle (鞍点场的流线)
对于$\mathbf{F} = (x, -y)$，该系统是$x' = x$，$y' = -y$，其解为$x(t) = x_0 e^t$和$y(t) = y_0 e^{-t}$。乘积$x(t) \, y(t) = x_0 y_0$为常数，因此每条流线沿双曲线$xy = c$的一支，或沿$c = 0$时沿半轴延伸。点沿$y$轴进入，沿$x$轴离开（见@fig:li-flow-lines(b)）。
:::

::: figure fig:li-flow-lines {fig=n2-flow-lines width=1}
两个场的流线，场的箭头以灰色表示。（a）对于旋涡场，流线是圆圈，方向为逆时针。（b）对于场$(x, -y)$，流线是双曲线$xy = c$的部分以及四个坐标轴的一半。箭头头部表示运动方向。在原点，两个场的值均为0，经过原点的流线会停留在原地。
:::

梯度场$\nabla f$的流线是函数$f$的最陡上升曲线。沿这样的曲线，由链式法则得$(f \circ \boldsymbol{\gamma})'(t) = \nabla f(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) = \lVert \nabla f(\boldsymbol{\gamma}(t)) \rVert^2 \ge 0$，所以$f$沿流线增长。

::: remark rem:li-flow-existence (流线是否存在？)
对于一个$C^1$类的场，每个点上都有一条流线，且同一时刻通过同一点的两条流线是相同的。这是皮卡与林德洛夫关于微分方程的定理，属于本章之外的内容。我们并不使用它：在本章中，流线帮助我们观察场的性质，而在每个例子中，我们通过公式来求得这些流线。
:::

::: pitfall pit:li-flow-speed
流线具有场的轨迹和速度。场$2\mathbf{F}$与$\mathbf{F}$的流线作为集合相同，但前者的速度是后者的两倍。因此，轨迹图显示场的方向，但不显示其长度。在@fig:li-flow-lines中，场的箭头显示了长度。
:::

::: check chk:li-fields
1. 画出场$\mathbf{F}(x, y) = (y, 0)$，并求它的流线。
2. 证明$\boldsymbol{\gamma}(t) = (e^t, e^{2t})$是$\mathbf{F}(x, y) = (x, 2y)$的一条流线。它的轨迹在哪条曲线上？
3. @ex:li-gallery的四个向量场中有三个是梯度场。为它们各求一个函数。
:::

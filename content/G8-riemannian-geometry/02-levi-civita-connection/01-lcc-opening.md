---
title: 向量场的导数
---

在$\mathbb{R}^n$上，向量场逐个分量求导。在流形上有两个问题。第一个在$\mathbb{R}^3$中的曲面上就能看到，第二个出现在任意坐标图中。

## 导数离开切平面

设$c(t) = (\sin\varphi \cos t, \sin\varphi \sin t, \cos\varphi)$是单位球面上距北极角度$\varphi$的圆。单位场$X(t) = (-\sin t, \cos t, 0)$沿它指向东。它在$\mathbb{R}^3$中的导数是$X'(t) = (-\cos t, -\sin t, 0)$，方向直指轴线。在$c(t)$处的切向量与$c(t)$正交，但$\langle X', c \rangle = -\sin\varphi$。$X'$沿$c$的分量是$-\sin\varphi \, c$，所以切向部分是
$$ X' + \sin\varphi \, c = \cos\varphi \, (-\cos\varphi \cos t, \, -\cos\varphi \sin t, \, \sin\varphi) . $$ {#eq:lcc-opening}
括号中的向量是指向北的单位向量。因此，切向部分的长度为$|\cos\varphi|$。在$\varphi = 60^\circ$处，它等于$0.5$，如@fig:lcc-opening所示。在赤道上，它是$0$。对于位于$\mathbb{R}^3$上的曲面，G3 将这个切向部分视为导数（@def:geo-covariant-derivative）。

## 各分量的导数不是向量

没有外部空间时，可以尝试在图卡中对分量求导。取平面上的常向量场 $\partial_x$。在图卡$(x, y)$中，它的分量是$1$和$0$，导数为零。在极坐标 $\partial_x = \cos\theta \, \partial_r - \frac{\sin\theta}{r} \, \partial_\theta$ 中，分量不是常数。一个图卡说该场不变，另一个却说它变了。

一般计算揭示了原因。设$x$和$y$是两个图卡，并设$X = X^i \partial_i$在图卡$x$中。这里$\partial_i$是$\partial/\partial x^i$的简写。重复的指标若一次在上、一次在下，就求和；此约定在全书中适用。在图卡$y$中，分量是$\tilde{X}^a = \frac{\partial y^a}{\partial x^i} X^i$。其导数为
$$ \frac{\partial \tilde{X}^a}{\partial x^j} = \frac{\partial y^a}{\partial x^i} \, \frac{\partial X^i}{\partial x^j} + \frac{\partial^2 y^a}{\partial x^j \, \partial x^i} \, X^i . $$ {#eq:lcc-second-derivatives}
第一项是向量的变换规则。只要两个图卡之间不是仿射映射，就会出现第二项。不依赖图卡的导数需要修正项。

## 导数应遵循哪些规则？

G4 给出了不需要度量的向量场导数，即李导数 $\mathcal{L}_X Y = [X, Y]$。它不能回答我们的问题。对函数$f$，有$[fX, Y] = f[X, Y] - (Yf) X$。所以$[X, Y]$在$p$处的值依赖$X$的导数，而不只依赖向量$X_p$。

因此，对$Y$沿$X$的导数 $\nabla_X Y$，我们要求两条规则：

1. 在$p$处，它只通过向量$X_p$依赖$X$，并且对它线性；
2. 它对$Y$关于$\mathbb{R}$线性，并且$\nabla_X(fY) = (Xf) Y + f \, \nabla_X Y$。

$\mathbb{R}^3$中导数的切向部分具有这两条性质。其他很多算子也有，例如$\mathbb{R}^2$上的普通导数加上$\langle a, X \rangle Y$，其中$a$是常向量。所以这些规则不能唯一确定一个导数。接下来几节一起研究所有这些算子，第2.7节中由度量作出选择。

::: check chk:lcc-opening
1. 单位球面上哪些圆$\varphi = \text{const}$使得$X'$在@eq:lcc-opening中的切向部分长度为$1/\sqrt{2}$？
2. 在平面极坐标中计算 $\partial_y$，并验证其分量不是常数。
3. 设$X = \partial_x$和$Y = \partial_y$是$\mathbb{R}^2$上的向量场。求函数$f$，使其在原点处满足$f = 1$，并在那里满足$[fX, Y] \ne f[X, Y]$。
:::

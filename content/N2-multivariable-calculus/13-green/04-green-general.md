---
title: 一般定理
---

在许多问题中，先给出一条闭合曲线，然后我们询问它所包围的区域。为此，这条曲线不能自相交。

::: definition def:simple-closed-curve (简单闭合曲线)
**简单闭合曲线**是曲线$\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^2$，满足$\boldsymbol{\gamma}(a) = \boldsymbol{\gamma}(b)$，且在$[a, b)$上是单射的。
:::

::: lean def:simple-closed-curve
:::

圆、矩形的边界和凸多边形的边界都是简单闭合曲线。8字形是闭合曲线，但不是简单闭合曲线，因为它经过自己的中心两次。

看起来很明显：简单闭合曲线把平面分成内部和外部。但对于一般的连续曲线，这是一条难证明的定理。

::: theorem thm:jordan-curve (若尔当曲线定理) {lean="none: Mathlib has no Jordan curve theorem"}
设$C$是$\mathbb{R}^2$中一条简单闭合曲线的轨迹。则$\mathbb{R}^2 \setminus C$是两个不相交的开集的并，这两个开集都是路径连通的：一个是$C$的内部，它有界；另一个是$C$的外部，它无界。曲线$C$是这两个开集各自的边界。
:::

我们不证明**若尔当曲线定理**。

在格林公式的一般形式中，区域$D$是一条曲线所围内部连同该曲线本身，而$\partial D$是沿该曲线、使其左侧为$D$的方向运行的曲线。等价地，$\partial D$绕内部每一点的环绕数为$+1$（@def:winding-number）。一个区域也可以有孔洞，每个孔洞都是另一条简单闭合曲线所围的内部。

::: theorem thm:green-general (格林公式) {lean="none: the proof needs the Jordan curve theorem and Green's theorem for an elementary region, which this library has not stated yet"}
设$C_0, C_1, \dots, C_k$是互不相交的分段$C^1$简单闭合曲线，使得$C_1, \dots, C_k$位于$C_0$内部，且每条$C_i$（$i \ge 1$）都位于其他曲线$C_j$（$j \ge 1$）的外部。设$D$是由位于$C_0$上或其内部、且不在任何$C_i$（$i \ge 1$）内部的点组成的集合。设$\mathbf{F} = (P, Q)$在包含$D$的开集上属于类$C^1$。则
$$ \int_{\partial D} P \, dx + Q \, dy = \iint_D \Big( \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \Big) \, dA , $$
其中$\partial D$由沿逆时针方向运行的$C_0$和沿顺时针方向运行的$C_1, \dots, C_k$组成。
:::

当$D$能分成有限多个基本区域时，该定理就是@prop:green-pieces。一般证明用网格中小方块的并来逼近$D$，如@fig:green-circulation-cells所示，并控制边界曲线附近的误差。我们不给出这个证明。

## 角度场

该定理需要一个在整个$D$上（不含孔洞）属于类$C^1$的场。第12章的角度场说明了该条件不满足时会发生什么。它
$$ \mathbf{A}(x, y) = \Big( \frac{-y}{x^2 + y^2}, \ \frac{x}{x^2 + y^2} \Big) \quad \text{on } \mathbb{R}^2 \setminus \{ \mathbf{0} \} . $$ {#eq:green-angle-field}
简单计算可得
$$ \frac{\partial}{\partial x} \frac{x}{x^2 + y^2} = \frac{y^2 - x^2}{(x^2 + y^2)^2} = \frac{\partial}{\partial y} \frac{-y}{x^2 + y^2} , $$
所以$\operatorname{curl} \mathbf{A} = 0$。在半径为$r$的圆$C_r$上，按$(r\cos t, r\sin t)$沿逆时针方向运行，得到$\mathbf{A} \cdot d\mathbf{r} = (\sin^2 t + \cos^2 t) \, dt$，因此$\int_{C_r} \mathbf{A} \cdot d\mathbf{r} = 2\pi$。这不与圆盘上的格林公式矛盾，因为$\mathbf{A}$在中心处无定义。这正是$\mathbf{A}$不是梯度场的原因（@prop:angle-form-not-exact）。

::: proposition prop:green-angle-field (角度场的线积分) {lean="none: the proof needs Green's theorem in general and the Jordan curve theorem, which this library has not stated yet"}
设$C$是不经过原点的分段$C^1$简单闭合曲线，沿逆时针方向运行。则当原点在$C$外部时$\int_C \mathbf{A} \cdot d\mathbf{r} = 0$，当原点在$C$内部时$\int_C \mathbf{A} \cdot d\mathbf{r} = 2\pi$。
:::

::: proof
若原点在$C$外部，则$\mathbf{A}$在包含$C$及其内部的开集上属于类$C^1$。由@thm:green-general，线积分等于$\operatorname{curl} \mathbf{A} = 0$的二重积分，所以为0。

若原点在$C$内部，则内部是开集，因此包含以原点为中心、半径为$r > 0$的闭圆盘。设$D$为位于$C$上或其内部、但不在$C_{r/2}$内部的点组成的集合。这就是@fig:green-hole中有一个孔的区域，且$\mathbf{A}$在包含它的开集上属于类$C^1$。由@thm:green-general，内圆沿顺时针方向运行，可得
$$ \int_C \mathbf{A} \cdot d\mathbf{r} - \int_{C_{r/2}} \mathbf{A} \cdot d\mathbf{r} = \iint_D 0 \, dA = 0 . $$
所以 $\int_C \mathbf{A} \cdot d\mathbf{r} = \int_{C_{r/2}} \mathbf{A} \cdot d\mathbf{r} = 2\pi$。
:::

::: figure fig:green-hole {fig=n2-green-hole width=0.6}
一条绕原点的简单闭合曲线$C$沿逆时针方向运行，一条绕原点的小圆沿顺时针方向运行。两者之间的阴影区域不含角度场无定义的点，且该区域内标量旋度为0。所以角度场在这两条曲线上的线积分（都沿逆时针方向）相等。
:::

::: remark rem:green-simply-connected (无旋场与保守场)
设$\mathbf{F}$在开集$U$上属于类$C^1$，且满足$\operatorname{curl} \mathbf{F} = 0$。若$U$包含$U$中每条简单闭合曲线的内部，则对$U$中每条分段$C^1$简单闭合曲线$C$，格林公式给出$\int_C \mathbf{F} \cdot d\mathbf{r} = 0$。由此可以证明$\mathbf{F}$是梯度场。去掉原点的平面不满足该条件，角度场表明结论在那里也失效。在拓扑学中，这些没有孔洞的开集就是其中每条闭合曲线都能收缩为一点的集合。
:::

::: check chk:green-general
1. 设$C$为正方形$[1, 3] \times [-1, 1]$的边界，沿逆时针方向运行。$\int_C \mathbf{A} \cdot d\mathbf{r}$是多少？对于正方形$[-1, 1]^2$的边界呢？
2. 设$C$为椭圆$x^2/9 + y^2 = 1$，沿顺时针方向运行。$\int_C \mathbf{A} \cdot d\mathbf{r}$是多少？
:::

---
title: 投影
---

中午太阳高照，一根在平地上倾斜的棍子会在它的正下方投下影子。影子就是棍子沿地面的那一部分。同样，每个向量$\mathbf{u}$都有一个沿着给定向量$\mathbf{v}$的部分：从$\mathbf{u}$的终点向$\mathbf{v}$所在的直线作垂线（@fig:dot-projection）。

::: figure fig:dot-projection {fig=s23-dot-projection width=0.95}
分三步作投影。(a) 从$O$出发的向量$\mathbf{u} = (2, 4)$和$\mathbf{v} = (3, 1)$。(b) 从$\mathbf{u}$的终点向$\mathbf{v}$所在的直线作垂线。(c) 投影$\mathbf{p} = (3, 1)$沿着$\mathbf{v}$的方向，$\mathbf{u} - \mathbf{p} = (-1, 3)$与$\mathbf{v}$垂直。
:::

我们寻找$\mathbf{u}$沿$\mathbf{v}$方向的部分$\mathbf{p}$。它必须是$\mathbf{p} = t\mathbf{v}$的形式，其余部分$\mathbf{u} - \mathbf{p}$必须垂直于$\mathbf{v}$。所以$(\mathbf{u} - t\mathbf{v}) \cdot \mathbf{v} = 0$，即$\mathbf{u} \cdot \mathbf{v} - t\,\mathbf{v} \cdot \mathbf{v} = 0$。这得到$t$。

::: definition def:dot-projection (投影)
设$\mathbf{v} \ne \mathbf{0}$向量$\mathbf{u}$在$\mathbf{v}$上的**投影**是向量
$$ \operatorname{proj}_{\mathbf{v}} \mathbf{u} = \frac{\mathbf{u} \cdot \mathbf{v}}{\mathbf{v} \cdot \mathbf{v}}\,\mathbf{v}. $$ {#eq:dot-projection}
:::

::: lean def:dot-projection
:::

分数是一个数，是两个点积相除，再乘以向量$\mathbf{v}$。因此，投影是一个沿$\mathbf{v}$的向量。

::: theorem thm:dot-projection (沿某个方向分解一个向量)
设$\mathbf{v} \ne \mathbf{0}$，设$\mathbf{u}$为一个向量。则$\mathbf{p} = \operatorname{proj}_{\mathbf{v}} \mathbf{u}$是$\mathbf{v}$的倍数，且$\mathbf{u} - \mathbf{p}$垂直于$\mathbf{v}$。这样的向量只有一个：若$\mathbf{u} = t\mathbf{v} + \mathbf{q}$且$\mathbf{q} \cdot \mathbf{v} = 0$，则$t\mathbf{v} = \mathbf{p}$。
:::

::: proof
向量$\mathbf{p}$是$\mathbf{v}$乘以@eq:dot-projection。根据@prop:dot-rules，
$$ (\mathbf{u} - \mathbf{p}) \cdot \mathbf{v} = \mathbf{u} \cdot \mathbf{v} - \frac{\mathbf{u} \cdot \mathbf{v}}{\mathbf{v} \cdot \mathbf{v}}\,(\mathbf{v} \cdot \mathbf{v}) = 0. $$
对于第二个命题，将$\mathbf{u} = t\mathbf{v} + \mathbf{q}$与$\mathbf{v}$做点积：$\mathbf{u} \cdot \mathbf{v} = t\,\mathbf{v} \cdot \mathbf{v} + 0$。所以$t = \frac{\mathbf{u} \cdot \mathbf{v}}{\mathbf{v} \cdot \mathbf{v}}$，且$t\mathbf{v} = \mathbf{p}$。
:::

::: lean thm:dot-projection
:::

::: example ex:dot-projection
设$\mathbf{u} = (2, 4)$和$\mathbf{v} = (3, 1)$，如@fig:dot-projection所示。则$\mathbf{u} \cdot \mathbf{v} = 10$，$\mathbf{v} \cdot \mathbf{v} = 10$，因此$\operatorname{proj}_{\mathbf{v}} \mathbf{u} = \mathbf{v} = (3, 1)$。其余部分是$\mathbf{u} - \mathbf{p} = (-1, 3)$，且确实$(-1, 3) \cdot (3, 1) = 0$。
:::

## 点积作为投影

当$\mathbf{v}$是单位向量时，有$\mathbf{v} \cdot \mathbf{v} = 1$，公式更简洁：$\operatorname{proj}_{\mathbf{v}} \mathbf{u} = (\mathbf{u} \cdot \mathbf{v})\,\mathbf{v}$。那么数$\mathbf{u} \cdot \mathbf{v}$是$\mathbf{u}$在$\mathbf{v}$所在直线上的投影的有向长度。当投影指向$\mathbf{v}$的方向时，它为正；指向相反方向时，它为负（@fig:dot-projection-obtuse）。

对于任意长度的向量$\mathbf{v}$，同样的解释给出
$$ \mathbf{u} \cdot \mathbf{v} = \left(\lVert \mathbf{u} \rVert \cos\theta\right) \lVert \mathbf{v} \rVert. $$
括号表示$\mathbf{u}$在$\mathbf{v}$上的投影的有向长度。因此，点积等于这个有向长度乘以$\mathbf{v}$的长度。要记住这样的图示：点积衡量一个向量沿另一个向量方向延伸的程度。

::: figure fig:dot-projection-obtuse {fig=s23-dot-projection-obtuse width=0.6}
当角度为钝角时，投影指向$\mathbf{v}$的相反方向。这里$\mathbf{u} = (-3, 2)$，$\mathbf{v} = (3, 1)$，$\mathbf{u} \cdot \mathbf{v} = -7$，$\operatorname{proj}_{\mathbf{v}} \mathbf{u} = -0.7\,\mathbf{v} = (-2.1, -0.7)$。
:::

这也能解释@fig:dot-no-cancel。所有在$\mathbf{u}$上的投影相同的向量，与$\mathbf{u}$的点积都相同。它们从$O$出发的箭头，末端落在一条与$\mathbf{u}$垂直的直线上。

::: example ex:dot-ramp
一个重50牛的箱子放在倾角为$30^\circ$的斜坡上。重力沿斜坡向下的分力是多少？箱子对斜坡的压力是多少？

沿地面取$\mathbf{e}_1$，向上取$\mathbf{e}_2$。重力是$\mathbf{g} = (0, -50)$，沿斜坡向上的单位向量是$\mathbf{s} = (\cos 30^\circ, \sin 30^\circ)$。则$\mathbf{g} \cdot \mathbf{s} = -50 \sin 30^\circ = -25$，所以
$$ \operatorname{proj}_{\mathbf{s}} \mathbf{g} = -25\,\mathbf{s}. $$
重力将箱子沿斜坡向下拉，力为25 N。其余部分$\mathbf{g} + 25\,\mathbf{s}$与斜坡垂直。根据勾股定理，其大小为$\sqrt{50^2 - 25^2} \approx 43.3$N，箱子以这个力压在斜坡上（@fig:dot-ramp）。
:::

::: figure fig:dot-ramp {fig=s23-dot-ramp width=0.6}
斜坡倾角为$30^\circ$时，箱子受到的重力$\mathbf{g}$分解为沿斜坡的投影$-25\,\mathbf{s}$和垂直于斜坡的部分。
:::

## 一条直线的最近点

其余部分$\mathbf{u} - \operatorname{proj}_{\mathbf{v}} \mathbf{u}$给出了点到过原点的直线的距离。第4章将这一内容推广到所有直线。

::: example ex:dot-closest
求过$O$、方向为$\mathbf{v} = (2, 1)$的直线上离$P = (1, 5)$最近的点，以及点$P$到这条直线的距离。

设$\mathbf{u} = \overrightarrow{OP} = (1, 5)$。则$\mathbf{u} \cdot \mathbf{v} = 7$且$\mathbf{v} \cdot \mathbf{v} = 5$，所以投影为$\tfrac{7}{5}(2, 1) = (2.8, 1.4)$。这是从$P$向直线所作垂线的垂足$F$（@fig:dot-closest）。其余部分为$\overrightarrow{FP} = (1, 5) - (2.8, 1.4) = (-1.8, 3.6)$，距离为$\sqrt{1.8^2 + 3.6^2} = \sqrt{16.2} \approx 4.02$。

对于直线上的每个其他点$X$，有$\overrightarrow{XP} = \overrightarrow{XF} + \overrightarrow{FP}$，且这两部分互相垂直。由@eq:dot-square-sum，得$XP^2 = XF^2 + FP^2 > FP^2$。所以$F$是离得最近的点。
:::

::: figure fig:dot-closest {fig=s23-dot-closest width=0.55}
从$P = (1, 5)$向过$O$、方向为$(2, 1)$的直线作垂线，垂足为$F$。向量$\overrightarrow{OF}$是$\overrightarrow{OP}$的投影，$F$是直线上离$P$最近的点。
:::

::: pitfall pit:dot-projection-divide (除以长度的平方)
投影的公式中，分母是$\mathbf{v} \cdot \mathbf{v} = \lVert \mathbf{v} \rVert^2$，不是$\lVert \mathbf{v} \rVert$。短式$(\mathbf{u} \cdot \mathbf{v})\,\mathbf{v}$只对单位向量$\mathbf{v}$成立。用$\mathbf{u} = \mathbf{v}$检验你的公式：$\mathbf{v}$在自身上的投影应为$\mathbf{v}$，而$\frac{\mathbf{v} \cdot \mathbf{v}}{\mathbf{v} \cdot \mathbf{v}}\mathbf{v} = \mathbf{v}$通过了检验。
:::

::: check chk:dot-projection
1. 已知$\mathbf{u} = (4, 2)$和$\mathbf{v} = (1, 1)$，求$\operatorname{proj}_{\mathbf{v}} \mathbf{u}$。
2. 求 $\operatorname{proj}_{\mathbf{e}_1} (5, -3)$ 和 $\operatorname{proj}_{\mathbf{e}_2} (5, -3)$。
3. 如果 $\mathbf{u} \cdot \mathbf{v} < 0$，$\operatorname{proj}_{\mathbf{v}} \mathbf{u}$指向哪个方向？
:::

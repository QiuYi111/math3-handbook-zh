---
title: 两个向量之间的夹角
---

设$\mathbf{u}$和$\mathbf{v}$是不等于$\mathbf{0}$的向量。从同一点$O$画出它们的箭头，分别指向点$A$和点$B$。$\mathbf{u}$与$\mathbf{v}$之间的夹角$\theta$，就是角$AOB$，其中$0^\circ \le \theta \le 180^\circ$。这个角与点$O$的选取无关，因为从另一点画出的箭头只是这两个箭头的平移。下面的定理把这个角与点积联系起来。

::: theorem thm:dot-cosine (点积与角度)
设$\mathbf{u}$和$\mathbf{v}$是不为$\mathbf{0}$的向量，$\theta$是它们之间的夹角。则
$$ \mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \cos\theta. $$ {#eq:dot-cosine}
:::

证明思路：用两种方法计算三角形$OAB$的第三边，一次用余弦定理，一次用点积的法则，再进行比较。

::: proof
先设$\mathbf{u}$和$\mathbf{v}$不平行。则$O$、$A$和$B$构成一个三角形，其中$\overrightarrow{OA} = \mathbf{u}$，$\overrightarrow{OB} = \mathbf{v}$，$\overrightarrow{AB} = \mathbf{v} - \mathbf{u}$（@fig:dot-cosine-rule）。对这个三角形，在$O$处的角$\theta$应用余弦定理，得到
$$ \lVert \mathbf{v} - \mathbf{u} \rVert^2 = \lVert \mathbf{u} \rVert^2 + \lVert \mathbf{v} \rVert^2 - 2\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \cos\theta. $$
由@eq:dot-square-difference可知，左边也等于$\lVert \mathbf{u} \rVert^2 + \lVert \mathbf{v} \rVert^2 - 2\,\mathbf{u} \cdot \mathbf{v}$。比较两个表达式：$\mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \cos\theta$。

现在设$\mathbf{v} = t\mathbf{u}$，其中$t \ne 0$。若$t > 0$，则$\theta = 0^\circ$，@eq:dot-cosine的两边都等于$t\lVert \mathbf{u} \rVert^2$。若$t < 0$，则$\theta = 180^\circ$，两边也仍都等于$t\lVert \mathbf{u} \rVert^2$，因为$\lVert \mathbf{v} \rVert = -t\lVert \mathbf{u} \rVert$，且$\cos 180^\circ = -1$。
:::

::: figure fig:dot-cosine-rule {fig=s23-dot-cosine-rule width=0.5}
三角形$OAB$，它的三条边分别对应$\mathbf{u}$、$\mathbf{v}$和$\mathbf{v} - \mathbf{u}$，顶点$O$处的角为$\theta$。对这个三角形用余弦定理，得到@thm:dot-cosine。
:::

::: lean thm:dot-cosine
:::

所以点积有一个不依赖于坐标轴的意义：它是两个向量的长度与它们夹角余弦的乘积。特别地，力在任意方向上的移动所做的功为$\lVert \mathbf{F} \rVert \, \lVert \mathbf{d} \rVert \cos\theta$，正如我们在@sec:work中所承诺的。

## 计算角度

由@eq:dot-cosine解出余弦：
$$ \cos\theta = \frac{\mathbf{u} \cdot \mathbf{v}}{\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert}. $$ {#eq:dot-angle}
由于$\theta$位于$0^\circ$与$180^\circ$之间，余弦决定了该角。

::: example ex:dot-angle
求向量$\mathbf{u} = (3, 1)$与向量$\mathbf{v} = (1, 2)$之间的夹角。

我们有$\mathbf{u} \cdot \mathbf{v} = 3 + 2 = 5$，$\lVert \mathbf{u} \rVert = \sqrt{10}$，$\lVert \mathbf{v} \rVert = \sqrt{5}$。所以$\cos\theta = 5 / \sqrt{50} = 1/\sqrt{2}$，从而$\theta = 45^\circ$。

对于$\mathbf{u} = (2, 1)$和$\mathbf{w} = (-3, 1)$，得到$\mathbf{u} \cdot \mathbf{w} = -5$和$\cos\theta = -5/\sqrt{50} = -1/\sqrt{2}$，所以$\theta = 135^\circ$。
:::

@eq:dot-angle中的长度是正的，所以余弦的正负与点积的正负相同。这给出了一个快速判断方法（@fig:dot-sign）：当$\mathbf{u} \cdot \mathbf{v} > 0$时，角是锐角；当$\mathbf{u} \cdot \mathbf{v} = 0$时，是直角；当$\mathbf{u} \cdot \mathbf{v} < 0$时，是钝角。

::: figure fig:dot-sign {fig=s23-dot-sign width=0.95}
与$\mathbf{u} = (3, 0)$的点积的正负。(a)$\mathbf{v} = (2, 2)$，锐角，$\mathbf{u} \cdot \mathbf{v} = 6$。(b)$\mathbf{v} = (0, 2.5)$，直角，$\mathbf{u} \cdot \mathbf{v} = 0$。(c)$\mathbf{v} = (-2, 2)$，钝角，$\mathbf{u} \cdot \mathbf{v} = -6$。
:::

## 直角

直角的情况最有用。

::: corollary cor:dot-perpendicular (直角检验法)
两个都不为$\mathbf{0}$的向量$\mathbf{u}$和$\mathbf{v}$，互相垂直当且仅当$\mathbf{u} \cdot \mathbf{v} = 0$。
:::

::: proof
由@eq:dot-cosine，$\mathbf{u} \cdot \mathbf{v} = 0$当且仅当$\cos\theta = 0$，因为两个长度都是正的。在$0^\circ \le \theta \le 180^\circ$中，这只在$\theta = 90^\circ$时发生。
:::

::: lean cor:dot-perpendicular
:::

互相垂直的向量也叫正交向量。我们也说零向量与所有向量都正交，因为$\mathbf{0} \cdot \mathbf{v} = 0$。这样，“点积为0”的判别法就没有例外了。

::: example ex:dot-right-angle
在第二章的@ex:coord-triangle-sides中，我们通过计算三条边长，发现三角形$A = (1, 1)$$B = (5, 3)$$C = (0, 3)$在$A$处是直角。用点积一行就够了：$\overrightarrow{AB} \cdot \overrightarrow{AC} = (4, 2) \cdot (-1, 2) = -4 + 4 = 0$。
:::

要把一个向量旋转一个直角，只需交换它的分量，再把其中一个改变符号。向量$(-b, a)$与$(a, b)$长度相同，且$(a, b) \cdot (-b, a) = -ab + ba = 0$。它是$(a, b)$逆时针旋转$90^\circ$得到的（@fig:dot-turn），而$(b, -a)$是顺时针旋转得到的。

::: figure fig:dot-turn {fig=s23-dot-turn width=0.5}
向量$(4, 1)$以及它旋转$90^\circ$得到的向量：$(-1, 4)$是逆时针旋转，$(1, -4)$是顺时针旋转。三者的长度都是$\sqrt{17}$。
:::

希腊传统认为下一个定理归功于米利都的泰勒斯。这里给出了一个利用点积的证明。

::: theorem thm:dot-thales (半圆上的角)
设$AB$是圆的一条直径，$P$是圆上除$A$和$B$外的任一点。那么角$APB$是直角。
:::

::: proof
将原点置于圆心，设$r$为其半径（@fig:dot-thales）。则$\mathbf{b} = -\mathbf{a}$，且$\lVert \mathbf{a} \rVert = \lVert \mathbf{p} \rVert = r$。由@eq:dot-square-difference，
$$ \overrightarrow{PA} \cdot \overrightarrow{PB} = (\mathbf{a} - \mathbf{p}) \cdot (-\mathbf{a} - \mathbf{p}) = -(\mathbf{a} - \mathbf{p}) \cdot (\mathbf{a} + \mathbf{p}) = -(\lVert \mathbf{a} \rVert^2 - \lVert \mathbf{p} \rVert^2) = 0. $$
这两个向量不$\mathbf{0}$，因为$P \ne A$和$P \ne B$。由@cor:dot-perpendicular可知它们互相垂直。
:::

::: lean thm:dot-thales
:::

::: figure fig:dot-thales {fig=s23-dot-thales width=0.55}
泰勒定理（Thales 定理）：把原点取在圆心，则$\mathbf{b} = -\mathbf{a}$且$\lVert \mathbf{p} \rVert = \lVert \mathbf{a} \rVert$，所以对圆上每个点$P$都有$\overrightarrow{PA} \cdot \overrightarrow{PB} = 0$。
:::

## 三角形的角

要求三角形某个顶点处的角，两个箭头都必须从这个顶点出发（@fig:dot-tails）。

::: pitfall pit:dot-tails (两条箭头都从顶点出发)
三角形$ABC$中顶点$B$处的角，是$\overrightarrow{BA}$与$\overrightarrow{BC}$之间的夹角。如果用$\overrightarrow{AB}$和$\overrightarrow{BC}$，两个箭头首尾相接，那么由@eq:dot-angle得到的是$180^\circ$减去顶点$B$处的角。余弦的符号发生变化，所以锐角看起来会变成钝角。
:::

::: figure fig:dot-tails {fig=s23-dot-tails width=0.85}
在$B$处的角。(a) 正确：$\overrightarrow{BA}$和$\overrightarrow{BC}$都从$B$出发，它们之间的夹角就是三角形的这个角。(b) 错误：$\overrightarrow{AB}$和$\overrightarrow{BC}$首尾相接，它们之间的夹角是$B$处的外角。
:::

::: remark rem:dot-bound
因为$|\cos\theta| \le 1$，所以由@eq:dot-cosine可得：对所有向量$\mathbf{u}$和$\mathbf{v}$，都有$|\mathbf{u} \cdot \mathbf{v}| \le \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert$。这就是柯西-施瓦茨不等式。在A1线性代数中，它不用角度就能证明，然后用它来定义任意维空间中的角。@exr:dot-sum-of-squares和@exr:dot-triangle-inequality用到了它。
:::

::: check chk:dot-angle
1. 求向量$(1, 0)$与向量$(-1, 1)$之间的夹角。
2. 当$k$取什么值时，$(k, 2)$与$(3, -6)$互相垂直？
3. $(5, -2)$与$(1, 3)$之间的角是锐角、直角还是钝角？
4. 把$(2, -5)$逆时针旋转$90^\circ$。
:::

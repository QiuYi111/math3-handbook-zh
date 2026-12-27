---
title: 坐标来自公理
---

在 S8 和 S10 中，你用过方格纸上的坐标，网格已给定。在第7章中，我们用坐标写距离公式。当时我们用了前几卷的两个事实：水平线上两点的距离是它们的$x$坐标之差的绝对值；水平线与竖直线互相垂直。本节从公理出发建立坐标轴，并证明这两个事实。此后，每个用坐标的证明都以第1至第3章的公理为依据。

## 点的坐标

::: definition def:cop-axes (坐标轴与坐标)
选一条直线，叫做$x$轴。在这条直线上选一点$O$，过$O$作$x$轴的垂线，叫做$y$轴（@thm:prf-perpendicular-unique）。在每条轴上，像尺子公理（@def:prf-axiom-ruler）那样与实数建立对应，并让 0 对应$O$。

设$P$为一点。设$X$是从$P$向$x$轴（@thm:pll-perpendicular-exists）所作垂线的垂足；若$P$在$x$轴上，则$X = P$。同样，设$Y$是从$P$向$y$轴所作垂线的垂足。与$x$轴上$X$对应的数是$P$的$x$坐标；与$y$轴上$Y$对应的数是它的$y$坐标。记作$P = (x, y)$（@fig:cop-axes）。

一条垂直于$x$轴的直线是竖直的，一条垂直于$y$轴的直线是水平的。
:::

::: figure fig:cop-axes {fig=s16-cop-axes width=0.45}
$P$的坐标。从$P$向两轴作垂线，垂足是$X$和$Y$。在$x$轴上与$X$对应的数是$x$，在$y$轴上与$Y$对应的数是$y$。
:::

@fig:cop-axes展示了定义。$y$轴本身是竖直的，$x$轴是水平的。每个点在每个轴上都有唯一一个垂足，因此每个点都有唯一一对坐标。接下来两个结论表明，每一对数都对应唯一的点。

::: lemma lem:cop-vertical (竖直线和水平线)
设$a$是一个数，$X_a$是$x$轴上与$a$对应的点。坐标$x$等于$a$的点，恰好是经过$X_a$的竖直线$v_a$上的点。同样，坐标$y$等于$b$的点，恰好是经过$y$轴上与$b$对应的点$Y_b$的水平线$h_b$上的点。
:::

::: proof
设$P$是$v_a$上的一点。若$P = X_a$，它在$x$轴上的垂足是$X_a$。若$P \ne X_a$，则直线$P X_a$是$v_a$，它垂直于$x$轴，所以$P$的垂足仍是$X_a$。两种情况下，$P$的$x$坐标都是$a$。

反过来，设$P$的$x$坐标为$a$，因此其垂足为$X_a$。要么$P = X_a$位于$v_a$上，要么直线$P X_a$垂直于$x$轴于$X_a$。这样的直线只有一个（即@thm:prf-perpendicular-unique），所以它是$v_a$，且$P$在$v_a$上。$h_b$的证明相同。
:::

::: theorem thm:cop-coordinates (每一对属于一个点。)
对于任意数$a$和$b$，都存在一个坐标为$(a, b)$的点。它是竖直线$v_a$和水平线$h_b$的公共点，且这两条直线互相垂直。
:::

::: proof
直线$v_a$和$y$轴都垂直于$x$轴。所以要么$v_a$是$y$轴（当$a = 0$时），要么这两条直线平行（@cor:pll-corresponding-parallel）。直线$h_b$垂直于$y$轴。在第一种情况下，由定义可知$h_b$垂直于$v_a$。在第二种情况下，由@cor:pll-perp-to-parallel可知，$h_b$与$v_a$相交且垂直于它，这使用了平行公设。这两条直线不同，因此它们恰好在一个点$P$相交（@thm:prf-lines-meet-once）。由@lem:cop-vertical知，$P$的坐标是$(a, b)$，而所有具有这些坐标的点都在两条直线上，因此它是$P$。
:::

所以坐标与平面内的点一一对应，每一个点对应一对实数，每一对实数也对应一个点。该定理还给出了第七章所借用的第二个事实：每一条水平线都垂直于每一条竖直线。

## 距离

::: proposition prop:cop-level-distance (水平线上的距离)
若$P = (x_1, b)$和$Q = (x_2, b)$在同一条水平线上，则$PQ = |x_2 - x_1|$。若$P = (a, y_1)$和$Q = (a, y_2)$在同一条竖直线上，则$PQ = |y_2 - y_1|$。
:::

::: proof
取水平情形，有$x_1 \ne x_2$；若$x_1 = x_2$，则$P = Q$且两边为0。设$X_1$和$X_2$分别为$P$和$Q$在$x$轴上的垂足。若$b = 0$，则$P = X_1$和$Q = X_2$，且尺规公理给出$PQ = |x_2 - x_1|$。

设$b \ne 0$。直线$P X_1$和$Q X_2$是不同的竖直线，因此它们平行（@cor:pll-corresponding-parallel）。直线$PQ$就是$h_b$，而$x$轴就是$h_0$。两者都垂直于$y$轴，且互不相同，因此也平行。所以四边形$X_1 X_2 Q P$的两组对边分别平行，它是平行四边形。其对边相等（@thm:pgm-properties），故由尺规公理得$PQ = X_1 X_2 = |x_2 - x_1|$。竖直情形相同。
:::

第七章中距离公式（@cor:pyt-distance）的证明仅使用了@prop:cop-level-distance，即水平线与竖直线之间的直角以及勾股定理。现在这三个结论都基于公设。因此，对于任意两点$P = (x_1, y_1)$和$Q = (x_2, y_2)$，
$$ PQ^2 = (x_2 - x_1)^2 + (y_2 - y_1)^2 . $$ {#eq:cop-distance}
我们采用这种平方形式的公式，因为它没有平方根。

## 两点之间的点

::: proposition prop:cop-section (一个线段上给定分数对应的点)
设$A = (x_1, y_1)$和$B = (x_2, y_2)$为不同的点，且设$0 < t < 1$。该点
$$ P = \bigl( x_1 + t(x_2 - x_1),\ y_1 + t(y_2 - y_1) \bigr) $$
位于线段$AB$上，介于$AP = t \cdot AB$与$PB = (1 - t) \cdot AB$之间。它是线段$AB$上唯一满足$AP = t \cdot AB$的点。
:::

::: proof
写出$d^2 = (x_2 - x_1)^2 + (y_2 - y_1)^2$，使得$AB = d$由@eq:cop-distance得出。同一公式给出
$$ AP^2 = t^2 (x_2 - x_1)^2 + t^2 (y_2 - y_1)^2 = t^2 d^2 , \qquad PB^2 = (1 - t)^2 d^2 , $$
所以$AP = t d$和$PB = (1 - t) d$，因为$t$和$1 - t$为正数。则$AP + PB = d = AB$。

若$A$、$P$和$B$不共线，它们就构成三角形，三角形不等式（@thm:iso-triangle-inequality）将给出$AP + PB > AB$。所以它们共线。它们也是三个不同的点，因为$AP > 0$且$PB > 0$。由中间点的定义（@def:prf-between），$P$在$A$和$B$之间。在射线$AB$上，距$A$为$t d$的点只有一个（@def:prf-axiom-ruler），所以$P$是线段上唯一这样的点。
:::

线段$AB$上的点$P$将线段按比$m : n$分割，若$AP : PB = m : n$，且$m, n > 0$。则$AP = \frac{m}{m + n} AB$，因此$t = \frac{m}{m + n}$，且$x_1 + t(x_2 - x_1) = \frac{n x_1 + m x_2}{m + n}$。这就得到了**定比分点公式**：将线段$AB$按比$m : n$分割的点是
$$ P = \left( \frac{n x_1 + m x_2}{m + n},\ \frac{n y_1 + m y_2}{m + n} \right) . $$ {#eq:cop-section}
看@fig:cop-section中的顺序：属于$A$旁边部分的数$m$，乘以$B$的坐标。当$m$较小时，点更靠近$A$，所以$A$必须获得较大的权重$n$。

::: corollary cor:cop-midpoint (中点公式)
从$(x_1, y_1)$到$(x_2, y_2)$的线段中点是$\left( \frac{x_1 + x_2}{2}, \frac{y_1 + y_2}{2} \right)$。
:::

::: proof
中点将线段分成$1 : 1$的比例。取$m = n = 1$于@eq:cop-section。
:::

::: figure fig:cop-section {fig=s16-cop-section width=0.55}
点$P$将线段$AB$按比例$m : n = 1 : 2$分割。它的$x$坐标将从$x_1$到$x_2$的线段在$x$轴上按相同的比例分割。
:::

::: example ex:cop-section-numbers (一个点，位于三分之一的位置。)
设$A = (1, 1)$和$B = (7, 4)$，如@fig:cop-section所示。满足$AP : PB = 1 : 2$的点$P$是
$$ P = \left( \frac{2 \cdot 1 + 1 \cdot 7}{3},\ \frac{2 \cdot 1 + 1 \cdot 4}{3} \right) = (3, 2) . $$
查验@eq:cop-distance：$AP^2 = 4 + 1 = 5$和$PB^2 = 16 + 4 = 20$，所以$PB = 2 \sqrt5 = 2\,AP$。$AB$的中点是$(4, 2.5)$。
:::

当$t > 1$或$t < 0$时，同一公式给出线段$AB$外的点（@exr:cop-outside）。例如，$t = 2$给出点$C$，且$B$是$AC$的中点。

::: check chk:cop-axes
1. 求从$(-3, 5)$到$(7, -1)$的线段的中点。
2. 求将从$(0, 0)$到$(9, 6)$的线段按比例$2 : 1$分割的点。
3. 哪个定理给出了$X$和$Y$在@def:cop-axes中的垂足，且@thm:cop-coordinates的证明中在哪里使用了平行公设？
:::

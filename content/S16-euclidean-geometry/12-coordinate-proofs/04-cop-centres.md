---
title: 三角形的中心
---

本节再次用坐标法证明第九章的主要结论，并使用该章的术语：中线、重心、外心、高、垂心和欧拉线。证明只用到第一至第七章以及本节前面的内容。从第七章直接读到这里的人只需知道@def:ctr-median、@def:ctr-centroid、@def:ctr-altitude，以及外心是到三个顶点距离相等的点（@thm:ctr-circumcentre）。

## 重心是顶点的平均值

::: theorem thm:cop-centroid (用坐标表示重心)
三角形$ABC$的三条中线交于一点
$$ G = \left( \frac{x_A + x_B + x_C}{3},\ \frac{y_A + y_B + y_C}{3} \right) , $$ {#eq:cop-centroid}
并且 $G$ 把每条中线从顶点起按 $2 : 1$ 的比例分成两段。
:::

::: proof
设$D$为$BC$的中点，由@cor:cop-midpoint得$D = \left( \frac{x_B + x_C}{2}, \frac{y_B + y_C}{2} \right)$。由定比分点公式@eq:cop-section，取$m = 2$和$n = 1$，中线$AD$上从$A$起按比例$2 : 1$分割该中线的点，其$x$坐标为
$$ \frac{1 \cdot x_A + 2 \cdot \frac{x_B + x_C}{2}}{3} = \frac{x_A + x_B + x_C}{3} , $$
同样，$y$坐标为$\frac{y_A + y_B + y_C}{3}$。所以这个点是$G$。

改变顶点的名称时，$G$的公式不变。因此，对从$B$引出的中线和从$C$引出的中线作同样的计算，得到同一个点$G$。所以$G$在三条中线上，并且按比例$2 : 1$分割每条中线。
:::

这再次证明了@thm:ctr-centroid。第九章的证明用了中位线定理和两个相似三角形。这里的证明只用了一次定比分点公式和一句关于名称的说明。

::: example ex:cop-centroid (用数字求重心)
顶点为$(1, 2)$、$(7, 0)$和$(4, 7)$的三角形的重心是$\left( \frac{1 + 7 + 4}{3}, \frac{2 + 0 + 7}{3} \right) = (4, 3)$。
:::

## 直角三角形的外心

::: example ex:cop-right-circumcentre (斜边的中点)
设$ABC$在$C$处为直角。我们再次证明@prop:ctr-right-triangle：斜边$AB$的中点$M$到$A$、$B$和$C$的距离相等。

令$C$在原点，$x$轴沿$CB$，$y$轴沿$CA$。这是可行的，因为$CA \perp CB$。则$C = (0, 0)$，$B = (2a, 0)$，$A = (0, 2b)$，其中$a, b > 0$。直角三角形只需两个字母，因为直角就是一个条件。中点是$M = (a, b)$，由@eq:cop-distance得
$$ MC^2 = a^2 + b^2 , \qquad MB^2 = (a - 2a)^2 + b^2 = a^2 + b^2 , \qquad MA^2 = a^2 + (b - 2b)^2 = a^2 + b^2 . $$
:::

## 垂心、外心与欧拉线

在接下来的证明中，我们把边$BC$放在$x$轴上，把从$A$引出的高放在$y$轴上。则
$$ A = (0, a) , \qquad B = (b, 0) , \qquad C = (c, 0) , $$
其中$a \ne 0$，$b \ne c$（@fig:cop-centres）。这是一般三角形所需的三个字母（@pit:cop-special-position）。$b$和$c$可正可负。若$b$与$c$同号，则高$(0, 0)$的垂足在边$BC$之外，在$B$处或$C$处的角是钝角。若$b = 0$或$c = 0$，则三角形在$B$处或$C$处是直角。

::: figure fig:cop-centres {fig=s16-cop-centres width=0.85}
放置$A = (0, a)$、$B = (b, 0)$、$C = (c, 0)$，其中外心为$O$，重心为$G$，垂心为$H$。（a）锐角三角形，$a = 4$，$b = -2$，$c = 5$。（b）在$B$处为钝角的三角形，$a = 3$，$b = 1$，$c = 5$；点$H$和$O$在三角形外。
:::

::: theorem thm:cop-orthocentre (垂心的坐标)
按上面的放置方式，三角形$ABC$的三条高交于一点
$$ H = \left( 0,\ -\frac{bc}{a} \right) . $$
:::

::: proof
从$A$引出的高是经过$A$且垂直于$BC$的直线。直线$BC$是$x$轴，因此这条高就是$y$轴，即直线$x = 0$。

从$B$引出的高是经过$B$且垂直于$AC$的直线。若$c \ne 0$，则直线$AC$的斜率为$\frac{0 - a}{c - 0} = -\frac{a}{c}$，由@thm:cop-perpendicular可知，该高线的斜率为$\frac{c}{a}$。其方程为
$$ y = \frac{c}{a}\,(x - b) . $$
若$c = 0$，则直线$AC$是$y$轴，从$B$引出的高是$x$轴，即直线$y = 0$。这与$c = 0$时是同一个方程。所以在所有情况下，从$B$引出的高都与直线$x = 0$相交于$y = -\frac{bc}{a}$。

同样，把$b$和$c$互换，从$C$引出的高是直线$y = \frac{b}{a}(x - c)$，它与$x = 0$相交于$y = -\frac{cb}{a}$。这是同一个点。所以三条高都经过$H = \left( 0, -\frac{bc}{a} \right)$。
:::

::: theorem thm:cop-circumcentre (外心的坐标)
按上面的放置方式，到$A$、$B$和$C$距离相等的点是
$$ O = \left( \frac{b + c}{2},\ \frac{a^2 + bc}{2a} \right) . $$
:::

::: proof
设$O = (p, q)$为满足$OB = OC$的点。由@eq:cop-distance得$(p - b)^2 + q^2 = (p - c)^2 + q^2$，所以$-2bp + b^2 = -2cp + c^2$，即$2(c - b)\,p = c^2 - b^2$。因为$b \ne c$，所以$p = \frac{b + c}{2}$。

现在加上条件$OA = OB$：
$$ p^2 + (q - a)^2 = (p - b)^2 + q^2 , $$
所以$-2aq + a^2 = -2bp + b^2 = -b(b + c) + b^2 = -bc$。因为$a \ne 0$，所以$q = \frac{a^2 + bc}{2a}$。因此，到$A$、$B$和$C$距离相等的点恰好有一个，它就是$O$。
:::

::: theorem thm:cop-euler-line (用坐标表示欧拉线)
设$O$、$G$和$H$分别为一个三角形的外心、重心和垂心。若$H \ne O$，则$G$在$H$和$O$之间，三点共线，且$GH = 2\,OG$。若$H = O$，则$G = H = O$。
:::

::: proof
采用上面的放置方式。由@eq:cop-centroid得$G = \left( \frac{b + c}{3}, \frac{a}{3} \right)$。由@thm:cop-orthocentre和@thm:cop-circumcentre，
$$ x_H + 2\,x_O = 0 + (b + c) , \qquad y_H + 2\,y_O = -\frac{bc}{a} + \frac{a^2 + bc}{a} = a . $$
所以
$$ x_G = \frac{x_H + 2\,x_O}{3} , \qquad y_G = \frac{y_H + 2\,y_O}{3} . $$
若$H \ne O$，则$G$是线段$HO$上从$H$起按比例$2 : 1$分割它的点（@eq:cop-section，取$m = 2$和$n = 1$）。由@prop:cop-section，$G$在$H$与$O$之间，$HG = \frac23 HO$，$GO = \frac13 HO$，所以$GH = 2\,OG$。若$H = O$，公式给出$G = H$。
:::

这是@thm:ctr-euler-line的再次出现。第9章的证明用了一对相似三角形；当$O$位于中线上时，还需要单独论证。上面的证明不需要分情况：同一组公式对锐角三角形、直角三角形和钝角三角形都成立。

::: remark rem:cop-equilateral (当三个中心重合于一点时)
什么时候$H = O$成立？我们需要$\frac{b + c}{2} = 0$，所以$c = -b$；然后$\frac{b^2}{a} = \frac{a^2 - b^2}{2a}$，所以$a^2 = 3b^2$。接着$AB^2 = AC^2 = a^2 + b^2 = 4b^2$和$BC^2 = 4b^2$，所以三角形是等边三角形。因此，只有在等边三角形中才有$H = O$，正如第9章所说。
:::

开篇的三角形$A = (0, 6)$、$B = (-2, 0)$、$C = (3, 0)$满足$a = 6$、$b = -2$和$c = 3$。公式给出$H = (0, 1)$、$O = \left( \frac12, \frac{36 - 6}{12} \right) = \left( \frac12, \frac52 \right)$和$G = \left( \frac13, 2 \right)$，这与我们手算的结果一致。

::: check chk:cop-centres
1. 求顶点为$(-2, 1)$、$(4, -3)$和$(1, 8)$的三角形的重心。
2. 按本节的规定取$a = 2$、$b = -1$和$c = 4$。求出$H$、$O$和$G$，并逐坐标验证$G = \frac13 (H + 2O)$。
3. 在证明@thm:cop-orthocentre时，为什么从$A$引出的高线根本不需要斜率？
:::

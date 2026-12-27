---
title: 钝角的正弦和余弦
---

第一章中，一个角的正弦是直角三角形两条边的比值。直角三角形没有钝角，因此这个定义止于$90^\circ$。但一个三角形可以有钝角，而本章的法则需要它的正弦和余弦。在本节中，我们用坐标来描述这些比值，然后同样的描述可延伸至$180^\circ$。

## 第二边上的一个点

将一个角$\theta$的顶点放在原点$O$，一条边沿正$x$轴放置。将另一条边逆时针旋转，使其位于$x$轴上方。设点$P = (x, y)$在该第二条边上，且到$O$的距离为$r = OP > 0$。

::: definition def:law-obtuse (正弦、余弦和正切（到$180^\circ$）)
设$0^\circ < \theta < 180^\circ$，设$P = (x, y)$为$\theta$的第二边上的点，如上所述，满足$r = OP$。则
$$ \sin \theta = \frac{y}{r}, \qquad \cos \theta = \frac{x}{r}, \qquad \tan \theta = \frac{y}{x} \quad \text{when } x \ne 0 . $$
:::

这些值与$P$的选择无关。同侧上的另一点是$P' = (kx, ky)$，它到$k > 0$的距离为$kr$，在每个比值中因子$k$都会抵消。

对于锐角，这个定义与第一章的比值一致。$Q = (x, 0)$。三角形$OQP$的直角在$Q$，角$\theta$在$O$。角$\theta$的对边是$y$，邻边$x$是角$\theta$的邻边，斜边是$r$。所以$\frac{y}{r}$、$\frac{x}{r}$和$\frac{y}{x}$分别是角@def:rtt-trig的正弦、余弦和正切。

对于$\theta = 90^\circ$，第二边是正$y$轴，我们可以取$P = (0, 1)$。因此$\sin 90^\circ = 1$和$\cos 90^\circ = 0$，而$90^\circ$的正切未定义。

对于钝角，$P$位于$y$轴左侧，因此$x < 0$（@fig:law-obtuse）。该点仍位于$x$轴上方，所以$y > 0$。

::: figure fig:law-obtuse {fig=s19-law-obtuse width=0.6}
钝角$\theta$及其第二边上的点$P(x, y)$，且$x < 0$。点$P'(-x, y)$关于$y$轴的对称点位于锐角$180^\circ - \theta$的第二边上。
:::

所以对于每一个在$0^\circ$与$180^\circ$之间的角度：

1. $\sin \theta > 0$;
2. 锐角时$\cos \theta > 0$，$\cos 90^\circ = 0$，钝角时$\cos \theta < 0$；
3. $\sin^2 \theta + \cos^2 \theta = 1$，因为$x^2 + y^2 = r^2$由距离公式（@cor:pyt-distance）得出。

## 互补角

关于@fig:law-obtuse的对称，可以由锐角的值得到钝角的值。

::: proposition prop:law-supplement (互补角)
对于$0^\circ < \theta < 180^\circ$，
$$ \sin(180^\circ - \theta) = \sin \theta, \qquad \cos(180^\circ - \theta) = -\cos \theta , $$
并且当$\theta \ne 90^\circ$时，$\tan(180^\circ - \theta) = -\tan \theta$。
:::

::: proof
设点$P = (x, y)$位于$\theta$的第二边，点$P' = (-x, y)$是它关于$y$轴的对称点。反射保持长度，因此$OP' = OP = r$。它也保持角度，并交换$x$轴的两部分。所以$OP'$与正$x$轴的夹角等于$OP$与负$x$轴的夹角。角度$\theta$与这个角度合起来构成$x$轴上的平角，因此这个角度是$180^\circ - \theta$。于是$P'$位于$180^\circ - \theta$的第二边，且
$$ \sin(180^\circ - \theta) = \frac{y}{r} = \sin \theta, \qquad \cos(180^\circ - \theta) = \frac{-x}{r} = -\cos \theta . $$
正切是这两者的商。
:::

::: example ex:law-exact (钝角的精确值)
由@prop:law-supplement和第二章的数值：

| $\theta$ | $120^\circ$ | $135^\circ$ | $150^\circ$ |
| --- | --- | --- | --- |
| $\sin \theta$ | $\frac{\sqrt3}{2}$ | $\frac{\sqrt2}{2}$ | $\frac12$ |
| $\cos \theta$ | $-\frac12$ | $-\frac{\sqrt2}{2}$ | $-\frac{\sqrt3}{2}$ |
| $\tan \theta$ | $-\sqrt3$ | $-1$ | $-\frac{\sqrt3}{3}$ |

例如，$\sin 120^\circ = \sin 60^\circ$和$\cos 120^\circ = -\cos 60^\circ$。用度数模式的计算器得到相同的值：$\cos 120^\circ = -0.5$。
:::

## 一个正弦，两个角

由@prop:law-supplement可知，角$30^\circ$与角$150^\circ$的正弦值相同$\frac12$。一般而言，每个值$s$与$0 < s < 1$都是介于$0^\circ$和$180^\circ$之间的两个角的正弦值：一个锐角$\theta$和一个钝角$180^\circ - \theta$。计算器仅给出锐角。

::: pitfall pit:law-one-sine (正弦值不能唯一确定角度)
若三角形中$\sin B = 0.8$，则$B \approx 53.13^\circ$或$B \approx 126.87^\circ$。两种情况皆有可能，直到检查三角形的其他部分为止。第4节说明何时第二个角会对应另一个三角形。
:::

余弦没有这样的问题。

::: proposition prop:law-cosine-fixes (余弦唯一确定角度)
若$0^\circ < \alpha < \beta < 180^\circ$，则$\cos \alpha > \cos \beta$。因此，$0^\circ$与$180^\circ$之间两个不同的角具有不同的余弦值。
:::

::: proof
如果两个角都是锐角，则$90^\circ - \alpha > 90^\circ - \beta$，所以$\cos \alpha = \sin(90^\circ - \alpha) > \sin(90^\circ - \beta) = \cos \beta$由@prop:rtt-complement和@prop:rtt-increasing得出。如果$\alpha$是锐角且$\beta \ge 90^\circ$，则$\cos \alpha > 0 \ge \cos \beta$。如果$\alpha \ge 90^\circ$，则令$\alpha' = 180^\circ - \beta$和$\beta' = 180^\circ - \alpha$。于是得到$0^\circ < \alpha' < \beta' \le 90^\circ$，前两种情况给出$\cos \alpha' > \cos \beta'$。由@prop:law-supplement可知这表示$-\cos \beta > -\cos \alpha$，且$\cos \alpha > \cos \beta$。
:::

所以，知道三角形一个角的余弦值，就能确定这个角。余弦为负，说明这个角是钝角。

::: check chk:law-obtuse
1. 求出$\sin 135^\circ$和$\cos 150^\circ$的精确值。
2. 已知$\sin 25^\circ \approx 0.4226$和$\cos 25^\circ \approx 0.9063$，求$\sin 155^\circ$和$\cos 155^\circ$。
3. 找出在$0^\circ$与$180^\circ$之间的所有与$\sin \theta = \frac{\sqrt2}{2}$相等的角，以及所有与$\cos \theta = -\frac12$相等的角。
:::

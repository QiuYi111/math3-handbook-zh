---
title: 点、斜率和四分之一转
---

单位圆的半径是1，但摩天轮的座椅在半径为10的圆上转动。从灯塔看，一艘船在某个距离和某个方向上。本节中，我们用点到$O$的距离和一个角来描述平面上的任意一点，并把同样的想法用于直线的斜率。

## 用距离和角确定一个点

::: proposition prop:uci-point (由距离和角度求坐标)
设$Q$是角$\theta$的终边上一点，它到$O$的距离为$r > 0$。则
$$ Q = (r\cos\theta, r\sin\theta). $$
反之，若$Q = (x, y) \ne O$且$\theta$是终边为射线$OQ$的角，则$r = \sqrt{x^2 + y^2}$且
$$ \cos\theta = \frac{x}{r}, \qquad \sin\theta = \frac{y}{r}, \qquad \tan\theta = \frac{y}{x} \quad \text{when } x \ne 0. $$
:::

::: proof
设$Q = (x, y)$，且设$P = \left(\frac{x}{r}, \frac{y}{r}\right)$。点$P$位于射线$OQ$上，因为它的坐标是$Q$乘以正数$\frac1r$得到的。它到$O$的距离为$\frac1r\sqrt{x^2 + y^2} = \frac{r}{r} = 1$，由距离公式@eq:pyt-distance得出。所以$P$是射线$OQ$与单位圆的交点，即$P = P(\theta)$。这得到$\cos\theta = \frac{x}{r}$和$\sin\theta = \frac{y}{r}$，因此$x = r\cos\theta$和$y = r\sin\theta$。对于切线，有$\frac{y/r}{x/r} = \frac{y}{x}$。
:::

在证明中，三角形$P$和$Q$与$x$轴所构成的三角形相似，相似比为$r$。这是第一章相似性在新情境下的体现。@fig:uci-point对此进行了$Q = (-3, 4)$的说明。

::: figure fig:uci-point {fig=s19-uci-point width=0.55}
点$Q(-3, 4)$到$O$的距离是$r = 5$。射线$OQ$与单位圆相交于点$P\left(-\frac35, \frac45\right)$，所以$\cos\theta = -\frac35$且$\sin\theta = \frac45$。
:::

::: example ex:uci-point (两个方向)
(a) 一只船距港口$O$8 km，方向为从正东起逆时针$135^\circ$。以正东方向为$x$轴正方向，船的位置是$(8\cos 135^\circ, 8\sin 135^\circ) = \left(-4\sqrt2, 4\sqrt2\right) \approx (-5.66, 5.66)$，即大约在港口以西 5.66 km、以北 5.66 km 处。

（b）对于$Q = (-3, 4)$我们得到$r = 5$、$\cos\theta = -\frac35$、$\sin\theta = \frac45$和$\tan\theta = -\frac43$。该角位于第二象限。与$\tan\theta' = \frac43$的锐角约为$53.13^\circ$，所以$\theta \approx 180^\circ - 53.13^\circ = 126.87^\circ$。
:::

现在我们可以回答本章的问题。点@fig:uci-opening位于距离中心10处，处于角$\theta$的终边位置。因此，对于每一个角$\theta$，它在中心上方$10\sin\theta$处，地面以上$12 + 10\sin\theta$处。经过$150^\circ$后，高度为$12 + 10 \cdot \frac12 = 17$米，经过$270^\circ$后，高度为$12 - 10 = 2$米，这是最低点。

## 一条直线的斜率

一条非水平的直线与$x$轴相交。它与正方向的$x$轴形成一个夹角。

::: definition def:uci-inclination (倾斜角)
直线的**倾斜角**是角$\alpha$，其中$0^\circ \le \alpha < 180^\circ$，它表示$x$轴正方向逆时针旋转至与直线平行所转过的角。水平直线的倾斜角是$0^\circ$。
:::

::: proposition prop:uci-slope (斜率与倾角)
不竖直、倾斜角为$\alpha$的直线，斜率为$m = \tan\alpha$。竖直直线的$\alpha = 90^\circ$，没有斜率。
:::

::: proof
过$O$的平行线有相同的斜率和相同的倾斜角。角$\alpha$的终边经过点$P(\alpha) = (\cos\alpha, \sin\alpha)$，这条直线也经过$O(0, 0)$。过这两点的直线的斜率是$\frac{\sin\alpha - 0}{\cos\alpha - 0} = \tan\alpha$，条件是$\cos\alpha \ne 0$。对于$0^\circ \le \alpha < 180^\circ$，余弦只在$\alpha = 90^\circ$时为0，这时直线是$y$轴，它是竖直的。
:::

@fig:uci-incline展示了两条直线。直线$y = \frac{x}{2} + 1$的斜率是$\frac12$，所以$\tan\alpha = \frac12$，$\alpha \approx 26.57^\circ$。直线$y = -x + 3$的斜率是$-1$。在$[0^\circ, 180^\circ)$中，正切为$-1$的角是$135^\circ$。下降的直线有钝的倾斜角。

::: figure fig:uci-incline {fig=s19-uci-incline width=0.75}
$y = \frac{x}{2} + 1$的倾斜角是$\alpha \approx 26.57^\circ$，$y = -x + 3$的倾斜角是$135^\circ$。
:::

::: example ex:uci-road (一个路标)
一个路标上写着，道路以$8\%$的坡度上升：每水平前进100米，上升8米。它的斜率是$0.08$，所以它的倾斜角是正切满足$\tan\alpha = 0.08$的锐角，约为$4.57^\circ$。坡度为$45^\circ$的道路，上升坡度是$100\%$。
:::

## 四分之一转

::: proposition prop:uci-quarter (再转四分之一圈)
对于每一个角$\theta$，$\cos(\theta + 90^\circ) = -\sin\theta$和$\sin(\theta + 90^\circ) = \cos\theta$。
:::

::: proof
绕$O$逆时针转四分之一圈，把$\theta$的终边转到$\theta + 90^\circ$的终边。所以它把$P(\theta) = (\cos\theta, \sin\theta)$变到$P(\theta + 90^\circ)$。由@prop:mov-quarter-turn，它把$(x, y)$变到$(-y, x)$，所以$P(\theta + 90^\circ) = (-\sin\theta, \cos\theta)$。
:::

这个命题给出了S14§5中一个事实的第二种证明：两条垂直直线的斜率之积为$-1$。如果一条直线的倾斜角$\alpha$满足$0^\circ < \alpha < 90^\circ$，那么与它垂直的直线的倾斜角是$\alpha + 90^\circ$。它的斜率是$\frac{\sin(\alpha + 90^\circ)}{\cos(\alpha + 90^\circ)} = \frac{\cos\alpha}{-\sin\alpha} = -\frac{1}{\tan\alpha}$。

::: pitfall pit:uci-arctan-quadrant (计算器给出一个角)
对于$Q = (-3, -4)$我们有$\tan\theta = \frac{-4}{-3} = \frac43$，计算器的反正切键给出约$53.13^\circ$。但$Q$位于第三象限，所以$\theta \approx 180^\circ + 53.13^\circ = 233.13^\circ$。正切值无法区分两个象限，因为$\tan(180^\circ + \theta) = \tan\theta$。先看$x$和$y$的符号。
:::

::: check chk:uci-coordinates
1. 角$240^\circ$的终边上有一点到$O$的距离为 6。求它的坐标。
2. 对于$Q = (5, -12)$，求$r$、$\sin\theta$、$\cos\theta$和$\tan\theta$。
3. 求直线$y = -\sqrt3\,x + 2$的倾斜角。
:::

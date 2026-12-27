---
title: 正切函数的图像
---

正切函数$\tan x = \frac{\sin x}{\cos x}$在$\cos x = 0$处没有定义，即在$x = \frac{\pi}{2} + k\pi$处。在这些点附近，余弦值很小，正切值很大。本节中我们画出它的图像，并用S17中的定义证明它有垂直渐近线。

## 周期、零点与对称性

::: proposition prop:wav-tan-period (正切函数的周期是$\pi$。)
正切是奇函数，周期为$\pi$。它在点$x = k\pi$处恰好为零，其中$k$为整数。
:::

::: proof
正切函数的定义域是所有使$x \ne \frac{\pi}{2} + k\pi$成立的 x 组成的集合。如果$x$在定义域内，那么$x + \pi$和$x - \pi$也在定义域内。由@prop:rad-repeat，$\tan(x + \pi) = \tan x$。所以$\pi$是一个周期。设$0 < p < \pi$。那么0在定义域内，而$\tan(0 + p)$要么没有定义，要么等于$\frac{\sin p}{\cos p}$，其中$\sin p > 0$。在这两种情况下它都不等于$\tan 0 = 0$。所以$(0, \pi)$中没有任何数是周期，因此$\pi$是最小的周期。

正切函数是奇函数，因为$\tan(-x) = \frac{-\sin x}{\cos x} = -\tan x$，由@prop:rad-symmetry。最后，$\tan x = 0$当且仅当$\sin x = 0$，即$x = k\pi$处，由@prop:wav-zeros。
:::

正切函数的周期是正弦函数的一半。要画出它的图像，只需知道它在一个长度为$\pi$的区间内的取值即可。我们选择区间$\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$，该区间位于函数未定义的两个点之间。

## 一个分支

::: theorem thm:wav-tangent (正切函数在一个周期内的图像)
（a）如果$-\frac{\pi}{2} < a < b < \frac{\pi}{2}$，那么$\tan a < \tan b$。

（b）对每一个实数$m$，都存在唯一的$t$，满足$-\frac{\pi}{2} < t < \frac{\pi}{2}$和$\tan t = m$。
:::

::: proof
（a）如果$0 < a < b$，那么两个角都是锐角，由@prop:rtt-increasing得$\tan a < \tan b$。如果$a = 0$，那么$\tan b > 0 = \tan a$，因为$\sin b > 0$且$\cos b > 0$。如果$a < b \le 0$，利用奇函数性质，如同@prop:wav-increasing的证明。如果$a < 0 < b$，那么$\tan a < 0 < \tan b$。

（b）设$r = \sqrt{1 + m^2}$，$Q = \left(\frac{1}{r}, \frac{m}{r}\right)$。由距离公式，$OQ = \frac{\sqrt{1 + m^2}}{r} = 1$。所以$Q$在单位圆上，且它的第一个坐标为正。如同@prop:wav-range的证明，对某个满足$-\frac{\pi}{2} < t < \frac{\pi}{2}$的数$t$，有$Q = P(t)$。于是$\tan t = \frac{m/r}{1/r} = m$。由（a），区间内两个不同的数有不同的正切值，所以$t$是唯一的。
:::

第（b）部分也可以由@prop:uci-slope得出：过原点的直线$y = mx$有一个倾斜角$t$，在$-\frac{\pi}{2}$和$\frac{\pi}{2}$之间，它的斜率$m$就是$\tan t$。所以正切函数的值覆盖整个数轴，这与正弦和余弦不同。

用度数表示，第（a）部分说明正切函数在$(-90^\circ, 90^\circ)$上递增。在第9章中，这使我们能通过正切值比较这个区间内的两个角。

## 渐近线

::: theorem thm:wav-asymptote (正切函数的渐近线)
对于每一个整数$k$，直线$x = \frac{\pi}{2} + k\pi$是函数$y = \tan x$图像的垂直渐近线。
:::

::: proof
由@prop:wav-tan-period，只需对$k = 0$（即$a = \frac{\pi}{2}$）证明即可。在所有满足$0 < |x - a| < \pi$的$x$处，正切函数都有定义。设$0 < |x - a| < \frac{\pi}{3}$。那么$\frac{\pi}{6} < x < \frac{5\pi}{6}$。

首先，$\sin x > \frac12$。对于$\frac{\pi}{6} < x \le \frac{\pi}{2}$，这由@prop:wav-increasing可知，因为$\sin\frac{\pi}{6} = \frac12$。对于$\frac{\pi}{2} < x < \frac{5\pi}{6}$，使用$\sin x = \sin(\pi - x)$，其中$\pi - x$位于$\frac{\pi}{6}$与$\frac{\pi}{2}$之间。

其次，由@prop:rad-symmetry，$\cos x = \sin\left(\frac{\pi}{2} - x\right)$。所以由@cor:rad-sin-bound，$|\cos x| \le |x - a|$和$\cos x \ne 0$。因此
$$ |\tan x| = \frac{\sin x}{|\cos x|} > \frac{1}{2|x - a|} . $$
现在设$M > 0$，并设$\delta$为数$\frac{\pi}{3}$和$\frac{1}{2M}$中较小的那个。如果$0 < |x - a| < \delta$，那么$|\tan x| > \frac{1}{2\delta} \ge M$。这就满足@def:rfn-vertical。
:::

在$\frac{\pi}{2}$的左侧，余弦为正，所以正切值很大且为正；在右侧，正切值很大且为负。@fig:wav-tangent显示图像的三支。每一支都从左侧渐近线上升到右侧渐近线，并在中间穿过一个零点。

::: figure fig:wav-tangent {fig=s19-wav-tangent width=0.7}
$y = \tan x$在$-\frac{3\pi}{2} < x < \frac{3\pi}{2}$上的图像，渐近线用虚线表示。三支彼此相同，通过$\pi$平移得到。
:::

::: example ex:wav-tan-solve (所有解)
求所有满足$\tan x = 1$的$x$。

由@thm:wav-tangent可知，$\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$中恰有一个解，且为$\frac{\pi}{4}$。根据周期$\pi$，解为$x = \frac{\pi}{4} + k\pi$，其中$k$为整数。图形的每一分支恰好与直线$y = 1$相交一次。
:::

::: pitfall pit:wav-tan-connect (不要把分支连起来)
绘图仪可能在$x = \frac{\pi}{2}$处画出一条几乎垂直的线，从一个分支的顶端延伸到下一个分支的底端。这条线不属于图形本身。在$\frac{\pi}{2}$处，切线无定义，其值在此处从很大的正数跃变到很大的负数。
:::

::: check chk:wav-tangent
1. 求所有满足$\tan x = 0$的$x$，以及所有满足$\tan x = -\sqrt3$的$x$。
2. $y = \tan 3x$的周期是多少？它的渐近线在哪里？
3. 哪一个更大，$\tan 1.5$还是$\tan(-1.5)$？哪一个更大，$\tan 1.5$还是$\tan 1.6$？用图形说明。
:::

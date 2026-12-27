---
title: 答案与解法
---

## 自我检测

::: answer chk:pmc-motion
1. 这些点是$(-3, 4)$、$(-2, 1)$、$(-1, 0)$、$(0, 1)$和$(1, 4)$。由于$t = x + 1$，这条曲线是顶点为$(-1, 0)$的抛物线$y = (x + 1)^2$，从左到右延伸。
2. 在$t = 3$处，该点是$(9, 27 - 9) = (9, 18)$。
3. $t^2 = 4$给出$t = \pm 2$。只有$t = -2$给出$y = -8 + 6 = -2$，因此该点经过$(4, -2)$一次，于$t = -2$处。
4. $x = 2\cos t$，$y = -2\sin t$用于$0 \le t < 2\pi$。
:::

::: answer chk:pmc-eliminate
1. $t = \frac{x - 1}{2}$，所以 $y = 2(x - 1) - 3 = 2x - 5$。整条线已绘制完毕。
2. $t = x^2$与$x \ge 0$结合，因此$y = x^2 + 1$适用于$x \ge 0$：抛物线的右半部分，其顶点为$(0, 1)$。
3. $(x - 2)^2 + (y + 1)^2 = 9$：以 $(2, -1)$ 为圆心、半径为 3 的圆。
4. $x = 1 + 3t$，$y = 2 + 6t$用于$0 \le t \le 1$。在$t = \frac{1}{3}$处，该点是$(2, 4)$。
:::

::: answer chk:pmc-cycloid
1. $\left(2\left(\frac{\pi}{2} - 1\right), 2\right) = (\pi - 2, 2) \approx (1.14, 2)$.
2. 当$\cos t = 1$时，$y = r(1 - \cos t) = 0$，即对整数$k$有$t = 2\pi k$。此时该点位于$(2\pi kr, 0)$。
3. 当车轮移动了$\pi r = 0.3\pi \approx 0.94$米时，反光片到达最高点$t = \pi$。
4. $r(1 - \cos t) = r$当且仅当$\cos t = 0$，即$t = \frac{\pi}{2} + k\pi$。
:::

::: answer chk:pmc-lissajous
1. $\sin\left(t + \frac{\pi}{2}\right) = \cos t$，因此它是单位圆。
2. $\frac{a}{b} = \frac{4}{6} = \frac{2}{3}$，所以$p = 2$和$T = \frac{2\pi \cdot 2}{4} = \pi$。
3. 这里$p = 2$和$q = 5$：右边取2次，上方取5次。
4. $\frac{a}{b} = \frac{4}{3}$，所以$b = 200 \cdot \frac{3}{4} = 150$赫兹。
:::

::: answer chk:pmc-speed
1. $\left(\frac{6 - 2}{2}, \frac{9 - 1}{2}\right) = (2, 4)$.
2. 平均速度是$\left(2, \frac{(t + h)^2 - t^2}{h}\right) = (2, 2t + h)$，接近$(2, 2t)$。在$t = 1$时，速度是$\sqrt{4 + 4} = 2\sqrt{2} \approx 2.83$。
3. $R = \frac{900\sin 60^\circ}{9.8} \approx 79.5$米。
4. 与中心齐平意味着$t = \frac{\pi}{2}$或$\frac{3\pi}{2}$。速度是$2r\left|\sin\frac{t}{2}\right| = \sqrt{2}\,r$，是中心速度$r$的$\sqrt{2}$倍：$5\sqrt{2} \approx 7.07$米每秒。
:::

## 练习题

::: solution exr:pmc-table
这些点从左到右依次是$(-1, 3)$、$(0, 0)$、$(1, -1)$、$(2, 0)$和$(3, 3)$。因为$t = x - 1$，这条曲线是抛物线$y = (x - 1)^2 - 1$，顶点为$(1, -1)$。
:::

::: solution exr:pmc-eliminate
(a)$t = y - 4$，所以$x = 3(y - 4) - 2$，即$x - 3y + 14 = 0$：整条直线。(b)$t = \frac{1}{x}$，所以$y = \frac{1}{x^2}$，但仅当$x > 0$时。(c)$x^2 + y^2 = 16$：半径为4的整个圆。
:::

::: solution exr:pmc-write
(a)$x = -1 + 4t$，$y = 2 - 2t$，其中$0 \le t \le 1$。(b)$x = 2 + 5\cos t$，$y = -3 + 5\sin t$，其中$0 \le t < 2\pi$。(c)$x = 4\cos t$，$y = -3\sin t$，其中$0 \le t < 2\pi$。
:::

::: solution exr:pmc-cycloid-points
在$t = \frac{\pi}{3}$处：$\left(0.5\left(\frac{\pi}{3} - \frac{\sqrt{3}}{2}\right), 0.5 \cdot \frac{1}{2}\right) \approx (0.09, 0.25)$。在$t = \pi$处：$\left(\frac{\pi}{2}, 1\right) \approx (1.57, 1.00)$。在$t = \frac{3\pi}{2}$处：$\left(0.5\left(\frac{3\pi}{2} + 1\right), 0.5\right) \approx (2.86, 0.50)$。
:::

::: solution exr:pmc-lissajous-count
$\frac{a}{b} = \frac{2}{3}$，所以$p = 2$，$q = 3$和$T = \frac{2\pi \cdot 2}{2} = 2\pi$。在一个周期内，曲线分别接触左侧和右侧2次，接触顶部和底部3次。
:::

::: solution exr:pmc-range
我们需要$\frac{225\sin 2\alpha}{9.8} = 20$，所以$\sin 2\alpha = \frac{196}{225} \approx 0.871$。然后$2\alpha \approx 60.6^\circ$或$2\alpha \approx 180^\circ - 60.6^\circ = 119.4^\circ$，所以$\alpha \approx 30.3^\circ$或$\alpha \approx 59.7^\circ$。
:::

::: solution exr:pmc-same-path
三人皆以单位圆为路径。（a）从$(1, 0)$出发，逆时针运行，速度为1。（b）从$(0, 1)$出发，顺时针运行，速度为1，因为$x = \sin t$起初增大而$y = \cos t$起初减小。（c）从$(1, 0)$出发，逆时针运行，角度为$t^2$。在从$t$到$t + h$的时间内，角度增加$2th + h^2$，因此速度接近$2t$：该点初始静止，随后逐渐加速。
:::

::: solution exr:pmc-ranges
(a)$y = (2^t)^2 = x^2$，但$x = 2^t > 0$：抛物线的右半支，不含原点。(b)$y = 1 - 2\sin^2 t = 1 - 2x^2$，其中$-1 \le x \le 1$：一段抛物线弧，来回描画。(c)$y = x^2$，其中$-1 \le x \le 1$，来回描画。
:::

::: solution exr:pmc-line-circle
$(1 + t)^2 + 4t^2 = 1$给出$5t^2 + 2t = 0$，所以$t = 0$或$t = -\frac{2}{5}$。这些点是$(1, 0)$和$\left(\frac{3}{5}, -\frac{4}{5}\right)$。
:::

::: solution exr:pmc-cusp
平均速度是$\left(3t^2 + 3th + h^2,\ 2t + h\right)$，接近$(3t^2, 2t)$。在$t = 0$时，速度是$(0, 0)$：质点暂停一瞬间。消去$t$得$y^3 = x^2$，或$y = |x|^{2/3}$。在原点附近，两支都陡峭地下降到同一个尖点，就像摆线上的尖点。
:::

::: solution exr:pmc-ellipse-speed
由@prop:pmc-circle的证明可知，速度是$(-3\sin t, 2\cos t)$。速率是$\sqrt{9\sin^2 t + 4\cos^2 t} = \sqrt{4 + 5\sin^2 t}$。它在$t = \frac{\pi}{2}$和$\frac{3\pi}{2}$处最大，为3，位置是短轴的两端$(0, \pm 2)$。在顶点$(\pm 3, 0)$处最小，为2。
:::

::: hint exr:pmc-backward
沿@thm:pmc-wheel的证明进行，但在转动部分把$r$换成$d$。当速度的第一个坐标为负时，点向后移动。
:::

::: solution exr:pmc-backward
同@thm:pmc-wheel，速度是$(r - d\cos t, d\sin t)$。当$r - d\cos t < 0$时，点向后移动，即$\cos t > \frac{r}{d} = 0.9$。在一圈中，$-\pi < t \le \pi$，当$|t| < \arccos 0.9 \approx 0.451$时成立。这个分数是$\frac{2 \cdot 0.451}{2\pi} \approx 0.14$：每圈约七分之一。
:::

::: hint exr:pmc-arch-symmetric
利用$\sin(2\pi - t) = -\sin t$和$\cos(2\pi - t) = \cos t$。$(x, y)$关于直线$x = \pi r$的对称点是$(2\pi r - x, y)$。
:::

::: solution exr:pmc-arch-symmetric
在$2\pi - t$处，该点是$\big(r(2\pi - t + \sin t), r(1 - \cos t)\big) = \big(2\pi r - r(t - \sin t), r(1 - \cos t)\big)$。这是$(2\pi r - x(t), y(t))$，即$P(t)$关于直线$x = \pi r$的对称点。
:::

::: hint exr:pmc-eight
$\sin 2t = 2\sin t\cos t$。求$y = \sin 2t$的速度时，用@prop:pmc-circle，取$\omega = 2$。
:::

::: solution exr:pmc-eight
$y^2 = 4\sin^2 t\cos^2 t = 4x^2(1 - x^2)$。在一个周期内，当$\sin t = 0$时，点在原点，对应$t = 0$和$t = \pi$。速度是$(\cos t, 2\cos 2t)$：在$t = 0$时为$(1, 2)$，在$t = \pi$时为$(-1, 2)$。两者之间的角$\theta$满足$\cos\theta = \frac{-1 + 4}{5} = \frac{3}{5}$，所以$\theta \approx 53.1^\circ$。
:::

::: hint exr:pmc-never-closes
在原点，$\sin t = 0$且$\sin\sqrt{2}\,t = 0$。这对$t$和$\sqrt{2}\,t$说明了什么？
:::

::: solution exr:pmc-never-closes
若$x = \sin t = 0$，则对某个整数$m$，有$t = m\pi$。若$y = \sin\sqrt{2}\,t = 0$，则对某个整数$n$，有$\sqrt{2}\,t = n\pi$。若$t \ne 0$，则$m \ne 0$，相除得$\sqrt{2} = \frac{n}{m}$，这不可能，因为$\sqrt{2}$是无理数。所以$t = 0$。曲线离开原点后永不返回，所以不重复。
:::

::: hint exr:pmc-ladder
到顶端的距离为$k$的点，等于顶端加上$k$倍从顶端到底点的单位向量，如@prop:pmc-standard所示。
:::

::: solution exr:pmc-ladder
从顶部到底部的向量是$(\cos t, -\sin t)$，长度为1。因此到顶部距离为$k$的点是$(0, \sin t) + k(\cos t, -\sin t) = \big(k\cos t, (1 - k)\sin t\big)$。由@prop:pmc-standard，它在椭圆$\frac{x^2}{k^2} + \frac{y^2}{(1 - k)^2} = 1$上运动，半轴为$k$和$1 - k$。对于中点，$k = \frac{1}{2}$，这是以原点为圆心、半径为$\frac{1}{2}$的圆。
:::

::: hint exr:pmc-tangent-top
两个向量$(a, b)$和$(c, d)$平行，当且仅当$ad - bc = 0$。把速度与从$P(t)$到顶端的向量作比较。
:::

::: solution exr:pmc-tangent-top
从$P(t)$到顶部$(rt, 2r)$的向量是$\big(r\sin t, r(1 + \cos t)\big)$，速度是$\big(r(1 - \cos t), r\sin t\big)$。然后
$$ r\sin t \cdot r\sin t - r(1 + \cos t) \cdot r(1 - \cos t) = r^2\left(\sin^2 t - 1 + \cos^2 t\right) = 0, $$
所以这两个向量平行，沿速度方向的直线经过顶端。这也可以由@thm:pmc-wheel得出：顶端和$T$是直径的两端，所以以这三个点为顶点的三角形中，$P$处是直角，这是泰勒斯定理。
:::

::: hint exr:pmc-cardioid
滚动的轮子圆心在$C = (2\cos t, 2\sin t)$。两个轮子上已经接触过的弧长相等。半径$CP$开始时指向$(-1, 0)$。
:::

::: solution exr:pmc-cardioid
接触点现在是$Q = (\cos t, \sin t)$。滚动轮上从$Q$到$P$的弧长为$t$，等于固定轮上从$(1, 0)$到$Q$的弧长，因为轮子不打滑。半径$CQ$的方向是$(-\cos t, -\sin t)$，角度为$t + \pi$；半径$CP$沿同一方向再转过弧$t$，角度为$2t + \pi$。开始时半径$CP$的角度为$\pi$，所以滚动轮已转动了$2t$。因此$P = C + (\cos(2t + \pi), \sin(2t + \pi)) = (2\cos t - \cos 2t, 2\sin t - \sin 2t)$。

利用$\cos 2t = 2\cos^2 t - 1$和$\sin 2t = 2\sin t\cos t$，
$$ x - 1 = 2\cos t - 2\cos^2 t = 2(1 - \cos t)\cos t, \qquad y = 2\sin t - 2\sin t\cos t = 2(1 - \cos t)\sin t. $$
所以$P - (1, 0) = 2(1 - \cos t)(\cos t, \sin t)$。由于$2(1 - \cos t) \ge 0$，$(1, 0)$到$P$的距离是$2(1 - \cos t)$；当$t \ne 2\pi k$时，从$(1, 0)$到$P$的射线方向是$(\cos t, \sin t)$，与$x$轴成$t$角。这条曲线是心脏线，第七章会再次遇到它。
:::

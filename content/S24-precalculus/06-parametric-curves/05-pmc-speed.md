---
title: 点移动得有多快？
---

参数曲线知道时间，因此我们可以询问点的运动速度以及运动方向。在S9中，平均速度是距离除以时间。对于平面上的一个点，我们还保留方向信息，将位置的变化除以时间。

## 平均速度

在从$t$到$t + h$的时间内，点从$P(t)$移动到$P(t + h)$。它的平均速度是向量
$$ \frac{P(t + h) - P(t)}{h} = \left(\frac{x(t + h) - x(t)}{h},\ \frac{y(t + h) - y(t)}{h}\right). $$
它沿从$P(t)$到$P(t + h)$的弦方向指向，其长度等于弦长除以时间。

::: definition def:pmc-velocity (速度与速率)
假设当$h$趋近于0时，平均速度的两个坐标趋近于数值$u$和$v$。则向量$(u, v)$是该点在时刻$t$的速度，其长度$\sqrt{u^2 + v^2}$是速率。
:::

这里“接近”一词的用法如同@sec:new-from-old所示，其中$\frac{\sin x}{x}$接近于1。N1使它们变得精确。目前我们来计算：缩小$h$，化简，看看哪些数仍然保留。

## 圆周运动

@fig:pmc-secant展示了点$x = \cos t$、$y = \sin t$在三个时间步长内的平均速度。当$h$变小时，弦逐渐转成与圆相切的直线，箭头也随之稳定下来。

::: figure fig:pmc-secant {fig=s24-pmc-secant width=0.6}
单位圆上在$t = 0.6$处的平均速度，对应$h = 1.2$、$0.6$和$0.3$：每根箭头是$P(t)$到$P(t + h)$的弦除以$h$。当$h$趋近于零时，这些箭头趋近于速度$(-\sin t, \cos t)$（粗线），该速度与圆相切。
:::

::: proposition prop:pmc-circle (圆周上的速度)
点$x = r\cos\omega t$、$y = r\sin\omega t$，具有$r > 0$和$\omega > 0$，其速度为
$$ (-r\omega\sin\omega t,\ r\omega\cos\omega t) $$
此时 $t$。它垂直于半径，速度为 $r\omega$。
:::

::: proof
首先令 $r = \omega = 1$。由加法公式，
$$ \frac{\cos(t + h) - \cos t}{h} = -\sin t \cdot \frac{\sin h}{h} - \cos t \cdot \frac{1 - \cos h}{h}. $$
当$h$趋近于0时，由@thm:nfo-sinc可知$\frac{\sin h}{h}$趋近于1。又因为$1 - \cos h = 2\sin^2\frac{h}{2}$，所以
$$ \frac{1 - \cos h}{h} = \sin\frac{h}{2} \cdot \frac{\sin(h/2)}{h/2}, $$
这接近于 $0 \cdot 1 = 0$。因此第一个坐标接近于 $-\sin t$。同样地
$$ \frac{\sin(t + h) - \sin t}{h} = \cos t \cdot \frac{\sin h}{h} - \sin t \cdot \frac{1 - \cos h}{h} $$
趋近于$\cos t$。

一般地，令$s = \omega t$，$k = \omega h$。那么
$$ \frac{r\cos(\omega(t + h)) - r\cos\omega t}{h} = r\omega \cdot \frac{\cos(s + k) - \cos s}{k}, $$
且当$h$趋近于0时，$k$也趋近于0，因此这趋近于$-r\omega\sin s$。第二个坐标同理。速度与半径$(r\cos s, r\sin s)$的点积为$-r^2\omega\cos s\sin s + r^2\omega\sin s\cos s = 0$，速度的长度为$r\omega\sqrt{\sin^2 s + \cos^2 s} = r\omega$。
:::

速度$r\omega$与@prop:rad-speed一致，后者是通过弧长求得的。现在我们也知道了方向：沿着圆的切线方向，与半径垂直。从绳圈中释放的石块会沿这条直线飞出。

## 抛出的球

一个球从地面抛出，速度为$v$，与水平方向的夹角为$\alpha$。初始速度为$(v\cos\alpha, v\sin\alpha)$。若忽略空气阻力，水平方向的速度保持不变，重力则在时间$t$内使高度下降$\frac{1}{2}gt^2$，其中$g \approx 9.8$米每二次方秒。所以
$$ x = vt\cos\alpha, \qquad y = vt\sin\alpha - \tfrac{1}{2}gt^2. $$
这些都是伽利略发现的方程。@fig:pmc-projectile为四个角度绘制了它们的图像。

::: proposition prop:pmc-projectile (抛出的球的运动轨迹)
设$0 < \alpha < 90^\circ$。球沿抛物线运动，
$$ y = x\tan\alpha - \frac{g}{2v^2\cos^2\alpha}\,x^2, $$
在时刻$t$的速度为$(v\cos\alpha,\ v\sin\alpha - gt)$。球的落点距离为$R = \frac{v^2\sin 2\alpha}{g}$，当$\alpha = 45^\circ$时最大，球上升到的最大高度为$H = \frac{v^2\sin^2\alpha}{2g}$。
:::

::: proof
消去$t$：由第一个方程得$t = \frac{x}{v\cos\alpha}$，代入第二个方程就得到抛物线。关于速度，对任意的$h$，平均速度的第一个坐标都是$v\cos\alpha$。第二个坐标是
$$ \frac{v(t + h)\sin\alpha - \frac{1}{2}g(t + h)^2 - vt\sin\alpha + \frac{1}{2}gt^2}{h} = v\sin\alpha - gt - \tfrac{1}{2}gh, $$
它趋近于$v\sin\alpha - gt$。球落地时满足$y = t\left(v\sin\alpha - \frac{1}{2}gt\right) = 0$，且$t > 0$，即在$t = \frac{2v\sin\alpha}{g}$时落地。于是$x = \frac{2v^2\sin\alpha\cos\alpha}{g} = \frac{v^2\sin 2\alpha}{g}$，由倍角公式可得。当$\sin 2\alpha = 1$时最大，即$\alpha = 45^\circ$。当速度的竖直分量为0时，球达到最高点，此时$t = \frac{v\sin\alpha}{g}$，恰好是落地时间的一半，此时$y = \frac{v^2\sin^2\alpha}{g} - \frac{v^2\sin^2\alpha}{2g} = \frac{v^2\sin^2\alpha}{2g}$。
:::

::: figure fig:pmc-projectile {fig=s24-pmc-projectile width=0.85}
速度为每秒20米的球分别以角度$30^\circ$、$45^\circ$、$60^\circ$和$75^\circ$抛出。角度$45^\circ$飞得最远，达40.8米。角度$30^\circ$和$60^\circ$落在同一地点，距离为35.3米，因为$\sin 60^\circ = \sin 120^\circ$。
:::

## 滚动的轮子

现在来看开场提出的最后一个问题。设半径为$r$的轮子在时间$t$内转过角度$t$，其圆心$(rt, r)$以速度$r$向右移动。轮缘上的一点沿@thm:pmc-cycloid的摆线运动。

::: theorem thm:pmc-wheel (滚动轮上一点的速度)
点 $x = r(t - \sin t)$，$y = r(1 - \cos t)$具有速度
$$ \big(r(1 - \cos t),\ r\sin t\big) $$
速度为$2r\left|\sin\frac{t}{2}\right|$。速度方向垂直于从该点到接触点的连线$T = (rt, 0)$，速度大小等于该点到$T$的距离。
:::

::: proof
平均速度是
$$ \left(r - r\cdot\frac{\sin(t + h) - \sin t}{h},\ -r\cdot\frac{\cos(t + h) - \cos t}{h}\right). $$
由@prop:pmc-circle的证明可知，两个商接近于$\cos t$和$-\sin t$。因此速度为$(r - r\cos t, r\sin t)$。其平方长度是
$$ r^2\left(1 - 2\cos t + \cos^2 t + \sin^2 t\right) = 2r^2(1 - \cos t) = 4r^2\sin^2\frac{t}{2}. $$
从$T$到该点的向量为$(-r\sin t, r - r\cos t)$。它与速度的点积为$-r^2\sin t(1 - \cos t) + r^2\sin t(1 - \cos t) = 0$，其长度的平方为$r^2\sin^2 t + r^2(1 - \cos t)^2 = 2r^2(1 - \cos t)$，与速度长度的平方相同。
:::

点的速度等于中心的速度$(r, 0)$加上绕中心转动的速度$(-r\cos t, r\sin t)$。在顶部，$t = \pi$，两者相等并相加：速率为$2r$，是自行车速度的两倍。在底部，$t = 0$，两者相互抵消：此时与地面接触的点处于静止状态。该定理还说明了更多内容。在每一时刻，轮子都像被钉住一样，绕其接触点转动。每个点的运动方向都垂直于它到$T$的连线，速率与它到$T$的距离成正比。@fig:pmc-wheel-velocity展示了这一点。

::: figure fig:pmc-wheel-velocity {fig=s24-pmc-wheel-velocity width=0.75}
滚动轮上七个点的速度（以半比例绘制）以及中心的速度。每根箭头都垂直于从接触点$T$引出的虚线，其长度与到$T$的距离成正比。顶部的速度是中心的两倍，而$T$处于静止。
:::

开头问题的答案如下。反射器画出的弧形宽度为2.2米，高度为0.7米。它的速度始终在变化：当反射器接触地面时速度为0，而在最高点时速度是自行车速度的两倍。在拍摄到的运动自行车照片中，轮子顶部的辐条模糊，靠近地面的辐条则清晰。

::: pitfall pit:pmc-average (平均速度可能掩盖运动)
在一个圆周的完整转动中，点回到起始位置，因此它的平均速度是零向量，尽管它始终在运动。长时间内的平均速度并不能反映某一瞬间的运动情况。这就是为什么我们让$h$趋近于0。
:::

::: check chk:pmc-speed
1. 求$x = 2t$、$y = t^2$从$t = 1$到$t = 3$的平均速度。
2. 求$x = 2t$、$y = t^2$在时刻$t$的速度，以及在时刻$t = 1$的速率。
3. 兰兰以每秒30米的速度，以$30^\circ$的角度抛出一个球。取$g = 9.8$，球落在多远的地方？
4. 一辆自行车以每秒5米的速度行驶。当反射器与轮心等高时，它的运动速度是多少？
:::

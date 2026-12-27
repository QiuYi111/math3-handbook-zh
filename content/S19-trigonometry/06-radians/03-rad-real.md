---
title: 实数的正弦与余弦
---

每一个实数都恰好是一个标准位置角的弧度数，该角具有确定的方向和转数。于是，第五章中的正弦和余弦就成为实数的函数。在本节中，我们讲述这些函数，并用弧度制改写第五章的法则。

## 将数轴缠绕

取一条竖直线$x = 1$，它在$A = (1, 0)$处与单位圆相切。在这条线上放一条数轴，使 0 位于$A$处。把这条线绕圆周缠绕，就像丝线绕在线轴上一样，如@fig:rad-wrap所示。正半轴按逆时针方向绕，负半轴按顺时针方向绕。数$t$落在点$P(t)$，它沿圆周距离$A$的弧长是$|t|$。由@def:rad-radian可知，这就是以$t$为弧度数的角所对应的点。

::: figure fig:rad-wrap {fig=s19-rad-wrap width=0.45}
数轴$x = 1$缠绕在单位圆上。数字1、2和3分别落在第一、第二和第二象限。数字$-1$落在第四象限。
:::

这个圆的周长是 $2\pi \approx 6.28$。因此，数 $t$ 和 $t + 2\pi$ 落在同一个点上。数 3 落在 $(-1, 0)$ 稍前一点的位置，而该位置就是 $\pi \approx 3.14$ 所表示的点。

::: definition def:rad-trig (三角函数)
对于每一个实数$t$，设$P(t)$为单位圆上对应弧度角$t$的点。其坐标为$\cos t$和$\sin t$：
$$ P(t) = (\cos t, \sin t) . $$
当$\cos t \ne 0$时，设$\tan t = \frac{\sin t}{\cos t}$。正弦、余弦和正切作为实数的函数，称为**三角函数**。
:::

正弦和余弦对每一个实数都有定义。余弦恰好在点$(0, 1)$和$(0, -1)$处为 0，即在$t = \frac{\pi}{2} + k\pi$处等于 0，其中$k$为整数。因此，正切函数的定义域是所有实数除去$\frac{\pi}{2} + k\pi$。由@prop:uci-bounds可知，正弦和余弦的取值在$-1$到 1 之间。

::: example ex:rad-values (精确值)
（a）$\frac{5\pi}{6}$等于$150^\circ$，其参考角为$\frac{\pi}{6}$，位于第二象限。因此$\sin\frac{5\pi}{6} = \frac12$且$\cos\frac{5\pi}{6} = -\frac{\sqrt3}{2}$。

（b）$-\frac{\pi}{4}$位于第四象限，因此$\cos\left(-\frac{\pi}{4}\right) = \frac{\sqrt2}{2}$且$\tan\left(-\frac{\pi}{4}\right) = -1$。

（c）$7\pi = \pi + 3 \cdot 2\pi$，所以$P(7\pi) = P(\pi) = (-1, 0)$。然后$\sin 7\pi = 0$，$\cos 7\pi = -1$和$\tan 7\pi = 0$。
:::

## 弧度制的规则

以弧度计，一圈是$2\pi$，半圈是$\pi$，四分之一圈是$\frac{\pi}{2}$。使用这些数值，第五章的规则如下所述。

::: proposition prop:rad-repeat (重复)
对每一个实数$t$和每一个整数$k$，
$$ \sin(t + 2k\pi) = \sin t, \qquad \cos(t + 2k\pi) = \cos t , $$
以及$\tan(t + k\pi) = \tan t$，其中$\tan t$有定义。
:::

::: proof
角$t$和$t + 2k\pi$相差$k$个整周。所以它们是终边相同的角，在单位圆上对应同一点。对于正切，利用@thm:uci-symmetry中关于$180^\circ + \theta$的法则，可得$\tan(t + \pi) = \tan t$。把它向前或向后使用$|k|$次。
:::

::: proposition prop:rad-symmetry (弧度制中的对称性)
对每一个实数 $t$：

（a）$\sin(-t) = -\sin t$和$\cos(-t) = \cos t$；

（b）$\sin(\pi - t) = \sin t$和$\cos(\pi - t) = -\cos t$；

（c）$\sin(\pi + t) = -\sin t$和$\cos(\pi + t) = -\cos t$；

（d）$\sin\left(\frac{\pi}{2} - t\right) = \cos t$和$\cos\left(\frac{\pi}{2} - t\right) = \sin t$；

（e）$\sin\left(t + \frac{\pi}{2}\right) = \cos t$和$\cos\left(t + \frac{\pi}{2}\right) = -\sin t$。
:::

::: proof
规则（a）到（d）是@thm:uci-symmetry中的规则，规则（e）是@prop:uci-quarter，其中$180^\circ = \pi$和$90^\circ = \frac{\pi}{2}$。
:::

规则（a）指出正弦是奇函数（@def:eo-odd），余弦是偶函数（@def:eo-even）。它们的定义域，即所有实数的集合，具有对称性。第七章通过图形展示了这些事实。

::: proposition prop:rad-turn (一个转动使点沿着圆周移动)
绕点$O$旋转角度$\varphi$，将点$P(t)$变换到点$P(t + \varphi)$，对所有实数$t$和$\varphi$成立。
:::

::: proof
点$P(t)$是点从$A = (1, 0)$出发，转过$t$后停下的位置。转过$\varphi$的旋转把$A$转到$P(\varphi)$。把两个旋转依次进行：先转$\varphi$，再转$t$。从$A$出发的点先到达$P(\varphi)$，然后沿圆周再走距离$t$，正负由$t$决定。总共走过的有向距离是$\varphi + t$，所以它停在$P(t + \varphi)$。绕同一个中心的旋转可以交换次序，所以两个旋转的先后顺序无关紧要。
:::

## 用计算器求值

在弧度模式下，计算器给出$\sin 1 \approx 0.841$和$\cos 1 \approx 0.540$。角度1位于第一象限，因为$0 < 1 < \frac{\pi}{2} \approx 1.571$，所以两个值都为正。使用计算器之前，先确定所在象限。它会告诉你符号情况。

::: example ex:rad-order (哪个最大？)
不用计算器，把$\sin 1$、$\sin 2$和$\sin 3$按大小排列。

由规则（b），$\sin 2 = \sin(\pi - 2)$且$\sin 3 = \sin(\pi - 3)$，其中$\pi - 2 \approx 1.14$和$\pi - 3 \approx 0.14$。三个数 0.14、1 和 1.14 都在 0 和$\frac{\pi}{2}$之间。在这个区间上，正弦函数递增，依据是@prop:rtt-increasing。所以$\sin 3 < \sin 1 < \sin 2$。计算器给出$0.141 < 0.841 < 0.909$。
:::

::: pitfall pit:rad-pi-180 ($\pi$不是180)
角$\pi$是一个半圈，而半圈是$180^\circ$。但数$\pi$约等于 3.14，不是 180。所以$\sin\pi = \sin 180^\circ = 0$，但$\sin 180$，即 180 弧度的正弦，约等于$-0.801$。只有带度号的“$\pi = 180^\circ$”才能这样写。
:::

::: check chk:rad-real
1. 求精确值：$\sin\frac{4\pi}{3}$, $\cos\frac{7\pi}{4}$, $\tan\left(-\frac{\pi}{6}\right)$, $\cos 5\pi$。
2. $P(4)$位于哪个象限？给出$\sin 4$、$\cos 4$和$\tan 4$的符号。
3. 化简$\sin(t + 4\pi) + \sin(-t)$和$\cos(\pi - t) + \cos t$。
:::

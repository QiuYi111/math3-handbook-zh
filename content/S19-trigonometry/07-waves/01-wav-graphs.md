---
title: 正弦函数和余弦函数的图像
---

本节绘制正弦和余弦的图像，并证明图像所显示的性质：波形周期性重复，而且取遍从$-1$到1的每个值。

## 从圆到图像

数$t$给出单位圆上的点$P(t) = (\cos t, \sin t)$。当$t$从0增加到$2\pi$时，该点沿圆周逆时针方向从$(1, 0)$出发，绕行一圈。其高度$\sin t$从0上升到1在$t = \frac{\pi}{2}$处，经由0下降至$t = \pi$处，到达$-1$在$t = \frac{3\pi}{2}$处，再回到0在$t = 2\pi$处。为了绘制函数$y = \sin x$的图像，我们将圆“展开”：将弧长$t$放在$x$轴上，保持高度，如@fig:wav-unwrap所示。

::: figure fig:wav-unwrap {fig=s19-wav-unwrap width=0.95}
单位圆上的点$P(t)$与图形上的点$(t, \sin t)$位于同一高度。
:::

第2章的精确值给出了图像上的若干点。以弧度制表示：

| $x$ | 0 | $\frac{\pi}{6}$ | $\frac{\pi}{4}$ | $\frac{\pi}{3}$ | $\frac{\pi}{2}$ | $\frac{2\pi}{3}$ | $\frac{3\pi}{4}$ | $\frac{5\pi}{6}$ | $\pi$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\sin x$ | 0 | 0.5 | 0.71 | 0.87 | 1 | 0.87 | 0.71 | 0.5 | 0 |
| $\cos x$ | 1 | 0.87 | 0.71 | 0.5 | 0 | $-0.5$ | $-0.71$ | $-0.87$ | $-1$ |

当$\pi < x < 2\pi$时，由@prop:rad-symmetry的规则$\sin(\pi + t) = -\sin t$，正弦的值相同，符号相反。由@prop:rad-repeat可知，这些值每隔$2\pi$向右、向左重复。@fig:wav-sine给出了$-2\pi \le x \le 2\pi$的图像。

::: figure fig:wav-sine {fig=s19-wav-sine width=0.95}
$y = \sin x$的图像。它每隔长度为$2\pi$的区间重复一次。
:::

## 周期函数

::: definition def:wav-periodic (周期函数)
设$f$是函数，$p > 0$是数。假设对$f$定义域中的每个$x$，数$x + p$和$x - p$也都在定义域中，且$f(x + p) = f(x)$成立。那么$f$是**周期函数**，$p$是$f$的一个周期。如果$f$有最小正周期，就称它为$f$的**周期**。
:::

如果$p$是$f$的一个周期，那么$f(x + 2p) = f(x + p) = f(x)$。所以$2p$、$3p$以及$p$的任意整数倍也都是周期。因此周期函数有许多周期，"周期"指的是最小的那个周期。常数函数是周期函数，它的每个正的$p > 0$都是周期。它没有最小正周期，所以按我们的定义，它没有周期。

::: theorem thm:wav-period (正弦与余弦的周期)
正弦和余弦都是周期函数，$2\pi$是它们的周期。
:::

::: proof
由@prop:rad-repeat可知，$2\pi$是这两个函数的周期。设$p > 0$是正弦的一个周期，则$\sin\left(\frac{\pi}{2} + p\right) = \sin\frac{\pi}{2} = 1$。单位圆上高度为1的点只有$(0, 1)$。所以$P\left(\frac{\pi}{2} + p\right) = P\left(\frac{\pi}{2}\right)$，两个角终边相同。由@prop:uci-coterminal（用弧度制），得$p = 2k\pi$，其中$k$为整数。由$p > 0$得$k \ge 1$，所以$p \ge 2\pi$。

对于余弦，设$p > 0$是它的周期。则$\cos p = \cos 0 = 1$。单位圆上满足$x = 1$的点只有$(1, 0)$，所以$P(p) = P(0)$，同样得到$p = 2k\pi$，其中$k \ge 1$。
:::

## 值、零点与最大值

::: proposition prop:wav-range (正弦和余弦取遍从$-1$到1之间的每个值)
对每个满足$-1 \le c \le 1$的数$c$，存在数$t$满足$-\frac{\pi}{2} \le t \le \frac{\pi}{2}$和$\sin t = c$，也存在数$s$满足$0 \le s \le \pi$和$\cos s = c$。
:::

::: proof
设 $Q = \left(\sqrt{1 - c^2}, c\right)$。由距离公式，$OQ = \sqrt{1 - c^2 + c^2} = 1$，所以 $Q$ 在单位圆上。它的横坐标非负，所以 $Q$ 在圆的右半部分上，从 $(0, -1)$ 到 $(0, 1)$。从 $(1, 0)$ 到 $Q$ 的弧长不超过 $\frac{\pi}{2}$。当 $c \ge 0$ 时逆时针走，当 $c < 0$ 时顺时针走。这就得到数 $t$，满足 $|t| \le \frac{\pi}{2}$ 和 $P(t) = Q$，所以 $\sin t = c$。对于余弦，取上半圆上的点 $\left(c, \sqrt{1 - c^2}\right)$，它是某个满足 $0 \le s \le \pi$ 的 $s$ 对应的 $P(s)$。
:::

根据@prop:uci-bounds，函数值始终不会超出$[-1, 1]$。所以正弦函数的值域是区间$[-1, 1]$，余弦函数的值域也是如此。

::: proposition prop:wav-zeros (零点与最值)
设$k$为任意整数。

（a）$\sin x = 0$当且仅当$x = k\pi$，且$\cos x = 0$当且仅当$x = \frac{\pi}{2} + k\pi$。

（b）$\sin x = 1$当且仅当$x = \frac{\pi}{2} + 2k\pi$，且$\sin x = -1$当且仅当$x = -\frac{\pi}{2} + 2k\pi$。

（c）$\cos x = 1$当且仅当$x = 2k\pi$，且$\cos x = -1$当且仅当$x = \pi + 2k\pi$。
:::

::: proof
(a) $\sin x = 0$ 当且仅当 $P(x)$ 在 $x$ 轴上，因此 $P(x) = (1, 0)$ 或 $P(x) = (-1, 0)$。这些是角 $2k\pi$ 和 $\pi + 2k\pi$ 对应的点，合起来就是 $\pi$ 的所有整数倍。余弦在角 $\frac{\pi}{2} + 2k\pi$ 和 $-\frac{\pi}{2} + 2k\pi$ 对应的点 $(0, \pm 1)$ 处为 0，合起来这些角就是 $\frac{\pi}{2} + k\pi$。(b) 和 (c) 中的四个点 $(0, 1)$、$(0, -1)$、$(1, 0)$ 和 $(-1, 0)$，各自连同与它们终边相同的角。
:::

## 正弦递增的区间

::: proposition prop:wav-increasing (正弦从$-\frac{\pi}{2}$递增到$\frac{\pi}{2}$)
如果 $-\frac{\pi}{2} \le a < b \le \frac{\pi}{2}$，那么 $\sin a < \sin b$。
:::

::: proof
先设 $0 \le a < b \le \frac{\pi}{2}$。若 $0 < a$ 且 $b < \frac{\pi}{2}$，则两者都是锐角，由 @prop:rtt-increasing 得 $\sin a < \sin b$。若 $a = 0$，则 $\sin a = 0 < \sin b$，因为 $P(b)$ 在 $x$ 轴上方。若 $b = \frac{\pi}{2}$，则由 @prop:wav-zeros 得 $\sin b = 1$，从而 $\sin a < 1$。所以正弦在 $\left[0, \frac{\pi}{2}\right]$ 上递增。

现在设 $-\frac{\pi}{2} \le a < b \le 0$。则 $0 \le -b < -a \le \frac{\pi}{2}$，所以 $\sin(-b) < \sin(-a)$。由 @prop:rad-symmetry，正弦是奇函数，所以 $-\sin b < -\sin a$，从而 $\sin a < \sin b$。最后，若 $a < 0 < b$，则 $\sin a < 0 < \sin b$。
:::

由规则$\sin(\pi - x) = \sin x$，在$\left[\frac{\pi}{2}, \frac{3\pi}{2}\right]$上的图像与在$\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$上的图像关于直线$x = \frac{\pi}{2}$对称。所以正弦在这里从1递减到$-1$。在一个周期内，正弦用半个周期上升，用半个周期下降。

## 余弦函数的图像

由@prop:rad-symmetry的规则(e)，$\cos x = \sin\left(x + \frac{\pi}{2}\right)$对每个$x$成立。这就是$\sin(x - h)$，其中$h = -\frac{\pi}{2}$。由@thm:tr-horizontal，余弦的图像是正弦的图像向左平移$\frac{\pi}{2}$得到的，如@fig:wav-cosine所示。所以两个图像形状相同。对正弦证明的结论都适用于余弦：余弦在$[0, \pi]$上从1递减到$-1$，在$[\pi, 2\pi]$上递增。

::: figure fig:wav-cosine {fig=s19-wav-cosine width=0.95}
$y = \cos x$的图像（实线）是$y = \sin x$的图像（虚线）向左移动$\frac{\pi}{2}$得到的。
:::

正弦是奇函数，余弦是偶函数。因此由@thm:eo-odd-graph可知正弦函数的图像关于原点对称，由@thm:eo-even-graph可知余弦函数的图像关于$y$轴对称。

::: example ex:wav-compare (不用计算器比较大小)
$\sin 1$和$\sin 1.5$哪个更大？$\cos 2$和$\cos 3$哪个更大？

1 和 1.5 都在$\left[0, \frac{\pi}{2}\right]$内，而正弦在这个区间上递增。所以$\sin 1 < \sin 1.5$。2 和 3 都在$[0, \pi]$内，而余弦在这个区间上递减。所以$\cos 2 > \cos 3$。计算器给出$0.841 < 0.997$和$-0.416 > -0.990$。
:::

::: pitfall pit:wav-degrees (轴上的度数)
你可以用$x$（以度为单位的 x）来画$y = \sin x$，这种波浪形的周期是$360$。但这样一来，$x$ 轴上 1 个单位是$\frac{1}{360}$ 圈，图形又扁又长。用弧度时，图像在原点的斜率是 1，正如@thm:rad-squeeze所提示的。在本书中，三角函数的$x$ 轴除非标有符号$^\circ$，否则都用弧度。
:::

::: check chk:wav-graphs
1. 求所有满足$x$的$\sin x = 0$与$0 \le x \le 4\pi$，以及所有满足$x$的$\cos x = -1$与$-2\pi \le x \le 2\pi$。
2. 在哪些$[0, 2\pi]$区间内余弦函数递增？它在哪些区间为正？
3. $\frac{\pi}{2}$是正弦函数的一个周期吗？请用一个$x$的值说明理由。
:::

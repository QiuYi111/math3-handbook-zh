---
title: 中线与相位移动
---

轮子的波浪绕着直线$h = 12$摆动，而不是绕着轴心。潮汐的波浪可能在凌晨3点开始上涨，而不是在午夜。要描述这类波浪，我们把函数$y = A\sin Bx$的图像向上或向下、向左或向右移动。

## 正弦波

::: definition def:wav-sinusoid (正弦曲线、中线与相位移动)
设$A \ne 0$、$B > 0$、$h$和$D$都是数。形如
$$ f(x) = A\sin\big(B(x - h)\big) + D $$
是一个**正弦曲线**。直线$y = D$是它的**中线**，数字$h$是$f$的**相位移动**。
:::

正弦曲线是函数$y = A\sin Bx$向右移动$h$，再向上移动$D$，移动距离为@thm:tr-combined。当$h < 0$时，移动方向为向左；当$D < 0$时，移动方向为向下。这些移动不会改变波的形状，因此不会改变周期或振幅。

::: theorem thm:wav-sinusoid (正弦曲线的组成部分)
设 $f(x) = A\sin\big(B(x - h)\big) + D$，并设 $A \ne 0$ 和 $B > 0$。则：

（a）$f$以周期$\frac{2\pi}{B}$为周期；

(b) $f$的最大值是$D + |A|$，最小值是$D - |A|$，所以振幅是$|A|$；

（c）中线$y = D$位于最大值与最小值之间的一半处；

（d）若$A > 0$，图像在$x = h$处向上穿过中线，一个完整波形从$h$延伸到$h + \frac{2\pi}{B}$。
:::

::: proof
设 $g(x) = A\sin Bx$，因此 $f(x) = g(x - h) + D$。对于（a），一个数 $p > 0$ 是 $f$ 的周期，当且仅当 $g(x - h + p) = g(x - h)$ 对每一个 $x$ 成立。当 $x - h$ 遍历所有实数时，这说明 $p$ 是 $g$ 的周期。所以 $f$ 和 $g$ 的周期相同，而 @thm:wav-stretch 给出了最小的一个。

对于（b），$g$的值填满$[-|A|, |A|]$，方式为@thm:wav-stretch。加上$D$会使每一个值上升$D$。部分（c）如下：$\frac{(D + |A|) + (D - |A|)}{2} = D$。对于（d），$f(h) = A\sin 0 + D = D$。对于$h < x < h + \frac{\pi}{B}$，数字$B(x - h)$位于0和$\pi$之间。因此$\sin B(x - h) > 0$，当$A > 0$时，$f(x) > D$。图像在$h$处位于中线，并在$h$右侧高于中线。
:::

相位移动不唯一。数值$h$和$h + \frac{2\pi}{B}$给出同一个函数，因为$\sin$的周期是$2\pi$。通常我们选$|h|$最小的相位移动。

余弦波也是一种正弦波。由@prop:rad-symmetry(e)、$\cos u = \sin\left(u + \frac{\pi}{2}\right)$，所以
$$ A\cos\big(B(x - h)\big) + D = A\sin\left(B\left(x - h + \frac{\pi}{2B}\right)\right) + D . $$
这个正弦曲线的相位移动是$h - \frac{\pi}{2B}$。在实际应用中，我们用正弦函数或余弦函数来写波形，哪个使$h$更简单就用哪个。

::: example ex:wav-shift (阅读正弦波)
画出$y = 3\sin\left(2x - \frac{\pi}{3}\right) + 1$。

把括号中的因子2提出来：$2x - \frac{\pi}{3} = 2\left(x - \frac{\pi}{6}\right)$。所以$A = 3$，$B = 2$，$h = \frac{\pi}{6}$，$D = 1$。周期是$\pi$，振幅为3，中线是$y = 1$，最大值是4，最小值是$-2$。波形从$x = \frac{\pi}{6}$处的中线开始向上。四分之一周期后，在$x = \frac{\pi}{6} + \frac{\pi}{4} = \frac{5\pi}{12}$处达到4。@fig:wav-shift显示了这个图像。
:::

::: figure fig:wav-shift {fig=s19-wav-shift width=0.6}
$y = 3\sin\big(2\left(x - \frac{\pi}{6}\right)\big) + 1$的图像，中线$y = 1$用虚线表示，振幅3已标出。图中圆点表示两个波的起点，分别在$\frac{\pi}{6}$和$\frac{7\pi}{6}$。
:::

::: pitfall pit:wav-phase (先提出公因式)
$y = \sin\left(2x - \frac{\pi}{3}\right)$的图像不是把$y = \sin 2x$的图像向右平移$\frac{\pi}{3}$得到的。实际平移了$\frac{\pi}{6}$，因为$\sin\left(2x - \frac{\pi}{3}\right) = \sin\big(2\left(x - \frac{\pi}{6}\right)\big)$。一般地，$\sin(Bx - c)$的相移是$\frac{c}{B}$。在一个点上检验一下：波的起点满足$Bx - c = 0$。
:::

## 由图像求公式

假设一个波形具有正弦函数的形状，并且我们能从它的图像上读出最大值$M$、最小值$m$和周期$T$。那么，形如$y = A\sin\big(B(x - h)\big) + D$的公式（其中$A > 0$）可以按四个步骤求出。

1. 振幅是$A = \frac{M - m}{2}$。
2. 中线是$y = D$，其中$D = \frac{M + m}{2}$。
3. 周期给出$B = \frac{2\pi}{T}$。
4. 对于$h$，取图像穿过中线且向上穿过的点。它在最高点之前四分之一周期处。

::: example ex:wav-from-graph (由两个点求波)
一个正弦形状的波在$(1, 5)$处达到最高点，下一个最低点在$(4, -1)$。求一个公式。

振幅是$A = \frac{5 - (-1)}{2} = 3$，中线是$D = \frac{5 + (-1)}{2} = 2$。从最高点到下一个最低点是半个周期，所以$T = 2 \cdot 3 = 6$，$B = \frac{2\pi}{6} = \frac{\pi}{3}$。波在到达最高点前四分之一周期处穿过中线并向上，该点在$h = 1 - \frac{6}{4} = -\frac12$。所以
$$ y = 3\sin\left(\frac{\pi}{3}\left(x + \frac12\right)\right) + 2 . $$
检验：在$x = 1$处，括号里的值为$\frac{\pi}{3} \cdot \frac32 = \frac{\pi}{2}$，$y = 3 + 2 = 5$。在$x = 4$处，括号里的值为$\frac{3\pi}{2}$，$y = -3 + 2 = -1$。用余弦写公式更短，即$y = 3\cos\left(\frac{\pi}{3}(x - 1)\right) + 2$，因为余弦从最高点开始。
:::

::: check chk:wav-shift
1. 求$y = 2\sin\left(3x + \frac{\pi}{2}\right) - 4$的振幅、周期、中线和一个相移。
2. $y = 5 - 3\cos 2x$的最大值和最小值是多少？
3. 一个波在$(0, 1)$处达到最低点，在$(5, 9)$处达到下一个最高点。用余弦函数写出一个公式。
:::

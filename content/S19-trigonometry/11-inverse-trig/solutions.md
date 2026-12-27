---
title: 答案与解法
---

## 自我检查

::: answer chk:atr-arcsine
1. $\arcsin\frac{\sqrt3}{2} = \frac{\pi}{3}$，$\arcsin\left(-\frac12\right) = -\frac{\pi}{6}$和$\arcsin(-1) = -\frac{\pi}{2}$。
2. $\sin(\arcsin 0.3) = 0.3$。接下来，$\sin\frac{2\pi}{3} = \frac{\sqrt3}{2}$，所以$\arcsin\left(\sin\frac{2\pi}{3}\right) = \frac{\pi}{3}$。
3. $\arcsin 0.25 \approx 14.48^\circ \approx 0.2527$.
:::

::: answer chk:atr-arccos-arctan
1. $\arccos\left(-\frac12\right) = \frac{2\pi}{3}$，$\arccos\frac{\sqrt2}{2} = \frac{\pi}{4}$和$\arctan(-1) = -\frac{\pi}{4}$。
2. 反余弦的值永远不会是负数。因为$\cos\left(-\frac{\pi}{3}\right) = \frac12$，所以值是$\arccos\frac12 = \frac{\pi}{3}$。
3. 最大的角$C$对着边7。于是$\cos C = \frac{16 + 25 - 49}{2 \cdot 4 \cdot 5} = -0.2$，并且$C = \arccos(-0.2) \approx 101.54^\circ$。
:::

::: answer chk:atr-rules
1. $\frac{\pi}{2}$，根据@thm:atr-complement。
2. 设 $a = \arccos\frac{5}{13}$。则 $\sin a = \frac{12}{13}$ 和 $\tan a = \frac{12}{5}$。接下来，$\cos\left(\arctan\frac34\right) = \frac{1}{\sqrt{1 + 9/16}} = \frac45$。
3. 设$a = \arctan x$。则$\cos 2a = 2\cos^2 a - 1 = \frac{2}{1 + x^2} - 1 = \frac{1 - x^2}{1 + x^2}$。
:::

::: answer chk:atr-sums
1. $\frac14 \cdot \frac35 = \frac{3}{20} < 1$，且$\frac{1/4 + 3/5}{1 - 3/20} = \frac{17/20}{17/20} = 1$。所以和是$\arctan 1 = \frac{\pi}{4}$。
2. $\frac{1/2 + 1/4}{1 - 1/8} = \frac{3/4}{7/8} = \frac67$，所以和是 $\arctan\frac67$。
3. 不对，因为$(-2)(-3) = 6 > 1$。反正切是奇函数，所以和是$-(\arctan 2 + \arctan 3) = -\frac{3\pi}{4}$。
:::

## 练习题

::: solution exr:atr-values
(a) $\frac{\pi}{4}$ (b) $\frac{3\pi}{4}$ (c) $\frac{\pi}{6}$ (d) $-\frac{\pi}{3}$ (e) $\pi$ (f) $0$
:::

::: solution exr:atr-calculator
（a）$\arcsin 0.3 \approx 0.3047 \approx 17.46^\circ$、$\arccos(-0.8) \approx 2.4981 \approx 143.13^\circ$和$\arctan 4 \approx 1.3258 \approx 75.96^\circ$。

（b）$x \approx 17.46^\circ$和$x \approx 180^\circ - 17.46^\circ = 162.54^\circ$。计算器只给出第一个。
:::

::: solution exr:atr-domain
(a) 不对，因为$1.2 > 1$。(b) 不对，因为$\sqrt2 > 1$。(c) 对，因为$\frac{\pi}{4} \approx 0.785$在$[-1, 1]$中。(d) 对，反正切对每个实数都有定义。
:::

::: solution exr:atr-cancel
(a) $0.4$ (b) $\frac{\pi}{7}$ (c) $\frac{\pi}{7}$，因为 $\sin\frac{6\pi}{7} = \sin\frac{\pi}{7}$ (d) $\frac{\pi}{3}$ (e) $-\frac{\pi}{4}$，因为 $\tan\frac{3\pi}{4} = -1$
:::

::: solution exr:atr-compose
(a) $\frac{12}{13}$ (b) $\cos\left(\arcsin\frac35\right) = \frac45$，所以正切是$\frac34$。(c) $\frac{1}{\sqrt5}$ (d) $\frac{-3/4}{\sqrt{1 + 9/16}} = -\frac35$
:::

::: solution exr:atr-ramp
(a) $\arctan\frac{1}{12} \approx 4.76^\circ$. (b) $\arctan 0.08 \approx 4.57^\circ$. (c) 角的余弦是 $\frac{1.5}{4} = 0.375$，所以该角是 $\arccos 0.375 \approx 67.98^\circ$。
:::

::: solution exr:atr-reciprocal-pair
设$x > 0$，并设$a = \arctan x$，所以$0 < a < \frac{\pi}{2}$。那么$0 < \frac{\pi}{2} - a < \frac{\pi}{2}$，并且
$$ \tan\left(\frac{\pi}{2} - a\right) = \frac{\cos a}{\sin a} = \frac{1}{\tan a} = \frac1x . $$
所以$\frac{\pi}{2} - a = \arctan\frac1x$。对于$x < 0$，把上面用到$-x > 0$上，并利用反正切是奇函数：$\arctan x + \arctan\frac1x = -\left(\arctan(-x) + \arctan\frac{1}{-x}\right) = -\frac{\pi}{2}$。
:::

::: solution exr:atr-double
（a）设$a = \arcsin x$。则$\cos 2a = 1 - 2\sin^2 a = 1 - 2x^2$。

(b) 设$a = \arctan x$。由@prop:atr-compositions，得$\sin 2a = 2\sin a\cos a = 2 \cdot \frac{x}{\sqrt{1 + x^2}} \cdot \frac{1}{\sqrt{1 + x^2}} = \frac{2x}{1 + x^2}$。

（c）由@eq:dha-tan-double，得$\tan 2a = \frac{2/3}{1 - 1/9} = \frac34$。
:::

::: solution exr:atr-two-sums
因为$\frac12 \cdot \frac15 < 1$，$\arctan\frac12 + \arctan\frac15 = \arctan\frac{7/10}{9/10} = \arctan\frac79$。那么$\frac79 \cdot \frac18 < 1$和$\arctan\frac79 + \arctan\frac18 = \arctan\frac{65/72}{65/72} = \arctan 1 = \frac{\pi}{4}$。
:::

::: solution exr:atr-graph-sketch
(a) 将反正弦的图像沿$x$轴拉伸为原来的2倍。定义域为$[-2, 2]$，值域为$\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$。

(b) 定义域为$[-1, 1]$，值域为$\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$。由@thm:atr-complement，$\arccos x - \frac{\pi}{2} = -\arcsin x$，所以这个图像是反正弦的图像关于$x$轴的对称图像。

(c) 将反正切的图像沿$y$轴拉伸为原来的2倍。定义域为$\mathbb{R}$，值域为$(-\pi, \pi)$，渐近线为$y = \pm\pi$。
:::

::: solution exr:atr-solve
(a) $x = \sin\frac{\pi}{3} = \frac{\sqrt3}{2}$。(b) $2x - 1 = \cos\frac{\pi}{3} = \frac12$，所以$x = \frac34$。(c) $x = \tan 1.5 \approx 14.10$；这是允许的，因为$1.5 < \frac{\pi}{2}$。(d) 无解，因为$2 > \frac{\pi}{2}$，而反正切的值都小于$\frac{\pi}{2}$。(e) 无解，理由相同。
:::

::: solution exr:atr-sin-sin
(a) 对$\frac{\pi}{2} \le x \le \frac{3\pi}{2}$，有$-\frac{\pi}{2} \le \pi - x \le \frac{\pi}{2}$，且$\sin(\pi - x) = \sin x$。所以$\pi - x$是$\sin x$的反正弦。

(b) 图像沿$y = x$从$\left(-\frac{\pi}{2}, -\frac{\pi}{2}\right)$上升到$\left(\frac{\pi}{2}, \frac{\pi}{2}\right)$，沿$y = \pi - x$下降到$\left(\frac{3\pi}{2}, -\frac{\pi}{2}\right)$，再沿$y = x - 2\pi$上升。它是由线段组成的折线，周期为$2\pi$。

(c) 图像是$y = x$在$-1 \le x \le 1$上的线段。它在$[-1, 1]$之外没有定义。
:::

::: solution exr:atr-arccos-arctan
设$0 < x \le 1$，并设$a = \arccos x$，所以$0 \le a < \frac{\pi}{2}$。由@prop:atr-compositions，$\tan a = \frac{\sqrt{1 - x^2}}{x}$，又因为$a$在$\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$中，所以$a$是这个数的反正切。

当$-1 \le x < 0$时，角$a$在$\left(\frac{\pi}{2}, \pi\right]$中。那么$a - \pi$在$\left(-\frac{\pi}{2}, 0\right]$中，且正切相同。所以$\arccos x = \pi + \arctan\frac{\sqrt{1 - x^2}}{x}$。
:::

::: solution exr:atr-inclination
斜率1：$\frac{\pi}{4} = 45^\circ$。斜率$-1$：$\pi - \frac{\pi}{4} = \frac{3\pi}{4} = 135^\circ$。斜率$\sqrt3$：$\frac{\pi}{3} = 60^\circ$。斜率$-2$：$\pi + \arctan(-2) \approx 2.0344 \approx 116.57^\circ$。
:::

::: hint exr:atr-three-squares-again
在(a)中，先加$\arctan\frac12$和$\arctan\frac13$。在(b)中，写出$\arctan 2 = \frac{\pi}{2} - \arctan\frac12$。
:::

::: solution exr:atr-three-squares-again
（a）由@ex:atr-grid，得$\arctan\frac12 + \arctan\frac13 = \frac{\pi}{4} = \arctan 1$。因此三者的和为$\frac{\pi}{2}$。

（b）由@eq:atr-reciprocal、$\arctan 1 = \frac{\pi}{2} - \arctan 1$、$\arctan 2 = \frac{\pi}{2} - \arctan\frac12$和$\arctan 3 = \frac{\pi}{2} - \arctan\frac13$，得。将三个规则相加，并利用（a）：和为$\frac{3\pi}{2} - \frac{\pi}{2} = \pi$。
:::

::: hint exr:atr-half-seventh
先将$2\arctan\frac12 = \arctan\frac12 + \arctan\frac12$表示成一个反正切值。
:::

::: solution exr:atr-half-seventh
因为$\frac12 \cdot \frac12 < 1$，$2\arctan\frac12 = \arctan\frac{1}{1 - 1/4} = \arctan\frac43$。接下来，$\frac43 \cdot \left(-\frac17\right) < 1$，且反正切是奇函数，所以
$$ \arctan\frac43 - \arctan\frac17 = \arctan\frac{4/3 - 1/7}{1 + 4/21} = \arctan\frac{25/21}{25/21} = \arctan 1 = \frac{\pi}{4} . $$
:::

::: hint exr:atr-one-seventh
由@exr:atr-double，$2\arctan\frac13 = \arctan\frac34$。
:::

::: solution exr:atr-one-seventh
由@thm:atr-arctan-sum，取$\frac13 \cdot \frac13 < 1$，得$2\arctan\frac13 = \arctan\frac{2/3}{8/9} = \arctan\frac34$。然后$\frac34 \cdot \frac17 < 1$，并且
$$ \arctan\frac34 + \arctan\frac17 = \arctan\frac{3/4 + 1/7}{1 - 3/28} = \arctan\frac{25/28}{25/28} = \frac{\pi}{4} . $$
:::

::: hint exr:atr-arcsin-sum
设 $a = \arcsin\frac35$ 和 $b = \arcsin\frac{5}{13}$。求 $\sin(a + b)$ 和 $\cos(a + b)$。
:::

::: solution exr:atr-arcsin-sum
两个角都是锐角，有$\cos a = \frac45$和$\cos b = \frac{12}{13}$。由和角公式，
$$ \sin(a + b) = \frac35 \cdot \frac{12}{13} + \frac45 \cdot \frac{5}{13} = \frac{56}{65} , \qquad \cos(a + b) = \frac45 \cdot \frac{12}{13} - \frac35 \cdot \frac{5}{13} = \frac{33}{65} . $$
角$a + b$位于$(0, \pi)$，其余弦为正，因此它位于$\left(0, \frac{\pi}{2}\right)$。所以$a + b$是$\frac{56}{65}$的反正弦。
:::

::: hint exr:atr-arctan-sum-cases
依照@thm:atr-arctan-sum的证明，求$\cos(a + b)$的符号。
:::

::: solution exr:atr-arctan-sum-cases
设$a = \arctan x$和$b = \arctan y$。两者都在$\left(0, \frac{\pi}{2}\right)$中，因此$0 < a + b < \pi$。如定理的证明一样，$\cos(a + b) = \cos a \cos b\,(1 - xy)$。

（a）如果$xy = 1$，那么$\cos(a + b) = 0$，所以$a + b = \frac{\pi}{2}$。

（b）如果$xy > 1$，那么$\cos(a + b) < 0$，所以$\frac{\pi}{2} < a + b < \pi$。角$a + b - \pi$位于$\left(-\frac{\pi}{2}, 0\right)$，且正切值为$\frac{x + y}{1 - xy}$。所以$a + b - \pi = \arctan\frac{x + y}{1 - xy}$。

(c) $\arctan 2 + \arctan 3 = \pi + \arctan(-1) = \frac{3\pi}{4}$.
:::

::: hint exr:atr-telescoping
在（a）中，使用@thm:atr-arctan-sum以及$x = \frac1n$和$y = -\frac{1}{n + 1}$。在（b）中，将每一项写成差的形式。
:::

::: solution exr:atr-telescoping
（a）此处 $xy = -\frac{1}{n(n + 1)} < 1$，以及
$$ \frac{\frac1n - \frac{1}{n + 1}}{1 + \frac{1}{n(n + 1)}} = \frac{\frac{1}{n(n + 1)}}{\frac{n(n + 1) + 1}{n(n + 1)}} = \frac{1}{n^2 + n + 1} . $$
（b）这些项是$n = 1, 2, \ldots, N$时的值。由（a），和为
$$ \left(\arctan 1 - \arctan\frac12\right) + \left(\arctan\frac12 - \arctan\frac13\right) + \cdots + \left(\arctan\frac1N - \arctan\frac{1}{N + 1}\right) . $$
中间项全部抵消，和为$\frac{\pi}{4} - \arctan\frac{1}{N + 1}$。

当$N$变得很大时，$\frac{1}{N + 1}$接近 0，其反正切也接近 0。和接近$\frac{\pi}{4}$。
:::

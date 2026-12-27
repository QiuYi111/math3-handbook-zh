---
title: 答案与解法
---

## 自我检测

::: answer chk:wav-graphs
1. $\sin x = 0$等于$x = 0, \pi, 2\pi, 3\pi, 4\pi$。$\cos x = -1$等于$x = -\pi$和$x = \pi$。
2. 在$[0, 2\pi]$上，余弦函数在$[\pi, 2\pi]$上递增。它在$0 \le x < \frac{\pi}{2}$和$\frac{3\pi}{2} < x \le 2\pi$上为正。
3. 不对。$x = \frac{\pi}{2}$，$\sin\left(\frac{\pi}{2} + \frac{\pi}{2}\right) = \sin\pi = 0$，但$\sin\frac{\pi}{2} = 1$。
:::

::: answer chk:wav-stretch
1. $y = 5\sin 4x$的振幅是5，周期是$\frac{\pi}{2}$。$y = -\frac12\cos\frac{x}{3}$的振幅是$\frac12$，周期是$6\pi$。$y = 2\sin\pi x$的振幅是2，周期是2。
2. $\frac{2\pi}{B} = 10$给出$B = \frac{\pi}{5}$。
3. $\frac{7 - (-3)}{2} = 5$.
:::

::: answer chk:wav-shift
1. $2\sin\left(3x + \frac{\pi}{2}\right) - 4 = 2\sin\left(3\left(x + \frac{\pi}{6}\right)\right) - 4$. 振幅是 2，周期是$\frac{2\pi}{3}$，中线是$y = -4$，一个相位移动是$-\frac{\pi}{6}$。
2. 余弦从$-1$变为1，所以$5 - 3\cos 2x$从2变为8。最大值是8，最小值是2。
3. $A = \frac{9 - 1}{2} = 4$，$D = 5$，以及半周期是5，所以$T = 10$和$B = \frac{\pi}{5}$。波形在0处达到最低点，所以$y = 5 - 4\cos\frac{\pi x}{5}$。
:::

::: answer chk:wav-tangent
1. $\tan x = 0$对于$x = k\pi$。在$\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$中，$\tan x = -\sqrt3$仅适用于$x = -\frac{\pi}{3}$，因此所有解都是$x = -\frac{\pi}{3} + k\pi$。
2. 周期是 $\frac{\pi}{3}$。渐近线出现在 $3x = \frac{\pi}{2} + k\pi$，即 $x = \frac{\pi}{6} + \frac{k\pi}{3}$。
3. $\tan 1.5 > 0 > \tan(-1.5)$，因为正切是奇函数且在$\left(0, \frac{\pi}{2}\right)$上为正值。数字1.6大于$\frac{\pi}{2} \approx 1.571$，所以它位于下一个分支上，该分支上的正切从大的负值开始。因此$\tan 1.5 \approx 14.1$大于$\tan 1.6 \approx -34.2$。
:::

::: answer chk:wav-models
1. 在15时24分过半周期后，于$15.4 + 6.2 = 21.6$点，即21时36分，水深为0.8米。
2. $A = 15$，$D = 35$，$T = \frac13$s 和 $B = 6\pi$。重量从顶部开始，所以 $y = 35 + 15\cos 6\pi t$。
3. $L(355) = 12 + 1.3\sin\frac{2\pi \cdot 275}{365} \approx 12 - 1.3 = 10.7$小时。
:::

## 练习题

::: solution exr:wav-read
（a）$-\frac{3\pi}{2}$和$\frac{\pi}{2}$。（b）$-\frac{3\pi}{2}$、$-\frac{\pi}{2}$、$\frac{\pi}{2}$和$\frac{3\pi}{2}$。（c）$-\frac{\pi}{2}$和$\frac{3\pi}{2}$。（d）$-2\pi$、0和$2\pi$。（e）没有。点$(\cos x, \sin x)$位于单位圆上，所以它永远不会是$(0, 0)$。
:::

::: solution exr:wav-amp-period
（a）4和$2\pi$。（b）1和$\frac{2\pi}{5}$。（c）3和$8\pi$。（d）$\frac12$和3。（e）7和$4\pi$。（f）$-\sin(-2x) = \sin 2x$，所以是1和$\pi$。
:::

::: solution exr:wav-parts
(a) 振幅为 2，周期为 $2\pi$，中线为 $y = 3$，相位移动为 $\frac{\pi}{4}$，最大值为 5，最小值为 1。

(b) $5\sin(4x + \pi) - 1 = 5\sin\left(4\left(x + \frac{\pi}{4}\right)\right) - 1$. 振幅为5，周期为$\frac{\pi}{2}$，中线为$y = -1$，相位移动为$-\frac{\pi}{4}$，最大值为4，最小值为$-6$。

（c）由@prop:rad-symmetry的规则（a）和（d）可得$\sin\left(u - \frac{\pi}{2}\right) = -\sin\left(\frac{\pi}{2} - u\right) = -\cos u$。取$u = \frac12\left(x - \frac{\pi}{3}\right)$后，这就得到$\sin\left(\frac12\left(x - \frac{4\pi}{3}\right)\right)$。振幅为1，周期为$4\pi$，中线为$y = 0$，相位移动为$\frac{4\pi}{3}$，最大值为1，最小值为$-1$。

振幅为6，周期为24，中线$y = 10$，相位移动2，最大值为16，最小值为4。
:::

::: solution exr:wav-five
（a）周期是 $\frac{2\pi}{3}$。这些点是 $(0, 0)$、$\left(\frac{\pi}{6}, 2\right)$、$\left(\frac{\pi}{3}, 0\right)$、$\left(\frac{\pi}{2}, -2\right)$ 和 $\left(\frac{2\pi}{3}, 0\right)$。

(b) 周期是 $4\pi$。这些点是 $(0, -1)$、$(\pi, 0)$、$(2\pi, 1)$、$(3\pi, 0)$ 和 $(4\pi, -1)$。

（c）周期为$2\pi$，从$\frac{\pi}{4}$处开始。这些点是$\left(\frac{\pi}{4}, 1\right)$、$\left(\frac{3\pi}{4}, 2\right)$、$\left(\frac{5\pi}{4}, 1\right)$、$\left(\frac{7\pi}{4}, 0\right)$和$\left(\frac{9\pi}{4}, 1\right)$。
:::

::: solution exr:wav-compare
（a）$\sin 0.5 < \sin 1.2$，因为正弦在$\left[0, \frac{\pi}{2}\right]$上递增。

（b）$\sin 2 > \sin 2.5$，因为两者都在$\left[\frac{\pi}{2}, \pi\right]$中，其中正弦函数递减。

（c）$\cos 1 > \cos 1.2$，因为余弦在$[0, \pi]$上递减。

（d）$\tan 1.2 < \tan 1.4$，因为两者都在$\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$内，而正切在该区间上递增。

（e）$\cos(-0.3) = \cos 0.3 > \cos 0.5$，因为余弦是偶函数，并且在$[0, \pi]$上递减。
:::

::: solution exr:wav-tan-basic
(a) 周期$\frac{\pi}{2}$，渐近线$x = \frac{\pi}{4} + \frac{k\pi}{2}$。(b) 周期$2\pi$，渐近线$x = \pi + 2k\pi$。(c) 周期$\pi$，渐近线$x = \frac{3\pi}{4} + k\pi$。
:::

::: solution exr:wav-match
(a) 是，由规则 (e)。(b) 否：由规则 (a) 和 (d)，$\sin\left(x - \frac{\pi}{2}\right) = -\sin\left(\frac{\pi}{2} - x\right) = -\cos x$。(c) 是，由 (b)。(d) 是，余弦是偶函数。(e) 否：由规则 (c)，$\cos(x + \pi) = -\cos x$。(f) 是，由@prop:rad-repeat，取$k = -1$。
:::

::: solution exr:wav-from-graph
$A = \frac{7 - 1}{2} = 3$和$D = \frac{7 + 1}{2} = 4$。半周期是$5 - 2 = 3$，所以$T = 6$和$B = \frac{\pi}{3}$。波形在达到最高点前一个四分之一周期时向上穿过中线，位于$2 - 1.5 = 0.5$。所以
$$ y = 3\sin\left(\frac{\pi}{3}\left(x - \frac12\right)\right) + 4 \quad\text{and}\quad y = 3\cos\left(\frac{\pi}{3}(x - 2)\right) + 4 . $$
在$x = 5$处，第一个括号内的值是$\frac{\pi}{3} \cdot \frac92 = \frac{3\pi}{2}$，第二个括号内的值是$\pi$。两者都给出$y = -3 + 4 = 1$。
:::

::: solution exr:wav-cos-decreasing
设 $0 \le a < b \le \pi$。则 $-\frac{\pi}{2} \le \frac{\pi}{2} - b < \frac{\pi}{2} - a \le \frac{\pi}{2}$。由 @prop:wav-increasing，得 $\sin\left(\frac{\pi}{2} - b\right) < \sin\left(\frac{\pi}{2} - a\right)$。由 @prop:rad-symmetry的规则 (d)，可知 $\cos b < \cos a$。
:::

::: solution exr:wav-count
(a) 4：在两个周期中，每个周期里直线$y = 0.3$都与曲线相交一次，一次在上升时，一次在下降时。(b) 2：分别在$\frac{3\pi}{2}$和$\frac{7\pi}{2}$。(c) 没有，因为$\sin x \le 1$。(d) 8：四个满足$\sin x = \frac12$，四个满足$\sin x = -\frac12$。
:::

::: solution exr:wav-big-wheel
（a）$A = 60$、$D = 67$和$B = \frac{2\pi}{30} = \frac{\pi}{15}$。乘客从底部开始，所以$h(t) = 67 - 60\cos\frac{\pi t}{15}$。

（b）$h(5) = 67 - 60\cos\frac{\pi}{3} = 37$米和$h(25) = 67 - 60\cos\frac{5\pi}{3} = 37$米。

(c) 当且仅当$h(t) > 97$时成立$\cos\frac{\pi t}{15} < -\frac12$。在一次循环中，这适用于$\frac{2\pi}{3} < \frac{\pi t}{15} < \frac{4\pi}{3}$，即$10 < t < 20$。因此，乘客在每次循环中都有10分钟处于97米以上。
:::

::: solution exr:wav-temperature
$A = \frac{29 - 17}{2} = 6$、$D = 23$、$T = 12$个月及$B = \frac{\pi}{6}$。最大值出现在$n = 7$，所以
$$ C(n) = 23 + 6\cos\frac{\pi(n - 7)}{6} . $$
四月，$n = 4$和$\cos\left(-\frac{\pi}{2}\right) = 0$，所以估计是$23^\circ$摄氏度。十月，$n = 10$，估计也是$23^\circ$摄氏度。
:::

::: solution exr:wav-spring
高度从20到50，所以$A = 15$和$D = 35$。在0.4秒时波上升回到35，所以$T = 0.4$和$B = 5\pi$。在$t = 0$时位于中线且向上，所以$y = 35 + 15\sin 5\pi t$。在$t = 1.25$，$5\pi t = 6\pi + \frac{\pi}{4}$，所以$y = 35 + 15 \cdot \frac{\sqrt2}{2} \approx 45.6$厘米。
:::

::: hint exr:wav-squares
(a) $|\sin(x + \pi)| = |-\sin x| = |\sin x|$。如果$0 < p < \pi$是周期，那么$|\sin p| = |\sin 0| = 0$，所以$p$应是$\pi$的倍数。(b) 平方后同理。(c) 否。周期$p$会给出对所有$x \ge 0$成立的$\sin(x + p) = \sin x$，而@thm:wav-period的证明给出取$k \ge 1$时的$p = 2k\pi$。但在$x = -\frac{\pi}{2}$处函数值为 1，在$-\frac{\pi}{2} + 2k\pi$处为$-1$。
:::

::: hint exr:wav-sum
(a) $\sin(2x + 4\pi) = \sin 2x$ 和 $\sin(3x + 6\pi) = \sin 3x$。(b) $f(x + \pi) = \sin 2x - \sin 3x$。在 $x = \frac{\pi}{6}$ 处，$f(x) = \frac{\sqrt3}{2} + 1$，但 $f(x + \pi) = \frac{\sqrt3}{2} - 1$。(c) $2\pi$ 是一个周期，如 (a) 中所示。
:::

::: hint exr:wav-not-periodic
如果 $p > 0$ 是 $f$ 的周期，那么 $f(p) = f(0) = 0$，所以 $\sin p = -p$。但由 @cor:rad-sin-bound 得 $|\sin p| < p$。对于 $g$：在 $[0, p]$ 上，$|g(x)| \le |x| \le p$。每个 $x$ 都可写成 $x_0 + np$，其中 $0 \le x_0 < p$ 且 $n$ 为整数，所以对每个 $x$ 都有 $|g(x)| \le p$。但当 $k$ 很大时，$g\left(\frac{\pi}{2} + 2k\pi\right) = \frac{\pi}{2} + 2k\pi$ 大于 $p$。
:::

::: hint exr:wav-line
由于 $|\sin x| \le 1$，一个解满足 $\left|\frac{x}{10}\right| \le 1$。两边都是奇函数，所以只数正解再乘以 2。在 $(0, \pi]$ 上，直线与波形在 $\frac{\pi}{2}$ 和 $\pi$ 之间相交一次。在 $(\pi, 2\pi)$ 上，正弦为负，直线为正。在 $(2\pi, 3\pi)$ 上，波形在 $\frac{5\pi}{2} \approx 7.85$ 处升到 1，高于直线，所以相交两次。在 $(3\pi, 10]$ 上正弦为负。结合 $x = 0$，得到 $2 \cdot 3 + 1 = 7$ 个解。
:::

::: hint exr:wav-cot
设 $0 < |x - \pi| < \frac{\pi}{3}$。则由@prop:rad-symmetry的规则 (c) 得 $\cos x = -\cos(x - \pi)$，且 $\cos(x - \pi) > \frac12$，因为余弦是偶函数且在 $\left[0, \frac{\pi}{3}\right]$ 上递减。又因 $|\sin x| = |\sin(x - \pi)| \le |x - \pi|$。所以 $|f(x)| > \frac{1}{2|x - \pi|}$，并取 $\delta = \min\left(\frac{\pi}{3}, \frac{1}{2M}\right)$ 即可。
:::

::: hint exr:wav-multiples
(a) 若 $x$ 在定义域内，则 $x - q$ 和 $x - q + p$ 也在定义域内，且 $f(x + p - q) = f(x - q) = f(x)$。对 $x - (p - q)$ 同理。(b) 设 $p$ 是一个周期，$n$ 为满足 $nT \le p < (n + 1)T$ 的整数。由 (a) 用 $n$ 次，若 $p - nT$ 为正，则它是周期。它比 $T$ 小，所以不为正，因此 $p = nT$。(c) 正弦的周期是 $2k\pi$，其中 $k = 1, 2, 3, \ldots$。
:::

::: hint exr:wav-sin-square
正零点 $\sqrt{k\pi}$ 之间的间隔为 $\sqrt{(k + 1)\pi} - \sqrt{k\pi} = \frac{\pi}{\sqrt{(k + 1)\pi} + \sqrt{k\pi}}$，可以任意小。若 $p$ 是周期，则 $z$ 是零点当且仅当 $z - p$ 是零点。把间隔很小的两个零点向下平移 $p$ 的整数倍，移入 $[0, p + 1]$。在 $[0, p + 1]$ 中只有有限多个零点，所以它们的间隔有一个最小值 $\varepsilon > 0$。取 $k$ 的间隔小于 $\varepsilon$ 且小于 1。这样就在 $[0, p + 1]$ 中得到两个距离小于 $\varepsilon$ 的零点。
:::

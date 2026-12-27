---
title: 练习
---

::: exercise exr:sec-rates {level=1}
求平均变化率：(a) 在 0 到 2 之间，以及在 1 到 4 之间，对于 $f(x) = x^2 - 4x$；(b) 在 1 到 9 之间，对于 $g(x) = \sqrt x$；(c) 在 0 到 $\frac{\pi}{2}$之间，对于 $\sin x$。
:::

::: exercise exr:sec-units {level=1}
一辆车离开家。10分钟、25分钟和40分钟后，它分别距离家6公里、21公里和30公里。求它在每一段路程中的平均速度（单位：km/h），以及整个行程的平均速度。
:::

::: exercise exr:sec-cube-table {level=1}
证明在步长$h \ne 0$下，函数$y = x^3$在$(1, 1)$处的割线斜率为$3 + 3h + h^2$。制作$h = \pm 0.1$与$\pm 0.01$的表格，并求出斜率。
:::

::: exercise exr:sec-polys {level=1}
求曲线$f(x) = 2x^3 - 5x + 1$在$x = 0$、$1$和$2$处的斜率，以及在$x = 1$对应的点处的切线。
:::

::: exercise exr:sec-train {level=1}
一列火车以每小时80公里的速度行驶60公里，接着以每小时120公里的速度行驶另60公里。求它在120公里路程上的平均速度。为什么不是每小时100公里？
:::

::: exercise exr:sec-reciprocal-square {level=2}
化简$y = \frac{1}{x^2}$在$x = a \ne 0$处的正割斜率，并证明该处的斜率为$-\frac{2}{a^3}$。这是否符合规则$n a^{n-1}$？
:::

::: exercise exr:sec-root-tangent {level=2}
求曲线$y = \sqrt x$在$(4, 2)$处的切线。利用该切线估计$\sqrt{4.1}$，并与计算器结果比较。
:::

::: exercise exr:sec-e-tangent {level=2}
求$y = e^x$在$(0, 1)$及在$(1, e)$处的切线。证明其中一条切线经过原点。
:::

::: exercise exr:sec-sin-cos {level=2}
求$f(x) = \sin x + \cos x$的斜率函数。在$[0, 2\pi]$中找出其零点，并判断它们是$f$的峰值还是谷值。
:::

::: exercise exr:sec-sketch {level=2}
画出斜率函数的图像：(a) $|x|$；(b) $\sqrt x$在$x > 0$时的图像；(c) 一条不断上升的坡道：它在$x = 3$处的山顶变平缓，之后越来越陡地下降。
:::

::: exercise exr:sec-chord-midpoint {level=2}
证明在$y = x^2$中，$x = a$与$x = b$之间的割线斜率等于在中点$x = \frac{a + b}{2}$处的切线斜率。对每一条抛物线$y = px^2 + qx + r$都成立。
:::

::: exercise exr:sec-ball {level=2}
一个球被竖直向上抛出，经过$t$秒时，它的高度为$y = 20t - 5t^2$米。求它在$t = 1$和$t = 3$时刻的速度、它达到最高点的时刻、最大高度，以及它在落地时的速度。
:::

::: exercise exr:sec-symmetric {level=2}
对称商是 $\frac{f(a + h) - f(a - h)}{2h}$。证明它是步骤 $h$ 和 $-h$ 的正割斜率的平均值。计算它在 $x^2$ 和 $x^3$ 处的值。然后使用 @sec:sec-exp-sin 表，在 0 处计算它在 $2^x$ 处的值，使用 $h = 0.1$ 和 $0.01$，并与 $\ln 2 = 0.693\,147$ 比较。
:::

::: exercise exr:sec-factor {level=3}
验证 $b^n - a^n = (b - a)\left(b^{n-1} + b^{n-2} a + \dots + a^{n-1}\right)$。利用它来证明 @thm:sec-power，而不使用二项式定理。然后证明 $n a^{n-1} < \frac{b^n - a^n}{b - a} < n b^{n-1}$ 对于 $0 < a < b$ 和 $n \ge 2$ 成立。
:::

::: exercise exr:sec-tan {level=3}
证明曲线$\tan x$在每一点$a$（其中$\cos a \ne 0$）处的斜率为$\frac{1}{\cos^2 a}$。它在原点处的斜率是多少？
:::

::: exercise exr:sec-hyperbola-triangle {level=3}
设$a > 0$。曲线$y = \frac1x$在$\left(a, \frac1a\right)$处的切线与两条坐标轴围成一个三角形。证明：对每一个$a$，这个三角形的面积都是2，并且切点就是该切线与x轴所围边的中点。
:::

::: exercise exr:sec-fermat {level=3}
费马通过如下方法找到了最大乘积$x(10 - x)$：他写出$\frac{f(x + e) - f(x)}{e}$，化简，然后代入$e = 0$。这样做，求出$x$。接着，从$S(r) = 2\pi r^2 + \frac{2000}{r}$的斜率函数的零点出发，找出体积为1000 cm$^3$的最便宜的罐头@sec:ieq-optimize。
:::

::: exercise exr:sec-cube-root {level=4}
设$f(x) = \sqrt[3]{x}$，对所有实数有定义。证明其图像在每一点$a \ne 0$处的斜率为$\frac{1}{3\sqrt[3]{a^2}}$，而在原点无斜率。这是否符合规则$n a^{n-1}$？
:::

::: exercise exr:sec-product {level=4}
假设函数$f$和$g$在$a$处的斜率分别为$p$和$q$。证明当$h_n \to 0$成立时，有$f(a + h_n) \to f(a)$，且函数$fg$在$a$处的斜率为$f(a)\,q + g(a)\,p$。利用这一点，求出函数$x \sin x$和$x e^x$的斜率函数，以及函数$x e^x$的谷值。
:::

## 谈谈它

1. 在一瞬间，一辆运动的汽车没有移动距离。它如何能在一瞬间有速度呢？将这个源自芝诺的悖论与@def:sec-slope相比较。
2. 曲线的切线是否等同于与曲线相交一次的直线？以$y = x^3$在$(1, 1)$处的切线$y = 3x - 2$为例，它实际上与曲线再次相交；再以垂直线$x = 1$为例，它仅与$y = x^2$相交一次。
3. 一位同学在计算器上计算$\frac{2^h - 1}{h}$，取$h = 10^{-15}$，却得到了错误答案，或者得到0。为什么计算器的步长可能太小，而定义却允许$h$无限缩小？

课题：用电子表格找出底数$b$，使得$b^x$的图像在$(0, 1)$处的斜率为 1。对$b = 2$和$b = 3$分别用$h = \pm 0.0001$计算$\frac{b^h - 1}{h}$，再对这两个底数所成区间的中点重复计算，然后像第 8 章二分法那样不断把区间对半分。当区间长度等于$0.001$时停止。把你的底数与$e = 2.718\,28\ldots$比较，并用@thm:sec-exp和@cor:sec-base解释这个答案。

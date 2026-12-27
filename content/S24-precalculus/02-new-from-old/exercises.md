---
title: 练习
---

::: exercise exr:nfo-domain-sum {level=1}
求 (a) $\sqrt{x - 1} + \ln (5 - x)$、(b) $\frac{1}{x} \cdot \sqrt{x + 4}$、(c) $e^x \ln x$ 的定义域。
:::

::: exercise exr:nfo-parity {level=1}
每个函数是偶函数、奇函数还是既非偶函数也非奇函数？(a) $x^2 \sin x$，(b) $x + x^3$，(c) $e^x + e^{-x}$，(d) $x \cos x + 1$，(e) $\frac{\sin x}{x}$。
:::

::: exercise exr:nfo-cancel {level=1}
化简$\frac{x^2 + x - 6}{x - 2}$，并画出它的图像。空洞在哪里？
:::

::: exercise exr:nfo-chains {level=1}
将每个函数表示为一系列简单函数的形式：(a) $(3x + 1)^5$, (b) $e^{\cos x}$, (c) $\ln (1 + x^2)$, (d) $\frac{1}{\sqrt{x - 2}}$。
:::

::: exercise exr:nfo-compose-pair {level=1}
设 $f(x) = x + 3$ 和 $g(x) = \sqrt{x}$。求 $f(g(x))$ 和 $g(f(x))$ 及其定义域。
:::

::: exercise exr:nfo-shift-read {level=1}
如何由 $y = x^3$ 的图像得到 $y = -2(x - 1)^3 + 4$ 的图像？点 $(0, 0)$ 去哪里了？点 $(1, 1)$ 呢？
:::

::: exercise exr:nfo-damped-cos {level=2}
画出$y = e^{-x} \cos 2x$在$0 \le x \le 2\pi$内的图像，注意包络线。它在哪里碰到上包络线？又在哪里碰到下包络线？
:::

::: exercise exr:nfo-sign-chart {level=2}
求$\frac{x^2 - 1}{x^2 - 4x}$为正、为负和为零的区间，并给出其垂直渐近线。
:::

::: exercise exr:nfo-hole-asymptote {level=2}
求$\frac{x^2 - 3x + 2}{x^2 - 1}$的空洞和垂直渐近线。
:::

::: exercise exr:nfo-tan-ratio {level=2}
用@thm:nfo-sinc证明：当$0 < |x| < \frac{\pi}{2}$时，$\frac{\tan x}{x} > 1$成立。为$x = 0.5$、$0.1$和$0.01$列表。当接近0时，$\frac{\tan x}{x}$趋近于什么？
:::

::: exercise exr:nfo-domain-hard {level=2}
求 (a) $\frac{\sqrt{4 - x^2}}{\ln (x + 1)}$、(b) $\ln (e^x - 2)$、(c) $\sqrt{x - \lfloor x \rfloor}$ 的定义域。
:::

::: exercise exr:nfo-riders {level=2}
一款新游戏在发布后$N(t) = \dfrac{500}{1 + e^{-0.3(t - 20)}}$天有$t$千名玩家。求天花板值，即玩家数量达到天花板值的那天，以及发布当天的玩家人数。
:::

::: exercise exr:nfo-abs-sin {level=2}
画出$|\sin x|$和$\sin |x|$在$-2\pi \le x \le 2\pi$上的图像。哪一个是周期函数？周期是多少？
:::

::: exercise exr:nfo-compose-parity {level=2}
证明：如果$g$是偶函数，那么对每个$f$，$f \circ g$都是偶函数。如果$f$和$g$都是奇函数，那么$f \circ g$是奇函数。用这个结论判断$e^{-x^2}$和$\sin (x^3)$的奇偶性。
:::

::: exercise exr:nfo-wave-fit {level=3}
找出数值$a > 0$、$b > 0$、$c$和$d$，使得$y = a \sin (b(x - c)) + d$的最大值为5，最小值为1，周期为4，并且最大值出现在$x = 1$。
:::

::: exercise exr:nfo-cos-ratio {level=3}
使用$1 - \cos x = 2 \sin^2 \frac{x}{2}$和@thm:nfo-sinc来说明为何当$x$趋近于0时，$\frac{1 - \cos x}{x^2}$接近$\frac{1}{2}$。
:::

::: exercise exr:nfo-two-roots {level=3}
求$\sqrt{\sin x} + \sqrt{-\sin x}$的定义域。这个函数的图像是什么样子？
:::

::: exercise exr:nfo-x-plus-sin {level=4}
证明$x + \sin x$在整个实数轴上是递增的。使用$\sin a - \sin b = 2 \cos \frac{a + b}{2} \sin \frac{a - b}{2}$和@thm:nfo-sinc。
:::

## 讨论

1. 一位朋友说：“$f + g$的图像就是把两个图像画在一起。”这句话错在哪里？你会怎样用图来解释两个函数的和？
2. $\frac{\sin x}{x}$在0附近的取值表表明极限是1，而@thm:nfo-sinc证明了这一点。取值表会不会误导人？试算$\sin \left(\frac{\pi}{x}\right)$在$x = 0.1$、$0.01$和$0.001$处的值。
3. 根据$f$和$g$的图像，哪一个更容易画：和、积、商，还是复合函数？请举例说明。

项目：选择一个先增长后趋于平稳的量，例如夏季向日葵的高度，或听到某条新闻的人数。收集或查找大约十个数据值。绘制这些点，并在$\frac{a}{1 + e^{-b(t - c)}}$中选择$a$、$b$和$c$，使曲线经过你的数据点附近。解释你如何选择每个数值。

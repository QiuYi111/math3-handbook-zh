---
title: 反函数的导数
---

反函数的图像关于直线$y = x$对称。镜像会交换两个坐标，因此会交换每条割线的上升量与水平距离。斜率为$m \ne 0$的割线变为斜率为$1/m$的割线，切线也是如此。图@fig:der-inverse-derivative展示了$x^2$和$\sqrt x$的情况。

::: figure fig:der-inverse-derivative {fig=n1-inverse-derivative width=0.7}
$f(x) = x^2$在$[0, 2]$上的图像与其反函数$\sqrt x$在$[0, 4]$上的图像关于虚线$y = x$互为镜像。函数$f$在$(1.5, 2.25)$处的切线斜率为 3。它的镜像是函数$\sqrt x$在$(2.25, 1.5)$处的切线，斜率为$\tfrac13$。
:::

::: theorem thm:inverse-derivative (反函数的导数)
设$f$是开区间$I$上的连续严格单调函数，$g : f(I) \to I$是它的反函数。若$f$在$a \in I$处可导，且$f'(a) \ne 0$，则$g$在$b = f(a)$处可导，且
$$ g'(b) = \frac{1}{f'(a)} = \frac{1}{f'(g(b))} . $$
:::

::: proof
设$f$为递增的；对于递减的$f$，证明类似。由@thm:continuous-inverse知，$J = f(I)$是一个区间，且$g$在$J$上连续。区间$J$没有最大元素：若$f(x)$是最大的，那么开区间$I$中的点$x' > x$将满足$f(x') > f(x)$。同样地，$J$没有最小元素，因此$J$是一个开区间，且$g$在$b$附近有定义。

设$Q(h) = \big(f(a + h) - f(a)\big)/h$，其中$h \ne 0$满足$a + h \in I$，于是当$h \to 0$时$Q(h) \to f'(a)$。设$(k_n)$是满足$k_n \ne 0$、$b + k_n \in J$和$k_n \to 0$的数列。令$h_n = g(b + k_n) - a$。因为$g$是单射且$g(b) = a$，所以$h_n \ne 0$；因为$g$在$b$处连续，所以$h_n \to 0$。又$f(a + h_n) = b + k_n$，故
$$ \frac{g(b + k_n) - g(b)}{k_n} = \frac{h_n}{f(a + h_n) - f(a)} = \frac{1}{Q(h_n)} . $$
由@thm:sequential-criterion、$Q(h_n) \to f'(a)$，且由于$f'(a) \ne 0$，极限法则得$1/Q(h_n) \to 1/f'(a)$。这适用于每一条这样的序列$(k_n)$，所以@thm:sequential-criterion得出$g'(b) = 1/f'(a)$。
:::

::: lean thm:inverse-derivative
:::

条件$f'(a) \ne 0$不可缺少。函数$x^3$在$\mathbb{R}$上连续且严格递增，在 0 处的导数为 0。它的反函数$\sqrt[3]{x}$在 0 处有竖直切线，但在 0 处没有导数（@sec:der-continuity）。在镜像中，水平切线变成竖直切线。

::: example ex:der-roots (根)
设$n \ge 2$。函数$f(x) = x^n$在开区间$(0, \infty)$上连续且严格递增，它的反函数为$g(y) = \sqrt[n]{y}$，定义在$(0, \infty)$上。在$a > 0$处有$f'(a) = n a^{n - 1} > 0$。取$a = \sqrt[n]{b}$，由定理得到
$$ \big(\sqrt[n]{b}\big)' = \frac{1}{n \big(\sqrt[n]{b}\big)^{n - 1}} = \frac1n \, b^{\frac1n - 1} \quad \text{for } b > 0 , $$
其中$b^{1/n - 1} = \sqrt[n]{b} / b$。当$n = 2$时，这就是$1/(2\sqrt b)$，如同@ex:der-from-definition所示。当$n$为奇数时，同一公式对$b < 0$成立；而在$b = 0$处没有导数。
:::

对于$x > 0$及整数$p$和$q \ge 1$，规定$x^{p/q} = \big(\sqrt[q]{x}\big)^p$。幂的运算法则表明，这个数仅依赖于分数$p/q$，而与我们如何书写它无关，因此$x^r$对每个有理数$r$都有定义。

::: corollary cor:der-rational-power (有理数幂)
对于每一个有理数$r$，函数$x^r$在$(0, \infty)$上可导，且$(x^r)' = r x^{r - 1}$。
:::

::: proof
把$r = p/q$写成$p$与$q \ge 1$之比的形式。当$p \ge 1$时，对$f(u) = u^p$和$u = \sqrt[q]{x}$使用链式法则，得到
$$ (x^{p/q})' = p \big(\sqrt[q]{x}\big)^{p - 1} \cdot \frac1q \, x^{\frac1q - 1} = \frac pq \, x^{\frac{p - 1}{q} + \frac1q - 1} = \frac pq \, x^{\frac pq - 1} . $$
当$p = 0$时，两边都是 0。当$p < 0$时，对$1/x^{-r}$应用商的求导法则，得到$-(-r)x^{-r - 1}/x^{-2r} = r x^{r - 1}$。
:::

所以幂法则$(x^r)' = r x^{r - 1}$对每个有理数$r$在$(0, \infty)$上成立。第16章为每个实数$r$定义了$x^r$，并证明了相同的法则。

::: example ex:der-inverse (没有公式的反函数)
1. 函数$f(x) = x^3 + x$在$\mathbb{R}$上严格递增，它的反函数$g$没有简单的表达式。但仍有$f(1) = 2$和$f'(1) = 3 + 1 = 4$，因此$g'(2) = \tfrac14$。
2. 设$\exp$为第 16 章中的函数，它满足$\exp' = \exp$：它的反函数$\ln$有$\ln'(y) = 1/\exp(\ln y) = 1/y$，其中$y > 0$。
3. 设$\tan$为第 16 章中的函数，它在$(-\pi/2, \pi/2)$上满足$\tan' = 1 + \tan^2$：它的反函数$\arctan$对所有$y$有$\arctan'(y) = 1/(1 + y^2)$。
:::

::: pitfall pit:der-inverse-point
在$g'(b) = 1/f'(g(b))$中，$f$的导数取在点$a = g(b)$处，而不是$b$处。在@ex:der-inverse（1）中，$g'(2) = 1/f'(1) = \tfrac14$，而$1/f'(2) = \tfrac1{13}$是错误的。函数$g$图像上的点$(2, 1)$是函数$f$图像上点$(1, 2)$的镜像。
:::

::: check chk:der-inverse
1. 设 $f(x) = x^5 + 2x - 1$ 和 $g = f^{-1}$。计算 $g'(2)$。
2. 求$x^{2/3}$在$(0, \infty)$上的导数，并求$\sqrt[3]{x^2 + 1}$在$\mathbb{R}$上的导数。
3. 为什么@thm:inverse-derivative不适用于$f(x) = x^2$在$(-1, 1)$上？
:::

---
title: 推论
---

这个定理能处理哪些数？问题总是同一个：能否把这个数写成指数和，且系数和指数都是代数数？

::: proposition prop:dlwt-decide (哪些指数和是代数的) {lean="none: it rests on the theorem of this chapter"}
设$A$为具有代数系数和指数的形式和。则$\operatorname{ev}(A)$是代数数当且仅当$A = \beta[0]$对某个$\beta \in \overline{\mathbb{Q}}$成立。
:::

::: proof
若$A = \beta[0]$，则$\operatorname{ev}(A) = \beta$。现在设$\gamma = \operatorname{ev}(A)$为代数数。形式和$A - \gamma[0]$具有代数系数和指数，其值为$0$。由@thm:dlwt-linear知它为零，所以$A = \gamma[0]$。
:::

要判断这样的数是否是超越数，只需合并相同指数的项，看是否还剩下指数的项。例如，$e^{\sqrt2} + e^{\sqrt3}$、$e^{\sqrt2}\cos1$和$3 + ie^{1/7}$都是超越数。不用做任何计算。

## 初等函数

::: corollary cor:dlwt-functions (代数点处的值) {lean="none: it rests on the theorem of this chapter"}
设$\alpha$是一个代数数。

1. 若$\alpha \neq 0$，则$e^\alpha$、$\sin\alpha$和$\cos\alpha$是超越数。此外$\cos\alpha \neq 0$，且$\tan\alpha$是超越数。
2. 若$\alpha \neq 0$，则每个满足$e^w = \alpha$的复数$w \neq 0$都是超越数。因此当$\alpha \neq 0, 1$时，$\log\alpha$的每个值都是超越数。
:::

::: proof
（1）数$e^\alpha$、$\sin\alpha$和$\cos\alpha$是下面这些函数的值：
$$ [\alpha], \qquad \frac{1}{2i}\bigl([i\alpha] - [-i\alpha]\bigr), \qquad \frac12\bigl([i\alpha] + [-i\alpha]\bigr) . $$
这些指数都是代数数，且不为$0$。对于$\alpha \neq 0$，有$i\alpha \neq -i\alpha$，所以没有项可以合并抵消。现在应用@prop:dlwt-decide。特别地，$\cos\alpha$不为$0$，所以$\tan\alpha$有定义。

假设$\beta = \tan\alpha$是代数的。则$\sin\alpha = \beta\cos\alpha$。乘以$2i$，并将两边写成指数形式：$(1 - i\beta)e^{i\alpha} - (1 + i\beta)e^{-i\alpha} = 0$。$1 - i\beta$与$1 + i\beta$的和为$2$，因此系数并非都为零。这与@thm:dlwt-linear相矛盾。

(2) 若$w \neq 0$是代数的，则由第1部分可知$e^w$是超越的，因此它不是$\alpha$。对于$\alpha \neq 1$，方程$e^w = \alpha$意味着$w \neq 0$。
:::

对于$\alpha = 1$，对数的值是$2\pi ik$，其中$k \in \mathbb{Z}$。其中一个是$0$，其余都是超越数。对于$\alpha = -1$，又得到$i\pi$。数$\log2$、$\log3$和$\log\sqrt{10}$都是超越数。

这个推论反过来也成立。如果$\sin\theta$是代数数且$\theta \neq 0$，那么$\theta$是超越数。所以$\arcsin\frac13$是超越数；同样，任何不为$\theta \neq 0$、以弧度为单位的角，只要其余弦是代数数，它就是超越数。三边为$3$、$4$、$5$的直角三角形，其各角都属于这类。

::: pitfall pit:dlwt-exponent (指数必须是代数的)
数$2^{\sqrt2} = e^{\sqrt2\log2}$是一个代数基与指数的幂。但该定理需要指数中为代数数的$e$，而$\sqrt2\log2$根据推论是超越数。因此该定理对$2^{\sqrt2}$没有说明。$e^\pi$的情况也一样。这两个数根据第五章的定理都是超越数。
:::

## 弧与弦

林德曼定理说：以代数数为半径的圆，其周长是超越数。那么圆弧的一部分呢？

::: proposition prop:dlwt-arcs (弧与弦) {lean="none: it rests on the theorem of this chapter"}
在半径$r > 0$为代数数的圆上，取一段弧长为$s$、且$0 < s < 2\pi r$的弧，设其弦长为$h$。那么$s$与$h$不可能都是代数数。
:::

::: proof
这段弧对应圆心角$s/r$，所以$h = 2r\sin\frac{s}{2r}$。如果$s$是代数数，则$\frac{s}{2r}$是代数数且不是$0$。由@cor:dlwt-functions，其正弦是超越数，因此$h$也是超越数。
:::

所以，如果圆的半径是代数数，且圆上一段弧的两个端点坐标都是代数数，那么这段弧的长度是超越数。这段弧所对应的扇形面积为$\frac{rs}{2}$，在这种情况下这个面积也是超越数。顶点坐标都是代数数的扇形，都无法用尺规作图化为正方形。

## 指数函数的图像

::: proposition prop:dlwt-graph (唯一一个代数点) {lean="none: it rests on the theorem of this chapter"}
满足$y = e^x$、且两个坐标都是代数数的唯一的点$(x, y) \in \mathbb{C}^2$是$(0, 1)$。
:::

::: proof
点$(0, 1)$在图像上。如果$x \neq 0$是代数数，那么$y = e^x$是超越数。
:::

系数为有理数的直线或抛物线都含有无穷多个有理坐标点。图@fig:dlwt-curve的曲线经过许多这样的点附近，并与其中一个这样的点相交。

::: figure fig:dlwt-curve {fig=t8-dlwt-curve width=0.7}
$y = e^x$的图像和步长为$\frac18$的网格点。图像上有一个代数坐标点，即点$(0, 1)$。点$(\frac34, \frac{17}{8})$与该点的垂直距离为$0.008$，且该点不在图像上。
:::

该命题涉及两个坐标。有许多点只有一个代数坐标：对于每一个代数$x$，都存在其上方的一个点；对于每一个代数$y \neq 0$，在每一个$\log y$的取值下都有相应的点。

::: example ex:dlwt-fixed-point (余弦函数的不动点)
方程$\cos x = x$有一个实数解，$x = 0.73908\ldots$。它不是$0$。如果这个解是代数数，那么$\cos x$就是超越数且不等于$x$。所以这个解是超越数。我们不需要它的任何公式。同样的论证适用于每个系数为代数数的方程$P(x, e^x) = 0$或$P(x, e^{ix}) = 0$，只要每个代数数$x \neq 0$在指数中留下非零多项式。
:::

::: check chk:dlwt-consequences
1. 根据定理，$e^{1/2} - e^{-1/2}$、$\ \sin^21 + \cos^21$、$\ e^{\log3}$、$\ \sin1\cos1$中哪些数是超越数？
2. $\sin(\pi^2)$是否被推论所涵盖？
3. 单位圆上的一段弧，其弦长为$1$。弧长$s$是多少？为什么$s$是超越数？
:::

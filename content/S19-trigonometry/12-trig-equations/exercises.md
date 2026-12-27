---
title: 练习
---

::: exercise exr:teq-basic-values {level=1}
求通解。

(a) $\sin x = \frac{\sqrt2}{2}$ (b) $\cos x = 0$ (c) $\tan x = -\sqrt3$ (d) $\cos x = -1$ (e) $\sin x = -\frac12$
:::

::: exercise exr:teq-calculator {level=1}
用计算器求通解，保留四位小数。

(a) $\sin x = 0.7$ (b) $\cos x = -0.4$ (c) $\tan x = 3$
:::

::: exercise exr:teq-degrees {level=1}
求所有满足$0^\circ \le x < 360^\circ$的解$x$。

(a) $\sin x = -0.5$ (b) $\cos x = 0.8$ (c) $\tan x = -2$
:::

::: exercise exr:teq-multiple {level=1}
在给定区间内求方程的解。先用草图数一数解的个数。

(a) $\cos 3x = \frac12$，$[0, 2\pi)$ (b) $\sin\frac{x}{2} = \frac12$，$[0, 4\pi)$ (c) $\tan 2x = 1$，$[0, 2\pi)$
:::

::: exercise exr:teq-no-solution {level=1}
哪些方程没有解？给出理由。

(a) $\sin x = 1.1$ (b) $\cos 2x = -1$ (c) $3\sin x + 4 = 0$ (d) $\tan x = 100$ (e) $2\cos x = \frac{\pi}{2}$
:::

::: exercise exr:teq-count {level=1}
画出图像，不解方程，找出$[0, 2\pi)$中解的个数。

(a) $\sin x = 0.2$ (b) $\cos x = -1$ (c) $\sin 3x = 0.5$ (d) $\tan x = 5$
:::

::: exercise exr:teq-quadratic {level=2}
求通解。

(a) $2\cos^2 x - 3\cos x + 1 = 0$ (b) $\tan^2 x = 3$ (c) $4\sin^2 x - 1 = 0$
:::

::: exercise exr:teq-identity {level=2}
用恒等式化成一个只含一种三角函数的方程。然后求通解。

(a) $2\sin^2 x + 3\cos x = 0$ (b) $\cos 2x + \cos x = 0$ (c) $\cos 2x = 3\sin x - 1$
:::

::: exercise exr:teq-factor {level=2}
求通解，不丢失任何一个解。

(a) $\sin x\cos x = \sin x$ (b) $\tan x = 2\sin x$ (c) $\sin 2x = \sqrt3\sin x$
:::

::: exercise exr:teq-compare {level=2}
（a）用@prop:teq-equal解$\sin 2x = \sin\left(x + \frac{\pi}{3}\right)$和$\cos 5x = \cos 3x$。

（b）先写出$\cos 2x = \sin\left(\frac{\pi}{2} - 2x\right)$，再用@prop:teq-equal解$\sin x = \cos 2x$。证明你的答案与@ex:teq-cos2x一致。
:::

::: exercise exr:teq-homogeneous {level=2}
说明为什么可以除以$\cos x$或$\cos^2 x$，并求通解。

(a) $\sqrt3\sin x = \cos x$ (b) $\sin^2 x + \sin x\cos x - 2\cos^2 x = 0$
:::

::: exercise exr:teq-harmonic-solve {level=2}
使用形式 $R\sin(x + \varphi)$求通解。

(a) $\sqrt3\sin x + \cos x = \sqrt2$ (b) $3\sin x + 4\cos x = 5$
:::

::: exercise exr:teq-wheel {level=2}
在第7章中，摩天轮座舱的高度$h(t) = 12 - 10\cos\frac{\pi t}{4}$是开始后$t$分钟时以米计的高度。求第一圈$0 \le t < 8$内座舱高度为17 m以及高度为7 m的所有时刻。
:::

::: exercise exr:teq-daylight {level=2}
在某城市，一年开始后第$n$天的白昼长度约为$L(n) = 12 + 4\sin\frac{2\pi(n - 80)}{365}$小时。一年中哪些天白昼长14小时？
:::

::: exercise exr:teq-triangle {level=2}
（a）在三角形$ABC$中，$A = 30^\circ$，$\sin B = 0.8$。求所有可能的角$B$和$C$。

（b）对$A = 60^\circ$和$\sin B = 0.8$做同样的计算。
:::

::: exercise exr:teq-sum-sines {level=3}
解$\sin x + \sin 3x = 0$。把方程写成$\sin 3x = \sin(-x)$。
:::

::: exercise exr:teq-parameter {level=3}
对于哪些数$a$，方程$\sin^2 x + \sin x = a$有解？
:::

::: exercise exr:teq-squaring {level=3}
用两种方法解$1 + \cos x = \sqrt3\sin x$。

（a）两边平方并检验解。

（b）使用形式$R\sin(x + \varphi)$。

平方后所得的方程中，哪个解不是原方程的解？
:::

::: exercise exr:teq-fourth-powers {level=3}
解$\sin^4 x + \cos^4 x = \frac58$。从@prop:idn-fourth出发。
:::

::: exercise exr:teq-cos-product {level=4}
解$\cos x\cos 2x\cos 4x = \frac18$。

（a）证明不存在解满足 $\sin x = 0$。

（b）当$\sin x \ne 0$时，两边同乘以$8\sin x$，并证明方程变成$\sin 8x = \sin x$。

（c）求通解。在$[0, 2\pi)$中有多少个解？
:::

## 讨论一下

1. 计算器给出$\sin x = 0.3$的一个解。用草图说明其他解在哪里，以及为什么每个周期内有两个解。
2. 在@ex:teq-factor中，我们提出因式$\sin x$，而不是除以它。说明两者的区别，并再举一个因除法而丢失解的方程。
3. 一名学生把$\sin x = \frac12$的解写成$x = \frac{\pi}{6} + k\pi$。这个列表中哪些数不是解？找出一个正确的统一公式。
4. 项目：方程$\cos x = x$没有求解公式。画出$y = \cos x$和$y = x$的图像，并说明恰有一个解。在计算器中用弧度模式输入一个数，反复按余弦键。你看到了什么？把结果与你的草图比较。

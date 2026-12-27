---
title: 两列波合成一列波
---

两个音调相同的音叉同时发声。每个音叉使空气的振动都像相同周期的正弦波，但它们可能起始时间不同。叠加后的声音听起来是什么样子？在本节中，我们证明叠加后的结果仍然是一个相同周期的正弦波。三角恒等式告诉我们它的振幅和相位偏移。

## 正弦型表达

看$y = 3\sin x + 4\cos x$在@fig:afm-waves中的图像，其图形看起来像一个振幅为5、向左平移了一点的正弦波。我们现在证明它确实是一个这样的正弦波。

::: figure fig:afm-waves {fig=s19-afm-waves width=1}
$y = 3\sin x$和$y = 4\cos x$（虚线）的图像，以及它们的和$y = 3\sin x + 4\cos x$（实线）的图像。和是一个振幅为5、周期为$2\pi$的波。它的最高点在$x = \frac{\pi}{2} - \varphi \approx 0.64$处，此时$\cos\varphi = \frac35$，$\sin\varphi = \frac45$。
:::

::: theorem thm:afm-harmonic (由两个合成一个)
设$a$和$b$为不全为0的数，且设$R = \sqrt{a^2 + b^2}$。存在一个角$\varphi$，使得
$$ \cos\varphi = \frac{a}{R} \quad \text{and} \quad \sin\varphi = \frac{b}{R} , $$
并且对每一个 $x$
$$ a\sin x + b\cos x = R\sin(x + \varphi) . $$ {#eq:afm-harmonic}
:::

::: proof
点$\left(\frac{a}{R}, \frac{b}{R}\right)$在单位圆上，因为$\frac{a^2}{R^2} + \frac{b^2}{R^2} = \frac{a^2 + b^2}{R^2} = 1$。由第五章，单位圆上的每一点都是某个角的终边与单位圆的交点。设$\varphi$是这样的角，则$\cos\varphi = \frac{a}{R}$，$\sin\varphi = \frac{b}{R}$。由@thm:afm-addition，
$$ R\sin(x + \varphi) = R\sin x \cos\varphi + R\cos x \sin\varphi = a\sin x + b\cos x . $$
:::

@eq:afm-harmonic的右边是$a\sin x + b\cos x$的**正弦型形式**。由第七章，它的图像是$y = \sin x$的图像向左平移$\varphi$，并沿$y$轴方向伸缩为原来的$R$倍。所以和的振幅是$R = \sqrt{a^2 + b^2}$，周期是$2\pi$。

::: example ex:afm-sin-plus-cos (正弦加余弦)
当$\sin x + \cos x$时，有$a = b = 1$和$R = \sqrt2$。角$\varphi$满足$\cos\varphi = \sin\varphi = \frac{1}{\sqrt2}$，所以$\varphi = \frac{\pi}{4}$。因此$\sin x + \cos x = \sqrt2 \sin\left(x + \frac{\pi}{4}\right)$。$\sin x + \cos x$的最大值是$\sqrt2$，在$x = \frac{\pi}{4}$处取得。
:::

::: example ex:afm-root3 (向右平移)
将$\sqrt3 \sin x - \cos x$写成正弦型形式。这里$a = \sqrt3$、$b = -1$、$R = \sqrt{3 + 1} = 2$。我们需要$\cos\varphi = \frac{\sqrt3}{2}$和$\sin\varphi = -\frac12$。点$\left(\frac{\sqrt3}{2}, -\frac12\right)$对应角$-\frac{\pi}{6}$。所以
$$ \sqrt3 \sin x - \cos x = 2\sin\left(x - \frac{\pi}{6}\right) . $$
在$x = 0$处检查：左边是$-1$，右边是$2\sin\left(-\frac{\pi}{6}\right) = -1$。
:::

## 最大值与最小值

::: proposition prop:afm-max ($a\sin x + b\cos x$的取值范围)
设$a$和$b$为不全为0的数。$a\sin x + b\cos x$的值恰好是从$-\sqrt{a^2 + b^2}$到$\sqrt{a^2 + b^2}$的所有数。
:::

::: proof
由@thm:afm-harmonic，该表达式等于$R\sin(x + \varphi)$。当$x$取遍所有实数时，$x + \varphi$也取遍所有实数，正弦函数取遍从$-1$到1的所有值（第七章）。再乘以$R > 0$。
:::

::: example ex:afm-largest (和的最大值)
对$y = 3\sin x + 4\cos x$，得$R = 5$，所以$-5 \le y \le 5$。最大值5在$\sin(x + \varphi) = 1$时取得，即$x = \frac{\pi}{2} - \varphi$处，再加上$2\pi$的任意整数倍。这里$\cos\varphi = \frac35$，$\sin\varphi = \frac45$，所以$\varphi \approx 0.927$，$x \approx 0.644$，如@fig:afm-waves所示。

对最大值的猜测$3 + 4 = 7$是错误的：$\sin x$和$\cos x$永远不会在同一个$x$处等于1。
:::

同样的思路可以解诸如$3\sin x + 4\cos x = 2$的方程：它们化为$5\sin(x + \varphi) = 2$，这是第十二章会解的一类方程。

::: pitfall pit:afm-phase-quadrant ($\varphi$所在的象限)
两个条件$\cos\varphi = \frac{a}{R}$和$\sin\varphi = \frac{b}{R}$确定了角$\varphi$在单位圆上的点，因此确定了它所在的象限。仅条件$\tan\varphi = \frac{b}{a}$做不到这一点。对$-\sin x - \cos x$，它给出$\tan\varphi = 1$，但$\varphi = \frac{\pi}{4}$是错的。点$\left(-\frac{1}{\sqrt2}, -\frac{1}{\sqrt2}\right)$对应角$\frac{5\pi}{4}$，所以$-\sin x - \cos x = \sqrt2 \sin\left(x + \frac{5\pi}{4}\right)$。
:::

::: check chk:afm-one-wave
1. 将$\sin x - \cos x$写成谐波形式。
2. 求$5\sin x - 12\cos x$的最大值和最小值。
3. 将$\cos x - \sqrt3 \sin x$写成$R\sin(x + \varphi)$的形式，其中$R > 0$。
:::

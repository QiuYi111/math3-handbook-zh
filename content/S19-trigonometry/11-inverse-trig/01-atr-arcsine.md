---
title: 反正弦函数
---

正弦函数不是一一对应的：许多角度有相同的正弦值。根据S17的水平线检验（@thm:finv-horizontal-line），它在整个$\mathbb{R}$上没有反函数。我们像S17处理$x^2$（@prop:finv-quadratic）时那样，只保留定义域的一部分，使函数在这部分上是一一对应的。

## 定义域的一部分

我们要找这样一个区间：它包含较小的正角，并且在这区间上，正弦函数把$-1$到1的每个值都恰好取一次。区间$\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$满足要求。在这区间上，正弦函数从$-1$增加到1（@prop:wav-increasing），如@fig:atr-opening中的着色部分所示。因此，$[-1, 1]$中的每个数$y$都是这区间内恰好一个角的正弦值。

::: definition def:atr-arcsine (反正弦函数)
设$y$是一个满足$-1 \le y \le 1$的数。$y$的**反正弦**，记作$\arcsin y$，就是满足$x$的角。
$$ -\frac{\pi}{2} \le x \le \frac{\pi}{2} \qquad \text{and} \qquad \sin x = y . $$
函数$\arcsin$的定义域是$[-1, 1]$，值域是$\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$。它是正弦函数在$\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$上的反函数。
:::

方程$\sin x = y$有无穷多个解，$\arcsin y$是其中之一。它是**主值**：我们按固定规则选出的那个解，这里采用的规则是取位于$\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$的解。第12章由主值求出所有其他解。

::: example ex:atr-values (精确值)
$\arcsin\frac12 = \frac{\pi}{6}$，因为$\sin\frac{\pi}{6} = \frac12$和$\frac{\pi}{6}$位于$\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$内。角$\frac{5\pi}{6}$的正弦值为$\frac12$，但它不在该区间内。

$\arcsin\left(-\frac{\sqrt2}{2}\right) = -\frac{\pi}{4}$，因为$\sin\left(-\frac{\pi}{4}\right) = -\frac{\sqrt2}{2}$。答案是负的。角$\frac{5\pi}{4}$有相同的正弦值，但它不在该区间内。

$\arcsin 1 = \frac{\pi}{2}$、$\arcsin 0 = 0$和$\arcsin(-1) = -\frac{\pi}{2}$。数字$\arcsin 2$不存在，因为没有任何正弦值大于1。
:::

## 计算器的按钮

在大多数计算器上，反正弦键的标签是$\sin^{-1}$。这里的$-1$表示反函数，而不是幂。本书中我们写作$\arcsin$，而仅在计算器按键上标注$\sin^{-1}$。

::: example ex:atr-calculator (梯子)
对于开门的梯子，$\arcsin 0.8 \approx 0.9273$用弧度表示，或$53.13^\circ$用度表示。先设置计算器的模式。计算器的答案始终位于$-90^\circ$到$90^\circ$之间，或在弧度制下位于$-\frac{\pi}{2}$到$\frac{\pi}{2}$之间。
:::

::: pitfall pit:atr-reciprocal (反函数不是倒数)
函数$\arcsin$不是$\frac{1}{\sin}$。代入一个数值：$\arcsin 1 = \frac{\pi}{2} \approx 1.57$，但得到$\frac{1}{\sin 1} \approx 1.19$。式子$\sin^2 x$中的指数是一个幂，因此$\sin^{-1} x$看起来像$(\sin x)^{-1}$。这就是书中写作$\arcsin x$的原因。
:::

## 图像

由@thm:finv-mirror可知，反函数的图像是原函数图像关于直线$y = x$的镜像。@fig:atr-arcsine展示了这两个图像。

::: figure fig:atr-arcsine {fig=s19-atr-arcsine width=0.6}
正弦函数在$\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$上的图像及其关于虚线$y = x$的镜像，即$\arcsin$的图像。反正弦函数从$x = -1$处的$-\frac{\pi}{2}$增加到$x = 1$处的$\frac{\pi}{2}$。
:::

反正弦函数的图像关于原点对称。这是下一个规则。

::: proposition prop:atr-arcsine-odd (反正弦是奇函数)
对于$[-1, 1]$中的每一个$y$，都有$\arcsin(-y) = -\arcsin y$。
:::

::: proof
设 $x = \arcsin y$。则 $-x$也在 $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$中，且 $\sin(-x) = -\sin x = -y$。所以 $-x$是 $-y$的定义角，且 $\arcsin(-y) = -x$。
:::

## 约分规则

由@prop:finv-cancel可知，一个函数与其反函数相互抵消。对于反正弦函数，这表示：
$$ \sin(\arcsin y) = y \quad \text{for } -1 \le y \le 1 , \qquad \arcsin(\sin x) = x \quad \text{for } -\frac{\pi}{2} \le x \le \frac{\pi}{2} . $$ {#eq:atr-cancel}
第一条规则对每一个$y$成立，前提是$\arcsin y$存在。第二条规则仅在限定域内成立。

::: example ex:atr-outside (在区间之外)
求 $\arcsin\left(\sin\frac{5\pi}{6}\right)$。

角$\frac{5\pi}{6}$不在$\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$中，所以答案不是$\frac{5\pi}{6}$。我们有$\sin\frac{5\pi}{6} = \frac12$，又有$\arcsin\frac12 = \frac{\pi}{6}$。因此$\arcsin\left(\sin\frac{5\pi}{6}\right) = \frac{\pi}{6}$。
:::

::: pitfall pit:atr-cancel (反正弦函数并不总是能抵消正弦函数。)
规则$\arcsin(\sin x) = x$仅对$\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$中的$x$成立。对于其他的$x$，值$\arcsin(\sin x)$是该区间内与$x$正弦值相同的角。
:::

::: check chk:atr-arcsine
1. 求 $\arcsin\frac{\sqrt3}{2}$、$\arcsin\left(-\frac12\right)$ 和 $\arcsin\left(-1\right)$。
2. 求 $\sin\left(\arcsin 0.3\right)$ 和 $\arcsin\left(\sin\frac{2\pi}{3}\right)$。
3. 用计算器求$\arcsin 0.25$，单位为度和弧度。
:::

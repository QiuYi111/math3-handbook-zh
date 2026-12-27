---
title: 基本方程
---

一个**三角方程**是未知数出现在正弦、余弦或正切函数内部的方程，例如$\sin x = 0.3$或$\cos 2x = \sin x$。本节我们来解三个基本的三角方程。
$$ \sin x = a , \qquad \cos x = a , \qquad \tan x = a . $$
本章中，$x$以弧度为单位，$k$始终表示一个整数：$k = 0, \pm1, \pm2, \ldots$

## 正弦

在单位圆上，正弦为$a$的角，其对应点位于直线$y = a$上。当$-1 < a < 1$时，这条直线与圆交于两点，这两点关于$y$轴对称。其中一点对应角$\alpha = \arcsin a$，另一点对应角$\pi - \alpha$。图@fig:teq-circle(a)显示了这两点。

::: figure fig:teq-circle {fig=s19-teq-circle width=0.9}
(a) 直线 $y = a$ 与单位圆交于 $\alpha$ 和 $\pi - \alpha$ 对应的点。(b) 直线 $x = a$ 与单位圆交于 $\beta$ 和 $-\beta$ 对应的点。
:::

::: theorem thm:teq-sine ($\sin x = a$的所有解)
设$-1 \le a \le 1$，且设$\alpha = \arcsin a$。则$\sin x = a$当且仅当
$$ x = \alpha + 2k\pi \qquad \text{or} \qquad x = \pi - \alpha + 2k\pi $$ {#eq:teq-sine}
其中$k$为整数。若$a > 1$或$a < -1$，方程无解。
:::

::: proof
@eq:teq-sine中的数是解，因为$\sin(\pi - \alpha) = \sin\alpha = a$，且正弦的周期是$2\pi$。

现在设$x$为任意一个解。存在整数$k$，使得$y = x - 2k\pi$落在区间$\left[-\frac{\pi}{2}, \frac{3\pi}{2}\right)$内，且满足$\sin y = a$。若$y \le \frac{\pi}{2}$，则由反正弦的定义可知$y = \alpha$。若$y > \frac{\pi}{2}$，则$\pi - y$位于$\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$内，且满足$\sin(\pi - y) = \sin y = a$。因此$\pi - y = \alpha$，且$y = \pi - \alpha$。在两种情况下，$x = y + 2k\pi$都具有形式@eq:teq-sine。
:::

这两个解集就是方程的**通解**：一个含整数$k$的公式，给出全部解，且没有别的解。

::: example ex:teq-half (方程 $\sin x = \frac12$)
这里 $\alpha = \arcsin\frac12 = \frac{\pi}{6}$。所以通解是
$$ x = \frac{\pi}{6} + 2k\pi \qquad \text{or} \qquad x = \frac{5\pi}{6} + 2k\pi . $$
取$k = 0$，在$[0, 2\pi)$中得到两个解$\frac{\pi}{6}$和$\frac{5\pi}{6}$。取$k = -1$，得到$-\frac{11\pi}{6}$和$-\frac{7\pi}{6}$。
:::

::: example ex:teq-calculator (计算器的一个数值)
解$\sin x = 0.3$。计算器给出$\alpha = \arcsin 0.3 \approx 0.3047$。所以$x \approx 0.3047 + 2k\pi$或$x \approx 2.8369 + 2k\pi$。用度数表示，为$x \approx 17.46^\circ + 360^\circ k$或$x \approx 162.54^\circ + 360^\circ k$。
:::

::: pitfall pit:teq-one-family (第二组解)
计算器仅给出$\alpha$。若就此停止，会丢失解$\pi - \alpha + 2k\pi$。画出正弦曲线与直线$y = a$的草图可知，每个周期内有两个解，除非$a = \pm1$。
:::

当$a = 1$、$a = 0$或$a = -1$时，两组解可以合并写成一个：
$$ \sin x = 1 \iff x = \frac{\pi}{2} + 2k\pi , \qquad \sin x = 0 \iff x = k\pi , \qquad \sin x = -1 \iff x = -\frac{\pi}{2} + 2k\pi . $$

## 余弦

余弦为$a$的角，其对应点都在直线$x = a$上。这条线是竖直的，它与圆的两个交点关于$x$轴对称，如图@fig:teq-circle(b)所示。因此第二个解是$-\beta$，而不是$\pi - \beta$。

::: theorem thm:teq-cosine ($\cos x = a$的所有解)
设$-1 \le a \le 1$，且设$\beta = \arccos a$。则$\cos x = a$当且仅当
$$ x = \beta + 2k\pi \qquad \text{or} \qquad x = -\beta + 2k\pi , $$ {#eq:teq-cosine}
即$x = \pm\beta + 2k\pi$。若$a > 1$或$a < -1$，方程无解。
:::

::: proof
余弦是偶函数，所以$\cos(-\beta) = \cos\beta = a$，其周期是$2\pi$。因此，@eq:teq-cosine中的数值是解。设$x$为任意一个解，选择$k$使得$y = x - 2k\pi$位于$(-\pi, \pi]$内。若$y \ge 0$，则由反余弦的定义得$y = \beta$。若$y < 0$，则$-y$在$(0, \pi)$内且$\cos(-y) = a$，所以$-y = \beta$。
:::

::: example ex:teq-cos (方程 $\cos x = -\frac12$)
这里$\beta = \arccos\left(-\frac12\right) = \frac{2\pi}{3}$，且$x = \pm\frac{2\pi}{3} + 2k\pi$。在$[0, 2\pi)$中，解为$\frac{2\pi}{3}$和$-\frac{2\pi}{3} + 2\pi = \frac{4\pi}{3}$。
:::

## 正切

正切的周期是$\pi$，在$\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$上每个值各取一次（@thm:wav-tangent）。因此列出一组解就够了。

::: theorem thm:teq-tangent ($\tan x = a$的所有解)
对每一个实数$a$，$\tan x = a$当且仅当$x = \arctan a + k\pi$，其中$k$为一个整数。
:::

::: proof
这些数是解，因为正切的周期是$\pi$。若$\tan x = a$，取$k$，使$y = x - k\pi$落在$\left(-\frac{\pi}{2}, \frac{\pi}{2}\right]$内。$y = \frac{\pi}{2}$不可能成立，因为$\tan x$存在。所以$y$在$\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$内，且$\tan y = a$，从而$y = \arctan a$。
:::

::: example ex:teq-tan (方程 $\tan x = -1$)
通解为 $x = -\frac{\pi}{4} + k\pi$。在 $[0, 2\pi)$ 中，解为 $\frac{3\pi}{4}$ 和 $\frac{7\pi}{4}$，对应 $k = 1$ 和 $k = 2$。
:::

::: check chk:teq-basic
1. 求$\cos x = \frac{\sqrt2}{2}$及$\tan x = \sqrt3$的通解。
2. 求$\sin x = -\frac{\sqrt3}{2}$的通解，以及$[0, 2\pi)$中的解。
3. 为什么$\cos x = 1.5$无解？草图如何显示这一点？
:::

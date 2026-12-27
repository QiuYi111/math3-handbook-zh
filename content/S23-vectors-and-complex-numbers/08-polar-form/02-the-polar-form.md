---
title: 极坐标形式
---

设$z = a + bi \ne 0$，令$r = |z|$，并设$\theta$是$z$的一个辐角。由@def:polar-argument得$a = r\cos\theta$，同时$b = r\sin\theta$。因此，只用一个数的距离和方向就能写出$z$。

::: definition def:polar-form (极坐标形式)
设$z \ne 0$为一个模为$r = |z|$、辐角为$\theta$的复数。表达式
$$ z = r(\cos\theta + i\sin\theta) $$ {#eq:polar-form}
是$z$的**极坐标形式**。
:::

::: lean def:polar-form
:::

$r$和$\theta$是点$z$的极坐标。在极坐标形式中，因子$r$为正，余弦和正弦中的角都是同一个$\theta$。每个$z \ne 0$都有许多极坐标形式，每个辐角对应一种。当我们取$\theta = \arg z$时，就得到其中一种，称为用主辐角表示的极坐标形式。数$0$没有极坐标形式，因为它没有辐角。

## 由一种形式转化为另一种形式

从极坐标形式化为形式$a + bi$，计算$a = r\cos\theta$和$b = r\sin\theta$。从$a + bi$化为极坐标形式，计算$r = \sqrt{a^2 + b^2}$，并由象限和@eq:polar-arg-formula确定辐角。

::: example ex:polar-convert
将$z = -\sqrt{3} + i$化为极坐标形式。模是$r = \sqrt{3 + 1} = 2$。该数位于第二象限，具有$a < 0$和$b > 0$。所以$\arg z = \arctan(-1/\sqrt{3}) + \pi = -\pi/6 + \pi = 5\pi/6$（@fig:polar-form-convert）。因此
$$ -\sqrt{3} + i = 2\left(\cos\frac{5\pi}{6} + i\sin\frac{5\pi}{6}\right). $$

另一种方法：$4\left(\cos\left(-\frac{2\pi}{3}\right) + i\sin\left(-\frac{2\pi}{3}\right)\right) = 4\left(-\frac{1}{2} - \frac{\sqrt{3}}{2}\,i\right) = -2 - 2\sqrt{3}\,i$。
:::

::: figure fig:polar-form-convert {fig=s23-polar-form-convert width=0.6}
这个数$z = -\sqrt{3} + i$。直角三角形的两条直角边为$\sqrt{3}$和$1$，与负实轴形成角度$\pi/6$，因此$\arg z = \pi - \pi/6 = 5\pi/6$。模为$r = 2$。
:::

对于角度$\pi/6$、$\pi/4$和$\pi/3$及其倍数，正弦和余弦值是精确的。对于其他数值，计算器给出小数：$3 + 4i = 5(\cos\theta + i\sin\theta)$，其中$\theta = \arctan(4/3) \approx 0.927$。

## 两个极坐标形式何时相等？

两种极坐标形式可能看起来不同却得到相同的数值。下一命题精确说明了这种情况。

::: proposition prop:polar-equal (极坐标形式相等)
设 $r > 0$ 和 $s > 0$。则 $r(\cos\alpha + i\sin\alpha) = s(\cos\beta + i\sin\beta)$ 当且仅当 $r = s$ 且 $\alpha - \beta = 2\pi k$ 对某个整数 $k$ 成立。
:::

::: proof
$r(\cos\alpha + i\sin\alpha)$的模是$\sqrt{r^2\cos^2\alpha + r^2\sin^2\alpha} = r$。所以相等的数对应$r = s$。然后$\cos\alpha = \cos\beta$和$\sin\alpha = \sin\beta$，因此$\alpha$和$\beta$是同一个数的辐角。由第1节可知，它们相差$2\pi k$。反之，若$r = s$和$\alpha = \beta + 2\pi k$，则余弦和正弦分别相等。
:::

::: lean prop:polar-equal
:::

所以，一个数有一个模，而它的辐角可以相差$2\pi$的整数倍。这就是下一节所需的全部内容。

## 不是极坐标形式的表达式

带有负因子，或在$i\sin$前有减号的表达式，并不是极坐标形式。要改写它，使用$\cos(\theta + \pi) = -\cos\theta$、$\sin(\theta + \pi) = -\sin\theta$、$\cos(-\theta) = \cos\theta$和$\sin(-\theta) = -\sin\theta$。

::: example ex:polar-not-polar
表达式$-2\left(\cos\frac{\pi}{6} + i\sin\frac{\pi}{6}\right)$含有负因子$-2$。旋转角度$\pi$会改变两个符号，因此它是$2\left(\cos\frac{7\pi}{6} + i\sin\frac{7\pi}{6}\right)$。用主值辐角时，它是$2\left(\cos\left(-\frac{5\pi}{6}\right) + i\sin\left(-\frac{5\pi}{6}\right)\right)$。

表达式$3\left(\cos\frac{\pi}{5} - i\sin\frac{\pi}{5}\right)$有一个负号。它是$3\left(\cos\left(-\frac{\pi}{5}\right) + i\sin\left(-\frac{\pi}{5}\right)\right)$。
:::

第二个例子是共轭。如果 $z = r(\cos\theta + i\sin\theta)$，那么
$$ \overline{z} = r(\cos\theta - i\sin\theta) = r\big(\cos(-\theta) + i\sin(-\theta)\big). $$ {#eq:polar-conjugate}
在实轴上的反射保持模不变，并改变辐角的符号，正如第七章所述。同样地，$-z = r\big(\cos(\theta + \pi) + i\sin(\theta + \pi)\big)$：相反数是$z$旋转半圈。

对于主值辐角，$\arg \overline{z} = -\arg z$适用于所有不是负实数的$z$。对于负实数$z$，$\overline{z} = z$，且$\arg \overline{z} = \pi$，而不是$-\pi$。

::: check chk:polar-form
1. 写出 $1 + i$、$-3$ 和 $-2i$ 的极坐标形式，使用主辐角。
2. 将$6\left(\cos\frac{\pi}{3} + i\sin\frac{\pi}{3}\right)$写成$a + bi$的形式。
3. $3\left(\cos\frac{\pi}{4} - i\sin\frac{\pi}{4}\right)$是极坐标形式吗？如果不是，请重新写出。
4. 设 $z = 2\left(\cos\frac{\pi}{5} + i\sin\frac{\pi}{5}\right)$。给出 $\overline{z}$ 和 $-z$ 的极坐标形式。
:::

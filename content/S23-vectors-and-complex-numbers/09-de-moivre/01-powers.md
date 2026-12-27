---
title: 复数的幂
---

对于复数$z$和正整数$n$，幂$z^n$是$n$个因子$z$的乘积。和实数一样，$z^0 = 1$；当$z \ne 0$时，负幂$z^{-n}$为$1/z^n$。通常的规则$z^m z^n = z^{m + n}$和$(z^m)^n = z^{mn}$对整数$m$和$n$成立，证明与实数时相同。

## 公式

@thm:polar-product将模相乘，并将辐角相加。乘方是把同一个数连乘若干次。

::: theorem thm:moivre-formula (棣莫弗公式)
设$z = r(\cos\theta + i\sin\theta)$，其中$r > 0$。对每个整数$n$，
$$ z^n = r^n(\cos n\theta + i\sin n\theta). $$ {#eq:moivre-power}
特别地，$(\cos\theta + i\sin\theta)^n = \cos n\theta + i\sin n\theta$。
:::

第二个公式，即情形$r = 1$，称为**棣莫弗公式**。证明思路：对$n \ge 0$进行关于$n$的归纳，步骤中使用@thm:polar-product，然后对负数$n$应用商法则。

::: proof
对于$n = 0$两边都是$1$。设该公式对某个$n \ge 0$成立。由@thm:polar-product，
$$ z^{n + 1} = z^n \cdot z = r^n(\cos n\theta + i\sin n\theta) \cdot r(\cos\theta + i\sin\theta) = r^{n + 1}\big(\cos(n + 1)\theta + i\sin(n + 1)\theta\big). $$
所以该公式对所有 $n \ge 0$ 成立。

现在令 $n = -m$与$m > 0$。则 $z^m = r^m(\cos m\theta + i\sin m\theta)$，且由 @prop:polar-quotient，
$$ z^{-m} = \frac{1}{z^m} = r^{-m}\big(\cos(-m\theta) + i\sin(-m\theta)\big). $$
这就是$n = -m$时的@eq:moivre-power。
:::

::: lean thm:moivre-formula
:::

所以，要把一个数取$n$次幂，就将它的模取$n$次幂，并把辐角乘以$n$。角$n\theta$是$z^n$的一个辐角，但通常不是主辐角。

::: example ex:moivre-powers
对于$\sqrt{3} + i = 2\left(\cos\frac{\pi}{6} + i\sin\frac{\pi}{6}\right)$，
$$ (\sqrt{3} + i)^6 = 2^6(\cos\pi + i\sin\pi) = -64. $$
对于$1 - i = \sqrt{2}\left(\cos\left(-\frac{\pi}{4}\right) + i\sin\left(-\frac{\pi}{4}\right)\right)$和$n = -4$，我们得到$(\sqrt{2})^{-4}(\cos\pi + i\sin\pi) = -\frac{1}{4}$。验证：$(1 - i)^2 = -2i$，所以$(1 - i)^4 = (-2i)^2 = -4$。
:::

## 单位圆上的幂

当$|z| = 1$时，$z$的所有幂都在单位圆上，且每乘一次就再转过一步。

::: example ex:moivre-unit-powers
设$w = \cos 40^\circ + i\sin 40^\circ$。它的幂$w$、$w^2$、$w^3$等，每次转$40^\circ$（@fig:moivre-powers-unit）。因为$9 \cdot 40^\circ = 360^\circ$，
$$ w^9 = \cos 360^\circ + i\sin 360^\circ = 1. $$
所以$w^{10} = w$，$w^{11} = w^2$，各次幂以周期$9$重复。九个数$1, w, \dots, w^8$是一个正九边形的顶点。第十章研究这类数。
:::

::: figure fig:moivre-powers-unit {fig=s23-moivre-powers-unit width=0.5}
$w = \cos 40^\circ + i\sin 40^\circ$的幂。每乘一次，就再转$40^\circ$，且$w^9 = 1$。这些点是一个正九边形的顶点。
:::

::: remark rem:moivre-spiral
由@eq:moivre-power，$|z^n| = |z|^n$。若$|z| > 1$，幂沿螺旋线远离$0$。若$|z| = 1$，它们留在单位圆上。若$|z| < 1$，它们向$0$靠近（@fig:moivre-spiral）。
:::

::: figure fig:moivre-spiral {fig=s23-moivre-spiral width=0.95}
当$\arg z = 30^\circ$且模取三种值时，幂$z^0, z^1, \dots, z^{12}$。(a) $|z| = 1.1$：幂向外旋出。(b) $|z| = 1$：它们留在单位圆上。(c) $|z| = 0.9$：它们向$0$旋入。
:::

## 仅整数指数

::: pitfall pit:moivre-integer-only (仅整数指数)
@thm:moivre-formula适用于整数$n$。它对$n = 1/2$不给出唯一的值。例如，$1 = \cos 0 + i\sin 0$，也有$1 = \cos 2\pi + i\sin 2\pi$。把角减半，得到$\cos 0 + i\sin 0 = 1$和$\cos\pi + i\sin\pi = -1$。这两个数的平方都是$1$。角$\theta$和$\theta + 2\pi$得到同一个数，但$\theta/2$和$\theta/2 + \pi$得到不同的数。对整数$n$，这不会发生，因为$n\theta$和$n\theta + 2\pi n$得到同一个数。
:::

所以，一个数有两个平方根，还有更高次的根。第十章求出所有这些根。

::: check chk:moivre-powers
1. 计算 $\left(\cos\frac{\pi}{12} + i\sin\frac{\pi}{12}\right)^6$。
2. 计算 $(1 - i)^8$。
3. 计算 $\left(2\left(\cos\frac{\pi}{5} + i\sin\frac{\pi}{5}\right)\right)^{-5}$。
4. $(-1 + i)^{10}$是一个实数吗？
:::

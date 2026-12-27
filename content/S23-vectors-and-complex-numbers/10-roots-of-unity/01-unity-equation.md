---
title: 单位根
---

方程$z^2 = 1$有两个解：$1$和$-1$。方程$z^4 = 1$有四个解：$1$、$i$、$-1$和$-i$。例如$i^4 = (i^2)^2 = (-1)^2 = 1$。方程$z^n = 1$有多少个解？它们在平面上的什么位置？

## 用极坐标形式求解

一个解不能是$0$，因为$0^n = 0$。所以我们可以把它写成极坐标形式$z = r(\cos\theta + i\sin\theta)$，其中$r > 0$。由棣莫弗公式，
$$ z^n = r^n(\cos n\theta + i\sin n\theta). $$
数$1$的模为$1$，辐角为$0$。两个极坐标形式的数相等，当且仅当它们的模相同，且它们的辐角相差一个整数倍的$2\pi$（第八章）。因此，$z^n = 1$ 当且仅当
$$ r^n = 1 \quad\text{and}\quad n\theta = 2\pi k \text{ for an integer } k. $$
模$r$是一个正实数，而唯一满足$r^n = 1$的正实数是$r = 1$。角度是$\theta = \frac{2\pi k}{n}$。

所以所有解都在单位圆上，角度为$0, \frac{2\pi}{n}, \frac{4\pi}{n}, \dots$。从$k$的一个值到下一个值，角度增加$\frac{2\pi}{n}$。当$k = n$时，角度是$2\pi$，我们就回到了$k = 0$的顶点$1$。因此，$k = 0, 1, \dots, n - 1$给出所有解。它们给出$n$个不同的点，因为它们的角度都在区间$[0, 2\pi)$内，并且互不相同。

::: definition def:uni-root-of-unity (单位根)
设$n \ge 1$是正整数。满足$z^n = 1$的复数$z$是一个$n$次**单位根**。
:::

::: lean def:uni-root-of-unity
:::

“单位”是“一”的旧称。$1$之后的第一个$n$次单位根有自己的字母：
$$ \omega = \cos\frac{2\pi}{n} + i\sin\frac{2\pi}{n}. $$ {#eq:uni-omega}
由棣莫弗公式，$\omega$的各次幂为$\omega^k = \cos\frac{2\pi k}{n} + i\sin\frac{2\pi k}{n}$。这些正是我们求出的所有解。每乘以一次$\omega$，平面就绕$0$旋转角度$\frac{2\pi}{n}$（@fig:unity-powers）。

::: figure fig:unity-powers {fig=s23-unity-powers width=0.55}
八次单位根是$\omega = \cos\frac{2\pi}{8} + i\sin\frac{2\pi}{8}$的各次幂。每乘以一次$\omega$，就旋转$\frac{2\pi}{8} = 45^\circ$，转八次后得到$\omega^8 = 1$。
:::

::: theorem thm:uni-roots-of-unity (n次单位根)
设$n \ge 1$为整数，并设$\omega$如@eq:uni-omega所述。方程$z^n = 1$恰好有$n$个解。
$$ \omega^k = \cos\frac{2\pi k}{n} + i\sin\frac{2\pi k}{n}, \qquad k = 0, 1, \dots, n - 1. $$ {#eq:uni-roots}
这些解都在单位圆上。当$n \ge 3$时，它们是一个正$n$边形的顶点，其中一个顶点在$1$。
:::

::: proof
前面的计算表明，$z^n = 1$当且仅当$z = \cos\frac{2\pi k}{n} + i\sin\frac{2\pi k}{n}$，其中$k$为整数。它还表明，$k = 0, 1, \dots, n - 1$给出$n$个不同的数，并且这些就是全部解。由棣莫弗公式，这些数是$\omega^k$。

对于这个多边形，乘以$\omega$使平面绕$0$旋转$\frac{2\pi}{n}$（第八章）。对每个$k$，它把$\omega^k$变为$\omega^{k + 1}$；它把$\omega^{n - 1}$变为$\omega^n = 1$。所以它把多边形的每条边$1, \omega, \dots, \omega^{n - 1}$变为下一条边，并把每个角变为下一个角。旋转保持长度和角度不变。所以所有边相等，所有角相等，多边形是正多边形（@fig:unity-polygons）。
:::

::: lean thm:uni-roots-of-unity
:::

::: figure fig:unity-polygons {fig=s23-unity-polygons width=1.0}
$n$次单位根，$n = 3, 4, 5, 6$。在每幅图中，它们都是单位圆内接正多边形的顶点，其中一个顶点在$1$，下一个顶点是$\omega$。
:::

在第九章的指数形式中，$\omega = e^{2\pi i/n}$，$\omega^k = e^{2\pi i k/n}$。两种形式的意思相同：模$1$，辐角$\frac{2\pi k}{n}$。

::: example ex:uni-cube
当$n = 3$时，由@eq:uni-roots得
$$ 1, \qquad \omega = \cos\frac{2\pi}{3} + i\sin\frac{2\pi}{3} = -\frac{1}{2} + \frac{\sqrt{3}}{2}\,i, \qquad \omega^2 = -\frac{1}{2} - \frac{\sqrt{3}}{2}\,i. $$
不用角度也能验证这一点。由于$z^3 - 1 = (z - 1)(z^2 + z + 1)$，解是$1$和方程$z^2 + z + 1 = 0$的根。判别式是$-3$，$i\sqrt{3}$是它的一个平方根。所以二次求根公式给出$z = \frac{-1 \pm i\sqrt{3}}{2}$，同样是这两个数。它们是等边三角形的顶点，如@fig:unity-polygons的第一幅图所示。
:::

::: example ex:uni-sixth
当$n = 6$时，$\omega = \cos 60^\circ + i\sin 60^\circ = \frac{1}{2} + \frac{\sqrt{3}}{2}\,i$。六个六次单位根是
$$ \pm 1, \qquad \pm\left(\frac{1}{2} + \frac{\sqrt{3}}{2}\,i\right), \qquad \pm\left(\frac{1}{2} - \frac{\sqrt{3}}{2}\,i\right). $$
这里$\omega^3 = \cos 180^\circ + i\sin 180^\circ = -1$，并且$\omega^{k + 3} = -\omega^k$。这六个点是@fig:unity-opening中六边形的顶点。
:::

## 幂与共轭

$\omega$的各次幂会重复：$\omega^n = 1$，所以$\omega^{k + n} = \omega^k\,\omega^n = \omega^k$。因此，$\omega^k$只取决于$k$除以$n$的余数。当$n = 6$时，$\omega^{20} = \omega^{18}\,\omega^2 = \omega^2$，因为$18 = 3 \cdot 6$。

::: proposition prop:uni-powers (单位根的法则)
设 $n \ge 1$，且设 $\omega$ 如 @eq:uni-omega 所述。

1. $\omega^j = 1$当且仅当$n$整除$j$。
2. 两个$n$次单位根的乘积是一个$n$次单位根。
3. 对每个$n$次单位根$z$，都有$\frac{1}{z} = \overline{z}$，并且这个数也是$n$次单位根。特别地，$\overline{\omega^k} = \omega^{n - k}$。
:::

::: proof
1. 由@eq:uni-roots，$\omega^j = \cos\frac{2\pi j}{n} + i\sin\frac{2\pi j}{n}$，而它等于$1$当且仅当$\frac{2\pi j}{n}$是$2\pi$的整数倍，也就是$\frac{j}{n}$是整数时。

2. 如果$z^n = 1$和$w^n = 1$，那么$(zw)^n = z^n w^n = 1$。

3. 单位根的模是$1$，所以$z\overline{z} = |z|^2 = 1$和$\frac{1}{z} = \overline{z}$。另外，$\overline{z}^{\,n} = \overline{z^n} = \overline{1} = 1$。最后，$\omega^k\,\omega^{n - k} = \omega^n = 1$，所以$\omega^{n - k} = \frac{1}{\omega^k} = \overline{\omega^k}$。
:::

::: lean prop:uni-powers
:::

第3条说明，$n$次单位根成对共轭出现，关于实轴对称。一个单位根如果等于它自己的共轭，它就是实数。实数单位根是$1$，当$n$为偶数时还有$-1$。

::: pitfall pit:uni-real-root (不要对两边开实数方根)
由$z^4 = 1$不能推出$z = 1$或$z = -1$。那两个只是实数解。规则“两边开四次方”来自实数范围，在实数中$x^4 = 1$有两个解。在复数中，$z^4 = 1$有四个解，而$i$和$-i$会被这条规则丢掉。
:::

::: pitfall pit:uni-count (每个根只数一次)
$k = 0, 1, \dots, n$时的角度$\frac{2\pi k}{n}$共有$n + 1$个值，但$k = n$和$k = 0$给出同一个点。共有$n$个根，不是$n + 1$个。画个图会有帮助：这个多边形有$n$个顶点。
:::

::: check chk:uni-roots
1. 把八次单位根写成$a + bi$的形式。
2. 若$n = 5$，把$\omega^{12}$、$\omega^{-1}$和$\overline{\omega^2}$都写成$\omega^k$的形式，其中$0 \le k \le 4$。
3. $-i$是六次单位根吗？它是十二次单位根吗？
:::

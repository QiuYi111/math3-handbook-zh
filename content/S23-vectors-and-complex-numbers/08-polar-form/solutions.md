---
title: 答案与解法
---

## 自我检测

::: answer chk:polar-argument
1. $\arg(3i) = \pi/2$，$\arg(-5) = \pi$和$\arg(1 - i) = -\pi/4$。
2. 这里 $a < 0$ 和 $b > 0$，所以 $\arg z = \arctan(-\sqrt{3}) + \pi = -\pi/3 + \pi = 2\pi/3$。
3. 不对。$-\pi$是$-2$的一个辐角，但它不在$(-\pi, \pi]$中。主辐角是$\arg(-2) = \pi$。
4. 例如 $\pi/2$、$5\pi/2$ 和 $-3\pi/2$。
:::

::: answer chk:polar-form
1. $1 + i = \sqrt{2}\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right)$，$-3 = 3(\cos\pi + i\sin\pi)$和$-2i = 2\left(\cos\left(-\frac{\pi}{2}\right) + i\sin\left(-\frac{\pi}{2}\right)\right)$。
2. $6\left(\frac{1}{2} + \frac{\sqrt{3}}{2}\,i\right) = 3 + 3\sqrt{3}\,i$.
3. 不，因为有负号。它是 $3\left(\cos\left(-\frac{\pi}{4}\right) + i\sin\left(-\frac{\pi}{4}\right)\right)$。
4. $\overline{z} = 2\left(\cos\left(-\frac{\pi}{5}\right) + i\sin\left(-\frac{\pi}{5}\right)\right)$和$-z = 2\left(\cos\frac{6\pi}{5} + i\sin\frac{6\pi}{5}\right)$。取主辐角，$-z = 2\left(\cos\left(-\frac{4\pi}{5}\right) + i\sin\left(-\frac{4\pi}{5}\right)\right)$。
:::

::: answer chk:polar-product
1. $6\left(\cos\frac{\pi}{2} + i\sin\frac{\pi}{2}\right) = 6i$.
2. $|3 + 4i| \cdot |5 - 12i| = 5 \cdot 13 = 65$.
3. 乘以$-2$就是绕$0$旋转半圈，再伸缩$2$倍。乘以$3i$就是逆时针旋转四分之一圈，再伸缩$3$倍。
4. $\arg z + \arg w = -\pi/2 - \pi/2 = -\pi$。但是$zw = (-i)^2 = -1$，所以$\arg(zw) = \pi$。这两个角相差$2\pi$。
:::

::: answer chk:polar-rotations
1. $3\left(\cos\frac{\pi}{3} + i\sin\frac{\pi}{3}\right) = \frac{3}{2} + \frac{3\sqrt{3}}{2}\,i$.
2. 绕$1$旋转半圈把$z$变成$2 \cdot 1 - z = 2 - (2 + i) = -i$。
3. 由$a = 0$与$b = 2$得：$b + i(b - a) = 2 + 2i$和$a + i(b - a) = 2i$。
:::

## 练习题

::: solution exr:polar-args-basic
（a）$0$。（b）$-\pi/2$。（c）第二象限：$\arctan(-1) + \pi = 3\pi/4$。（d）第四象限，$a > 0$：$\arctan(-1/\sqrt{3}) = -\pi/6$。（e）第三象限：$\arctan\sqrt{3} - \pi = \pi/3 - \pi = -2\pi/3$。
:::

::: solution exr:polar-to-cartesian
(a) $\sqrt{2} + \sqrt{2}\,i$. (b) $-3$. (c) $4\left(\frac{\sqrt{3}}{2} - \frac{1}{2}\,i\right) = 2\sqrt{3} - 2i$. (d) $-\frac{1}{2} + \frac{\sqrt{3}}{2}\,i$.
:::

::: solution exr:polar-to-polar
(a) $5\left(\cos\frac{\pi}{2} + i\sin\frac{\pi}{2}\right)$. (b) $2(\cos\pi + i\sin\pi)$. (c) $\sqrt{2}\left(\cos\left(-\frac{\pi}{4}\right) + i\sin\left(-\frac{\pi}{4}\right)\right)$. (d) $2\left(\cos\frac{2\pi}{3} + i\sin\frac{2\pi}{3}\right)$.

模是 $\sqrt{27 + 9} = 6$。该数位于第三象限，所以辐角是 $\arctan\frac{1}{\sqrt{3}} - \pi = \frac{\pi}{6} - \pi = -\frac{5\pi}{6}$。因此 $-3\sqrt{3} - 3i = 6\left(\cos\left(-\frac{5\pi}{6}\right) + i\sin\left(-\frac{5\pi}{6}\right)\right)$。
:::

::: solution exr:polar-multiply-basic
$zw = 8\left(\cos\frac{\pi}{3} + i\sin\frac{\pi}{3}\right) = 4 + 4\sqrt{3}\,i$，因为$\frac{\pi}{12} + \frac{\pi}{4} = \frac{\pi}{3}$。并且$w/z = 2\left(\cos\frac{\pi}{6} + i\sin\frac{\pi}{6}\right) = \sqrt{3} + i$，因为$\frac{\pi}{4} - \frac{\pi}{12} = \frac{\pi}{6}$。
:::

::: solution exr:polar-times-i-basic
$iz = -5 + 2i$，即逆时针旋转四分之一圈。$-z = -2 - 5i$，即旋转半圈。$-iz = 5 - 2i$，即顺时针旋转四分之一圈。这四个点是中心为$0$的正方形的顶点。
:::

::: solution exr:polar-arg-traps
（a）在本书中$\arg(-i) = -\pi/2$和$\arg(-1 - i) = -3\pi/4$。若用范围$[0, 2\pi)$，则为$3\pi/2$和$5\pi/4$。

（b）复数$-2 - 2\sqrt{3}\,i$位于第三象限，但$\arctan\sqrt{3} = \pi/3$是第一象限的角。反正切给出的是相反数$2 + 2\sqrt{3}\,i$的方向。由@eq:polar-arg-formula，正确值是$\pi/3 - \pi = -2\pi/3$。

（c）由@ex:polar-convert，有$\arg z = 5\pi/6$，所以$\arg z + \arg w = 5\pi/3$。乘积是$zw = 3 - 2\sqrt{3}\,i + i^2 = 2 - 2\sqrt{3}\,i$。它位于第四象限，$\arg(zw) = \arctan(-\sqrt{3}) = -\pi/3$。这两个角相差$5\pi/3 - (-\pi/3) = 2\pi$。

（d）对于负实数，有$\overline{z} = z$和$\arg \overline{z} = \pi$，但$-\arg z = -\pi$不成立。对其他每个$z \ne 0$，由@eq:polar-conjugate可知$-\arg z$是$\overline{z}$的一个辐角，并且它落在$(-\pi, \pi)$中。
:::

::: solution exr:polar-not-polar
（a）旋转半圈去掉负号：$3\left(\cos\frac{6\pi}{5} + i\sin\frac{6\pi}{5}\right)$。取主辐角时为$\frac{6\pi}{5} - 2\pi = -\frac{4\pi}{5}$，所以结果是$3\left(\cos\left(-\frac{4\pi}{5}\right) + i\sin\left(-\frac{4\pi}{5}\right)\right)$。

(b) $2\left(\cos\left(-\frac{\pi}{7}\right) + i\sin\left(-\frac{\pi}{7}\right)\right)$.

（c）$\sin\frac{\pi}{3} = \cos\frac{\pi}{6}$和$\cos\frac{\pi}{3} = \sin\frac{\pi}{6}$，所以这个数是$4\left(\cos\frac{\pi}{6} + i\sin\frac{\pi}{6}\right)$。
:::

::: solution exr:polar-exact-cos
展开后：$(\sqrt{3} + i)(1 + i) = \sqrt{3} + \sqrt{3}\,i + i - 1 = (\sqrt{3} - 1) + (\sqrt{3} + 1)i$。极坐标形式为$\sqrt{3} + i = 2\left(\cos\frac{\pi}{6} + i\sin\frac{\pi}{6}\right)$和$1 + i = \sqrt{2}\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right)$，因此乘积为$2\sqrt{2}\left(\cos\frac{5\pi}{12} + i\sin\frac{5\pi}{12}\right)$。比较实部和虚部：
$$ \cos\frac{5\pi}{12} = \frac{\sqrt{3} - 1}{2\sqrt{2}} = \frac{\sqrt{6} - \sqrt{2}}{4}, \qquad \sin\frac{5\pi}{12} = \frac{\sqrt{3} + 1}{2\sqrt{2}} = \frac{\sqrt{6} + \sqrt{2}}{4}. $$
:::

::: solution exr:polar-modulus-product
乘积的模等于各因子的模之积，商的模等于被除数的模除以除数的模。取$|1 + 2i| = \sqrt{5}$、$|3 - 4i| = 5$和$|2 - i| = \sqrt{5}$，得到$\dfrac{(\sqrt{5})^3 \cdot 5}{(\sqrt{5})^2} = 5\sqrt{5}$。
:::

::: solution exr:polar-rotate-point
这里 $z - c = 3 - i$，模长为 $\sqrt{10}$。

（a）$i(3 - i) = 1 + 3i$，所以 $z' = 2 + 5i$。

（b）$-(3 - i) = -3 + i$，所以 $z' = -2 + 3i$。

（c）$\left(\frac{1}{2} + \frac{\sqrt{3}}{2}\,i\right)(3 - i) = \frac{3 + \sqrt{3}}{2} + \frac{3\sqrt{3} - 1}{2}\,i$，所以 $z' = \frac{5 + \sqrt{3}}{2} + \frac{3 + 3\sqrt{3}}{2}\,i$。

每种情况中，$z' - c$是$z - c$倍的一个模为$1$的数，所以$|z' - c| = \sqrt{10}$。
:::

::: solution exr:polar-square
这里$b - a = 3 + i$，并且$i(b - a) = -1 + 3i$。从$a$到$b$的箭头左侧的正方形，顶点是$b + i(b - a) = 3 + 5i$和$a + i(b - a) = 4i$。右侧的正方形，顶点是$b - i(b - a) = 5 - i$和$a - i(b - a) = 2 - 2i$。
:::

::: solution exr:polar-region
（a）从$0$出发、夹角为$\pi/3$的射线（不含点$0$）。其反向射线的主辐角为$\pi/3 - \pi = -2\pi/3$，因此不属于该集合。

（b）圆环的一部分：到$0$距离在$1$和$2$之间的点，以及角度在$\pi/4$和$3\pi/4$之间的两条射线之间的部分，包含边界。

（c）满足$\pi/2 < \arg z \le \pi$的点：不含虚轴的第二象限，连同负实轴。
:::

::: hint exr:polar-arg-sum-rule
实部为正的数其主辐角在$(-\pi/2, \pi/2)$。
:::

::: solution exr:polar-arg-sum-rule
$\arg z$和$\arg w$都在$(-\pi/2, \pi/2)$中，所以它们的和在$(-\pi, \pi)$中。根据@cor:polar-mod-arg，这个和是$zw$的一个辐角。主辐角是$(-\pi, \pi]$中唯一的辐角，所以$\arg(zw) = \arg z + \arg w$。

以这个例子说明：设$z = 1 + i$和$w = -\sqrt{3} + i$，其中$\arg z = \pi/4$和$\arg w = 5\pi/6$。和是$13\pi/12 > \pi$。乘积是$zw = (-1 - \sqrt{3}) + (1 - \sqrt{3})i$，位于第三象限，$\arg(zw) = 13\pi/12 - 2\pi = -11\pi/12$。
:::

::: hint exr:polar-two-rotations
用@eq:polar-rotate-about把两个旋转都写出来，再把第一个旋转的结果代入第二个。绕$c$旋转半圈把$z$变成$2c - z$。
:::

::: solution exr:polar-two-rotations
（a）第一次旋转把$z$变成$iz$。第二次旋转把$p$变成$1 + i(p - 1)$。合起来，$z$变成$1 + i(iz - 1) = 1 - z - i = -z + (1 - i)$。

（b）绕$c$旋转半圈把$z$变成$2c - z$。这正是（a）中的映射在$2c = 1 - i$时的情形，所以$c = \frac{1}{2} - \frac{1}{2}\,i$。两次旋转的角度相加得$\pi/2 + \pi/2 = \pi$，就像两次都绕$0$旋转一样，但中心移动了。
:::

::: hint exr:polar-equilateral-test
三角形是等边三角形，当且仅当$w = uz$或$w = \overline{u}z$，其中$u = \cos\frac{\pi}{3} + i\sin\frac{\pi}{3}$。证明$u$和$\overline{u}$是$t^2 - t + 1 = 0$的两个根，并令$t = w/z$。
:::

::: solution exr:polar-equilateral-test
首先，三角形 $0$、$z$、$w$是等边三角形，当且仅当$w = uz$或$w = \overline{u}z$。若$w = uz$，则$|w| = |z|$且$|w - z| = |u - 1|\,|z| = |z|$，因为$u - 1 = -\frac{1}{2} + \frac{\sqrt{3}}{2}\,i$的模为$1$。情形$w = \overline{u}z$同理。反过来，在等边三角形中，$0$处的角为$\pi/3$，且$|w| = |z|$，所以$w$是将$z$绕$0$旋转$\pi/3$或$-\pi/3$得到的。

接下来，$u + \overline{u} = 2\cos\frac{\pi}{3} = 1$且$u\overline{u} = |u|^2 = 1$。所以$(t - u)(t - \overline{u}) = t^2 - t + 1$，而$t^2 - t + 1 = 0$的根恰好是$u$和$\overline{u}$。令$t = w/z$并乘以$z^2 \ne 0$：$w = uz$或$w = \overline{u}z$，当且仅当$w^2 - zw + z^2 = 0$。
:::

::: hint exr:polar-cosine-rule
使用$|p|^2 = p\,\overline{p}$，以及$q + \overline{q} = 2\operatorname{Re} q$，作用于$q = z\overline{w}$。
:::

::: solution exr:polar-cosine-rule
我们有 $|z + w|^2 = (z + w)(\overline{z} + \overline{w}) = z\overline{z} + w\overline{w} + z\overline{w} + \overline{z}w$。这里 $z\overline{z} = r^2$ 和 $w\overline{w} = s^2$。数 $\overline{z}w$ 是 $z\overline{w}$ 的共轭，因此最后两项相加得 $2\operatorname{Re}(z\overline{w})$。由 @eq:polar-conjugate 和 @thm:polar-product，得 $z\overline{w} = rs\big(\cos(\alpha - \beta) + i\sin(\alpha - \beta)\big)$，所以 $\operatorname{Re}(z\overline{w}) = rs\cos(\alpha - \beta)$。

这是第3章中$\lVert \mathbf{u} + \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 + \lVert \mathbf{v} \rVert^2 + 2\,\mathbf{u} \cdot \mathbf{v}$的@thm:dot-cosine，因为$\alpha - \beta$是$z$和$w$的箭头之间的一个角。
:::

::: hint exr:polar-arctan-sum
因为$\operatorname{Re}(2 + i) > 0$，所以$\arg(2 + i) = \arctan\frac{1}{2}$。然后使用@exr:polar-arg-sum-rule。
:::

::: solution exr:polar-arctan-sum
$(2 + i)(3 + i) = 6 + 2i + 3i + i^2 = 5 + 5i$，所以$\arg\big((2 + i)(3 + i)\big) = \pi/4$。两个因子的实部都为正，且$\arg(2 + i) = \arctan\frac{1}{2}$、$\arg(3 + i) = \arctan\frac{1}{3}$。由@exr:polar-arg-sum-rule，得$\arctan\frac{1}{2} + \arctan\frac{1}{3} = \arg(5 + 5i) = \frac{\pi}{4}$。
:::

::: hint exr:polar-napoleon
让角点$a$、$b$、$c$按逆时针方向依次排列，且设$v = \cos\left(-\frac{\pi}{3}\right) + i\sin\left(-\frac{\pi}{3}\right)$。在边$ab$上的外三角形，其第三个顶点为$a + v(b - a)$，该外三角形的中心是其三个顶点的平均值。计算这三个中心，并检验其构成三角形的两条边所满足的条件@exr:polar-equilateral-test。事实$v^2 = v - 1$和$v^3 = -1$可提供帮助。
:::

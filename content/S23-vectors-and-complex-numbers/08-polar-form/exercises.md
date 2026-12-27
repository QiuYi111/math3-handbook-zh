---
title: 练习
---

::: exercise exr:polar-args-basic {level=1}
求主辐角。先画出每个数。

(a) $4$ (b) $-4i$ (c) $-3 + 3i$ (d) $\sqrt{3} - i$ (e) $-1 - \sqrt{3}\,i$
:::

::: exercise exr:polar-to-cartesian {level=1}
写成$a + bi$的形式。

(a) $2\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right)$ (b) $3(\cos\pi + i\sin\pi)$ (c) $4\left(\cos\left(-\frac{\pi}{6}\right) + i\sin\left(-\frac{\pi}{6}\right)\right)$ (d) $\cos\frac{2\pi}{3} + i\sin\frac{2\pi}{3}$
:::

::: exercise exr:polar-to-polar {level=1}
用主辐角写成极坐标形式。

(a) $5i$ (b) $-2$ (c) $1 - i$ (d) $-1 + \sqrt{3}\,i$ (e) $-3\sqrt{3} - 3i$
:::

::: exercise exr:polar-multiply-basic {level=1}
设 $z = 2\left(\cos\frac{\pi}{12} + i\sin\frac{\pi}{12}\right)$ 和 $w = 4\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right)$。计算 $zw$ 和 $w/z$ 的极坐标形式，然后化为形式 $a + bi$。
:::

::: exercise exr:polar-times-i-basic {level=1}
设 $z = 2 + 5i$。计算 $iz$、$-z$ 和 $-iz$，并画出这四个数。将每项乘法描述为一次旋转。
:::

::: exercise exr:polar-arg-traps {level=2}
本题练习@pit:polar-arg-range。

（a）给出本书中的$\arg(-i)$和$\arg(-1 - i)$，以及使用范围$[0, 2\pi)$的书中内容。

（b）本计算$\arg(-2 - 2\sqrt{3}\,i) = \arctan\sqrt{3} = \pi/3$。向本说明错误，并求出正确值。

（c）设$z = w = -\sqrt{3} + i$。计算$\arg z + \arg w$（即乘积$zw$的辐角）和$\arg(zw)$。两个角的差是$2\pi$的几倍？

（d）对于哪个$z \ne 0$，有$\arg \overline{z} \ne -\arg z$？
:::

::: exercise exr:polar-not-polar {level=2}
下列各式都不是极坐标形式。用主辐角将它们改写为极坐标形式。

(a) $-3\left(\cos\frac{\pi}{5} + i\sin\frac{\pi}{5}\right)$ (b) $2\left(\cos\frac{\pi}{7} - i\sin\frac{\pi}{7}\right)$ (c) $4\left(\sin\frac{\pi}{3} + i\cos\frac{\pi}{3}\right)$
:::

::: exercise exr:polar-exact-cos {level=2}
用两种方法计算$(\sqrt{3} + i)(1 + i)$：直接展开，以及用极坐标形式。由此推出$\cos\frac{5\pi}{12}$和$\sin\frac{5\pi}{12}$的精确值。
:::

::: exercise exr:polar-modulus-product {level=2}
不展开乘法，计算
$$ \left| \frac{(1 + 2i)^3 (3 - 4i)}{(2 - i)^2} \right|. $$
:::

::: exercise exr:polar-rotate-point {level=2}
将$z = 4 + i$绕$c = 1 + 2i$旋转（a）$\pi/2$（b）$\pi$（c）$\pi/3$。检验每个答案：到$c$的距离必须保持不变，为$\sqrt{10}$。
:::

::: exercise exr:polar-square {level=2}
点$a = 1 + i$和点$b = 4 + 2i$是正方形相邻的两个顶点。求出边长为$ab$的这两个正方形的另外两个顶点。画出它们。
:::

::: exercise exr:polar-region {level=2}
在复平面上，用阴影表示由点$z$组成的点集。

(a) $\arg z = \pi/3$ (b) $\pi/4 \le \arg z \le 3\pi/4$ 和 $1 \le |z| \le 2$ (c) $\arg z > \pi/2$

在（a）中，说明为什么这个集合是一条射线，而不是一条完整的直线。
:::

::: exercise exr:polar-arg-sum-rule {level=3}
设$\operatorname{Re} z > 0$，$\operatorname{Re} w > 0$。证明$\arg(zw) = \arg z + \arg w$不成立。找一个反例，满足$\operatorname{Re} z > 0$，$\operatorname{Re} w < 0$。
:::

::: exercise exr:polar-two-rotations {level=3}
先将平面绕$0$旋转$\pi/2$，然后绕$1$旋转$\pi/2$。

（a）证明这两个旋转合起来将$z$映射到$-z + (1 - i)$。

（b）证明这是一个绕某点的半周旋转，并求出该点。
:::

::: exercise exr:polar-equilateral-test {level=3}
设$z$和$w$为不等于$0$的复数。证明以$0$、$z$、$w$为顶点的三角形是等边三角形，当且仅当$z^2 - zw + w^2 = 0$。
:::

::: exercise exr:polar-cosine-rule {level=3}
设$z = r(\cos\alpha + i\sin\alpha)$，$w = s(\cos\beta + i\sin\beta)$。证明
$$ |z + w|^2 = r^2 + s^2 + 2rs\cos(\alpha - \beta). $$
这是第三章的哪个结论？
:::

::: exercise exr:polar-arctan-sum {level=3}
计算$(2 + i)(3 + i)$，并用@thm:polar-product证明
$$ \arctan\frac{1}{2} + \arctan\frac{1}{3} = \frac{\pi}{4}. $$
:::

::: exercise exr:polar-napoleon {level=4 source=coxeter1967}
在三角形每条边外侧作一个等边三角形。证明这三个等边三角形的中心构成一个等边三角形。这是拿破仑定理。
:::

## 讨论

1. 你的计算器给出的角在范围$(-180^\circ, 180^\circ]$内，朋友的计算器给出的角在范围$[0^\circ, 360^\circ)$内。讨论两种答案何时不同，以及如何在两者之间转换。
2. 说明为什么数$0$没有辐角，以及为什么在关于$\arg z$的每个结论中都必须注明$z \ne 0$。
3. 向朋友说明为什么乘以$i$是四分之一周旋转。从极坐标形式的角度给一个理由，从分量$i(a + bi) = -b + ai$的角度再给一个理由。
4. 项目：在方格纸上画一个三角形，将其各顶点都乘以$1 + 2i$，并画出像。测量旋转的角度和拉伸的倍数，与$\arg(1 + 2i)$和$|1 + 2i|$比较。

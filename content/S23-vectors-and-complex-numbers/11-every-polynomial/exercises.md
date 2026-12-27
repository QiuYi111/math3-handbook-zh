---
title: 练习
---

::: exercise exr:fta-degree {level=1}
给出每个多项式的次数、首项系数和常数项。

(a) $3z^4 - iz + 2$ (b) $(z - i)^3$ (c) $(1 + i)z^2 - (1 + i)z^2 + 5z - 1$ (d) $(2z + i)(iz - 1)$
:::

::: exercise exr:fta-is-root {level=1}
判断该数是否是多项式的根。

(a) $i$ 和 $z^3 - z^2 + z - 1$ (b) $1 + i$ 和 $z^2 - 2z + 2$ (c) $-1 + i$ 和 $z^2 + 2z - 2$ (d) $2i$ 和 $z^4 - 16$
:::

::: exercise exr:fta-factor {level=1}
将每个多项式写成$1$次因式的乘积。

(a) $z^2 + 9$ (b) $z^2 - 4z + 5$ (c) $z^4 - 16$ (d) $z^3 + z^2 + z + 1$
:::

::: exercise exr:fta-conjugate-given {level=1}
数 $1 + 2i$是方程 $z^3 - 3z^2 + 7z - 5$的一个根。无需计算，指出另一个根。然后利用根的和求出第三个根。
:::

::: exercise exr:fta-sum-product {level=1}
求每个多项式的根的和与根的积。

(a) $z^2 - (3 + i)z + 4$ (b) $2z^3 - 4z^2 + iz + 6$ (c) $z^5 - 1$
:::

::: exercise exr:fta-build-roots {level=2}
求一个首项系数为$1$且具有给定根的多项式，并将其展开。

(a)$2$、$i$和$-i$ (b)$i$和$2 + i$ (c) 最小的次数、实系数，以及根$3i$和$1$
:::

::: exercise exr:fta-multiplicity {level=2}
证明$1$是$z^3 - 3z + 2$的一个根，并将多项式写成若干个次数为$1$的因式的乘积。给出每个根的重数，并验证所有根（按重数计算）的和为$0$。
:::

::: exercise exr:fta-real-sixth {level=2}
将$x^6 - 1$表示为次数为$1$和$2$的实系数因式的乘积，形式如@cor:fta-real-factors。使用六次单位根。
:::

::: exercise exr:fta-odd {level=2}
(a) 给出一个次数为$4$、具有实系数且无实根的多项式。

（b）说明一个具有实系数且次数为$5$的多项式，其实根的数量为$1$、$3$或$5$个，计入重数。
:::

::: exercise exr:fta-symmetric {level=2}
设$z_1, z_2, z_3$为$z^3 - 2z^2 + 3z - 4$的根。计算$z_1 + z_2 + z_3$、$z_1 z_2 + z_1 z_3 + z_2 z_3$、$z_1 z_2 z_3$和$z_1^2 + z_2^2 + z_3^2$。为何最后一个结果表明并非所有根都是实数？
:::

::: exercise exr:fta-two-circles {level=2}
设$p(z) = z^2 + 2$。利用@lem:fta-small和@lem:fta-large求出$|z| = 1$和$|z| = 3$的像的环绕数。将其与$p$的根进行比较。
:::

::: exercise exr:fta-unity-vieta {level=2}
设$\omega = \cos\frac{2\pi}{5} + i\sin\frac{2\pi}{5}$。使用@thm:fta-vieta对$z^5 - 1$计算$\sum_{0 \le j < k \le 4} \omega^j \omega^k$，即五个单位根中两个不同单位根乘积的和。
:::

::: exercise exr:fta-diagonals {level=3}
设$n \ge 2$，并设$1, \omega, \dots, \omega^{n - 1}$为$n$次单位根，即单位圆内一个正多边形的顶点。证明从顶点$1$到其余$n - 1$个顶点的距离的乘积为$n$。
$$ |1 - \omega|\,|1 - \omega^2| \cdots |1 - \omega^{n - 1}| = n. $$
:::

::: exercise exr:fta-equal {level=3}
设$p$和$q$为次数不超过$n$的多项式，且满足$p(c) = q(c)$在$n + 1$个不同的复数$c$处成立。证明$p$和$q$具有相同的系数。
:::

::: exercise exr:fta-root-bound {level=3}
设$p$的次数为$n \ge 1$，且设$M = |a_0| + \dots + |a_{n - 1}|$。证明$p$的每一个根$c$都满足$|c| \le \max\left(1, \frac{M}{|a_n|}\right)$。将其应用于$z^3 - z + 1$，并与它的根进行比较。
:::

::: exercise exr:fta-cubes {level=3}
设$z_1, z_2, z_3$为$z^3 - z + 1$的根。不求根，计算$z_1^3 + z_2^3 + z_3^3$和$\frac{1}{z_1} + \frac{1}{z_2} + \frac{1}{z_3}$。
:::

::: exercise exr:fta-real-roots-pair {level=3}
一个多项式$p$具有实系数，$c$是$p$的重数为$2$的非实根。证明$p$的次数至少为$4$，且$(z^2 - 2\operatorname{Re} c\; z + |c|^2)^2$是$p$的因式。
:::

::: exercise exr:fta-min-modulus {level=4 source=fefferman1967}
本题给出@thm:fta-fundamental另一种证明的思路，这一思路可追溯到达朗贝尔和阿尔冈。设$p$的次数为$n \ge 1$，且$p(c) \ne 0$。证明存在一个数$z$，使得$|p(z)| < |p(c)|$。因此$|p|$只能在根处取得最小值。
:::

::: exercise exr:fta-real-enough {level=4 source=fine1997}
设$p$是复系数多项式，$\overline{p}$是把$p$的系数分别换成共轭复数后得到的多项式。证明$p\,\overline{p}$的系数都是实数。由此推出：如果每个次数至少为$1$的实系数多项式都有复根，那么每个次数至少为$1$的复系数多项式都有复根。
:::

## 谈谈它

1. 朋友说：“方程$z^2 = i$需要一个新数，就像$x^2 = -1$需要了$i$一样。”代数基本定理对此怎么回答？
2. 该定理说明根存在，但并未给出求根公式。这类陈述是否有用？你如何求出$z^5 + z + 1$的根，精确到四位数字？
3. 向朋友解释拴在@fig:fta-leash上的狗为什么不能越过树。
4. 项目：用计算机对许多$r$的值，绘制$|z| = r$在$z^4 - 2z + 2$作用下的像。对于哪些$r$，环绕数会发生变化？根的模分别是多少？

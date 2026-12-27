---
title: 答案与解法
---

## 自我检测

::: answer chk:uni-roots
1. $1$、$i$、$-1$、$-i$和$\pm\frac{\sqrt{2}}{2} \pm \frac{\sqrt{2}}{2}\,i$（四种符号取法）。
2. $\omega^{12} = \omega^{10}\,\omega^2 = \omega^2$，$\omega^{-1} = \omega^4$和$\overline{\omega^2} = \omega^3$。
3. $(-i)^6 = ((-i)^2)^3 = (-1)^3 = -1$，所以$-i$不是六次单位根。$(-i)^{12} = ((-i)^6)^2 = 1$，所以它是十二次单位根。
:::

::: answer chk:uni-nth-roots
1. $-8$的模是$8$，辐角是$\pi$。各根的模是$2$，辐角为$\frac{\pi}{3}$、$\pi$、$\frac{5\pi}{3}$：它们是$1 + \sqrt{3}\,i$、$-2$和$1 - \sqrt{3}\,i$。
2. $a^2 - b^2 = -5$、$2ab = 12$和$a^2 + b^2 = 13$。所以$a^2 = 4$，两根是$2 + 3i$和$-2 - 3i$。
3. 例如$(1 + i)\,\omega^3 = -1 - i$，以及$(1 + i)\,\omega = \frac{1 - \sqrt{3}}{2} + \frac{1 + \sqrt{3}}{2}\,i$，其中$\omega = \frac{1}{2} + \frac{\sqrt{3}}{2}\,i$。
:::

::: answer chk:uni-sums
1. 100项组成25组四个数，$i^{4j}(1 + i + i^2 + i^3)$，并且每一组都由@thm:uni-sum-zero（$n = 4$）得到$0$。和为$0$。
2. $\omega^k$，其中$k = 1, 3, 5, 7$：$\pm\frac{\sqrt{2}}{2} \pm \frac{\sqrt{2}}{2}\,i$，四种符号都取。
3. $1 \cdot \omega \cdot \omega^2 = \omega^3 = 1$，而由@prop:uni-product得$(-1)^2 = 1$。
:::

::: answer chk:uni-polygons
1. $(1 + 2i)\,i^k$: $1 + 2i$, $-2 + i$, $-1 - 2i$, $2 - i$.
2. $2\omega = -1 + \sqrt{3}\,i$和$\omega^2(1 + \sqrt{3}\,i) = 1 - \sqrt{3}\,i$。和$0 + 2\omega + \omega^2(1 + \sqrt{3}\,i)$等于$0$，所以这个三角形是等边三角形。
3. $2i$，$2i\,\omega = -\sqrt{3} - i$和$2i\,\omega^2 = \sqrt{3} - i$。
:::

## 练习题

::: solution exr:uni-list
(a) $\pm 1$和$\pm\frac{1}{2} \pm \frac{\sqrt{3}}{2}\,i$。(b) $\pm 1$、$\pm i$和$\pm\frac{\sqrt{2}}{2} \pm \frac{\sqrt{2}}{2}\,i$。(c) $1$、$\frac{\sqrt{3}}{2} + \frac{1}{2}\,i$、$\frac{1}{2} + \frac{\sqrt{3}}{2}\,i$和$i$，辐角分别为$0^\circ$、$30^\circ$、$60^\circ$、$90^\circ$。图示为正六边形、正八边形和正十二边形的四分之一。
:::

::: solution exr:uni-powers
（a）$15 = 2 \cdot 7 + 1$，所以$\omega^{15} = \omega$。（b）$\omega^{-3} = \omega^{-3}\,\omega^7 = \omega^4$。（c）$50 = 7 \cdot 7 + 1$，所以$\omega^{50} = \omega$。（d）由@prop:uni-powers得$\overline{\omega^5} = \omega^2$。（e）$\omega^4\,\omega^6 = \omega^{10} = \omega^3$。
:::

::: solution exr:uni-cube-roots
（a）$3$、$3\omega = -\frac{3}{2} + \frac{3\sqrt{3}}{2}\,i$和$3\omega^2 = -\frac{3}{2} - \frac{3\sqrt{3}}{2}\,i$。

（b）$-i$的模是$1$，辐角是$\frac{3\pi}{2}$。各根的辐角为$\frac{\pi}{2}$、$\frac{7\pi}{6}$、$\frac{11\pi}{6}$：它们是$i$、$-\frac{\sqrt{3}}{2} - \frac{1}{2}\,i$和$\frac{\sqrt{3}}{2} - \frac{1}{2}\,i$。验证：$i^3 = -i$。

（c）$1 + i = \sqrt{2}\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right)$。根为$2^{1/6}\left(\cos\theta + i\sin\theta\right)$，其中$\theta = \frac{\pi}{12}$、$\frac{3\pi}{4}$、$\frac{17\pi}{12}$。
:::

::: solution exr:uni-square-roots
（a）$a^2 - b^2 = -3$、$2ab = -4$、$a^2 + b^2 = 5$。所以$a^2 = 1$，两根是$1 - 2i$和$-1 + 2i$。

（b）$a^2 - b^2 = 8$、$2ab = -6$、$a^2 + b^2 = 10$。所以$a^2 = 9$，两根是$3 - i$和$-3 + i$。

（c）$a^2 - b^2 = 0$、$2ab = 2$、$a^2 + b^2 = 2$。所以$a^2 = 1$，两根是$1 + i$和$-1 - i$。
:::

::: solution exr:uni-is-root
单位根的模是$1$，所以（d）和（f）不是单位根：它们的模分别是$\sqrt{2}$和$\frac{\sqrt{2}}{2}$。其余各题：（a）$n = 2$；（b）$n = 4$；（c）辐角是$\frac{\pi}{4}$，所以$n = 8$；（e）这是$\omega$，其中$n = 3$，所以$n = 3$。
:::

::: solution exr:uni-quadratic
（a）$D = (3 + i)^2 - 4(2 + 2i) = -2i$，而$(1 - i)^2 = -2i$。所以$z = \frac{3 + i \pm (1 - i)}{2}$，即$z = 2$或$z = 1 + i$。验证：$4 - 2(3 + i) + 2 + 2i = 0$。

（b）$D = i^2 - 8 = -9$，而$(3i)^2 = -9$。所以$z = \frac{-i \pm 3i}{2}$，即$z = i$或$z = -2i$。验证：$i^2 + i \cdot i + 2 = 0$。
:::

::: solution exr:uni-z6
设$u = z^3$：$u^2 + 7u - 8 = (u - 1)(u + 8) = 0$，所以$z^3 = 1$或$z^3 = -8$。第一种情况给出$1$和$-\frac{1}{2} \pm \frac{\sqrt{3}}{2}\,i$。第二种情况给出$-2$倍的这些根：$-2$和$1 \pm \sqrt{3}\,i$。
:::

::: solution exr:uni-sum-cos7
取@eq:uni-sum-zero在$n = 7$时的实部：$\sum_{k = 0}^{6} \cos\frac{2\pi k}{7} = 0$。由于$\cos\frac{2\pi (7 - k)}{7} = \cos\left(2\pi - \frac{2\pi k}{7}\right) = \cos\frac{2\pi k}{7}$，$k$与$7 - k$两项相等。所以$1 + 2\left(\cos\frac{2\pi}{7} + \cos\frac{4\pi}{7} + \cos\frac{6\pi}{7}\right) = 0$。
:::

::: solution exr:uni-power-sums
（a）$\omega^2$是$n = 3$的$\omega$，所以总和是三根之和，为$0$。（b）这是（a）之和的$\omega$倍，所以为$0$。（c）由@prop:uni-power-sums，取$n = 6$和$m = 3$，和为$0$；事实上$\omega^3 = -1$，各项为$1, -1, 1, -1, 1, -1$。（d）$\omega^5 = \overline{\omega}$，所以乘积为$|1 + \omega|^2 = \left(\frac{3}{2}\right)^2 + \left(\frac{\sqrt{3}}{2}\right)^2 = 3$。
:::

::: solution exr:uni-primitive-list
由@prop:uni-primitive，$k$必须与$n$互素。当$n = 6$时：$k = 1, 5$，有两个根。当$n = 8$时：$k = 1, 3, 5, 7$，有四个根。当$n = 10$时：$k = 1, 3, 7, 9$，有四个根。本原六次单位根是$\frac{1}{2} \pm \frac{\sqrt{3}}{2}\,i$。
:::

::: solution exr:uni-hexagon
由@eq:uni-polygon，取$c = 2 + i$、$v - c = 2$和$\omega = \frac{1}{2} + \frac{\sqrt{3}}{2}\,i$，顶点为$c + 2\omega^k$：
$$ 4 + i, \quad 3 + (1 + \sqrt{3})\,i, \quad 1 + (1 + \sqrt{3})\,i, \quad i, \quad 1 + (1 - \sqrt{3})\,i, \quad 3 + (1 - \sqrt{3})\,i. $$
:::

::: solution exr:uni-third-vertex
这里$b - a = 3 + i$。对于从$a$指向$b$的箭头左边的三角形，$c = b + \omega(b - a)$，其中$\omega = -\frac{1}{2} + \frac{\sqrt{3}}{2}\,i$：
$$ c = \frac{5 - \sqrt{3}}{2} + \frac{3 + 3\sqrt{3}}{2}\,i. $$
对于另一个，$c' = b + \overline{\omega}(b - a) = \frac{5 + \sqrt{3}}{2} + \frac{3 - 3\sqrt{3}}{2}\,i$（@pit:uni-orientation）。
:::

::: solution exr:uni-z4-real
（a）$-4$的模是$4$，幅角是$\pi$。一个四次方根是$\sqrt{2}\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right) = 1 + i$。乘以$1, i, -1, -i$：解为$1 + i$、$-1 + i$、$-1 - i$和$1 - i$。

（b）$(z - 1 - i)(z - 1 + i) = (z - 1)^2 - i^2 = z^2 - 2z + 2$和$(z + 1 - i)(z + 1 + i) = (z + 1)^2 + 1 = z^2 + 2z + 2$。它们的乘积是$(z^2 + 2)^2 - (2z)^2 = z^4 + 4z^2 + 4 - 4z^2 = z^4 + 4$。
:::

::: hint exr:uni-cos-sum-alpha
将@eq:uni-sum-zero乘以$\cos\alpha + i\sin\alpha$。
:::

::: solution exr:uni-cos-sum-alpha
根据极坐标形式的乘法法则，$(\cos\alpha + i\sin\alpha)\,\omega^k = \cos\left(\alpha + \frac{2\pi k}{n}\right) + i\sin\left(\alpha + \frac{2\pi k}{n}\right)$。这些数对$k = 0, \dots, n - 1$求和，等于$(\cos\alpha + i\sin\alpha)$乘以@eq:uni-sum-zero之和，所以为$0$。它的实部是余弦之和，虚部是正弦之和。
:::

::: hint exr:uni-golden
$1 - \omega^2 = (1 - \omega)(1 + \omega)$。用@eq:uni-cos72计算$|1 + \omega|^2 = (1 + \omega)(1 + \overline{\omega})$。
:::

::: solution exr:uni-golden
（a）$|1 - \omega^2| = |1 - \omega|\,|1 + \omega|$，所以对角线长与边长之比是$|1 + \omega|$。现在
$$ |1 + \omega|^2 = 2 + \omega + \overline{\omega} = 2 + 2\cos 72^\circ = 2 + \frac{\sqrt{5} - 1}{2} = \frac{3 + \sqrt{5}}{2} = \left(\frac{1 + \sqrt{5}}{2}\right)^2. $$
所以 $|1 + \omega| = \frac{1 + \sqrt{5}}{2}$。

（b）由倍角公式，$2 + 2\cos 72^\circ = 2 + 2(2\cos^2 36^\circ - 1) = 4\cos^2 36^\circ$。所以$|1 + \omega| = 2\cos 36^\circ$，且$\cos 36^\circ = \frac{1 + \sqrt{5}}{4}$。
:::

::: hint exr:uni-order-divides
用$d$除$n$，得$n = qd + r$，余数$0 \le r < d$。证明$\zeta^r = 1$。
:::

::: solution exr:uni-order-divides
由提示，$\zeta^r = \zeta^n\,(\zeta^d)^{-q} = 1 \cdot 1 = 1$。由于$0 \le r < d$，且$d$是使$1$成立的最小幂$d \ge 1$，所以$r = 0$。因此$d$整除$n$。数$\zeta$是一个$d$次单位根，且没有更小的幂$\zeta^m$满足$1 \le m < d$等于$1$，所以它是$d$次本原单位根。

对于$n = 12$：$d = 1$得$1$；$d = 2$得$\omega^6 = -1$；$d = 3$得$\omega^4, \omega^8$；$d = 4$得$\omega^3, \omega^9$；$d = 6$得$\omega^2, \omega^{10}$；$d = 12$得$\omega, \omega^5, \omega^7, \omega^{11}$。即$1 + 1 + 2 + 2 + 2 + 4 = 12$。
:::

::: hint exr:uni-circle-triangle
对于复数，如同向量一样，$|u + v|^2 + |u - v|^2 = 2|u|^2 + 2|v|^2$。结合使用$u = a$和$v = b$。
:::

::: solution exr:uni-circle-triangle
因为$a + b = -c$，所以$|a + b| = |c| = 1$。由提示中的规则，$|a - b|^2 = 2 + 2 - 1 = 3$，故$|a - b| = \sqrt{3}$。同理，$|b - c| = |c - a| = \sqrt{3}$。三边相等。
:::

::: hint exr:uni-sum-squares
写$|z - \omega^k|^2 = (z - \omega^k)(\overline{z} - \overline{\omega^k})$，使用$|z| = |\omega^k| = 1$。
:::

::: solution exr:uni-sum-squares
提示：$|z - \omega^k|^2 = 2 - z\,\overline{\omega^k} - \overline{z}\,\omega^k$。将$k = 0, \dots, n - 1$相加。$\omega^k$的和被$0$乘以@thm:uni-sum-zero，其共轭复数的和也是如此。总和为$2n$。
:::

::: hint exr:uni-binomial
设$\omega$如@eq:uni-omega中所给，其中$n = 3$。用二项式定理展开$(1 + 1)^n + (1 + \omega)^n + (1 + \omega^2)^n$，并应用@prop:uni-power-sums。然后注意到$1 + \omega = \cos\frac{\pi}{3} + i\sin\frac{\pi}{3}$。
:::

::: solution exr:uni-binomial
由二项式定理，提示中的和为$\sum_{k} \binom{n}{k}(1 + \omega^k + \omega^{2k})$。由@prop:uni-power-sums，当3整除$k$时括号内为$3$，否则为$0$。所以该和是题中左边的$3$倍。现在$1 + \omega = \frac{1}{2} + \frac{\sqrt{3}}{2}\,i = \cos\frac{\pi}{3} + i\sin\frac{\pi}{3}$，而$1 + \omega^2$是它的共轭。由棣莫弗公式，$(1 + \omega)^n + (1 + \omega^2)^n = 2\cos\frac{n\pi}{3}$。所以该和为$2^n + 2\cos\frac{n\pi}{3}$。
:::

::: hint exr:uni-napoleon
设$a$、$b$、$c$按逆时针排列，并设$\omega$如@prop:uni-equilateral所给。$bc$边上的三角形$c$、$b$、$p$按逆时针排列，所以$c + \omega b + \omega^2 p = 0$。求$p$和中心$g_1 = \frac{b + c + p}{3}$。对其他两边同样处理，并检验$g_1 + \omega g_2 + \omega^2 g_3$。
:::

::: solution exr:uni-napoleon
由提示，$p = -\omega c - \omega^2 b$和$g_1 = \frac{1}{3}\left((1 - \omega^2)\,b + (1 - \omega)\,c\right)$。同理，对三角形$a, c, q$和$b, a, r$，重心为$g_2 = \frac{1}{3}\left((1 - \omega^2)\,c + (1 - \omega)\,a\right)$和$g_3 = \frac{1}{3}\left((1 - \omega^2)\,a + (1 - \omega)\,b\right)$。在$3(g_1 + \omega g_2 + \omega^2 g_3)$中，$a$的系数为$\omega(1 - \omega) + \omega^2(1 - \omega^2) = \omega - \omega^4 = 0$，$b$的系数为$(1 - \omega^2) + \omega^2(1 - \omega) = 1 - \omega^3 = 0$，$c$的系数为$(1 - \omega) + \omega(1 - \omega^2) = 1 - \omega^3 = 0$。所以$g_1 + \omega g_2 + \omega^2 g_3 = 0$。三个重心不重合。事实上，$g_1 + g_2 + g_3 = \frac{1}{3}(2 - \omega - \omega^2)(a + b + c) = a + b + c$，所以唯一的公共点应为$abc$的重心，该点在三角形内部，但$g_1$在三角形外部。若两个重心相等，由该方程可知第三个重心也与之相等。由@prop:uni-equilateral、$g_1$、$g_2$，$g_3$是等边三角形。
:::

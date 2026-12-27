---
title: 答案与解法
---

## 自我检测

::: answer chk:idn-pythagorean
1. $\sin\frac{4\pi}{3} = -\frac{\sqrt3}{2}$，$\cos\frac{4\pi}{3} = -\frac12$。它们的平方分别是$\frac34$和$\frac14$，和为1。
2. $\cos^2 t = \frac{1}{1 + \tan^2 t} = \frac{1}{1 + \frac14} = \frac45$.
3. 不是。$0.6^2 + 0.7^2 = 0.85 \ne 1$，所以点$(0.7, 0.6)$不在单位圆上。
:::

::: answer chk:idn-one-value
1. 在第四象限$\sin t < 0$，所以$\sin t = -\sqrt{1 - \frac{64}{289}} = -\frac{15}{17}$和$\tan t = -\frac{15}{8}$。
2. $\cos^2 t = \frac{1}{1 + \frac{9}{16}} = \frac{16}{25}$。在第二象限，$\cos t = -\frac45$，且$\sin t = \tan t\cos t = \frac35$。
3. $\cos^2 t = 1 - 1 = 0$，所以 $\cos t = 0$，而 $\tan t$未定义。
:::

::: answer chk:idn-proving
1. 这不是恒等式。在$x = 0$处，左边是$\cos\pi = -1$，右边是2。
2. $\cos^2 x - \sin^2 x = (1 - \sin^2 x) - \sin^2 x = 1 - 2\sin^2 x$.
3. 左边要求$\tan x$有定义且不为0，即$\cos x \ne 0$且$\sin x \ne 0$。定义域是所有不是$\frac{\pi}{2}$的倍数的$x$。
:::

::: answer chk:idn-simplify
1. $\dfrac{\sin^2 x}{1 - \cos x} = \dfrac{(1 - \cos x)(1 + \cos x)}{1 - \cos x} = 1 + \cos x$.
2. $\sin x \cdot \sin x - (-\cos x)\cos x = \sin^2 x + \cos^2 x = 1$.
3. $x = \cos t$ 和 $\frac{y}{5} = \sin t$，所以 $x^2 + \frac{y^2}{25} = 1$。
:::

## 练习题

::: solution exr:idn-from-sine
(a) $\cos t = -\frac{12}{13}$和$\tan t = -\frac{5}{12}$。(b) $\sin t = -0.8$和$\tan t = -\frac43$。(c) $\cos t = -\frac12$和$\tan t = \sqrt3$。(d) $\sin t = \frac{24}{25}$和$\tan t = -\frac{24}{7}$。
:::

::: solution exr:idn-from-tan
(a) $\cos^2 t = \frac{16}{25}$。在第三象限，$\cos t = -\frac45$且$\sin t = -\frac35$。(b) $\cos^2 t = \frac15$。在第二象限，$\cos t = -\frac{\sqrt5}{5}$且$\sin t = -2\cos t = \frac{2\sqrt5}{5}$。(c) $\cos t = \frac12$和$\sin t = \frac{\sqrt3}{2}$。
:::

::: solution exr:idn-possible
（a）是：$0.64 + 0.36 = 1$，所以由@prop:idn-converse得到这样的$t$，它在第二象限。（b）不是：$0.25 + 0.25 \ne 1$。（c）是，$t = \frac{\pi}{2}$。（d）不是：由@eq:idn-tangent，$1 + 25 = 26$应当等于$\frac{1}{0.04} = 25$。
:::

::: solution exr:idn-counter
(a) 在$x = 0$处：$1 \ne 2$。(b) 在$x = \frac{\pi}{4}$处：$\sqrt2 \ne 1$。(c) 在$x = -\frac{\pi}{2}$处：$1 \ne -1$。(d) 在$x = \frac{\pi}{4}$处：$\tan\frac{5\pi}{4} = 1$，但$-\tan\frac{\pi}{4} = -1$。
:::

::: solution exr:idn-simplify
(a) 当$\cos x \ne 0$时，$\cos^2 x\,(1 + \tan^2 x) = 1$。(b) 当$\sin x \ne 0$时，$\frac{-\sin^2 x}{\sin x} = -\sin x$。(c) $1 - \cos^2 x + \cos^2 x = 1$。(d) $-\sin x \cdot \sin x + \sin^2 x = 0$。(e) 当$\cos x \ne 0$时，$\sin x$。
:::

::: solution exr:idn-prove
(a) $\cos^4 x - \sin^4 x = (\cos^2 x - \sin^2 x)(\cos^2 x + \sin^2 x) = \cos^2 x - \sin^2 x = 1 - 2\sin^2 x$.

(b) $(1 - \sin x)(1 + \sin x) = 1 - \sin^2 x = \cos^2 x$.

(c) $\sin^2 x - \sin^2 x\cos^2 x = \sin^2 x\,(1 - \cos^2 x) = \sin^2 x \cdot \sin^2 x = \sin^4 x$.

（d）由@ex:idn-square及其带负号的版本，两个平方分别是$1 - 2\sin x\cos x$和$1 + 2\sin x\cos x$。它们的和是2。
:::

::: solution exr:idn-prove-fractions
（a）定义域是 $\cos x \ne 0$：则 $\sin^2 x < 1$，所以 $\sin x \ne 1$，且两个分母都不为 0。对于这样的 $x$，
$$ \frac{\cos x}{1 - \sin x} = \frac{\cos^2 x}{(1 - \sin x)\cos x} = \frac{(1 - \sin x)(1 + \sin x)}{(1 - \sin x)\cos x} = \frac{1 + \sin x}{\cos x} . $$
（b）定义域是 $\cos x \ne 0$。由 @eq:idn-tangent可知，左边是 $\tan x\cos^2 x = \frac{\sin x}{\cos x}\cos^2 x = \sin x\cos x$。

（c）定义域是 $\sin x \ne \pm 1$，即 $\cos x \ne 0$。通分后左边变为 $\frac{(1 + \sin x) + (1 - \sin x)}{1 - \sin^2 x} = \frac{2}{\cos^2 x}$。
:::

::: solution exr:idn-wrong
由$\cos^2 x = 1 - \sin^2 x$只能推出$|\cos x| = \sqrt{1 - \sin^2 x}$，因为$\sqrt{c^2} = |c|$。$\cos x$的符号必须来自象限。在$x = \pi$处，点为$(-1, 0)$，且$\cos\pi = -1$。
:::

::: solution exr:idn-sum-given
（a）两边平方，得$1 + 2\sin t\cos t = \frac{1}{25}$，所以$\sin t\cos t = -\frac{12}{25}$。

(b) 数字$\sin t$和$\cos t$的和是$\frac15$，积是$-\frac{12}{25}$。因此它们是方程$z^2 - \frac{z}{5} - \frac{12}{25} = 0$的根，即方程$(5z - 4)(5z + 3) = 0$的根。根是$\frac45$和$-\frac35$。对于$0 < t < \pi$，正弦为正值，所以$\sin t = \frac45$和$\cos t = -\frac35$。

(c) $\tan t = -\frac43$.
:::

::: solution exr:idn-param
（a）$x^2 + y^2 = 4$：圆心为$O$、半径为2的圆。（b）$(x - 1)^2 + (y + 2)^2 = 1$：圆心为$(1, -2)$、半径为1的圆。（c）$y = 1 - \sin^2 t = 1 - x^2$，其中$-1 \le x \le 1$：抛物线从$(-1, 0)$经$(0, 1)$到$(1, 0)$的一段。由@prop:idn-converse，这条曲线上的每一点都能取到。
:::

::: solution exr:idn-equations
（a）$2 - 2\sin^2 x = 1 + \sin x$给出$(2\sin x - 1)(\sin x + 1) = 0$。所以$\sin x = \frac12$，其中$x = \frac{\pi}{6}$或$\frac{5\pi}{6}$；或$\sin x = -1$，其中$x = \frac{3\pi}{2}$。

（b）若$\cos x = 0$，则$\sin^2 x = 1 \ne 0$，所以解必须满足$\cos x \ne 0$。两边除以$\cos^2 x$：得$\tan^2 x = 3$，即$\tan x = \pm\sqrt3$。解为$\frac{\pi}{3}$、$\frac{2\pi}{3}$、$\frac{4\pi}{3}$和$\frac{5\pi}{3}$。

（c）$\cos^2 x + \cos x = 1 - \cos^2 x$给出$(2\cos x - 1)(\cos x + 1) = 0$。解为$\frac{\pi}{3}$、$\pi$和$\frac{5\pi}{3}$。
:::

::: solution exr:idn-range
（a）$\sin^2 x + 2\cos^2 x = 1 + \cos^2 x$，在$x = \frac{\pi}{2}$处取得最小值1，在$x = 0$处取得最大值2。

（b）利用 $c = \cos x$：$1 - c^2 - c = \frac54 - \left(c + \frac12\right)^2$，对于 $-1 \le c \le 1$。最大值是 $\frac54$，在 $c = -\frac12$处取得。最小值在 $c = 1$处，其值为 $-1$。

（c）由@prop:idn-fourth的证明，$0 \le \sin^2 x\cos^2 x \le \frac14$。所以最大值是3，在$x = 0$处取得；最小值是2，在$x = \frac{\pi}{4}$处取得。
:::

::: hint exr:idn-sixth
设$a = \sin^2 x$，$b = \cos^2 x$，则$a + b = 1$。于是$a^3 + b^3 = (a + b)(a^2 - ab + b^2) = (a + b)^2 - 3ab = 1 - 3ab$。因为$0 \le ab \le \frac14$，值域是$\left[\frac14, 1\right]$，最小值$\frac14$在$x = \frac{\pi}{4}$处取得。
:::

::: hint exr:idn-independent
取$x = 0$，$x = \pi$，$x = \frac{\pi}{2}$：则$b = c$，$-b = c$，$a = c$。所以$b = c = 0$，$a = 0$。对平方数，该命题不成立：$\sin^2 x + \cos^2 x = 1$。取$x = 0$，$x = \frac{\pi}{2}$，可说明在每一个这样的关系式中$a = b = c$。
:::

::: hint exr:idn-tan-bound
由@ex:idn-tan-sum，左边是$\frac{1}{|\sin x\cos x|}$。由@prop:idn-fourth的证明，$\sin^2 x\cos^2 x \le \frac14$，所以$|\sin x\cos x| \le \frac12$。当$\sin^2 x = \frac12$时等号成立，即$x = \frac{\pi}{4} + \frac{k\pi}{2}$时。
:::

::: hint exr:idn-rational
（a）$(1 - m^2)^2 + 4m^2 = 1 + 2m^2 + m^4 = (1 + m^2)^2$。（b）用@prop:idn-converse。有理数的和、差、积、商都是有理数。（c）$m = \frac12$给出$\left(\frac35, \frac45\right)$和三元组3，4，5。$m = \frac23$给出$\left(\frac{5}{13}, \frac{12}{13}\right)$和5，12，13。$m = \frac14$给出$\left(\frac{15}{17}, \frac{8}{17}\right)$和8，15，17。
:::

::: hint exr:idn-tan-symmetry
将分子和分母同时乘以$\cos^2 x$。分母变为$\cos^2 x + \sin^2 x = 1$。
:::

::: hint exr:idn-all-rational
$m$是有理数。由$x^2 + y^2 = 1$得$1 + m^2 = \frac{(1 + x)^2 + y^2}{(1 + x)^2} = \frac{2 + 2x}{(1 + x)^2} = \frac{2}{1 + x}$。于是$1 - m^2 = 2 - (1 + m^2) = \frac{2x}{1 + x}$。相除得$\frac{1 - m^2}{1 + m^2} = x$和$\frac{2m}{1 + m^2} = \frac{2y}{1 + x} \cdot \frac{1 + x}{2} = y$。
:::

::: hint exr:idn-cauchy
（a）展开两个平方。含$\pm 2ab\sin x\cos x$的项相消，剩下$(a^2 + b^2)(\sin^2 x + \cos^2 x)$。（b）第二个平方非负，所以第一个至多是$a^2 + b^2$。（c）设$R = \sqrt{a^2 + b^2}$。因为$\left(\frac{b}{R}\right)^2 + \left(\frac{a}{R}\right)^2 = 1$，存在一个$x$，使$\cos x = \frac{b}{R}$且$\sin x = \frac{a}{R}$。于是$a\sin x + b\cos x = \frac{a^2 + b^2}{R} = R$。
:::

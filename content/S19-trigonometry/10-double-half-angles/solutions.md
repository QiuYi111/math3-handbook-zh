---
title: 答案与解法
---

## 自我检测

::: answer chk:dha-double
1. $\sin a = \frac{12}{13}$，所以$\sin 2a = 2 \cdot \frac{12}{13} \cdot \frac{5}{13} = \frac{120}{169}$和$\cos 2a = 2 \cdot \frac{25}{169} - 1 = -\frac{119}{169}$。
2. $2\sin 75^\circ \cos 75^\circ = \sin 150^\circ = \frac12$，以及$\cos^2 15^\circ - \sin^2 15^\circ = \cos 30^\circ = \frac{\sqrt3}{2}$。
3. 这个乘积是$\cos^2 x - \sin^2 x$，由@eq:dha-double可知它等于$\cos 2x$。
:::

::: answer chk:dha-half
1. $\sin^2 3x = \frac{1 - \cos 6x}{2}$和$\cos^2\frac{x}{2} = \frac{1 + \cos x}{2}$。
2. 两个角都是锐角，所以$\sin 22.5^\circ = \sqrt{\frac{1 - \frac{\sqrt2}{2}}{2}} = \frac{\sqrt{2 - \sqrt2}}{2}$和$\cos 22.5^\circ = \frac{\sqrt{2 + \sqrt2}}{2}$。
3. 因为$\frac{3\pi}{4} < \frac{x}{2} < \pi$，所以正弦为正，余弦为负：$\sin\frac{x}{2} = \sqrt{\frac{1 - \frac19}{2}} = \frac23$和$\cos\frac{x}{2} = -\sqrt{\frac{1 + \frac19}{2}} = -\frac{\sqrt5}{3}$。
:::

::: answer chk:dha-triple
1. $\sin 3a = 3 \cdot \frac13 - 4 \cdot \frac{1}{27} = \frac{23}{27}$.
2. $\cos 135^\circ = 4\left(\frac{\sqrt2}{2}\right)^3 - 3 \cdot \frac{\sqrt2}{2} = \sqrt2 - \frac{3\sqrt2}{2} = -\frac{\sqrt2}{2}$，这是正确的。
3. $\sin 54^\circ = \cos 36^\circ$，所以差为$\frac{\sqrt5 + 1}{4} - \frac{\sqrt5 - 1}{4} = \frac24 = \frac12$。
:::

::: answer chk:dha-tangent-half
1. $\sin x = \frac{2/3}{10/9} = \frac35$，$\cos x = \frac{8/9}{10/9} = \frac45$和$\tan x = \frac34$。
2. $36 - 1 = 35$，$2 \cdot 6 \cdot 1 = 12$和$36 + 1 = 37$。验证：$1225 + 144 = 1369 = 37^2$。
3. $t = \frac{12/13}{1 + 5/13} = \frac{12}{18} = \frac23$.
:::

## 练习题

::: solution exr:dha-from-sine
因为$a$位于第二象限，所以$\cos a = -\frac{12}{13}$。于是$\sin 2a = 2 \cdot \frac{5}{13} \cdot \left(-\frac{12}{13}\right) = -\frac{120}{169}$，$\cos 2a = 1 - \frac{50}{169} = \frac{119}{169}$和$\tan 2a = -\frac{120}{119}$。
:::

::: solution exr:dha-one-term
(a) $\sin 30^\circ = \frac12$. (b) $\cos 45^\circ = \frac{\sqrt2}{2}$. (c) $\cos\frac{\pi}{6} = \frac{\sqrt3}{2}$. (d) $\tan 45^\circ = 1$.
:::

::: solution exr:dha-half-values
(a) $\cos 22.5^\circ = \sqrt{\frac{1 + \frac{\sqrt2}{2}}{2}} = \frac{\sqrt{2 + \sqrt2}}{2}$.

（b）$75^\circ$是$150^\circ$的一半，且$\cos 150^\circ = -\frac{\sqrt3}{2}$，所以$\sin 75^\circ = \sqrt{\frac{1 + \frac{\sqrt3}{2}}{2}} = \frac{\sqrt{2 + \sqrt3}}{2}$。

（c）$112.5^\circ$是$225^\circ$的一半，且$\cos 225^\circ = -\frac{\sqrt2}{2}$。角$112.5^\circ$位于第二象限，所以其余弦为负：$\cos 112.5^\circ = -\sqrt{\frac{1 - \frac{\sqrt2}{2}}{2}} = -\frac{\sqrt{2 - \sqrt2}}{2}$。

（d）由@prop:dha-tan-half，取$x = 135^\circ$，得$\tan 67.5^\circ = \frac{1 + \frac{\sqrt2}{2}}{\frac{\sqrt2}{2}} = \sqrt2 + 1$。
:::

::: solution exr:dha-squares
(a) $\frac{1 - \cos 6x}{2}$. (b) $2(1 + \cos 2x) - 1 = 1 + 2\cos 2x$. (c) $\sin^2 x \cos^2 x = \frac14 \sin^2 2x = \frac{1 - \cos 4x}{8}$.
:::

::: solution exr:dha-t-values
（a）$1 + t^2 = \frac{10}{9}$，所以$\sin x = \frac{2/3}{10/9} = \frac35$，$\cos x = \frac{8/9}{10/9} = \frac45$和$\tan x = \frac34$。

（b）$1 + t^2 = 10$，所以$\sin x = -\frac{6}{10} = -\frac35$，$\cos x = \frac{1 - 9}{10} = -\frac45$和$\tan x = \frac{-6}{1 - 9} = \frac34$。
:::

::: solution exr:dha-triple-check
$\cos a = \sqrt{1 - \frac19} = \frac{2\sqrt2}{3}$。于是$\sin 3a = 1 - \frac{4}{27} = \frac{23}{27}$，并且
$$ \cos 3a = 4 \cdot \frac{16\sqrt2}{27} - 3 \cdot \frac{2\sqrt2}{3} = \frac{64\sqrt2 - 54\sqrt2}{27} = \frac{10\sqrt2}{27} . $$
验证：$\frac{529}{729} + \frac{200}{729} = 1$。
:::

::: solution exr:dha-identities
(a) $\frac{1 - \cos 2x}{\sin 2x} = \frac{2\sin^2 x}{2\sin x \cos x} = \frac{\sin x}{\cos x} = \tan x$.

(b) $\cos^4 x - \sin^4 x = \left(\cos^2 x - \sin^2 x\right)\left(\cos^2 x + \sin^2 x\right) = \cos 2x \cdot 1$.

(c) $\sin 4x = 2\sin 2x \cos 2x = 2 \cdot 2\sin x \cos x \cdot \cos 2x$.

（d）由$1 + \sin 2x = (\cos x + \sin x)^2$和@ex:dha-square-sum得$\cos 2x = (\cos x + \sin x)(\cos x - \sin x)$。由于$\cos 2x \ne 0$，因子$\cos x + \sin x$不为0，可以约去。
:::

::: solution exr:dha-fourth-power
（a）$\cos^4 x = \left(\frac{1 + \cos 2x}{2}\right)^2 = \frac{1 + 2\cos 2x + \cos^2 2x}{4}$，且$\cos^2 2x = \frac{1 + \cos 4x}{2}$。所以$\cos^4 x = \frac{2 + 4\cos 2x + 1 + \cos 4x}{8} = \frac{3 + 4\cos 2x + \cos 4x}{8}$。

同样地，$\sin^4 x = \frac{3 - 4\cos 2x + \cos 4x}{8}$。

（c）（a）与（b）的差是$\frac{8\cos 2x}{8} = \cos 2x$，如@exr:dha-identities的（b）中标出的那样，其中a²−b²=8cos2x。
:::

::: solution exr:dha-range
（a）$2\sin^2 x = 1 - \cos 2x$和$2\sin x \cos x = \sin 2x$。

（b）这里的系数是$1$和$-1$，所以$R = \sqrt2$、$\cos\varphi = \frac{1}{\sqrt2}$和$\sin\varphi = -\frac{1}{\sqrt2}$。因此$\varphi = -\frac{\pi}{4}$和$\sin 2x - \cos 2x = \sqrt2 \sin\left(2x - \frac{\pi}{4}\right)$。

（c）$f(x) = 1 + \sqrt2\sin\left(2x - \frac{\pi}{4}\right)$的取值范围从$1 - \sqrt2$到$1 + \sqrt2$。当$2x - \frac{\pi}{4} = \frac{\pi}{2}$时，它取最大値，例如在$x = \frac{3\pi}{8}$处。
:::

::: solution exr:dha-rectangle
（a）上角是$(\pm\cos a, \sin a)$。底边是$2\cos a$，高是$\sin a$，所以面积是$2\sin a \cos a = \sin 2a$。当$2a = \frac{\pi}{2}$时，面积最大，等于1，因此$a = \frac{\pi}{4}$。然后底边$\sqrt2$是高$\frac{\sqrt2}{2}$的两倍。

（b）周长是$2 \cdot 2\cos a + 2\sin a$。由@thm:afm-harmonic得$2\sin a + 4\cos a = \sqrt{20}\sin(a + \varphi)$，所以最大值为$\sqrt{20} = 2\sqrt5 \approx 4.47$。它在$a$=∠φ处取得，此处$\sin a = \frac{1}{\sqrt5}$且$\cos a = \frac{2}{\sqrt5}$，在允许范围内。
:::

::: solution exr:dha-polygon-area
（a）从中心连到各顶点的半径把多边形分成$n$个等腰三角形，每个三角形的两条边长为1，两边的夹角为$\frac{2\pi}{n}$。如开头所述，每个三角形的面积是$\frac12\sin\frac{2\pi}{n}$。

（b）$n = 4$：$2\sin\frac{\pi}{2} = 2$。$n = 6$：$3\sin\frac{\pi}{3} = \frac{3\sqrt3}{2} \approx 2.60$。$n = 8$：$4\sin\frac{\pi}{4} = 2\sqrt2 \approx 2.83$。$n = 12$：$6\sin\frac{\pi}{6} = 3$。面积逐渐趋近于圆的面积$\pi$。
:::

::: solution exr:dha-double-tan
（a）$\tan 2a = \frac{2/5}{1 - 1/25} = \frac{2/5}{24/25} = \frac{5}{12}$和$\tan 4a = \frac{10/12}{1 - 25/144} = \frac{5/6}{119/144} = \frac{120}{119}$。

（b）由@eq:afm-tan-difference，得$\tan\left(4a - \frac{\pi}{4}\right) = \frac{\frac{120}{119} - 1}{1 + \frac{120}{119}} = \frac{1/119}{239/119} = \frac{1}{239}$。
:::

::: solution exr:dha-chord
（a）距离的平方是$(1 - \cos x)^2 + \sin^2 x = 1 - 2\cos x + \cos^2 x + \sin^2 x = 2 - 2\cos x$。由@eq:dha-power得$2 - 2\cos x = 4\sin^2\frac{x}{2}$，所以距离是$2\left|\sin\frac{x}{2}\right|$。

（b）两个相邻顶点在圆心处所对的角为$36^\circ$，所以边长为$2\sin 18^\circ = \frac{\sqrt5 - 1}{2} \approx 0.618$。
:::

::: solution exr:dha-triples
(a) $5, 3$: $16, 30, 34$. $6, 5$: $11, 60, 61$. $7, 4$: $33, 56, 65$.

（b）$t = \frac{15/17}{1 + 8/17} = \frac{15}{25} = \frac35$。使用$m = 5$和$n = 3$的规则得到$16, 30, 34$，即两倍的三元组 8、15、17。
:::

::: hint exr:dha-cos-product
把积乘以$\sin 20^\circ$，并把$2\sin x \cos x = \sin 2x$使用三次。
:::

::: solution exr:dha-cos-product
设 $p = \cos 20^\circ \cos 40^\circ \cos 80^\circ$。则
$$ 8p\sin 20^\circ = 4\sin 40^\circ \cos 40^\circ \cos 80^\circ = 2\sin 80^\circ \cos 80^\circ = \sin 160^\circ = \sin 20^\circ . $$
因为$\sin 20^\circ \ne 0$，所以$8p = 1$且$p = \frac18$。
:::

::: hint exr:dha-three-sines
用加法公式展开$\sin\left(60^\circ - a\right)\sin\left(60^\circ + a\right)$。它是两个平方的差。
:::

::: solution exr:dha-three-sines
（a）由@eq:afm-addition，
$$ \sin\left(60^\circ - a\right)\sin\left(60^\circ + a\right) = \sin^2 60^\circ \cos^2 a - \cos^2 60^\circ \sin^2 a = \frac34\left(1 - \sin^2 a\right) - \frac14 \sin^2 a = \frac34 - \sin^2 a . $$
乘以$\sin a$：积是$\frac34\sin a - \sin^3 a = \frac14\left(3\sin a - 4\sin^3 a\right) = \frac14\sin 3a$。

（b）用$a = 20^\circ$：$\sin 20^\circ \sin 40^\circ \sin 80^\circ = \frac14 \sin 60^\circ = \frac{\sqrt3}{8}$。
:::

::: hint exr:dha-cubic
(a) 求$3 \cdot 140^\circ$和$3 \cdot 260^\circ$。(b) 写出$140^\circ = 200^\circ - 60^\circ$和$260^\circ = 200^\circ + 60^\circ$。
:::

::: solution exr:dha-cubic
（a）$3 \cdot 140^\circ = 420^\circ = 360^\circ + 60^\circ$和$3 \cdot 260^\circ = 780^\circ = 720^\circ + 60^\circ$。因此，三个角$a$、$\cos 3a = \frac12$和$c = \cos a$都满足等式$4c^3 - 3c = \frac12$，如@ex:dha-cubic所示。

(b) 根据加法公式，
$$ \cos 140^\circ + \cos 260^\circ = 2\cos 200^\circ \cos 60^\circ = \cos 200^\circ = -\cos 20^\circ , $$
因为 $\cos(x + 180^\circ) = -\cos x$。
:::

::: hint exr:dha-golden-again
在（b）中，两个方程相加得$c + d = 2c^2 - 2d^2 = 2(c - d)(c + d)$。$c$和$d$都是正数。
:::

::: solution exr:dha-golden-again
（a）由@eq:dha-double得$\cos 72^\circ = 2\cos^2 36^\circ - 1$。又有$\cos 144^\circ = 2\cos^2 72^\circ - 1$，且$\cos 144^\circ = \cos\left(180^\circ - 36^\circ\right) = -c$。所以$-c = 2d^2 - 1$和$c = 1 - 2d^2$。

(b) 和为 $c + d = 2c^2 - 2d^2 = 2(c - d)(c + d)$。数 $c + d$ 为正数，因此可以除以它：$1 = 2(c - d)$ 和 $c - d = \frac12$。

（c）把$d = c - \frac12$代入$d = 2c^2 - 1$，得$2c^2 - c - \frac12 = 0$，所以$4c^2 - 2c - 1 = 0$。正根是$c = \frac{1 + \sqrt5}{4}$，进而$d = \frac{\sqrt5 - 1}{4}$。
:::

::: hint exr:dha-nested-roots
对于（a），使用$2\cos^2\frac{x}{2} = 1 + \cos x$，并根据$\cos\frac{x}{2}$的符号确定$0 \le \frac{x}{2} \le \frac{\pi}{2}$取正号还是负号。
:::

::: solution exr:dha-nested-roots
（a）$4\cos^2\frac{x}{2} = 2 + 2\cos x$，以及$\cos\frac{x}{2} \ge 0$，因为$0 \le \frac{x}{2} \le \frac{\pi}{2}$。

（b）用$x = \frac{\pi}{4}$：$2\cos\frac{\pi}{8} = \sqrt{2 + 2\cos\frac{\pi}{4}} = \sqrt{2 + \sqrt2}$。用$x = \frac{\pi}{8}$：$2\cos\frac{\pi}{16} = \sqrt{2 + 2\cos\frac{\pi}{8}} = \sqrt{2 + \sqrt{2 + \sqrt2}}$。

（c）对于$k = 3$，半周长是$8\sin\frac{\pi}{8} \approx 3.0615$。对于$k = 4$，半周长是$16\sin\frac{\pi}{16} \approx 3.1214$。两者都小于$\pi \approx 3.1416$，其中第二个更接近。
:::

::: hint exr:dha-viete
对于（a），对$n$和$\sin y = 2\sin\frac{y}{2}\cos\frac{y}{2}$作数学归纳，其中$y = \frac{x}{2^n}$。对于（b），余弦值依次为$\cos\frac{\pi}{4}$、$\cos\frac{\pi}{8}$等。
:::

::: solution exr:dha-viete
（a）当$n = 1$时，公式是$\sin x = 2\sin\frac{x}{2}\cos\frac{x}{2}$。如果该公式对$n$成立，写出$\sin\frac{x}{2^n} = 2\sin\frac{x}{2^{n + 1}}\cos\frac{x}{2^{n + 1}}$。由此得到$n + 1$时的公式。

（b）取$x = \frac{\pi}{2}$时，左边等于1，余弦值依次为$\cos\frac{\pi}{4}, \ldots, \cos\frac{\pi}{2^{n + 1}}$。由@exr:dha-nested-roots的（b），这些数是乘积中的因式。所以前$n$个因式的乘积是$\frac{1}{2^n \sin\frac{\pi}{2^{n + 1}}}$。由@exr:dha-nested-roots的（c）并取$k = n + 1$，可知数$2^{n + 1}\sin\frac{\pi}{2^{n + 1}}$是单位圆中正$2^{n + 1}$边形的半周长。它越来越接近$\pi$。所以$2^n\sin\frac{\pi}{2^{n + 1}}$越来越接近$\frac{\pi}{2}$，乘积也越来越接近$\frac{2}{\pi}$。

各因式约为$0.70711$、$0.92388$、$0.98079$和$0.99518$，它们的乘积约为$0.6376$。与$\frac{2}{\pi} \approx 0.6366$比较。
:::

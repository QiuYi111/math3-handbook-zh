---
title: 答案与解法
---

## 自我检测

::: answer chk:afm-difference
1. $\cos 15^\circ = \cos 60^\circ \cos 45^\circ + \sin 60^\circ \sin 45^\circ = \frac12 \cdot \frac{\sqrt2}{2} + \frac{\sqrt3}{2} \cdot \frac{\sqrt2}{2} = \frac{\sqrt2 + \sqrt6}{4}$，与之前的数值相同。
2. $\cos(x - \pi) = \cos x \cos\pi + \sin x \sin\pi = -\cos x$，因为$\cos\pi = -1$和$\sin\pi = 0$。
3. 左边是$\cos 60^\circ = 0.5$。右边约为$(-0.1736)(0.7660) + (0.9848)(0.6428) \approx -0.1330 + 0.6330 = 0.5000$。
:::

::: answer chk:afm-sum
1. $\cos 75^\circ = \cos 45^\circ \cos 30^\circ - \sin 45^\circ \sin 30^\circ = \frac{\sqrt6 - \sqrt2}{4}$，和 $\sin 15^\circ = \sin 45^\circ \cos 30^\circ - \cos 45^\circ \sin 30^\circ = \frac{\sqrt6 - \sqrt2}{4}$。
2. 第一个是$\sin 60^\circ = \frac{\sqrt3}{2}$，第二个是$\cos 60^\circ = \frac12$。
3. $\sin\left(x + \frac{\pi}{2}\right) = \sin x \cdot 0 + \cos x \cdot 1 = \cos x$，和 $\cos(x + \pi) = \cos x \cdot (-1) - \sin x \cdot 0 = -\cos x$。
:::

::: answer chk:afm-tangent
1. $\tan 75^\circ = \frac{1 + \frac{1}{\sqrt3}}{1 - \frac{1}{\sqrt3}} = \frac{\sqrt3 + 1}{\sqrt3 - 1} = \frac{(\sqrt3 + 1)^2}{2} = 2 + \sqrt3$.
2. $\tan(a + b) = \frac{2 + 3}{1 - 6} = -1$。对于锐角$a$和$b$，$0^\circ < a + b < 180^\circ$，而在这个范围内正切为$-1$的角只有一个，就是$135^\circ$。
3. 斜率是 2 和 $-3$，所以 $\tan\varphi = \left| \frac{2 + 3}{1 - 6} \right| = 1$ 和 $\varphi = 45^\circ$。
:::

::: answer chk:afm-one-wave
1. $R = \sqrt2$、$\cos\varphi = \frac{1}{\sqrt2}$和$\sin\varphi = -\frac{1}{\sqrt2}$，所以$\varphi = -\frac{\pi}{4}$和$\sin x - \cos x = \sqrt2 \sin\left(x - \frac{\pi}{4}\right)$。
2. $R = \sqrt{25 + 144} = 13$。最大值是 13，最小值是$-13$。
3. $a = -\sqrt3$、$b = 1$和$R = 2$。然后$\cos\varphi = -\frac{\sqrt3}{2}$和$\sin\varphi = \frac12$，所以$\varphi = \frac{5\pi}{6}$和$\cos x - \sqrt3 \sin x = 2\sin\left(x + \frac{5\pi}{6}\right)$。
:::

## 练习题

::: solution exr:afm-exact
(a) $\sin 105^\circ = \sin 60^\circ \cos 45^\circ + \cos 60^\circ \sin 45^\circ = \frac{\sqrt6 + \sqrt2}{4}$.

(b) $\cos 105^\circ = \cos 60^\circ \cos 45^\circ - \sin 60^\circ \sin 45^\circ = \frac{\sqrt2 - \sqrt6}{4}$.

(c) $\tan 105^\circ = \frac{\sqrt6 + \sqrt2}{\sqrt2 - \sqrt6} = -\frac{(\sqrt6 + \sqrt2)^2}{6 - 2} = -\frac{8 + 4\sqrt3}{4} = -2 - \sqrt3$.

(d) $\sin 165^\circ = \sin 135^\circ \cos 30^\circ + \cos 135^\circ \sin 30^\circ = \frac{\sqrt2}{2} \cdot \frac{\sqrt3}{2} - \frac{\sqrt2}{2} \cdot \frac12 = \frac{\sqrt6 - \sqrt2}{4}$.
:::

::: solution exr:afm-one-term
(a) $\sin(3x + x) = \sin 4x$. (b) $\cos(5x - 2x) = \cos 3x$. (c) $\sin(70^\circ - 25^\circ) = \sin 45^\circ = \frac{\sqrt2}{2}$. (d) $\cos\left(x + \frac{\pi}{3}\right)$.
:::

::: solution exr:afm-reduce
（a）$\sin\pi \cos x - \cos\pi \sin x = 0 + \sin x$。（b）$\cos\pi \cos x + \sin\pi \sin x = -\cos x$。（c）$\sin\frac{3\pi}{2} \cos x + \cos\frac{3\pi}{2} \sin x = -\cos x$，因为角$\frac{3\pi}{2}$对应点$(0, -1)$。（d）由$\sin(x + \pi)$和$\cos(x + \pi)$的公式得$\tan(\pi + x) = \frac{-\sin x}{-\cos x} = \tan x$。
:::

::: solution exr:afm-quadrants
在第二象限，余弦为负，所以 $\cos a = -\frac35$。在第三象限，正弦为负，所以 $\sin b = -\frac{12}{13}$。然后
$$ \sin(a + b) = \frac45 \cdot \left(-\frac{5}{13}\right) + \left(-\frac35\right)\left(-\frac{12}{13}\right) = \frac{16}{65} , \qquad \cos(a - b) = \left(-\frac35\right)\left(-\frac{5}{13}\right) + \frac45 \cdot \left(-\frac{12}{13}\right) = -\frac{33}{65} . $$
:::

::: solution exr:afm-half-third
$\tan(a + b) = \frac{\frac12 + \frac13}{1 - \frac16} = 1$。因为$0^\circ < a + b < 180^\circ$，而$45^\circ$是这一范围内正切值为 1 的唯一角，所以$a + b = 45^\circ$。
:::

::: solution exr:afm-harmonic-basic
（a）$R = 2$，$\cos\varphi = \frac12$和$\sin\varphi = \frac{\sqrt3}{2}$，所以$\sin x + \sqrt3 \cos x = 2\sin\left(x + \frac{\pi}{3}\right)$。

（b）$R = 2\sqrt2$、$\cos\varphi = \frac{1}{\sqrt2}$和$\sin\varphi = -\frac{1}{\sqrt2}$，所以$2\sin x - 2\cos x = 2\sqrt2 \sin\left(x - \frac{\pi}{4}\right)$。

（c）$R = 10$、$\cos\varphi = 0.6$和$\sin\varphi = 0.8$。第一象限中具有$\cos\varphi = 0.6$的角是$\varphi \approx 0.93$，所以$6\sin x + 8\cos x \approx 10\sin(x + 0.93)$。
:::

::: solution exr:afm-prove
（a）把$\sin(a + b)$和$\sin(a - b)$的公式相加。项$\pm\cos a \sin b$相互抵消。

（b）积是$(\cos a \cos b)^2 - (\sin a \sin b)^2 = \cos^2 a\left(1 - \sin^2 b\right) - \left(1 - \cos^2 a\right)\sin^2 b = \cos^2 a - \sin^2 b$。

（c）积是$(\sin a \cos b)^2 - (\cos a \sin b)^2 = \sin^2 a\left(1 - \sin^2 b\right) - \left(1 - \sin^2 a\right)\sin^2 b = \sin^2 a - \sin^2 b$。
:::

::: solution exr:afm-products
（a）$\cos(a - b) + \cos(a + b) = 2\cos a \cos b$和$\cos(a - b) - \cos(a + b) = 2\sin a \sin b$。除以2。

（b）$\cos 75^\circ \cos 15^\circ = \frac12(\cos 60^\circ + \cos 90^\circ) = \frac14$，以及$\sin 75^\circ \sin 15^\circ = \frac12(\cos 60^\circ - \cos 90^\circ) = \frac14$。
:::

::: solution exr:afm-line-angles
（a）斜率分别是2和$-\frac13$。于是$\tan\varphi = \left| \frac{2 + \frac13}{1 - \frac23} \right| = 7$，所以$\varphi \approx 81.9^\circ$。

（b）当$\left| \frac{m - 2}{1 + 2m} \right| = 1$时，斜率$m$符合要求。由$m - 2 = 1 + 2m$得$m = -3$，由$m - 2 = -(1 + 2m)$得$m = \frac13$。这两条直线是$y = -3x$和$y = \frac13 x$。
:::

::: solution exr:afm-range
（a）$R = \sqrt{4 + 1} = \sqrt5$。最大值是$\sqrt5$，最小值是$-\sqrt5$。

（b）$\cos\left(x + \frac{\pi}{3}\right) = \frac12 \cos x - \frac{\sqrt3}{2} \sin x$，所以该表达式为$\left(1 - \frac{\sqrt3}{2}\right)\sin x + \frac12 \cos x$。于是$R^2 = 1 - \sqrt3 + \frac34 + \frac14 = 2 - \sqrt3$。其值从$-\sqrt{2 - \sqrt3}$到$\sqrt{2 - \sqrt3} \approx 0.518$。
:::

::: solution exr:afm-triangle
（a）$C = 180^\circ - (A + B)$，所以由@exr:afm-reduce(a)得$\sin C = \sin(A + B) = \sin A \cos B + \cos A \sin B$。

（b）$C = 75^\circ$。由（a）可知，$\sin C = \frac{\sqrt2}{2} \cdot \frac12 + \frac{\sqrt2}{2} \cdot \frac{\sqrt3}{2} = \frac{\sqrt2 + \sqrt6}{4}$。同理，$\cos C = -\cos(A + B) = -\frac{\sqrt2}{4} + \frac{\sqrt6}{4} = \frac{\sqrt6 - \sqrt2}{4}$。
:::

::: solution exr:afm-cos-picture
$OQ = 1$与$x$轴成角$a + b$，所以$Q$到$O$的水平距离是$\cos(a + b)$。另一方面，$R$到$O$的距离是$OP\cos a = \cos a \cos b$。线段$PQ = \sin b$向左上方倾斜，与竖直方向成角$a$，所以$Q$在$P$左侧，相差$\sin b \sin a$。因此$\cos(a + b) = \cos a \cos b - \sin a \sin b$。
:::

::: solution exr:afm-equal-waves
$\sin\left(t + \frac{2\pi}{3}\right) = -\frac12 \sin t + \frac{\sqrt3}{2}\cos t$。其和为$\frac12 \sin t + \frac{\sqrt3}{2}\cos t = \sin t \cos\frac{\pi}{3} + \cos t \sin\frac{\pi}{3} = \sin\left(t + \frac{\pi}{3}\right)$。它的振幅是1，而$2\sin t$的振幅是2。两个等幅波的和取决于它们的相位差。
:::

::: solution exr:afm-two-forms
第一种方法：左边是$\left(\frac{\sqrt3}{2}\sin x + \frac12 \cos x\right) + \left(\frac12 \cos x + \frac{\sqrt3}{2}\sin x\right) = \sqrt3 \sin x + \cos x$，由@thm:afm-harmonic可知，它等于$2\sin\left(x + \frac{\pi}{6}\right)$。

第二种方法：余弦是偶函数，所以 $\cos\left(x - \frac{\pi}{3}\right) = \cos\left(\frac{\pi}{3} - x\right) = \cos\left(\frac{\pi}{2} - \left(x + \frac{\pi}{6}\right)\right) = \sin\left(x + \frac{\pi}{6}\right)$。因此左边的两项相等。
:::

::: solution exr:afm-solve-sum
左边是$\sin\left(x + \frac{\pi}{5}\right)$。对于$0 \le x \le \frac{\pi}{2}$，角度$x + \frac{\pi}{5}$位于$\frac{\pi}{5}$和$\frac{7\pi}{10}$之间，而在该区间内，正弦值仅在$\frac{\pi}{2}$处为1。所以$x = \frac{\pi}{2} - \frac{\pi}{5} = \frac{3\pi}{10}$。
:::

::: hint exr:afm-tan-triangle
写出$c = \pi - (a + b)$，所以$\tan c = -\tan(a + b)$。
:::

::: solution exr:afm-tan-triangle
因为$c \ne \frac{\pi}{2}$，$\cos(a + b) = -\cos c \ne 0$，所以$\tan(a + b)$存在，且$\tan c = \tan(\pi - (a + b)) = -\tan(a + b)$。由@thm:afm-tangent可知，
$$ \tan c = -\frac{\tan a + \tan b}{1 - \tan a \tan b} , $$
分母不为零。乘以它：$\tan c - \tan a \tan b \tan c = -\tan a - \tan b$。这就是规则。对于等边三角形，两边都是$3\sqrt3$。
:::

::: hint exr:afm-three-squares
设正方形的边长为 1。求 $\tan a$、$\tan b$ 和 $\tan c$，并使用 @exr:afm-half-third。
:::

::: solution exr:afm-three-squares
右上角顶点分别是$(1, 1)$、$(2, 1)$和$(3, 1)$，所以$\tan a = 1$、$\tan b = \frac12$和$\tan c = \frac13$。因此$a = 45^\circ$，由@exr:afm-half-third可知$b + c = 45^\circ$。所以$a + b + c = 90^\circ$。
:::

::: hint exr:afm-turn-formula
旋转后距离$r$不变，角度$\theta$增加$\varphi$。
:::

::: solution exr:afm-turn-formula
（a）旋转把$(r\cos\theta, r\sin\theta)$变成$(r\cos(\theta + \varphi), r\sin(\theta + \varphi))$。由@thm:afm-addition可得$r\cos(\theta + \varphi) = r\cos\theta \cos\varphi - r\sin\theta \sin\varphi = x\cos\varphi - y\sin\varphi$和$r\sin(\theta + \varphi) = r\sin\theta \cos\varphi + r\cos\theta \sin\varphi = y\cos\varphi + x\sin\varphi$。

（b）$\left(2 \cdot \frac12 - 1 \cdot \frac{\sqrt3}{2}, \; 2 \cdot \frac{\sqrt3}{2} + 1 \cdot \frac12\right) = \left(1 - \frac{\sqrt3}{2}, \; \sqrt3 + \frac12\right) \approx (0.134, 2.232)$。检验：它到原点的距离是$\sqrt5$，与$(2, 1)$到原点的距离相同。

（c）对于$\varphi = 90^\circ$，$\cos\varphi = 0$且$\sin\varphi = 1$，所以$(x, y)$变为$(-y, x)$。
:::

::: hint exr:afm-three-phase
用加法公式展开第二项和第三项，并合并含有$\sin x$和含有$\cos x$的项。
:::

::: solution exr:afm-three-phase
左边是
$$ \sin x\left(1 + \cos\tfrac{2\pi}{3} + \cos\tfrac{4\pi}{3}\right) + \cos x\left(\sin\tfrac{2\pi}{3} + \sin\tfrac{4\pi}{3}\right) . $$
这里$\cos\frac{2\pi}{3} = \cos\frac{4\pi}{3} = -\frac12$、$\sin\frac{2\pi}{3} = \frac{\sqrt3}{2}$和$\sin\frac{4\pi}{3} = -\frac{\sqrt3}{2}$。两个括号都是0。
:::

::: hint exr:afm-regiomontanus
观察者看下边缘的仰角为$\alpha$，其中$\tan\alpha = \frac{2}{d}$；看上边缘的仰角为$\beta$，其中$\tan\beta = \frac{3}{d}$。于是$\varphi = \beta - \alpha$。
:::

::: solution exr:afm-regiomontanus
（a）借助提示和@eq:afm-tan-difference，
$$ \tan\varphi = \frac{\frac3d - \frac2d}{1 + \frac{6}{d^2}} = \frac{\frac1d}{\frac{d^2 + 6}{d^2}} = \frac{d}{d^2 + 6} . $$
（b）$\left(d - \sqrt6\right)^2 \ge 0$给出$d^2 + 6 \ge 2\sqrt6\, d$，仅当$d = \sqrt6$时取等号。除以$2\sqrt6\left(d^2 + 6\right) > 0$。

（c）角$\varphi$在$0^\circ$与$90^\circ$之间，正切在该区间内递增（第7章）。所以$\tan\varphi$最大时，$\varphi$也最大。最佳距离是$d = \sqrt6 \approx 2.45$米，此时$\tan\varphi = \frac{1}{2\sqrt6} \approx 0.204$，$\varphi \approx 11.5^\circ$。
:::

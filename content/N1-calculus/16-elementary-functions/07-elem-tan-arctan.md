---
title: 正切与反正切
---

正切是从原点到圆上点$(\cos t, \sin t)$的直线的斜率。它在余弦不为零处有定义。

::: definition def:tan (正切)
**正切**是函数$\tan x = \dfrac{\sin x}{\cos x}$，它定义在所有满足$\cos x \ne 0$的实数$x$上，即$x \ne \pi/2 + k\pi$。
:::

由@eq:elem-periodic，$\tan(x + \pi) = (-\sin x)/(-\cos x) = \tan x$，所以正切函数的周期是$\pi$。我们研究它在一个周期$(-\pi/2, \pi/2)$上的性质。由商法则和@prop:sin-sq-add-cos-sq，
$$ \tan' x = \frac{\cos x \cos x - \sin x \cdot (-\sin x)}{\cos^2 x} = \frac{1}{\cos^2 x} = 1 + \tan^2 x . $$ {#eq:elem-tan-derivative}
所以$\tan' > 0$，并且正切在$(-\pi/2, \pi/2)$上严格递增。当$x \to \pi/2$从左侧趋于时，$\sin x \to 1$且$\cos x \to 0$（取正值），所以$\tan x \to \infty$；同理，当$x \to -\pi/2$从右侧趋于时$\tan x \to -\infty$。由@thm:intermediate-value，$(-\pi/2, \pi/2)$的像为整个$\mathbb{R}$。

在$\pi/4$处，正弦与余弦相等：$\sin(\pi/4) = \cos(\pi/4 - \pi/2) = \cos(-\pi/4) = \cos(\pi/4)$，由@eq:elem-quarter-turn得。因此$\tan(\pi/4) = 1$，并结合@prop:sin-sq-add-cos-sq，得$\sin(\pi/4) = \cos(\pi/4) = 1/\sqrt 2$。

::: definition def:arctan (反正切函数)
**反正切**$\arctan : \mathbb{R} \to (-\pi/2, \pi/2)$是正切在$(-\pi/2, \pi/2)$上的反函数：$\arctan y$是唯一满足$\tan x = y$的$x \in (-\pi/2, \pi/2)$。
:::

由@thm:continuous-inverse可知反正切函数是连续且严格递增的，由@thm:inverse-derivative和@eq:elem-tan-derivative可知，
$$ \arctan' y = \frac{1}{\tan'(\arctan y)} = \frac{1}{1 + y^2} . $$ {#eq:elem-arctan-derivative}
反正切函数由$\sin$和$\cos$的级数经商和反函数构造而成，但它的导数却是一个简单的有理函数。由于$\arctan 0 = 0$，由@thm:ftc-second可得
$$ \arctan x = \int_0^x \frac{dt}{1 + t^2} . $$ {#eq:elem-arctan-integral}
特别地，$\arctan 1 = \pi/4$，所以$\pi = 4 \int_0^1 dt/(1 + t^2)$。@fig:elem-tan-arctan展示了这两个函数。反正切函数在$\pm\infty$处趋于$\pm \pi/2$，因为正切在$\pm \pi/2$处趋于$\pm\infty$。

::: figure fig:elem-tan-arctan {fig=n1-tan-arctan width=1}
(a)$(-\pi/2, \pi/2)$上的正切，垂直渐近线$x = \pm\pi/2$用虚线标出。(b) 它的反函数反正切，$[-6, 6]$上的图像，水平渐近线$y = \pm\pi/2$用虚线标出。两个图像关于直线$y = x$互为镜像。
:::

## 圆周率的级数

积分@eq:elem-arctan-integral给出$\pi$的一个级数表示。有限几何级数$1 - q + q^2 - \dots + (-q)^{n-1} = (1 - (-q)^n)/(1 + q)$，其中$q = t^2$，给出
$$ \frac{1}{1 + t^2} = \sum_{k=0}^{n-1} (-1)^k t^{2k} + \frac{(-1)^n t^{2n}}{1 + t^2} . $$ {#eq:elem-geometric-remainder}
对每一个$n$和每一个$t$，这都是精确的，不涉及无穷级数。

::: proposition prop:leibniz-pi (莱布尼茨级数)
$$ \frac{\pi}{4} = 1 - \frac13 + \frac15 - \frac17 + \cdots = \sum_{k=0}^\infty \frac{(-1)^k}{2k + 1} . $$
更精确地说，部分和$S_n = \sum_{k=0}^{n-1} (-1)^k/(2k + 1)$满足$|\pi/4 - S_n| \le 1/(2n + 1)$。
:::

::: proof
计算@eq:elem-geometric-remainder从 0 到 1 的积分。由@eq:elem-arctan-integral和$\int_0^1 t^{2k}\,dt = 1/(2k + 1)$可知，
$$ \frac\pi4 = S_n + (-1)^n \int_0^1 \frac{t^{2n}}{1 + t^2}\,dt . $$
在$[0, 1]$上，被积函数介于 0 和$t^{2n}$之间，因此由@thm:integral-properties可知，积分介于 0 和$\int_0^1 t^{2n}\,dt = 1/(2n + 1)$之间。当$n \to \infty$时，这个积分趋于 0。
:::

::: lean prop:leibniz-pi
:::

这个级数对计算帮助很小。在计算$n$项之后，误差大约为$1/(4n)$的$\pi/4$，即约为$1/n$的$\pi$，而每增加一位$\pi$的数字，所需项数就多出十倍。@fig:elem-leibniz-partial-sums展示了缓慢的锯齿状变化。数字$4 S_n$为：

| $n$ | 1 | 2 | 3 | 4 | 10 | 100 | 1000 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $4 S_n$ | 4 | 2.66667 | 3.46667 | 2.89524 | 3.04184 | 3.13159 | 3.14059 |
| $\pi - 4 S_n$ | $-0.858$ | $0.475$ | $-0.325$ | $0.246$ | $0.0998$ | $0.0100$ | $0.00100$ |

::: figure fig:elem-leibniz-partial-sums {fig=n1-leibniz-partial-sums width=0.8}
这些数$4 S_n$对应$n = 1, \dots, 30$（个点）。它们依次位于$\pi$（虚线）的上方和下方，并位于@prop:leibniz-pi的曲线$\pi \pm 4/(2n + 1)$之内，且间隙缩小如$1/n$。
:::

相同的积分，将$x$代入1的位置，得到$\arctan x = x - x^3/3 + x^5/5 - \cdots$用于$|x| \le 1$，对于小的$x$，该积分收敛迅速。由于$\tan$具有加法公式，$\pi/4$是若干个小数的反正切值之和。例如$\arctan \tfrac12 + \arctan \tfrac13 = \pi/4$，由@exr:elem-tan-addition可得。马钦公式$\pi/4 = 4 \arctan \tfrac15 - \arctan \tfrac1{239}$属于@alg:machin，每项可多获得一位精度。

::: check chk:elem-tan
1. 求 $\arctan(1/x)$ 关于 $x > 0$ 的导数，并用 $\arctan(1/x) = \pi/2 - \arctan x$ 解释结果。
2. 莱布尼茨级数@prop:leibniz-pi至少取多少项，才能保证在$\pi/4$中误差小于$10^{-4}$？
3. 计算 $\arctan \tfrac12 \approx \tfrac12 - \tfrac1{24} + \tfrac1{160}$，并估计误差。
:::

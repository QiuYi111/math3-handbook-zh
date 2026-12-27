---
title: 三等分角
---

角$\theta$由三个点给出：顶点 0，一边上的点 1，另一边上的点$e^{i\theta}$。当$e^{i\theta}$是可构造数时，这个角是可构造的。由于$e^{i\theta} = \cos\theta + i\sin\theta$和$\sin\theta = \pm\sqrt{1 - \cos^2\theta}$，这恰好发生在$\cos\theta$可构造时（@prop:rcc-coordinates）。

## 三倍角公式

展开$(\cos\theta + i\sin\theta)^3 = \cos 3\theta + i\sin 3\theta$并取实部。利用$c = \cos\theta$和$\sin^2\theta = 1 - c^2$，
$$ \cos 3\theta = c^3 - 3c\sin^2\theta = 4c^3 - 3c . $$ {#eq:rcc-triple}
所以要把角$3\theta$三等分，就是解关于$c = \cos\theta$的三次方程$4c^3 - 3c = \cos 3\theta$。对于$3\theta = 90^\circ$，该三次方程是$4c^3 - 3c = 0$，根为$c = \cos 30^\circ = \sqrt 3/2$。对于$3\theta = 60^\circ$，该三次方程是$4c^3 - 3c = \frac12$。

::: proposition prop:rcc-cos20 (20 度的余弦)
数$x = 2\cos 20^\circ$是$x^3 - 3x - 1$的一个根，而该多项式在$\mathbb{Q}$上不可约。因此$\cos 20^\circ$在$\mathbb{Q}$上的次数是 3。
:::

::: proof
把$\theta = 20^\circ$代入@eq:rcc-triple：$4c^3 - 3c = \cos 60^\circ = \frac12$。两边乘以 2 并写成$x = 2c$，于是$x^3 - 3x - 1 = 0$。这个首一多项式的有理根都是整除 1 的整数。但$1 - 3 - 1 = -3$，且$-1 + 3 - 1 = 1$，所以这样的根不存在，该三次多项式由@thm:irrt-degree-three可知不可约。由于$\mathbb{Q}(\cos 20^\circ) = \mathbb{Q}(x)$，两者次数都是 3。
:::

::: lean prop:rcc-cos20
:::

$x^3 - 3x - 1$的三个根是$2\cos 20^\circ$、$2\cos 140^\circ$和$2\cos 260^\circ$，因为这些角的三倍都等于$60^\circ$（相差$360^\circ$的整数倍）。@fig:rcc-trisect展示这个角和相应的三次方程。

::: figure fig:rcc-trisect {fig=a5-rcc-trisect width=0.95}
左图：0 处的角$60^\circ$，单位圆上的点$e^{i\pi/3}$，以及它的三等分角$20^\circ$，对应$e^{i\pi/9}$。右图：函数$x^3 - 3x - 1$的图像，其三个实根为$2\cos 20^\circ \approx 1.879$、$2\cos 140^\circ \approx -1.532$和$2\cos 260^\circ \approx -0.347$。它们都不是有理数，所以每个根的次数都是 3。
:::

::: theorem thm:rcc-trisection (60 度的角不能三等分) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
$60^\circ$的角可构造，但$20^\circ$的角不可构造。因此，只用直尺和圆规无法三等分任意角。
:::

::: proof
点$e^{i\pi/3} = \frac12 + \frac{\sqrt 3}{2}i$可构造；它是以从 0 到 1 的线段为边的等边三角形的第三个顶点。如果角$20^\circ$可构造，那么$\cos 20^\circ$也可构造，由@thm:rcc-wantzel可知它的次数是 2 的幂。由@prop:rcc-cos20可知，它的次数是 3。一种能三等分任意角的作图，必定也能三等分由可构造点 0、1 和$e^{i\pi/3}$给出的角$60^\circ$，于是它就能由 0 和 1 构造出$e^{i\pi/9}$。
:::

这证明了 S16 的@thm:cns-impossible(b)。

## 可以三等分的角

该定理说的是对任意角的一种作图。许多单个的角是可以三等分的。

- $90^\circ$的角度：其三分之一，$30^\circ$，可用$\cos 30^\circ = \sqrt 3/2$作图构造。
- 角$180^\circ$：它的三分之一是$60^\circ$。
- 对每个角$3\theta$，若$\theta$可构造，例如$3 \cdot 15^\circ = 45^\circ$（@ex:rcc-tower-15）。

如果给定一个角$\varphi$，问题就是$\cos(\varphi/3)$是否位于$\mathbb{Q}(\cos\varphi)$的二次扩张塔的顶端，而不是$\mathbb{Q}$的。对于$\varphi = 60^\circ$，这两个域相同。@exr:rcc-trisect-criterion表明，$\varphi$可三等分当且仅当$4x^3 - 3x - \cos\varphi$在$\mathbb{Q}(\cos\varphi)$上可约。对于超越数$\cos\varphi$，该三次多项式在$\mathbb{Q}(\cos\varphi)$上不可约，所以大多数角不能三等分。

## 一把有刻度的尺子

再多一个工具，任何角都能三等分。S16 给出了出自《引理集》（署名阿基米德）的作图法（@rem:cns-neusis）。@fig:rcc-neusis则再次绘制了它。

::: figure fig:rcc-neusis {fig=a5-rcc-neusis width=0.7}
阿基米德用带刻度的直尺作角三等分。角 $3x$ 以 $O$ 为顶点，位于半径为 $r$ 的圆上，$B$ 在圆上。一把通过 $B$ 的直尺带有两个刻度 $C$ 和 $D$，间距为 $r$。移动直尺，直到 $D$ 落在过 $O$ 和 $C$ 的圆的直线上。此时 $D$ 处的角为 $x$。
:::

::: remark rem:rcc-neusis-cubic (为什么带刻度的直尺不在规则范围内)
“滑动直到$D$落在直线上”这一步，并不是先前画出的直线和圆相交。在坐标中，它解的是一个三次方程，即关于$\cos x$的@eq:rcc-triple。所以带刻度的直尺不受@prop:rcc-new-point-degree的次数限制，它也能作立方倍积。本章的定理讨论的是无刻度直尺。
:::

::: check chk:rcc-trisect
1. 使用@eq:rcc-triple证明$2\cos 40^\circ$是$x^3 - 3x + 1$的根。
2. 兰兰能把$45^\circ$的角三等分吗？本能把$30^\circ$的角三等分吗？
3. 角$3\theta$满足$\cos 3\theta = -\frac{9}{16}$。验证$c = \frac34$是$4c^3 - 3c = -\frac{9}{16}$的解。$\theta$可构造吗？
:::

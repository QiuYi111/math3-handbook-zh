---
title: 参考角与对称性
---

计算器给出$\sin 150^\circ = 0.5$，与$\sin 30^\circ$的值相同。它也给出$\cos 150^\circ \approx -0.866$，即$\cos 30^\circ$的相反数。这并非偶然。点$P(150^\circ)$是点$P(30^\circ)$关于$y$轴的镜像，如@fig:uci-reference所示。在本节中，我们利用S12的翻转与旋转，从锐角的值出发，得到正弦和余弦的所有值。

::: figure fig:uci-reference {fig=s19-uci-reference width=0.55}
角$150^\circ$与$x$轴成锐角$30^\circ$。点$P = P(150^\circ)$是点$Q = P(30^\circ)$关于$y$轴的镜像。
:::

## 圆的四种对称

关于坐标轴的每一种对称变换、关于直线$y = x$的翻折以及绕$O$旋转半周，都保持距离不变，因此它们都把单位圆映到自身。下面我们来找出它们分别把点$P(\theta)$映到哪里。

::: theorem thm:uci-symmetry (对称法则)
对于每一个角 $\theta$：

（a）$\sin(-\theta) = -\sin\theta$和$\cos(-\theta) = \cos\theta$；

（b）$\sin(180^\circ - \theta) = \sin\theta$和$\cos(180^\circ - \theta) = -\cos\theta$；

（c）$\sin(180^\circ + \theta) = -\sin\theta$和$\cos(180^\circ + \theta) = -\cos\theta$；

（d）$\sin(90^\circ - \theta) = \cos\theta$和$\cos(90^\circ - \theta) = \sin\theta$。
:::

::: proof
设 $P(\theta) = (x, y)$，所以 $x = \cos\theta$ 和 $y = \sin\theta$。

（a）关于$x$轴的翻转由@prop:mov-flip-axes将$(x, y)$变为$(x, -y)$。它让正$x$轴留在原处，并反转绕$O$的旋转方向，因为翻转会把平面翻过来。所以它把$\theta$的终边变到$-\theta$的终边，且$P(-\theta) = (x, -y)$。

（b）关于$y$轴的翻转将$(x, y)$变为$(-x, y)$。它把正$x$轴变到负$x$轴，即$180^\circ$的终边，并且反转旋转方向。所以从正$x$轴转过$\theta$到达的射线，变为从$180^\circ$的终边转过$-\theta$到达的射线。这是$180^\circ - \theta$的终边，且$P(180^\circ - \theta) = (-x, y)$。

（c）绕$O$的半周旋转是转过$180^\circ$，所以它把$\theta$的终边变到$180^\circ + \theta$的终边。由@prop:mov-half-turn可知，$P(180^\circ + \theta) = (-x, -y)$。

（d）直线$y = x$上的翻转由@prop:mov-flip-diagonal将$(x, y)$变为$(y, x)$。它把正$x$轴变到正$y$轴，即$90^\circ$的终边，并且反转旋转方向。与（b）一样，它把$\theta$的终边变到$90^\circ - \theta$的终边。所以$P(90^\circ - \theta) = (y, x)$。

每种情况下，我们都从像的坐标读出正弦和余弦。
:::

@fig:uci-symmetry展示了前三条规则。四个点$P(\theta)$、$P(-\theta)$、$P(180^\circ - \theta)$和$P(180^\circ + \theta)$构成一个矩形的四个顶点，其中心位于$O$，这些点的坐标仅在符号上不同。规则（d）是关于互补角的规则@prop:rtt-complement，现已推广到所有角度。

::: figure fig:uci-symmetry {fig=s19-uci-symmetry width=0.6}
点$P(\theta)$及其关于$x$轴的翻转、关于$y$轴的翻转和半周旋转的像。这四个点是一个矩形的四个顶点。
:::

只要正切有定义，用正弦的法则除以余弦的法则就得到正切的法则：$\tan(-\theta) = -\tan\theta$、$\tan(180^\circ - \theta) = -\tan\theta$和$\tan(180^\circ + \theta) = \tan\theta$。最后一条法则说明，正切在经过半周后就会重复，而不仅是在经过一周后才重复。

在S17的语言中，规则（a）说明余弦是偶函数，正弦是奇函数（@def:eo-even，@def:eo-odd）。第七章通过它们的图像展示了这一点。

## 参考角

::: definition def:uci-reference (参考角)
设$\theta$是处于标准位置、落在某一象限内的角。它的**参考角**是它的终边与$x$轴之间的锐角。
:::

当$\theta$在$0^\circ$和$360^\circ$之间时，参考角$\theta'$在$\theta$（第一象限）、$180^\circ - \theta$（第二象限）、$\theta - 180^\circ$（第三象限）、$360^\circ - \theta$（第四象限）。对于其他角，先求出落在$0^\circ$和$360^\circ$之间的终边相同的角。

::: proposition prop:uci-reference (由参考角求值)
设$\theta$位于一个象限，其参考角为$\theta'$。则$\sin\theta = \pm\sin\theta'$、$\cos\theta = \pm\cos\theta'$和$\tan\theta = \pm\tan\theta'$，其中每个符号是函数在$\theta$所在象限中的符号。
:::

::: proof
由@prop:uci-bounds可知，可以取$0^\circ < \theta < 360^\circ$。第二象限中$\theta = 180^\circ - \theta'$，第三象限中$\theta = 180^\circ + \theta'$，第四象限中$\theta = -\theta' + 360^\circ$，即$-\theta'$的值。由@thm:uci-symmetry可知，每种情况下$\theta$的正弦和余弦都与$\theta'$的正弦和余弦只差符号。符号就是该函数在$\theta$所在象限中的符号，如@fig:uci-signs所示。正切的法则可由除法得到。
:::

三个步骤可求得任意角度的值：确定象限，找出参考角，然后取参考角的值，并加上象限的符号。

::: example ex:uci-exact (精确值)
（a）$\sin 120^\circ$：该角位于第二象限，其参考角为$60^\circ$，在此象限正弦值为正。所以$\sin 120^\circ = \sin 60^\circ = \frac{\sqrt3}{2}$。

(b) $\cos 225^\circ$：第三象限，参考角为$45^\circ$，余弦为负数。所以$\cos 225^\circ = -\frac{\sqrt2}{2}$。

(c) $\tan 300^\circ$：第四象限，参考角为$60^\circ$，正切为负数。所以$\tan 300^\circ = -\sqrt3$。

（d）$\sin(-750^\circ)$：$-750^\circ + 3 \cdot 360^\circ = 330^\circ$，位于第四象限，参考角为$30^\circ$。所以$\sin(-750^\circ) = -\frac12$。
:::

::: pitfall pit:uci-reference-wrong (参考角是量到x轴的)
对于$\theta = 120^\circ$，参考角是$60^\circ$，即到负$x$轴的角度，而不是$30^\circ$，即到$y$轴的角度。如果用$30^\circ$会得到$\sin 120^\circ = \frac12$，这是错的。参考角一律以$x$轴为基准来量。
:::

::: check chk:uci-reference
1. 求$200^\circ$、$-50^\circ$和$520^\circ$的参考角。
2. 求$\cos 150^\circ$、$\sin 315^\circ$和$\tan 240^\circ$的精确值。
3. 已知$\sin 20^\circ \approx 0.342$，求$\sin 160^\circ$、$\sin 200^\circ$、$\sin(-20^\circ)$和$\cos 70^\circ$。
:::

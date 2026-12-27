---
title: 黄金三角形：18°、36°、54° 和 72°
---

第三部分的平分法从$30^\circ$或$45^\circ$开始，永远到不了正五边形的角$36^\circ$或$72^\circ$。对于这些角，我们需要一个新的三角形。一条线把这个三角形分成一个与它相似的小三角形和一个等腰三角形。

## 一个含有自身相似小三角形的三角形

一个**黄金三角形**是顶角为$36^\circ$的等腰三角形。它的底角相等，它们的和为$180^\circ - 36^\circ = 144^\circ$，因此每个底角是$72^\circ$。@fig:spa-golden(a)展示了一个边长为1的黄金三角形。

::: figure fig:spa-golden {fig=s19-spa-golden width=0.95}
(a) 黄金三角形$ABC$，其中$AB = AC = 1$，顶角为$36^\circ$。角$B$的平分线交$AC$于$D$，且$AD = BD = BC = x$。(b) 正五边形$ABCDE$，边长为1。对角线$AC$和$AD$在$A$处形成角$36^\circ$。
:::

::: theorem thm:spa-golden (黄金三角形的底边)
在腰长为 1 的黄金三角形中，底边是
$$ x = \frac{\sqrt5 - 1}{2} \approx 0.618 . $$
:::

::: proof
设三角形为$ABC$，其中$AB = AC = 1$，$\angle A = 36^\circ$，如图@fig:spa-golden(a)所示。设$x = BC$。角$B$的平分线交$AC$于$D$，并把角$72^\circ$分成两个$36^\circ$的角。

在三角形$ABD$中，$A$处的角和$B$处的角都等于$36^\circ$。所以$AD = BD$（@thm:iso-converse）。

在三角形$BCD$中，$B$处的角是$36^\circ$，$C$处的角是$72^\circ$。所以$D$处的角是$180^\circ - 36^\circ - 72^\circ = 72^\circ$。$C$处和$D$处的角相等，所以$BD = BC = x$。最后一步得出$AD = x$和$DC = 1 - x$。

三角形$ABC$和$BCD$的角相同，都是$36^\circ$、$72^\circ$和$72^\circ$，所以由AA判定（@thm:smr-aa）可知它们相似。在$ABC$中，底边与腰的比是$\frac{x}{1}$。在$BCD$中，底边是$DC$，即角$36^\circ$所对的边，两腰是$BC = BD = x$。所以
$$ \frac{x}{1} = \frac{1 - x}{x}, \qquad x^2 = 1 - x, \qquad x^2 + x - 1 = 0 . $$
由二次公式（@thm:qf-formula），得$x = \frac{-1 \pm \sqrt5}{2}$。长度为正数，故$x = \frac{\sqrt5 - 1}{2}$。
:::

你们在 S16 的 @exr:smr-golden 中遇到过这个三角形。数字 $\frac{1}{x} = \frac{2}{\sqrt5 - 1} = \frac{\sqrt5 + 1}{2} \approx 1.618$ 是 S15 第七章中提到的黄金比，它赋予了这个三角形名称。

## 36°的三角比与72°的三角比

@fig:spa-golden(a) 中每个等腰三角形都可分成两个直角三角形。从顶点到底边中点的线段垂直于底边（@cor:cgr-isosceles-half）。由此可求出这些三角比。

::: corollary cor:spa-golden-values (36°的余弦与72°的余弦)
$$ \cos 72^\circ = \sin 18^\circ = \frac{\sqrt5 - 1}{4} \approx 0.3090, \qquad \cos 36^\circ = \sin 54^\circ = \frac{\sqrt5 + 1}{4} \approx 0.8090 . $$
:::

::: proof
设$M$为$BC$的中点。三角形$ABM$在$M$处为直角，在$B$处的角为$72^\circ$，斜边为$AB = 1$。邻边是$BM = \frac{x}{2}$。所以$\cos 72^\circ = \frac{x}{2} = \frac{\sqrt5 - 1}{4}$。

接下来，三角形$ABD$是等腰三角形，其中$DA = DB = x$，底边为$AB = 1$，底角为$36^\circ$。设$N$为$AB$的中点。三角形$ADN$在$N$处为直角，在$A$处的角为$36^\circ$，斜边为$AD = x$，邻边为$AN = \frac12$。所以
$$ \cos 36^\circ = \frac{1/2}{x} = \frac{1}{2x} = \frac12 \cdot \frac{\sqrt5 + 1}{2} = \frac{\sqrt5 + 1}{4} . $$
由@prop:rtt-complement可得$18^\circ$和$54^\circ$的正弦值。
:::

其他的比值可由@prop:rtt-basic得出。例如，$\sin^2 36^\circ = 1 - \frac{(\sqrt5 + 1)^2}{16} = 1 - \frac{6 + 2\sqrt5}{16} = \frac{10 - 2\sqrt5}{16}$，所以
$$ \sin 36^\circ = \frac{\sqrt{10 - 2\sqrt5}}{4} \approx 0.5878 . $$
两个余弦值之间有一个简便规律：
$$ \cos 36^\circ - \cos 72^\circ = \frac{\sqrt5 + 1}{4} - \frac{\sqrt5 - 1}{4} = \frac12 . $$ {#eq:spa-difference}

::: pitfall pit:spa-golden-order (哪个根对应哪个角度)
这两个余弦值只是符号不同，因此很容易混淆。可以根据大小来判断：$72^\circ$接近$90^\circ$，所以它的余弦值较小（@prop:rtt-increasing）。较小的值$\frac{\sqrt5 - 1}{4} \approx 0.31$对应的是$72^\circ$。
:::

## 正五边形

每一个正五边形中都有一个黄金三角形。正五边形每个内角都是 $108^\circ$（@cor:pll-regular）。

::: example ex:spa-pentagon (正五边形的对角线)
正五边形$ABCDE$的边长为1。求其对角线$d$的长度。

三角形$ABC$中，$BA = BC = 1$，且在$B$处的角$108^\circ$102°，所以它的两个底角都是$\frac{180^\circ - 108^\circ}{2} = 36^\circ$。因此$\angle BAC = 36^\circ$；同理$\angle EAD = 36^\circ$。五边形在$A$处的角是$108^\circ$，所以$\angle CAD = 108^\circ - 36^\circ - 36^\circ = 36^\circ$，如图@fig:spa-golden(b)所示。

由SAS可知，三角形$ABC$和$AED$全等，因此$AC = AD = d$。于是$ACD$是一个黄金三角形，两腰为$d$，底边为$CD = 1$。它是腰长为1的黄金三角形的$d$倍，所以$1 = d \cdot \frac{\sqrt5 - 1}{2}$。因此
$$ d = \frac{2}{\sqrt5 - 1} = \frac{\sqrt5 + 1}{2} \approx 1.618 . $$
对角线等于边长乘以黄金比。还有另一种看法：从$B$作高，把三角形$ABC$分成两个直角三角形，斜边为$BA = 1$，在$A$处的角为$36^\circ$，邻边为$\frac{d}{2}$。所以$d = 2 \cos 36^\circ$，得到的是同一个数。
:::

## 哪些角有精确值？

现在，我们已经知道，从$0^\circ$到$90^\circ$之间所有$15^\circ$和$18^\circ$的倍数，以及$22.5^\circ$和$67.5^\circ$的精确值。第9章给出了正弦差公式。利用它，$\sin 3^\circ = \sin(18^\circ - 15^\circ)$也可以写成含平方根的精确值，每个$3^\circ$的倍数也同样如此。但$1^\circ$不同：它的正弦值无法写成由整数和平方根构成的表达式。对于这类角，计算器给出的是唯一实用的数值。

::: check chk:spa-golden
1. 为什么黄金三角形的底角是$72^\circ$？
2. 利用$\cos 36^\circ = \frac{\sqrt5 + 1}{4}$求$\cos^2 36^\circ$，并验证$\cos^2 36^\circ = \frac{1 + \cos 72^\circ}{2}$。
3. 正五边形的边长为10 cm。它的对角线有多长（精确到毫米）？
:::

---
title: 半角：15°和22.5°
---

我们知道$30^\circ$和$45^\circ$的三角比。那么这些角的一半的三角比能求出来吗？所用的工具是等腰三角形。它把直角三角形的一个角变成它的一半，同时所有长度都保持精确。

## 用等腰三角形平分一个角

::: lemma lem:spa-half (平分一个角)
设$ABC$是直角三角形，直角在$C$，锐角为$A$。将直角边$CA$从$A$起延长到点$D$，使$AD = AB$。则$\angle ADB = \frac{A}{2}$，且
$$ \tan \frac{A}{2} = \frac{BC}{AB + AC} = \frac{\sin A}{1 + \cos A} . $$
:::

::: proof
三角形$ABD$有$AD = AB$，所以其在$D$和$B$处的底角相等（@thm:cgr-base-angles）。角$BAC$是三角形$ABD$的外角，因此它等于两个远端内角之和（@cor:pll-exterior-angle）。所以$A = 2 \angle ADB$，且$\angle ADB = \frac{A}{2}$。

三角形 $DCB$ 在 $C$ 处是直角，在 $D$ 处的角为 $\frac{A}{2}$。这个角的对边是 $BC$，邻边是 $DC = DA + AC = AB + AC$。这样就得到 $\tan \frac{A}{2}$ 的第一个形式。把分子和分母同除以 $AB$，并利用 $\frac{BC}{AB} = \sin A$ 和 $\frac{AC}{AB} = \cos A$。这样就得到第二个形式。
:::

第二种形式是@exr:rtt-half-tangent法则，你在之前用角平分线定理证明过。这里给出另一种不涉及角平分线的证明。@fig:spa-fifteen展示了角度$30^\circ$和$45^\circ$的构造。

::: figure fig:spa-fifteen {fig=s19-spa-fifteen width=1}
(a) 这个三角形的两个角为 $30^\circ$ 和 $60^\circ$，直角边为 $BC = 1$，斜边为 $AB = 2$。把直角边 $CA$ 延长 $AD = 2$，在 $D$ 处的角为 $15^\circ$。(b) 用半个正方形作同样的构造，两条直角边都是 1，斜边为 $\sqrt2$。在 $D$ 处的角为 $22.5^\circ$。
:::

## 15度和75度的角

按@fig:spa-fifteen(a)的方法，将@lem:spa-half用于等边三角形的一半。此时$BC = 1$，$AC = \sqrt3$，$AB = AD = 2$，所以$DC = 2 + \sqrt3$。三角形$DCB$的斜边$DB$由勾股定理求得：
$$ DB^2 = 1^2 + (2 + \sqrt3)^2 = 1 + 4 + 4\sqrt3 + 3 = 8 + 4\sqrt3 . $$
这个根有更简单的形式。由于$(\sqrt6 + \sqrt2)^2 = 6 + 2\sqrt{12} + 2 = 8 + 4\sqrt3$，且$\sqrt6 + \sqrt2$为正数，故$DB = \sqrt6 + \sqrt2$。

::: proposition prop:spa-fifteen (15°和75°的三角比)
$$ \sin 15^\circ = \frac{\sqrt6 - \sqrt2}{4}, \qquad \cos 15^\circ = \frac{\sqrt6 + \sqrt2}{4}, \qquad \tan 15^\circ = 2 - \sqrt3 . $$
$75^\circ$的三角比就是这些数，只是正弦和余弦互换；并且$\tan 75^\circ = 2 + \sqrt3$。
:::

::: proof
在三角形$DCB$中，$D$处的角是$15^\circ$，对边是1，邻边是$2 + \sqrt3$，斜边是$\sqrt6 + \sqrt2$。所以
$$ \tan 15^\circ = \frac{1}{2 + \sqrt3} = \frac{2 - \sqrt3}{(2 + \sqrt3)(2 - \sqrt3)} = \frac{2 - \sqrt3}{4 - 3} = 2 - \sqrt3, $$
并且$\sin 15^\circ = \frac{1}{\sqrt6 + \sqrt2} = \frac{\sqrt6 - \sqrt2}{6 - 2} = \frac{\sqrt6 - \sqrt2}{4}$。

对于余弦，$\cos^2 15^\circ = 1 - \sin^2 15^\circ = 1 - \frac{8 - 4\sqrt3}{16} = \frac{8 + 4\sqrt3}{16}$，这是$\frac{\sqrt6 + \sqrt2}{4}$的平方。余弦为正，所以$\cos 15^\circ = \frac{\sqrt6 + \sqrt2}{4}$。

角$75^\circ$是角$15^\circ$的余角，因此@prop:rtt-complement给出了它的三角比。特别地，$\tan 75^\circ = \frac{1}{2 - \sqrt3} = 2 + \sqrt3$。
:::

用计算器验算：$\frac{\sqrt6 - \sqrt2}{4} \approx \frac{2.4495 - 1.4142}{4} \approx 0.2588$，而$\sin 15^\circ \approx 0.2588$。

::: pitfall pit:spa-roots (根号不能拆到加法上)
$\sqrt{8 + 4\sqrt3}$不等于$\sqrt8 + \sqrt{4\sqrt3}$，且$\sqrt{a + b}$不等于$\sqrt a + \sqrt b$（@prop:surd-sum）。要检验像$\sqrt{8 + 4\sqrt3} = \sqrt6 + \sqrt2$这样的等式，可将右边平方后进行比较。两边必须都是正数。
:::

## 22.5° 的角

同样的半平方构造得到$45^\circ$的一半。在@fig:spa-fifteen(b)中，$BC = AC = 1$且$AB = AD = \sqrt2$，所以$DC = 1 + \sqrt2$。然后
$$ \tan 22.5^\circ = \frac{1}{1 + \sqrt2} = \frac{\sqrt2 - 1}{(\sqrt2 + 1)(\sqrt2 - 1)} = \sqrt2 - 1 \approx 0.4142 . $$ {#eq:spa-tan-22}
斜边是 $DB = \sqrt{1 + (1 + \sqrt2)^2} = \sqrt{4 + 2\sqrt2}$。这个根式无法再化简，正弦和余弦都变成了嵌套的根式：
$$ \sin 22.5^\circ = \frac{\sqrt{2 - \sqrt2}}{2}, \qquad \cos 22.5^\circ = \frac{\sqrt{2 + \sqrt2}}{2} . $$ {#eq:spa-sin-22}
@exr:spa-twenty-two请你证明它们。将它们与$\cos 45^\circ = \frac{\sqrt2}{2}$比较：每再平分一次，就会多一个根号在里面。@exr:spa-half-cos解释了原因。

## 一个正十二边形

::: example ex:spa-dodecagon (正十二边形)
一个正十二边形的顶点在一个半径为1、圆心为$O$的圆上。求它的边长、周长和面积。

连接$O$与12个顶点。这样就把多边形分成12个等腰三角形，每个三角形的腰长为1，在$O$处的顶角为$\frac{360^\circ}{12} = 30^\circ$。由@exr:rtt-chord可知，边长为$2 \sin 15^\circ = \frac{\sqrt6 - \sqrt2}{2} \approx 0.5176$。周长为$6(\sqrt6 - \sqrt2) \approx 6.212$。

对于每个三角形的面积$OPQ$，以$OP$为底边。从$Q$到直线$OP$的高，是在斜边为$OQ = 1$的直角三角形中$30^\circ$角所对的腰，所以高是$\sin 30^\circ = \frac12$。一个三角形的面积是$\frac12 \cdot 1 \cdot \frac12 = \frac14$，多边形的面积是$12 \cdot \frac14 = 3$。
:::

半径为1的圆，周长是$2\pi \approx 6.283$，面积是$\pi \approx 3.142$。12边形接近圆，所以它的周长和面积也接近这些数。阿基米德用这种多边形求出了$\pi$的上下界，他把角一次又一次平分，直到96边形。

::: check chk:spa-half
1. 用@lem:spa-half和边长为3、4、5的三角形，求边3所对角的一半的正切值。
2. 求 $\tan 75^\circ$ 和 $\tan 15^\circ$，并验证它们的乘积为 1。为什么必须是 1？
3. $\sin 15^\circ$是$\sin 30^\circ$的一半吗？比较两个小数。
:::

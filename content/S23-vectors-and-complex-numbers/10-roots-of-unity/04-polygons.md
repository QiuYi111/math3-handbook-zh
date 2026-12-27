---
title: 正多边形
---

单位根给出以$0$为中心、一个顶点在$1$的正多边形。画出的正多边形，中心可以在任意位置，朝向也可以任意。复数用一个减法和一个乘法就能处理这种情况。

## 从中心和一个顶点出发构造一个多边形

设一个有$n$条边的正多边形，其中心为$c$，顶点为$v$。将平面平移$-c$，使得中心移动到$0$，顶点移动到$v - c$。此时，顶点是$(v - c)^n$的$n$次方根，由@thm:uni-nth-roots可知，它们是$(v - c)\,\omega^k$。再平移$c$回去。该多边形顶点按逆时针顺序排列为：
$$ c + (v - c)\,\omega^k, \qquad k = 0, 1, \dots, n - 1. $$ {#eq:uni-polygon}

::: example ex:uni-square-centre
一个正方形的中心是$c = 1 + i$，顶点是$3 + i$。求它的其他顶点。

这里$n = 4$、$\omega = i$和$v - c = 2$。由@eq:uni-polygon可知，顶点是$1 + i + 2i^k$：
$$ 3 + i, \qquad 1 + 3i, \qquad -1 + i, \qquad 1 - i. $$
从中心指向每个顶点的箭头，是前一个箭头旋转了$90^\circ$，也就是乘以了$i$（@fig:unity-square-centre）。
:::

::: figure fig:unity-square-centre {fig=s23-unity-square-centre width=0.5}
中心为$c = 1 + i$、顶点为$3 + i$的正方形。从$c$指向下一个顶点的箭头，等于从$c$指向$3 + i$的箭头乘以$i$。
:::

## 转向的边

沿一个具有$n$条边的正多边形逆时针行走。在每个顶点处，你向左转相同的角度；转$n$次后，你再次面向最初的方向。因此每次转角为$\frac{2\pi}{n}$，每条边作为箭头，都是前一条边乘以$\omega$。对于按逆时针顺序排列的顶点$a_0, a_1, \dots, a_{n - 1}$，
$$ a_{k + 1} - a_k = \omega\,(a_k - a_{k - 1}). $$
对于三角形，这条规则给出一个由一个方程构成的检验方法。

::: proposition prop:uni-equilateral (等边三角形)
设$a$和$b$为两个不同的复数，设$c$为一个复数，并设$\omega = \cos\frac{2\pi}{3} + i\sin\frac{2\pi}{3}$。以$a$、$b$、$c$为顶点且按逆时针顺序排列的三角形是等边三角形，当且仅当
$$ a + \omega b + \omega^2 c = 0. $$ {#eq:uni-equilateral}
:::

::: proof
首先我们证明：该三角形是等边三角形且按逆时针排列，当且仅当$c - b = \omega\,(b - a)$。如果三角形是等边三角形且按逆时针排列，那么在点$b$处，从$a$出发的路径向左转了（@fig:unity-equilateral）$\frac{2\pi}{3}$，并且三条边长度相等。因此，$c - b$是$b - a$向左转$\frac{2\pi}{3}$后的结果，即$\omega\,(b - a)$。反之，设$c - b = \omega\,(b - a)$。则$|c - b| = |b - a|$，并且路径在$b$处向左转。由@thm:uni-sum-zero得$1 + \omega = -\omega^2$，所以
$$ a - c = -(b - a) - (c - b) = -(1 + \omega)(b - a) = \omega^2\,(b - a), $$
同时$|a - c| = |b - a|$也成立。所以三条边长度相等。

其次，$c - b = \omega\,(b - a)$等于$\omega a - (1 + \omega)\,b + c = 0$，即$\omega a + \omega^2 b + c = 0$。乘以$\omega^2 \ne 0$，并使用$\omega^3 = 1$和$\omega^4 = \omega$：得到$a + \omega b + \omega^2 c = 0$。
:::

::: lean prop:uni-equilateral
:::

::: figure fig:unity-equilateral {fig=s23-unity-equilateral width=0.55}
等边三角形$a$、$b$、$c$按逆时针顺序排列。在每个顶点，路径向左转$\frac{2\pi}{3}$，因此每条边都是前一条边乘以$\omega$。
:::

::: example ex:uni-third-vertex
求点 $c$，使得 $0$、$2$、$c$按逆时针顺序构成等边三角形。

由@prop:uni-equilateral的证明，将$a = 0$和$b = 2$代入$c = b + \omega\,(b - a)$。所以
$$ c = 2 + 2\omega = 2 + 2\left(-\frac{1}{2} + \frac{\sqrt{3}}{2}\,i\right) = 1 + \sqrt{3}\,i. $$
边长为$2$的等边三角形的高为$\sqrt{3}$，这与结果一致。
:::

::: pitfall pit:uni-orientation (同一侧的两个三角形)
两个等边三角形共用从$a$到$b$的边：一个位于直线$ab$的某一侧，另一个位于另一侧。公式$c = b + \omega\,(b - a)$给出位于从$a$到$b$的箭头左侧的等边三角形，此时$a$、$b$、$c$按逆时针顺序排列。另一个是$c' = b + \overline{\omega}\,(b - a)$。使用@eq:uni-equilateral检验时必须按逆时针顺序取顶点；如果顺序相反，则使用$a + \omega c + \omega^2 b = 0$。
:::

## 正五边形

由@eq:uni-cos72求得的$\cos 72^\circ$的值，给出了单位圆中正五边形的边长。

::: example ex:uni-pentagon-side
设$\omega = \cos 72^\circ + i\sin 72^\circ$，并设$s = |1 - \omega|$为五次单位根所构成的正五边形的边长。则
$$ s^2 = (1 - \omega)(1 - \overline{\omega}) = 1 - (\omega + \overline{\omega}) + \omega\overline{\omega} = 2 - 2\cos 72^\circ = 2 - \frac{\sqrt{5} - 1}{2} = \frac{5 - \sqrt{5}}{2}. $$
所以$s = \sqrt{\frac{5 - \sqrt{5}}{2}} \approx 1.176$（@fig:unity-pentagon）。
:::

::: figure fig:unity-pentagon {fig=s23-unity-pentagon width=0.5}
五次单位根构成的正五边形。从$\omega$向实轴作垂线，垂足位于$\cos 72^\circ = \frac{\sqrt{5} - 1}{4}$，边长为$s = \sqrt{(5 - \sqrt{5})/2}$。
:::

::: remark rem:uni-construct (直尺与圆规)
数$\frac{\sqrt{5} - 1}{4}$可由整数经过四则运算和一次开平方得到。这类长度可以用直尺和圆规作图。因此，正五边形可以用这两种工具作出：在实轴上标出$\cos 72^\circ$，再向上到单位圆。1798年以前，高斯还是个学生，他发现$\cos\frac{2\pi}{17}$也只需要平方根，因此也能作出正十七边形@oconnor1996b。对于其他边数，比如7，则无法做到@stillwell2010。这一结论的证明需要后续卷次中的代数知识。
:::

::: check chk:uni-polygons
1. 一个正方形的中心是$0$，顶点是$1 + 2i$。求它的其他顶点。
2. 使用@eq:uni-equilateral检验$0$、$2$、$1 + \sqrt{3}\,i$是否构成等边三角形。
3. 一个等边三角形有中心$0$和一个顶点$2i$。求它的其他两个顶点。
:::

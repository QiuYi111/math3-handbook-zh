---
title: 单位圆
---

在第一章中，锐角的正弦来自直角三角形，这个比值与三角形的大小无关。因此，我们可以取斜边为1的三角形。此时，正弦等于对边，余弦等于邻边。如果斜边是圆心为$O$的圆的半径，那么这两条边就是半径终点的坐标。这个想法适用于任意角度。

## 定义

::: definition def:uci-unit-circle (单位圆)
**单位圆**是圆心为$O(0, 0)$、半径为1的圆。根据距离公式@eq:pyt-distance，它是所有满足$x^2 + y^2 = 1$的点$(x, y)$组成的集合。
:::

角$\theta$在标准位置时，其终边是一条从$O$出发的射线。它与单位圆相交于唯一一点，我们称该点为$P(\theta)$。

::: definition def:uci-sin-cos (任意角的正弦、余弦和正切)
设$P(\theta) = (x, y)$为角$\theta$的终边与单位圆的交点。则
$$ \cos\theta = x, \qquad \sin\theta = y, \qquad \tan\theta = \frac{y}{x} \quad \text{when } x \ne 0. $$
所以 $P(\theta) = (\cos\theta, \sin\theta)$。当 $x = 0$时，$\theta$的正切值未定义。
:::

$\theta$的**余弦**是$P(\theta)$的横坐标，**正弦**是纵坐标。**正切**是二者之商，即$\tan\theta = \frac{\sin\theta}{\cos\theta}$。@fig:uci-unit-circle显示的是$\theta = 140^\circ$对应的点。它的横坐标为负，所以$\cos 140^\circ < 0$；纵坐标为正，所以$\sin 140^\circ > 0$。

::: figure fig:uci-unit-circle {fig=s19-uci-unit-circle width=0.55}
单位圆上$\theta = 140^\circ$对应的点$P(\theta)$，其横坐标是$\cos\theta$，纵坐标是$\sin\theta$。
:::

## 旧定义与新定义

新定义在两者都适用的地方必须与旧定义一致。对于锐角来说确实如此。

::: proposition prop:uci-agree (与直角三角形中的定义一致)
设 $0^\circ < \theta < 90^\circ$。则 $\sin\theta$、$\cos\theta$ 和 $\tan\theta$ 为 @def:uci-sin-cos 中锐角 $\theta$ 的 @def:rtt-trig 的比值。
:::

::: proof
点$P(\theta) = (x, y)$位于第一象限，所以$x > 0$和$y > 0$。设$Q = (x, 0)$。三角形$OQP$在$Q$处有一个直角，斜边为$OP = 1$，角$\theta$在$O$处。角$\theta$的对边是$QP = y$，角$\theta$的邻边是$OQ = x$。根据第一章，角$\theta$的正弦是$\frac{y}{1} = y$，余弦是$\frac{x}{1} = x$，正切是$\frac{y}{x}$。这些就是@def:uci-sin-cos的值。
:::

对于位于$0^\circ$与$180^\circ$之间的角度，此定义也与第四章的定义一致，该定义是通过终边上的点的坐标来确定的。从现在起，所有角度都有一个正弦、一个余弦和一个正切值。计算器可以计算出每一个角度的这些值：尝试$\sin 140^\circ \approx 0.643$和$\cos 140^\circ \approx -0.766$。

## 坐标轴上的值以及坐标轴之间的值

四个象限角的点都在坐标轴上，我们可以从图中读出它们的值：

| $\theta$ | $0^\circ$ | $90^\circ$ | $180^\circ$ | $270^\circ$ |
|---|---|---|---|---|
| $P(\theta)$ | $(1, 0)$ | $(0, 1)$ | $(-1, 0)$ | $(0, -1)$ |
| $\cos\theta$ | 1 | 0 | $-1$ | 0 |
| $\sin\theta$ | 0 | 1 | 0 | $-1$ |
| $\tan\theta$ | 0 | 未定义 | 0 | 未定义 |

::: proposition prop:uci-bounds (取值范围与周期)
对于任意角$\theta$：

（a）$-1 \le \sin\theta \le 1$和$-1 \le \cos\theta \le 1$；

（b）对每个整数$k$，都有$\sin(\theta + k \cdot 360^\circ) = \sin\theta$和$\cos(\theta + k \cdot 360^\circ) = \cos\theta$，且在有定义的地方，正切函数也满足同样的关系。
:::

::: proof
（a）点$(\cos\theta, \sin\theta)$位于单位圆上，所以$\cos^2\theta + \sin^2\theta = 1$。平方永不为负，所以$\sin^2\theta \le 1$，且$-1 \le \sin\theta \le 1$。同理，对余弦也成立。

（b）角$\theta$和角$\theta + k \cdot 360^\circ$由@prop:uci-coterminal可知是终边相同的角。它们的终边相同，所以对应同一个点$P$，坐标也相同。
:::

证明中的方程$\cos^2\theta + \sin^2\theta = 1$对每一个角度都成立。第八章从它开始。

## 四个象限中的符号

$\cos\theta$的符号是$P(\theta)$第一个坐标的符号，$\sin\theta$的符号是它的第二个坐标的符号。当两个坐标同号时，正切为正。图@fig:uci-signs汇总了各三角函数在各个象限的符号。

::: figure fig:uci-signs {fig=s19-uci-signs width=0.5}
正弦、余弦和正切在四个象限中的符号。第一象限中三者都为正。在其余每个象限中，恰好一个为正。
:::

::: example ex:uci-signs (判断符号)
（a）$250^\circ$位于第三象限，因此$\sin 250^\circ < 0$、$\cos 250^\circ < 0$和$\tan 250^\circ > 0$。

(b) 若$\sin\theta > 0$和$\tan\theta < 0$，则$\theta$位于第二象限：正弦在前两个象限为正，其中正切仅在第二象限为负。
:::

::: example ex:uci-wheel (座位的高度)
将@fig:uci-opening中的轮的圆心$C$放在原点，座位$A$在正$x$轴上。轮的半径为10，所以座位在以10为半径的圆上运动。转过$\theta$后，座位在角$\theta$的终边上，到$C$的距离为10。在第4节中我们证明它位于点$(10\cos\theta, 10\sin\theta)$。所以它离地面的高度是$12 + 10\sin\theta$。当$\theta = 210^\circ$时，计算器给出$\sin 210^\circ = -0.5$，高度为$12 - 5 = 7$米。
:::

::: pitfall pit:uci-tan-ninety (90度的正切值)
$P(90^\circ) = (0, 1)$，而商$\frac{1}{0}$没有值。所以$\tan 90^\circ$不存在，$\tan 270^\circ$也不存在，与它们终边相同的任何角的正切也都不存在。计算器计算$\tan 90$时会显示错误。这并不意味着正切是“无穷大”：它在那里没有值。
:::

::: check chk:uci-unit-circle
1. 求 $\sin\theta$、$\cos\theta$ 和 $\tan\theta$ 对于 $\theta = 180^\circ$、$-90^\circ$ 和 $450^\circ$ 的值。
2. 在哪个象限：$\cos\theta < 0$和$\tan\theta > 0$？
3. 点 $\left(-\frac{5}{13}, -\frac{12}{13}\right)$ 是 $P(\theta)$。验证它在单位圆上，并求出 $\sin\theta$、$\cos\theta$ 和 $\tan\theta$。
:::

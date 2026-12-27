---
title: 30°、45°和60°的角
---

在第1章中，我们不用计算器就求出了$\sin 45^\circ = \frac{\sqrt2}{2}$（@ex:rtt-forty-five）。另外两个角$30^\circ$和$60^\circ$的值也是同一类型。我们从S16的两个特殊三角形中读出这三个值。

## 已知三边的两个三角形

角$30^\circ$、$45^\circ$和$60^\circ$是本章的**特殊角**。每个角都是一条三边长度已知的直角三角形中的角。@fig:spa-special展示了这两个三角形。我们选取最小的边长，以避免出现分数。

::: figure fig:spa-special {fig=s19-spa-special width=0.9}
（a）一条对角线把边长为1的正方形分成两个直角三角形。每个三角形都有两个$45^\circ$的角，两条直角边都是1，斜边是$\sqrt2$。（b）一条高把边长为2的等边三角形分成两个直角三角形。每个三角形的两个角是$30^\circ$和$60^\circ$，斜边是2，两条直角边是1和$\sqrt3$。
:::

在（a）中，勾股定理给出对角线$\sqrt{1 + 1} = \sqrt2$。在（b）中，等边三角形的高与底边交于中点（@cor:cgr-isosceles-half），所以短直角边为1。勾股定理给出高$\sqrt{4 - 1} = \sqrt3$。半个三角形的顶角是$60^\circ$的一半，短直角边1是它的对边。这就是@prop:pyt-special中$s = 1$的结论。

::: proposition prop:spa-values (特殊角的比值)
$$ \sin 30^\circ = \frac12, \qquad \cos 30^\circ = \frac{\sqrt3}{2}, \qquad \tan 30^\circ = \frac{1}{\sqrt3} = \frac{\sqrt3}{3}, $$
$$ \sin 45^\circ = \frac{\sqrt2}{2}, \qquad \cos 45^\circ = \frac{\sqrt2}{2}, \qquad \tan 45^\circ = 1, $$
$$ \sin 60^\circ = \frac{\sqrt3}{2}, \qquad \cos 60^\circ = \frac12, \qquad \tan 60^\circ = \sqrt3 . $$
:::

::: proof
对于$45^\circ$，使用@fig:spa-special中的三角形（a）。对边和邻边均为1，斜边是$\sqrt2$。因此得$\sin 45^\circ = \cos 45^\circ = \frac{1}{\sqrt2}$和$\tan 45^\circ = \frac11 = 1$。将$\frac{1}{\sqrt2}$的分子和分母同时乘以$\sqrt2$，得到$\frac{\sqrt2}{2}$。

对于$30^\circ$，使用三角形（b）。$30^\circ$的对边是1，邻边是$\sqrt3$，斜边是2。所以$\sin 30^\circ = \frac12$，$\cos 30^\circ = \frac{\sqrt3}{2}$和$\tan 30^\circ = \frac{1}{\sqrt3} = \frac{\sqrt3}{3}$。

对于$60^\circ$，使用同一个三角形，但从另一个锐角来看。此时对边是$\sqrt3$，邻边是1。所以$\sin 60^\circ = \frac{\sqrt3}{2}$，$\cos 60^\circ = \frac12$和$\tan 60^\circ = \sqrt3$。
:::

$60^\circ$的值就是$30^\circ$的值，只是正弦和余弦互换。这与@prop:rtt-complement一致，因为$30^\circ$和$60^\circ$互为余角。你可以用第1章的表格核对数值：$\frac{\sqrt3}{2} \approx 0.8660$和$\sqrt3 \approx 1.7321$。

## 需要记住的表格

九个值可以放在一个表格里。读一列就能得到一个角的三个比值。

| | $30^\circ$ | $45^\circ$ | $60^\circ$ |
|---|---|---|---|
| $\sin$ | $\frac12$ | $\frac{\sqrt2}{2}$ | $\frac{\sqrt3}{2}$ |
| $\cos$ | $\frac{\sqrt3}{2}$ | $\frac{\sqrt2}{2}$ | $\frac12$ |
| $\tan$ | $\frac{\sqrt3}{3}$ | 1 | $\sqrt3$ |

忘记表格时，几秒钟就能重建它。把正弦写成
$$ \sin 30^\circ = \frac{\sqrt1}{2}, \qquad \sin 45^\circ = \frac{\sqrt2}{2}, \qquad \sin 60^\circ = \frac{\sqrt3}{2} . $$ {#eq:spa-pattern}
根号下的数字依次是1、2、3。由@prop:rtt-complement，余弦就是把这三个数字倒过来写。正切等于正弦除以余弦（@prop:rtt-basic）。

@fig:spa-quarter用一幅图展示这个规律。把三个斜边为1的直角三角形叠放在一起，使它们的角顶点在同一点$O$。斜边的端点落在半径为1的圆上。高就是正弦值，它们随角增大，正如@prop:rtt-increasing所说。

::: figure fig:spa-quarter {fig=s19-spa-quarter width=0.55}
一个半径为1、圆心为$O$的四分之一圆。位于$30^\circ$、$45^\circ$和$60^\circ$处的半径分别是三个直角三角形的斜边。它们的高分别为$\frac{\sqrt1}{2}$、$\frac{\sqrt2}{2}$和$\frac{\sqrt3}{2}$，即这三个角的正弦。
:::

这个规律不能简单地推广到其他角。$75^\circ$的正弦不是$\frac{\sqrt4}{2} = 1$。第3节将求出它的真实值。

::: pitfall pit:spa-half-root (哪个比值是二分之一)
学生常混淆$\sin 30^\circ$和$\cos 30^\circ$。看图，不要凭记忆：在等边三角形的一半中，最短的边对着最小的角（@thm:iso-larger-side）。所以$30^\circ$的对边是短直角边1，从而$\sin 30^\circ = \frac12$。小于$\frac12$的正弦值属于小于$30^\circ$的角。
:::

## 从精确值回到角度

由@cor:rtt-one-angle可知，一个锐角由它的三个比值中的任意一个确定。因此，当某个比值等于表中的某个数值时，我们就能确切地知道这个角。

::: example ex:spa-reverse (由精确比值求角)
求下列各题中锐角$A$。

（a）$\tan A = \sqrt3$。查表可得$\tan 60^\circ = \sqrt3$，所以$A = 60^\circ$。

（b）$2 \cos A = \sqrt2$。所以$\cos A = \frac{\sqrt2}{2} = \cos 45^\circ$，因此$A = 45^\circ$。

（c）$\sin A = \frac{1}{\sqrt{4}}$。这是$\frac12 = \sin 30^\circ$，所以$A = 30^\circ$。

（d）$\sqrt3 \tan A = 1$。所以$\tan A = \frac{1}{\sqrt3} = \tan 30^\circ$，因此$A = 30^\circ$。
:::

::: example ex:spa-roof (夹角为精确角的屋顶)
屋顶在水平方向每前进$3\sqrt3$米，就升高3米。屋顶与水平面的夹角$A$满足$\tan A = \frac{3}{3\sqrt3} = \frac{1}{\sqrt3}$。所以$A = 30^\circ$恰好成立。屋顶的斜面是斜边，长为$\frac{3}{\sin 30^\circ} = 6$米。
:::

::: check chk:spa-values
1. 凭记忆写出九个数值的表格，再用@fig:spa-special核对。
2. 已知$\sqrt2 \sin A = 1$，求锐角$A$；已知$\tan B = \frac{\sqrt3}{3}$，求锐角$B$。
3. $\sin 30^\circ$和$\cos 30^\circ$哪个更大？用表格和@prop:rtt-increasing说明。
:::

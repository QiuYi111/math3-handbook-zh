---
title: 带除法的公式
---

一段路程长$120$公里。所需时间取决于速度。以每小时$60$公里的速度行驶，需$2$小时；以每小时$40$公里的速度行驶，需$3$小时。@fig:for-speed-table列出了更多速度。

::: figure fig:for-speed-table {fig=s11-for-speed-table width=0.85}
行车时间$t$的单位是小时，路程为$120$公里，速度为$v$公里每小时。表中每一列都有$v \cdot t = 120$。对于$v = 0$，没有时间：汽车永远到不了。
:::

速度等于距离除以时间：$v = \frac{d}{t}$。在表格的每一列中，$v \cdot t = 120$。因此，时间等于距离除以速度：$t = \frac{120}{v}$。我们现在用字母来表示这种变式。

::: example ex:for-time-subject (让 t 成为 v = d/t 的主元)
把$v = \frac{d}{t}$的主元变更为$t$。这里$t > 0$，并且$v > 0$。

$$
\begin{aligned} v&=\frac{d}{t}&& \text{start}\\ vt&=d&& \text{multiply by } t\\ t&=\frac{d}{v}&& \text{divide by } v \end{aligned}
$$

用表格检验：$d = 120$和$v = 40$得到$t = \frac{120}{40} = 3$。遮住右边部分，重新进行步骤。
:::

字母$t$原来在分数线下面。第一步把它移上来：两边同乘以$t$。然后$t$成为一个因数，再除以$v$，它就单独剩下了。

::: proposition prop:for-divide-subject (改变 v = d/t 的主元)
设$d$、$v$、$t$为数，满足$t \ne 0$和$v \ne 0$。则$v = \frac{d}{t}$成立当且仅当$t = \frac{d}{v}$成立。
:::

::: proof
假设 $v = \frac{d}{t}$。两边同乘以 $t$：$vt = d$。两边同除以 $v$，这是因为 $v \ne 0$：$t = \frac{d}{v}$。现在假设 $t = \frac{d}{v}$。两边同乘以 $v$：$tv = d$。两边同除以 $t$，这是因为 $t \ne 0$：$v = \frac{d}{t}$。
:::

::: lean prop:for-divide-subject
:::

## 记忆提示

许多学习者会画@fig:for-triangle的三角形。遮住你想求的字母，另外两个字母就显示公式：并排表示相乘，上下排列表示相除。

::: figure fig:for-triangle {fig=s11-for-triangle width=0.85}
（a）三角形，$d$在上面，$v$、$t$在下面。（b）遮住$d$：你看到$vt$。（c）遮住$v$：你看到$d$除以$t$。（d）遮住$t$：你看到$d$除以$v$。
:::

三角形能帮你记忆，但它不是理由。真正的理由是证明中的两个操作：两边同乘、两边同除。三角形只适用于一个字母乘积形式的公式，例如$d = vt$或$A = lw$。它不适用于$F = 1.8C + 32$，因为那个公式还要加上一个数。对两边做同样的操作适用于每一个公式。

::: pitfall pit:for-divide-zero (不要除以可能为0的字母)
看这个错误的论证：$0 \cdot 2 = 0 \cdot 5$，所以两边同时除以$0$，得到$2 = 5$。两边同时除以$0$是错误的步骤。当你用一个字母去除等式两边时，该字母不能为$0$。由$A = lw$可得$w = \frac{A}{l}$，仅当$l \ne 0$成立时。在行程中，$t = \frac{120}{v}$在$v = 0$处无定义，如@fig:for-speed-table的最后一列所示。
:::

::: pitfall pit:for-wrong-inverse (使用正确的逆运算)
由$v = \frac{d}{t}$，一些学习者写出$t = dv$或$t = \frac{v}{d}$。用$d = 120$、$t = 2$和$v = 60$来检验。然后$dv = 7200$，而$\frac{v}{d} = 0.5$，但$t = 2$。只有$t = \frac{d}{v} = \frac{120}{60} = 2$能通过检验。用数检验能很快发现错误。
:::

::: example ex:for-mean (让 b 成为平均数公式的主元)
两个成绩$a$和$b$的平均数是$m = \frac{a + b}{2}$。让$b$成为主元。

$$
\begin{aligned} m&=\frac{a+b}{2}&& \text{start}\\ 2m&=a+b&& \text{multiply by 2}\\ 2m-a&=b&& \text{take away } a\\ b&=2m-a&& \text{turn round} \end{aligned}
$$

测试：如果 $a = 12$ 且你想要平均值 $m = 15$，你需要 $b = 30 - 12 = 18$。检查：$\frac{12 + 18}{2} = 15$。
:::

::: check chk:for-division
1. 让$d$成为$v = \frac{d}{t}$的主元。
2. 一段$150$公里的行程，以每小时$50$公里的速度行驶需要$t$小时。用公式求$t$。
3. 让$l$成为$A = lw$的主元。$w$取什么值时这样做是不允许的？
4. 朋友从$v = \frac{d}{t}$写出$t = \frac{v}{d}$。用数字说明这是错的。
:::

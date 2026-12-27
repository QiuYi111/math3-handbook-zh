---
title: 公式的主题
---

一块地毯的面积是$24$平方米，长$6$米。如何求它的宽？公式$A = lw$用边长求面积，但这里已知面积，要求边长。@fig:for-area-rect展示了这块地毯。

::: figure fig:for-area-rect {fig=s11-for-area-rect width=0.55}
面积为$A = 24$、长为$l = 6$的地毯。宽就是行数：$24$个方块，每行$6$个，共$4$行。
:::

我们把数值代入公式：$24 = 6w$。这是一个只有一个未知数的方程，我们按第6章的方法求解：两边同时除以6，得到$w = 4$。如果地毯有很多块，我们可以用字母进行一次同样的除法运算，得到$w$的公式。

::: definition def:for-subject (公式的主元（subject）) {lean="none: a word of school language for the letter that stands on its own on the left"}
公式中单独位于一边（通常是左边）的字母，叫做公式的**主元**（subject）。**变更主元**（change the subject）就是把公式变成另一个等价公式，使另一个字母成为主元。
:::

$A = lw$的主元是$A$。$F = 1.8C + 32$的主元是$F$。知道其他字母时，公式就能求出它的主元。要求出另一个字母，就要变更主元。

## 字母与数字并列

要变更主元，你要采用把方程变成等价方程的操作。你对两边做相同的事。不是新主元的字母，就当作数来处理。@fig:for-side-by-side把$A = lw$的主元变更为$w$，紧挨着的是@fig:for-rectangle中矩形的方程$15 = 5w$。

::: figure fig:for-side-by-side {fig=s11-for-side-by-side width=0.75}
同样的步骤适用于数字和字母。（a）开始。（b）将两边同时除以$w$前面的数字。（c）约去。（d）把等式翻转，使$w$位于左边。
:::

所以$w = \frac{A}{l}$。对于地毯，$w = \frac{24}{6} = 4$米，和前面一样。图中每一行的两列形式相同。步骤“两边同时除以$l$”需要$l \ne 0$，正如步骤“除以5”需要$5 \ne 0$一样。矩形的$l > 0$，所以这一步是允许的。

## 倒序撤销各个步骤

公式$F = 1.8C + 32$用两步把$C$变成$F$：先乘以$1.8$，再加$32$。要还原$C$，我们按相反的顺序，用逆运算撤销这些步骤。@fig:for-temp-machine展示了两行机器。

::: figure fig:for-temp-machine {fig=s11-for-temp-machine width=0.75}
（a）把公式$F = 1.8C + 32$表示为两台机器，以及按相反顺序撤销它们的两台机器。（b）$C = 100$的两行：正向到$212$，返回$100$。
:::

::: example ex:for-temp-subject (让 C 成为主元)
把$F = 1.8C + 32$的主元变更为$C$。

$$
\begin{aligned} F&=1.8C+32&& \text{start}\\ F-32&=1.8C&& \text{take away 32}\\ \frac{F-32}{1.8}&=C&& \text{divide by 1.8}\\ C&=\frac{F-32}{1.8}&& \text{turn round} \end{aligned}
$$

用你知道的数字来检验：$F = 212$得到$C = \frac{180}{1.8} = 100$。遮住右边部分，重新进行步骤。
:::

现在萨姆可以烘烤了。对于$F = 350$，公式给出$C = \frac{350 - 32}{1.8} = \frac{318}{1.8} \approx 176.7$。萨姆将烤箱调至大约$177$摄氏度。这是@fig:for-opening中问号处的数值。

同样的步骤适用于这种形式的每一个公式。我们用字母把它们表述一次。

::: proposition prop:for-linear-subject (改变 y = ax + b 的主元)
设$a$、$b$、$x$、$y$为具有$a \ne 0$的数。则$y = ax + b$成立当且仅当$x = \frac{y - b}{a}$成立。
:::

::: proof
假设 $y = ax + b$。两边减去 $b$：$y - b = ax$。两边除以 $a$，这是允许的，因为 $a \ne 0$：$\frac{y - b}{a} = x$。现在假设 $x = \frac{y - b}{a}$。两边乘以 $a$：$ax = y - b$。两边加上 $b$：$ax + b = y$。所以每个方程都可由另一个推出。
:::

::: lean prop:for-linear-subject
:::

对于$F = 1.8C + 32$取$a = 1.8$和$b = 32$。该命题再次给出$C = \frac{F - 32}{1.8}$。

::: example ex:for-perimeter-subject (让 w 成为周长公式的主元)
把$P = 2l + 2w$的主元变更为$w$。

$$
\begin{aligned} P&=2l+2w&& \text{start}\\ P-2l&=2w&& \text{take away } 2l\\ \frac{P-2l}{2}&=w&& \text{divide by 2}\\ w&=\frac{P-2l}{2}&& \text{turn round} \end{aligned}
$$

用@fig:for-rectangle：$P = 16$和$l = 5$得到$w = \frac{16 - 10}{2} = 3$。那是对的。
:::

::: pitfall pit:for-wrong-order (先撤销最后一步)
有些学生写$C = \frac{F}{1.8} - 32$。这先取消了乘法，最后才做加法，顺序错了。用$F = 212$来检验：得到$\frac{212}{1.8} - 32 \approx 85.8$，而不是$100$。在$F = 1.8C + 32$中，最后一步是“加32”，所以第一步逆推是“减去32”。
:::

::: check chk:for-subject
1. $d = vt$的主元是什么？$C = 3 + 2k$的主元是什么？
2. 把$P = 4s$的主元变更为$s$。
3. 把$C = 3 + 2k$的主元变更为$k$。用$C = 15$和$k = 6$来检验。
4. 用$C = \frac{F - 32}{1.8}$求$F = 50$时的$C$。
:::

---
title: 复合函数的定义域和值域
---

一排机器只有在每台机器都能接收自己的输入时才能工作。第一台机器的输出可能是一个第二台机器不接受的数。在本节中，我们先求复合函数的定义域，再求它的值域。

## 定义域

由@def:fcomp-composition可知，$g \circ f$的定义域由定义域$f$中满足$f(x)$属于$g$的定义域的那些$x$组成。我们分两步求它。先写出$f$的定义域，再加上$f(x)$是$g$的有效输入这个条件。

::: example ex:fcomp-domain-root (二次方程的根)
设 $f(x) = x^2 - 4$ 和 $g(u) = \sqrt u$。求 $g \circ f$ 及其定义域。

规则是 $(g \circ f)(x) = \sqrt{x^2 - 4}$。$f$的定义域是 $\mathbb{R}$，$g$的定义域是 $[0, \infty)$。所以我们需要 $x^2 - 4 \ge 0$，即 $x^2 \ge 4$，或 $|x| \ge 2$。定义域是 $(-\infty, -2] \cup [2, \infty)$。@fig:fcomp-domain显示了图像。在 $-2$到 2 之间没有图像，因为在该区间内抛物线 $y = x^2 - 4$位于 $x$轴下方。
:::

::: figure fig:fcomp-domain {fig=s17-fcomp-domain width=0.7}
抛物线$y = x^2 - 4$（虚线）和函数$y = \sqrt{x^2 - 4}$（实线）的图像。复合函数仅在抛物线位于或高于$x$轴时存在，即当$|x| \ge 2$时。
:::

在@def:dom-natural的意义下，这个定义域就是公式$\sqrt{x^2 - 4}$的自然定义域。一般说来，一个公式的自然定义域就是该公式所描述的复合函数的定义域。两步法就能求出它。

## 一个公式可能隐藏其定义域。

把$g \circ f$的公式化简后，化简后的公式可能有更大的自然定义域。化简不会改变$g \circ f$的定义域。所以我们必须先求定义域再化简，并把它保留下来。

::: example ex:fcomp-simplify (一条有端点的线)
设 $f(x) = \sqrt x$ 和 $g(x) = x^2 - 4$。求 $g \circ f$ 及其定义域。

$f$的定义域是$[0, \infty)$，而$g$接受所有实数输入。因此$g \circ f$的定义域是$[0, \infty)$。对于$x \ge 0$，我们有$(\sqrt x)^2 = x$，所以
$$ (g \circ f)(x) = (\sqrt x)^2 - 4 = x - 4 \quad \text{for } x \ge 0. $$
它的图像不是整条直线$y = x - 4$，而是从点$(0, -4)$开始的射线，如@fig:fcomp-simplify所示。换一种顺序，$(f \circ g)(x) = \sqrt{x^2 - 4}$的函数就是@ex:fcomp-domain-root的函数。
:::

::: figure fig:fcomp-simplify {fig=s17-fcomp-simplify width=0.7}
$y = (\sqrt x)^2 - 4$的图像是$y = x - 4$在$x \ge 0$上的半直线（实线），端点是$(0, -4)$。直线的其余部分（虚线）不属于图像。
:::

::: pitfall pit:fcomp-root-square (两个不同的复合函数)
函数$(\sqrt x)^2$和$\sqrt{x^2}$不同。第一个是“先开方，再平方”的复合函数，其定义域为$[0, \infty)$，在此区间上等于$x$。第二个是“先平方，再开方”的复合函数，其定义域为$\mathbb{R}$，由@prop:surd-sqrt-square可知它等于$|x|$。对于$x = -3$，第一个函数未定义，而第二个函数的值为3。
:::

## 值域

为了求$g \circ f$的值域，我们先求出$f$的输出值。然后看在这些输出上$g$给出哪些值。

::: proposition prop:fcomp-range (复合函数的值域)
设$R$为$f$的值域。$g \circ f$的值域是所有值$g(u)$的集合，其中$u$在$R$中，并且在$g$的定义域内。
:::

::: proof
设$y$在$g \circ f$的值域内。则$y = g(f(x))$对某个$x$在$g \circ f$的定义域内成立。令$u = f(x)$。则$u$在$R$中，$u$在$g$的定义域内，且$y = g(u)$。

反过来，设$u$在$R$中，并且在$g$的定义域内。则存在$x$在$f$的定义域内，使得$u = f(x)$成立。这个$x$在$g \circ f$的定义域内，因为$f(x) = u$在$g$的定义域内。所以$g(u) = (g \circ f)(x)$在$g \circ f$的值域内。
:::

求复合函数的值域需要两步。先求出内层函数的输出$u$，然后只在这些$u$上求外层函数的值。

::: example ex:fcomp-range-two (两个值域)
（a）求$F(x) = \frac{1}{x^2 + 1}$的值域。

内层函数$u = x^2 + 1$的值域是$[1, \infty)$，由@prop:dom-quadratic-range可得。对于$u \ge 1$，有$0 < \frac1u \le 1$。每个满足$0 < y \le 1$的$y$都是一个值：取$u = \frac1y$，则$u \ge 1$且$\frac1u = y$。所以$F$的值域是$(0, 1]$。@fig:fcomp-range(a) 是它的图像。图像在直线$y = 0$和$y = 1$之间，只在$x = 0$处达到$y = 1$。

(b) 求$G(x) = \sqrt{4 - x^2}$的值域。

内层函数$u = 4 - x^2$的值域是$(-\infty, 4]$。平方根只接受输入$u \ge 0$，所以有用的输出是$0 \le u \le 4$。在这些值上，$\sqrt u$取从0到2的所有值。所以$G$的值域是$[0, 2]$。图@fig:fcomp-range(b) 是以$(0, 0)$为圆心、半径为2的圆的上半部分：满足$y = \sqrt{4 - x^2}$的点$(x, y)$有$y \ge 0$且$x^2 + y^2 = 4$。
:::

::: figure fig:fcomp-range {fig=s17-fcomp-range width=1}
(a) $y = \frac{1}{x^2 + 1}$的图像，值域为$(0, 1]$。(b) $y = \sqrt{4 - x^2}$的图像，是圆的上半部分，值域为$[0, 2]$。
:::

::: pitfall pit:fcomp-range-vertex (顶点可能够不到)
求$H(x) = x^4 + 2x^2$的值域。这里$H = g \circ f$与$f(x) = x^2$和$g(u) = u^2 + 2u = (u + 1)^2 - 1$。$g$在整个$\mathbb{R}$上的值域是$[-1, \infty)$，但这不是$H$的值域。内层函数仅给出$u \ge 0$，而$g$的顶点$u = -1$并不在其中。对于$u \ge 0$，有$g(u) = u(u + 2) \ge 0$。每一个$y \ge 0$都是一个数值：数字$u = \sqrt{1 + y} - 1$至少为0，且$g(u) = (u + 1)^2 - 1 = y$。因此，$H$的值域是$[0, \infty)$。
:::

::: check chk:fcomp-domain
1. 求$\sqrt{9 - x^2}$和$\frac{1}{x^2 - 9}$的定义域。
2. 设$f(x) = \sqrt{x - 1}$和$g(x) = x^2 + 1$。求$g \circ f$及其定义域，并画出它的图像。
3. 求$\sqrt{x^2 + 16}$和$x^4 - 2x^2$的值域。
:::

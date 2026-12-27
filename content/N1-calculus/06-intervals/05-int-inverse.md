---
title: 单调函数及其反函数
---

平方根是平方的逆运算：对$x \ge 0$，有$\sqrt{x^2} = x$和$(\sqrt x)^2 = x$。所以$\sqrt{\phantom{x}}$是函数$x^2$在$[0, \infty)$上的反函数。第 1 章证明了$n$次方根存在（@thm:reals-nth-root），第 5 章通过计算证明了$\sqrt x$连续（@ex:cont-sqrt）。本节借助$x^n$在$[0, \infty)$上的两条性质——连续且严格递增——一次性证明对所有$n$都成立的两个结论。

::: definition def:strictly-monotone (严格单调函数)
设$f : D \to \mathbb{R}$。对所有$x, y \in D$，当$x < y$蕴含$f(x) < f(y)$时，函数$f$在$D$上是**严格递增**的；当$x < y$蕴含$f(x) > f(y)$时，是**严格递减**的。若函数严格递增或严格递减，则称它是严格单调的。
:::

严格单调的函数是单射：$x \ne y$推出$f(x) \ne f(y)$。所以它有反函数$f^{-1}$，定义在像集$f(D)$上：当$f(x) = v$时，$f^{-1}(v) = x$。在图像上，反函数交换两个坐标：函数$f$图像上的点$(a, f(a))$是函数$f^{-1}$图像上的点$(f(a), a)$。@fig:int-inverse展示关于直线$y = x$的镜像。

::: figure fig:int-inverse {fig=n1-monotone-inverse width=0.6}
函数$f(x) = x^2$在$[0, 1.5]$上及其反函数$\sqrt x$在$[0, 2.25]$上。反函数的图像是$f$的图像关于虚线$y = x$的镜像。满足$a = 1.2$的点$(a, f(a))$变为点$(f(a), a)$。
:::

对于区间上的连续函数，逆命题成立：单射函数是严格单调的。没有连续性时结论不成立。$[0, 2]$上的函数，当$x \le 1$时$f(x) = x$，当$x > 1$时$f(x) = 5 - x$：它在$(1, 2]$上的取值位于$[3, 4)$内，所以是单射的，但它不是单调的。

::: proposition prop:int-injective-monotone (连续的单射函数是单调的)
设$f$是区间$I$上的连续单射函数。则$f$在$I$上严格单调。
:::

::: proof
首先，对$I$中任意三点$x < y < z$，值$f(y)$严格位于$f(x)$和$f(z)$之间。反设$f(y)$大于两者。取$w$满足$\max(f(x), f(z)) < w < f(y)$。由@thm:intermediate-value，存在$s \in (x, y)$满足$f(s) = w$，以及$t \in (y, z)$满足$f(t) = w$。于是$s < t$，且$f(s) = f(t)$，这与单射性矛盾。若$f(y)$小于两者，同理。

现在固定$a < b$在$I$中，则$f(a) \ne f(b)$。如果$f(a) > f(b)$，将$f$换成$-f$，使得$f(a) < f(b)$。对于$x \in I$，按顺序对三个点应用第一步得：如果$x < a$，则$f(x) < f(a)$；如果$a < x < b$，则$f(a) < f(x)$；如果$x > b$，则$f(x) > f(b) > f(a)$。结合$f(b) > f(a)$可知：对于$I$中不等于$x \ne a$的每个点，当$x < a$时$f(x) < f(a)$，当$x > a$时$f(x) > f(a)$。

令$x < y$代入$I$。若$x \le a \le y$，则得到$f(x) \le f(a) \le f(y)$，其中至少有一个严格不等式。若$x < y < a$，将第一步应用到$x < y < a$上，得到$f(y)$介于$f(x)$与$f(a)$之间，且$f(x) < f(a)$，因此$f(x) < f(y)$。若$a < x < y$，则得到$f(x)$介于$f(a)$与$f(y)$之间，且$f(a) < f(y)$，因此$f(x) < f(y)$。所以$f$是严格递增的。
:::

::: lean prop:int-injective-monotone
:::

连续且严格递增函数在区间上的反函数仍连续。图示说明了原因：反函数的图像是镜像，没有间断点的图像，其镜像也没有间断点。若$f^{-1}$有跳跃，其图像就有竖直缺口，于是$f$的图像有水平缺口；由@cor:int-image-interval知，$f$的像没有缺口。

::: theorem thm:continuous-inverse (反函数的连续性)
设$f$在区间$I$上连续且严格递增，且$J = f(I)$。则$J$为一个区间，其反函数$f^{-1} : J \to I$连续且严格递增。将“递增”改为“递减”时，结论同样成立。
:::

::: proof
由@cor:int-image-interval知，$J$是一个区间。设$g = f^{-1}$。若$u < v$在$J$中且$g(u) \ge g(v)$，则由$f$递增得$u = f(g(u)) \ge f(g(v)) = v$；这不成立，所以$g$严格递增。

设 $v \in J$，$c = g(v)$ 和 $\varepsilon > 0$。首先假设 $c$ 不是 $I$ 的端点。选取 $\eta$ 满足 $0 < \eta \le \varepsilon$ 和 $c \pm \eta \in I$。则 $f(c - \eta) < v < f(c + \eta)$成立。令 $\delta$ 为 $v - f(c - \eta)$ 和 $f(c + \eta) - v$ 中较小的一个。对于满足 $|u - v| < \delta$ 的 $u \in J$，有 $f(c - \eta) < u < f(c + \eta)$。由于 $g$ 是递增的，故 $c - \eta < g(u) < c + \eta$，因此 $|g(u) - g(v)| < \varepsilon$成立。若 $c$ 是 $I$ 的左端点，则 $v$ 是 $J$ 的左端点；仅使用 $c + \eta$ 和 $\delta = f(c + \eta) - v$。右端点相同。对于递减的 $f$，将其应用于 $-f$。
:::

::: example ex:int-roots-inverse (根与对数)
1. 设 $n \ge 1$。函数 $x^n$在区间 $[0, \infty)$上连续且严格递增。其值域为 $[0, \infty)$：对任意 $y \ge 0$，令 $b = \max(1, y)$；则 $0^n \le y \le b \le b^n$，且 @thm:intermediate-value给出一个 $x \in [0, b]$，满足 $x^n = y$。因此，$n$次方根 $\sqrt[n]{y}$存在，这是 @thm:reals-nth-root的一个第二证明，且由 @thm:continuous-inverse知其在 $[0, \infty)$上连续。
2. 对于奇数 $n$，$x^n$在$\mathbb{R}$上严格递增，值域为$\mathbb{R}$，因此$\sqrt[n]{y}$在$\mathbb{R}$上有定义且连续。例如$\sqrt[3]{-8} = -2$。
3. 由第16章的$\exp$可知：$\exp$在$\mathbb{R}$上连续且严格递增，值域为$(0, \infty)$。因此其反函数$\ln$在$(0, \infty)$上连续。同样地，$\sin$在$[-\pi/2, \pi/2]$上严格递增，其反函数$\arcsin$在$[-1, 1]$上连续。
:::

该定理需要一个区间作为定义域。设$D = [0, 1) \cup [2, 3]$，且在$[0, 1)$上$f(x) = x$，在$[2, 3]$上$f(x) = x - 1$。则$f$在$D$上连续且严格递增，其值域为区间$[0, 2]$。反函数将$v < 1$映射到$v$，将$v \ge 1$映射到$v + 1$，因此它在$v = 1$处从接近1的值跳变到2，该点不连续。

::: pitfall pit:int-inverse-notation
反函数$f^{-1}$不是倒数$1/f$。对于$f(x) = x^3$在$\mathbb{R}$上，$f^{-1}(8) = 2$，而$1/f(8) = 1/512$。此外，一个非单射的函数在其定义域被缩小前没有反函数：$x^2$在$\mathbb{R}$上取值4两次，而$\sqrt{\phantom{x}}$是$x^2$在$[0, \infty)$上的反函数仅。
:::

::: check chk:int-inverse
1. 证明$f(x) = x^3 + x$在$\mathbb{R}$上严格递增，并求其值域。为什么$f^{-1}$是连续的？
2. 求这个$f$的$f^{-1}(2)$和$f^{-1}(10)$。
3. 给出一个定义在$[0, 1]$上、严格递增但不连续的函数。它的像是否是区间？
:::

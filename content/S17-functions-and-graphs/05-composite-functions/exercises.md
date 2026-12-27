---
title: 练习
---

::: exercise exr:fcomp-values {level=1}
设 $f(x) = 2x - 1$ 和 $g(x) = x^2 + 1$。计算。

(a) $(g \circ f)(3)$ (b) $(f \circ g)(3)$ (c) $(f \circ f)(3)$ (d) $(g \circ g)(1)$ (e) $(f \circ g)(-2)$ (f) $(g \circ f)(0)$
:::

::: exercise exr:fcomp-formulas {level=1}
设 $f(x) = 3x + 2$ 和 $g(x) = x^2 - 1$。求 $g \circ f$、$f \circ g$、$f \circ f$ 和 $g \circ g$ 的公式。展开每个公式。
:::

::: exercise exr:fcomp-table {level=1}
函数$f$和$g$在$\{1, 2, 3, 4\}$上的取值如下。

| $x$ | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| $f(x)$ | 3 | 1 | 4 | 2 |
| $g(x)$ | 2 | 4 | 3 | 1 |

(a) 列出$g \circ f$、$f \circ g$和$f \circ f$的表格。

(b) 求每个$x$对应的$f^4(x)$。
:::

::: exercise exr:fcomp-graph-read {level=1}
根据@fig:fcomp-read的图像，求$(f \circ g)(0)$、$(f \circ g)(4)$、$(g \circ f)(2)$、$(f \circ f)(0)$和$(g \circ g)(1)$。
:::

::: exercise exr:fcomp-fixed {level=1}
求所有不动点。

(a) $f(x) = x^2 - 2x$ (b) $f(x) = 3x - 4$ (c) $f(x) = \frac1x$ (d) $f(x) = x^3$
:::

::: exercise exr:fcomp-iterate-values {level=1}
设 $f(x) = 3x - 2$。

(a) 计算$f(2)$、$f^2(2)$和$f^3(2)$。

(b) 求$f^2(x)$和$f^3(x)$的公式。比较$f^2(x)$与$\big(f(x)\big)^2$。
:::

::: exercise exr:fcomp-domain {level=2}
求$g \circ f$和$f \circ g$，并求出它们的定义域。

（a）$f(x) = \sqrt x$ 和 $g(x) = \frac{1}{x - 4}$

（b）$f(x) = \sqrt{x - 1}$和$g(x) = x^2$
:::

::: exercise exr:fcomp-decompose {level=2}
把每个函数写成$g \circ f$的形式，其中$f$和$g$都不是恒等函数。在（e）中，用三台机器。

(a) $(x^2 - 3x)^4$ (b) $\sqrt{5 - 2x}$ (c) $\frac{1}{(x^2 + 1)^3}$ (d) $(x + 1)^2 + 3(x + 1) - 2$ (e) $\sqrt{1 + (x - 2)^2}$
:::

::: exercise exr:fcomp-commute {level=2}
（a）求所有与 $f(x) = 2x + 1$ 交换的线性函数 $g(x) = cx + d$。

(b) 证明它们各自都有固定点 $-1$。用 @thm:fcomp-linear-iterate来解释这一点。
:::

::: exercise exr:fcomp-range {level=2}
求值域。

(a) $\sqrt{x^2 + 9}$ (b) $\frac{1}{x^2 + 4}$ (c) $x^4 - 4x^2 + 1$ (d) $x^4 + 4x^2 + 1$
:::

::: exercise exr:fcomp-solve {level=2}
解方程。

(a) $(x^2 + x)^2 - 8(x^2 + x) + 12 = 0$ (b) $x^4 - 7x^2 - 18 = 0$ (c) $x - 5\sqrt x + 6 = 0$
:::

::: exercise exr:fcomp-parity {level=2}
（a）设$f$为奇函数，$g$为偶函数，定义域均为$\mathbb{R}$。证明$g \circ f$为偶函数。

(b) 用$f(x) = x^3$和$g(x) = |x| - 1$验证（a）。

(c) 设$f(x) = x^3$，$g(x) = x + 1$。$g \circ f$是偶函数、奇函数，还是都不是？
:::

::: exercise exr:fcomp-linear-iterate {level=2}
设 $f(x) = \frac x3 + 4$。

(a) 求$f$的不动点。

(b) 求出$f^n(0)$的公式。

(c) 求使$|f^n(0) - 6| < 0.01$成立的最小$n$。
:::

::: exercise exr:fcomp-tank {level=2}
一个花园水池里有300升水。每周有10%的水蒸发，然后有50升雨水流入。

(a) 写出机器$f$，它把一周开始时的水量变成下一周开始时的水量。求它的不动点。

(b) 求$n$周后水量的公式，并计算$n = 4$时的值。

经过多少周，池塘的水量第一次超过450升？
:::

::: exercise exr:fcomp-inner {level=3}
设 $g(x) = 2x + 3$。

（a）对每一个$x$，用$g(f(x)) = 4x^2 + 1$求$f$。

(b) 求$f$，使对每个$x$，都有$f(g(x)) = 4x^2 + 12x + 10$。

(c) 是否存在一个函数$f$，其定义域为$[0, \infty)$，使得对任意实数$x$都有$f(x^2) = x$？
:::

::: exercise exr:fcomp-involution {level=3}
（a）设 $f(x) = \frac{x + 1}{x - 1}$ 对于 $x \ne 1$。证明 $f(f(x)) = x$ 对任意 $x \ne 1$ 成立。

(b) 求所有满足 $f \circ f = \mathrm{id}$ 的线性函数 $f(x) = ax + b$。
:::

::: exercise exr:fcomp-cycle {level=3}
设 $f(x) = x^2 - 2$。

(a) 求$f$的不动点。

(b) 证明 $f(f(x)) - x = (x^2 - x - 2)(x^2 + x - 1)$。

(c) 求两个数$x$，满足$f(f(x)) = x$，且$f(x) \ne x$。证明$f$把其中每一个变成另一个。
:::

::: exercise exr:fcomp-heron {level=3}
设 $f(x) = \frac12\left(x + \frac2x\right)$ 对于 $x > 0$。

（a）证明 $f(x) - \sqrt 2 = \frac{(x - \sqrt 2)^2}{2x}$。

(b) 证明对任意$x > 0$，都有$f(x) \ge \sqrt 2$。

(c) 设 $x_1 = 1.5$ 和 $x_{n + 1} = f(x_n)$。证明 $0 \le x_3 - \sqrt 2 < 0.00001$。
:::

::: exercise exr:fcomp-nested-abs {level=3}
（a）依次画出$y = |x| - 1$、$y = \big||x| - 1\big|$、$y = \big||x| - 1\big| - 1$和$y = \Big|\big||x| - 1\big| - 1\Big|$的图像。

(b) 解 $\Big|\big||x| - 1\big| - 1\Big| = \frac12$。
:::

::: exercise exr:fcomp-dedekind {level=4 source=miller2026fn}
1888年，理查德·戴德金将函数描述为一个集合到另一个集合的映射，并引入了映射的复合与单射映射的概念。一个映射是单射的，当不同的输入对应不同的输出。设$S$是一个有限集合，有$N$个元素，设$f$是从$S$到$S$的一个函数。

（a）设$x$在$S$中。证明列表$x, f(x), f^2(x), \dots, f^N(x)$包含重复项：$f^i(x) = f^j(x)$对于某个$0 \le i < j \le N$。

（b）设$f$是单射。证明存在$k \ge 1$使得$f^k(x) = x$成立。

（c）设$f$是单射。证明存在一个$m \ge 1$，使得$f^m = \mathrm{id}$在$S$上成立。

(d) 给出一个从$\{1, 2, 3\}$到自身的函数的例子，使得没有任何迭代$f^k$在$k \ge 1$时是恒等函数。
:::

## 说一说

1. 在生活中找一串机器：一道做菜步骤、换乘两路公交车的路线，或计算器的按键。在你的例子中，步骤的顺序重要吗？
2. 为什么$g \circ f$的定义域依赖于$f$和$g$，而$f$的定义域不依赖于$g$？
3. 同一个函数可以有几种不同的分拆方式。怎样选择分拆方式，才会对解题有帮助？
4. 在水箱的例子中，水量趋近于20升。你还在哪里见过会稳定在一个固定值的量？是什么决定了它稳定下来的快慢？

---
title: 练习
---

::: exercise exr:der-definition-practice {level=1}
由@def:derivative计算$f'(a)$，不使用@sec:der-rules中的法则。

1. 求$f(x) = x^2 + 3x$在每个$a$处的值。
2. 求$f(x) = 1/(x + 1)$在每个$a \ne -1$处的值。
3. 求$f(x) = 1/\sqrt x$在每个$a > 0$处的值。
4. 求$f(x) = x^4$在每个$a$处的值。
:::

::: exercise exr:der-tangent-lines {level=1}
1. 求曲线$x^3 - x$在$(1, 0)$处的切线，并求该切线与曲线的另一交点。
2. 求曲线$x^2$上切线经过点$(0, -1)$的点，并给出这些切线。
:::

::: exercise exr:der-rules-practice {level=1}
对每个函数在其定义域上求导，并说明使用了哪些法则。

1. $(x^2 + 1)(x^3 - x)$.
2. $\dfrac{1 - x}{1 + x}$.
3. 求$x^2 \sqrt{1 - x}$在$(-\infty, 1)$上的导数。
4. $\Big(\dfrac{x + 1}{x - 1}\Big)^3$.
:::

::: exercise exr:der-one-sided {level=1}
1. 设$f(x) = |x^2 - 1|$。$f$在哪些点可导？计算$1$和$-1$处的单侧导数。
2. 设$g(x) = x^2$（$x \le 1$），且$g(x) = ax + b$（$x > 1$）。求数$a$和$b$，使$g$在1处可导。
:::

::: exercise exr:der-higher-practice {level=1}
1. 计算$f(x) = \sqrt{1 + x^2}$的$f''$。
2. 计算$f(x) = 1/(2x + 1)$在$(-\tfrac12, \infty)$上的$f^{(n)}$。
3. 求具有 $p(1) = 2$、$p'(1) = 3$ 和 $p''(1) = 4$ 的多项式 $p(x) = ax^2 + bx + c$。
:::

::: exercise exr:der-integer-powers {level=2}
设$m \ge 1$为整数。用两种方法证明$(x^{-m})' = -m x^{-m - 1}$（$x \ne 0$）。

1. 用商法则和@prop:power-rule证明。
2. 由@def:derivative，结合恒等式$u^m - v^m = (u - v)(u^{m - 1} + u^{m - 2} v + \dots + v^{m - 1})$。

推得对每个整数$n$，在每个$x \ne 0$处，有$(x^n)' = n x^{n - 1}$。
:::

::: exercise exr:der-x2-sin {level=2}
设$k(x) = x^2 \sin(1/x)$（$x \ne 0$），且设$k(0) = 0$。第16章定义了$\sin$和$\cos$，并证明了$\sin' = \cos$；请使用这一结果和$|\sin t| \le 1$。

1. 计算$x \ne 0$的$k'(x)$。@sec:der-continuity证明了$k'(0) = 0$。
2. 证明$k'$在0处没有极限。取点$1/(2\pi n)$和$1/(2\pi n + \pi)$。
3. 由此可知，$k$在$\mathbb{R}$上可导，但不属于$C^1$类。
4. 证明$x^3 \sin(1/x)$在0处取值为0时，在$\mathbb{R}$上属于$C^1$类。
:::

::: exercise exr:der-quotient-compute {level=2 compute=true}
编写一个程序，用`float64`计算$f(x) = x^3$（$h = 10^{-1}, 10^{-2}, \dots, 10^{-16}$）的差商$q(h) = \big(f(1 + h) - f(1)\big)/h$，并输出误差$|q(h) - 3|$。

1. 对于哪个$h$，误差最小？解释为何误差先下降再增大。在`float64`中，一次运算的相对舍入误差最多约为$1.1 \cdot 10^{-16}$。
2. 证明精确商的误差为$3h + h^2$，而$f(1 + h) - f(1)$的舍入会引入大小为$10^{-16}/h$的误差。哪一个$h$能使$3h$与$10^{-16}/h$之和最小？
3. 用对称差商$\big(f(1 + h) - f(1 - h)\big)/(2h)$重做。证明其精确误差为$h^2$，再求出此时最佳的$h$。
:::

::: exercise exr:der-even-odd {level=2}
1. 设$f$在$\mathbb{R}$上可导且为偶函数：$f(-x) = f(x)$对所有$x$成立。证明$f'$是奇函数。证明奇函数的导数是偶函数。
2. 设$f$在$\mathbb{R}$上可导，且对所有$x$有$f(x + p) = f(x)$。证明对所有$x$有$f'(x + p) = f'(x)$。
3. 给出一个定义在$\mathbb{R}$上的函数$f$，其导数是偶函数，但该函数本身不是奇函数。
:::

::: exercise exr:der-tangent-pair {level=2}
1. 求过点 $(1, -3)$ 且与曲线 $x^2$ 相切的两条直线。
2. 证明：曲线$1/x$在$x > 0$上任意一点的切线都与两坐标轴围成三角形，且每个这样的三角形面积都是2。
:::

::: exercise exr:der-inverse-practice {level=2}
设 $f(x) = x^3 + 3x + 1$。

1. 证明$f$在$\mathbb{R}$上严格递增，设$g$为其反函数。计算$g'(5)$和$g'(1)$。
2. 设$f$二阶可导，且$f' \ne 0$，并设$g = f^{-1}$。证明$g''(b) = -f''(a)/f'(a)^3$（$a = g(b)$）。计算$g''(5)$。
:::

::: exercise exr:der-caratheodory {level=3}
1. 证明：$f$在$a$处可导，当且仅当存在一个在$a$连续的函数$\varphi$，使得对所有接近$a$的$x$，都有$f(x) - f(a) = \varphi(x)(x - a)$。证明此时$\varphi(a) = f'(a)$成立。
2. 用这种形式证明@thm:chain-rule。对$f \circ g$，写出$f(u) - f(b) = \psi(u)(u - b)$和$g(x) - g(a) = \varphi(x)(x - a)$。
3. 用这种形式证明乘积法则。
:::

::: exercise exr:der-leibniz {level=3}
1. 设$f$和$g$在开区间上$n$次可导。证明莱布尼茨法则
$$ (fg)^{(n)} = \sum_{k=0}^{n} \binom nk f^{(k)} g^{(n - k)} $$
对$n$用数学归纳法。使用$\binom nk + \binom n{k-1} = \binom{n+1}k$。
2. 计算$x^2/(1 - x)$在$(-\infty, 1)$上的$n$阶导数，其中$n \ge 3$。
:::

::: exercise exr:der-symmetric {level=3}
设$f$在$a$可导。

1. 证明当$h \to 0$时，$\big(f(a + h) - f(a - h)\big)/(2h) \to f'(a)$。用$|x|$说明，在$f$不可导的点处，这个极限也可能存在。
2. 设$x_n < a < y_n$，其中$x_n \to a$，$y_n \to a$。证明$\big(f(y_n) - f(x_n)\big)/(y_n - x_n) \to f'(a)$。把商写成在$a$处的两个差商的加权平均。
3. 证明当$a < x_n < y_n$时，第2部分可能不成立。在0附近的适当点处，使用第16章中的$f(x) = x^2 \sin(1/x)$（$f(0) = 0$）和$\sin$。
:::

::: exercise exr:der-only-at-zero {level=3}
1. 设对所有0附近的$x$，都有$|f(x)| \le x^2$。证明$f$在0处可导，且$f'(0) = 0$。
2. 设当$x$为有理数时$f(x) = x^2$，当$x$为无理数时$f(x) = 0$。证明$f$在0处可导，在其他任何点都不可导。
3. 给出一个恰好在$0$和$1$两点可导的函数。
:::

::: exercise exr:der-double-root {level=3}
设$p$为一个多项式，$a$为一个数。

1. 证明：存在多项式$q$，使得$p(a) = p'(a) = 0$当且仅当$p(x) = (x - a)^2 q(x)$。
2. 推出：直线$y = mx + c$是函数$p$在$a$处的切线，当且仅当$(x - a)^2$整除$p(x) - mx - c$。
3. 利用第2部分，不用导数，求$x^4 - 2x^3$在$x = 1$处的切线，并用@prop:power-rule验证。求一条与$x^4 - 2x^2$的图像在两个点都相切的直线。
:::

::: exercise exr:der-baire {level=4 source=baire1899}
设$f$在开区间$I$上可导。导数$f'$不一定连续（@exr:der-x2-sin）。证明$I$中使$f'$连续的点在$I$中稠密：即$I$内的每个开区间都含有这样的点。利用$f'$是连续函数$g_n(x) = n\big(f(x + 1/n) - f(x)\big)$的极限以及第1章的区间套性质。
:::

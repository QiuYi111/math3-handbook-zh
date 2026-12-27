---
title: 练习
---

::: exercise exr:mvt-extrema-practice {level=1}
在给定区间上，求每个函数的最大值和最小值，以及它们出现的点。

1. $x^3 - 6x^2 + 9x$在$[0, 4]$上。
2. $x + 4/x$在$[1, 4]$上。
3. $x\sqrt{1 - x^2}$在$[-1, 1]$上。
:::

::: exercise exr:mvt-rolle-practice {level=1}
对每个函数，检验中值定理在区间上的条件，并求出定理给出的所有点$c$。

1. $x^2 - 4x + 3$在$[1, 3]$上。
2. $x^3 - x$在$[0, 2]$上。求最大值和最小值。
3. $1/x$在$[1, 3]$上。
4. $|x|$在$[-1, 2]$上。求最大值和最小值。
:::

::: exercise exr:mvt-bounds {level=1}
1. 证明：对所有$x, y \ge 1$，$|\sqrt x - \sqrt y| \le \tfrac12 |x - y|$成立。
2. 证明：$3 + \tfrac1{48} < \sqrt[3]{28} < 3 + \tfrac1{27}$。
3. 利用第16章的$\sin' = \cos$和$|\cos t| \le 1$，证明：对所有实数$x$和$y$，$|\sin x - \sin y| \le |x - y|$成立。
:::

::: exercise exr:mvt-monotone-practice {level=1}
找出每个函数在哪些区间上递增、在哪些区间上递减，以及它的局部极值。

1. $x^3 - 3x^2 - 9x + 1$.
2. $x^4 - 8x^2$.
3. $x/(x^2 + 4)$.
4. 证明$x^5 + x^3 + x$在$\mathbb{R}$上严格递增。
:::

::: exercise exr:mvt-lhopital-practice {level=1}
计算极限。

1. $\displaystyle\lim_{x \to 1} \frac{x^3 - 3x + 2}{x^2 - 2x + 1}$.
2. $\displaystyle\lim_{x \to 0} \frac{\sqrt{1 + x} - \sqrt{1 - x}}{x}$.
3. $\displaystyle\lim_{x \to 8} \frac{\sqrt[3]{x} - 2}{x - 8}$.
4. $\displaystyle\lim_{x \to 0} \frac{\sin 3x}{\sin 5x}$，用到第16章的导数。
:::

::: exercise exr:mvt-poly-roots {level=2}
1. 用数学归纳法对$n$证明：关于$n \ge 0$的多项式如果不是零多项式，就至多有$n$个实根。证明时使用罗尔定理，不使用多项式除法。
2. 证明：对于每一个实数$c$，方程$x^4 + 4x + c = 0$至多有两个实根。
:::

::: exercise exr:mvt-exp-unique {level=2}
设$f$在$\mathbb{R}$上可导，且具有$f' = f$和$f(0) = 0$。

1. 设$M$是$|f|$在$[0, \tfrac12]$上的最大值。用中值定理证明：对$x \in [0, \tfrac12]$，$|f(x)| \le M/2$成立，并由此得出$f = 0$在$[0, \tfrac12]$上成立。
2. 证明$\mathbb{R}$上$f = 0$。
3. 由此推出：两个函数如果在$\mathbb{R}$上都满足$f' = f$，且在0处的值相同，那么这两个函数相等。第16章把这一点用于指数函数。
:::

::: exercise exr:mvt-inequalities {level=2}
1. 证明：对所有$x \ge 0$，$1 + \tfrac x2 - \tfrac{x^2}8 \le \sqrt{1 + x} \le 1 + \tfrac x2$成立。
2. 证明：当$0 < a < b$时，$\dfrac{b - a}{2\sqrt b} < \sqrt b - \sqrt a < \dfrac{b - a}{2\sqrt a}$。
3. 证明：对$x > -1$和每个有理数$r \ge 1$，$(1 + x)^r \ge 1 + rx$。
:::

::: exercise exr:mvt-cauchy-practice {level=2}
设$[1, 2]$上的$f(x) = x^3$和$g(x) = x^2$。

1. 求柯西中值定理中的点$c$。
2. 分别求中值定理对$f$和对$g$给出的点$c_1$和$c_2$。证明把这两个等式相除可得$\big(f(2) - f(1)\big)/\big(g(2) - g(1)\big) = f'(c_1)/g'(c_2)$，其中$c_1 \ne c_2$，它比柯西定理更弱。
:::

::: exercise exr:mvt-convex-practice {level=2}
1. 求$x^4 - 6x^2$在哪些区间上是凸函数、在哪些区间上是凹函数，并求它的拐点。对$1/(1 + x^2)$做同样的分析。
2. 设$f$和$g$在$I$上是凸函数。证明$f + g$和$\max(f, g)$在$I$上是凸函数。
3. 设$f$在$I$上是凸函数，且在$c$处有局部极小值。证明$f$在$I$上的最小值在$c$处取到。
:::

::: exercise exr:mvt-cancellation {level=2 compute=true}
由@ex:mvt-lhopital，当$x \to 0$时，$q(x) = \big(\sqrt{1 + x} - 1 - x/2\big)/x^2$趋于$-\tfrac18$。

1. 用双精度浮点数（如 Python 或 Go）计算$k = 1, \dots, 10$处的$q(10^{-k})$。当$k$取哪些值时，结果不再趋近于$-0.125$？
2. 解释误差。计算出的$\sqrt{1 + x}$的相对误差约为$10^{-16}$。
3. 证明：对$x > -1$中的$x \ne 0$，有$q(x) = -1/\big(2(1 + \sqrt{1 + x})^2\big)$。并用此公式计算$q(10^{-k})$。
:::

::: exercise exr:mvt-positive-at-point {level=3}
设对$x \ne 0$中的$f(0) = 0$，有$f(x) = x + 2x^2 \sin(1/x)$。使用第16章中$\sin$和$\cos$的导数。

1. 证明 $f'(0) = 1$。
2. 证明：每个区间$(-\delta, \delta)$内都存在使$f' < 0$成立的点，并由此推出$f$在任何包含 0 的区间上都不是递增的。
:::

::: exercise exr:mvt-darboux-monotone {level=3}
1. 设$f$在区间$I$上可导，且对所有$x \in I$都有$f'(x) \ne 0$。证明$f$在$I$上严格单调。
2. 设$f$在区间$I$上可导，且$f'$只取值 0 和 1。证明：在$I$上，要么$f(x) = c$，要么$f(x) = x + c$，其中$c$为常数。
:::

::: exercise exr:mvt-jensen-amgm {level=3}
使用第16章的函数$\ln$，其中$\ln(xy) = \ln x + \ln y$、$\ln'' (x) = -1/x^2$和$\ln$在$(0, \infty)$上严格递增。

1. 证明$\ln$是凹函数，并由@prop:jensen-finite推出：对正数$x_1, \dots, x_n$，有$\sqrt[n]{x_1 x_2 \cdots x_n} \le (x_1 + x_2 + \dots + x_n)/n$。
2. 证明：仅当所有$x_i$都相等时等号成立。利用$\ln$严格凹这一性质。
:::

::: exercise exr:mvt-lhopital-infinity {level=3}
设$f$和$g$在$(a, b)$上可导，且对所有$x \in (a, b)$有$g'(x) \ne 0$。设$|g(x)| \to \infty$为$x \to a^+$，令$f'(x)/g'(x) \to L$为一个实数。

1. 证明：当$x \to a^+$时，$f(x)/g(x) \to L$。
2. 利用第16章的$\ln' (x) = 1/x$，证明：对每个有理数$r > 0$，有：当$x \to 0^+$时，$x^r \ln x \to 0$。
:::

::: exercise exr:mvt-contraction {level=3}
设$f$在$\mathbb{R}$上可导，且对所有$x$都有$|f'(x)| \le q$，其中$q < 1$是某数。

1. 证明$f$至多有一个不动点。
2. 设$x_0 \in \mathbb{R}$，且$x_{n+1} = f(x_n)$。证明$|x_{n+1} - x_n| \le q^n |x_1 - x_0|$，$(x_n)$是柯西序列，且其极限是$f$的不动点。
3. 将此结果应用于$f(x) = 1/(2 + x^2)$，取$x_0 = 0$，并计算$x_1, \dots, x_4$。
:::

::: exercise exr:mvt-convex-continuous {level=3}
设$f$在开区间$I$上是凸函数，且$c \in I$。

1. 证明：当$x$减小到$c$时，斜率$s(c, x)$递减，且有下界。由此推出右导数$f'_+(c)$存在。对$f'_-(c)$同样证明，并证明$f'_-(c) \le f'_+(c)$。
2. 由此推出$f$在$I$上连续。
3. 在$[0, 1]$上给出一个在 1 处不连续的凸函数。
:::

::: exercise exr:mvt-landau {level=4 source=landau1913}
1. 设$f$在$\mathbb{R}$上二阶可导，且$f'' \ge 0$。又设$f$有界。证明$f$是常数。
2. 设$f$在$(0, \infty)$上二阶可导，且对所有$x > 0$都有$|f(x)| \le M_0$和$|f''(x)| \le M_2$。设$x > 0$，并设$h > 0$。对$\varphi(t) = f(x + t) - f(x) - t f'(x)$和$\psi(t) = t^2$在$[0, 2h]$上应用柯西中值定理，证明：存在$\xi \in (x, x + 2h)$，使得$f(x + 2h) = f(x) + 2h f'(x) + 2h^2 f''(\xi)$。
3. 由此推出：对所有$h > 0$，有$|f'(x)| \le M_0/h + h M_2$；并且有$|f'(x)|^2 \le 4 M_0 M_2$。这是兰道 1913 年的不等式。
:::

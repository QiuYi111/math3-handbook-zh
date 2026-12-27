---
title: 练习
---

::: exercise exr:num-float-facts {level=1}
1. 在$[1024, 2048)$中，相邻浮点数之间的距离是多少？
2. $0.375$、$0.2$、$10^{20}$和$2^{-1050}$中哪些是@def:num-float意义上的浮点数？
:::

::: exercise exr:num-contraction-check {level=1}
判断$g$在$I$上是否为压缩映射。若是，请给出常数$L$及不动点。

1. $g(x) = x/2 + 1/x$在$I = [1, 2]$上。
2. $g(x) = x^2$在$I = [0, \tfrac13]$上。
3. $g(x) = 1 + 1/x$在$I = [\tfrac32, 2]$上。
4. $g(x) = x - x^3$在$I = [-\tfrac12, \tfrac12]$上。
:::

::: exercise exr:num-trapezoid-hand {level=1}
积分 $\int_0^1 dx/(1 + x^2)$等于 $\pi/4 = 0.785398\ldots$；第16章证明了这一点。

1. 计算$T_2$、$T_4$和$S_4$，以分数和小数形式表示。
2. 将误差与@thm:trapezoidal-error和@thm:simpson-error给出的界比较。在$[0, 1]$上使用$\lvert f'' \rvert \le 2$和$\lvert f^{(4)} \rvert \le 24$。
:::

::: exercise exr:num-panels {level=1}
要计算$\ln 3 = \int_1^3 dx/x$至$10^{-8}$以内，@thm:trapezoidal-error要求多少个面板？@thm:simpson-error又要求多少个？
:::

::: exercise exr:num-heron-newton {level=2}
早期计算机没有除法运算。本练习只用加法和乘法计算$1/a$，其中$a > 0$。

1. 证明牛顿法对$f(x) = 1/x - a$的迭代公式为$x_{n+1} = x_n (2 - a x_n)$。
2. 证明$1 - a x_{n+1} = (1 - a x_n)^2$。由此推出：迭代收敛到$1/a$当且仅当$0 < x_0 < 2/a$，且收敛是二阶的。
:::

::: exercise exr:num-exactness {level=2}
1. 证明@eq:num-simpson-panel：若$q$是次数不超过2的多项式，则$\int_{c-h}^{c+h} q = \tfrac{h}{3} (q(c - h) + 4 q(c) + q(c + h))$。化归为$c = 0$，并对$1$、$t$和$t^2$验证该公式。
2. 证明该公式对$t^3$成立，但对$t^4$不成立。
:::

::: exercise exr:num-cube-root {level=2}
1. 证明牛顿法对$x^3 - 2$的迭代公式为$x_{n+1} = \tfrac13 (2 x_n + 2/x_n^2)$。
2. 由$x_0 = 1$出发，把$x_1$、$x_2$、$x_3$算成分数，并求它们的误差。
3. 用@prop:num-newton-convex证明：从任意$x_0 > 0$出发，迭代都收敛到$\sqrt[3]{2}$。
:::

::: exercise exr:num-richardson-difference {level=2}
中心差分 $D(h) = (f(x + h) - f(x - h))/(2h)$ 近似 $f'(x)$。

1. 用@thm:taylor-lagrange证明：对具有五阶有界导数的函数，$D(h) = f'(x) + c h^2 + O(h^4)$成立，其中$c = f'''(x)/6$。
2. 对$x = 1$处的$f(x) = 1/x$，取$p = 2$，计算$D(0.1)$、$D(0.05)$和理查森值@eq:num-richardson。与$f'(1) = -1$比较。
:::

::: exercise exr:num-compute {level=2 compute=true}
使用本章的程序或你自己编写的程序。

1. 牛顿本人的例子：用牛顿法从$x_0 = 2$求解$x^3 - 2x - 5 = 0$。多少步能得到全部16位数字？对$[2, 3]$进行二分法需要多少步？
2. 用$T_n$、$S_n$和罗伯格方法计算$\int_0^1 4/(1 + x^2)\,dx = \pi$。对每种方法，求达到10位正确数字所需的最小$n$或最少行数。
:::

::: exercise exr:num-simpson-sharp {level=2}
取$[-1, 1]$上的$f(x) = x^4$，并取$n = 2$。计算$S_2(f)$及其误差，证明误差等于@thm:simpson-error的界。因此常数$\tfrac1{180}$不能更小。
:::

::: exercise exr:num-double-root {level=3}
设 $f(x) = (x - p)^2 q(x)$，其中 $q$是二阶可导的，且满足 $q(p) \ne 0$。

1. 证明牛顿法在$p$附近仅为线性收敛，且$e_{n+1}/e_n \to \tfrac12$。
2. 证明修正迭代$x_{n+1} = x_n - 2 f(x_n)/f'(x_n)$在$p$附近二阶收敛。
3. 为什么二分法无法找到$p$？在$f$的值中存在舍入误差$\eta$的情况下，任何方法最多能接近$p$吗？与@prop:num-bisection-rounding的$\eta/\mu$相比如何？
:::

::: exercise exr:num-midpoint {level=3}
中点法则为 $M_n(f) = h \sum_{k=1}^n f(a + (k - \tfrac12) h)$。

1. 证明$\lvert M_n(f) - \int_a^b f \rvert \le (b - a) h^2 M_2/24$。
2. 证明当$f'' \ge 0$时$M_n(f) \le \int_a^b f$，因此凸函数的积分介于中点法则和梯形法则的近似值之间。
3. 证明 $(T_n + 2 M_n)/3 = S_{2n}$。
:::

::: exercise exr:num-secant {level=3}
割线法用连接前两个点的直线代替切线：
$$ x_{n+1} = x_n - f(x_n) \frac{x_n - x_{n-1}}{f(x_n) - f(x_{n-1})} . $$

1. 从$x_0 = 1$和$x_1 = 2$出发，运行四步至$x^3 - x - 1$。
2. 证明在单根$e_{n+1} \approx C e_n e_{n-1}$附近，有$C = f''(p)/(2 f'(p))$。
3. 由$d_n = -\log_{10} \lvert e_n \rvert$推出$d_{n+1} \approx d_n + d_{n-1}$，并证明收敛阶为黄金比例$(1 + \sqrt 5)/2 \approx 1.618$。
:::

::: exercise exr:num-kantorovich {level=4 source=ortega2000}
康托罗维奇定理只需要初始信息。设函数$f$在区间$J$上可导，且对所有$x, y \in J$都有$\lvert f'(x) - f'(y) \rvert \le \gamma \lvert x - y \rvert$。设$x_0 \in J$，且$f'(x_0) \ne 0$，令$\beta = 1/\lvert f'(x_0) \rvert$、$\eta = \lvert f(x_0)/f'(x_0) \rvert$和$\kappa = \beta \gamma \eta$。假设$\kappa \le \tfrac12$，且区间$J$包含$[x_0 - t^*, x_0 + t^*]$，其中$t^* = (1 - \sqrt{1 - 2\kappa})/(\beta \gamma)$。

1. 设$t_0 = 0$，令$t_n$为求二次函数$\phi(t) = \tfrac12 \beta\gamma t^2 - t + \eta$的牛顿迭代序列，从$t_0$开始。证明$t_n$递增趋于$\phi$的较小根$t^*$。
2. 用数学归纳法证明$\lvert x_{n+1} - x_n \rvert \le t_{n+1} - t_n$。利用误差界$\lvert f(x_{n+1}) \rvert \le \tfrac{\gamma}{2} \lvert x_{n+1} - x_n \rvert^2$和$\lvert f'(x_{n+1}) \rvert$的下界。
3. 由此推出$x_n$收敛于$f$的一个根$p$，且满足$\lvert p - x_0 \rvert \le t^*$。
:::

## 讨论

- 一位朋友说：“牛顿法每一步都使正确数字的位数翻倍，所以它总是比二分法好。”讨论这句话在什么情况下成立。找出三个二分法更合适的方程。
- 后验误差界@thm:contraction-fixed-point与停止准则@prop:num-newton-stop都使用最后一步。讨论为什么对一般序列来说，步长小并不能证明误差小，以及在每种情况下，是哪个额外事实使其成立。
- 小项目：编写一个龙贝格程序，当相邻的两个对角线条目相等时停止。在$x^4$、$\sqrt x$和$\lvert x - \tfrac13 \rvert$上测试它，并解释这个停止规则错在哪里。

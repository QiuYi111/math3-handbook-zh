---
title: 练习
---

::: exercise exr:elem-derivatives {level=1}
求导数，并说明每个公式在哪些集合上成立。

1. $e^{\sin x}$.
2. $\ln(\cos x)$.
3. $2^x$ 和 $x^{\sqrt 2}$。
4. $\arctan(e^x)$.
5. $x \ln x - x$.
:::

::: exercise exr:elem-series-values {level=1}
1. 由$x^3/3!$项之前的各项计算$\exp(0.1)$，并用级数的余项来估计误差。
2. 由$x^4/4!$项计算$\cos(0.5)$，并用@thm:alternating-series-test项对误差进行估计。
3. 由其级数的两项计算 $\sinh(0.2)$。
:::

::: exercise exr:elem-log-rules {level=1}
1. 化简 $\ln 8 / \ln 2$ 和 $e^{3 \ln 2 - \ln 4}$。
2. 解 $3^x = 7 \cdot 2^x$。
3. 解 $\ln x + \ln(x - 1) = \ln 6$得 $x > 1$。
4. $2^{100}$ 和 $10^{30}$ 哪个更大？使用 $\log_{10} 2 = 0.30103$。
:::

::: exercise exr:elem-limits {level=1}
求每个极限，并从本章中给出理由。

1. $\dfrac{e^x - 1}{x}$等于$x \to 0$。
2. $\dfrac{\ln(1 + x)}{x}$等于$x \to 0$。
3. $x \ln x$ 从右边趋近于 $x \to 0$。
4. $n^{1/n}$等于$n \to \infty$。
5. $\dfrac{x^{100}}{1.01^x}$等于$x \to \infty$。
:::

::: exercise exr:elem-special-values {level=1}
仅使用@sec:elem-sin-cos至@sec:elem-irrational中的恒等式。

1. 从$\sin(\pi/6) = 1/2$中找出$\sin(\pi/3)$和$\cos(\pi/3)$。
2. 求 $\sin(3\pi/4)$、$\cos(-2\pi/3)$ 和 $\tan(5\pi/6)$。
3. 求 $\arctan \sqrt 3$ 和 $\arctan(-1)$。
:::

::: exercise exr:elem-exp-inequalities {level=2}
1. @prop:elem-exp-positive给出$e^x \ge 1 + x$。证明对所有$x \ne 0$有$e^x > 1 + x$：将@prop:derivative-sign-monotone应用于$e^x - 1 - x$在$[0, \infty)$和在$(-\infty, 0]$上。
2. 推导出对所有$x > -1$，当$x \ne 0$时，$\ln(1 + x) < x$和$\ln(1 + x) > x/(1 + x)$成立。
3. 推导出 $(1 + 1/n)^n < e < (1 + 1/n)^{n+1}$ 对于 $n \ge 1$。
:::

::: exercise exr:elem-double-angle {level=2}
1. 证明 $\cos 3x = 4 \cos^3 x - 3 \cos x$ 和 $\sin^2 x = (1 - \cos 2x)/2$。
2. 证明$\tan 2x = 2 \tan x / (1 - \tan^2 x)$，其中两边均有定义。
3. 用第1部分求$\int_0^\pi \sin^2 x \, dx$。
:::

::: exercise exr:elem-arcsin {level=2}
1. 证明$\sin$在$[-\pi/2, \pi/2]$上严格递增，值域为$[-1, 1]$。
2. 设$\arcsin : [-1, 1] \to [-\pi/2, \pi/2]$为其反函数。证明$\arcsin' y = 1/\sqrt{1 - y^2}$对于$-1 < y < 1$成立。
3. 为何公式在$y = \pm 1$处失效。
:::

::: exercise exr:elem-exp-unique {level=2}
1. 设$f$在$\mathbb{R}$上可导，且满足$f' = f$与$f(0) = 1$。证明$f = \exp$。对$f(x) e^{-x}$求导。
2. 设 $f' = c f$，其中 $c$ 为常数。证明 $f(x) = f(0) e^{cx}$。
3. 同样地，证明具有$f'' = -f$、$f(0) = 0$和$f'(0) = 1$的函数是$\sin$。对$(f - \sin)^2 + (f' - \cos)^2$求导。
:::

::: exercise exr:elem-ln2-series {level=2 compute=true}
1. 设 $L(t) = \ln \dfrac{1 + t}{1 - t}$ 对于 $|t| < 1$。证明 $L'(t) = \dfrac{2}{1 - t^2}$，并由 @thm:power-series-differentiable 推出 $L(t) = 2\big(t + t^3/3 + t^5/5 + \cdots\big)$。
2. 用$t = 1/3$证明$\ln 2 = 2 \sum_{k \ge 0} \dfrac{1}{(2k + 1)\, 3^{2k+1}}$。将$n$项之后的余项用几何级数加以界。
3. 用程序计算$n = 1, 2, 3, 5, 10$的部分和，并与$\ln 2 = 0.693147180559945$进行比较。多少项能使误差小于$10^{-15}$？
4. 哪一个$t$产生$\ln m$，以及在函数`Log`中关于@sec:elem-powers，$|t|$的最大值可以有多大，如$m \in [1/\sqrt2, \sqrt2)$所示？
:::

::: exercise exr:elem-hyperbolic {level=2}
1. 证明 $\cosh 2x = \cosh^2 x + \sinh^2 x$ 和 $\sinh 2x = 2 \sinh x \cosh x$。
2. 设 $\tanh x = \sinh x / \cosh x$。证明 $\tanh$是$\mathbb{R}$到$(-1, 1)$上的严格递增双射，其反函数为 $\operatorname{artanh} y = \tfrac12 \ln \dfrac{1 + y}{1 - y}$。
3. 将第二部分与函数$L$的@exr:elem-ln2-series进行比较。
:::

::: exercise exr:elem-tan-addition {level=2}
1. 证明$\tan(x + y) = \dfrac{\tan x + \tan y}{1 - \tan x \tan y}$，其中所有项均已定义。
2. 推导$\arctan \tfrac12 + \arctan \tfrac13 = \pi/4$。首先验证和落在$(0, \pi/2)$内。
3. 证明马钦公式 $4 \arctan \tfrac15 - \arctan \tfrac1{239} = \pi/4$。先计算 $\tan(2 \arctan \tfrac15) = \tfrac5{12}$ 和 $\tan(4 \arctan \tfrac15) = \tfrac{120}{119}$。
:::

::: exercise exr:elem-addition-series {level=3}
从级数直接推导出加法公式$\sin(x + y) = \sin x \cos y + \cos x \sin y$，如同@thm:exp-add对$\exp$所做的那样。将右边写成两个柯西乘积的和，合并次数为$2n + 1$的项，并使用二项式定理。
:::

::: exercise exr:elem-log-integral-route {level=3}
走另一条路径 @rem:elem-two-routes。定义 $L(x) = \int_1^x dt/t$ 用于 $x > 0$，且不使用级数。

1. 证明$L(xy) = L(x) + L(y)$。固定$y$，对$x$中的$L(xy)$求导。
2. 证明$L$是严格递增的，证明$L(2^n) = n L(2)$，并证明$L$的像为$\mathbb{R}$。
3. 设$E$为$L$的逆。证明$E' = E$和$E(0) = 1$，并由@exr:elem-exp-unique推得$E = \exp$。
:::

::: exercise exr:elem-functional-equation {level=3}
设$f : \mathbb{R} \to \mathbb{R}$连续，不恒为0，对所有$x$和$y$有$f(x + y) = f(x) f(y)$。

1. 证明对所有$f(x) > 0$有$x$，且$f(0) = 1$成立。
2. 设 $a = f(1)$。证明对每个有理数 $r$，都有 $f(r) = a^r$。
3. 推导出 $f(x) = a^x$ 对所有实数 $x$ 成立。
4. 求所有连续的$g : (0, \infty) \to \mathbb{R}$且满足$g(xy) = g(x) + g(y)$。
:::

::: exercise exr:elem-e-bounds {level=3}
1. 由@exr:elem-exp-inequalities证明$0 < e - (1 + 1/n)^n < e/n$。
2. 证明更精确的命题$n\big(e - (1 + 1/n)^n\big) \to e/2$。使用$\ln(1 + x) = x - x^2/2 + R(x)$结合$|R(x)| \le |x|^3$来推导$|x| \le \tfrac12$。
3. 比较：需要多少项的$\sum 1/k!$，以及在$(1 + 1/n)^n$中的$n$有多大，才能使$e$的误差小于$10^{-6}$？
:::

::: exercise exr:elem-pi-three {level=3}
设$s_n = n \sin(\pi/n)$和$t_n = n \tan(\pi/n)$用于$n \ge 3$。

1. 证明$t_{2n} = \dfrac{2 s_n t_n}{s_n + t_n}$和$s_{2n} = \sqrt{s_n t_{2n}}$。使用$\tan(x/2) = \sin x / (1 + \cos x)$。
2. 从$s_6 = 3$和$t_6 = 2\sqrt3$出发，利用这两条规则计算$s_{12}, t_{12}, s_{24}, t_{24}$。与@sec:elem-irrational的表格进行比较。
3. 证明$t_{2n} - s_{2n} < (t_n - s_n)/2$，以便该方法收敛。
:::

::: exercise exr:elem-float-cos-tan {level=3 compute=true}
1. 写出一个形式为`Sin`、源自@sec:elem-pi的函数`Cos`，具有相同的化简过程和相同级数，并在$[-10^5, 10^5]$上将其与`math.Cos`进行测试。哪种`switch`的情况发生了变化？
2. 在`float64`中，最接近$\pi/2$的数是`math.Pi/2`$= 1.5707963267948966$，它与$\pi/2$相差约$6.12 \times 10^{-17}$。用$\tan(\pi/2 - h) = 1/\tan h \approx 1/h$预测$\tan$，并与`math.Tan(math.Pi/2)`比较。
3. 说明为何`math.Cos(math.Pi/2)`不等于0，并从第2部分中求出它的值。
:::

::: exercise exr:elem-pi-squared {level=4 source=aigner2018}
证明$\pi^2$是无理数。假设$\pi^2 = a/b$，取$f(x) = x^n (1 - x)^n / n!$，并研究
$$ G(x) = b^n \big(\pi^{2n} f(x) - \pi^{2n-2} f''(x) + \pi^{2n-4} f^{(4)}(x) - \cdots + (-1)^n f^{(2n)}(x)\big) . $$
证明$G(0)$和$G(1)$是整数，证明$\big(G'(x) \sin \pi x - \pi G(x) \cos \pi x\big)' = \pi^2 a^n f(x) \sin \pi x$，且当$n$充分大时，$\pi a^n \int_0^1 f(x) \sin \pi x \, dx$是介于0和1之间的整数。
:::

## 谈谈它

- 学校用三角形来定义$\sin$，本章则用一个数列来定义它。与同伴讨论，每个定义使哪些事实变得容易，又哪些事实必须费力推导。三角形定义中使用了我们尚未定义的概念吗？
- 这里的数$\pi$是某个级数的第一个零点的两倍。讨论为何这个数等于圆的周长与其直径的比值，以及还需要什么条件才能证明这一点。
- 向朋友解释，利用@fig:elem-exp-partial-sums可知，级数$\exp$对每个$x$都收敛，而计算机在求和前仍会将$x$化为很小的$r$，这是为了保证计算精度。
- 一个小项目：编写一个程序，用莱布尼茨级数、阿基米德多边形方法（如@exr:elem-pi-three所示）以及马钦公式计算$\pi$。对每种方法，打印在进行 10、100 和 1000 步后正确的数字位数，并将三条曲线绘制在同一张图上。

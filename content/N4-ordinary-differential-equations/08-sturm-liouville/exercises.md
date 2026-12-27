---
title: 练习
---

::: exercise exr:strm-forms {level=1}
将每个方程写成$(p y')' - q y + \lambda w y = 0$的形式，并给出$p$、$q$和$w$。

1. 切比雪夫方程，$(1 - t^2) y'' - t y' + \lambda y = 0$，在$(-1, 1)$上。
2. 埃尔米特方程，$y'' - 2 t y' + \lambda y = 0$在$\mathbb{R}$上。
3. 拉格朗日方程，$t y'' + (1 - t) y' + \lambda y = 0$在$(0, \infty)$上。
4. 在$[-\frac12, \frac12]$上、在$[1, 2]$上，以及在给定的整个区间上，这三个问题中哪些是正则的？
:::

::: exercise exr:strm-mixed {level=1}
考虑 $-y'' = \lambda y$ 在 $[0, 1]$ 上，满足 $y(0) = 0$ 和 $y'(1) = 0$。

1. 求条件中的角$\alpha$和$\beta$。
2. 求特征值和特征函数，并验证第$k$个特征函数在$(0, 1)$中有$k - 1$个零点。
3. 求满足$y(0) = 0$和$y'(0) = 1$的解在$\lambda > 0$下的普吕弗角$\theta(1, \lambda)$，并验证它在$\lambda_k$处等于$\beta + (k - 1)\pi$。
:::

::: exercise exr:strm-sine-zeros {level=1}
1. 用@thm:strm-separation证明：在两个相邻的$\sin 3t$零点之间，恰好有一个$\cos 3t$的零点。
2. 用@thm:strm-comparison证明：在两个相邻的$\sin 3t$零点之间，$y'' + 10 y = 0$的每个解都有一个零点。
3. 证明$y'' + 8 y = 0$的非零解在长度为$1$的区间内不可能有两个零点。
:::

::: exercise exr:strm-rayleigh-parabola {level=1}
对$[0, 1]$上的$-y'' = \lambda y$，取$y(0) = y(1) = 0$：

1. 计算 $R[t (1 - t)]$，并与 $\lambda_1 = \pi^2$ 比较。
2. 计算 $R[\min(t, 1 - t)]$。
3. 对$c = 1$计算$R[t (1 - t)(1 + c t)]$。为什么它比$c = 0$时的大？
:::

::: exercise exr:strm-lagrange {level=2}
设$L y = -((1 + t) y')' + t y$在$[0, 1]$上。

1. 对$y = t$和$z = t^2$计算$L y$和$L z$，并通过计算两边来验证@eq:strm-green。
2. 证明：对满足$y(0) = z(0) = 0$和$y'(1) + y(1) = z'(1) + z(1) = 0$的所有$y$、$z$，@eq:strm-green的边界项都为零。
3. 求$y$和$z$，满足$y(0) = 0$和$z'(0) = 0$，使得在$0$处的边界项不为$0$。为什么这不与@prop:strm-lagrange矛盾？
:::

::: exercise exr:strm-expansion-one {level=2}
@exr:strm-mixed的归一化特征函数是$\varphi_k = \sqrt2 \sin\big( (k - \frac12) \pi t \big)$。

1. 求$f = 1$的系数，并证明$1 = \sum_{k \ge 1} \frac{2}{(k - \frac12)\pi} \sin\big( (k - \frac12)\pi t \big)$在积分范数下成立。
2. 使用@thm:strm-expansion的帕塞瓦尔恒等式证明$\sum_{k \ge 1} \frac{1}{(2k - 1)^2} = \frac{\pi^2}{8}$。
3. 函数$1$不满足在$0$处的条件。这对在$t = 0$处级数的收敛性意味着什么？
:::

::: exercise exr:strm-airy-zeros {level=2}
考虑$y'' + (1 + t) y = 0$在$[0, 10]$上的情形，如@fig:strm-interlace所示。

1. 证明解$y \ne 0$的连续零点之间的距离在$\frac{\pi}{\sqrt{11}}$与$\pi$之间。
2. 推得每一个解$y \ne 0$在$[0, 10]$内至少有$3$个零点，至多有$11$个零点。
3. 将$[0, 10]$拆分为$[0, 5]$和$[5, 10]$，并改进两个界限。
4. 在靠近$t$的短区间内，零点之间的距离约为$\pi / \sqrt{1 + t}$。通过$\frac{1}{\pi} \int_0^{10} \sqrt{1 + t} \, dt$估算$(0, 10]$内的零点个数，并与$u$在@fig:strm-interlace内的$7$个零点进行比较。
:::

::: exercise exr:strm-pruefer-explicit {level=2}
对于$[0, 1]$上满足$y(0) = 0$的$-y'' = \lambda y$，设$\theta(t, \lambda)$为普鲁弗角，且$\theta(0) = 0$。

1. 对于$\lambda = \mu^2 > 0$证明$\tan\theta = \frac{\tan \mu t}{\mu}$，并证明$\theta(1, \lambda) = k\pi$当且仅当$\mu = k\pi$。
2. 对于$\lambda = -\nu^2 < 0$，证明$\tan\theta = \frac{\tanh \nu t}{\nu}$，并证明当$\nu \to \infty$时$\theta(1, \lambda) \to 0$。
3. 直接验证$\theta(1, \lambda)$随$\lambda$增加而增大。
:::

::: exercise exr:strm-periodic {level=2}
考虑 $-y'' = \lambda y$ 在 $[0, 2\pi]$ 上，满足 $y(0) = y(2\pi)$ 和 $y'(0) = y'(2\pi)$。

1. 证明在满足这些条件的两个函数下，@eq:strm-green的边界项为零，因此特征值是实数，且不同特征值对应的特征函数正交。
2. 证明$\cos t$和$\sin t$是同一特征值的独立特征函数。证明@prop:strm-simple中的哪一步失败了？
3. 对于$\lambda = n^2$，其特征函数在$(0, 2\pi)$内有多少个零点？与@thm:strm-oscillation比较。
:::

::: exercise exr:strm-lower-bound {level=2}
设@eq:strm-conditions中$0 \le \alpha \le \frac{\pi}{2}$且$\frac{\pi}{2} \le \beta \le \pi$。

1. 将$L y = \lambda w y$乘以$y$，分部积分，证明每一个特征值满足$\lambda \ge \min_{[a, b]} q / w$。
2. 推导可知，当$q \ge 0$成立且问题不是具有$q = 0$的诺伊曼问题时，所有特征值均为正数。
3. 以一个例子说明该界在 $\beta < \frac{\pi}{2}$ 上不成立：在 $[0, 1]$ 上找到 $-y'' = \lambda y$ 的负特征值，使用 $y(0) = 0$ 和 $y'(1) = 2 y(1)$。
:::

::: exercise exr:strm-compute {level=2 compute=true}
用你自己的龙格-库塔求解器编写程序 @alg:strm-pruefer-shoot，或使用 Go 包 `sturm`。

1. 计算$-((1 + t) y')' + t y = \lambda y$在$[0, 1]$上的前五个特征值，使用$y(0) = 0$和$y'(1) + y(1) = 0$，即问题@fig:strm-weyl。
2. 对其中每一个，求解其特征函数，并统计其在$(0, 1)$中的零点个数。
3. 对于$k = 1, \dots, 5$，用$\ell = 2(\sqrt2 - 1)$计算$\ell \sqrt{\lambda_k} / \pi - k$。
4. 用$n = 250, 500, 1000$步龙格-库塔法重复第1部分，并估计$\lambda_5$的误差如何随$n$变化。
:::

::: exercise exr:strm-lean {level=2 lean=true}
函数$y = \sin(n \pi t)$在$[0, 1]$上是$-y'' = \lambda y$的特征函数，满足狄利克雷边界条件。在Lean中，利用`HasDerivAt`证明其导数为$n\pi \cos(n \pi t)$，$n\pi \cos(n\pi t)$的导数为$-(n\pi)^2 \sin(n\pi t)$，且对自然数$n$有$\sin(n\pi \cdot 0) = \sin(n \pi \cdot 1) = 0$。
:::

::: lean exr:strm-lean
:::

::: exercise exr:strm-picone {level=3}
设$p_1 \ge p_2 > 0$属于$C^1$类，且$Q_1 \le Q_2$在$J$上连续。设$u \ne 0$满足$(p_1 u')' + Q_1 u = 0$，其相邻零点为$t_1 < t_2$，并设$v$满足$(p_2 v')' + Q_2 v = 0$。

1. 在$v \ne 0$时，证明皮科涅恒等式。
$$ \Big( \frac{u}{v} \big( p_1 u' v - p_2 u v' \big) \Big)' = (Q_2 - Q_1) u^2 + (p_1 - p_2) u'^2 + p_2 \frac{(u' v - u v')^2}{v^2} . $$
2. 假设$v$在$[t_1, t_2]$中没有零点。将恒等式积分，并证明$v$是$u$的倍数，这不可能成立。
3. 推导定理：$v$在$[t_1, t_2]$内有一个零点。这扩展了哪一种@thm:strm-comparison的情况？
:::

::: exercise exr:strm-liouville {level=3}
设$p$和$w$属于$C^2$类，且在$[a, b]$上$p, w > 0$。设$s(t) = \int_a^t \sqrt{w / p} \, d\tau$、$\ell = s(b)$、$m = (p w)^{1/4}$和$y(t) = u(s(t)) / m(t)$。

1. 证明：将$\tilde q = \frac{q}{w} + \frac{1}{m} \frac{d^2 m}{d s^2}$代入后，$-(p y')' + q y = \lambda w y$在$[0, \ell]$上变为$-u_{ss} + \tilde q \, u = \lambda u$，且狄利克雷条件仍为狄利克雷条件。
2. 设$|\tilde q| \le C$。使用@lem:strm-angle-comparison，取常数系数$\lambda - C$和$\lambda + C$，证明在狄利克雷边界条件下有下式成立：
$$ \Big( \frac{k\pi}{\ell} \Big)^2 - C \le \lambda_k \le \Big( \frac{k\pi}{\ell} \Big)^2 + C . $$
3. 推导@eq:strm-weyl，并检验@ex:strm-euler的弦的界，其中$\tilde q$为常数。
:::

::: exercise exr:strm-green-sum {level=3}
对于$[0, 1]$上带狄利克雷条件的$-y'' = \lambda y$，格林函数是$G_0$，由@eq:bvp-green-tent、$w = 1$、$\lambda_k = (k\pi)^2$和$\varphi_k = \sqrt2 \sin k\pi t$给出的帐篷函数。

1. 通过计算积分来验证$K \varphi_k = \varphi_k / \lambda_k$。
2. @thm:strm-expansion的证明使用了$\sum_k \varphi_k(t)^2 / \lambda_k^2 \le \int_0^1 G_0(t, s)^2 \, ds$。在$t = \frac12$处计算两边，利用$\sum_{k \text{ odd}} k^{-4} = \frac{\pi^4}{96}$，并证明它们相等。
3. 利用函数$G_0(\frac12, \cdot)$的帕塞瓦尔恒等式说明该等式成立。
:::

::: exercise exr:strm-interlace-modes {level=3}
设$y_k$和$y_{k + 1}$是狄利克雷边界条件下正则问题的特征函数。

1. 用@thm:strm-comparison证明在$[a, b]$中$y_k$两个相邻零点之间存在$y_{k + 1}$的一个零点。
2. 利用@thm:strm-oscillation的零点个数，证明：在$y_k$每两个相邻零点之间的$k$个区间内（含端点），$y_{k + 1}$恰好有一个零点。
3. 对模态@eq:strm-euler在$k = 2$和$k = 3$时的零点$2^{j/k} - 1$进行检验。
:::

::: exercise exr:strm-sturm-paper {level=4 source=sturm1836}
在他的论文[@sturm1836]第十二节中，斯图姆在$[x, X]$上比较两个方程$\frac{d}{dx}\big( K' \frac{dV'}{dx} \big) + G' V' = 0$和$\frac{d}{dx}\big( K'' \frac{dV''}{dx} \big) + G'' V'' = 0$，其中$G'' \ge G'$、$0 < K'' \le K'$，且左端的比值$K'' \frac{dV''}{dx} / V''$不大于$K' \frac{dV'}{dx} / V'$。

1. 阅读第十二节中定理的陈述，并翻译其第一部分。它说明了$V''$和$V'$的符号变化数，以及同阶零点的情况，具体如何？
2. 用$V'$和$V''$在左端点的普鲁弗角$\theta'$和$\theta''$写出比值条件，并证明当两个角都在$(0, \pi)$内时，它等价于$\theta''(x) \ge \theta'(x)$。
3. 用@lem:strm-angle-comparison证明第一部分。
4. 在第二部分，斯图姆让$G$和$K$依赖于参数$m$。解释这如何推出@prop:strm-pruefer-monotone。
:::

::: exercise exr:strm-liouville-paper {level=4 source=liouville1836}
刘维尔在他的论文[@liouville1836]中，从一根杆的热传导开始讨论，该杆的比热$g$、导热系数$k$和发射率$l$沿长度变化。

1. 阅读第一节。用@def:strm-problem的记号，写出他的温度方程、端点$x$和$X$处的条件，以及他的函数$V$的方程。他的字母$p$、$q$、$w$和$\lambda$分别是什么？
2. 求$0 \le h, H \le \infty$时他条件中的角$\alpha$和$\beta$。用@exr:strm-lower-bound及其证明，说明当$l \ge 0$不处处为$0$时，他的参数值为正。
3. 他在脚注中说，他的参数方程（C）的根全不相等，这是斯图姆证明的。本章哪些结果与此对应？
4. 将他的热问题的解写成$V$的级数，系数由加权内积给出。
:::

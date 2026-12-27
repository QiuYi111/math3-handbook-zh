---
title: 由掷硬币得到的多项式
---

在N1的第14章中，我们见过定义在$[0, 1]$上的函数$f$的伯恩斯坦多项式（@def:bernstein-polynomial），
$$ B_n f(x) = \sum_{k=0}^n f\!\left(\frac kn\right) \binom nk x^k (1 - x)^{n-k} , $$
我们证明了$B_n f \to f$对所有连续$f$一致成立（@thm:weierstrass-approximation）。谢尔盖·伯恩斯坦在1912年发现了这些多项式，并且是用概率找到的[@bernstein1912]。他的证明就是弱大数定律，同时用于所有硬币。本节用这套语言重读N1中的证明。

固定 $x \in [0, 1]$，抛掷 $n$ 次一枚出现正面的概率为 $x$ 的硬币。设 $S_n$ 为正面出现的次数。则 $S_n$ 服从参数为 $n$ 和 $x$（@def:binomial）的二项分布，因此 $\mathbb{P}(S_n = k) = \binom nk x^k (1 - x)^{n-k}$。由 @thm:lotus，
$$ B_n f(x) = \mathbb{E}\Big[ f\Big( \frac{S_n}{n} \Big) \Big] . $$ {#eq:lln-bernstein-mean}
所以$B_n f(x)$是把正面出现的频率代入$f$后得到的平均值。由弱大数定律，频率$\frac{S_n}{n}$以高概率接近$x$。连续的$f$在$x$附近变化很小，所以$f(\frac{S_n}{n})$以高概率接近$f(x)$，它们的平均也一样。唯一要做的是让界与$x$无关。

::: proposition prop:bernstein-polynomials (用弱大数定律得出伯恩斯坦多项式)
设$f$在$[0, 1]$上连续，且$|f| \le M$。设$\varepsilon > 0$，并设$\delta > 0$满足：当$|s - t| < \delta$时，$|f(s) - f(t)| \le \varepsilon$。则对所有$n \ge 1$和所有$x \in [0, 1]$，
$$ |B_n f(x) - f(x)| \le \varepsilon + \frac{M}{2n\delta^2} . $$
所以$B_n f \to f$在$[0, 1]$上一致成立。
:::

::: proof
这样的$\delta$由@thm:heine-cantor可知存在，因为$f$在闭有界区间上连续（@def:uniformly-continuous）。固定$x$，令$A$为事件$\{|\frac{S_n}{n} - x| \ge \delta\}$。频率$\frac{S_n}{n}$的期望是$x$，方差是$\frac{x(1 - x)}{n} \le \frac{1}{4n}$，所以由切比雪夫不等式，
$$ \mathbb{P}(A) \le \frac{x(1 - x)}{n\delta^2} \le \frac{1}{4n\delta^2} . $$
这个界限与$x$无关。由@eq:lln-bernstein-mean及期望的单调性，
$$ |B_n f(x) - f(x)| = \Big| \mathbb{E}\Big[ f\Big(\frac{S_n}{n}\Big) - f(x) \Big] \Big| \le \mathbb{E}\Big[ \Big| f\Big(\frac{S_n}{n}\Big) - f(x) \Big| \Big] . $$
将最后一个平均值在$A$及其补集上分开。在$A$之外，被积函数至多为$\varepsilon$。在$A$上，它至多为$2M$。因此
$$ |B_n f(x) - f(x)| \le \varepsilon + 2M \, \mathbb{P}(A) \le \varepsilon + \frac{2M}{4n\delta^2} = \varepsilon + \frac{M}{2n\delta^2} . $$
对于给定的$\varepsilon$，右边始终位于$2\varepsilon$之下，对所有$n > \frac{M}{2\varepsilon\delta^2}$都成立，对所有$x$同时成立。
:::

::: lean prop:bernstein-polynomials
:::

证明与N1证明逐行一致。@lem:fs-bernstein-moments的第三个和是$\frac{S_n}{n}$的方差，拆分指标$k$的那一步是切比雪夫不等式。概率给出了求和成立的原因：$B_n f(x)$是$f$在$x$附近的平均值，权重服从二项分布。@fig:lln-bernstein展示了多项式及其权重。

::: figure fig:lln-bernstein {fig=p1-bernstein width=1}
(a) 函数$f(x) = \sin(2\pi x)$（灰色）及其伯恩斯坦多项式，对应$n = 5$（点线）、$20$（虚线）、$100$（实线）。最大误差为$0.54$、$0.18$和$0.039$，在$x = 0.27$与$x = 0.3$之间，以及在镜像点上。(b) $\binom nk x^k (1 - x)^{n-k}$在$x = 0.3$处的权重，关于$\frac kn$的图，对应$n = 20$（柱状）和$n = 100$（点）。在$[0.2, 0.4]$之外，该权重从$0.22$降到$0.021$。
:::

::: example ex:lln-bernstein-sine (光滑函数的逼近速度有多快)
对于$f(x) = \sin(2\pi x)$可以取$M = 1$及$|f'| \le 2\pi$，所以$\delta = \frac{\varepsilon}{2\pi}$成立。于是@prop:bernstein-polynomials的界为$\varepsilon + \frac{2\pi^2}{n\varepsilon^2}$。最优取$\varepsilon = (4\pi^2/n)^{1/3}$可得界$\frac32 (4\pi^2/n)^{1/3}$，其量级为$n^{-1/3}$。当$n = 100$时，约为$1.10$。当$n = 100$时，真实误差为$0.039$。该界成立，但比较粗。

更好的估计使用$f$在$x$处的泰勒展开（@thm:taylor-lagrange）：
$$ f\Big(\frac{S_n}{n}\Big) = f(x) + f'(x) \Big( \frac{S_n}{n} - x \Big) + \frac12 f''(\xi) \Big( \frac{S_n}{n} - x \Big)^2 $$
对于某个介于$x$与$\frac{S_n}{n}$之间的$\xi$。取平均值。中间项的平均值为0，末项的平均值约为$\frac12 f''(x) \frac{x(1 - x)}{n}$。在$x = \frac14$处，这等于$\frac12 (-4\pi^2) \frac{3}{16n} \approx -\frac{3.70}{n}$。当$n = 100$时，预测值为$-0.037$，计算值为$B_{100} f(\frac14) - 1 = -0.036$。
:::

霍夫丁不等式改善了尾部项。频率$\frac{S_n}{n}$是$n$个取值在$[0, 1]$中的独立变量的平均值，因此@thm:hoeffding给出$\mathbb{P}(A) \le 2e^{-2n\delta^2}$。@prop:bernstein-polynomials的界变为$\varepsilon + 4M e^{-2n\delta^2}$。对于固定的$\delta$，尾部项现在以指数形式随$n$减小，误差的大小主要取决于$\varepsilon$，即$f$的光滑性。

::: pitfall pit:lln-bernstein-interpolate (伯恩斯坦多项式不插值)
$B_n f$不插值$f$：一般地，$B_n f(\frac kn) \ne f(\frac kn)$。它只在两端与$f$一致，因为当$x = 0$时$S_n = 0$，当$x = 1$时$S_n = n$。此外，$B_n$不保持多项式性：当$f(x) = x^2$时$B_n f \ne f$（@ex:fs-bernstein-small）。伯恩斯坦多项式是证明工具。对于给定次数的最佳多项式，数值分析有更好的方法。
:::

::: check chk:lln-bernstein
1. 利用@eq:lln-bernstein-mean和$\operatorname{Var}(\frac{S_n}{n}) = \frac{x(1 - x)}{n}$求$f(x) = x^2$时的$B_n f$。
2. 设$f$在$[0, 1]$上连续且$f \ge 0$，为何$B_n f \ge 0$在$[0, 1]$上成立？
3. 对于$f(x) = |x - \frac12|$，$B_n f(\frac12) - f(\frac12)$用$S_n$表示如何？利用詹森不等式证明它最多为$\frac{1}{2\sqrt n}$。
:::

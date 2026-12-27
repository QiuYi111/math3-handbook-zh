---
title: 练习
---

::: exercise exr:int-roots-intervals {level=1}
证明每个方程在给定区间内都有解。

1. 求$x^3 + x - 1 = 0$在$[0, 1]$中的解，并把解定位在长度为$\tfrac14$的区间内。
2. $x^4 = x + 1$在$[1, 2]$中。
3. $x^2 = \sqrt{x + 1}$在$[1, 2]$中。
:::

::: exercise exr:int-bisection-steps {level=1}
1. 需要多少次二分法步骤，用$[0, 1]$来计算@eq:int-bisection-steps时，依据$\tau = 10^{-6}$？依据$\tau = 10^{-12}$？
2. 手动执行@alg:bisection对$x^2 - 3$在$[1, 2]$上的四步迭代。区间趋近于哪个数？
:::

::: exercise exr:int-fixed-check {level=1}
对每个映射，判断@prop:fixed-point-interval是否适用，并求出所有不动点。

1. $f(x) = x^2/2 + \tfrac14$在$[0, 1]$上。
2. $f(x) = 1 - x$在$[0, 1]$上。
3. $f(x) = x^2 + \tfrac12$在$[0, 1]$上。
4. $f(x) = \sqrt x$在$[0, 1]$上。
:::

::: exercise exr:int-evt-which {level=1}
判断每个函数在给定集合上是否既有最大值又有最小值；存在则求出。若不存在，指出@thm:extreme-value的哪条假设不成立。

1. $1 - |x|$在$[-2, 1]$上。
2. $x/(1 + x^2)$在$[0, \infty)$上。使用$1 + x^2 \ge 2x$。
3. $x - \lfloor x \rfloor$在$[0, 2]$上。
4. $1/x$在$[1, \infty)$上。
:::

::: exercise exr:int-odd-degree-bound {level=1}
设$p(x) = 2x^3 - 7x + 30$。计算@prop:odd-degree-root的证明中的$M$，检查$p(M)$和$p(-M)$的符号。然后找一个由两个相邻整数构成的区间，其中含有一个根。说明该证明对$x^2 + 1$为何不成立。
:::

::: exercise exr:int-onto-coincidence {level=2}
设$f, g : [0, 1] \to [0, 1]$连续，且$g$是满射：每个$y \in [0, 1]$都是$g$的取值。证明存在$c \in [0, 1]$使得$f(c) = g(c)$成立。给出一个例子，说明当$g$不是满射时，结论可能不成立。
:::

::: exercise exr:int-sqrt-uniform {level=2}
1. 证明对所有$x, y \ge 0$成立$|\sqrt x - \sqrt y| \le \sqrt{|x - y|}$。
2. 推导出$\sqrt x$在$[0, \infty)$上是一致连续的，具有$\delta = \varepsilon^2$。
3. 证明不存在$K$对所有$x, y \in [0, 1]$满足$|\sqrt x - \sqrt y| \le K|x - y|$。
:::

::: exercise exr:int-bisection-cubic {level=2 compute=true}
对$f(x) = x^3 - x - 1$在$[1, 2]$上用$\tau = 10^{-10}$做二分法，用@sec:int-ivt中的函数`FindRoot`，或用你自己的程序。

1. 预测使用@eq:int-bisection-steps的步骤数，并与程序进行比较。
2. 给出最终区间及其左右端点，并写出中点法误差的已证上界。
3. 证明 $f(x) < 0$ 对于 $x < 1$ 成立，并且 $f$ 在 $[1, \infty)$ 上严格递增。由此推得该程序找到了唯一的实根。
4. 解释程序为何无法达到$\tau = 10^{-17}$。1到2之间的`float64`数为$2^{-52} \approx 2.2 \times 10^{-16}$。
:::

::: exercise exr:int-uniform-sequences {level=2}
判断每个函数在给定集合上是否一致连续。对每个$\varepsilon$给出一个$\delta$，或按@prop:int-not-uniform给出两个序列。

1. $x^3$在$[-2, 2]$上。
2. $1/x^2$在$(0, 1]$上。
3. $x/(1 + x)$在$[0, \infty)$上。
4. $1/(1 + x^2)$在$\mathbb{R}$上。
:::

::: exercise exr:int-images {level=2}
1. 找出一个在$(0, 1)$上连续且值域为$[0, 1]$的函数，以及一个值域为$(0, 1]$的连续函数。
2. 找出在$(0, 1)$上连续的函数，其值域为$\mathbb{R}$。
3. 为何不存在定义在$[0, 1]$上的连续函数，其像为$(0, 1)$或像为$\mathbb{R}$？
:::

::: exercise exr:int-uniform-pieces {level=2}
1. 设$f$在$[a, b]$上一致连续，在$[b, c]$上也一致连续。证明$f$在$[a, c]$上一致连续。
2. 设$f$在$[0, \infty)$上连续，且在$[1, \infty)$上一致连续。证明$f$在$[0, \infty)$上一致连续。
3. 利用第2部分给出$\sqrt x$在$[0, \infty)$上一致连续的另一种证明。
:::

::: exercise exr:int-injective-path {level=3}
本题给出@prop:int-injective-monotone的一个第二证明。设$f$在区间$I$上连续且单射，设$x < x'$和$y < y'$是$I$上的两点。对$t \in [0, 1]$定义
$$ g(t) = f\big((1 - t)x' + t y'\big) - f\big((1 - t)x + t y\big) . $$

1. 证明$g$在$[0, 1]$上连续且恒不为零。
2. 推导出$f(x') - f(x)$和$f(y') - f(y)$符号相同。
3. 可得$f$是严格单调的。
:::

::: exercise exr:int-exactly-twice {level=3}
证明不存在连续函数$f : \mathbb{R} \to \mathbb{R}$使得每个实数值恰好取两次。是否存在一个连续函数，使得每个值恰好取三次？
:::

::: exercise exr:int-periodic {level=3}
设$f : \mathbb{R} \to \mathbb{R}$在$f(x + 1) = f(x)$上连续，对所有$x$成立。证明$f$在$\mathbb{R}$上有界，存在最大值和最小值，并且在$\mathbb{R}$上一致连续。
:::

::: exercise exr:int-monotone-ivp {level=3}
设$f$在区间$I$上单调递增，且其值域$f(I)$为一个区间。证明$f$在$I$上连续。然后利用此结论给出反函数@thm:continuous-inverse连续的另一种证明。
:::

::: exercise exr:int-uc-extension {level=3}
设$f$在有界开区间$(a, b)$上是一致连续的。

1. 设$x_n \to a$且$x_n \in (a, b)$。证明$(f(x_n))$是柯西序列，因此由@thm:cauchy-criterion知它收敛。
2. 证明对所有此类序列，极限相同，因此$\lim_{x \to a^+} f(x)$存在。推得$f$可延拓为在$[a, b]$上的连续函数。
3. 由此可得：在$(a, b)$上连续的函数一致连续，当且仅当它能延拓成$[a, b]$上的连续函数。用这一点再证$1/x$在$(0, 1)$上不一致连续。
:::

::: exercise exr:int-universal-chord {level=4 source=levy1934}
设$f$在$[0, 1]$上连续，且$f(0) = f(1)$。

1. 证明对于每一个$n \ge 1$，都存在一个$x \in [0, 1 - \tfrac1n]$满足$f(x + \tfrac1n) = f(x)$。
2. 设 $0 < h < 1$，其中 $h$不是形式为 $1/n$的表达式。由第16章中的$\sin$，令$f(x) = \sin^2(\pi x/h) - x \sin^2(\pi/h)$。证明$f(0) = f(1) = 0$，但对所有$x \in [0, 1 - h]$有$f(x + h) \ne f(x)$。
:::

## 谈谈它

- 一位徒步者从早上6点开始，走到晚上6点走完一条山间小路。第二天她沿同一条路下山，也在相同的时段内行走，但速度不同。与同伴讨论：是否一定存在某一点，她在两天中都恰好在相同时间经过该点？并求出函数@thm:intermediate-value。
- 在$D$上连续，在$D$上一致连续使用了相同的词语，但顺序不同。写出两个定义，并用量词表达。讨论在每个定义中，选择可能依赖于哪个变量。
- 请结合@fig:int-bisection向朋友解释：为什么二分法从函数值符号发生变化的一对端点出发，总能找到根；要得到六位正确的十进制数字，它需要多少步。
- 小项目：编写一个程序，对$x^3 - 2x - 5$在$[2, 3]$区间内进行二分法求解，这是牛顿在第13章中为他的方法自己给出的例子。输出求解$\tau = 10^{-3}, 10^{-6}, 10^{-9}, 10^{-12}$所需的步数，并与@eq:int-bisection-steps的结果比较。然后尝试一个如$(x - 1)^2$这样与坐标轴相切、但符号不变化的函数，描述会出现什么问题。

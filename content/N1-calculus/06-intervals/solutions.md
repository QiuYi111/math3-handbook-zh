---
title: 答案与解法
---

## 自我检查

::: answer chk:int-ivt
1. 设$f(x) = x^3 + 2x - 5$。则$f(1) = -2 < 0 < 7 = f(2)$，且$f$连续。因此，@thm:intermediate-value在$[1, 2]$内有一个根。接下来，由$f(1.5) = 1.375 > 0$得$[1, 1.5]$，由$f(1.25) = -0.546875 < 0$得$[1.25, 1.5]$。
2. 我们需要$4/2^n \le 10^{-3}$，即$2^n \ge 4000$。由于$2^{11} = 2048$，而$2^{12} = 4096$，答案是$n = 12$。
3. 不对。定义域$[-1, 1] \setminus \{0\}$不是区间，且$1/x$在$[-1, 1]$上不连续；甚至在0处都没有定义。
:::

::: answer chk:int-roots-fixed-points
1. 除最高次项外的系数为$0, 4, -2$，所以$S = 6$，且$M = 12$。于是$p(12) = 1774 > 0$，且$p(-12) = -1778 < 0$。
2. 该映射把$[0, 1]$映到$[0, 1]$中，并且连续，因此@prop:fixed-point-interval适用。计算$g(x) = 1 - x^3 - x$：得$g(0.5) = 0.375 > 0$和$g(0.75) = -0.171875 < 0$，所以不动点位于$[0.5, 0.75]$。
3. 该映射并不把$[0, 1]$映到$[0, 1]$中：因为$f(1) = 2$。该命题给出的是充分条件；不满足这一条件的映射仍可能有不动点。
:::

::: answer chk:int-evt
1. $x^2$在$x \in (-1, 2]$上的取值位于$[0, 4]$内；最大值为4，在$x = 2$处取得；最小值为0，在$x = 0$处取得。这说明了，即使定理不适用，最大值和最小值也可能存在：此例中区间不是闭区间。
2. $f(x) = \min(1, |4x - 2|)$在$\tfrac12$处取得最小值0，在每个$x \ge \tfrac34$处取得最大值1。函数$f(x) = x$既没有最小值，也没有最大值。
3. 在步骤$f(x_{n_k}) \to f(c)$中，由@cor:cont-sequential即得此式。对于@fig:int-evt-failures(c)中的函数，点$x_n$趋近于$c = 1$，但$f(x_n) \to 1 \ne 0 = f(1)$。
:::

::: answer chk:int-uniform
1. 对$x, y \in [-1, 1]$，$|x^3 - y^3| = |x - y|\,|x^2 + xy + y^2| \le 3|x - y|$。所以$\delta = 0.03/3 = 0.01$可取。
2. 取$x_n = n + 1/n$和$y_n = n$。则$x_n - y_n \to 0$，且$x_n^3 - y_n^3 = 3n + 3/n + 1/n^3 \ge 3$。
3. 是的，由@thm:heine-cantor即可知道。也可直接验证：对$x, y \in [0.01, 1]$，$|1/x - 1/y| = |x - y|/(xy) \le 10^4 |x - y|$，所以取$\delta = 10^{-4}$对所有$\varepsilon = 1$都适用。
:::

::: answer chk:int-inverse
1. 对于$x < y$、$x^3 < y^3$和$x < y$，所以$f(x) < f(y)$。图像是一个区间由@cor:int-image-interval得出。它没有上界，因为$f(n) \ge n$，也没有下界，因为$f(-n) \le -n$，所以它是$\mathbb{R}$。反函数连续由@thm:continuous-inverse可知。
2. $f(1) = 2$ 和 $f(2) = 10$，所以 $f^{-1}(2) = 1$ 和 $f^{-1}(10) = 2$。
3. $f(x) = x$在$x < \tfrac12$时成立，$f(x) = x + 1$在$x \ge \tfrac12$时成立。它的像$[0, \tfrac12) \cup [\tfrac32, 2]$不是区间。
:::

## 练习题

::: solution exr:int-roots-intervals
1. $f(x) = x^3 + x - 1$满足$f(0) = -1$和$f(1) = 1$。于是$f(0.5) = -0.375$，$f(0.75) = 0.171875$，所以根位于$[0.5, 0.75]$。
2. $g(x) = x^4 - x - 1$满足$g(1) = -1$和$g(2) = 13$。
3. $h(x) = x^2 - \sqrt{x + 1}$在$[1, 2]$上由@thm:composition-continuous连续，且满足$h(1) = 1 - \sqrt2 < 0$和$h(2) = 4 - \sqrt3 > 0$。

每种情况中，@thm:intermediate-value给出了解。
:::

::: solution exr:int-bisection-steps
1. 我们需要$2^{-n} \le 10^{-6}$，也就是$2^n \ge 10^6$。由于$2^{19} = 524288$和$2^{20} = 1048576$，答案是20。对于$10^{-12}$，答案是40，因为$2^{39} \approx 5.5 \times 10^{11}$和$2^{40} \approx 1.1 \times 10^{12}$。
2. $1.5^2 = 2.25 < 3$给出$[1.5, 2]$；$1.75^2 = 3.0625 > 3$给出$[1.5, 1.75]$；$1.625^2 = 2.640625 < 3$给出$[1.625, 1.75]$；$1.6875^2 = 2.84765625 < 3$给出$[1.6875, 1.75]$。这些区间趋近于$\sqrt3 = 1.7320\dots$。
:::

::: solution exr:int-fixed-check
1. 对于$0 \le x \le 1$，函数值都在$[\tfrac14, \tfrac34]$内，因此该命题成立。方程$x^2/2 - x + \tfrac14 = 0$的根为$1 \pm 1/\sqrt2$，其中只有$1 - 1/\sqrt2 \approx 0.293$在$[0, 1]$内。
2. 命题成立。唯一的不动点是$\tfrac12$。
3. 命题不成立，因为$f(1) = \tfrac32$。没有不动点：$x^2 - x + \tfrac12 = (x - \tfrac12)^2 + \tfrac14 > 0$。
4. 命题成立。不动点是 0 和 1，它们是方程$\sqrt x = x$的解。
:::

::: solution exr:int-evt-which
1. 最大值 1 在 0 处取得，最小值$-1$在$-2$处取得。该定理适用。
2. 由$1 + x^2 \ge 2x$，函数值至多为$\tfrac12$，这是 1 处的函数值，即最大值。函数值至少为 0，这是 0 处的函数值，即最小值。最大值和最小值都存在，尽管区间无界。
3. 最小值 0 在 0、1 和 2 处取得。在 1 附近和 2 附近，函数值从下方趋近于 1，但始终不等于 1，所以没有最大值。函数在 1 处和 2 处不连续。
4. 最大值 1 在 1 处取得。函数值$1/x$为正且趋近于 0，所以没有最小值。该区间无界。
:::

::: solution exr:int-odd-degree-bound
除以 2，得$x^3 - 3.5x + 15$。于是$S = 0 + 3.5 + 15 = 18.5$和$M = 37$。由此得到$p(37) = 101077 > 0$和$p(-37) = -101017 < 0$。由$p(-3) = -3$和$p(-2) = 28$，有一个根在$(-3, -2)$内。对于$x^2 + 1$，该界限在$|x| \ge M$的两侧给出$x^2(1 + r(x)) > 0$，因为$(-M)^2 > 0$。符号没有变化。
:::

::: solution exr:int-onto-coincidence
由于$g$是满射，存在$s, t \in [0, 1]$满足$g(s) = 0$和$g(t) = 1$。令$h = f - g$，它是连续函数。则$h(s) = f(s) \ge 0$和$h(t) = f(t) - 1 \le 0$。在$s$和$t$之间的区间上应用@thm:intermediate-value，可得到$c$满足$h(c) = 0$。没有满射条件时不成立：$f(x) = 0$和$g(x) = \tfrac12$永不相等。
:::

::: solution exr:int-sqrt-uniform
1. 令$x \ge y \ge 0$。平方可得$\sqrt y + \sqrt{x - y} \ge \sqrt x$：左边的平方为$y + 2\sqrt{y(x - y)} + x - y \ge x$。所以$\sqrt x - \sqrt y \le \sqrt{x - y}$且$\sqrt x - \sqrt y \ge 0$。
2. 若$|x - y| < \varepsilon^2$，则$|\sqrt x - \sqrt y| \le \sqrt{|x - y|} < \varepsilon$。
3. 取$y = 0$和$x = 1/n^2$，则$|\sqrt x - \sqrt y| = 1/n$和$K|x - y| = K/n^2$。不等式$1/n \le K/n^2$对$n > K$不成立。
:::

::: solution exr:int-bisection-cubic
1. 我们需要$2^{-n} \le 10^{-10}$。由$2^{33} \approx 8.6 \times 10^9$和$2^{34} \approx 1.7 \times 10^{10}$，预测为 34 步，而`FindRoot`也报告 34。
2. 最后的区间是$[1.324717957235\dots, 1.324717957293\dots]$，长度为$2^{-34} \approx 5.8 \times 10^{-11}$。中点$1.3247179572645$与某个根的距离在$2^{-35} \approx 2.9 \times 10^{-11}$以内。该根是$1.3247179572447\dots$。
3. 对于$0 \le x < 1$，$x^3 \le x$，所以$f(x) \le -1$。对于$-1 \le x < 0$，$x^3 - x = |x|(1 - x^2) < 1$，因为两个因子都不超过 1，且不都等于 1。对于$x < -1$，$x^3 - x = x(x^2 - 1) < 0$。所以当$x < 1$时，$f(x) < 0$。对于$1 \le y < x$，$f(x) - f(y) = (x - y)(x^2 + xy + y^2 - 1) > 0$，因为$x^2 + xy + y^2 \ge 3$。所以$f$在$[1, \infty)$内至多有一个根，且在 1 以下没有根。
4. 两端之差至多为$10^{-17}$，但$[1, 2]$中两个不同的`float64`数至少相差$2^{-52}$。程序在两个相邻的数处停止，依据第二条停止规则。
:::

::: solution exr:int-uniform-sequences
1. 一致连续：$|x^3 - y^3| = |x - y|\,|x^2 + xy + y^2| \le 12|x - y|$在$[-2, 2]$上成立，因此取$\delta = \varepsilon/12$即可。
2. 不一致连续：$x_n = 1/n$和$y_n = 1/(n + 1)$给出$|f(x_n) - f(y_n)| = 2n + 1 \ge 3$。
3. 一致连续：由$\left|\dfrac{x}{1 + x} - \dfrac{y}{1 + y}\right| = \dfrac{|x - y|}{(1 + x)(1 + y)} \le |x - y|$可得$\delta = \varepsilon$。
4. 一致连续：差值为$\dfrac{|x - y|\,|x + y|}{(1 + x^2)(1 + y^2)}$，由$|x| \le \tfrac12(1 + x^2)$可得$|x + y| \le (1 + x^2)(1 + y^2)$。因此取$\delta = \varepsilon$即可。
:::

::: solution exr:int-images
1. $f(x) = \min(1, |4x - 1|)$在$(0, 1)$上连续，对$x \ge \tfrac12$有$f(\tfrac14) = 0$和$f(x) = 1$；函数值都在$[0, 1]$内，所以由@cor:int-image-interval，像集为$[0, 1]$。函数$4x(1 - x)$的函数值都在$(0, 1]$内，在$\tfrac12$处取值为 1，当$x$接近 0 时函数值接近 0；由@cor:int-image-interval，像集为$(0, 1]$。
2. $f(x) = \dfrac{2x - 1}{x(1 - x)}$在$(0, 1)$上连续。当$x \to 0^+$时，它趋近于$-\infty$；当$x \to 1^-$时，它趋近于$\infty$。所以像集是一个两侧都无界的区间，即$\mathbb{R}$。
3. 由@cor:int-image-closed，$[0, 1]$的像是闭有界区间$[m, M]$。$(0, 1)$和$\mathbb{R}$都不是这种形式。
:::

::: solution exr:int-uniform-pieces
1. 令$\varepsilon > 0$，并设$\delta_1$和$\delta_2$对$\varepsilon/2$在$[a, b]$上和$[b, c]$上成立。令$\delta = \min(\delta_1, \delta_2)$，并设$|x - y| < \delta$满足$x < y$。若两点位于同一段内，则该界限成立。若$x \le b \le y$，则$|x - b| < \delta$和$|b - y| < \delta$，所以$|f(x) - f(y)| \le |f(x) - f(b)| + |f(b) - f(y)| < \varepsilon$。
2. 由@thm:heine-cantor，$f$在$[0, 1]$上一致连续。第 1 部分的论证同样适用于$[0, 1]$和$[1, \infty)$。
3. $\sqrt x$在$[0, \infty)$上连续。在$[1, \infty)$上，$|\sqrt x - \sqrt y| = |x - y|/(\sqrt x + \sqrt y) \le \tfrac12|x - y|$，所以它在那里一致连续。第 2 部分给出结论。
:::

::: hint exr:int-injective-path
第 1 部分中，$f$的两个自变量是$I$中的点，因为$I$是区间，且它们的差为$(1 - t)(x' - x) + t(y' - y) > 0$。所以它们不同，由单射性得$g(t) \ne 0$。第 2 部分中，若$g(0)$和$g(1)$符号相反，则由@thm:intermediate-value可得$g$的一个零点。第 3 部分中，固定一对$x < x'$；则所有对的$f(y') - f(y)$符号相同。
:::

::: hint exr:int-exactly-twice
假设$f$每个值都恰好取两次。取$a < b$满足$f(a) = f(b) = y$。则在$(a, b)$上$f(x) \ne y$，所以$f - y$在那里符号不变；把$f$换成$-f$后假设仍成立，因此不妨设$f > y$。由@thm:extreme-value，$f$在$[a, b]$上取得最大值$M > y$。若$M$在$(a, b)$中被取两次，分别在$c_1 < c_2$，则略低于$M$的值会在$(a, c_1)$、$(c_1, c_2)$和$(c_2, b)$中被取到。若$M$在$[a, b]$中只被取一次，在$c$处，则它还在$[a, b]$之外的点$d$处被取到，设该点为$d > b$。那么略低于$M$的值会在$(a, c)$、$(c, b)$和$(b, d)$中被取到。两种情形都得到某个值被取三次。对于取三次的情形，可以构造锯齿形函数：它在每段$[k, k + 1]$上都是线性的，并在整数点处取适当的值。
:::

::: hint exr:int-periodic
$f$的每个值都是$[0, 1]$上的函数值，因为$f(x) = f(x - \lfloor x \rfloor)$成立。在$[0, 1]$上应用@thm:extreme-value。对于一致连续性，在$[0, 2]$上以步长$\delta \le 1$应用@thm:heine-cantor。若$|x - y| < \delta$，就把两个点同时平移同一个整数，使较小的点落在$[0, 1]$内；于是两点都在$[0, 2]$内。
:::

::: hint exr:int-monotone-ivp
由@prop:cont-monotone-one-sided，$f$在每个点$c$处都有单侧极限，且$f(c^-) \le f(c) \le f(c^+)$。若$f(c^-) < f(c^+)$，则$f$的任何函数值都不在开区间$(f(c^-), f(c))$和$(f(c), f(c^+))$内，但其中一个非空，且位于$f$的两个函数值之间。在$I$的端点处只用一侧。对于第 2 部分，$f^{-1}$递增，其像集是区间$I$。
:::

::: hint exr:int-uc-extension
第 1 部分，取$\delta$对应$\varepsilon$；由于$(x_n)$是柯西列，当$m, n$很大时，$|x_m - x_n| < \delta$。第 2 部分，把两个数列交替排列合并成一个数列；合并后的数列趋近于$a$，所以它的函数值收敛，两个极限相等。然后应用@thm:sequential-criterion。第 3 部分，一个方向是两端都用第 2 部分，另一个方向是在$[a, b]$上应用@thm:heine-cantor。函数$1/x$在$0^+$处没有有限极限。
:::

::: hint exr:int-universal-chord
第 1 部分，令$g(x) = f(x + \tfrac1n) - f(x)$在$[0, 1 - \tfrac1n]$上。和$g(0) + g(\tfrac1n) + \dots + g(\tfrac{n-1}{n})$逐步相消（ telescopes ）得$f(1) - f(0) = 0$。所以要么有一项为 0，要么有两项符号相反，由@thm:intermediate-value知它们之间有一个零点。第 2 部分，$\sin^2$的周期为$\pi$，所以$\sin^2(\pi(x + h)/h) = \sin^2(\pi x/h)$，且$f(x + h) - f(x) = -h \sin^2(\pi/h)$。它不等于 0，因为$1/h$不是整数。该结果归功于 Paul Lévy（保罗·莱维）[@levy1934]；另见[@boas1996]。
:::

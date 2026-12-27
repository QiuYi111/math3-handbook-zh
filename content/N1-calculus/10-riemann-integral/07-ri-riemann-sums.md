---
title: 黎曼和
---

下和与上和需要$f$在每一段上的下确界和上确界，而对大多数函数来说，这些很难算。计算机，或拿着数值表的人，会在每一段中改取$f$的一个值。这是黎曼自己在1854年提出的积分形式。

::: definition def:riemann-sum (黎曼和)
设$P = \{x_0, \dots, x_n\}$是$[a, b]$的一个分割。在每个小区间内取一点$t_k \in [x_{k-1}, x_k]$，这些点组成一组标记；$P$连同标记$t = (t_1, \dots, t_n)$称为**带标记的分割**。函数$f$关于这个带标记分割的**黎曼和**是
$$ S(f, P, t) = \sum_{k=1}^{n} f(t_k) \, \Delta x_k . $$
:::

因为对每个$k$都有$m_k \le f(t_k) \le M_k$，所以每个黎曼和都介于下和与上和之间：
$$ L(f, P) \le S(f, P, t) \le U(f, P) . $$ {#eq:ri-riemann-between}
对于增函数，以左端点为标记得到下和，以右端点为标记得到上和。一般说来，下和未必是黎曼和，因为下确界未必是函数值。@fig:ri-riemann-sum-tags展示了一个分割的四个黎曼和。

::: figure fig:ri-riemann-sum-tags {fig=n1-riemann-sum-tags width=1}
函数$f(x) = 0.6 + 1.2x - 0.35x^2$在$[0, 3]$上分成五等份。每个矩形的高度为$f(t_k)$，即标记点处的函数值，也就是图上的那个点。(a) 左端点，(b) 右端点，(c) 中点，(d) 标记点取在各段的$0.15$、$0.8$、$0.45$、$0.9$、$0.3$处。积分是$4.05$，四个和分别为$3.8520$、$4.1220$、$4.0815$和$3.9950$。
:::

这四个和互不相等，但都在积分$4.05$的$0.2$以内，积分值由第11章算出。其中中点和的误差最小，为$0.0315$。对于$[0, 1]$上的$x^2$，分成$n$等份时，中点和为
$$ \frac1n \sum_{k=1}^{n} \Big( \frac{k - \tfrac12}{n} \Big)^2 = \frac13 - \frac{1}{12 n^2} , $$
对于$n \le 40$，Go程序的测试会检查这一点。中点和的误差按$1/n^2$的规律减小，而上下和的误差按$1/n$的规律减小。第13章会解释这两者的差别。

要说“当各段变小时，黎曼和趋于积分”，我们需要一个衡量各段有多小的量。

::: definition def:mesh (网格)
分割$P$的**网格大小**（或称细度）是指它最宽那一小段的宽度：
$$ \operatorname{mesh}(P) = \max \{ \Delta x_k : k = 1, \dots, n \} . $$
:::

细分后的分割，网格大小不会变大。把区间分成$n$等份的分割，网格大小为$(b - a)/n$。要求网格小比只要求某一次分割的间隔小更严格：它要求无论各段在哪里，每一段都必须很短。

::: theorem thm:riemann-sums-converge (黎曼和收敛于积分)
设$f$在$[a, b]$上有界，且$I$为一个实数。下列条件等价。

1. 函数$f$在$[a, b]$上可积，并且$\int_a^b f = I$。
2. 对每个$\varepsilon > 0$，都存在一个$\delta > 0$，使得对每个满足$\operatorname{mesh}(P) < \delta$的分割$P$以及每一种标记$t$，都有$|S(f, P, t) - I| < \varepsilon$。
:::

::: proof
首先，1 推出 2。设$\varepsilon > 0$。由@thm:riemann-criterion可知，存在一个分割$P_0 = \{y_0, \dots, y_N\}$，满足$U(f, P_0) - L(f, P_0) < \varepsilon/2$。设$B > 0$是一个数，使得在$[a, b]$上有$|f(x)| \le B$，并令
$$ \delta = \frac{\varepsilon}{8NB} . $$
设$P$是一个满足$\operatorname{mesh}(P) < \delta$的分割，设$P' = P \cup P_0$。我们来比较$U(f, P)$与$U(f, P')$。$P$中一段内部不含$P_0$的点（端点不计），它也是$P'$的一段，并且在两个和里给出相同的项。$P$中一段内部含有$P_0$的点，它在$P'$中被切成更小的几段。它在$U(f, P)$中的项$M_k \Delta x_k$与它在$U(f, P')$中小段的各项之和都落在$[-B \Delta x_k, B \Delta x_k]$内，所以两者之差至多为$2B \Delta x_k < 2B\delta$。只有$P_0$的$N - 1$个内点$y_1, \dots, y_{N-1}$可能落进$P$的某一段，而每个内点至多落在一段里，所以$P$中至多有$N - 1$段被切开。因此
$$ U(f, P) < U(f, P') + 2NB\delta \le U(f, P_0) + 2NB\delta , $$
第二步用到@lem:ri-refinement。同样地，由$L(f, P) > L(f, P_0) - 2NB\delta$。两式相减：
$$ U(f, P) - L(f, P) < U(f, P_0) - L(f, P_0) + 4NB\delta < \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = \varepsilon . $$
由@prop:ri-lower-le-upper和@eq:ri-riemann-between，$I$与$S(f, P, t)$都位于$[L(f, P), U(f, P)]$中，所以$|S(f, P, t) - I| < \varepsilon$。

接下来，2 推出 1。设$\varepsilon > 0$，取 2 中的$\delta$，并固定一个分割$P$，满足$\operatorname{mesh}(P) < \delta$。在每一段上，$M_k - \varepsilon/(b - a)$不是函数值的上界，所以存在一个标记$t_k$，使得$f(t_k) > M_k - \varepsilon/(b - a)$（@prop:reals-sup-approx）。取这些标记，则
$$ S(f, P, t) > \sum_{k=1}^{n} \Big( M_k - \frac{\varepsilon}{b - a} \Big) \Delta x_k = U(f, P) - \varepsilon , $$
所以$U(f, P) < S(f, P, t) + \varepsilon < I + 2\varepsilon$。把标记取在接近下确界处，同样可得$L(f, P) > I - 2\varepsilon$。于是$U(f, P) - L(f, P) < 4\varepsilon$，由@thm:riemann-criterion知$f$可积。对每个$\varepsilon > 0$，它的积分都落在$[L(f, P), U(f, P)] \subseteq (I - 2\varepsilon, I + 2\varepsilon)$中，所以它就是$I$。
:::

::: lean thm:riemann-sums-converge
:::

该定理说明，达布定义（通过下和与上和）与黎曼定义（通过带标记的和且网格足够小）给出相同的可积函数及相同的积分值。前者对证明更方便，后者对计算更实用。以序列形式表示如下。

::: corollary cor:ri-riemann-sequence (黎曼和的极限)
设$f$在$[a, b]$上可积，设$(P_n, t^{(n)})$为带有标签的划分，且$\operatorname{mesh}(P_n) \to 0$。则$S(f, P_n, t^{(n)}) \to \int_a^b f$。特别地，当划分等分且以右端点为标签时，
$$ \lim_{n \to \infty} \frac{b - a}{n} \sum_{k=1}^{n} f\Big( a + k \, \frac{b - a}{n} \Big) = \int_a^b f . $$
:::

::: proof
设$\varepsilon > 0$，取@thm:riemann-sums-converge中的$\delta$。因为$\operatorname{mesh}(P_n) \to 0$，存在一个$N$，使得当$n \ge N$时$\operatorname{mesh}(P_n) < \delta$，从而$|S(f, P_n, t^{(n)}) - \int f| < \varepsilon$。
:::

这个推论把某些和的极限变成了积分。窍门是把和看作黎曼和。

::: example ex:ri-limit-of-sum (把极限看成积分)
求 $\lim_{n \to \infty} \sum_{k=1}^{n} \frac{k^2}{n^3}$。将该项写成 $\frac1n \big( \frac kn \big)^2$。这是函数 $x^2$ 在区间 $[0, 1]$ 上，分成 $n$ 等份且以右端点为标记的黎曼和，因此极限是 $\int_0^1 x^2 \, dx = \tfrac13$。

同样地，
$$ \frac{1}{n + 1} + \frac{1}{n + 2} + \dots + \frac{1}{2n} = \frac1n \sum_{k=1}^{n} \frac{1}{1 + k/n} \to \int_0^1 \frac{dx}{1 + x} = \int_1^2 \frac{dt}{t} . $$
函数$1/(1 + x)$是连续的，因此极限存在。第11章说明这个积分是$\ln 2 \approx 0.693$；第16章研究函数$\ln$。
:::

::: pitfall pit:ri-one-sequence
黎曼和沿着某个固定的分割序列（标记方式也固定）收敛，并不能说明函数可积。对@sec:ri-not-integrable中的狄利克雷函数，用等分区间并以右端点为标记时，所有标记都是有理数，每个和都等于 1，所以和收敛。换用其他标记会得到不同的极限。@thm:riemann-sums-converge的第 2 部分则要求网格很小的所有分割和所有标记方式。
:::

::: check chk:ri-riemann-sums
1. 计算$f(x) = x^2$关于$P = \{0, \tfrac12, 1, 2\}$的黎曼和，区间为$[0, 2]$，标记取各段中点。
2. 分割$\{0, 0.1, 0.5, 0.6, 1\}$的网格大小是多少？给出一个网格大小为$0.2$的细分分割。
3. 将$\lim_{n \to \infty} \sum_{k=1}^{n} \frac{n + k}{n^2}$写成积分并计算它。
:::

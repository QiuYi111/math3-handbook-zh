---
title: 练习
---

::: exercise exr:ri-sums-by-hand {level=1}
1. 设$f(x) = 2x + 1$在$[0, 2]$上，且$P = \{0, \tfrac12, 1, 2\}$。计算$L(f, P)$和$U(f, P)$。
2. 将点$\tfrac14$加入划分$P$，再计算这两个和。哪个和变了？变化了多少？
3. 设$f(x) = x^2$在$[-1, 1]$上，且$P = \{-1, -\tfrac12, 0, \tfrac12, 1\}$。计算$L(f, P)$和$U(f, P)$。
:::

::: exercise exr:ri-integral-x {level=1}
使用等分的划分以及@cor:ri-sequence-of-partitions。

1. 证明 $\int_0^b x \, dx = b^2/2$ 和 $\int_0^b x^2 \, dx = b^3/3$ 对于 $b > 0$ 成立。
2. 证明 $\int_{-c}^0 x \, dx = -c^2/2$ 和 $\int_{-c}^0 x^2 \, dx = c^3/3$ 对于 $c > 0$ 成立。
3. 由@eq:ri-additivity-any-order可得，对所有实数$a$和$b$，
$$ \int_a^b x \, dx = \frac{b^2 - a^2}{2} , \qquad \int_a^b x^2 \, dx = \frac{b^3 - a^3}{3} . $$
:::

::: exercise exr:ri-bounds {level=1}
1. 证明$1 \le \int_0^1 \sqrt{1 + x^3} \, dx \le \sqrt2$。然后利用划分$\{0, \tfrac12, 1\}$找出一个更短的区间，使积分在这个区间内。
2. 证明$\tfrac16 \le \int_0^1 \frac{x^2}{1 + x} \, dx \le \tfrac13$。
:::

::: exercise exr:ri-mean-values {level=1}
使用@exr:ri-integral-x。作出该函数后，求平均值$\mu$以及所有点$c$，其中该函数依据@prop:mean-value-integral。

1. 函数$f(x) = x^2$在$[0, 3]$上；
2. 函数$f(x) = 2x + 1$在$[0, 2]$上；
3. 函数$f(x) = x^2$在$[-1, 2]$上。
:::

::: exercise exr:ri-change-one-point {level=2}
设$f$在$[a, b]$上可积，且$g$只在$[a, b]$的有限个点上与$f$不同。证明$g$可积，且$\int_a^b g = \int_a^b f$。先从函数$h = g - f$入手，它除有限个点外都为0。
:::

::: exercise exr:ri-step-functions {level=2}
函数 $s$ 在 $[a, b]$ 上称为阶梯函数，如果存在 $[a, b]$ 的一个分划 $\{x_0, \dots, x_n\}$ 和数 $c_1, \dots, c_n$，使得对开区间段 $(x_{k-1}, x_k)$ 中的每个 $x$，都有 $s(x) = c_k$。它在点 $x_k$ 处的值可以任意取。证明 $s$ 可积，并且
$$ \int_a^b s = \sum_{k=1}^{n} c_k \, (x_k - x_{k-1}) . $$
:::

::: exercise exr:ri-abs-integral {level=2}
设$f$在$[a, b]$上可积。

1. 证明 $\big| \int_a^b f \big| \le \int_a^b |f|$。
2. 若对所有$x$都有$|f(x)| \le B$，推出$\big| \int_a^b f \big| \le B(b - a)$。
3. 设$D$为狄利克雷函数。证明$|2D - 1|$在$[0, 1]$上可积，但$2D - 1$不可积。
:::

::: exercise exr:ri-odd-even {level=2}
设$f$在$[-c, c]$上可积，且$c > 0$。

1. 如果$f$是奇函数，即对所有$x$都有$f(-x) = -f(x)$，证明$\int_{-c}^{c} f = 0$。利用带标记划分的镜像以及@cor:ri-riemann-sequence。
2. 如果$f$是偶函数，即$f(-x) = f(x)$，证明$\int_{-c}^{c} f = 2\int_0^c f$。
3. 计算$\int_{-2}^{2} (x^5 - 3x^3 + x^2) \, dx$，不必求$x^5$或$x^3$的原函数。
:::

::: exercise exr:ri-sums-compute {level=2 compute=true}
设$f(x) = x^3$在$[0, 1]$上。

1. 运行@sec:ri-definition的 Go 程序，或使用精确分数进行计算，求出$n = 10$、$100$和$1000$等分时的下和与上和。
2. 证明$L_n = (n - 1)^2/(4n^2)$和$U_n = (n + 1)^2/(4n^2)$。使用$1^3 + 2^3 + \dots + m^3 = \big( m(m + 1)/2 \big)^2$。
3. 推导出$\int_0^1 x^3 \, dx = \tfrac14$，并找出满足$U_n - L_n < 10^{-6}$的最小$n$。
4. 计算同一$n$的中点和，并猜测其误差公式。用$\sum_{k=1}^{n} (k - \tfrac12)^3 = n^2(2n^2 - 1)/8$证明它。
:::

::: exercise exr:ri-positive {level=2}
1. 设$f$在$[a, b]$上连续，且$f \ge 0$、$\int_a^b f = 0$。证明对所有$x$有$f(x) = 0$。
2. 给出一个在$[0, 1]$上可积的$f \ge 0$，满足$\int_0^1 f = 0$，且不是零函数。
3. 设$f$在$[a, b]$上连续，对定义在$[a, b]$上的每一个连续函数$g$，都有$\int_a^b f g = 0$。证明$f = 0$。
:::

::: exercise exr:ri-limits-of-sums {level=2}
将每个极限写成以@cor:ri-riemann-sequence表示的积分，并用@exr:ri-integral-x计算它。

1. $\displaystyle \lim_{n \to \infty} \sum_{k=1}^{n} \frac{k}{n^2}$.
2. $\displaystyle \lim_{n \to \infty} \sum_{k=1}^{n} \frac{(n + k)^2}{n^3}$.
3. $\displaystyle \lim_{n \to \infty} \sum_{k=1}^{n} \frac{k(n - k)}{n^3}$.
:::

::: exercise exr:ri-product {level=3}
设$f$和$g$在$[a, b]$上可积。证明乘积$fg$可积。利用@lem:ri-oscillation，并取界$B$使$|f|, |g| \le B$。
:::

::: exercise exr:ri-thomae {level=3}
设$T$为在$[0, 1]$上的托马斯函数：当$x = p/q$以最简形式表示为$q \ge 1$时，函数值为$T(x) = 1/q$；当$x$为无理数时，函数值为$T(x) = 0$。证明$T$在$[0, 1]$上可积，且积分值为$\int_0^1 T = 0$。
:::

::: exercise exr:ri-finitely-many-discontinuities {level=3}
设$f$在$[a, b]$上有界，且除有限个点外，在$[a, b]$的所有点处连续。证明$f$在$[a, b]$上可积。先从只有一个不连续点、且位于端点$a$的情形开始。
:::

::: exercise exr:ri-darboux-mesh {level=3}
设$f$在$[a, b]$上有界。

1. 证明：对每个$\varepsilon > 0$，存在$\delta > 0$，满足$U(f, P) < U(f) + \varepsilon$，且对每个满足$\operatorname{mesh}(P) < \delta$的划分$P$，都有$L(f, P) > L(f) - \varepsilon$。这就是达布定理。
2. 推导出$f$可积当且仅当$U(f, P_n) - L(f, P_n) \to 0$成立，其中$P_n$是分成$n$等份的划分。
:::

::: exercise exr:ri-cauchy-schwarz {level=3}
设$f$和$g$在$[a, b]$上可积。

1. 证明柯西-施瓦茨不等式：
$$ \Big( \int_a^b f g \Big)^2 \le \int_a^b f^2 \cdot \int_a^b g^2 . $$
2. 推导出 $\big( \int_0^1 f \big)^2 \le \int_0^1 f^2$ 对于在 $[0, 1]$ 上的每个可积函数 $f$ 成立。
:::

::: exercise exr:ri-lebesgue-criterion {level=4 source=lebesgue1902}
证明勒贝格准则（@rem:ri-lebesgue）：定义在$[a, b]$上的有界函数$f$可积当且仅当其不连续点集的测度为零。按照以下步骤进行。

1. $f$在$x$处的振荡是$\omega(x) = \lim_{\delta \to 0^+} \sup \{ |f(y) - f(z)| : y, z \in [a, b], |y - x| < \delta, |z - x| < \delta \}$。证明极限存在，且$f$在$x$处连续当且仅当$\omega(x) = 0$。
2. 对$\varepsilon > 0$，令$D_\varepsilon = \{ x : \omega(x) \ge \varepsilon \}$。证明不连续点集是集合$D_{1/m}$的并集，并证明可数个测度为零的集合之并的测度为零。
3. 假设$f$可积。证明：划分$P$中内部与$D_{1/m}$相交的各段，总长度至多为$m \, (U(f, P) - L(f, P))$；并推出$D_{1/m}$的测度为零。
4. 假设不连续点集的测度为零。证明$D_\varepsilon$是闭集，并且测度为零的有界闭集能被有限个开区间覆盖，这些区间的总长度小于任意给定的$\eta > 0$。使用@thm:bolzano-weierstrass。
5. 构造一个划分，使它的各段要么落在这有限个区间内，要么振幅小于$2\varepsilon$；再用@thm:riemann-criterion得出结论。
:::

## 讨论

- 在学校里，$f$的积分是“原函数的改变量”。和同伴讨论：本章的定义补充了什么？再举一个可积、但用学校的规则求不出积分的函数。
- 给朋友解释，并借助@fig:ri-refinement说明：为什么在划分中增加一个新点只会使上和变小，以及为什么这使每个下和都小于每个上和。
- 达布的定义用下确界和上确界，黎曼的定义用标记点处的函数值。讨论：哪一种定义对证明更方便，哪一种对计算机更容易；@thm:riemann-sums-converge对怎样选择又说明了什么。
- 一个具有无穷多个间断点的函数可以是可积的，但狄利克雷函数不可积。讨论@rem:ri-lebesgue中什么因素造成了这种差异，并探讨集合的大小是否能用区间来衡量。
- 小项目：编写一个程序，计算函数$\sqrt{x}$在$[0, 1]$上分成$n$等份的黎曼和，标记点分别取左端点、右端点和中点，对$n = 10, 100, 1000, 10000$进行计算。积分值是$\tfrac23$，如第11章所示。在对数坐标上画出每种和的误差与$n$的关系图，并把各条曲线的斜率与$x^2$的比较。

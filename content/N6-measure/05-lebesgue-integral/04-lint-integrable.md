---
title: 可积函数
---

有正有负的函数，图像在坐标轴上方和下方都有面积。积分应当等于上方面积减下方面积。在@fig:lint-parts中，函数$f$被分成轴上和轴下的两部分，并各自画成非负函数。由@sec:lint-nonnegative，每一部分的积分都存在，然后相减。

::: figure fig:lint-parts {fig=n6-lint-parts width=0.95}
左：$f(x) = \cos x + 0.4$在$[0, 2\pi]$上。中：它的正部$f^+ = \max(f, 0)$。右：它的负部$f^- = \max(-f, 0)$，画在轴上方。则$f = f^+ - f^-$且$|f| = f^+ + f^-$。
:::

## 定义

对于一个可测的$f : X \to \overline{\mathbb{R}}$，$f$的**正部**是$f^+ = \max(f, 0)$，**负部**是$f^- = \max(-f, 0)$。二者都至少为$0$，且它们可测，因为$\{f^+ > t\}$在$t \ge 0$时为$\{f > t\}$，在$t < 0$时为$X$，并且$f^- = (-f)^+$，且在每一点上其中一个是$0$。因此
$$ f = f^+ - f^- , \qquad |f| = f^+ + f^- . $$

::: definition def:lint-integrable (可积函数)
可测的$f : X \to \overline{\mathbb{R}}$是$(X, \mathcal{A}, \mu)$上的**可积函数**，如果$\int |f| \, d\mu < \infty$。
:::

::: definition def:lint-integral (可积函数的积分)
可积的$f$的积分是
$$ \int f \, d\mu = \int f^+ \, d\mu - \int f^- \, d\mu . $$
:::

两项都不超过$\int |f| \, d\mu < \infty$由@thm:lint-additive得出，因此其差有意义。对于$f \ge 0$，有$f^- = 0$，积分就是@def:lint-nonnegative的积分。在$\mathbb{N}$上使用计数测度时，$a$可积当且仅当$\sum |a_n| < \infty$，此时$\int a = \sum a_n^+ - \sum a_n^- = \sum a_n$成立。因此，可积序列就是绝对收敛级数。序列$a_n = (-1)^n / n^2$可积。序列$a_n = (-1)^{n+1} / n$不可积，尽管其级数收敛于$\log 2$：其正负两部分的积分都为$\infty$，而积分对$\infty - \infty$没有意义。

## 可加性

::: theorem thm:lint-linear (可加性与单调性)
设$f$和$g$可积，且取实值，并设$a, b \in \mathbb{R}$。则$af + bg$可积，且
$$ \int (af + bg) \, d\mu = a \int f \, d\mu + b \int g \, d\mu . $$
如果$f \le g$，那么$\int f \, d\mu \le \int g \, d\mu$。另外，$\big| \int f \, d\mu \big| \le \int |f| \, d\mu$。
:::

::: proof
由$|af + bg| \le |a| |f| + |b| |g|$、@thm:lint-additive及常数的性质，可知$af + bg$可积。对于$a \ge 0$，有$(af)^\pm = a f^\pm$和$(-f)^\pm = f^\mp$。所以对所有实数$a$，$\int af = a \int f$都成立。对于和的情形，令$h = f + g$。则$h^+ - h^- = f^+ - f^- + g^+ - g^-$，所以
$$ h^+ + f^- + g^- = h^- + f^+ + g^+ . $$
两边都是积分有限的非负函数之和。@thm:lint-additive在两边给出相同的数值，移项后得到$\int h = \int f + \int g$。若$f \le g$，则$\int g - \int f = \int (g - f) \ge 0$。最后，$-|f| \le f \le |f|$给出$-\int |f| \le \int f \le \int |f|$。
:::

该定理要求取实值，因为在一个点上如果$f = \infty$且$g = -\infty$，$f + g$就没有意义。接下来的结果表明，这样的点构成零测集，所以没有影响。

## 马尔可夫不等式

非负函数如果积分很小，就不能在很大的集合上取很大的值。@fig:lint-markov说明了原因：高度为$t$、底为集合$\{f \ge t\}$的矩形位于$f$的图像下方。

::: figure fig:lint-markov {fig=n6-lint-markov width=0.7}
函数$f(x) = x^2$定义在$[0, 2]$上，高度为$t = 1$。集合$\{f \ge 1\}$是$[1, 2]$，阴影矩形$t \cdot m\{f \ge t\} = 1$位于图像下方。因此它至多为$\int_0^2 x^2 \, dx = \frac83$。
:::

::: proposition prop:lint-markov (马尔可夫不等式)
设$f$可测且$t > 0$。则
$$ \mu\{|f| \ge t\} \le \frac1t \int |f| \, d\mu . $$
:::

::: proof
简单函数$t \mathbf{1}_{\{|f| \ge t\}}$至多为$|f|$，所以它的积分$t \, \mu\{|f| \ge t\}$至多为$\int |f| \, d\mu$。
:::

这是测度情形的**马尔可夫不等式**。概率的情形就是 P1 中的不等式，而 N3 对阶梯函数使用了相同的上界（@eq:leb-chebyshev）。

::: proposition prop:lint-finite-ae (可积函数几乎处处为有限值)
如果$f$可积，则$\mu\{|f| = \infty\} = 0$。
:::

::: proof
对每个$n$，有$\{|f| = \infty\} \subseteq \{|f| \ge n\}$，所以由@prop:lint-markov，它的测度至多为$\frac1n \int |f| \, d\mu$。令$n \to \infty$。
:::

## 零测集不计入

::: proposition prop:lint-zero-ae (积分为零)
1. 设$f \ge 0$可测。则$\int f \, d\mu = 0$当且仅当$f = 0$几乎处处成立。
2. 设$f$和$g$可测，且$f = g$几乎处处成立。若$f, g \ge 0$，则$\int f \, d\mu = \int g \, d\mu$。若$f$可积，则$g$可积且$\int g \, d\mu = \int f \, d\mu$。
:::

::: proof
1. 若$\int f = 0$，则对每个$n$，由@prop:lint-markov可知$\mu\{f \ge 1/n\} \le n \int f = 0$，且$\{f > 0\}$是这些集合的并集。反之，设$\mu\{f > 0\} = 0$，并设$0 \le \varphi \le f$为简单函数。每个非零值$\varphi$都在$\{f > 0\}$的一个子集上取到，所以$\int \varphi = 0$。因此$\int f = 0$。

2. 设$N$为零测集，且在$N$外$f = g$成立。先设$f, g \ge 0$。则$f = f \mathbf{1}_{N^c} + f \mathbf{1}_N$，且$f \mathbf{1}_N = 0$在$N$外成立，所以由第1条，其积分为$0$。由@thm:lint-additive可知，$\int f = \int f \mathbf{1}_{N^c} = \int g \mathbf{1}_{N^c} = \int g$。一般地，$f^\pm = g^\pm$在$N$外成立。所以$\int |g| = \int |f| < \infty$，再对这两部分应用第一种情形。
:::

因此，我们可以在零测集上改变可积函数的值，或在那里不定义它，积分都不变。由@prop:lint-finite-ae，每个可积函数都几乎处处等于一个实值函数，而@thm:lint-linear适用于这些函数。特别地，$\int |f| \, d\mu = 0$当且仅当$f = 0$几乎处处成立。第八章把它变成空间$L^1$，其中的元素是几乎处处相等的函数类。

::: check chk:lint-integrable
1. 求$f(x) = x^3 - x$在$[-2, 2]$上的$f^+$和$f^-$。
2. $f(x) = 1/x$在$[1, \infty)$上关于勒贝格测度可积吗？$1/x^2$呢？
3. 设 $\int |f| \, dm = 5$。给出 $m\{|f| \ge 10\}$ 的上界。
:::

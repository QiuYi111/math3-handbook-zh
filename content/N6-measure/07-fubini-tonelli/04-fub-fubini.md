---
title: 菲比尼定理
---

对于有正有负的函数，我们把它拆成$f = f^+ - f^-$，并对每一部分用Tonelli定理。当两部分积分都有限时，也就是$f$可积时，这可行。

::: theorem thm:fub-fubini (菲比尼定理)
设$\mu$和$\nu$为σ-有限的，且$f$在$X \times Y$上关于$\mu \otimes \nu$可积。则：

1. 对几乎每一个$x$，$f_x$是$\nu$-可积的，对几乎每一个$y$，$f^y$是$\mu$-可积的；
2. 函数$x \mapsto \int_Y f_x \, d\nu$和$y \mapsto \int_X f^y \, d\mu$几乎处处有定义，是可积的；
3. 三个积分一致：
$$ \int_{X \times Y} f \, d(\mu \otimes \nu) = \int_X \Big( \int_Y f(x, y) \, d\nu(y) \Big) d\mu(x) = \int_Y \Big( \int_X f(x, y) \, d\mu(x) \Big) d\nu(y) . $$ {#eq:fub-fubini}
:::

::: proof
由@thm:fub-tonelli对$|f|$得$\int_X \big(\int_Y |f_x| \, d\nu\big) d\mu = \int |f| < \infty$。所以除零测集$N$（@prop:lint-finite-ae）外，对$x$内积分都是有限的。又由@thm:fub-tonelli可知$N = \{x : \int |f_x| \, d\nu = \infty\}$可测。对于$x \notin N$，令
$$ g(x) = \int_Y f_x^+ \, d\nu - \int_Y f_x^- \, d\nu , $$
并在$N$上令$g = 0$。对$f^+$和$f^-$应用 Tonelli 定理可知，两项都可测且积分有限。因此$g$可积，且$\int_X g \, d\mu = \int f^+ - \int f^- = \int f$。另一种顺序也一样。
:::

使用这两个定理的常规方法是两步检验。

1. 将 Tonelli 定理应用于 $|f|$，采用更简便的顺序，证明 $\int\!\!\int |f| < \infty$。
2. 于是 Fubini 定理允许对$f$采用任意顺序。

第一步无需猜测：托内利定理给出了$\int |f|$的真实值，无论是否有限。

::: example ex:fub-null-sections
第1部分中的“几乎处处”是必要的。在$[0, 1] \times (0, 1]$上，当$x$为有理数时令$f(x, y) = \frac{1}{y}$，否则令$f(x, y) = 0$。集合$\mathbb{Q} \times (0, 1]$的测度为$0$，所以$f = 0$几乎处处成立，且$\int f = 0$。对于有理数$x$，截面$f_x(y) = \frac1y$不可积。对于其他$x$，截面为$0$。因此对几乎每个$x$，内积分都是$0$，且@eq:fub-fubini成立。
:::

N2 证明了矩形区域上黎曼积分的 Fubini 定理（@thm:fubini-box）。那里，$f$和每个截面$f_x$都必须是黎曼可积的。这里只需对$f$加一个条件，而且这个条件是自然的。这就给出了完整的 Fubini 定理和 Tonelli 定理，正如@rem:mult-lebesgue所承诺的。

## 完备测度

$\mathbb{R}^2$上的勒贝格测度定义的集合比$\mathcal{L} \otimes \mathcal{L}$（@sec:fub-product-measure）更多。这些定理对它仍成立，只是多了一个“几乎处处”。

::: theorem thm:fub-complete (完备测度的 Fubini 定理和 Tonelli 定理)
设$\mu$和$\nu$完备且 σ-有限，$\lambda$是$\mu \otimes \nu$的完备化。设$f$是$\lambda$-可测的，且$f \ge 0$或$\lambda$-可积。那么对几乎每个$x$，截面$f_x$是$\nu$-可测的；对几乎每个$y$，截面$f^y$是$\mu$-可测的。若$f$是$\lambda$-可积的，则对几乎每个$x$，$f_x$是$\nu$-可积的；对几乎每个$y$，$f^y$是$\mu$-可积的。内积分在定义处可测，且把$\mu \otimes \nu$换成$\lambda$后，@eq:fub-tonelli或@eq:fub-fubini成立。
:::

@exr:fub-complete-proof给出了证明。思路是：一个$\lambda$-可测的$f$在一个$\lambda$-零测集之外等于一个$\mathcal{A} \otimes \mathcal{B}$-可测的$g$，而且零测集的截面对几乎每个$x$都是零测的。取$\mu = \nu = m$，该定理就覆盖了$\mathbb{R}^2$上所有$\ge 0$或可积的勒贝格可测函数。

::: check chk:fub-fubini
1. 设$(0, \infty)^2$上$f(x, y) = (x - y) e^{-x - y}$。证明$f$可积，并求$\int f$，使其满足@eq:fub-fubini。
2. 在证明@thm:fub-fubini时，为什么不能对每一个$x$都定义$g(x) = \int f_x \, d\nu$？
3. 设$f$在$\mathbb{R}$上可积，$g$在$\mathbb{R}$上可积。证明$h(x, y) = f(x) g(y)$在$\mathbb{R}^2$上可积，且$\int h = \int f \int g$。
:::

---
title: 泰勒级数
---

由@eq:ps-coefficient可知，函数在中心点处的和的导数决定了一个幂级数。反过来：从一个光滑的$f$出发，构造系数为$f^{(n)}(a)/n!$的级数。其部分和是第九章中的泰勒多项式（@def:taylor-polynomial）。该级数是否收敛？其和是否为$f$？

::: definition def:taylor-series (泰勒级数)
设$f$在包含$a$的一个开区间内各阶导数都存在。函数$f$在$a$处的**泰勒级数**是幂级数
$$ \sum_{n=0}^\infty \frac{f^{(n)}(a)}{n!} (x - a)^n . $$
它的部分和为$n$是函数$f$在$a$处的泰勒多项式$T_n(x)$。
:::

::: definition def:analytic-at (解析函数)
一个函数$f$在$a$处是**解析**的，当且仅存在一个$\delta > 0$以及系数$c_n$，使得
$$ f(x) = \sum_{n=0}^\infty c_n (x - a)^n \qquad\text{for all } x \text{ with } |x - a| < \delta . $$
它在开区间$I$上是解析的，当且仅当它在$I$中的每一点都是解析的。
:::

若$f$在$a$处解析，则由@cor:ps-smooth，将中心移至$a$，定义中的级数即为$f$在$a$处的泰勒级数。因此，$f$在$a$处解析当且仅当它在$a$处的泰勒级数在$a$附近的某个区间上收敛至$f$。

::: example ex:ps-taylor-examples (解析函数)
1. 多项式在每一点上都是解析的：它在$a$处的泰勒级数仅有限项，其和为该多项式（@exr:ps-recenter中给出了所有幂级数的证明）。
2. $f(x) = 1/x$在$a = 1$处。由$f^{(n)}(x) = (-1)^n n!/x^{n+1}$得$f^{(n)}(1)/n! = (-1)^n$，因此泰勒级数为$\sum (-1)^n (x - 1)^n$。关于$1 - x$它是几何级数，当$|x - 1| < 1$时，其和为$1/(1 + (x - 1)) = 1/x$。所以$f$在 1 处解析，级数恰好收在$(0, 2)$上，但到点 0 为止：在 0 处$f$没有定义。
:::

下一个定理回答了第二个问题，并给出了余项的上界。

::: theorem thm:taylor-series-converges (泰勒级数的收敛性)
设$f$在$I = (a - r, a + r)$上有各阶导数，且存在常数$M$和$K$，使得
$$ |f^{(n)}(x)| \le M K^n \qquad\text{for all } n \ge 0 \text{ and all } x \in I . $$
则$f$在$a$处的泰勒级数对每一个$x \in I$都收敛于$f(x)$。
:::

::: proof
取$x \in I$。由带拉格朗日余项的泰勒定理（@thm:taylor-lagrange），在$a$与$x$之间存在$\xi$，所以$\xi \in I$，其中
$$ f(x) - T_n(x) = \frac{f^{(n+1)}(\xi)}{(n + 1)!} (x - a)^{n+1} . $$
因此$|f(x) - T_n(x)| \le M \, b^{n+1}/(n + 1)!$，且$b = K|x - a|$。对每个$b \ge 0$，级数$\sum b^n/n!$由@thm:ratio-test收敛，因为比值$b/(n + 1)$趋于 0（若$b = 0$，则无需证明）。由@prop:ser-terms-to-zero知其各项趋于 0，因此$T_n(x) \to f(x)$。
:::

::: lean thm:taylor-series-converges
:::

::: example ex:ps-exp-sin-cos (指数、正弦和余弦)
由第 16 章的函数：$\exp$的各阶导数都是$\exp$，在$(-r, r)$上它们都不超过$e^r$，所以取$M = e^r$和$K = 1$即可。$\sin$和$\cos$的导数分别是$\pm \sin$和$\pm \cos$，在每个区间上都不超过$M = 1$（取$K = 1$）。因此对所有实数$x$，
$$ e^x = \sum_{n=0}^\infty \frac{x^n}{n!} , \qquad \sin x = \sum_{n=0}^\infty \frac{(-1)^n x^{2n+1}}{(2n + 1)!} , \qquad \cos x = \sum_{n=0}^\infty \frac{(-1)^n x^{2n}}{(2n)!} . $$
第16章则反过来，通过这些级数来定义三个函数。
:::

这个假设并非必要：函数$1/(1 - x)$在 0 附近导数$n!/(1 - x)^{n+1}$无界（$M K^n$），但它在 0 处是解析的。下一个例子是一个光滑函数，其泰勒级数处处收敛，却不收敛到该函数。

::: example ex:ps-flat (一个光滑但不解析的函数)
设对$x \ne 0$有$g(x) = e^{-1/x^2}$，并设$g(0) = 0$。第 9 章的最后一节证明了$g$在$\mathbb{R}$上有各阶导数，且对一切$n$有$g^{(n)}(0) = 0$。所以$g$在 0 处的泰勒级数是零级数。它对每个$x$都收敛，和为 0，但对$x \ne 0$有$g(x) > 0$。泰勒级数只在 0 处等于$g$，而$g$在 0 处不解析。@fig:ps-analytic-smooth比较了$g$和$\exp$。
:::

::: figure fig:ps-analytic-smooth {fig=n1-analytic-vs-smooth width=1}
解析且仅光滑。（a）$e^x$及其在0处的泰勒多项式$T_1$、$T_2$和$T_4$，在整个区间上逼近它。（b）$g(x) = e^{-1/x^2}$及其在0处的泰勒多项式均为零多项式，在轴上成立。函数$g$在0处过于平坦，使得任何泰勒多项式都无法显现其形状。
:::

::: example ex:ps-taylor-no-derivatives (一个无需导数的泰勒级数)
求$f(x) = 1/(1 + x^2)$在$a = 0$处的泰勒级数及其收敛半径，无需计算导数。

由@prop:ser-geometric取$-x^2$，对$|x| < 1$有$f(x) = \sum_{n=0}^\infty (-1)^n x^{2n}$。这是 0 附近和为$f$的幂级数，所以由@cor:ps-uniqueness知，它是$f$在 0 处的泰勒级数。由系数可得导数：$f^{(2n)}(0) = (-1)^n (2n)!$和$f^{(2n+1)}(0) = 0$。在$x = 1$处，各项为$\pm 1$，所以收敛半径恰好是 1，尽管$f$在$\mathbb{R}$上处处光滑。注释解释了这个收敛半径。
:::

::: pitfall pit:ps-taylor-converges
“泰勒级数收敛”与“泰勒级数收敛到$f$”是两个不同的陈述。式@ex:ps-flat中$g$的级数处处收敛，但收敛到错误的函数。要证明其和为$f$，可将余项$f - T_n$如@thm:taylor-series-converges所示进行有界化，或通过另一途径求出$f$的幂级数，并使用@cor:ps-uniqueness。
:::

::: check chk:ps-taylor-series
1. 求$f(x) = 1/(2 - x)$在$a = 0$处的泰勒级数及其收敛半径。
2. 求$x^3$在$a = 1$处的泰勒级数。
3. 设函数$f$在$\mathbb{R}$上光滑，对一切$n$和$x$有$|f^{(n)}(x)| \le 2^n$，且对一切$n$有$f^{(n)}(0) = 0$。那么$f$是什么？
:::

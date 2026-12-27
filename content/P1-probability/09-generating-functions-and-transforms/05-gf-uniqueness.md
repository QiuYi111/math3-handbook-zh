---
title: 矩生成函数决定分布律
---

一个概率生成函数（pgf）确定了计数随机变量的分布，因为它的系数就是概率（@prop:gf-pgf-properties）。对于矩生成函数（mgf），没有系数可以直接读出概率。@thm:mgf-moments的级数仅提供矩信息。但若矩生成函数在0附近有限，则它也能确定分布。

::: theorem thm:mgf-uniqueness (矩生成函数的唯一性)
设 $h > 0$，设 $X$ 和 $Y$ 为随机变量，对所有 $t$ 属于 $(-h, h)$，有 $M_X(t) = M_Y(t) < \infty$。则 $X$ 和 $Y$ 分布相同：$F_X = F_Y$。
:::

::: lean thm:mgf-uniqueness
:::

证明需要复分析或傅里叶变换，相关内容见P3第6章。对于计数问题，可由@prop:gf-pgf-properties得出：代入$s = e^t$，则概率生成函数在区间$(e^{-h}, e^h)$上一致，而该区间包含$[e^{-h}, 1]$。对于一般随机变量，我们在此书中使用未经证明的定理，并对每次使用加以标注。

借助该定理，可以用@thm:mgf-sum-independent求出和的分布。计算矩生成函数的乘积，并在表中辨认结果。

::: example ex:gf-mgf-uniqueness-apps (例：指数变量的和)
设$X_1, \ldots, X_r$相互独立，都服从分布$\operatorname{Exp}(\lambda)$。和的矩生成函数为$(\lambda / (\lambda - t))^r$，当$t < \lambda$时成立，它正是$\operatorname{Gamma}(r, \lambda)$的矩生成函数。由@thm:mgf-uniqueness得$X_1 + \cdots + X_r \sim \operatorname{Gamma}(r, \lambda)$。同样地，相互独立的$\operatorname{Gamma}(\alpha, \lambda)$与$\operatorname{Gamma}(\beta, \lambda)$变量之和服从分布$\operatorname{Gamma}(\alpha + \beta, \lambda)$。
:::

@exr:gf-normal-sum采用与@prop:mgf-normal相同的方法，说明独立正态变量的和仍然是正态变量。

## 矩不能决定分布律

@thm:mgf-moments与@thm:mgf-uniqueness合起来说明：若矩生成函数在0附近有限，则矩确定矩生成函数，而矩生成函数确定分布。这个条件是必要的。存在两个分布，它们的各阶矩都相同，但密度不同。

::: example ex:gf-lognormal (例：矩相同、分布不同的两个分布)
设 $Z \sim \mathcal{N}(0, 1)$ 和 $X = e^Z$。则 $X$ 在 $x > 0$ 上的密度为 $f(x) = \frac{1}{x \sqrt{2\pi}} e^{-(\log x)^2 / 2}$，由 @thm:density-transform 得出。其矩为 $\mathbb{E}[X^n] = \mathbb{E}[e^{nZ}] = M_Z(n) = e^{n^2/2}$，均为有限值。设
$$ g(x) = f(x) \big( 1 + \sin(2\pi \log x) \big) , \qquad x > 0 . $$
则$g \ge 0$。我们证明，对每个$n = 0, 1, 2, \ldots$，都有$\int_0^\infty x^n f(x) \sin(2\pi \log x) \, dx = 0$。取$n = 0$时，这使$g$成为密度；并且对每个$n$，它使$g$的第$n$阶矩与$f$相同。代入$x = e^y$：
$$ \int_0^\infty x^n f(x) \sin(2\pi \log x) \, dx = \frac{1}{\sqrt{2\pi}} \int_{-\infty}^{\infty} e^{ny - y^2/2} \sin(2\pi y) \, dy . $$
写$ny - y^2/2 = n^2/2 - (y - n)^2/2$，并代入$y = n + u$。由于$\sin(2\pi (n + u)) = \sin(2\pi u)$为整数$n$，积分值为$\frac{e^{n^2/2}}{\sqrt{2\pi}} \int e^{-u^2/2} \sin(2\pi u) \, du$。被积函数关于$u$是奇函数，因此积分值为0。
:::

两个密度$f$和$g$不同，因此这两个分布不同（@fig:gf-mgf-infinite）。矩$e^{n^2/2}$增长得太快，使得级数$\sum_n \mathbb{E}[X^n] t^n / n!$对每个$t > 0$都发散。事实上，对每个$t > 0$都有$M_X(t) = \infty$，因为$e^{tx}$的增长速度比$f(x)$的下降速度快。

::: figure fig:gf-mgf-infinite {fig=p1-mgf-infinite width=1}
在0附近没有矩生成函数的分布。(a) $t = 0.5$时的被积函数$e^{tx} f(x)$。对标准正态密度，它是一个面积为有限值的凸起。对标准柯西密度，它在$x$很大时无限上升。(b) 对数正态密度$f$和密度$f(x)(1 + \sin(2\pi \log x))$。它们的各阶矩都相同。
:::

::: pitfall pit:gf-moments-law (矩相等，分布未必相同)
具有相同均值和方差的两个分布通常不同，即使所有阶矩都相等也无法确定分布，如@ex:gf-lognormal所示。要使用@thm:mgf-uniqueness，需验证其中一个矩生成函数在区间$(-h, h)$上有限。对于有界的随机变量，这一点始终成立，且矩可完全确定分布。
:::

::: check chk:gf-uniqueness
1. $X$和$Y$相互独立，$X \sim \operatorname{Poisson}(2)$，以及$X + Y \sim \operatorname{Poisson}(5)$。使用矩生成函数求$Y$的分布。
2. $X$的矩生成函数为$e^{2t + 8t^2}$。说出$X$的分布名称。
3. 为什么@ex:gf-lognormal不与@thm:mgf-uniqueness矛盾？
:::

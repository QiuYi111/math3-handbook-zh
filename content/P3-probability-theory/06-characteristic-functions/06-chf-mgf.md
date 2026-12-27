---
title: 关于矩生成函数的两个结论
---

P1 卷用到了关于矩生成函数的两个事实，但把证明留到了本章：矩生成函数决定分布（@thm:mgf-uniqueness），矩生成函数的收敛意味着依分布收敛（@thm:mgf-continuity）。本节用特征函数证明这两个结论。先看一个例子，说明为什么矩生成函数必须在$0$附近有限，以及为什么只知道矩还不够。

## 矩相同的孪生分布

::: example ex:chf-lognormal-twins (矩相同的两个分布)
设$f(x) = \frac{1}{x \sqrt{2\pi}} e^{-(\log x)^2/2}$为$x > 0$的对数正态密度，且设$a = \frac12$。由@ex:gf-lognormal的论证可知，该函数
$$ g(x) = f(x) \big( 1 + a \sin(2\pi \log x) \big) $$
也是密度函数，并且对$k = 0, 1, 2, \ldots$有相同的矩$\mathbb{E} X^k = e^{k^2/2}$。下面的 Go 程序在$y = \log x$下，用中点法则计算$g$的矩，在$[-30, 30]$上取$200000$步。当$k = 0, \ldots, 4$时，得到$1$、$1.648721$、$7.389056$、$90.017131$和$2980.957987$，与$e^{k^2/2}$在小数点后六位一致。然而$f \ne g$。
:::

@fig:chf-lognormal画出了这两个密度。

::: figure fig:chf-lognormal {fig=p3-chf-lognormal width=1.0 panels=2}
(a) 对数正态密度$f$和它的孪生密度$g = f \cdot (1 + \frac12 \sin(2\pi \log x))$，二者有相同的矩。(b)$Y = \log X$时同样的两个分布：标准正态密度，以及该密度乘以$1 + \frac12 \sin(2\pi y)$。
:::

对数正态分布中，对每个 $t > 0$ 都有 $M(t) = \infty$，因为 $e^{tx}$ 的增长速度快于 $f(x)$ 的下降速度。因此 @thm:mgf-uniqueness 不适用。特征函数说明了问题所在。它在 $0$ 处的泰勒级数为 $\sum_k (it)^k e^{k^2/2} / k!$，其各项对任何 $t \ne 0$ 都不趋于 $0$，因为 $e^{k^2/2}$ 的增长速度快于 $k!$。该级数的收敛半径为 $0$，因此矩无法还原 $\varphi$。由 @thm:chf-uniqueness 可知，这两种分布的特征函数不同，但它们在 $0$ 处的导数相同。

## 唯一性

::: proposition prop:chf-mgf-uniqueness (矩生成函数决定了分布律)
设 $h > 0$，并设对 $\lvert t \rvert < h$ 成立 $M_X(t) = \mathbb{E} e^{tX} < \infty$。则：

1. 在每个实数 $t_0$ 处，$\varphi_X$ 都等于其泰勒级数之和，即对 $\lvert y \rvert < h$ 有 $\varphi_X(t_0 + y) = \sum_{k=0}^{\infty} \varphi_X^{(k)}(t_0) \, y^k / k!$；
2. 如果对 $(-h, h)$ 上的每个点都有 $M_Y = M_X$，那么 $X$ 和 $Y$ 服从相同的分布。

第二部分证明了@thm:mgf-uniqueness。
:::

::: proof
1. 对于$0 \le s < h$，$e^{s \lvert X \rvert} \le e^{sX} + e^{-sX}$，所以$\mathbb{E} e^{s \lvert X \rvert} \le M_X(s) + M_X(-s) < \infty$。由于$\lvert x \rvert^k \le k! \, s^{-k} e^{s \lvert x \rvert}$，$X$的所有矩都是有限的，且@thm:chf-moments给出$\varphi_X^{(k)}(t_0) = \mathbb{E}[(iX)^k e^{it_0 X}]$。固定$y$满足$\lvert y \rvert < h$。由@eq:chf-exp-series和@lem:chf-complex-exp，
$$ e^{i(t_0 + y)X} = \sum_{k=0}^{\infty} e^{it_0 X} \frac{(iyX)^k}{k!} , $$
每个部分和的模至多为 $\sum_k \lvert yX \rvert^k / k! = e^{\lvert y \rvert \lvert X \rvert}$，是可积的。对实部和虚部应用占优收敛定理（@thm:mct-dominated），我们可以逐项取平均值：
$$ \varphi_X(t_0 + y) = \sum_{k=0}^{\infty} \frac{y^k}{k!} \mathbb{E}\big[(iX)^k e^{it_0 X}\big] = \sum_{k=0}^{\infty} \frac{\varphi_X^{(k)}(t_0)}{k!} y^k . $$

2. 由 @thm:mgf-moments，对一切 $k$ 都有 $\mathbb{E} X^k = M_X^{(k)}(0) = M_Y^{(k)}(0) = \mathbb{E} Y^k$。因此 $\varphi_X^{(k)}(0) = i^k \mathbb{E} X^k = \varphi_Y^{(k)}(0)$，而在 $t_0 = 0$ 处应用第1部分可得，在 $(-h, h)$ 上 $\varphi_X = \varphi_Y$。现在假设在开区间 $J$ 上 $\varphi_X = \varphi_Y$。对每个 $t_0 \in J$，所有导数都相等，所以在 $t_0$ 处应用第1部分，可得在 $(t_0 - h, t_0 + h)$ 上 $\varphi_X = \varphi_Y$。取 $t_0$ 为离 $J$ 两端各 $h/2$ 的点，就能使区间在两端各延长 $h/2$。反复这样做，便在整个 $\mathbb{R}$ 上得到 $\varphi_X = \varphi_Y$。由 @thm:chf-uniqueness，$X$ 和 $Y$ 服从相同的分布。
:::

这一步证明是解析延拓的一种形式：在一小段区间上的取值确定了所有导数，而级数把这些导数延伸到更远处。对对数正态分布，第1部分在 $t_0 = 0$ 处不成立，如例子所示。

## 连续性

::: proposition prop:chf-mgf-continuity (矩生成函数的连续性定理)
设 $t_0 > 0$，且设 $Z, Z_1, Z_2, \ldots$ 的矩生成函数在 $(-t_0, t_0)$ 上有限，并对每个 $t \in (-t_0, t_0)$ 有 $M_{Z_n}(t) \to M_Z(t)$。则 $Z_n \Rightarrow Z$。这证明了 @thm:mgf-continuity。
:::

::: proof
固定 $s$，使其满足 $0 < s < t_0$。序列 $M_{Z_n}(s)$ 和 $M_{Z_n}(-s)$ 收敛，所以它们都有界，并被某个 $C$ 所界。

第1步：紧性。对 $e^{sZ_n}$ 和 $e^{-sZ_n}$ 应用马尔可夫不等式（@thm:markov-inequality），
$$ \mathbb{P}(\lvert Z_n \rvert > a) \le \mathbb{P}(e^{sZ_n} > e^{sa}) + \mathbb{P}(e^{-sZ_n} > e^{sa}) \le 2C e^{-sa} , $$
该式当 $a \to \infty$ 时趋于 $0$，且关于 $n$ 一致。

第2步：极限。令 $Z_{n_k} \Rightarrow W$ 沿一个子列成立。固定 $t$ 满足 $0 < \lvert t \rvert < s$，并令 $p = s / \lvert t \rvert > 1$。则 $\mathbb{E}\big[(e^{tZ_n})^p\big] = M_{Z_n}(\pm s) \le C$，其中复合数的符号取决于 $t$。由 @prop:pexp-bounded-lp-ui 可知，变量 $e^{tZ_n}$ 一致可积。由连续映射定理（@thm:wconv-mapping）得 $e^{tZ_{n_k}} \Rightarrow e^{tW}$，再由 @prop:wconv-ui-means 可得，
$$ M_W(t) = \lim_k \mathbb{E} e^{tZ_{n_k}} = \lim_k M_{Z_{n_k}}(t) = M_Z(t) . $$
所以 $M_W = M_Z$ 在 $(-s, s)$ 上成立。由 @prop:chf-mgf-uniqueness 可知，$W$ 与 $Z$ 服从相同的分布。每个弱收敛的子列都有相同的极限，因此由 @prop:wconv-tight-real 可得 $Z_n \Rightarrow Z$。
:::

所以，P1 中中心极限定理的矩生成函数证明已经完整。这些证明要求 $M$ 在 $0$ 附近有限。特征函数不需要这样的条件，下一节只假设方差有限，就能证明中心极限定理。

::: check chk:chf-mgf
1. 为什么$e^{k^2/2}/k!$不会趋近于$0$？
2. 在证明@prop:chf-mgf-continuity时，为何$\lvert t \rvert$必须小于$s$？
3. 指数分布有 $M(t) = 1/(1 - t)$，对 $t < 1$ 成立。求对应 @prop:chf-mgf-uniqueness 的 $h$，以及 $\varphi(t) = 1/(1 - it)$ 在 $t_0 = 0$ 处的泰勒级数的半径。
:::

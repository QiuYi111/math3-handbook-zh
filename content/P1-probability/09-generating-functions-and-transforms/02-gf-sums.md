---
title: 独立随机变量的和
---

掷两个公平的骰子，设两个数分别为$X$和$Y$。六组数对$(1, 6), (2, 5), \ldots, (6, 1)$使得和$X + Y$等于7，因此$\mathbb{P}(X + Y = 7) = \frac{6}{36}$。现在把两个骰子的概率生成函数相乘：
$$ G(s)^2 = \tfrac{1}{36} (s + s^2 + \cdots + s^6)(s + s^2 + \cdots + s^6) . $$
展开乘积时，每一对$(i, j)$对应一项$s^i s^j = s^{i+j}$。因此，$s^7$的系数就是和为7的数对个数，等于$\frac{6}{36}$。$G(s)^2$中每个系数都是和为某个值的概率。@fig:gf-sum-of-dice展示了这一计数过程，以及由它得出的两个和三个骰子点数之和的分布规律。

::: figure fig:gf-sum-of-dice {fig=p1-sum-of-dice-pgf width=1}
通过相乘概率生成函数求骰子点数之和的分布。(a) $(s + \cdots + s^6)^2$展开式中的36个乘积$s^i s^j$，每个格子中的指数为$i + j$。指数为7的六个格子位于一条对角线上，用强调色标出。(b) $G(s)^2$的系数，即两个骰子点数之和的分布。(c) $G(s)^3$的系数，即三个骰子点数之和的分布，最大值$\frac{27}{216}$出现在10和11处。
:::

## 乘积法则

骰子是一个普遍法则的例子。对于独立随机变量，和的概率生成函数等于各概率生成函数的乘积。

::: theorem thm:pgf-sum-independent (独立随机变量之和的概率生成函数)
设$X$和$Y$是取值于$\{0, 1, 2, \ldots\}$的独立随机变量。则
$$ G_{X+Y}(s) = G_X(s) \, G_Y(s) $$
对每个使两个概率生成函数都绝对收敛的$s$成立，特别是对$|s| \le 1$。
:::

::: proof
设$p_k = \mathbb{P}(X = k)$和$r_j = \mathbb{P}(Y = j)$。事件$\{X + Y = n\}$是事件$\{X = k, Y = n - k\}$的不相交并，其中$k = 0, \ldots, n$。由独立性（@def:independent-random-variables），
$$ \mathbb{P}(X + Y = n) = \sum_{k=0}^{n} p_k \, r_{n-k} . $$
这是级数$\sum p_k s^k$与$\sum r_j s^j$的乘积中$s^n$的系数。若两个级数都绝对收敛，则它们的乘积级数也绝对收敛，且收敛到两个级数之和的乘积（@prop:ps-product）。因此$G_X(s) G_Y(s) = \sum_n \mathbb{P}(X + Y = n) s^n = G_{X+Y}(s)$。
:::

::: lean thm:pgf-sum-independent
:::

第二种证明只有一行。变量$s^X$和$s^Y$是相互独立随机变量的函数，因此彼此独立（@prop:jd-functions-independent）。当$|s| \le 1$时，它们有界，且独立随机变量乘积的期望等于期望的乘积（@thm:expectation-product-independent）。因此$\mathbb{E}[s^{X+Y}] = \mathbb{E}[s^X s^Y] = \mathbb{E}[s^X] \, \mathbb{E}[s^Y]$。

和$X_1 + \cdots + X_{n-1}$是前$n - 1$个变量的函数，因此当$X_1, \ldots, X_n$相互独立时，它与$X_n$独立（第七章）。对$n$作归纳，该定理可推广到$n$项。

::: corollary cor:gf-pgf-sum-many (许多项)
设$X_1, \ldots, X_n$相互独立，取值于$\{0, 1, 2, \ldots\}$，并设$S = X_1 + \cdots + X_n$。则对$|s| \le 1$有$G_S(s) = G_{X_1}(s) \cdots G_{X_n}(s)$。若所有$X_i$都有相同的概率生成函数$G$，则$G_S = G^n$。
:::

::: lean cor:gf-pgf-sum-many
:::

利用概率生成函数的唯一性（@prop:gf-pgf-properties，第3部分），乘积法则可以确定和的分布。这为第5章中需要费力证明的一些事实给出了简短证明。

::: example ex:gf-sum-laws (例：常见分布的和)
设$X$和$Y$相互独立，且设$q = 1 - p$。

1. 若$X \sim \operatorname{Bin}(m, p)$且$Y \sim \operatorname{Bin}(n, p)$，则$G_{X+Y}(s) = (q + ps)^m (q + ps)^n = (q + ps)^{m+n}$。因此$X + Y \sim \operatorname{Bin}(m + n, p)$。由$m = n = 1$并用归纳法，$n$个相互独立的$\operatorname{Ber}(p)$随机变量之和服从$\operatorname{Bin}(n, p)$。
2. 若$X \sim \operatorname{Poisson}(\lambda)$且$Y \sim \operatorname{Poisson}(\mu)$，则$G_{X+Y}(s) = e^{\lambda(s-1)} e^{\mu(s-1)} = e^{(\lambda + \mu)(s-1)}$。因此$X + Y \sim \operatorname{Poisson}(\lambda + \mu)$。
3. 设$T_1, \ldots, T_r$相互独立，且$\operatorname{Geom}(p)$。它们的和的概率生成函数为$\big( ps / (1 - qs) \big)^r = p^r s^r (1 - qs)^{-r}$，其中$|s| < 1/q$。二项式级数（@thm:binomial-series）给出$(1 - x)^{-r} = \sum_{j \ge 0} \binom{r + j - 1}{j} x^j$，其中$|x| < 1$。取$x = qs$和$n = r + j$，则对$n \ge r$，$s^n$的系数为$\binom{n-1}{r-1} p^r q^{n-r}$。因此其和为$\operatorname{NegBin}(r, p)$，正如@prop:dl-negative-binomial-sum用计数方法所证明的那样。
:::

::: example ex:gf-three-dice (例：三个骰子)
求三枚均匀骰子点数之和为10的概率。和的母函数为
$$ G(s)^3 = \frac{1}{216} (s + \cdots + s^6)^3 = \frac{s^3}{216} \Big( \frac{1 - s^6}{1 - s} \Big)^3 = \frac{s^3}{216} (1 - 3s^6 + 3s^{12} - s^{18}) (1 - s)^{-3} . $$
二项式级数给出$(1 - s)^{-3} = \sum_{j \ge 0} \binom{j + 2}{2} s^j$。我们需要$s^{10}$的系数，也就是提出因子$s^3$后$s^7$的系数。$1 - 3s^6 + \cdots$中只有前两项有贡献：$\binom{9}{2} - 3 \binom{3}{2} = 36 - 9 = 27$。因此$\mathbb{P}(\text{sum} = 10) = \frac{27}{216} = \frac18$。手工计数三元组也能得到相同的27，但更费力。
:::

## 项数随机的和

一只昆虫产下$N$个卵，每个卵以概率$p$孵化，且与其他卵以及$N$独立。孵化的卵数$S$是$N$个指示变量之和$X_1 + \cdots + X_N$，其中$N$是随机的。第8章求出了这种和的均值（@thm:wald-identity）。概率生成函数可以给出它的整个分布。

::: proposition prop:gf-random-sum (随机和的生成函数)
设$X_1, X_2, \ldots$为取值于$\{0, 1, 2, \ldots\}$的随机变量，且具有共同的生成函数$G_X$。设$N$为取值于$\{0, 1, 2, \ldots\}$的随机变量，其生成函数为$G_N$，且$N, X_1, X_2, \ldots$与之独立。设$S = X_1 + \cdots + X_N$，当$N = 0$时取值为$S = 0$。则
$$ G_S(s) = G_N\big( G_X(s) \big) , \qquad |s| \le 1 . $$
:::

::: proof
设$S_n = X_1 + \cdots + X_n$，且$S_0 = 0$。在事件$\{N = n\}$上，$S = S_n$。变量$S_n$是$X_1, \ldots, X_n$的函数，因此与$N$独立。由可数可加性，
$$ \mathbb{P}(S = k) = \sum_{n \ge 0} \mathbb{P}(N = n, \, S_n = k) = \sum_{n \ge 0} \mathbb{P}(N = n) \, \mathbb{P}(S_n = k) . $$
乘以$s^k$，再对$k$求和。当$|s| \le 1$时，二重级数绝对收敛，因为其各项绝对值之和不超过$\sum_{n, k} \mathbb{P}(N = n) \mathbb{P}(S_n = k) = 1$。因此可以先对$k$求和：
$$ G_S(s) = \sum_{n \ge 0} \mathbb{P}(N = n) \sum_{k \ge 0} \mathbb{P}(S_n = k) s^k = \sum_{n \ge 0} \mathbb{P}(N = n) \, G_X(s)^n = G_N\big( G_X(s) \big) , $$
由@cor:gf-pgf-sum-many。最后一步使用了$|G_X(s)| \le 1$，所以$G_N$的级数在$G_X(s)$处收敛。
:::

::: lean prop:gf-random-sum
:::

::: example ex:gf-eggs (例：孵化的卵)
设$N \sim \operatorname{Poisson}(\lambda)$和$X_i \sim \operatorname{Ber}(p)$，且$q = 1 - p$。则
$$ G_S(s) = G_N(q + ps) = e^{\lambda (q + ps - 1)} = e^{\lambda p (s - 1)} . $$
这是$\operatorname{Poisson}(\lambda p)$的概率生成函数，因此$S \sim \operatorname{Poisson}(\lambda p)$。如果一只昆虫平均产下50个卵，每个卵以概率0.1孵化，则后代的数量服从$\operatorname{Poisson}(5)$。
:::

链式法则再次给出均值。当$0 \le s < 1$时，$G_S'(s) = G_N'(G_X(s)) \, G_X'(s)$。令$s \to 1$，则$G_X(s) \to 1$，由@prop:gf-pgf-moments得$\mathbb{E}[S] = \mathbb{E}[N] \, \mathbb{E}[X_1]$，这正是取值于$\{0, 1, 2, \ldots\}$的随机变量的瓦尔德恒等式。

## 概率生成函数表

该表汇总了第5章中各分布的概率生成函数，并给出级数的半径$R$和均值$G'(1)$。如前，$0 < p < 1$、$q = 1 - p$和$\lambda > 0$。

| 分布 | $G_X(s)$ | $R$ | $\mathbb{E}[X] = G'(1)$ |
|---|---|---|---|
| $\operatorname{Ber}(p)$ | $q + ps$ | $\infty$ | $p$ |
| $\operatorname{Bin}(n, p)$ | $(q + ps)^n$ | $\infty$ | $np$ |
| $\operatorname{Geom}(p)$ | $\dfrac{ps}{1 - qs}$ | $1/q$ | $1/p$ |
| $\operatorname{NegBin}(r, p)$ | $\Big( \dfrac{ps}{1 - qs} \Big)^r$ | $1/q$ | $r/p$ |
| $\operatorname{Hyp}(N, K, n)$ | $\sum_{k=0}^{n} \binom{K}{k} \binom{N-K}{n-k} s^k / \binom{N}{n}$ | $\infty$ | $nK/N$ |
| $\operatorname{Poisson}(\lambda)$ | $e^{\lambda(s-1)}$ | $\infty$ | $\lambda$ |

超几何分布的概率生成函数是一个多项式，没有更简短的闭式表达。它不是$n$个相同因子的乘积，因为无放回抽取不是独立的。

::: pitfall pit:gf-independence-needed (乘积法则需要独立性)
设$X \sim \operatorname{Ber}(\frac12)$和$Y = X$。则$X + Y = 2X$取值0和2，且$G_{X+Y}(s) = \frac12 (1 + s^2)$。乘积$G_X(s) G_Y(s) = \frac14 (1 + s)^2$是$\operatorname{Bin}(2, \frac12)$的概率生成函数，这是另一种分布。相乘概率生成函数之前，要检查各项是否独立。
:::

::: check chk:gf-sums
1. 设$X \sim \operatorname{Bin}(3, \frac12)$与$Y \sim \operatorname{Bin}(5, \frac12)$相互独立。$X + Y$的分布是什么？
2. 设$X \sim \operatorname{Poisson}(1)$与$Y \sim \operatorname{Poisson}(2)$相互独立。求$\mathbb{P}(X + Y = 1)$。
3. 一个盒子里有$N \sim \operatorname{Bin}(10, \frac12)$封信（数量随机），每封信以概率$\frac13$被保留，且彼此独立。求保留信件的数量的概率生成函数和分布。
:::

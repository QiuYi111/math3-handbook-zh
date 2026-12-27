---
title: 乘积测度与存在性
---

独立性说的是联合分布是各分布的乘积，而测度的乘积是 N6 第 7 章的主题。本节把这两种语言联系起来，并问哪些独立族存在。

::: example ex:indep-diagonal (乘积分布与对角线分布)
设 $X$ 和 $Y$ 相互独立，且都在 $(0, 1)$ 上均匀分布。有序对 $(X, Y)$ 在单位正方形上均匀分布：它的分布给每个矩形 $(a, b] \times (c, d]$ 的概率为 $(b - a)(d - c)$，这正是该矩形的面积。所以 $\mathbb{P}(X + Y \le 1) = \frac12$，即三角形的面积，并且
$$ \mathbb{E}[XY] = \int_0^1 \int_0^1 xy \, dx \, dy = \frac12 \cdot \frac12 = \frac14 . $$
现在令 $Y' = X$。那么 $Y'$ 仍在 $(0, 1)$ 上均匀分布，但有序对 $(X, Y')$ 位于正方形的对角线上，而这个集合的面积为 $0$。它的分布不是两个均匀分布的乘积：$\mathbb{P}(X + Y' \le 1) = \mathbb{P}(X \le \frac12) = \frac12$ 并非巧合，并且 $\mathbb{E}[XY'] = \mathbb{E}[X^2] = \frac13$。这两个有序对的边缘分布相同，联合分布却不同。
:::

## 独立对的分布

设 $X$ 是 $(E, \mathcal{E})$ 中的随机元素，$Y$ 是 $(G, \mathcal{G})$ 中的随机元素，它们定义在同一个概率空间上。有序对 $(X, Y)$ 是 $E \times G$ 中的随机元素，其 σ 代数是乘积 σ 代数 $\mathcal{E} \otimes \mathcal{G}$（见 N6 的 @def:fub-product-sigma）。它的分布 $\mu_{(X, Y)}$ 是联合分布，乘积测度 $\mu_X \otimes \mu_Y$ 是 N6 中的测度 @def:fub-product-measure。

::: proposition prop:indep-product-law (独立就是分布为乘积)
随机元素$X$和$Y$相互独立当且仅当$\mu_{(X, Y)} = \mu_X \otimes \mu_Y$在$\mathcal{E} \otimes \mathcal{G}$上成立。同样的结论也适用于$n$个随机元素$X_1, \ldots, X_n$及其$n$分布的乘积。
:::

::: proof
对矩形 $B \times C$，其中 $B \in \mathcal{E}$ 且 $C \in \mathcal{G}$，
$$ \mu_{(X, Y)}(B \times C) = \mathbb{P}(X \in B, Y \in C), \qquad (\mu_X \otimes \mu_Y)(B \times C) = \mathbb{P}(X \in B) \, \mathbb{P}(Y \in C) . $$
如果这两个分布相同，那么对所有 $B$ 和 $C$，这两个数都相等，这就是 $\sigma(X)$ 与 $\sigma(Y)$ 的独立性。反之，如果 $X$ 和 $Y$ 独立，那么两个概率在矩形上一致。这些矩形构成一个生成 $\mathcal{E} \otimes \mathcal{G}$ 的 π 系统，所以由 @thm:pspace-law-unique，两个概率在 $\mathcal{E} \otimes \mathcal{G}$ 上一致。对 $n$ 个因子的证明相同，只需用 $B_1 \times \cdots \times B_n$ 这样的盒子。
:::

借助它，N6 中的 Tonelli 定理和 Fubini 定理（@thm:fub-tonelli、@thm:fub-fubini）可以把独立变量的期望算成迭代积分。P1 用离散变量逼近，证明了下一个结果（@thm:expectation-product-independent）。这里给出第二个证明，它基于乘积分布和 Fubini 定理。

::: proposition prop:indep-mean-product (乘积的均值)
设$X$和$Y$是独立的实值随机变量。

1. 若$X, Y \ge 0$，则$\mathbb{E}[XY] = \mathbb{E}[X] \, \mathbb{E}[Y]$，取值于$[0, \infty]$。
2. 若$X$和$Y$可积，则$XY$可积且$\mathbb{E}[XY] = \mathbb{E}[X] \, \mathbb{E}[Y]$。
3. 若$f$和$g$是博雷尔函数，且$f(X)$与$g(Y)$可积，则$\mathbb{E}[f(X) g(Y)] = \mathbb{E}[f(X)] \, \mathbb{E}[g(Y)]$。
:::

::: proof
对有序对 $(X, Y)$ 和函数 $h(x, y) = xy$ 用变量替换公式（@thm:pexp-change-variables），并结合 @prop:indep-product-law，
$$ \mathbb{E}[XY] = \int_{\mathbb{R}^2} xy \, d\mu_{(X, Y)}(x, y) = \int_{\mathbb{R}^2} xy \, d(\mu_X \otimes \mu_Y)(x, y) . $$
第 1 部分中，被积函数在乘积分布的支集上非负，由 Tonelli 定理得 $\int \big( \int xy \, d\mu_Y(y) \big) d\mu_X(x) = \int x \, \mathbb{E}[Y] \, d\mu_X(x) = \mathbb{E}[X] \, \mathbb{E}[Y]$。第 2 部分中，把第 1 部分用于 $|X|$ 和 $|Y|$，得 $\mathbb{E}|XY| = \mathbb{E}|X| \, \mathbb{E}|Y| < \infty$。所以 $xy$ 对乘积分布可积，Fubini 定理给出相同的迭代积分。第 3 部分是第 2 部分用于变量 $f(X)$ 和 $g(Y)$ 的情形，它们相互独立，因为 $\sigma(f(X)) \subseteq \sigma(X)$ 和 $\sigma(g(Y)) \subseteq \sigma(Y)$。
:::

在 @ex:indep-diagonal 中，有序对 $(X, Y')$ 满足 $\mathbb{E}[XY'] = \frac13 \ne \frac14$，所以 $X$ 与 $Y'$ 不独立。第 2 部分的逆命题不成立：$\mathbb{E}[XY] = \mathbb{E}[X] \, \mathbb{E}[Y]$ 只说明 $X$ 与 $Y$ 不相关。第 3 部分对所有有界函数 $f$ 和 $g$ 成立，等价于独立性，因为取指示函数 $f = \mathbf{1}_B$ 和 $g = \mathbf{1}_C$ 就得到乘积法则。

## 独立序列的存在性

强大数定律、0-1 定律以及下一章的随机级数，都从一个具有给定分布的独立随机变量序列 $X_1, X_2, \ldots$ 出发。这样的序列是存在的。第 1 章用勒贝格测度在 $[0, 1)$ 上构造了它（@prop:pspace-quantile-sample 的第 2 部分）。

N6 给出了另一种构造，即概率的无穷乘积（@prop:fub-independent-sequences）。对于$\mathbb{R}$上的分布$\mu_1, \mu_2, \ldots$，存在$\mathbb{R}^{\mathbb{N}}$上的一个概率$\bigotimes_n \mu_n$，配备乘积 σ-代数，使得坐标$x \mapsto x_n$相互独立，且$x_n$服从分布$\mu_n$。该构造使每个盒子$B_1 \times \cdots \times B_n \times \mathbb{R} \times \mathbb{R} \times \cdots$的概率为$\mu_1(B_1) \cdots \mu_n(B_n)$。由@thm:pspace-law-unique可知，每个具有这些分布的独立序列都服从分布$\bigotimes_n \mu_n$。因此，这两种构造给出相同的分布。

概率中的许多序列并非相互独立：随机游走的位置、马尔可夫链的状态、布朗运动在多个时间点的取值。每一个序列都由其有限维分布给出，如第一章所述。问题是：哪些有限维分布的族可以来自一个随机序列？柯尔莫哥洛夫的答案是扩展定理。

::: theorem thm:indep-kolmogorov-extension (柯尔莫哥洛夫扩展定理)
对每个$n \ge 1$，设$\nu_n$是$\mathbb{R}^n$上的概率，配备 Borel 集。假设该族满足一致性：对每个$n$和每个 Borel 集$B \subseteq \mathbb{R}^n$，
$$ \nu_{n+1}(B \times \mathbb{R}) = \nu_n(B) . $$
则$\mathbb{R}^{\mathbb{N}}$上存在唯一一个概率$\nu$，配备乘积 σ-代数，使得对每个$n$和每个 Borel 集$B \subseteq \mathbb{R}^n$，都有$\nu(B \times \mathbb{R} \times \mathbb{R} \times \cdots) = \nu_n(B)$。
:::

我们在此不证明该定理。唯一性由@thm:pspace-law-unique得出，因为柱集$B \times \mathbb{R} \times \cdots$构成一个 π 系。存在性才是难点：$\nu$由定理中的公式定义在柱集上，而 Carathéodory 扩展定理（N6，第三章）需要在柱集上满足可数可加性。证明这一点用到了$\mathbb{R}^n$上的 Borel 概率具有内正则性，以紧集逼近。P4 第一章证明了波兰空间上的分布以及索引集不是$\mathbb{N}$时的定理。

::: example ex:indep-markov-consistent (随机游走的分布满足一致性)
设$\nu_n$是简单随机游走的$(S_1, \ldots, S_n)$的分布，步长为$\pm 1$，每步概率为$\frac12$：$\nu_n$给出每条从$s_0 = 0$出发、步长为$\pm 1$的路径$(s_1, \ldots, s_n)$，其概率为$2^{-n}$。一致性成立：长度为$n$的路径恰好有两个长度为$n + 1$的延伸，每个的概率为$2^{-n-1}$。这里不需要扩展定理，因为$S_n = X_1 + \cdots + X_n$的步长相互独立。对于马尔可夫链，分布$\nu_n$由转移概率的乘积给出，而一致性就是矩阵每一行之和为$1$这一事实。第 12 章用到了这一点。
:::

::: check chk:indep-products
1. 设$X$和$Y$相互独立，都服从均值为$1$的指数分布。把$\mathbb{P}(X \le Y)$作为乘积分布下的积分来计算。
2. 设$X$在$\{-1, 0, 1\}$上均匀分布，$Y = X^2$。证明$\mathbb{E}[XY] = \mathbb{E}[X] \, \mathbb{E}[Y]$，以及$X$与$Y$不独立。
3. 设$\nu_1$是$[0, 1]$上的均匀分布，$\nu_2$是对角线$\{(t, t) : 0 \le t \le 1\}$上的均匀分布。它们是否满足$n = 1$的一致性条件？它们从哪个随机序列开始？
:::

---
title: 概率生成函数
---

掷一枚均匀的骰子，设$X$为掷出的点数。把这六个概率写成某个多项式的系数：
$$ G(s) = \tfrac16 s + \tfrac16 s^2 + \tfrac16 s^3 + \tfrac16 s^4 + \tfrac16 s^5 + \tfrac16 s^6 . $$
这个多项式包含了$X$的整个分布：$s^k$的系数是$\mathbb{P}(X = k)$。它还给出更多信息。在$s = 1$处，系数之和等于1，所以$G(1) = 1$。它的导函数是$G'(s) = \frac16 (1 + 2s + 3s^2 + 4s^3 + 5s^4 + 6s^5)$，在$s = 1$处的值是$\frac{21}{6} = 3.5$，即$X$的均值。下一节中，这个多项式还将给出两枚骰子点数之和的分布。

## 定义

由@thm:lotus可知，$G(s)$是随机变量$s^X$的期望。此形式对取值于$\{0, 1, 2, \ldots\}$的每一个变量都成立。

::: definition def:pgf (概率生成函数)
设$X$为取值于$\{0, 1, 2, \ldots\}$的随机变量，且设$p_k = \mathbb{P}(X = k)$。$X$的**概率生成函数**是
$$ G_X(s) = \mathbb{E}[s^X] = \sum_{k=0}^{\infty} p_k s^k , $$
对每个使该级数绝对收敛的实数$s$成立。这里$s^0 = 1$，当$s = 0$时也同样成立。
:::

::: lean def:pgf
:::

简记为 pgf。当$|s| \le 1$时，有$\sum_k p_k |s|^k \le \sum_k p_k = 1$。所以该级数在$[-1, 1]$上绝对收敛，其收敛半径$R$至少为1（@prop:ps-radius）。pgf 只取决于$X$的分布，所以我们也说某个分布的 pgf。

::: example ex:gf-pgf-examples (例：常见分布的 pgf)
设$0 < p < 1$，$q = 1 - p$，$\lambda > 0$。

1. 对于$X \sim \operatorname{Ber}(p)$，$G_X(s) = q + ps$。
2. 对于$X \sim \operatorname{Bin}(n, p)$，二项式定理给出$G_X(s) = \sum_{k=0}^{n} \binom{n}{k} (ps)^k q^{n-k} = (q + ps)^n$，对所有$s$成立。
3. 对于$X \sim \operatorname{Poisson}(\lambda)$，指数级数给出$G_X(s) = \sum_{k \ge 0} e^{-\lambda} (\lambda s)^k / k! = e^{\lambda (s - 1)}$，对所有$s$成立。
4. 对于$X \sim \operatorname{Geom}(p)$，几何级数给出$G_X(s) = \sum_{k \ge 1} q^{k-1} p s^k = \dfrac{ps}{1 - qs}$，其中$|s| < 1/q$成立。这里$R = 1/q$。
5. 设 $p_k = \frac{6}{\pi^2 k^2}$ 对应 $k \ge 1$。这些数相加等于 1，因为 $\sum 1/k^2 = \pi^2/6$。生成函数 $\frac{6}{\pi^2} \sum_{k \ge 1} s^k / k^2$ 在 $s = 1$ 处收敛，但在 $s > 1$ 处不收敛，所以 $R = 1$。
:::

反例：设$X$以相同的概率$\frac13$取$-1$、0 和 1。则当$s \ne 0$时，$\mathbb{E}[s^X] = \frac13 (s^{-1} + 1 + s)$，而这并不是关于$s$的幂级数。以相同的概率取$\frac12$和 1 的随机变量会给出$\frac12 (\sqrt{s} + s)$，同样不是幂级数。pgf 是用于计数的工具。对于其他随机变量，@sec:gf-mgf改用$\mathbb{E}[e^{tX}]$。

## 由 pgf 求概率和矩

@fig:gf-pgf-curve展示了三个泊松分布的生成函数在$[0, 1]$上的情况。每条曲线从高度$p_0 = G(0)$开始，上升，向上弯曲，并终止于点$(1, 1)$。下一个命题证明了这些事实，且表明该曲线决定了分布。

::: figure fig:gf-pgf-curve {fig=p1-pgf-curve width=1}
$[0, 1]$上的概率生成函数。（a）$\operatorname{Poisson}(\lambda)$在$\lambda = 0.5$、1 和 2 时的 pgf$e^{\lambda(s-1)}$；对角线$y = s$用虚线表示。每条曲线从$p_0 = e^{-\lambda}$开始，到$(1, 1)$结束。$\lambda = 2$的曲线还与对角线在$s \approx 0.203$处相交。（b）$\operatorname{Poisson}(2)$的 pgf 在$s = 1$处的切线斜率为 2，即均值。
:::

我们首先需要一个关于非负系数幂级数在端点$s = 1$附近的引理。它是@thm:abel的一种形式，也允许无穷和。

::: lemma lem:gf-limit-at-one (在 1 处的极限)
设$a_k \ge 0$，且设$f(s) = \sum_{k \ge 0} a_k s^k$在$0 \le s < 1$上收敛。则当$s$增大趋于 1 时，$f(s) \to \sum_{k \ge 0} a_k$，其中该和可能为$+\infty$。
:::

::: proof
每一项$a_k s^k$随$s$增大而增大，所以$f$在$[0, 1)$上递增，且它在 1 处的极限$L$在$[0, \infty]$中存在。每一项都至多为$a_k$，所以$f(s) \le \sum a_k$，且$L \le \sum a_k$。固定$N$。则$f(s) \ge \sum_{k \le N} a_k s^k$，并且当$s \to 1$时，这个有限和趋于$\sum_{k \le N} a_k$。所以对每个$N$，都有$L \ge \sum_{k \le N} a_k$，并且$L \ge \sum a_k$。
:::

::: lean lem:gf-limit-at-one
:::

::: proposition prop:gf-pgf-properties (pgf 的性质)
设$X$取值于$\{0, 1, 2, \ldots\}$，具有$p_k = \mathbb{P}(X = k)$和 pgf$G$。

1. $G(0) = p_0$ 和 $G(1) = 1$。在 $[0, 1]$上，$G$是递增的、凸的且连续的，取值于 $[p_0, 1]$。
2. $G$在$(-1, 1)$上具有所有阶导数，且对每个$k$有$p_k = G^{(k)}(0) / k!$。
3. 如果$Y$是另一个这样的变量，且$G_X(s) = G_Y(s)$对区间$[0, \varepsilon)$内的所有$s$成立（满足$\varepsilon > 0$），则$X$与$Y$具有相同的分布。
:::

::: proof
第2部分。该级数的收敛半径至少为1。所以反复应用@thm:power-series-differentiable，可得$(-1, 1)$上的各阶导数，且$G^{(k)}(s) = \sum_{j \ge k} j (j-1) \cdots (j - k + 1) \, p_j s^{j-k}$。在$s = 0$处只剩下$j = k$这一项，所以$G^{(k)}(0) = k! \, p_k$。

第1部分：在0和1处的值由定义得出。在$[0, 1)$上，导数$G'$和$G''$是若干非负项的和，因此$G$在此区间上是递增且凸的。在$[0, 1]$上，有$0 \le s^k \le 1$，所以$p_0 \le G(s) \le 1$。在1处的连续性是$a_k = p_k$情形的@lem:gf-limit-at-one。因此，$G$在整个$[0, 1]$上都是递增且凸的，因为这两个性质在端点处具有极限传递性。

第3部分：函数$G_X$和$G_Y$在开区间$(0, \varepsilon)$上相等，因此它们的所有阶导数在此区间内也相等。幂级数的导数在其收敛半径内部是连续的。从右侧考虑$s \to 0$：对每个$k$有$G_X^{(k)}(0) = G_Y^{(k)}(0)$。由第2部分可知，对每个$k$有$\mathbb{P}(X = k) = \mathbb{P}(Y = k)$。
:::

::: lean prop:gf-pgf-properties
:::

对于骰子，$G'(1)$就是均值。对每个 pgf 也同样成立：当收敛半径为1时，用极限代替函数值。

::: proposition prop:gf-pgf-moments (由 pgf 求矩)
设$X$取值于$\{0, 1, 2, \ldots\}$，其概率生成函数为$G$。当$s$趋近于1时，
$$ G'(s) \to \mathbb{E}[X] \qquad \text{and} \qquad G''(s) \to \mathbb{E}[X (X - 1)] , $$
其中极限可能为$+\infty$。用$G'(1)$和$G''(1)$表示这些极限。若$\mathbb{E}[X^2] < \infty$，则
$$ \operatorname{Var}(X) = G''(1) + G'(1) - G'(1)^2 . $$
:::

::: proof
对于$0 \le s < 1$，$G'(s) = \sum_{k \ge 1} k p_k s^{k-1}$，这是一个非负系数级数。由@lem:gf-limit-at-one，其极限为$\sum_k k p_k = \mathbb{E}[X]$。同样地，$G''(s) = \sum_{k \ge 2} k (k-1) p_k s^{k-2}$趋于$\sum_k k(k-1) p_k = \mathbb{E}[X(X-1)]$（@thm:lotus）。若$\mathbb{E}[X^2] < \infty$，则由线性性得$\mathbb{E}[X^2] = \mathbb{E}[X(X-1)] + \mathbb{E}[X]$，并且@prop:variance-formula给出$\operatorname{Var}(X) = \mathbb{E}[X^2] - \mathbb{E}[X]^2$。
:::

::: lean prop:gf-pgf-moments
:::

若$R > 1$，则$G$在1处可导，其极限值为$G'(1)$和$G''(1)$。同样地，第$k$阶导数在1处给出阶乘矩$\mathbb{E}[X (X-1) \cdots (X - k + 1)]$。

::: example ex:gf-poisson-geometric-moments (例：由 pgf 求两个分布的均值和方差)
对于$X \sim \operatorname{Poisson}(\lambda)$，$G(s) = e^{\lambda(s-1)}$，所以$G' = \lambda G$，$G'' = \lambda^2 G$。在$s = 1$处，它们给出$\mathbb{E}[X] = \lambda$和$\mathbb{E}[X(X-1)] = \lambda^2$。所以$\operatorname{Var}(X) = \lambda^2 + \lambda - \lambda^2 = \lambda$，与@thm:poisson-mean-variance中的结果相同。

对于$X \sim \operatorname{Geom}(p)$，$G(s) = ps / (1 - qs)$。商法则给出
$$ G'(s) = \frac{p}{(1 - qs)^2} , \qquad G''(s) = \frac{2pq}{(1 - qs)^3} . $$
在$s = 1$处，$1 - q = p$，所以$\mathbb{E}[X] = 1/p$，$\mathbb{E}[X(X-1)] = 2q/p^2$。于是$\operatorname{Var}(X) = \frac{2q}{p^2} + \frac{1}{p} - \frac{1}{p^2} = \frac{2q + p - 1}{p^2} = \frac{q}{p^2}$。第五章需要含$k^2$的和来计算这个结果（@prop:dl-geometric-mean-variance）；这里求两次导数就够了。
:::

::: pitfall pit:gf-infinite-mean (均值无穷大时，pgf 在 1 处仍可以是有限的)
每个 pgf 都有$G(1) = 1$，但$G'(1)$可以是$+\infty$。设$p_k = \frac{1}{k(k+1)}$，其中$k \ge 1$。这些数之和为1，因为$\frac{1}{k(k+1)} = \frac1k - \frac{1}{k+1}$。但$\mathbb{E}[X] = \sum_k \frac{1}{k+1} = \infty$，且当$s \to 1$时，$G'(s) \to \infty$。所以，不要在没有检查极限的情况下，直接用仅在$s < 1$时成立的公式来计算$G'(1)$。
:::

::: check chk:gf-pgf
1. 随机变量$X$的 pgf 为$G(s) = (1 + s)^3 / 8$。说出它的分布，并求$\mathbb{P}(X = 2)$和$\mathbb{E}[X]$。
2. 求在$\{0, 1, \ldots, n\}$上均匀分布的随机变量的 pgf，写成关于$s \ne 1$的商的表达式。
3. 下列函数中哪些是 pgf：(a) $s^2$；(b) $\frac12 (2 + s - s^2)$；(c) $s \, e^{s - 1}$？对每个 pgf，说明其分布。
:::

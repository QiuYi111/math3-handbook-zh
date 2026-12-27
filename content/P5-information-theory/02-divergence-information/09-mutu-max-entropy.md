---
title: 最大熵的法则
---

一枚骰子被掷了很多次，有人只告诉我们平均值：$4.5$，而没有告诉我们$3.5$。我们应当给六个面各赋什么概率？许多法则都有这个平均值。各个面上的概率为$\frac12$的法则在面$4$和$5$上具有这个概率，但它说六点永远不会出现。没有人告诉我们这一点。

仔细选择，就是在所有平均值为$4.5$的法则中选熵最大的法则。它在信息允许的范围内保留了最多的可能。散度显示了这条法则的样子。

## 给定均值

设$f_1, \ldots, f_k$是$\mathcal{X}$上的实值函数，$\alpha_1, \ldots, \alpha_k$是实数。我们研究满足$p$的法则
$$ \sum_{x \in \mathcal{X}} p(x) f_j(x) = \alpha_j \quad \text{for } j = 1, \ldots, k . $$ {#eq:mutu-moments}

::: theorem thm:mutu-max-entropy (最大熵法则) {lean="none: not in Mathlib"}
设$\lambda_1, \ldots, \lambda_k$是实数，使得该法则
$$ p^*(x) = \frac1Z \, 2^{\lambda_1 f_1(x) + \cdots + \lambda_k f_k(x)} , \qquad Z = \sum_{x \in \mathcal{X}} 2^{\lambda_1 f_1(x) + \cdots + \lambda_k f_k(x)} , $$ {#eq:mutu-gibbs-law}
满足@eq:mutu-moments。那么，每个满足@eq:mutu-moments的法则$p$都有
$$ H(p^*) - H(p) = D(p \,\Vert\, p^*) . $$ {#eq:mutu-entropy-gap}
所以$p^*$是这些均值的唯一一个**最大熵法则**。
:::

::: proof
所有$p^*(x)$都为正，且$\log \frac1{p^*(x)} = \log Z - \sum_j \lambda_j f_j(x)$。所以，对于每个满足@eq:mutu-moments的法则$p$，
$$ \sum_{x \in \mathcal{X}} p(x) \log \frac1{p^*(x)} = \log Z - \sum_{j=1}^k \lambda_j \alpha_j . $$
右边与$p$无关。当$p = p^*$时，左边是$H(p^*)$。对任意$p$，由@eq:mutu-cross知它是$H(p) + D(p \,\Vert\, p^*)$。这给出@eq:mutu-entropy-gap。由@thm:mutu-nonnegative知，当$p \ne p^*$时差值大于零。
:::

没有条件（$k = 0$）时，法则$p^*$是均匀的，定理又退化为$H(p) \le \log \lvert \mathcal{X} \rvert$。每个均值条件给出一个因子$2^{\lambda_j f_j(x)}$。

这个定理并没有说明$\lambda_j$存在。对于只有一个条件的情形，我们可以证明它存在。

::: proposition prop:mutu-max-entropy-one (一个条件) {lean="none: not in Mathlib"}
设$f$是$\mathcal{X}$上的非常数函数，且$\min f < \alpha < \max f$。那么恰好存在一个实数$\lambda$，使得法则$p_\lambda(x) = 2^{\lambda f(x)}/Z(\lambda)$的平均值为$\sum_x p_\lambda(x) f(x) = \alpha$。
:::

::: proof
设$m(\lambda)$是在$p_\lambda$下$f$的平均值。它是两个可导函数的商，分母为正。$2^{\lambda f(x)}$关于$\lambda$的导数是$\ln 2 \cdot f(x) \, 2^{\lambda f(x)}$，所以由商法则得
$$ m'(\lambda) = \ln 2 \cdot \Big( \sum_{x \in \mathcal{X}} p_\lambda(x) f(x)^2 - m(\lambda)^2 \Big) . $$ {#eq:mutu-mean-derivative}
方括号里是$f$在$p_\lambda$下的方差。它为正，因为$f$不是常数，且所有$p_\lambda(x)$都为正。所以$m$严格递增，至多有一个$\lambda$。

设$M = \max f$。把$m(\lambda)$的分子和分母都除以$2^{\lambda M}$。当$\lambda \to \infty$时，所有满足$f(x) < M$的因子$2^{\lambda (f(x) - M)}$都趋于$0$，其余因子趋于$1$。所以$m(\lambda) \to M$。同样地，当$\lambda \to -\infty$时$m(\lambda) \to \min f$。由@thm:intermediate-value知，连续函数$m$取到值$\alpha$。
:::

其他情况则不同。如果$\alpha$在$[\min f, \max f]$之外，就没有法则具有这个均值。如果$f$是常数，它的值是唯一可能的均值，所有法则都具有它。此时均匀法则是最好的一条，对应$\lambda = 0$。如果$\alpha = \max f$，那么$p$只能取$f$最大的地方，最好的法则是在这些地方均匀的法则。$\alpha = \min f$的情形类似，只需把最大值换成最小值。如果$f$不是常数，这条法则有零点，所以不具有@eq:mutu-gibbs-law的形式。

::: example ex:mutu-die (平均值为4.5的骰子)
这里$f(x) = x$对应$x = 1, \ldots, 6$，每个面的概率是前一个面的$2^\lambda$倍。方程$m(\lambda) = 4.5$的解是$\lambda = 0.5353$，所以因子为$2^\lambda = 1.449$。这条法则是
$$ p^* = (0.054, 0.079, 0.114, 0.165, 0.240, 0.348) , \qquad H(p^*) = 2.328 . $$
在$4$和$5$上取$\frac12$的法则，其熵为$1$，散度为$D(p \,\Vert\, p^*) = 1.328$，正如@eq:mutu-entropy-gap所述。对于平均值$2.5$，概率的顺序相反，对应$-\lambda$。对于平均值$3.5$，最好的法则是公平骰子。@fig:mutu-maxent画出了这三种法则。
:::

::: figure fig:mutu-maxent {fig=p5-mutu-maxent width=1.0 panels=3}
平均值为$2.5$、$3.5$和$4.5$时，骰子六个面上的最大熵法则。在每幅图中，相邻两面的概率之比是常数：$0.690$、$1$和$1.449$。熵分别是$2.328$、$2.585$和$2.328$。
:::

同样的形式也出现在物理中。如果$f(x)$是状态$x$的能量，而且平均能量已知，那么最大熵法则就是在正温度下$\lambda$取负值的吉布斯法则$2^{\lambda f(x)}/Z$。这种方法只是一种选择法则的规则，并不能证明骰子具有这些概率。

## 凸集中的最近法则

对于在 $m$ 字母上的均匀分布 $u$，$D(p \,\Vert\, u) = \log m - H(p)$。因此，最大熵法则就是距离 $u$ 最近的法则，以散度为度量。我们现在将 $u$ 替换为任意法则 $q$，并将均值替换为任意闭凸法则集 $C$。凸性意味着对于任意两个法则 $C$，其所有混合分布均包含在内。闭性意味着 $C$ 中的序列极限仍属于 $C$。

::: theorem thm:mutu-projection (最近的法则) {lean="none: not in Mathlib"}
设$q$是$\mathcal{X}$上的法则，设$C$是$\mathcal{X}$上的闭凸法则集合，而且它包含一条与$q$有有限散度的法则。那么恰好存在一条法则$p^* \in C$，使得$D(p \,\Vert\, q)$在$p \in C$上的取值最小。它是$q$在$C$上的**信息投影**。对所有$p \in C$，
$$ D(p \,\Vert\, q) \ge D(p \,\Vert\, p^*) + D(p^* \,\Vert\, q) . $$ {#eq:mutu-pythagoras}
:::

::: proof
*存在性。* 设$S$为$q$的支撑，设$C_S$为$C$中在$S$外取值为$0$的法则的集合。这些正是与$q$有有限散度的$C$，所以$C_S$非空。它在$\mathbb{R}^{\mathcal{X}}$中闭且有界，因此由@thm:cpt-heine-borel知它是紧集。在$C_S$上，函数
$$ D(p \,\Vert\, q) = \sum_{x \in S} \Big( p(x) \log p(x) + p(x) \log \frac1{q(x)} \Big) $$
是连续的，因为$t \log t$在$[0, 1]$上连续。在$t = 0$处，它是极限$t \log t \to 0$。由@thm:mcont-extreme-value知，它在$C_S$上取得最小值，设在$p^*$处。其他属于$C$的法则，其散度为$\infty$。

*唯一性。* 函数$t \log t$在$[0, 1]$上严格凸：它在该区间上连续，且导数$\log t + \frac1{\ln 2}$在$(0, 1]$上严格递增。所以，对$C_S$中两条不同的法则，它们的中点到$q$的散度小于两条法则各自散度的平均值。如果有两条不同的法则都取最小值，那么它们的中点会更好，而且这个中点属于$C$。

*支撑。* 设$p \in C$。如果$D(p \,\Vert\, q) = \infty$，那么@eq:mutu-pythagoras成立。设它是有限值，于是$p \in C_S$。对$0 \le t \le 1$，法则$p_t = (1 - t) p^* + t p$属于$C_S$。令$g(t) = D(p_t \,\Vert\, q)$。那么对所有$t$都有$g(t) \ge g(0)$。我们考察商$\frac{g(t) - g(0)}t$，让$t \to 0$，一次看一个位置$x \in S$。

一个满足$p^*(x) > 0$的位置，给出一个关于$t$的函数，它在$0$处可导，导数为$(p(x) - p^*(x)) \big( \log \frac{p^*(x)}{q(x)} + \frac1{\ln 2} \big)$。一个满足$p^*(x) = 0 < p(x)$的位置给出项$t p(x) \log \frac{t p(x)}{q(x)}$。除以$t$后，它趋于$-\infty$。一个满足$p^*(x) = p(x) = 0$的位置给出$0$。如果存在一个满足$p^*(x) = 0 < p(x)$的位置，该商就会趋于$-\infty$，而且当$t$很小时，有$g(t) < g(0)$。这是不可能的。所以只在$p^*(x) > 0$成立的地方才有$p(x) > 0$，并且$D(p \,\Vert\, p^*) < \infty$。

*不等式。* 这个商从不取负值，所以它的极限也不为负。含有$\frac1{\ln 2}$的项加起来是$0$，因为$p$和$p^*$的和相同。因此
$$ 0 \le \sum_{x : p^*(x) > 0} (p(x) - p^*(x)) \log \frac{p^*(x)}{q(x)} . $$ {#eq:mutu-projection-derivative}
含有$p^*(x)$的部分是$D(p^* \,\Vert\, q)$。在含有$p(x)$的部分中，当$p(x) > 0$时写成$\frac{p^*(x)}{q(x)} = \frac{p(x)}{q(x)} \big/ \frac{p(x)}{p^*(x)}$。所有求和都是有限的，这部分是$D(p \,\Vert\, q) - D(p \,\Vert\, p^*)$。所以@eq:mutu-projection-derivative的右边是$D(p \,\Vert\, q) - D(p \,\Vert\, p^*) - D(p^* \,\Vert\, q)$。
:::

这个不等式的形式与关于三个距离的规则相同，其中三个角中至少有一个不小于$90$度，而$D$表示一个距离的平方。

::: example ex:mutu-projection (平均值至少为4.5的骰子)
设$q = u$为公平骰子，设$C$为均值至少为$4.5$的法则集合。设$p^*$为@ex:mutu-die的法则。对于均值为$\alpha \ge 4.5$的$p \in C$，命题@thm:mutu-max-entropy的证明第一行给出$D(p \,\Vert\, u) - D(p \,\Vert\, p^*) = \log 6 - \log Z + \lambda \alpha$。由于$\lambda > 0$，这至少为$\log 6 - \log Z + 4.5 \lambda = D(p^* \,\Vert\, u)$。因此最接近的法则为$p^*$，其值为$D(p^* \,\Vert\, u) = 2.585 - 2.328 = 0.257$。

取那个永远是六点的骰子。它属于$C$，且$D(p \,\Vert\, u) = 2.585$和$D(p \,\Vert\, p^*) = 1.525$。不等式给出$2.585 \ge 1.525 + 0.257$。对于在$4$和$5$上取$\frac12$的法则，它的平均值正好是$4.5$，两边相等：$1.585 = 1.328 + 0.257$。
:::

这个投影也回答了关于样本的一个问题。如果公平骰子掷$n$次，而且平均值至少为$4.5$，那么这个稀有事件的概率为$2^{-0.257 n}$，只差更低阶的因子。P3用桑诺定理证明了这一点。如果这个事件发生，那么各个面出现的相对次数接近$p^*$，其概率趋于$1$。我们不证明这第二个事实。第四章统计字母数给定的单词的个数。

::: check chk:mutu-max-entropy
1. 字母的取值属于$\{0, 1, 2\}$，平均值为$1$。哪条法则的熵最大？如果平均值是$2$呢，哪条法则的熵最大？
2. 在所有关于比特对的法则中，满足$\mathbb{P}(X = 1) = a$和$\mathbb{P}(Y = 1) = b$的哪一条熵最大？
3. 证明 @thm:mutu-projection 时，在哪里用到了 $C$ 是凸的这一性质？
:::

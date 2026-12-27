---
title: 两个分布的分歧
---

在@eq:mutu-cost中，错误信念的代价是硬币两面的两项之和。同样的和也适用于每个有限集合。

如同第1章一样，我们约定$0 \log 0 = 0$。我们还对每个$t \ge 0$约定$0 \log \frac0t = 0$，对$s > 0$约定$s \log \frac s0 = \infty$。最后一条规则说明，信念可能错得无穷多：它对某件确实会发生的事给出的概率是$0$。

::: definition def:mutu-divergence (两个分布的分歧) {lean="none: Mathlib has it for finite measures and in nats as InformationTheory.klDiv"}
设$p$和$q$是有限集$\mathcal{X}$上的分布。两个分布的**分歧** $p$ 和 $q$ 是
$$ D(p \,\Vert\, q) = \sum_{x \in \mathcal{X}} p(x) \log \frac{p(x)}{q(x)} . $$ {#eq:mutu-divergence}
它是 $\infty$ 当且仅当存在一个 $x$ 且满足 $q(x) = 0 < p(x)$，且当不存在这样的 $x$ 时，它是有限数。对于两个概率分别为 $a$ 和 $b$ 的硬币，我们写作
$$ d(a \,\Vert\, b) = a \log \frac ab + (1 - a) \log \frac{1 - a}{1 - b} . $$ {#eq:mutu-two-coins}
:::

第一个分布是真实分布，第二个是信念。顺序很重要。

这种分歧有许多名称。在P2中它叫Kullback-Leibler散度，在P3中叫相对熵，而P8讨论的是一个叫熵的量。这几卷都用自然对数。因此，它们的数值是这里的数值乘以$\ln 2 = 0.693$。

::: example ex:mutu-two-coins (玩家的两个错误)
@sec:mutu-opening中的两个代价是$d(0.5 \,\Vert\, 0.9) = 0.737$和$d(0.9 \,\Vert\, 0.5) = 0.531$。当信念是公平硬币时，@eq:mutu-two-coins等于$d(a \,\Vert\, \frac12) = 1 - h(a)$，也就是一枚硬币的熵$h(a)$。所以$d(a \,\Vert\, \frac12)$至多为$1$。另一个方向没有上界：当$b \to 0$或$b \to 1$时，$d(\frac12 \,\Vert\, b)$趋于$\infty$。@fig:mutu-divergence同时展示了这两点。
:::

::: figure fig:mutu-divergence {fig=p5-mutu-divergence width=1.0 panels=2}
左图：硬币公平，信念为$b$时，代价$d(0.5 \,\Vert\, b)$。当$b = 0.5$时它为$0$，并且两端都无限增长。右图：正面的真实概率为$a$，信念是公平硬币时，代价$d(a \,\Vert\, 0.5)$。它不超过$1$。两个点表示玩家的两个错误，分别为$0.737$和$0.531$。
:::

熵衡量知道分布的玩家付出的代价，分歧则是错误信念额外增加的部分。如果 $D(p \,\Vert\, q) < \infty$，我们可以把商的对数拆开，于是
$$ \sum_{x : p(x) > 0} p(x) \log \frac1{q(x)} = H(p) + D(p \,\Vert\, q) . $$ {#eq:mutu-cross}
在八个字母的例子中，这是$4.25 = 3 + 1.25$。

## 分歧永不为负

::: theorem thm:mutu-nonnegative (分歧永不为负) {lean="none: Mathlib has the case of equality as InformationTheory.klDiv_eq_zero_iff"}
对$\mathcal{X}$上的任意两个分布$p$和$q$，有$D(p \,\Vert\, q) \ge 0$，取等号当且仅当$p = q$。
:::

::: proof
若$D(p \,\Vert\, q) = \infty$，则$p(x) > 0 = q(x)$对某个$x$成立。因此$p \ne q$，且不等式是严格的。令$D(p \,\Vert\, q) < \infty$。则两个求和式在
$$ D(p \,\Vert\, q) = \sum_{x : p(x) > 0} p(x) \log \frac1{q(x)} - \sum_{x : p(x) > 0} p(x) \log \frac1{p(x)} $$
是有限的。由@lem:entr-gibbs可知，第一个和至少等于第二个和，且二者相等当且仅当$q = p$。
:::

所以，正确的信念是唯一不花代价的。对$m$个字母上的均匀分布$u$，有$D(p \,\Vert\, u) = \log m - H(p)$。这个定理再次说明$H(p) \le \log m$，并指出了差在哪里：与均匀分布的分歧。

## 对数和不等式

本章的许多不等式，都比较若干项$a_i \log(a_i/b_i)$的和与把总量合在一起算出的一个项。取$a = (3, 1)$和$b = (1, 1)$。各项之和是$3 \log 3 + 0 = 4.755$。先把总量相加得到$4 \log \frac42 = 4$。先合并再取商，会损失一些值。

::: lemma lem:mutu-log-sum (对数和不等式) {lean="none: a new tie, two terms are the Lean exercise of this chapter"}
设$a_1, \ldots, a_n$和$b_1, \ldots, b_n$为非负数，其和分别为$a$和$b$。**对数和不等式**是
$$ \sum_{i=1}^n a_i \log \frac{a_i}{b_i} \ge a \log \frac ab . $$ {#eq:mutu-log-sum}
取等号当且仅当$a_i b = b_i a$对所有$i$成立。这包括两边都是$\infty$的情形。
:::

::: proof
设 $a = 0$。则所有 $a_i$均为 $0$，两边皆为 $0$，且 $a_i b = 0 = b_i a$。

设 $a > 0$ 和 $b = 0$。则所有$b_i$都为$0$，且至少有一个$a_i$为正。两边都是$\infty$，且$a_i b = 0 = b_i a$对所有$i$成立。

设 $a > 0$ 和 $b > 0$。则$p_i = a_i/a$和$q_i = b_i/b$是两个分布。若对某个$i$有$b_i = 0 < a_i$，左边为$\infty$，右边是有限数。此时如我们所声称，$a_i b > 0 = b_i a$。若不存在这样的$i$，则所有项都是有限的。对$a_i > 0$，有$\log \frac{a_i}{b_i} = \log \frac{p_i}{q_i} + \log \frac ab$，所以
$$ \sum_{i=1}^n a_i \log \frac{a_i}{b_i} = a \, D(p \,\Vert\, q) + a \log \frac ab . $$
由@thm:mutu-nonnegative可知，这至少为$a \log \frac ab$，当且仅当$p = q$时取等。这意味着$a_i b = b_i a$对所有$i$成立。
:::

在例题中，$D(p \,\Vert\, q)$是$(\frac34, \frac14)$相对于$(\frac12, \frac12)$的分歧，等于$0.189$。差值为$4 \cdot 0.189 = 0.755$。

## 链式法则

设$p$和$q$是数对$(x, y)$上的分布。我们分两步比较它们：先比较$x$的分布，再比较给定$x$时$y$的分布。记$p(x, y) = p_1(x) V_x(y)$和$q(x, y) = q_1(x) W_x(y)$。这里$p_1$和$q_1$是$\mathcal{X}$上的边缘分布，$V_x$和$W_x$是条件分布。若$p_1(x) = 0$或$q_1(x) = 0$，则$V_x$或$W_x$可以是任意分布。

::: proposition prop:mutu-divergence-chain (散度的链式法则) {lean="none: Mathlib has a form for kernels as InformationTheory.klDiv_compProd_eq_add"}
对于上述的定律$p$和$q$在$\mathcal{X} \times \mathcal{Y}$中，
$$ D(p \,\Vert\, q) = D(p_1 \,\Vert\, q_1) + \sum_{x : p_1(x) > 0} p_1(x) \, D(V_x \,\Vert\, W_x) . $$ {#eq:mutu-divergence-chain}
两边都可能是$\infty$。特别地，对$\mathcal{X}$上的分布$p$和$q$以及$n \ge 1$，有$D(p^n \,\Vert\, q^n) = n D(p \,\Vert\, q)$。
:::

::: proof
若对某个$x$有$q_1(x) = 0 < p_1(x)$，则$D(p_1 \,\Vert\, q_1) = \infty$。某个$y$满足$p(x, y) > 0 = q(x, y)$，所以左边也是$\infty$。假设不存在这样的$x$。那么一个数对满足$p(x, y) > 0$时，有$q(x, y) = 0$当且仅当$W_x(y) = 0 < V_x(y)$。所以这时两边也同时为$\infty$。

在其余情况下所有项都是有限的。对于$p(x, y) > 0$我们有
$$ \log \frac{p(x, y)}{q(x, y)} = \log \frac{p_1(x)}{q_1(x)} + \log \frac{V_x(y)}{W_x(y)} . $$
乘以$p_1(x) V_x(y)$，并对所有数对求和。由于$\sum_y V_x(y) = 1$，第一部分得到$D(p_1 \,\Vert\, q_1)$。第二部分得到@eq:mutu-divergence-chain中的和。

对于$p^n$和$q^n$，最后一个样本与前$n - 1$个样本相互独立。因此，对每个长度为$n - 1$的词$x$，有$V_x = p$和$W_x = q$，以及$D(p^n \,\Vert\, q^n) = D(p^{n-1} \,\Vert\, q^{n-1}) + D(p \,\Vert\, q)$。对$n$进行归纳可得结论。
:::

所以第一位玩家抛$100$次，要付出$100 \cdot 0.737 = 73.7$次翻倍的代价，如@sec:mutu-opening所述。

## 它不是度量

::: pitfall pit:mutu-metric (散度不是一个距离)
散度对两种不同的法则为正，对相同的法则为$0$。距离需要更多。它不具备对称性：$0.737$与$0.531$在@ex:mutu-two-coins中。三角不等式也失效。对于概率$0.5$、$0.7$和$0.9$，我们有
$$ d(0.5 \,\Vert\, 0.7) + d(0.7 \,\Vert\, 0.9) = 0.1258 + 0.2217 = 0.3475 < 0.7370 = d(0.5 \,\Vert\, 0.9) . $$
两个小错误叠加所产生的代价，可能超过每个错误价格的两倍。更恰当的比较是距离的平方：一步走双倍远，其代价大约是四倍。@sec:mutu-pinsker和@sec:mutu-max-entropy使这一说法精确化。
:::

::: check chk:mutu-divergence
1. 对$p = (\frac12, \frac12, 0)$和$q = (\frac14, \frac14, \frac12)$计算$D(p \,\Vert\, q)$和$D(q \,\Vert\, p)$。
2. 设$p$是$\mathcal{X}$上的分布，设$A$是一个集合，满足$p(A) > 0$，并规定当$x \in A$时$p_A(x) = p(x)/p(A)$，其他情形$p_A(x) = 0$。计算$D(p_A \,\Vert\, p)$。
3. 对哪些非负数，取$b_1 = \cdots = b_n = 1$时对数和不等式成立等号？
:::

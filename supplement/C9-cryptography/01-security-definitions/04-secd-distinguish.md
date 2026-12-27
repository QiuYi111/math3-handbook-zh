---
title: 区分两种分布
---

一台机器应当产生由均匀比特组成的密钥串，但它的每个比特以概率$0.6$为 1。你得到一条 100 比特的串，它要么来自这台机器，要么来自一枚均匀硬币。当这条串有 56 个或更多的 1 时，你说“机器”。你有多常是正确的，另一条规则能做得更好吗？

::: definition def:secd-distinguisher (区分器)
设$X$和$Y$是取值于有限集$S$的随机变量。**区分器**$\mathcal{D}$是一个概率算法，它得到一个$S$中的元素并返回一个比特。它知道$X$和$Y$的分布，并看到其中一个取值的一个样本。它自身的随机选择与这个取值独立。它的优势为
$$ \mathrm{Adv}(\mathcal{D}) = \lvert \Pr[\mathcal{D}(X) = 1] - \Pr[\mathcal{D}(Y) = 1] \rvert . $$ {#eq:secd-distinguisher}
:::

这是两个世界的形式。由@prop:secd-two-forms，凡是按$\mathcal{D}$猜测世界的，其优势是这个数的一半。

::: proposition prop:secd-tv-optimal (最优区分器)
$X$与$Y$之间区分器的最大优势是总变差距离
$$ \Delta(X, Y) = \frac12 \sum_{x \in S} \lvert \Pr[X = x] - \Pr[Y = x] \rvert . $$ {#eq:secd-tv}
它由恰好在集合$B = \{x : \Pr[X = x] > \Pr[Y = x]\}$上返回 1 的区分器达到。
:::

::: proof
令$d(x) = \Pr[X = x] - \Pr[Y = x]$，$r(x) = \Pr[\mathcal{D}(x) = 1]$。$\mathcal{D}$的选择与它的输入无关，因此
$$ \Pr[\mathcal{D}(X) = 1] - \Pr[\mathcal{D}(Y) = 1] = \sum_{x \in S} r(x)\, d(x) . $$
由于$0 \le r(x) \le 1$，这个和至多为$\sum_{x \in B} d(x)$，而由@prop:markov-tv-formula可知它是$\Delta(X, Y)$。它至少等于负的$d(x)$之和。所有$d(x)$之和为 0，所以这个和是$-\Delta(X, Y)$。这使每个优势都以$\Delta(X, Y)$为界。对于$B$上的$r = 1$以及别处的$r = 0$，第一个界取等号。
:::

::: algorithm alg:secd-distinguish (两个有限分布的最佳区分器)
1. 输入：对所有$x \in S$，$X$的概率为$p(x)$，$Y$的概率为$q(x)$
2. $B := \emptyset$和$\delta := 0$
3. 对每个$x \in S$：
4. 若$p(x) > q(x)$，则将$x$放入$B$，并将$p(x) - q(x)$加到$\delta$，得到$\quad$
5. 返回$B$和$\delta$，其中该区分器在$B$上输出 1，其优势为$\delta = \Delta(X, Y)$
:::

```go file=examples/C9/games/games.go region=distinguish
// Best returns the set where the law p is larger than the law q, and
// the advantage p(set) - q(set) of the adversary that says 1 on it.
func Best(p, q []float64) (set []bool, advantage float64) {
    set = make([]bool, len(p))
    for x := range p {
        if p[x] > q[x] {
            set[x] = true
            advantage += p[x] - q[x]
        }
    }
    return set, advantage
}
```

::: example ex:secd-biased (有偏填充)
设$X$为$n$个独立比特，且$\Pr[1] = 0.6$，并设$Y$为$n$个公平比特。一个有$j$个 1 的字，其概率为$0.6^j\, 0.4^{n - j}$和$2^{-n}$。因此$B$只取决于$j$：它包含有较多个 1 的字。对于$n = 10$，它是含有 6 个或更多 1 的字的集合，如@fig:secd-tv所示。对于$n = 100$，它从 56 个 1 开始，所以你的规则是最优的。距离在 1 个比特时为$0.1$，在 10 个比特时为$0.256150$，在 100 个比特时为$0.685472$。如果两个来源等可能，那么 100 个比特能让你以概率$1/2 + 0.685472/2 = 0.842736$猜对。

把有偏比特用作一个比特的填充。0 的密文以概率$0.6$为 1，1 的密文以概率$0.4$为 1。二者之差为$0.2$，单消息博弈中的优势为$0.1$。
:::

::: figure fig:secd-tv {fig=c9-secd-tv width=0.86}
10 个比特中 1 的个数，对于$\Pr[1] = 0.6$其分布为$P$，对于公平比特其分布为$U$。最佳区分器在阴影一侧输出 1，即从 6 个 1 起，那里的有偏分布更大。它的优势$0.256150$是该处各差值之和。
:::

::: proposition prop:secd-tv-map (映射不会增大距离)
设$f$是从$S$到有限集$T$的映射，且可以使用与$X$和$Y$无关的随机选择。那么$\Delta(f(X), f(Y)) \le \Delta(X, Y)$。
:::

理由很简短：凡是能区分$f(X)$和$f(Y)$的，先施加$f$，也就能区分$X$和$Y$。证明见@exr:secd-tv-map。因此，后续计算不能增加样本所显示的信息。

在@fig:secd-biased中，有偏填充与均匀分布之间的距离随长度增长。这样的距离能增长得多快？逐个替换比特，并观察中间的分布。

::: figure fig:secd-biased {fig=c9-secd-biased width=0.86}
有偏填充与均匀分布的距离随比特数$n$的变化。它在 45 个比特处超过$1/2$，在 100 个比特处为$0.685472$。陡峭的虚线是由@eq:secd-product得到的界$0.1\,n$。
:::

::: theorem thm:secd-hybrid (混合论证)
设$H_0, H_1, \ldots, H_k$在$k \ge 1$下是取值于$S$的随机变量，并设$\mathcal{D}$为一个区分器。放入$\delta_i = \Pr[\mathcal{D}(H_i) = 1] - \Pr[\mathcal{D}(H_{i-1}) = 1]$和$\delta = \Pr[\mathcal{D}(H_k) = 1] - \Pr[\mathcal{D}(H_0) = 1]$。

1. 存在一个$i$，满足$1 \le i \le k$和$\lvert \delta_i \rvert \ge \lvert \delta \rvert / k$。
2. 若$I$在$\{1, \ldots, k\}$上均匀且与其余一切独立，则$\Pr[\mathcal{D}(H_I) = 1] - \Pr[\mathcal{D}(H_{I-1}) = 1] = \delta / k$。
:::

::: proof
和$\delta_1 + \cdots + \delta_k$逐项相消得$\delta$。所以$\lvert \delta \rvert \le \sum_i \lvert \delta_i \rvert$，并且如果每个$\lvert \delta_i \rvert$都低于$\lvert \delta \rvert / k$，则该和将低于$\lvert \delta \rvert$。这就证明了 1。由全概率公式，2 的左边为$\frac1k \sum_i \delta_i = \delta/k$。
:::

$H_i$称为混合分布，使用它们的证明称为**混合论证**。第 1 部分没有指出哪一步对$\mathcal{D}$有利。第 2 部分不需要这样的知识，下一个结果会用到它。

::: corollary cor:secd-many-samples (多个样本)
设$X$和$Y$是算法可以采样的随机变量。设$\mathcal{D}$是$X$的$k$个独立副本与$Y$的$k$个独立副本之间的区分器。那么存在$X$和$Y$之间的区分器$\mathcal{B}$，满足$\mathrm{Adv}(\mathcal{B}) = \mathrm{Adv}(\mathcal{D})/k$。它运行$\mathcal{D}$一次，并抽取$k - 1$个样本。特别地
$$ \Delta\bigl((X_1, \ldots, X_k), (Y_1, \ldots, Y_k)\bigr) \le k\, \Delta(X, Y) . $$ {#eq:secd-product}
:::

::: proof
设$H_i = (X_1, \ldots, X_i, Y_{i+1}, \ldots, Y_k)$的各分量相互独立。那么$H_k$只保留$X$的副本，$H_0$只保留$Y$的副本。在输入$z$上，$\mathcal{B}$从$\{1, \ldots, k\}$中均匀抽取$I$，并返回$\mathcal{D}(X_1, \ldots, X_{I-1}, z, Y_{I+1}, \ldots, Y_k)$，其中其余分量由它自行采样。若$z$是$X$的一个副本，则$\mathcal{D}$的输入具有$H_I$的分布。若$z$是$Y$的一个副本，则它具有$H_{I-1}$的分布。@thm:secd-hybrid的第 2 部分给出$\mathrm{Adv}(\mathcal{B}) = \lvert \delta \rvert / k = \mathrm{Adv}(\mathcal{D})/k$。对于最佳的$\mathcal{D}$，@prop:secd-tv-optimal将其转化为@eq:secd-product。
:::

::: example ex:secd-hybrid (三个步骤)
取$k = 3$，它含一个偏比特$X$和一个公平比特$Y$，并设$\mathcal{D}$在至少两个 1 时输出 1。在$H_0, \ldots, H_3$上输出 1 的概率为$0.5$、$0.55$、$0.6$和$0.648$，如@fig:secd-hybrid所示。各步为$0.05$、$0.05$和$0.048$，其和为$0.148$。因此$\mathcal{B}$的优势为$0.148/3$，约为$0.0493$。单个比特的最佳区分器的优势为$0.1$。
:::

::: figure fig:secd-hybrid {fig=c9-secd-hybrid width=0.95}
三个比特的混合分布链。在$H_i$中，前$i$个比特是有偏的，其余是公平的。每个混合分布下方的数是$\mathcal{D}$输出 1 的概率，每个箭头标出其两端之差。
:::

::: pitfall pit:secd-hybrid-sampling (混合分布必须容易采样)
$\mathcal{B}$自行构造其余$k - 1$个分量。若一个分布依赖于$\mathcal{B}$不具有的秘密，这一步就会失败，混合论证也就什么都证明不了。同一隐藏密钥下的两个密文属于这种情况（@exr:secd-one-not-two）。
:::

::: check chk:secd-distinguish
1. 求$\{1, 2, 3, 4\}$上均匀的$X$与$\{1, 2, 3\}$上均匀的$Y$所对应的$\Delta(X, Y)$，以及一个最佳区分器。
2. 10 个比特的有偏填充的混合界是$10 \cdot 0.1 = 1$。真实距离是多少，为什么这并不矛盾？
3. 有个区分器，用$2^{10}$份样本来区分$X$和$Y$，优势为$2^{-20}$。根据@cor:secd-many-samples，只用一份样本时能得到什么结论？
:::

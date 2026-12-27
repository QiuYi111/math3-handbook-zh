---
title: 离散分布表
---

本章的六条法则源自一个模型，即一系列成功或失败的试验。本节将这些法则的公式汇总成一张表格，并展示它们之间的关系。最后提供一个在问题中选择适用法则的指南。

## 表格

在表中，$0 < p < 1$是成功的概率，$q = 1 - p$，$\lambda > 0$。对于超几何分布，$p = K/N$。

| 分布 | 取值$k$ | $\mathbb{P}(X = k)$ | $\mathbb{E}[X]$ | $\operatorname{Var}(X)$ |
|---|---|---|---|---|
| $\operatorname{Ber}(p)$ | $0, 1$ | $p^k q^{1-k}$ | $p$ | $pq$ |
| $\operatorname{Bin}(n, p)$ | $0, \ldots, n$ | $\binom{n}{k} p^k q^{n-k}$ | $np$ | $npq$ |
| $\operatorname{Geom}(p)$ | $1, 2, \ldots$ | $q^{k-1} p$ | $1/p$ | $q/p^2$ |
| $\operatorname{NegBin}(r, p)$ | $r, r+1, \ldots$ | $\binom{k-1}{r-1} p^r q^{k-r}$ | $r/p$ | $rq/p^2$ |
| $\operatorname{Hyp}(N, K, n)$ | $0, \ldots, n$ | $\binom{K}{k}\binom{N-K}{n-k} / \binom{N}{n}$ | $np$ | $npq \frac{N-n}{N-1}$ |
| $\operatorname{Poisson}(\lambda)$ | $0, 1, 2, \ldots$ | $e^{-\lambda} \lambda^k / k!$ | $\lambda$ | $\lambda$ |

均值与方差来自@thm:binomial-mean-variance、@prop:dl-geometric-mean-variance、@prop:dl-negative-binomial-sum、@prop:dl-hypergeometric-mean-variance和@thm:poisson-mean-variance。负二项分布的方差$rq/p^2$需要用到独立随机变量之和的方差，这将在第7章证明。第9章增加一列：每种分布的生成函数，它能一次给出所有矩。

## 定律之间的关系

@fig:dl-law-table画出了六种分布以及它们之间的联系。

::: figure fig:dl-law-table {fig=p1-law-table width=1}
六个经典离散分布定律。从一个定律指向另一个定律的实线表示：“第一个定律的独立副本之和服从第二个定律”。虚线表示：“在极限情况下，第一个定律趋近于第二个定律”。等号表示特例。
:::

1. 伯努利变量是二项分布的特例 $n = 1$： $\operatorname{Ber}(p) = \operatorname{Bin}(1, p)$。 $n$个相互独立的 $\operatorname{Ber}(p)$变量之和是 $\operatorname{Bin}(n, p)$。
2. 几何分布是负二项分布的情况 $r = 1$：$\operatorname{Geom}(p) = \operatorname{NegBin}(1, p)$。成功之间的间隔是独立且服从几何分布的，因此第 $r$ 次成功的时刻是 $r$ 个独立的 $\operatorname{Geom}(p)$ 随机变量之和。
3. 二项分布与负二项分布从两个方面描述同一组试验。设$X_n$是$n$次试验中的成功次数，$T_r$是第$r$次成功发生的时刻，则事件$\{X_n \ge r\}$与事件$\{T_r \le n\}$相同。
4. 当容器变大且$K/N \to p$（@prop:hypergeometric-binomial-limit）时，超几何分布趋于二项分布。
5. 当$n \to \infty$且$np \to \lambda$时，二项分布趋于泊松分布（@thm:poisson-limit）。
6. 若干个独立的泊松变量之和仍是泊松变量，其参数为各变量参数之和。@exr:dl-poisson-sum证明了这一点。

第3项把关于等待的问题转化为关于计数的问题。例如，骰子第3次掷出六点恰好发生在第10次投掷，当且仅当前10次投掷中至少出现3个六点。因此，$\mathbb{P}(T_3 \le 10) = \mathbb{P}(X_{10} \ge 3)$，其中$X_{10} \sim \operatorname{Bin}(10, 1/6)$，约为 0.225。

## 选择分布律

遇到一个问题时，先就实验问三个问题。

1. 试验次数是固定的，还是在等待成功出现？试验次数固定，提示使用二项分布。等待成功，提示使用几何分布或负二项分布。
2. 各次试验是否独立，且成功率相同？从小总体中不放回地抽取，各次试验不独立，这类试验服从超几何分布。
3. 试验次数是否很多、成功是否很少，以至于只知道均值？这时使用泊松分布。

::: pitfall pit:dl-wrong-law (在模型之外使用分布律)
表中的每一条分布律都是关于某个模型的定理，而不是对数据的描述。有4个孩子的家庭中，男孩数并不恰好服从$\operatorname{Bin}(4, 1/2)$：生男孩的概率接近0.51，并且会因家庭而异。使用某条分布律之前，要检查它的模型是否与实验相符。
:::

::: check chk:dl-table
1. 下列各计数分别服从哪种分布律？(a) 掷骰子直到第一次出现六点所需的投掷次数。(b) 从一手5张牌中抽到的红桃张数。(c) 一本300页的书中的印刷错误数。(d) 抛一枚硬币20次得到的正面次数。
2. 利用上表第3项，把一枚均匀硬币第2次出现正面的时间$T_2$满足$\mathbb{P}(T_2 > 5)$写成二项概率，并计算它。
3. 一个变量的均值为 4，方差为 4。它可能服从表中的哪些分布律？
:::

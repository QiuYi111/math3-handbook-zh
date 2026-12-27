---
title: 练习
---

::: exercise exr:dl-classic {level=1}
指出各部分属于哪种分布律，然后计算概率。

1. 一枚均匀硬币抛6次，至少出现2个正面。
2. 一枚均匀骰子掷10次，恰好出现4个六点。
3. 一枚均匀骰子第4次投掷时第一次出现六点。
4. $X \ge 3$，其中$X$表示一场足球比赛的进球数，建模为$\operatorname{Poisson}(1.5)$。
:::

::: exercise exr:dl-lotto-prizes {level=1}
在@ex:dl-lotto的彩票中，猜对至少3个号码的玩家即可中奖。

1. 求恰好猜对4个号码和恰好猜对5个号码的概率。
2. 求中奖的概率。
3. 利用@prop:dl-hypergeometric-mean-variance求猜对号码数的均值。
:::

::: exercise exr:dl-which-law {level=1}
给出每个随机变量的分布律及其参数，或说明为何六种分布律都不适用。

1. 从一副52张牌中发出的8张牌中的红牌数。
2. 抛硬币直到第5次出现正面为止的抛掷次数。
3. 从一个大城市中随机抽取40人，其中左撇子的人数，已知该市10%的人是左撇子。
4. 一年中落在一个国家境内的、质量超过1公斤的陨石数量。
5. 抛硬币直到第2次连续出现两个正面为止的抛掷次数。
6. 从@ex:dl-lotto的盒子中随机取出的一个灯泡是坏灯泡的指示变量。
:::

::: exercise exr:dl-typos-book {level=1}
一本书有300页。每页的印刷错误数为$\operatorname{Poisson}(0.4)$，且各页相互独立。

1. 求一页没有印刷错误的概率。
2. 求没有印刷错误的页数的分布律及其均值。
3. 求一页至少有2个印刷错误的概率。
:::

::: exercise exr:dl-binomial-indicators {level=2}
设$X = I_1 + \cdots + I_n$为$n$次独立试验中的成功次数，其中$I_i$是第$i$次试验成功的指示变量，且$\mathbb{P}(I_i = 1) = p$。

1. 利用@thm:linearity-expectation证明$\mathbb{E}[X] = np$。
2. 证明对$i \ne j$和$\mathbb{E}[I_i^2] = p$，有$\mathbb{E}[I_i I_j] = p^2$。
3. 展开$X^2$，证明$\operatorname{Var}(X) = np(1-p)$。并与@thm:binomial-mean-variance的证明作比较。
:::

::: exercise exr:dl-memoryless-characterization {level=2}
设$N$是取值于$\{1, 2, 3, \ldots\}$的随机变量，且$\mathbb{P}(N > 1) < 1$。假设$N$具有无记忆性：对所有满足$\mathbb{P}(N > m) > 0$的$m, n \ge 0$，有$\mathbb{P}(N > m + n \mid N > m) = \mathbb{P}(N > n)$。

1. 设$q = \mathbb{P}(N > 1)$。证明对所有$n \ge 0$，$\mathbb{P}(N > n) = q^n$成立。
2. 由此推出$N \sim \operatorname{Geom}(1 - q)$，其中$q = 0$的情形对应$N = 1$。
3. 证明取值于$\{0, 1, 2, \ldots\}$且满足$\mathbb{P}(N = 0) > 0$的变量不可能具有这一性质，除非它恒为0。
:::

::: exercise exr:dl-poisson-mode {level=2}
1. 设$X \sim \operatorname{Bin}(n, p)$。计算比值$\mathbb{P}(X = k) / \mathbb{P}(X = k - 1)$，并用它再证明一次@prop:dl-binomial-mode。
2. 设$X \sim \operatorname{Poisson}(\lambda)$。当$k \ge 1$固定时，求使$\mathbb{P}(X = k)$最大的$\lambda$值。
3. 一个计数服从$\operatorname{Poisson}(\lambda)$，我们观察到它的值为3。哪一个$\lambda$使这一观察最可能发生？
:::

::: exercise exr:dl-geometric-variance {level=2}
设$N \sim \operatorname{Geom}(p)$。

1. 对几何级数求导两次来求$\mathbb{E}[N(N-1)]$，并由此推出$\operatorname{Var}(N)$。
2. 利用@exr:exp-tail-moments中的公式$\mathbb{E}[N^2] = \sum_{n \ge 1} (2n - 1) \mathbb{P}(N \ge n)$再求一次$\mathbb{E}[N^2]$。
3. 当$p$满足什么条件时，$N$的标准差大于它的均值？
:::

::: exercise exr:dl-hypergeometric-symmetry {level=2}
1. 通过二项式系数的计算，证明$\operatorname{Hyp}(N, K, n)$和$\operatorname{Hyp}(N, n, K)$是同一种分布律。
2. 不用计算来解释这个等式：把$N$个球中的$K$个染成红色，并标记其中$n$个为已抽出。
3. 验证@prop:dl-hypergeometric-mean-variance中的方差公式关于$K$和$n$是对称的。
:::

::: exercise exr:dl-lean-poisson-limit {level=2 lean=true}
Mathlib 把实数$p_n$满足$n p_n \to r$时的泊松极限定理表述为定理`ProbabilityTheory.tendsto_choose_mul_pow_of_tendsto_mul_atTop`。它以$k$作为显式参数。补全证明，并把该陈述与@thm:poisson-limit作比较。书中缺少哪一个假设？

```lean
open Filter Topology ProbabilityTheory

example (p : ℕ → ℝ) (r : ℝ) (k : ℕ)
    (hr : Tendsto (fun n : ℕ => (n : ℝ) * p n) atTop (𝓝 r)) :
    Tendsto (fun n : ℕ => (n.choose k : ℝ) * p n ^ k * (1 - p n) ^ (n - k)) atTop
      (𝓝 (Real.exp (-r) * r ^ k / k.factorial)) := by
  sorry
```
:::

::: lean exr:dl-lean-poisson-limit
:::

::: exercise exr:dl-horsekick-compute {level=2 compute=true}
本习题使用程序包`examples/P1/horsekick`。

1. 在表`Deaths`上运行`Fit`和`Expected`，并核对@sec:dl-rare-events的数值。
2. 编写一个函数，计算$(\text{observed} - \text{predicted})^2 / \text{predicted}$在单元格$0$、$1$、$2$和“3 或更多”上的总和。
3. 从$\operatorname{Poisson}(0.61)$模拟 10000 组 200 个军-年的数据表，对每张表重新拟合，并计算对应的总和。这些总和中有多少比例不小于真实数据的值 0.32？这个比例说明了拟合的什么情况？
:::

::: exercise exr:dl-poisson-sum {level=3}
设$X \sim \operatorname{Poisson}(\lambda)$和$Y \sim \operatorname{Poisson}(\mu)$相互独立。

1. 证明$X + Y \sim \operatorname{Poisson}(\lambda + \mu)$。利用$\mathbb{P}(X + Y = n) = \sum_{k=0}^{n} \mathbb{P}(X = k) \mathbb{P}(Y = n - k)$和二项式定理。
2. 证明：给定$X + Y = n$时，$X$的条件分布为$\operatorname{Bin}\big(n, \frac{\lambda}{\lambda + \mu}\big)$。
3. 用@sec:dl-rare-events中的格子模型解释第1部分。
:::

::: exercise exr:dl-poisson-thinning {level=3}
一天中进入一家商店的顾客数$N$服从$\operatorname{Poisson}(\lambda)$。每位顾客以概率$p$购买商品，且各顾客是否购买相互独立，也与$N$无关。设$B$为购买者的人数，$L = N - B$为其余顾客的人数。

1. 证明$\mathbb{P}(B = b, L = l) = \mathbb{P}(N = b + l) \binom{b + l}{b} p^b (1 - p)^l$。
2. 证明$B \sim \operatorname{Poisson}(\lambda p)$、$L \sim \operatorname{Poisson}(\lambda (1 - p))$，并且$B$和$L$相互独立。
3. 解释为什么$B$与$L$的独立性出人意料。当$N$是固定数值时，这种独立性还成立吗？
:::

::: exercise exr:dl-matchbox {level=3 source=feller1968}
一个人随身带着两个火柴盒，一个口袋里放一个，每个盒子最初装有$M$根火柴。每次需要火柴时，他随机选一个口袋，每个口袋被选中的概率为$\frac12$，且与过去的选择独立。有一天，他拿起一个盒子，发现它是空的@feller1968。

1. 证明：另一个盒子里还剩$r$根火柴，其中$r = 0, 1, \ldots, M$，该事件发生的概率为$u_r = \binom{2M - r}{M} 2^{-(2M - r)}$。利用从一个口袋中取火柴的选择所服从的负二项分布。
2. 计算$M = 50$时的$u_0$。
3. 不计算求和，根据$u_r$的含义说明$\sum_r u_r = 1$。
:::

::: exercise exr:dl-binomial-parity {level=3}
设$X \sim \operatorname{Bin}(n, p)$。

1. 展开$(q + p)^n$和$(q - p)^n$，其中$q = 1 - p$，证明$\mathbb{P}(X \text{ is even}) = \frac12 \big(1 + (1 - 2p)^n\big)$。
2. 当$n \to \infty$时，对固定的$p \in (0, 1)$求极限。当$p = 1$时情况如何？
3. 设$X \sim \operatorname{Poisson}(\lambda)$。用同样的方法求$\mathbb{P}(X \text{ is even})$，并与第1部分在$p = \lambda / n$时的极限作比较。
:::

::: exercise exr:dl-horse-kicks-corps {level=4 source=bortkiewicz1898}
Bortkiewicz 汇总了10个军20年的数据@bortkiewicz1898。如果各军的风险不同，那么一个军-年的计数就是若干泊松分布律的混合。

1. 设$\Lambda$是一个随机比率，取值为$\lambda_1, \ldots, \lambda_m$，概率分别为$w_1, \ldots, w_m$。给定$\Lambda = \lambda_j$时，设$X$服从$\operatorname{Poisson}(\lambda_j)$。证明$\mathbb{E}[X] = \mathbb{E}[\Lambda]$和$\operatorname{Var}(X) = \mathbb{E}[\Lambda] + \operatorname{Var}(\Lambda)$。
2. 数据的样本均值为 0.61，样本方差为 0.6079。第1部分对各军之间风险的差异程度有什么启示？
3. 在书中或后来的相关研究中，查找 Bortkiewicz 按军和年份列出的表。对各军分别拟合泊松分布律，并讨论各军是否有差别。完整解答需要统计学课程中的检验方法，因此给出你的推理及其局限。
:::

## 讨论

- 向朋友解释：为什么马踢致死这个包含多种原因的罕见事件，其发生次数可以服从一个简单的公式？要发生什么变化，这个公式才会失效？
- 与同伴讨论：一种彩票猜对恰好3个号码即可中奖，中奖概率约为 1/57。一张售价2欧元、猜中3个号码可获10欧元的彩票，是值得买的好赌注吗？你还需要知道什么？
- 在新闻中寻找罕见事件的计数：事故、进球、地震或服务器故障。比较这些计数的均值和方差，判断泊松分布律是否适合。
- 向不懂概率的人解释：为什么第10次投掷出现第一个六点的概率不取决于之前9次没有掷出六点，以及为什么许多玩家相信它取决于。
- 小项目：统计一本书中50页的错别字数量，或稀有词的使用次数。拟合泊松分布，并将观测值与预测值列成一张表格。

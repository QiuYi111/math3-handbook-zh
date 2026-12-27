---
title: 练习
---

::: exercise exr:entr-loaded-die {level=1}
一枚有偏的骰子出现6的概率是$\frac12$，其余每个数字出现的概率是$\frac1{10}$。先根据定义计算它的熵，再用分组规则计算。它比$\log 6$低多少？
:::

::: exercise exr:entr-heads {level=1}
设$K$为公平硬币抛掷两次得到的正面数。计算$H(K)$。对三次抛掷做同样的计算。解释为什么结果小于2和3。
:::

::: exercise exr:entr-function-equality {level=1}
设$X$在$\{-2, -1, 0, 1, 2\}$上均匀分布。计算$H(X^3)$、$H(X^2)$和$H(X \mid X^2)$。然后描述这个集合上所有满足$H(X^2) = H(X)$的分布。
:::

::: exercise exr:entr-sum-pair {level=1}
设$X$和$Y$相互独立，取有限个数值。证明$H(X, X + Y) = H(X) + H(Y)$。对于两枚公平的骰子，推出$H(X \mid X + Y)$的值。
:::

::: exercise exr:entr-submodular {level=2}
用链式法则证明$H(X, Y, Z) + H(Y) \le H(X, Y) + H(Y, Z)$。等号何时成立？
:::

::: exercise exr:entr-twelve-coins {level=2}
十二枚硬币中有一枚假币，它比其他硬币轻或重。天平比较两组硬币。结果可能是“左边较重”“右边较重”或“相等”。重量的差未知，而且可以任意小。方法必须指出哪枚是假币，并说明它是轻还是重。

1. 全部24种情况的可能性相同。证明两次称量永远不够。
2. 三次称量足以完成某种方法。证明它的第一次称量必须把四枚硬币与四枚硬币进行比较。
3. 找出一种三次称量都预先固定的方法。
:::

::: exercise exr:entr-given-mean {level=2}
设$X$取值于$\{0, 1, 2, \ldots\}$，均值为$\mu > 0$。证明$H(X) \le (\mu + 1) \log (\mu + 1) - \mu \log \mu$，并找出唯一使等号成立的分布。
:::

::: exercise exr:entr-sum {level=2}
设$X$和$Y$相互独立，取有限个数值。证明$H(X + Y) \ge \max(H(X), H(Y))$。给出一对不独立的例子，满足$H(X) = H(Y) = 1$和$H(X + Y) = 0$。
:::

::: exercise exr:entr-determined {level=2}
设 $X$、$Y$ 和 $Z$ 都只有有限多个取值。

1. $H(Y \mid X) = 0$ 当且仅当存在一个函数 $f$，满足 $\mathbb{P}(Y = f(X)) = 1$。
2. 证明 $H(X \mid Z) \le H(X \mid Y) + H(Y \mid Z)$。
3. 如果$H(X \mid Y) = H(Y \mid Z) = 0$成立，第1部分和第2部分分别说明了什么？
:::

::: exercise exr:entr-transpositions {level=2}
一副牌有 $n \ge 2$ 张牌。每一步中，从 $\binom n2$ 对位置中随机选出一对，各对被选中的概率相等，然后交换这对位置上的牌。各步相互独立。设 $\Pi_t$ 为经过 $t$ 步后，从固定初始顺序开始的牌的排列顺序。

1. 证明：对每个$t \ge 1$，都有$H(\Pi_t) \le t \log \binom n2$和$H(\Pi_t) \le \log (n!/2)$。
2. 对于$n = 52$，至少需要多少步，才能使$H(\Pi_t)$大于$\log(n!/2) - 1$？
3. 现在，对$i = 1, 2, \ldots, n - 1$，把位置 $i$ 上的牌与位置 $\{i, \ldots, n\}$ 中一个均匀随机选定的位置上的牌交换，且这些选择相互独立。证明最终顺序是均匀分布的，并把选择过程的熵与 $\log n!$ 进行比较。
:::

::: exercise exr:entr-doubly-stochastic {level=2}
设$M$是定义在有限集合$\mathcal{X}$上的双随机矩阵，设$p$是定义在$\mathcal{X}$上的概率分布。

1. 证明 $H(pM) \ge H(p)$。
2. 假设对每个概率分布 $p$，都有 $H(pM) = H(p)$。证明 $M$ 每行每列恰好有一个元素为 1。
:::

::: exercise exr:entr-largest-atom {level=2}
设$X$在有限字母表中取值，设$P = \max_x p(x)$是猜中$X$的最大概率。

1. 证明 $H(X) \ge \log(1/P)$，并找出等号成立的条件。
2. 所以最佳猜测至少有$2^{-H(X)}$的概率是猜中的。证明它可能好得多：对每个数$B$，找一个概率分布，使得$P = \frac12$且$H(X) \ge B$。
:::

::: exercise exr:entr-log-moment {level=3}
设$X$在$\{1, 2, 3, \ldots\}$中取值，设其概率分布为$p$。

1. 证明：$H(X) \le 1 + 2 \, \mathbb{E}[\log X]$。因此，若 $\mathbb{E}[\log X]$ 有限，则熵也有限。
2. 对每个满足$0 < s < 1$的$s$，找一个概率分布，使得$H(X) = \infty$且$\mathbb{E}[(\log X)^s] < \infty$。
3. 设 $p(1) \ge p(2) \ge \cdots$。证明 $\mathbb{E}[\log X] \le H(X)$。用一个例子说明对 $p$ 的条件是必要的。
:::

::: exercise exr:entr-two-letters {level=3}
设$F$为每个由$p_i \ge 0$组成的列表$(p_1, \ldots, p_m)$（$m \ge 2$，其和为 1）赋一个实数。假设：$F$与列表中各项的顺序无关；$F(t, 1 - t)$是$t \in [0, 1]$的连续函数；$F(\frac12, \frac12) = 1$；且对$m \ge 3$和$s = p_1 + p_2 > 0$，
$$ F(p_1, p_2, p_3, \ldots, p_m) = F(s, p_3, \ldots, p_m) + s \, F\Big( \frac{p_1}s, \frac{p_2}s \Big) . $$
对于均匀分布，没有条件使$F$增长。分五步证明$F = H$。设$A(m)$为均匀分布的取值，满足$A(1) = 0$。

1. 证明$F(1, 0) = 0$，概率为 0 的字母可以删去，且分组规则对任意分组都成立。由此推出$A(mn) = A(m) + A(n)$。
2. 设 $\delta_n = F(\frac1n, 1 - \frac1n)$。证明 $n A(n) = \sum_{k=2}^n k \delta_k$，并推出 $A(n) - A(n - 1) \to 0$。
3. 令 $g(n) = A(n) - \log n$。证明 $g(n)/\log n \to 0$。*提示*：将 $g(n)$ 与 $g(\lfloor n/2 \rfloor)$ 进行比较。
4. 由此推出：$A(n) = \log n$对每个$n$都成立。
5. 完成证明。
:::

::: exercise exr:entr-optimal-tree {level=3}
设有一棵树生成概率分布 $p$，设 $c_k(x)$ 为深度 $k$ 处字母为 $x$ 的叶子个数。

1. 证明字母$x$会使平均翻转次数增加$\sum_{j \ge 0} t_j(x)$，其中$t_j(x) = \sum_{k > j} c_k(x) 2^{-k}$。
2. 证明 $t_j(x) \ge p(x) - 2^{-j} \lfloor 2^j p(x) \rfloor$，且仅当树是数字树时取等号。
3. 由此推出：对于 $p$，没有哪棵树的平均翻转次数比数字树更少。若平均翻转次数有限，哪些树能达到这个平均值？
:::

::: exercise exr:entr-unknown-bias {level=4 source=elias1972}
一枚硬币出现正面的概率 $p$ 未知，其中 $0 < p < 1$，且各次抛掷相互独立。以下所有方法必须对每个$p$都适用，无需改动。

1. （约翰·冯·诺依曼@vonneumann1951）连续抛两次。若为（正面，反面）则记为 0，若为（反面，正面）则记为 1，否则再抛两次。证明所得的比特是公平的，平均抛掷次数为 $\frac1{p(1-p)}$。
2. 设 $n \ge 2$。描述一种以概率 1 结束，并从包含 $n$ 个字母的字母表中均匀随机选取一个字母的方法。
3. 抛 $N$ 次硬币，设 $K$ 为正面出现的次数。在已知 $K = k$ 时，所有 $\binom Nk$ 个序列等可能。把 $\binom Nk$ 写成若干不同 2 的幂之和，把序列分成这些长度的块，若序列位于长度为 $2^j$ 的块中，则写出 $j$ 位。证明在给定比特数 $J$ 时，这些比特是公平且相互独立的。
4. 证明：$N h(p) - \log (N + 1) - 2 \le \mathbb{E}[J] \le N h(p)$。因此，当$N$较大时，该方法从每次翻转中几乎获得$h(p)$个公平的比特。*提示*：给定$K = k$时，$J$的熵至多为2，且$H(K) \le \log(N + 1)$。
:::

::: exercise exr:entr-text {level=2 compute=true}
文件`examples/P5/entropy/entropy.go`包含葛底斯堡演说，这是一段公有领域的英文文本。只统计其中的字母，不区分大小写。设$p$为全文 26 个字母频率的概率分布。

1. 计算 $H(p)$。然后计算前 25、100 和 400 个字母频率的熵。
2. 从$p$中独立抽取$n$个字母，计算其频率的熵。对$n = 25$、100、400 和 1600 各重复多次。平均误差是多少？
3. 证明对于每种概率分布$p$和每个$n$，该估计量的期望值至多为$H(p)$。
:::

::: exercise exr:entr-lean-bound {level=2 lean=true}
在 Lean 中证明@thm:entr-bounds的对数上界，对数取自然对数。有用的名称是`Real.log_le_sub_one_of_pos`和`Finset.sum_le_sum`。函数`Real.negMulLog`是$-x \ln x$。

```lean
example (n : ℕ) (p : Fin n → ℝ) (h0 : ∀ i, 0 ≤ p i) (h1 : ∑ i, p i = 1) :
    ∑ i, Real.negMulLog (p i) ≤ Real.log n := by
  sorry
```
:::

## 讨论

- **教一位同学。** 用八匹马的例子说明，为什么一匹可能获胜的马应该只被问少数问题。然后让你的同学找出一个比赛，其中方法A是最优的方法。
- **讨论。** 一则新闻很长，却说了所有人都预料到的内容。一句单词的信息可能改变你的生活。哪一种信息的熵更大？熵又遗漏了什么？
- **项目。** 与十位朋友玩“二十个问题”游戏，并记录每个物体被选择的次数。估算选择的熵。根据@exr:entr-text，你的估计是偏小还是偏大？

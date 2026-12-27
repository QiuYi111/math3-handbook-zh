---
title: 排列检验
---

秩检验的零假设分布可以事先对所有数据制成表格。排列检验则保留数值本身，并根据手头的数据计算零假设分布。可以使用任何统计量，检验水平仍保持精确。本节先证明这一点，再说明只随机抽取一部分排列也能保持检验水平精确。

## 精确检验

设$Z = (Z_1, \dots, Z_N)$为数据，$T$为一个统计量，其值越大越不利于$H_0$。在两样本问题中，$Z$先列出第一组的$m$个值，再列出第二组的$n$个值，而$T(Z)$可以是$|\bar X - \bar Y|$。

::: definition def:perm-permutation-test (排列检验)
数据$z$的排列p值是：在所有排列中，使得$T$的值至少等于观测值的比例。
$$ p(z) = \frac{1}{N!} \, \#\{\pi : T(z \circ \pi) \ge T(z)\} . $$
**排列检验**在$\alpha$水平上拒绝$H_0$当$p(z) \le \alpha$。
:::

::: lean def:perm-permutation-test
:::

当$T$只取决于哪些值落入哪一组时，每一种$\binom{N}{m}$分组都对应$m! \, n!$种排列，而$p(z)$就是这些分组所占的比例。p值是$T$的排列分布（@def:perm-permutation-distribution）在观测值处的上尾概率。检验水平依据的是一个计数事实。

::: lemma lem:perm-count (落在狭窄上尾中的数值很少)
设$t_1, \dots, t_M$为实数，$q_k = \frac1M \#\{j : t_j \ge t_k\}$，且$\alpha \in (0, 1)$。则$\#\{k : q_k \le \alpha\} \le \alpha M$。
:::

::: proof
若没有$q_k$不超过$\alpha$，就无需证明。否则，在所有满足$q_k \le \alpha$的$k$中，选出$k^*$使$t_k$最小。每个这样的$k$都有$t_k \ge t_{k^*}$，因此属于集合$\{j : t_j \ge t_{k^*}\}$，该集合有$M q_{k^*} \le \alpha M$个元素。
:::

::: lean lem:perm-count
:::

::: theorem thm:perm-exact-level (排列检验保持检验水平)
若$Z$在$H_0$下可交换，则对每个$\alpha \in (0, 1)$和每个统计量$T$，都有$P_{H_0}(p(Z) \le \alpha) \le \alpha$。
:::

::: proof
设$\Sigma$为均匀随机排列，且与$Z$独立。对任意事件$A$，可交换性给出$P(Z \circ \Sigma \in A) = \frac{1}{N!} \sum_\sigma P(Z \circ \sigma \in A) = P(Z \in A)$，因此$Z \circ \Sigma$与$Z$同分布。故
$$ P(p(Z) \le \alpha) = P(p(Z \circ \Sigma) \le \alpha) . $$
固定$Z$的一个取值$z$，记$t_\sigma = T(z \circ \sigma)$。当$\pi$取遍所有排列时，$\sigma \circ \pi$也取遍所有排列，所以$p(z \circ \sigma) = \frac{1}{N!} \#\{\pi : t_\pi \ge t_\sigma\}$。由@lem:perm-count（取$M = N!$），至多有$\alpha N!$个排列$\sigma$满足$p(z \circ \sigma) \le \alpha$，而$\Sigma$命中其中之一的概率至多为$\alpha$。对$Z$的分布取平均，就得到结论。
:::

::: lean thm:perm-exact-level
:::

$T$值之间允许有并列值，证明中不用任何数据模型。代价在于假设：在$H_0$下，所有$N$个值都可交换。

::: example ex:perm-beans (萨拉的豆子)
萨拉种了8株豆苗，随机选4株施肥。三周后，施肥的植株高31、32、30、28厘米，其余的高24、22、25、29厘米（高度是模拟数据，种子为7）。两组平均数之差为$30.25 - 25 = 5.25$。@fig:perm-opening列出了把这8个高度分成两组、每组4个的所有70种分法。其中有2种的分差不小于5.25：观测到的分法，以及交换28和29后得到的分法，后者的差为5.75。单侧p值为$\frac{2}{70} = 0.029$，双侧p值（用$|\bar x - \bar y|$）为$\frac{4}{70} = 0.057$。
:::

对@ex:perm-bus-rank-sum中的公交车等待时间，$T = |\bar X - \bar Y| = 0.949$。共有$\binom{27}{12} = 17\,383\,860$种分法。一个程序按第一组之和把分法列表，并用以百分之一为单位的和来索引表，它发现满足$T \ge 0.949$的分法有1 295 982种。精确p值为0.075，比秩和检验的0.041大。均值差会给少数很长的等待时间较大的权重，而它们落在哪一组是偶然的。第9章改对@ex:boot-two-sample的学生化差做置换，得到0.050，所以统计量的选择很重要，而且必须在看到数据之前确定。

## 蒙特卡洛检验

对大多数数据，$N!$太大，无法全部列出。改为抽取$B$个随机排列。

::: algorithm alg:perm-monte-carlo (一个蒙特卡洛排列检验)
1. 计算$t = T(z)$。
2. 对$b = 1, \dots, B$，用带种子的生成器抽取一个均匀随机排列$\Pi_b$，并计算$T_b = T(z \circ \Pi_b)$。
3. 返回 $\hat p = \frac{1 + \#\{b : T_b \ge t\}}{1 + B}$。
:::

```go file=examples/P2/rank/perm.go region=monte-carlo
t := stat(x, y)
z := slices.Concat(x, y)
m := len(x)
count := 0
for range B {
    rng.Shuffle(len(z), func(i, j int) { z[i], z[j] = z[j], z[i] })
    if stat(z[:m], z[m:]) >= t {
        count++
    }
}
return float64(1+count) / float64(1+B)
```

p值$\hat p$是$p(z)$的蒙特卡洛估计，其标准差$\sqrt{p(1-p)/B}$接近$p$（@thm:monte-carlo-error）。分子与分母中的1所起的作用不仅在于避免$\hat p = 0$，更在于保持显著性水平精确。

::: proposition prop:perm-monte-carlo-valid (蒙特卡洛p值是有效的)
若$Z$在$H_0$下是可交换的，且$\Pi_1, \dots, \Pi_B$是相互独立的均匀排列，与$Z$相互独立，则对任意$\alpha \in (0, 1)$和任意$B$有$P_{H_0}(\hat p \le \alpha) \le \alpha$。
:::

::: proof
设$\Sigma$为另一个均匀排列，与其余排列独立。映射$(\sigma, \pi_1, \dots, \pi_B) \mapsto (\sigma, \sigma \circ \pi_1, \dots, \sigma \circ \pi_B)$是$(B+1)$元排列组的双射。因此$\Sigma, \Sigma \circ \Pi_1, \dots, \Sigma \circ \Pi_B$相互独立且均匀分布。给定$Z$时，数值$T(Z \circ \Sigma), T(Z \circ \Sigma \circ \Pi_1), \dots, T(Z \circ \Sigma \circ \Pi_B)$是独立同分布的，因而可交换。与@thm:perm-exact-level的证明一样，$(Z \circ \Sigma, \Pi_1, \dots, \Pi_B)$与$(Z, \Pi_1, \dots, \Pi_B)$有相同的联合分布。所以$T_0 = T(Z), T_1, \dots, T_B$可交换。

现在$\hat p = \frac{1}{B+1} \#\{k : T_k \ge T_0\}$，其中$k$从0取到$B$。记$q_k$为把$T_0$换成$T_k$后同样的比例。由可交换性，对每个$k$都有$P(q_0 \le \alpha) = P(q_k \le \alpha)$，所以
$$ P(\hat p \le \alpha) = \frac{1}{B+1} E \, \#\{k : q_k \le \alpha\} \le \alpha $$
由@lem:perm-count（取$M = B + 1$）可得。
:::

::: lean prop:perm-monte-carlo-valid
:::

第9章对无并列值的可交换重复样本证明过同样的界（@prop:boot-test-level）。这里允许并列，且重复样本来自数据的排列。对公交车等待数据，$B = 999$个随机分法（NumPy随机数生成器，种子80）中有67个满足$T_b \ge 0.949$，得到$\hat p = \frac{68}{1000} = 0.068$。@fig:perm-mc-pvalue展示了随着$B$增大，$\hat p$如何稳定在精确值0.075附近。

::: figure fig:perm-mc-pvalue {fig=p2-perm-mc-pvalue width=0.68}
用20 000个随机分法的一次运行（种子80），在对数刻度上画出公交数据的蒙特卡洛p值随随机分法数$B$的变化。图中的带状区域是精确p值0.0746加减两个标准差$\sqrt{p(1-p)/B}$。
:::

::: pitfall pit:perm-unequal-spread (均值相等不等于可交换)
$|\bar X - \bar Y|$的排列检验在$H_0$条件下两分布相等时是精确的。如果问题是均值是否相等而方差可能不同，则在$H_0$下这些值不可交换。此时显著性水平可能远离$\alpha$，当较小组方差较大时尤其如此。针对此类问题应使用专门设计用于方差不等的检验方法。第6章的Welch检验和第9章的自助检验是两种例子。
:::

::: check chk:perm-permutation
1. 样本 $x = (5, 7)$ 和 $y = (1, 2)$。列出全部分法（共6种），并求$\bar x - \bar y$的单侧排列p值。
2. 用$B = 19$，$\hat p$的最小可能值是多少？
3. 一个蒙特卡洛检验取$B = 999$得到$\hat p = 0.04$。求$\hat p$作为$p(z)$的估计的标准差。
:::

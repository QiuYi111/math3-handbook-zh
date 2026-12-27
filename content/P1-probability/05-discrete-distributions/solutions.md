---
title: 答案与解法
---

## 自测

::: answer chk:dl-binomial
1. 六的个数是 $\operatorname{Bin}(6, \frac16)$。所以 $\mathbb{P}(X = 2) = \binom62 \frac{1}{36} \big(\frac56\big)^4 = \frac{9375}{46656} \approx 0.201$，平均数是 $6 \cdot \frac16 = 1$。
2. 4次投掷中至少出现一个六的概率是$1 - (\frac56)^4 \approx 0.518$。两枚骰子投24次，至少出现一次两个六的概率是$1 - (\frac{35}{36})^{24} \approx 0.491$。前者更可能。
3. $n - X$计算失败次数。每次试验以概率$1 - p$出现失败，且相互独立，因此$n - X \sim \operatorname{Bin}(n, 1 - p)$。在公式中，$\mathbb{P}(n - X = k) = \binom{n}{n-k} p^{n-k} (1-p)^k$，且$\binom{n}{n-k} = \binom{n}{k}$。
:::

::: answer chk:dl-geometric
1. 第一次失误是$\operatorname{Geom}(0.2)$。所以概率是$0.8^4 \cdot 0.2 = 0.08192$，期望是$1/0.2 = 5$次投掷。
2. 由@thm:geometric-memoryless，$\mathbb{P}(T > 10 \mid T > 4) = \mathbb{P}(T > 6) = (1 - p)^6$。亦有$\mathbb{P}(T \text{ is even}) = \sum_{j \ge 1} (1 - p)^{2j - 1} p = \frac{p(1 - p)}{1 - (1 - p)^2} = \frac{1 - p}{2 - p}$。
3. 用$r = 1$，$\binom{n - 1}{0} p (1 - p)^{n - 1} = (1 - p)^{n-1} p$代入$n \ge 1$，得到几何概率。
:::

::: answer chk:dl-hypergeometric
1. 女性人数是$\operatorname{Hyp}(10, 6, 4)$。因此$\mathbb{P}(X = 2) = \binom62 \binom42 / \binom{10}{4} = \frac{90}{210} = \frac37 \approx 0.429$，均值是$4 \cdot \frac{6}{10} = 2.4$。
2. 抽到的 A 的张数是$\operatorname{Hyp}(52, 4, 13)$，其中$p = \frac{1}{13}$。均值是$13 \cdot \frac{1}{13} = 1$，方差是$13 \cdot \frac{1}{13} \cdot \frac{12}{13} \cdot \frac{39}{51} = \frac{12}{17} \approx 0.706$。
3. 如果我们画出所有$N$个球，就画出了所有$K$个红球。因此，$X = K$对每个结果成立。
:::

::: answer chk:dl-poisson
1. $\mathbb{P}(X = 0) = e^{-3} \approx 0.050$，并且$\mathbb{P}(X \ge 2) = 1 - e^{-3}(1 + 3) \approx 0.801$。
2. 由$\lambda e^{-\lambda} = \frac{\lambda^2}{2} e^{-\lambda}$得$\lambda = 2$，因为$\lambda > 0$。于是$\operatorname{Var}(X) = 2$。
3. 均值是$1000 \cdot 0.003 = 3$。所以$\mathbb{P}(X \le 1) \approx e^{-3}(1 + 3) \approx 0.199$。二项分布的精确值约为$0.1987$。
:::

::: answer chk:dl-rare-events
1. 四页是长度为4的区间，所以错误数是$\operatorname{Poisson}(2)$。没有错误的概率是$e^{-2} \approx 0.135$，均值是2。
2. 区间$[0, 1]$和$[1, 2]$所用的时隙互不相交，最多在端点重叠一个时隙。区间$[0, 2]$和$[1, 3]$共用$[1, 2]$的时隙。在$[1, 2]$中发生很多事件时，两个计数都会变大。例如，在极限下两个计数都为0的概率是$e^{-3\lambda}$，但两个概率的乘积是$e^{-4\lambda}$。
3. $200 \big(1 - e^{-0.61}(1 + 0.61)\big) \approx 25.0$。数据中有$22 + 3 + 1 = 26$个这样的军团-年份。
:::

::: answer chk:dl-table
1. (a) $\operatorname{Geom}(\frac16)$. (b) $\operatorname{Hyp}(52, 13, 5)$. (c) 近乎 $\operatorname{Poisson}(\lambda)$，加上 $\lambda$ 本书的平均错别字数。 (d) $\operatorname{Bin}(20, \frac12)$.
2. $T_2 > 5$表示5次抛掷中至多出现一个正面。所以 $\mathbb{P}(T_2 > 5) = \mathbb{P}(X_5 \le 1) = \frac{1 + 5}{32} = \frac{3}{16}$。
3. $\operatorname{Poisson}(4)$的均值为4，方差为4。$\operatorname{NegBin}(2, \frac12)$也是如此：$r/p = 4$和$rq/p^2 = 4$。二项分布需要$q = 1$，而伯努利分布的均值至多为1。均值为4的几何分布，方差为12；超几何分布的方差小于其均值。
:::

## 练习题

::: solution exr:dl-classic
1. $\operatorname{Bin}(6, \frac12)$: $1 - \frac{1 + 6}{64} = \frac{57}{64} \approx 0.891$.
2. $\operatorname{Bin}(10, \frac16)$: $\binom{10}{4} \big(\frac16\big)^4 \big(\frac56\big)^6 \approx 0.0543$.
3. $\operatorname{Geom}(\frac16)$: $\big(\frac56\big)^3 \frac16 = \frac{125}{1296} \approx 0.0965$.
4. $\operatorname{Poisson}(1.5)$: $1 - e^{-1.5}(1 + 1.5 + 1.125) \approx 0.191$.
:::

::: solution exr:dl-lotto-prizes
1. $\mathbb{P}(X = 4) = \binom64 \binom{43}{2} / \binom{49}{6} = \frac{13\,545}{13\,983\,816} \approx 0.00097$，和 $\mathbb{P}(X = 5) = \binom65 \binom{43}{1} / \binom{49}{6} = \frac{258}{13\,983\,816} \approx 0.000018$。
2. 将$\mathbb{P}(X = 3) \approx 0.017650$、$\mathbb{P}(X = 4)$、$\mathbb{P}(X = 5)$和$\mathbb{P}(X = 6)$相加：中奖的概率约为$0.0186$，或1比54。
3. $\mathbb{E}[X] = 6 \cdot \frac{6}{49} = \frac{36}{49} \approx 0.73$.
:::

::: solution exr:dl-which-law
1. $\operatorname{Hyp}(52, 26, 8)$.
2. $\operatorname{NegBin}(5, \frac12)$.
3. 对一个有$N$人的城市来说，恰好是$\operatorname{Hyp}(N, N/10, 40)$；由@prop:hypergeometric-binomial-limit得到的近似值为$\operatorname{Bin}(40, 0.1)$。
4. 几乎$\operatorname{Poisson}(\lambda)$：存在许多可能的陨石，每种都有很小的概率。平均值$\lambda$必须来自数据。
5. 没有。在相邻位置出现“连续两个正面”的事件会共享一次抛掷，因此它们不是具有相同概率的独立试验。
6. $\operatorname{Ber}(0.05)$.
:::

::: solution exr:dl-typos-book
1. $e^{-0.4} \approx 0.670$.
2. 每页没有错别字的概率是$e^{-0.4}$，且各页相互独立。因此这样的页数是$\operatorname{Bin}(300, e^{-0.4})$，其期望值为$300 e^{-0.4} \approx 201$。
3. $1 - e^{-0.4}(1 + 0.4) \approx 0.062$.
:::

::: solution exr:dl-binomial-indicators
1. $\mathbb{E}[I_i] = \mathbb{P}(I_i = 1) = p$，所以由线性性得$\mathbb{E}[X] = np$。
2. $I_i I_j$是$\{I_i = 1\} \cap \{I_j = 1\}$的指示量。对于$i \ne j$，两个事件相互独立，因此$\mathbb{E}[I_i I_j] = p^2$。另外$I_i^2 = I_i$，所以$\mathbb{E}[I_i^2] = p$。
3. $X^2 = \sum_i I_i^2 + \sum_{i \ne j} I_i I_j$，第二个求和中有$n(n-1)$个有序对。所以$\mathbb{E}[X^2] = np + n(n-1)p^2$，且$\operatorname{Var}(X) = np + n(n-1)p^2 - n^2 p^2 = np - np^2 = np(1 - p)$。@thm:binomial-mean-variance的证明用二项式系数计算同一个和；指示函数用独立性代替了恒等式$k \binom{n}{k} = n \binom{n-1}{k-1}$。
:::

::: solution exr:dl-memoryless-characterization
1. 由条件概率的定义，当$\mathbb{P}(N > m) > 0$时，该性质给出$\mathbb{P}(N > m + n) = \mathbb{P}(N > m) \, \mathbb{P}(N > n)$。当$\mathbb{P}(N > m) = 0$时，两边都是0，因为$\{N > m + n\} \subseteq \{N > m\}$。所以该等式对所有$m, n \ge 0$成立。另外，$\mathbb{P}(N > 0) = 1$，因为$N \ge 1$。对$n$进行归纳，初始值为$m = n$，递推步骤见步骤1，可得$\mathbb{P}(N > n + 1) = \mathbb{P}(N > n) \, q = q^{n+1}$。
2. 对$n \ge 1$，$\mathbb{P}(N = n) = \mathbb{P}(N > n - 1) - \mathbb{P}(N > n) = q^{n - 1}(1 - q)$。由于$q < 1$，这就是$\operatorname{Geom}(1 - q)$。当$q = 0$时，$\mathbb{P}(N = 1) = 1$，即$\operatorname{Geom}(1)$。
3. 取$m = 0$，并假设$\mathbb{P}(N > 0) > 0$。则对每个$n$，有$\mathbb{P}(N > n) = \mathbb{P}(N > n) \, \mathbb{P}(N > 0)$。若$\mathbb{P}(N = 0) > 0$，则$\mathbb{P}(N > 0) < 1$，因此对每个$n$，有$\mathbb{P}(N > n) = 0$；结合$n = 0$，这与$\mathbb{P}(N > 0) > 0$矛盾。所以$\mathbb{P}(N > 0) = 0$，即$N = 0$以概率1成立。
:::

::: solution exr:dl-poisson-mode
1. $\frac{\mathbb{P}(X = k)}{\mathbb{P}(X = k - 1)} = \frac{\binom{n}{k}}{\binom{n}{k-1}} \cdot \frac{p}{q} = \frac{(n - k + 1) p}{k q}$。该比值恰在$(n - k + 1) p > k(1 - p)$时大于1，即当$k < (n + 1)p$时。所以概率上升到$\lfloor (n+1)p \rfloor$后再下降；当$(n + 1)p$为整数时出现平局。这就是把@prop:dl-binomial-mode中的$k + 1$换成$k$的情形。
2. $\lambda \mapsto e^{-\lambda} \lambda^k$的导数是$e^{-\lambda} \lambda^{k-1} (k - \lambda)$。它在$\lambda < k$时为正，在$\lambda > k$时为负。所以$\lambda = k$使$\mathbb{P}(X = k)$达到最大值。
3. $\lambda = 3$，由第2部分得出。这是最大似然估计的第一个例子。
:::

::: solution exr:dl-geometric-variance
1. 用$q = 1 - p$对$\sum_{n \ge 0} q^n = \frac{1}{1-q}$两次求导（@thm:power-series-differentiable）：$\sum_{n \ge 2} n(n-1) q^{n-2} = \frac{2}{(1 - q)^3}$。所以$\mathbb{E}[N(N-1)] = \sum_{n \ge 2} n(n-1) q^{n-1} p = pq \frac{2}{p^3} = \frac{2q}{p^2}$。然后$\mathbb{E}[N^2] = \frac{2q}{p^2} + \frac1p$，并$\operatorname{Var}(N) = \frac{2q}{p^2} + \frac1p - \frac{1}{p^2} = \frac{2q + p - 1}{p^2} = \frac{q}{p^2}$。
2. $\mathbb{P}(N \ge n) = q^{n-1}$所以 $\mathbb{E}[N^2] = \sum_{n \ge 1} (2n - 1) q^{n-1} = \frac{2}{p^2} - \frac1p = \frac{2 - p}{p^2}$，与第一部分相同。
3. 当$p$时，标准差$\frac{\sqrt{q}}{p}$小于均值$\frac1p$，因为$q < 1$。
:::

::: solution exr:dl-hypergeometric-symmetry
1. 用阶乘写出二项式系数：
$$ \frac{\binom{K}{k} \binom{N-K}{n-k}}{\binom{N}{n}} = \frac{K! \, (N - K)! \, n! \, (N - n)!}{k! \, (K - k)! \, (n - k)! \, (N - K - n + k)! \, N!} . $$
交换$K$和$n$时，右边不变。
2. 两个法则都计算红色且被抽出的球。一种方法是先给$K$个球上色，然后随机抽取$n$个；另一种方法是先标记$n$个球，然后随机上色$K$个。在两种情况下，这两个集合构成一个均匀随机的$K$元集与$n$元集对，因此它们的交集大小具有相同的分布。
3. 用$p = K/N$，$np(1 - p)\frac{N - n}{N - 1} = \frac{nK(N - K)(N - n)}{N^2 (N - 1)}$，其中$K$与$n$对称。
:::

::: solution exr:dl-lean-poisson-limit
该定理取数$k$和关于$n p_n$的假设，所以证明只有一行：

```lean
open Filter Topology ProbabilityTheory

example (p : ℕ → ℝ) (r : ℝ) (k : ℕ)
    (hr : Tendsto (fun n : ℕ => (n : ℝ) * p n) atTop (𝓝 r)) :
    Tendsto (fun n : ℕ => (n.choose k : ℝ) * p n ^ k * (1 - p n) ^ (n - k)) atTop
      (𝓝 (Real.exp (-r) * r ^ k / k.factorial)) := by
  exact tendsto_choose_mul_pow_of_tendsto_mul_atTop k hr
```

Mathlib中的陈述既不要求$p_n \in [0, 1]$，也不要求$r > 0$。这个极限是实数上的事实。由$n p_n \to r$可得$p_n \to 0$，所以当$n$很大时有$p_n \in [0, \frac12]$，而前几项不影响极限。书中需要$p_n \in [0, 1]$只是为了谈论分布$\operatorname{Bin}(n, p_n)$。
:::

::: solution exr:dl-horsekick-compute
1. 包中的测试`TestFit`和`TestExpected`检查数值$n = 200$、均值0.61、方差0.6079和预测计数。
2. 该包的函数`Merge`、`ChiSquare`和`Statistic`实现了这一功能。对于数据，`Statistic(Deaths, 4)`约为0.32。
3. 函数`Exceed`模拟这些表格。它用反演法抽取泊松值，对每个表格重新拟合，并计算其在4个格子上的和。用种子$(2026, 5)$模拟10000个表格，和至少为0.32的比例约为0.85。所以，85%来自真实泊松分布的表格拟合得比数据更差。数据没有理由让人怀疑泊松模型。
:::

::: hint exr:dl-poisson-sum
1. 和是 $e^{-(\lambda + \mu)} \frac{1}{n!} \sum_{k} \binom{n}{k} \lambda^k \mu^{n-k}$。
2. 用第一部分中的$\mathbb{P}(X + Y = n)$除$\mathbb{P}(X = k) \mathbb{P}(Y = n - k)$。阶乘化简后得到$\binom{n}{k}$。
3. 把时间分成若干时段，每个时段发生事件的概率为$(\lambda + \mu)/n$，并让每个事件以概率$\frac{\lambda}{\lambda + \mu}$具有类型$X$。
:::

::: hint exr:dl-poisson-thinning
1. $\{B = b, L = l\} = \{N = b + l\} \cap \{\text{exactly } b \text{ of the } b + l \text{ customers buy}\}$.
2. 写出$e^{-\lambda} = e^{-\lambda p} e^{-\lambda(1-p)}$和$\lambda^{b + l} = (\lambda p)^b (\lambda(1-p))^l / (p^b (1-p)^l)$。联合概率分解为$b$的函数乘以$l$的函数。
3. 固定$N = n$时，$B + L = n$，所以$L$是$B$的函数。因此，$B$大时，$L$就小。
:::

::: hint exr:dl-matchbox
1. 把第一个口袋称为“成功”。他在第$M + 1$次选择第一个口袋时发现第一个盒子空了，此时第二个口袋已被选择了$M - r$次。所以到此为止的选择次数是$2M - r + 1$，其中最后一次是成功。由此得到$\binom{2M - r}{M} 2^{-(2M - r + 1)}$。交换两个口袋后结论相同，且这两种情况互不相交。
2. $u_0 = \binom{100}{50} 2^{-100} \approx 0.0796$.
3. 以概率1，他会在某个时刻发现一个盒子空了，此时另一个盒子里有从0到$M$的某个数$r$。
:::

::: hint exr:dl-binomial-parity
1. $(q + p)^n + (q - p)^n = 2 \sum_{k \text{ even}} \binom{n}{k} p^k q^{n-k}$.
2. $|1 - 2p| < 1$，所以极限是$\frac12$。当$p = 1$时，$X = n$，概率根据$n$的奇偶性为1或0。
3. $\sum_{k \text{ even}} e^{-\lambda} \frac{\lambda^k}{k!} = e^{-\lambda} \cosh \lambda = \frac12(1 + e^{-2\lambda})$，和 $(1 - 2\lambda/n)^n \to e^{-2\lambda}$。
:::

::: hint exr:dl-horse-kicks-corps
1. 由@thm:poisson-mean-variance中关于每个$j$的公式，得$\mathbb{E}[X] = \sum_j w_j \lambda_j$和$\mathbb{E}[X(X - 1)] = \sum_j w_j \lambda_j^2$。第8章给出了带条件方差的通用公式。
2. 第一部分给出$\operatorname{Var}(X) \ge \mathbb{E}[X]$。样本方差略小于均值，所以数据没有显示风险存在分散的迹象。只有200个公司年的数据，不能排除存在小幅分散的可能。
3. 比较10个各含20年的均值。在共同的速率0.61下，每个均值的方差为$0.61/20$，这由@thm:poisson-mean-variance和独立变量的均值的方差（第7章）得到。试问这10个均值的分散程度是否超过这个方差。
:::

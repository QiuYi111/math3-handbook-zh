---
title: 超几何
---

一家工厂按每箱100个灯泡发货。买方从每箱中随机抽出10个灯泡测试，若10个都正常就接受该箱。某箱有5个坏灯泡。买方接受该箱的概率是多少？测试是不放回抽取：测过的灯泡不会再测。所以抽取不独立，样本中坏灯泡的数量不服从二项分布。本节给出它的分布，并说明什么时候二项分布仍是很好的近似。

## 无放回抽样

一个罐中有$N$个球，其中$K$个是红球。我们不放回地随机抽取$n \le N$个球，使每一种$n$个球的组合（共$\binom{N}{n}$种）的概率相同。令$X$表示抽到的红球数。恰好含$k$个红球的组合由$k$个红球（从$K$个红球中选）和$n - k$个其他球（从$N - K$个其他球中选）组成。所以这样的组合共有$\binom{K}{k} \binom{N-K}{n-k}$种。

::: definition def:hypergeometric (超几何分布)
设$N \ge 1$、$0 \le K \le N$和$1 \le n \le N$为整数。若随机变量$X$具有参数为$N$、$K$和$n$的**超几何分布**，则
$$ \mathbb{P}(X = k) = \frac{\binom{K}{k} \binom{N - K}{n - k}}{\binom{N}{n}} , \qquad k = 0, 1, \ldots, n , $$
依约定$\binom{a}{b} = 0$定义$b > a$。我们记作$X \sim \operatorname{Hyp}(N, K, n)$。
:::

::: lean def:hypergeometric
:::

该约定规定，当$k > K$或$n - k > N - K$时，概率为0，即当容器中某种颜色的球太少时。概率之和为1，因为按红球数量划分的$n$种球的集合相互穷尽。@fig:dl-hypergeometric-urn展示了一个容器及红球数量的分布规律。

::: figure fig:dl-hypergeometric-urn {fig=p1-hypergeometric-urn width=1}
无放回抽样。（a）容器中有 $N = 20$ 个球，其中 $K = 8$ 个是红球（深色）；图中圈出了抽取的 $n = 5$ 个球。（b）抽到红球个数的分布规律 $\operatorname{Hyp}(20, 8, 5)$（条形）和有放回抽样的分布规律 $\operatorname{Bin}(5, 0.4)$（点形）。超几何分布略窄一些。
:::

::: example ex:dl-lotto (例子：彩票和一盒灯泡)
1. 在一场彩票中，从1到49的数字中抽出6个号码，玩家选择了6个号码。玩家所选号码与中奖号码重合的数量服从分布$\operatorname{Hyp}(49, 6, 6)$：盒子中共有49个号码，其中6个被选为“红色”。恰好猜中3个号码的概率是$\binom63 \binom{43}{3} / \binom{49}{6} \approx 0.0177$，全部6个都猜中的概率是$1 / 13\,983\,816$。
2. 在灯泡盒中，样本中坏灯泡的数量服从$\operatorname{Hyp}(100, 5, 10)$。买方接受该盒子的概率为$\binom{95}{10} / \binom{100}{10} \approx 0.584$。有放回抽样时，坏灯泡数量服从$\operatorname{Bin}(10, 0.05)$，没有坏灯泡的概率为$0.95^{10} \approx 0.599$。
:::

## 均值与方差

按抽取顺序给球排列。这样，$N (N-1) \cdots (N - n + 1)$种有序抽取的结果概率相同。令$I_i$表示抽出的第$i$个球是红球的指示变量，则$X = I_1 + \cdots + I_n$。这些指示变量并不独立，但求期望的线性性质不需要独立。

::: proposition prop:dl-hypergeometric-mean-variance (超几何分布的均值和方差)
设$X \sim \operatorname{Hyp}(N, K, n)$，且设$p = K / N$。则
$$ \mathbb{E}[X] = np \qquad \text{and} \qquad \operatorname{Var}(X) = np(1 - p) \, \frac{N - n}{N - 1} , $$
其中当$N = 1$时，最后一个因子取为 1。
:::

::: proof
由对称性，抽出的第$i$个球是$N$个球中每一个的概率都相等：交换位置$1$和$i$这两个位置的角色，就把全体有序抽取一一对应到自身。因此$\mathbb{P}(I_i = 1) = K / N = p$，且由@thm:linearity-expectation得$\mathbb{E}[X] = np$。同样，对$i \ne j$，第$i$个和第$j$个球组成的有序对，是$N(N-1)$个不同球的有序对中每一个的概率都相等。因此$\mathbb{E}[I_i I_j] = \mathbb{P}(I_i = I_j = 1) = \frac{K(K-1)}{N(N-1)}$。现在$X(X - 1) = X^2 - X = \sum_{i \ne j} I_i I_j$，因为$I_i^2 = I_i$。共有$n(n-1)$个有序对满足$i \ne j$，所以
$$ \mathbb{E}[X(X-1)] = n(n-1) \frac{K(K-1)}{N(N-1)} = n(n-1) \, p \, \frac{K - 1}{N - 1} . $$
于是$\operatorname{Var}(X) = \mathbb{E}[X(X-1)] + np - n^2 p^2$。提取公因子$np$，再将其余各项的分子都化成以$N - 1$为分母的形式：
$$ \operatorname{Var}(X) = np \Big( \frac{(n - 1)(K - 1) + (N - 1) - np(N - 1)}{N - 1} \Big) . $$
当$K = pN$时，分子是$nK - n - K + 1 + N - 1 - npN + np = N - n - K + np = (N - n)(1 - p)$。这得到了公式。
:::

::: lean prop:dl-hypergeometric-mean-variance
:::

均值与有放回抽样相同。方差要乘以因子$\frac{N - n}{N - 1}$，这称为有限总体校正。无放回抽样时，每抽出一个红球，下一个抽到红球的可能性就会降低，因此红球个数的波动也更小。如果抽出全部$N$个球，该因子为 0：此时必然有$X = K$。

## 当容器很大时

如果容器里有百万个球，我们抽取十个，是否放回几乎无关紧要。下一条陈述使这一点精确化。

::: proposition prop:hypergeometric-binomial-limit (超几何分布趋近于二项分布)
固定$n \ge 1$和$0 \le k \le n$。对每个$N$，令$X_N \sim \operatorname{Hyp}(N, K_N, n)$，并假设当$N \to \infty$时$K_N / N \to p$成立。则
$$ \lim_{N \to \infty} \mathbb{P}(X_N = k) = \binom{n}{k} p^k (1 - p)^{n - k} . $$
:::

::: proof
$(a)_j = a(a-1) \cdots (a - j + 1)$表示$j$个因数的连乘积。由于$\binom{a}{j} = (a)_j / j!$，
$$ \mathbb{P}(X_N = k) = \frac{(K_N)_k}{k!} \cdot \frac{(N - K_N)_{n-k}}{(n-k)!} \cdot \frac{n!}{(N)_n} = \binom{n}{k} \frac{(K_N)_k \, (N - K_N)_{n-k}}{(N)_n} . $$
把$(N)_n$分成前$k$个因子和后$n - k$个因子。于是这个分数是$n$个比值的乘积：
$$ \prod_{i=0}^{k-1} \frac{K_N - i}{N - i} \cdot \prod_{j=0}^{n-k-1} \frac{N - K_N - j}{N - k - j} . $$
对于固定的$i$和$j$，将分子和分母同时除以$N$：第一个比值趋近于$p$，第二个比值趋近于$1 - p$。有限个收敛因子的乘积收敛于极限的乘积，即$p^k (1-p)^{n-k}$。
:::

::: lean prop:hypergeometric-binomial-limit
:::

灯泡盒的例子显示了中等大小容器的误差量级：0.584 与 0.599 相比。实践中常用的一条规则是：当样本小于容器的十分之一左右时，二项分布近似效果良好。

::: pitfall pit:dl-sampling-independence (来自总体的样本)
一项调查询问城市中的1000人，这属于不放回抽样，因此“同意”回答的数量服从超几何分布，而非二项分布。对于人口为一百万的城市，由@prop:hypergeometric-binomial-limit可知这种差异小到无关紧要。对于一个30人的班级，抽取10人的情况则不同：因子$\frac{N-n}{N-1} = \frac{20}{29}$使方差减少了近三分之一。
:::

::: check chk:dl-hypergeometric
1. 从6名女生和4名男生中随机选出一个4人委员会。求其中恰有2名女生的概率，以及女生人数的均值。
2. 从一副52张扑克牌中发出13张牌。求其中A的个数的均值和方差。
3. 不使用计算，解释为什么$\operatorname{Hyp}(N, K, N)$是常数所服从的分布。
:::

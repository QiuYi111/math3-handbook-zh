---
title: 一个划分的信息
---

设$(X, \mathcal{B}, \mu)$为概率空间。本章中的划分是指由两两不交的可测集构成的有限或可数族$\xi$，其并为$X$。这些集合称为$\xi$的胞腔，$\xi(x)$是含点$x$的胞腔。我们忽略零测集：若两个划分的胞腔在忽略零测集后相同，则它们相等；若一个集合与某个 σ-代数中的集合只差一个零测集，则该集合属于该 σ-代数。若$\xi$的每个胞腔都是$\eta$的若干胞腔之并，则划分$\eta$加细划分$\xi$。划分$\xi$与$\eta$的**并**是划分$\xi \vee \eta$，其胞腔为满足$A \in \xi$和$B \in \eta$的集合$A \cap B$。它是同时加细二者的最粗划分。@fig:kse-join给出了一个例子。

::: figure fig:kse-join {fig=n16-kse-join width=0.9 panels=3}
单位正方形的两个划分$\xi$和$\eta$，以及它们的并$\xi \vee \eta$。数字是各小格的测度，单位为$\frac1{16}$。
:::

如果我们得知随机点落在$\xi$的哪个单元中，能获得多少信息？单元越小，信息量应越大；两个独立划分的信息量应相加。函数$-\log \mu(\xi(x))$同时满足这两点。

::: definition def:kse-partition-entropy (划分的熵)
设$\mathcal{A} \subseteq \mathcal{B}$为一个σ-代数，记作$\mu(A \mid \mathcal{A}) = \mathbb{E}[1_A \mid \mathcal{A}]$。$\xi$关于$\mathcal{A}$的**信息函数**是
$$ I(\xi \mid \mathcal{A})(x) = -\log \mu(A \mid \mathcal{A})(x) \qquad \text{for } x \in A \in \xi . $$
它的积分是$\xi$在给定$\mathcal{A}$下的**条件熵**$H(\xi \mid \mathcal{A})$。当$\mathcal{A} = \{\emptyset, X\}$时，我们记$I(\xi)$为$H(\xi)$，而$H(\xi)$是划分$\xi$的**熵**。对于$\eta$的各单元之并构成的 σ-代数，我们记作$H(\xi \mid \eta)$。
:::

设$\phi(t) = -t \log t$，其中$0 < t \le 1$，且$\phi(0) = 0$。该函数在$[0, 1]$上连续、有界且严格凹，且仅在$0$和$1$处取值为$0$。满足$\mu(A \mid \mathcal{A})(x) = 0$的$x \in A$构成的集合是零测集，因此信息函数几乎处处有限。由提取已知量的规则（@thm:cexp-properties）和单调收敛定理，
$$ H(\xi \mid \mathcal{A}) = \sum_{A \in \xi} \int \phi\big( \mu(A \mid \mathcal{A}) \big) \, d\mu , \qquad H(\xi) = -\sum_{A \in \xi} \mu(A) \log \mu(A) . $$ {#eq:kse-entropy-sum}
对于可数划分，$\infty$这个值是可能的。对于第二个划分$\eta$，这给出
$$ H(\xi \mid \eta) = -\sum_{A, B} \mu(A \cap B) \log \frac{\mu(A \cap B)}{\mu(B)} . $$ {#eq:kse-conditional-sum}
对于有限概率向量$p$，我们也写作$H(p) = \sum_i \phi(p_i)$。

::: example ex:kse-coin (硬币)
第8.1节的硬币有$H(\frac12, \frac12) = \log 2 = 0.6931$、$H(\frac13, \frac13, \frac13) = \log 3 = 1.0986$和$H(0.9, 0.1) = 0.3251$。以比特表示，它们分别是$1$、$1.5850$和$0.4690$。@fig:kse-entropy-function展示了$H(p, 1 - p)$。
:::

::: figure fig:kse-entropy-function {fig=n16-kse-entropy-function width=0.7}
以比特为单位的熵$H(p, 1 - p)$，以及它在$p = 0.2$处的切线。该曲线是凹的，因此位于其每条切线之下。
:::

## 规则

::: theorem thm:kse-entropy-rules (熵的规则)
设$\xi, \eta$为划分，设$\mathcal{A} \subseteq \mathcal{C}$为$\mathcal{B}$中的σ-代数。

1. 如果$\xi$有$k$个单元格，则$0 \le H(\xi) \le \log k$，且$H(\xi) = \log k$当且仅当每个单元格的测度为$\frac1k$。
2. $I(\xi \vee \eta \mid \mathcal{A}) = I(\xi \mid \mathcal{A}) + I(\eta \mid \sigma(\xi) \vee \mathcal{A})$几乎处处成立，因此
$$ H(\xi \vee \eta \mid \mathcal{A}) = H(\xi \mid \mathcal{A}) + H(\eta \mid \sigma(\xi) \vee \mathcal{A}) . $$ {#eq:kse-chain}
3. 如果$\eta$细化$\xi$，那么$H(\xi \mid \mathcal{A}) \le H(\eta \mid \mathcal{A})$。
4. $H(\xi \mid \mathcal{C}) \le H(\xi \mid \mathcal{A})$。如果$H(\xi \mid \mathcal{A}) < \infty$，则等号成立当且仅当对每个$A \in \xi$，$\mu(A \mid \mathcal{C}) = \mu(A \mid \mathcal{A})$几乎处处成立。
5. $H(\xi \mid \mathcal{A}) = 0$ 当且仅当 $\xi$ 的每个单元格都属于 $\mathcal{A}$。
6. 如果$T$保持$\mu$，那么$I(T^{-1}\xi \mid T^{-1}\mathcal{A}) = I(\xi \mid \mathcal{A}) \circ T$，并且$H(T^{-1}\xi \mid T^{-1}\mathcal{A}) = H(\xi \mid \mathcal{A})$。
7. 设$H(\xi) < \infty$，设$\mathcal{A}_1 \subseteq \mathcal{A}_2 \subseteq \dots$，设$\mathcal{A}_\infty$为这些事件生成的σ-代数。则$H(\xi \mid \mathcal{A}_n)$递减至$H(\xi \mid \mathcal{A}_\infty)$。
:::

这里$\sigma(\xi)$是$\xi$的单元格并集构成的σ-代数，而$\sigma(\xi) \vee \mathcal{A}$是由$\sigma(\xi)$和$\mathcal{A}$生成的σ-代数。

::: proof
*第一部分.* 由于$\phi$是凹函数，所以有$\frac1k \sum_A \phi(\mu(A)) \le \phi(\frac1k) = \frac1k \log k$。由于它是严格凹函数，等号成立仅当所有$\mu(A)$都相等。

*第二部分.* 集合$\bigcup_{A \in \xi} (A \cap D_A)$满足$D_A \in \mathcal{A}$，它们构成一个σ-代数，这个σ-代数就是$\sigma(\xi) \vee \mathcal{A}$。我们断言，对任意$B \in \eta$，
$$ \mu(B \mid \sigma(\xi) \vee \mathcal{A}) = \frac{\mu(A \cap B \mid \mathcal{A})}{\mu(A \mid \mathcal{A})} \qquad \text{almost everywhere on } A \in \xi . $$ {#eq:kse-bayes}
设$g$为右端。对$D \in \mathcal{A}$，先提出已知部分：$\int_{A \cap D} g \, d\mu = \int_D g \, \mu(A \mid \mathcal{A}) \, d\mu = \int_D \mu(A \cap B \mid \mathcal{A}) \, d\mu = \mu(A \cap B \cap D)$。对$A$求和，可知$g$就是条件概率。@eq:kse-bayes的负对数即第一个结论，它的积分即第二个结论。

*第三部分.* 这里$\xi \vee \eta = \eta$，由第二部分可知，$\xi \vee \eta$的熵至少是$\xi$的熵。

*第四部分.* 固定$A \in \xi$。设$y = \mu(A \mid \mathcal{C})$，$z = \mu(A \mid \mathcal{A})$，于是$z = \mathbb{E}[y \mid \mathcal{A}]$。对$s \ge 0$和$t > 0$，令$d(s, t) = s \log \frac{s}{t} - s + t$。由微积分，$d(s, t) \ge 0$，等号成立仅当$s = t$。令$D_m = \{ z > \frac1m \} \in \mathcal{A}$。在$D_m$上，函数$\log z$有界且$\mathcal{A}$-可测，所以$\int_{D_m} y \log z \, d\mu = \int_{D_m} z \log z \, d\mu$，并且
$$ \int_{D_m} \phi(z) \, d\mu - \int_{D_m} \phi(y) \, d\mu = \int_{D_m} d(y, z) \, d\mu \ge 0 . $$
设 $m \to \infty$。在 $z = 0$ 处，我们有 $y = 0$ 几乎处处成立，因此公式在 $X$ 上成立。对 $A$ 求和得到不等式。若两个级数都有限且相等，则每个 $d(y, z)$ 的积分等于 $0$，因此 $y = z$ 几乎处处成立。

*第五部分.* 由@eq:kse-entropy-sum，熵等于$0$当且仅当每个$\mu(A \mid \mathcal{A})$只取值$0$和$1$。若$A \in \mathcal{A}$，则此条件成立。反之，设$D = \{ \mu(A \mid \mathcal{A}) = 1 \} \in \mathcal{A}$。于是$\mu(A \cap D) = \int_D \mu(A \mid \mathcal{A}) \, d\mu = \mu(D)$，$\mu(A) = \int \mu(A \mid \mathcal{A}) \, d\mu = \mu(D)$。因此$A$与$D$只相差一个零测集。

*第六部分.* 由于$T$保持$\mu$，函数$\mu(A \mid \mathcal{A}) \circ T$具有刻画$\mu(T^{-1}A \mid T^{-1}\mathcal{A})$的性质。

*第七部分.* 由第4部分，这些数递减，且都不小于$H(\xi \mid \mathcal{A}_\infty)$。对每个单元，都有$\mu(A \mid \mathcal{A}_n) \to \mu(A \mid \mathcal{A}_\infty)$几乎处处成立，依据是莱维定理（@thm:mconv-levy-upward）。由于$\phi$有界且连续，对每个$A$，$\int \phi(\mu(A \mid \mathcal{A}_n)) \, d\mu$趋于$\int \phi(\mu(A \mid \mathcal{A}_\infty)) \, d\mu$。由第4部分的证明，这些积分都不超过$\phi(\mu(A))$，并且$\sum_A \phi(\mu(A)) = H(\xi) < \infty$。因此，由级数的控制收敛定理（@thm:mct-dominated），极限与求和可以交换。
:::

把第4部分用于最小的σ-代数，得到$H(\xi \mid \eta) \le H(\xi)$，所以
$$ H(\xi \vee \eta) \le H(\xi) + H(\eta) , $$ {#eq:kse-subadditive}
当两个熵都有限时，等号成立当且仅当$\xi$和$\eta$独立。第2、3、4部分还给出
$$ H(\xi \mid \mathcal{A}) \le H(\eta \mid \mathcal{A}) + H(\xi \mid \eta) . $$ {#eq:kse-triangle}

信息的公式还有别的吗？香农要求一个有限概率向量的函数，它连续，并且当向量为$(\frac1k, \dots, \frac1k)$时，它随$k$增大而增大。第三个条件是两步选择的规则@eq:kse-chain。他证明，只有$H$的正倍数满足这三个条件[@shannon1948]。

::: check chk:kse-partitions
1. 计算@fig:kse-join的各划分的$H(\xi)$、$H(\eta)$和$H(\xi \vee \eta)$，以比特为单位。这些划分独立吗？
2. 何时有$H(\xi \mid \eta) = H(\xi \vee \eta)$？
3. 给出一个熵为无穷的可数划分。可以运用$\sum \frac{1}{n (\log n)^2}$收敛、而$\sum \frac{1}{n \log n}$发散这一事实。
:::

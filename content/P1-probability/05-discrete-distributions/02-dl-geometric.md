---
title: 几何分布与负二项分布
---

在一款棋盘游戏中，你必须掷出六点才可开始。你已经掷了六次，却始终没有出现六点。此时，六点是否“即将出现”？许多玩家都这么认为。本节将说明，这种感觉在严格意义上是错误的：剩余的等待时间与从头开始的等待时间具有相同的规律。等待时间的分布是几何分布，其“无记忆性”正是该分布的本质特征。

## 第一次成功

进行独立试验，每次试验成功的概率为$p$，其中$0 < p \le 1$，令$T$表示首次成功时的试验序号。事件$\{T = n\}$即第$1, \ldots, n - 1$次试验均失败、第$n$次试验成功。由独立性，其概率为$(1 - p)^{n-1} p$。第二章已证明$T$以概率1取有限值（@sec:cp-first-head）。

::: definition def:geometric (几何分布)
设$0 < p \le 1$。随机变量$T$具有参数$p$的**几何分布**，若
$$ \mathbb{P}(T = n) = (1 - p)^{n - 1} p , \qquad n = 1, 2, 3, \ldots $$
我们写$T \sim \operatorname{Geom}(p)$。
:::

::: lean def:geometric
:::

概率构成一个公比为$1 - p$的几何数列，因此得名。其和为$p / (1 - (1 - p)) = 1$，由几何级数@eq:ser-geometric可得。尾部也有简洁形式：$T > n$表示前$n$次试验全部失败，所以
$$ \mathbb{P}(T > n) = (1 - p)^n , \qquad n = 0, 1, 2, \ldots $$ {#eq:dl-geometric-tail}

::: proposition prop:dl-geometric-mean-variance (几何分布的均值和方差)
如果$T \sim \operatorname{Geom}(p)$，那么$\mathbb{E}[T] = \dfrac{1}{p}$和$\operatorname{Var}(T) = \dfrac{1 - p}{p^2}$。
:::

::: proof
设$q = 1 - p$。由尾部公式（@prop:tail-formula）及@eq:dl-geometric-tail，
$$ \mathbb{E}[T] = \sum_{n \ge 1} \mathbb{P}(T \ge n) = \sum_{n \ge 1} q^{n-1} = \frac{1}{1 - q} = \frac1p . $$
对于方差，将幂级数$\sum_{n \ge 0} x^n = (1 - x)^{-1}$在$(-1, 1)$上逐项求导两次（@thm:power-series-differentiable）：$\sum_{n \ge 2} n(n-1) x^{n-2} = 2 (1 - x)^{-3}$。取$x = q$，得到
$$ \mathbb{E}[T(T-1)] = \sum_{n \ge 2} n(n-1) q^{n-1} p = pq \cdot \frac{2}{p^3} = \frac{2q}{p^2} . $$
所以$\operatorname{Var}(T) = \mathbb{E}[T(T-1)] + \mathbb{E}[T] - \mathbb{E}[T]^2 = \frac{2q}{p^2} + \frac{p}{p^2} - \frac{1}{p^2} = \frac{q}{p^2}$，因为$2q + p - 1 = q$。当$p = 1$时，该命题两边分别等于1和0。
:::

::: lean prop:dl-geometric-mean-variance
:::

掷一枚均匀的骰子，平均需要6次才能首次掷出六点，等待时间的标准差是$\sqrt{30} \approx 5.5$次掷骰。波动很大：由@eq:dl-geometric-tail，12次掷骰都不出现六点的概率是$(\frac56)^{12} \approx 0.11$。

## 没有记忆

现在回到棋盘游戏。已知前$m$次投掷都没有出现六点，接下来$n$次投掷也都没有出现六点的概率是多少？

::: definition def:memoryless (无记忆的)
取值为$\{1, 2, 3, \ldots\}$中元素的随机变量$T$称为**无记忆的**，如果
$$ \mathbb{P}(T > m + n \mid T > m) = \mathbb{P}(T > n) $$
对所有满足$\mathbb{P}(T > m) > 0$的整数$m, n \ge 0$成立。
:::

::: lean def:memoryless
:::

::: theorem thm:geometric-memoryless (几何分布无记忆性)
若$T \sim \operatorname{Geom}(p)$且$0 < p < 1$，则$T$无记忆性。此外，对任意$m \ge 0$，在给定$T > m$的条件下，$T - m$的条件分布仍为$\operatorname{Geom}(p)$。
:::

::: proof
设 $q = 1 - p$。事件 $\{T > m + n\}$包含于 $\{T > m\}$，所以由 @eq:dl-geometric-tail
$$ \mathbb{P}(T > m + n \mid T > m) = \frac{\mathbb{P}(T > m + n)}{\mathbb{P}(T > m)} = \frac{q^{m+n}}{q^m} = q^n = \mathbb{P}(T > n) . $$
对于第二个命题，取 $k \ge 1$。则 $\mathbb{P}(T - m = k \mid T > m) = \mathbb{P}(T = m + k) / \mathbb{P}(T > m) = q^{m+k-1} p / q^m = q^{k-1} p$。
:::

::: lean thm:geometric-memoryless
:::

六次投掷都没有出现六点后，接下来六次投掷都不出现六点的概率是$(\frac56)^6 \approx 0.33$，与开始时相同。骰子没有记忆，每次失败后等待都会重新开始。@fig:dl-geometric用图示说明了这一点：去掉前$m$根条形，把其余条形向左移动$m$个位置，再乘以$1 / \mathbb{P}(T > m)$。结果仍是原来的分布。在$\{1, 2, 3, \ldots\}$上的分布中，只有几何分布具有这一性质（@exr:dl-memoryless-characterization）。

::: figure fig:dl-geometric {fig=p1-geometric width=1}
参数为$p = 0.3$的几何分布。(a) 概率$\mathbb{P}(T = n) = 0.7^{n-1} \cdot 0.3$；$n > 3$的条形颜色更深。(b) 深色条形向左移动3个位置，并除以$\mathbb{P}(T > 3) = 0.343$：它们给出的是在$T > 3$条件下$T - 3$的分布，且与(a)图中的条形重合。
:::

反例：汽车轮胎的寿命（以年计）。轮胎用了五年就磨损了，下一年出故障的可能性比新轮胎大。它的寿命有记忆。几何分布及其连续版本，即第6章的指数分布，适用于不会老化的事件的等待时间。例如：掷骰子掷出六点，不磨损的机器产生的缺陷，原子的衰变。

## 第 r 次成功

固定一个整数$r \ge 1$，令$N_r$表示第$r$次成功时的试验序号。于是$N_1 = T$。对$n \ge r$，事件$\{N_r = n\}$意味着前$n - 1$次试验中恰好有$r - 1$次成功，且第$n$次试验成功。这两个事件涉及不同的试验，所以相互独立，且
$$ \mathbb{P}(N_r = n) = \binom{n-1}{r-1} p^{r-1} (1 - p)^{n - r} \cdot p . $$

::: definition def:negative-binomial (负二项分布)
设$r \ge 1$为整数且$0 < p \le 1$。随机变量$N$服从参数为$r$和$p$的**负二项分布**，若
$$ \mathbb{P}(N = n) = \binom{n - 1}{r - 1} p^r (1 - p)^{n - r} , \qquad n = r, r + 1, r + 2, \ldots $$
我们写$N \sim \operatorname{NegBin}(r, p)$。
:::

::: lean def:negative-binomial
:::

为什么这些概率加起来等于1？对$n \ge r$，事件$\{N_r = n\}$互不相交，它们的并集是至少发生$r$次成功的事件。各次成功$H_1, H_2, \ldots$相互独立，且$\sum_n \mathbb{P}(H_n) = \infty$。所以由 Borel–Cantelli 第二引理（@thm:borel-cantelli-second），以概率1发生无限多次成功，该并集的概率为1。这个名称来自一个级数：恒等式$\sum_{n \ge r} \binom{n-1}{r-1} q^{n-r} = (1 - q)^{-r}$是@thm:binomial-series的负指数$-r$的二项级数。

::: proposition prop:dl-negative-binomial-sum (第 r 次成功是 r 个等待时间之和）{lean="none: this library takes the law Geom(p) of each wait as a hypothesis, and proves only the sum and its mean"}
令$G_1 = N_1$，且对$j \ge 2$，令$G_j = N_j - N_{j-1}$为相邻两次成功之间的等待时间。每个$G_j$都服从$\operatorname{Geom}(p)$分布。因此$N_r = G_1 + \cdots + G_r$，且$\mathbb{E}[N_r] = r / p$。
:::

::: proof
设$j \ge 2$，$m \ge 1$，$k \ge 1$。事件$\{N_{j-1} = m\}$只依赖前$1, \ldots, m$次试验。在给定它的条件下，$G_j = k$意味着第$m + 1, \ldots, m + k - 1$次试验失败，第$m + k$次试验成功，这一事件依赖其余试验。由独立性，$\mathbb{P}(N_{j-1} = m, \, G_j = k) = \mathbb{P}(N_{j-1} = m) \, q^{k-1} p$，其中$q = 1 - p$。对$m$求和；事件$\{N_{j-1} = m\}$的总概率为1，所以$\mathbb{P}(G_j = k) = q^{k-1} p$。和$N_r = G_1 + \cdots + G_r$逐项相消，再由线性性和@prop:dl-geometric-mean-variance得$\mathbb{E}[N_r] = r/p$。
:::

同样的论证表明，等待时间$G_1, \ldots, G_r$是相互独立的随机变量。第七章将把这一点讲清楚，并证明独立变量的方差相加。于是$\operatorname{Var}(N_r) = r (1 - p) / p^2$。@fig:dl-negative-binomial给出$r$取三个值时的分布。随着$r$增大，$r$个等待时间之和的分布更分散，呈钟形，正如二项分布那样。

::: figure fig:dl-negative-binomial {fig=p1-negative-binomial width=1}
第$r$次成功时的试验序号$\operatorname{NegBin}(r, 0.4)$的负二项分布：(a)$r = 1$，(b)$r = 3$，(c)$r = 6$。虚线标出均值$r / 0.4$。$r = 1$时该分布为几何分布。
:::

::: example ex:dl-third-six (例题：第三次六点)
将一枚均匀的骰子掷到第三次出现六点为止。恰好需要10次掷骰的概率是
$$ \mathbb{P}(N_3 = 10) = \binom{9}{2} \Big(\frac16\Big)^3 \Big(\frac56\Big)^7 = 36 \cdot \frac{5^7}{6^{10}} \approx 0.047 . $$
平均掷骰次数为$3 \cdot 6 = 18$，标准差为$\sqrt{3 \cdot \frac56 \cdot 36} = \sqrt{90} \approx 9.5$。
:::

::: pitfall pit:dl-geometric-conventions (两种约定)
有些书籍在首次成功之前计算失败次数，$T - 1$，其取值为$0, 1, 2, \ldots$，概率为$q^k p$。它的期望是$\frac{q}{p}$，而不是$\frac1p$。Mathlib 的`geometricMeasure`采用此约定。同样地，负二项分布有时也计算第$r$次成功前的失败次数。使用公式前，请确认该变量所描述的是什么内容。
:::

::: check chk:dl-geometric
1. 一名篮球运动员每次投篮罚球命中的概率为0.8，每次投篮相互独立。求第一次投失恰好发生在第五次投篮的概率，以及到第一次投失为止的平均投篮次数。
2. 设$T \sim \operatorname{Geom}(p)$。求$\mathbb{P}(T > 10 \mid T > 4)$和$\mathbb{P}(T \text{ is even})$。
3. 证明$\operatorname{NegBin}(1, p)$就是$\operatorname{Geom}(p)$。
:::

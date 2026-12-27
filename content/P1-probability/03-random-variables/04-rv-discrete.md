---
title: 离散随机变量
---

三次抛掷中出现的正面数量有四个可能值，四个数值描述其分布。第一次出现正面的抛掷次数$T$可以取无限多个值$1, 2, 3, \ldots$，但这些值可以列出，而概率列表$(1 - p)^{n-1} p$描述了$T$的分布。在两种情况下，每个概率$\mathbb{P}(X \in B)$都是对$B$中值的求和。本节将这一思想精确化。

## 概率质量函数

::: definition def:rv-discrete (离散随机变量)
一个随机变量$X$是**离散型随机变量**，当且仅有一个可数集合$S \subseteq \mathbb{R}$满足$\mathbb{P}(X \in S) = 1$。
:::

::: lean def:rv-discrete
:::

集合$S$可能是有限的，也可能是可数无限的。可数集是贝尔集，因为它可以表示为点的可数并集，而每个点$\{x\} = [x, x]$都是闭区间。因此$\mathbb{P}(X \in S)$是有意义的。

::: definition def:pmf (概率质量函数)
随机变量$X$的**概率质量函数**（pmf）是函数$p_X : \mathbb{R} \to [0, 1]$，满足$p_X(x) = \mathbb{P}(X = x)$。
:::

::: lean def:pmf
:::

由@thm:cdf-properties的第4部分可知，$p_X(x)$是$F_X$在$x$处的跳跃。下一个结论说明，对于离散随机变量，概率质量函数决定了所有的概率。

::: proposition prop:pmf-sums-to-one (概率质量函数的总和为1)
设$X$为离散随机变量，对于可数集$S$有$\mathbb{P}(X \in S) = 1$。则对$x \notin S$有$p_X(x) = 0$，
$$ \sum_{x \in S} p_X(x) = 1, \qquad \text{and} \qquad \mathbb{P}(X \in B) = \sum_{x \in B \cap S} p_X(x) \quad \text{for each Borel set } B . $$
反过来，设$S$是一个可数集合，$p : S \to [0, 1]$是一个具有$\sum_{x \in S} p(x) = 1$的函数。则存在一个离散随机变量$X$，对每个$x \in S$都有$p_X(x) = p(x)$。
:::

::: proof
对于$x \notin S$，事件$\{X = x\}$位于$\{X \notin S\}$内部，其概率为0。所以$p_X(x) = 0$。

设$B$为博雷尔集。集合$B \cap S$是可数的，事件$\{X \in B \cap S\}$是不相交事件$\{X = x\}$（$x \in B \cap S$）的并。可数可加性给出$\mathbb{P}(X \in B \cap S) = \sum_{x \in B \cap S} p_X(x)$。各项非负，所以级数的和与各项的顺序无关（N1第4章）。又$\mathbb{P}(X \in B \setminus S) \le \mathbb{P}(X \notin S) = 0$，所以$\mathbb{P}(X \in B) = \mathbb{P}(X \in B \cap S)$。取$B = \mathbb{R}$即得$\sum_{x \in S} p_X(x) = \mathbb{P}(X \in S) = 1$。

反之，第一章的@def:discrete-probability-space给出概率空间$(S, \mathcal{P}(S), \mathbb{P})$，满足$\mathbb{P}(\{x\}) = p(x)$。在其上令$X(\omega) = \omega$。在事件为全体子集的可数空间上，任何函数都是随机变量，$\mathbb{P}(X \in S) = 1$，且$\mathbb{P}(X = x) = \mathbb{P}(\{x\}) = p(x)$。
:::

::: lean prop:pmf-sums-to-one
:::

离散随机变量的分布函数是一系列跳跃之和：
$$ F_X(x) = \sum_{s \in S, \, s \le x} p_X(s) . $$
当取值能按递增顺序列出时（例如骰子），$F_X$是一幅阶梯图，见@fig:rv-cdf-discrete。

## 例子

本课程中的离散分布大多来自硬币和骰子。第五章将详细研究它们。下面先介绍四种，我们现在给它们命名，以后还会经常遇到。

::: example ex:rv-pmf-examples (四种离散分布)
1. 一次投掷，出现正面的概率为$p$：正面记$X = 1$，反面记$X = 0$，则$p_X(1) = p$和$p_X(0) = 1 - p$。这是参数为$p$的伯努利分布。
2. 在$n$次独立抛掷中正面的个数$X$，每次出现正面的概率为$p$。每个有$k$个正面的序列概率为$p^k (1 - p)^{n-k}$，这样的序列共有$\binom{n}{k}$个，所以
$$ p_X(k) = \binom{n}{k} p^k (1 - p)^{n-k}, \qquad k = 0, 1, \ldots, n . $$
二项式定理给出 $\sum_k p_X(k) = (p + (1 - p))^n = 1$。这是二项分布。@fig:rv-pmf-bars(a) 展示了当 $n = 4$ 和 $p = \frac12$ 时的情况。
3. 第一次出现正面的抛掷次数$T$，有$p_T(n) = (1 - p)^{n-1} p$对$n \ge 1$成立。几何级数给出$\sum_{n \ge 1} (1 - p)^{n-1} p = \frac{p}{1 - (1 - p)} = 1$。这就是几何分布。图@fig:rv-pmf-bars(b)展示了$p = \frac12$的情形。
4. 对于$\lambda > 0$，函数$p(k) = e^{-\lambda} \frac{\lambda^k}{k!}$在$\{0, 1, 2, \ldots\}$上是概率质量函数，因为$\sum_k \frac{\lambda^k}{k!} = e^{\lambda}$。这是泊松分布。它用于计数罕见事件，例如一页中的打字错误，第五章会解释原因。
:::

::: figure fig:rv-pmf-bars {fig=p1-pmf-bars width=1.0}
两个概率质量函数的条形图。(a) 公平硬币抛掷四次的正面个数，其中$p(k) = \binom{4}{k} / 16$。(b) 公平硬币首次出现正面的抛掷次数，其中$p(n) = 2^{-n}$：有无穷多根条形，每根高是前一根的一半，总高度为1。
:::

离散随机变量可能有稠密的取值集合。把$[0, 1]$中的有理数列为$q_1, q_2, q_3, \ldots$，令$X$以概率$2^{-n}$取值$q_n$。则$X$是离散的，其分布函数在$[0, 1]$的每个有理数处都有跳跃。所以$F_X$在$[0, 1]$的任何子区间上都不是常数，无论该子区间多短。因此，“离散”指取值集合可数，而不是取值彼此相距很远。

$[0, 1]$上的均匀点不是离散的。每个值的概率都是0，所以对任何可数集$S$，可数可加性给出$\mathbb{P}(X \in S) = \sum_{x \in S} 0 = 0$，而不是1。@sec:rv-distribution-functions中交通灯的等待时间$W$也不是离散的：它取0的概率为$\frac13$，其余概率分布在$(0, 2]$上，没有进一步的跳跃。

::: example ex:rv-two-dice-pmf (例题：骰子的函数)
掷两个骰子。求差值$D = \lvert X_1 - X_2 \rvert$的概率质量函数，以及差值$D$至少为3的概率。

值$D = 0$来自六组$(k, k)$。对于$d = 1, \ldots, 5$，满足$X_1 - X_2 = d$的组合是$(d + 1, 1), \ldots, (6, 6 - d)$，共$6 - d$组；满足$X_2 - X_1 = d$的还有$6 - d$组。所以
$$ p_D(0) = \frac{6}{36}, \qquad p_D(d) = \frac{2(6 - d)}{36} \quad (d = 1, \ldots, 5) . $$
总和是$\frac{6 + 10 + 8 + 6 + 4 + 2}{36} = 1$。由@prop:pmf-sums-to-one，$\mathbb{P}(D \ge 3) = p_D(3) + p_D(4) + p_D(5) = \frac{6 + 4 + 2}{36} = \frac13$。
:::

::: pitfall pit:rv-pmf-cdf (概率质量函数不是分布函数。)
概率质量函数$p_X(x) = \mathbb{P}(X = x)$与分布函数$F_X(x) = \mathbb{P}(X \le x)$是不同的函数。骰子的概率质量函数在1到6每个点上都是$\frac16$，而$F_X(3) = \frac12$，不是$\frac16$。此外，概率质量函数只在可数多个点以外均为零。对于非离散的随机变量，例如均匀分布的点，其概率质量函数处处为零，无法提供任何信息。
:::

::: check chk:rv-discrete
1. 求常数$c$，使$p(k) = c \cdot 3^{-k}$、$k = 0, 1, 2, \ldots$是概率质量函数，并求具有该概率质量函数的随机变量的$\mathbb{P}(X \ge 2)$。
2. 设$X$是四次投掷公平硬币得到的正面数，求$\mathbb{P}(X \text{ is even})$。
3. 当$X$在$[0, 1]$上均匀分布时，随机变量$\max(X, \frac12)$是离散的吗？$\lfloor 10 X \rfloor$呢？
:::

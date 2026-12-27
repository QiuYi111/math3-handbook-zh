---
title: 分布
---

回到两个骰子的和$S$。对每个数集$B$，我们可以问$\mathbb{P}(S \in B)$。答案只取决于十一个数$\mathbb{P}(S = k)$（$k = 2, \ldots, 12$）。@fig:rv-pushforward展示了它们是如何产生的：36种结果各带有质量$\frac{1}{36}$，而$S$把这份质量移到直线上的点$S(\omega)$。和为7的六种结果把质量$\frac{6}{36}$放在点7上。

::: figure fig:rv-pushforward {fig=p1-distribution-pushforward width=1.0}
两个骰子的和$S$的分布。(a) 36种结果，每种的概率为$\frac{1}{36}$；和为7的六种结果用强调色标出。(b) 和把每种结果的质量移到点$S(\omega)$，所以点$k$得到质量$\frac{6 - \lvert k - 7 \rvert}{36}$。
:::

此步之后，结果就不再需要了。要找出$\mathbb{P}(4.5 < S \le 7)$，我们把点5、6和7的质量相加，得到$\frac{4 + 5 + 6}{36} = \frac{15}{36}$。我们再不会查看网格了。这条线上的新概率就是$S$的分布。

## 随机变量的分布

::: definition def:distribution (分布)
设$X$是定义在$(\Omega, \mathcal{F}, \mathbb{P})$上的随机变量。$X$的**分布**，也叫**分布律**，是定义在博雷尔集上的函数$\mu_X$，由下式给出
$$ \mu_X(B) = \mathbb{P}(X \in B) = \mathbb{P}\big(X^{-1}(B)\big), \qquad B \in \mathcal{B}(\mathbb{R}) . $$
当$\mu_X = \mu$时，我们说$X$服从分布$\mu$，记作$X \sim \mu$。
:::

::: lean def:distribution
:::

$\mu_X(B)$的值存在，因为$X$是可测的：每个$X^{-1}(B)$都是一个事件。这是定义@sec:rv-random-variables的第二个原因。

::: proposition prop:rv-distribution-is-probability (一个分布是定义在直线上的概率。)
随机变量 $X$ 的分布 $\mu_X$ 是一个定义在 $(\mathbb{R}, \mathcal{B}(\mathbb{R}))$ 上的概率测度。
:::

::: proof
每个值$\mu_X(B)$都是概率，所以它在$[0, 1]$中。其次，$\mu_X(\mathbb{R}) = \mathbb{P}(X^{-1}(\mathbb{R})) = \mathbb{P}(\Omega) = 1$。设$B_1, B_2, \ldots$是两两不交的博雷尔集。它们的原像也两两不交：如果一个结果$\omega$属于$X^{-1}(B_j) \cap X^{-1}(B_k)$，就会有$X(\omega)$属于$B_j \cap B_k = \varnothing$。并的原像等于原像的并。所以，由$\mathbb{P}$的可数可加性可得
$$ \mu_X\Big(\bigcup_n B_n\Big) = \mathbb{P}\Big(\bigcup_n X^{-1}(B_n)\Big) = \sum_n \mathbb{P}\big(X^{-1}(B_n)\big) = \sum_n \mu_X(B_n) . $$
这些都是@def:probability-space的两个公理。
:::

::: lean prop:rv-distribution-is-probability
:::

一个随机变量将概率空间$(\Omega, \mathcal{F}, \mathbb{P})$映射到一个新的概率空间$(\mathbb{R}, \mathcal{B}(\mathbb{R}), \mu_X)$。关于$X$的每一个单独问题，本质上都是关于$\mu_X$的问题。涉及两个随机变量同时的问题，例如“是否$X < Y$？”，需要更多内容：第七章将研究这些问题。

::: example ex:rv-distributions (分布)
1. 设$X$为抛一枚公平硬币三次所得的正面数目。其分布将质量$\frac18$、$\frac38$、$\frac38$和$\frac18$分别赋予点0、1、2和3，而$\mu_X(B)$是点$B$上各质量之和。例如$\mu_X([1.5, 10]) = \frac38 + \frac18 = \frac12$。
2. 设$\omega$在$[0, 1]$上均匀分布，令$X(\omega) = \omega$。则对$0 \le c \le d \le 1$有$\mu_X([c, d]) = d - c$，因此$\mu_X$是$[0, 1]$上的均匀概率分布；现在把它看作$\mathbb{R}$上的概率分布，它使$\mathbb{R} \setminus [0, 1]$的概率为0。
3. 以相同的$\omega$，设$Y(\omega) = 1 - \omega$。对于$0 \le c \le d \le 1$，事件$\{c \le Y \le d\}$是$\{1 - d \le \omega \le 1 - c\}$，长度为$d - c$。因此$Y$与$X$具有相同的分布，尽管对每个$\omega \ne \frac12$而言$Y(\omega) \ne X(\omega)$。
:::

例3说明了一个重要的点：两个具有相同分布的随机变量称为同分布的。它们不一定相等，甚至可能从不相等。三次抛硬币中正面的次数$X$和反面的次数$Y$具有相同的分布，但$X + Y = 3$是奇数，所以$\mathbb{P}(X = Y) = 0$。

## 每个分布都来自一个随机变量

反过来，从$(\mathbb{R}, \mathcal{B}(\mathbb{R}))$上的概率测度$\mu$出发。是否存在分布为$\mu$的随机变量？有，且构造很简单。

::: proposition prop:rv-canonical (标准随机变量)
设$\mu$是$(\mathbb{R}, \mathcal{B}(\mathbb{R}))$上的概率测度。在概率空间$(\mathbb{R}, \mathcal{B}(\mathbb{R}), \mu)$上，恒等函数$X(\omega) = \omega$是一个随机变量，且$X \sim \mu$。
:::

::: proof
对于每一个贝塞尔集$B$，其原像$X^{-1}(B) = B$属于$\mathcal{B}(\mathbb{R})$，因此$X$是可测的，且$\mu_X(B) = \mu(X^{-1}(B)) = \mu(B)$。
:::

::: lean prop:rv-canonical
:::

这就是为什么概率书籍可以这样说：“设$X$为一个具有分布$\mu$的随机变量”，而无需命名一个概率空间：这样的空间总是存在。在@sec:rv-quantiles中，我们构建了另一个概率空间，建立在均匀空间$[0, 1]$上，计算机可以使用它。

::: example ex:rv-first-head (例题：第一次出现正面)
一枚硬币每次抛掷出现正面的概率为$p \in (0, 1)$，且各次抛掷相互独立，符合@thm:cp-coin-tossing中的无限次抛硬币模型。设$T$为出现第一次正面时的抛掷次数。前$n - 1$次抛掷都是反面，第$n$次抛掷是正面时，第一次正面出现在第$n$次抛掷，因此对$n = 1, 2, \ldots$有$\mathbb{P}(T = n) = (1 - p)^{n-1} p$。事件“永远不出现正面”的概率为0，如第1章所述。在该事件上，我们设$T = 0$，使$T$处处取实数值。每个集合$\{T = n\}$都是一个事件，而$\{T \le x\}$是这样一些集合的可数并，因此$T$是随机变量。对每个博雷尔集$B$，可数可加性给出
$$ \mu_T(B) = \sum_{n \in B, \, n \ge 1} (1 - p)^{n-1} p . $$
例如，取$B = [5, \infty)$可得$\mu_T(B) = \sum_{n \ge 5} (1 - p)^{n-1} p = (1 - p)^4$，即前四次抛掷都是反面的概率。对于一枚公平硬币，该概率为$\frac{1}{16}$。
:::

两个分布$\mu_X$和$\mu_Y$并没有告诉我们$X$与$Y$如何相互依赖。最简单的情形是完全不依赖。如果对所有实数$x_1, \ldots, x_n$，事件$\{X_1 \le x_1\}, \ldots, \{X_n \le x_n\}$都相互独立，我们就说同一个概率空间上的随机变量$X_1, \ldots, X_n$是相互独立的。$n$个骰子显示的点数，或@thm:cp-coin-tossing的模型中$n$次抛掷的结果，在这个意义下是相互独立的。第7章将研究这个定义，并证明这时对博雷尔集$B_i$，事件$\{X_i \in B_i\}$也相互独立。本章只在一些例子和习题中使用这个定义。

::: pitfall pit:rv-distribution-not-variable (分布不能确定随机变量)
$X$的分布说明每种取值集合的可能性有多大，但不说明哪个结果对应哪个值。因此，从“$X$和$Y$具有相同的分布”不能推出$X = Y$或$X + Y = 2X$，也不能推出$X$和$Y$有任何关系。三次抛硬币时，正面数与反面数满足$X + Y = 3$，而$2X$取值为0、2、4和6。
:::

::: check chk:rv-distributions
1. 设$S$为两个骰子点数之和。求$\mu_S(\{2, 3, 12\})$和$\mu_S([0, 4.5])$。
2. 设$\omega$在$[0, 1]$和$X(\omega) = 2\omega$上均匀分布。求$\mu_X([0.5, 1])$和$\mu_X([1, 5])$。$\mu_X$在$[0, 2]$上是均匀概率分布吗？
3. 在一次掷骰子的样本空间上，给出两个分布相同但函数不同的随机变量。
:::

---
title: 强大数定律
---

弱大数定律说，对每个固定的大$n$，平均值$\overline{X}_n$以高概率接近$\mu$。它并没有说一次运行就能定下来。原则上，一次运行可能一次又一次地离开区间$\mu \pm \varepsilon$，次数越来越稀疏，就像@ex:lln-typewriter中的打字机那样。强大数定律排除了这种情况：以概率1，序列$\overline{X}_1, \overline{X}_2, \ldots$收敛到$\mu$。这个结论正好与@fig:lln-running-mean相符：每次运行都会稳定下来。

## 定理

::: theorem thm:strong-law (强大数定律)
设$X_1, X_2, \ldots$是独立同分布的随机变量，满足$\mathbb{E}[|X_1|] < \infty$，均值为$\mu$。则$\overline{X}_n \to \mu$几乎必然成立。
:::

::: lean thm:strong-law
:::

柯尔莫哥洛夫于1930年证明了这个定理。一般证明需要N6中的工具，那里给出了证明。这里我们在更强的条件下证明它：四阶矩有界。证明很短，它涵盖了有界变量（例如事件的指示变量），也涵盖了正态、指数和泊松分布的变量。

::: theorem thm:strong-law-fourth-moment (四阶矩有界时的强大数定律)
设$X_1, X_2, \ldots$是相互独立、均值同为$\mu$的随机变量，并且对某个常数$K$，对所有$i$都有$\mathbb{E}[(X_i - \mu)^4] \le K$。则$\overline{X}_n \to \mu$几乎必然成立。
:::

::: proof
设$Y_i = X_i - \mu$，于是$\mathbb{E}[Y_i] = 0$且$\mathbb{E}[Y_i^4] \le K$，并设$T_n = Y_1 + \cdots + Y_n = S_n - n\mu$。由@prop:exp-lower-moments可知，$Y_i$的一、二、三阶矩都有限。我们来计算$\mathbb{E}[T_n^4]$。展开四次方得到
$$ \mathbb{E}[T_n^4] = \sum_{i, j, k, l = 1}^{n} \mathbb{E}[Y_i Y_j Y_k Y_l] . $$
看其中一项。如果有一个下标（例如$i$）与另外三个不同，那么$Y_i$与其余三个的乘积相互独立，这一项的值为$\mathbb{E}[Y_i] \, \mathbb{E}[Y_j Y_k Y_l] = 0$（@thm:expectation-product-independent）。所以只剩下两类项。第一类中四个下标都相同：共有$n$项，每项都是$\mathbb{E}[Y_i^4] \le K$。第二类中下标组成两个不同值的数对，例如$i = k \ne j = l$。把四个位置分成两对的方法有3种，按顺序选两个值的方法有$n(n-1)$种，所以共有$3n(n-1)$项。每项都是$\mathbb{E}[Y_i^2] \, \mathbb{E}[Y_j^2]$，其中$i \ne j$。由詹森不等式（@thm:jensen），$\mathbb{E}[Y_i^2]^2 \le \mathbb{E}[Y_i^4] \le K$，因此$\mathbb{E}[Y_i^2] \le \sqrt K$，该项至多为$K$。因此
$$ \mathbb{E}[T_n^4] \le nK + 3n(n-1)K \le 3n^2 K . $$
现在固定$\varepsilon > 0$。对$T_n^4$应用马尔可夫不等式（@thm:markov-inequality），
$$ \mathbb{P}\big(|\overline{X}_n - \mu| > \varepsilon\big) = \mathbb{P}\big(T_n^4 > n^4 \varepsilon^4\big) \le \frac{3n^2 K}{n^4 \varepsilon^4} = \frac{3K}{\varepsilon^4 n^2} . $$
级数$\sum_n \frac{1}{n^2}$收敛，所以对每个$\varepsilon > 0$都有$\sum_n \mathbb{P}(|\overline{X}_n - \mu| > \varepsilon) < \infty$。由@lem:lln-fast-convergence，$\overline{X}_n \to \mu$几乎必然成立。
:::

::: lean thm:strong-law-fourth-moment
:::

切比雪夫不等式会给出上界$\frac{\sigma^2}{n\varepsilon^2}$，它对应的级数$\sum \frac1n$发散。四阶矩带来了因子$\frac1n$，使级数收敛。@fig:lln-borel-cantelli展示了单次运行中的机制：均值落在区间$\mu \pm \varepsilon$之外的那些时刻$n$只有有限个。

::: figure fig:lln-borel-cantelli {fig=p1-borel-cantelli-strong width=1}
公平硬币的一次运行，$n$从1到10000，取对数尺度。(a) 正面的比例，以及区间$\frac12 \pm 0.02$。横轴下方的重音刻度标出比例落在区间之外的那些时刻$n$，共有931个，最后一个出现在$n = N = 1511$。(b) 在时刻$n$，比例落在区间之外的概率的两个上界，取对数尺度。切比雪夫界$\frac{625}{n}$（灰色）对应的级数之和无限。证明中的界$\frac{3K}{\varepsilon^4 n^2}$，取$K = \frac{1}{16}$（带重音点），对应的级数之和有限。它从$n = 1083$起小于1，并在$n = 1875$之后低于第一个界，此处两个界相等。
:::

## 频率

强大数定律给出了概率的频率意义的精确形式。独立重复一个试验，设$A_i$为“给定结果在第$i$次试验中出现”的事件，且对每个$i$有$\mathbb{P}(A_i) = p$。指示变量$\mathbf{1}_{A_i}$相互独立，取值于$[0, 1]$，所以$\mathbb{E}[(\mathbf{1}_{A_i} - p)^4] \le 1$。

::: corollary cor:lln-frequency (频率趋近于概率)
设 $A_1, A_2, \ldots$ 是相互独立的事件，每个事件的概率都是 $p$。设 $N_n$ 为满足 $A_i$ 的 $i \le n$ 的个数。则 $\frac{N_n}{n} \to p$ 几乎必然成立。
:::

::: proof
将@thm:strong-law-fourth-moment应用于指示量$X_i = \mathbf{1}_{A_i}$，使用$\mu = p$和$K = 1$。
:::

::: lean cor:lln-frequency
:::

第一章中，我们把概率公理当作描述像频率那样变化的数的规则。这个推论使论证首尾相接：在由这些公理建立的模型中，频率收敛到概率。它并没有证明现实世界遵循这个模型，只说明这个模型与它要描述的经验相一致。

同样的论证也适用于每次试验的函数。设$g$有界，设$X_1, X_2, \ldots$是独立同分布的，则$\frac1n \sum_{i \le n} g(X_i) \to \mathbb{E}[g(X_1)]$几乎必然成立。取$g = \mathbf{1}_{(-\infty, x]}$，可知第三章的经验分布函数在每个点$x$处收敛到分布函数。

::: example ex:lln-bits (随机数的数位)
设$U$在$[0, 1)$上服从均匀分布，把$U = 0.B_1 B_2 B_3 \ldots$写成二进制。各位$B_1, B_2, \ldots$相互独立，每一位是1的概率都是$\frac12$：这正是第二章的抛硬币模型（@thm:cp-coin-tossing）。由@cor:lln-frequency，对每个$U$，在前$n$位中，1所占的比例趋于$\frac12$，并且这一结论在一个概率为0的事件之外成立。因此，几乎每个$[0, 1)$中的数，在二进制下，当位数趋于无穷时，1与0的个数一样多。然而，$\frac13 = 0.010101\ldots$具有这个性质，$\frac14 = 0.01000\ldots$却没有。博雷尔在1909年使用了这个论证，并同时对所有进制应用，证明了几乎每个数都是正规数（@exr:lln-borel-normal）。
:::

::: pitfall pit:lln-almost-surely (几乎必然并不等于必然。)
“几乎必然”的意思是“在概率为0的事件之外”，而这个事件不一定是空的。“全是反面”这样的序列是模型可能出现的结果，在这种结果下，正面的比例是0。强定律只是说，所有这类坏的序列组成的集合概率为0。强定律也不给出速率：它不告诉你$n$要多大才行。要速率和误差范围，请看@sec:lln-weak-law和@sec:lln-exponential-bounds中的界。
:::

::: check chk:lln-strong-law
1. 设$X_i$独立同分布，都在$[0, 1]$上均匀分布。求常数$K$，使@thm:strong-law-fourth-moment成立。
2. 在证明中，为什么项$\mathbb{E}[Y_1^3 Y_2]$和$\mathbb{E}[Y_1^2 Y_2 Y_3]$等于0？
3. 设$X_i$是均值为1的独立同分布指数随机变量。$\frac1n \sum_{i \le n} X_i^2$的几乎必然极限是什么？
:::

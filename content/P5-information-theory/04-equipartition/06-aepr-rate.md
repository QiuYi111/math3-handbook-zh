---
title: 熵率
---

文本中的字母并不相互独立。“q” 后面总是 “u”，句号后面总是空格。小灯 @ex:entr-switch 也以一个小例子体现了同样的性质：它开始时亮或灭的机会相等，每天以概率 $0.1$ 改变状态。每天是一个公平的比特，但 $1000$ 天的记录只有 $469.5$ 比特，因为
$$ H(X^{1000}) = H(X_1) + \sum_{k=2}^{1000} H(X_k \mid X^{k-1}) = 1 + 999 \cdot h(0.1) = 469.5 . $$ {#eq:aepr-lamp}
有一天在长期来看需要$0.469$比特。我们为每个具有记忆的信源想要这样一个数值。它需要满足一个条件：信源的规则不会随时间改变。

::: definition def:aepr-stationary (平稳信源) {lean="none: Mathlib has the condition on the shift as MeasureTheory.MeasurePreserving"}
设信源有有限字母表 $\mathcal{X}$，它是一个随机变量序列 $X_1, X_2, \ldots$，每个变量取值于 $\mathcal{X}$。如果对每个 $n \ge 1$ 和每个词 $w \in \mathcal{X}^n$ 都有
$$ \mathbb{P}(X_2 X_3 \ldots X_{n+1} = w) = \mathbb{P}(X_1 X_2 \ldots X_n = w) . $$ {#eq:aepr-stationary}
:::

反复应用 @eq:aepr-stationary，我们看到每个块 $X_{m+1} \ldots X_{m+n}$ 都与 $X_1 \ldots X_n$ 有相同的分布。特别地，所有字母都与 $X_1$ 有相同的分布。服从同一分布的独立字母是平稳的。灯也是平稳的：每个词 $w$ 的概率为 $\frac12 \cdot 0.1^j \cdot 0.9^{n - 1 - j}$，其中 $j$ 是 $w$ 中状态改变的次数，这与词从哪一天开始无关。第一天必定亮着的灯不是平稳的。

对于平稳信源，衡量每个字母成本的有两个自然的量。第一个是长块上的平均 $\frac1n H(X^n)$。第二个是 $H(X_n \mid X^{n-1})$，即已知前面所有字母时下一个字母的不确定性。这两个量的极限相同。

::: theorem thm:aepr-rate-exists (熵率) {lean="none: not in Mathlib"}
设 $X_1, X_2, \ldots$ 是一个平稳信源，它的字母表是有限集 $\mathcal{X}$。

1. 当 $n$ 增大时，数 $H(X_n \mid X^{n-1})$ 不会增大。它们有极限 $\overline H \ge 0$。
2. $\frac1n H(X^n) \to \overline H$. 数值 $\overline H$ 是信源的**熵率**。对所有 $n \ge 1$ 都有 $\frac1n H(X^n) \ge H(X_n \mid X^{n-1}) \ge \overline H$。
3. $\overline H \le H(X_1)$，当且仅当字母$X_1, X_2, \ldots$相互独立时取等号。

当 $n = 1$ 时，我们约定 $H(X_n \mid X^{n-1})$ 等于 $H(X_1)$。
:::

::: proof
*第一部分。* 记 $h_n = H(X_n \mid X^{n-1})$。如果把 $X_1$ 从条件中去掉，由 @thm:entr-conditioning 可知熵只会增大。然后我们把位置平移一格：
$$ h_{n+1} = H(X_{n+1} \mid X_1 X_2 \ldots X_n) \le H(X_{n+1} \mid X_2 \ldots X_n) = H(X_n \mid X_1 \ldots X_{n-1}) = h_n . $$ {#eq:aepr-decrease}
第三步用到信源是平稳的，因为条件熵只依赖于联合分布。一个不递增且保持$\ge 0$的序列，有极限$\overline H \ge 0$。

*第二部分.* 由链式法则（@thm:entr-chain-rule），$\frac1n H(X^n)$是$h_1, \ldots, h_n$的平均值。每个数都不小于$h_n$，且$h_n \ge \overline H$。这是最后一个结论。下面求极限：固定$m \ge 1$，取$n > m$。前$m$个数至多为$h_1$，其余各数至多为$h_{m+1}$，所以
$$ \overline H \le \frac1n H(X^n) \le \frac{m h_1 + (n - m) h_{m+1}}n . $$ {#eq:aepr-mean-limit}
当$n \to \infty$时，右边趋近于$h_{m+1}$。当$m$很大时，右边的值与$\overline H$任意接近。

*第三部分.* 我们有 $\overline H \le h_n \le h_1 = H(X_1)$ 对所有 $n$ 成立。如果这些字母相互独立，则 $h_n = H(X_n) = H(X_1)$ 对所有 $n$ 成立，且 $\overline H = H(X_1)$。现在令 $\overline H = H(X_1)$。则 $h_n = H(X_1) = H(X_n)$ 对所有 $n$ 成立，即 $H(X_n \mid X^{n-1}) = H(X_n)$。由 @thm:entr-conditioning 知字母 $X_n$ 与词 $X^{n-1}$ 相互独立。所以 $\mathbb{P}(X^n = x^n) = \mathbb{P}(X^{n-1} = x^{n-1}) \, \mathbb{P}(X_n = x_n)$。由归纳法可知，每个词的概率等于其各字母的乘积，这意味着所有字母相互独立。
:::

这个名字是“每个字母的熵”的缩写。单位是每个字母的比特，且$\overline H$介于$0$与$\log \lvert \mathcal{X} \rvert$之间。由第2部分可知，每个$n$的$H(X^n) \ge n \overline H$成立，因此有限长度的块的成本永远不会低于速率所指出的数值。

::: example ex:aepr-two-extremes (两个公平字母源)
设$X_1, X_2, \ldots$为相互独立的公平比特。则$\overline H = 1$。现在设$B$是一个公平比特，并对所有$i$令$X_i = B$。这个信源是平稳的，因为每个词$00 \ldots 0$和$11 \ldots 1$从任何位置开始，概率都是$\frac12$。这里$H(X_1) = 1$成立，且对$n \ge 2$有$H(X_n \mid X^{n-1}) = 0$。所以对所有$n$都有$H(X^n) = 1$，且$\overline H = 0$。第二个信源的每个字母，不确定程度都和第一个信源的每个字母相同。熵率能看出两者的差别。
:::

@fig:aepr-rate展示了某台机器的两个序列@thm:aepr-rate-exists：它以概率$0.1$从状态$0$转到状态$1$，以概率$0.4$从状态$1$转到状态$0$。条件熵在第二个字母处就达到了极限$0.569$。而平均值需要长得多的时间：当$n = 1$时为$0.722$，当$n = 5$时为$0.600$，当$n = 20$时为$0.577$。下一节将计算这些数值。

::: figure fig:aepr-rate {fig=p5-aepr-rate width=1.0}
两个状态的平稳链。点：$H(X_n \mid X^{n-1})$。圆圈：平均值$\frac1n H(X^n)$。虚线：熵率$0.569$。因为信源是马尔可夫链，点在$n = 2$处就达到了极限。平均值从不低于点，但趋近极限很慢。纵轴从$0.5$开始。
:::

要从数据中求出$\overline H$，可以统计长文本中长度为$n$的词，并计算$H(X^n) - H(X^{n-1}) = H(X_n \mid X^{n-1})$。用精确频率，由@eq:aepr-decrease可得到熵率的上界。在短文本中，计数通常偏小。有$27$个符号时，长度为$4$的词已有$27^4 = 531{,}441$个，所以文本必须很长。@sec:aepr-ergodic介绍了香农如何用另一种思路更进一步。

::: check chk:aepr-rate
1. 一个信源不断重复块$011$，块内起点从三个位置中等可能地选取。证明它是平稳的，并求出$H(X_1)$、$H(X_2 \mid X_1)$和$\overline H$。
2. 一个平稳信源满足$H(X_1) = 1.5$和$H(X_2 \mid X_1) = 1.2$。关于$\overline H$和$H(X^{10})$，你能得出什么？
3. 设$X_1, X_2, \ldots$平稳。证明配对序列$Y_i = (X_{2i-1}, X_{2i})$作为信源是平稳的，且它的熵率是$2 \overline H$。
:::

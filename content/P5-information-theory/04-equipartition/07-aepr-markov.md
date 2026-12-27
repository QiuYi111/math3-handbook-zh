---
title: 马尔可夫源
---

马尔可夫链是带记忆的最简单信源：下一个字母只通过当前字母依赖过去。P1 中链的时刻从$0$开始编号。这里时刻从$1$开始，所以链是$X_1, X_2, \ldots$。我们用$P(x, y)$表示从$x$转到$y$的概率。若$X_1$服从分布$\mu$，则由@prop:markov-path
$$ p(x^n) = \mu(x_1) \, P(x_1, x_2) \, P(x_2, x_3) \cdots P(x_{n-1}, x_n) . $$ {#eq:aepr-chain-word}
设$\pi$为链（@def:stationary-distribution）的平稳分布。若$X_1$服从分布$\pi$，则$X_2$也服从该分布。所以由@eq:aepr-chain-word可知，从位置$2$起和从位置$1$起，每个词的概率都相同，因而该链是平稳信源。

::: theorem thm:aepr-markov-rate (马尔可夫链的熵率) {lean="none: not in Mathlib"}
设$X_1, X_2, \ldots$为定义在有限集合$\mathcal{X}$上的马尔可夫链，其转移矩阵为$P$，且$X_1$具有平稳分布$\pi$。则
$$ \overline H = H(X_2 \mid X_1) = \sum_{x \in \mathcal{X}} \pi(x) \, H(P(x, \cdot)) , $$ {#eq:aepr-markov-rate}
其中$P(x, \cdot)$是$x$对应的一行，是$\mathcal{X}$上的一个分布。若链不可约，则平稳分布唯一，且$\overline H$只依赖于$P$。
:::

::: proof
设$n \ge 2$。给定$X^{n-1} = x^{n-1}$（一个正概率的词），字母$X_n$的分布是$P(x_{n-1}, \cdot)$。它只依赖于最后一个字母$x_{n-1}$。由条件熵的定义（@def:entr-conditional），$H(X_n \mid X^{n-1})$是$H(P(X_{n-1}, \cdot))$的期望。由于$X_{n-1}$的分布为$\pi$，对每个$n \ge 2$，它就是@eq:aepr-markov-rate中的和。所以由@thm:aepr-rate-exists，极限也是这个数。最后一个结论是@thm:stationary-exists-unique。
:::

::: example ex:aepr-chain (两个状态)
设$P$的两行分别为$(0.9, 0.1)$和$(0.4, 0.6)$。平稳分布满足$\pi(0) \cdot 0.1 = \pi(1) \cdot 0.4$，所以$\pi = (0.8, 0.2)$。熵率为
$$ \overline H = 0.8 \cdot h(0.1) + 0.2 \cdot h(0.4) = 0.8 \cdot 0.4690 + 0.2 \cdot 0.9710 = 0.569 . $$
各字母独立、概率分别为$0.8$和$0.2$的信源，其熵为$h(0.2) = 0.722$。所以记忆使每个字母节省$0.153$比特。长度为$n$的块满足$H(X^n) = 0.722 + (n - 1) \cdot 0.569$，每个字母的平均值超出熵率$\frac{0.153}n$。
:::

## 链的性质

现在追踪一条路径。由@eq:aepr-chain-word，它的概率的对数仍是若干项之和，但这些项对应字母对：
$$ \log \frac1{p(X^n)} = \log \frac1{\mu(X_1)} + \sum_{i=1}^{n-1} \log \frac1{P(X_i, X_{i+1})} . $$ {#eq:aepr-pair-sum}
所以我们需要针对字母对的大数定律。字母对本身构成一条链。@fig:aepr-chain展示了两个状态时的情形：从字母对$01$出发，下一个字母对是$10$或$11$，因为中间的字母是共用的。

::: figure fig:aepr-chain {fig=p5-aepr-chain width=1.0 panels=2}
左：链@ex:aepr-chain及其转移概率。右：字母对$(X_i, X_{i+1})$构成的链。箭头从$xy$指向$yz$，概率为$P(y, z)$。
:::

::: theorem thm:aepr-markov-aep (马尔可夫链的等分性质) {lean="none: not in Mathlib"}
设$X_1, X_2, \ldots$是有限集合$\mathcal{X}$上的不可约马尔可夫链，转移矩阵为$P$，$X_1$的初始分布$\mu$可以任意（例如第一个字母固定）。设$\overline H$为在平稳分布$\pi$下@eq:aepr-markov-rate中的值。则几乎必然地，
$$ \frac1n \log \frac1{p(X^n)} \to \overline H \qquad (n \to \infty) . $$ {#eq:aepr-markov-aep}
这条链可能有周期。
:::

::: proof
设$E$是所有满足$P(x, y) > 0$的字母对$(x, y)$的集合。几乎必然地，所有字母对$Z_i = (X_i, X_{i+1})$都在$E$中，且$\mu(X_1) > 0$。

*字母对在$E$上构成不可约链。* 由@eq:aepr-chain-word，$Z_1 = (x_1, x_2), \ldots, Z_n = (x_n, x_{n+1})$的概率等于$\mu(x_1) P(x_1, x_2)$乘以$\prod_{i=2}^n P(x_i, x_{i+1})$。这正是马尔可夫链的形式：从$(x, y)$转到$(y, z)$的概率为$P(y, z)$，转到其他任何字母对的概率为$0$。设$(x, y)$和$(u, v)$都在$E$中。链$X$不可约，所以存在一条从$y \to \cdots \to u$出发、各步概率都为正的路径。若$y = u$，则这条路径没有步。再后面接上一步$u \to v$。沿路径$x \to y \to \cdots \to u \to v$的字母对，以正概率从$(x, y)$到达$(u, v)$。

*它的平稳分布。* 对$(x, y) \in E$令$\pi_2(x, y) = \pi(x) P(x, y)$。这是$E$上的一个分布。一步后位于$(y, z)$的概率为$\sum_x \pi(x) P(x, y) P(y, z) = \pi(y) P(y, z)$。所以$\pi_2$是平稳的，由@thm:stationary-exists-unique知其唯一。

*极限。* 函数$f(x, y) = \log \frac1{P(x, y)}$在$E$上有限。由马尔可夫链的遍历定理（@thm:markov-ergodic），几乎必然地，
$$ \frac1{n - 1} \sum_{i=1}^{n-1} f(X_i, X_{i+1}) \to \sum_{(x, y) \in E} \pi(x) P(x, y) \log \frac1{P(x, y)} = \sum_x \pi(x) H(P(x, \cdot)) = \overline H . $$
在@eq:aepr-pair-sum中，第一项是一个固定的有限数，所以除以$n$时趋近于$0$。且$\frac{n-1}n \to 1$。
:::

P1 中@thm:markov-ergodic的证明在某一步用到了广义强大数定律，而 P1 没有证明该定律。对有限链不需要这个定律：各次游程的长度相互独立且同分布，由@lem:markov-geometric-tail它们有四阶矩，所以@thm:strong-law-fourth-moment就够了。

几乎必然收敛蕴含依概率收敛。所以@rem:aepr-transfer适用于这条链。典型词约有$2^{n \overline H}$个，在$(0, 1)$中对每个$\delta$都有$\frac1n \log N_n(\delta) \to \overline H$。对@ex:aepr-chain和$n = 1000$构成的链，这意味着约有$2^{569}$个词，而概率相同的独立字母约需要$2^{722}$个。

## 带噪声的链的观测

我们常常看不到链的状态，只能看到它的一个函数$Y_i = f(X_i)$。例如，一个两状态的链经有噪信道读出。$S_i$按@ex:aepr-chain变化，$Y_i$以概率$0.1$翻转成为$S_i$。各次翻转彼此独立，也与状态独立。设$N_i$是表示是否发生翻转的比特。则$X_i = (S_i, N_i)$是四状态链，而$Y_i = S_i + N_i$模$2$是$X_i$的函数。

字母$Y_1, Y_2, \ldots$一般不是马尔可夫链，公式@eq:aepr-markov-rate不适用于它们。但有上下界，且它们相等。上界是下一个字母的不确定性。至于下界，假定有人告诉我们起始时刻的状态。

::: proposition prop:aepr-hidden (链的函数的熵率) {lean="none: not in Mathlib"}
设$X_1, X_2, \ldots$为在有限集合$\mathcal{X}$上的平稳马尔可夫链，设$f : \mathcal{X} \to \mathcal{Y}$为一个函数，且$Y_i = f(X_i)$。源$Y_1, Y_2, \ldots$是平稳的。设$\overline H$为其熵率。对所有$n \ge 1$
$$ H(Y_n \mid Y^{n-1}, X_1) \le \overline H \le H(Y_n \mid Y^{n-1}) . $$ {#eq:aepr-hidden}
左边不随$n$增大而减小，右边不增大，且两者之差至多为$\frac1n H(X_1)$。
:::

::: proof
$Y$的词是$X$的词函数，因此$Y$是平稳的。上界是@thm:aepr-rate-exists的第2部分。记右边为$u_n$，左边为$l_n$。

*左边不减小。* 由马尔可夫性质，给定$X_2$时，对$(X_1, Y_1)$与$X_3, X_4, \ldots$相互独立，因而也与$Y_3, \ldots, Y_{n+1}$相互独立。给定$X_2$时，字母$Y_2$是已知的。因此对于$n \ge 2$，我们可以把$X_1$和$Y_1$加入条件中，也可以去掉：
$$ l_n = H(Y_{n+1} \mid Y_2^n, X_2) = H(Y_{n+1} \mid Y_1^n, X_1, X_2) \le H(Y_{n+1} \mid Y_1^n, X_1) = l_{n+1} . $$ {#eq:aepr-lower-grows}
第一步是平移一位，该不等式是@thm:entr-conditioning。对于$n = 1$，我们有$l_1 = H(f(X_1) \mid X_1) = 0 \le l_2$。

*左边是一个下界。* 设$m \ge 1$。同样地，平移$m$位后，
$$ l_n = H(Y_{m+n} \mid Y_{m+1}^{m+n-1}, X_{m+1}) = H(Y_{m+n} \mid Y_1^{m+n-1}, X_1^{m+1}) \le H(Y_{m+n} \mid Y_1^{m+n-1}) = u_{m+n} . $$
当$m \to \infty$时，右边趋于$\overline H$。

*差值。* 由链式法则，一次不带条件，一次带条件$X_1$，
$$ \sum_{k=1}^n (u_k - l_k) = H(Y^n) - H(Y^n \mid X_1) = H(X_1) - H(X_1 \mid Y^n) \le H(X_1) . $$ {#eq:aepr-gap}
各项$u_k - l_k$至少为$0$，且不随$k$增大而增大。所以$n(u_n - l_n) \le H(X_1)$。
:::

对于两个状态的含噪声视图，程序对所有词$y^n$求和，得到下表。

| $n$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
| --- | --- | --- | --- | --- | --- | --- |
| $H(Y_n \mid Y^{n-1})$ | $0.8267$ | $0.7789$ | $0.7750$ | $0.7748$ | $0.7748$ | $0.7748$ |
| $H(Y_n \mid Y^{n-1}, X_1)$ | $0.0000$ | $0.7404$ | $0.7725$ | $0.7746$ | $0.7748$ | $0.7748$ |
| 差异 | $0.8267$ | $0.0386$ | $0.0025$ | $0.0002$ | $1.2 \cdot 10^{-5}$ | $7.6 \cdot 10^{-7}$ |

所以$\overline H = 0.7748$保留四位小数。噪声使信源变得更难预测：无噪声的链的速率为$0.569$。差值下降得比@eq:aepr-gap中的界限$\frac{1.191}n$快得多，每步的下降因子介于$14$与$22$之间。@exr:aepr-exponential证明了每个转移概率均为正的链都具有这样的速度。

::: check chk:aepr-markov
1. 一个三状态链每步以概率$0.75$沿$1 \to 2 \to 3 \to 1$转移，以概率$0.25$原地不动。求它的熵率。
2. 哪些链满足$\overline H = 0$？
3. 在@prop:aepr-hidden中，设$f$为单射。当$n = 2$时，@eq:aepr-hidden的两边分别是什么？
:::

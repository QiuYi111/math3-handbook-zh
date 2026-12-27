---
title: 类型
---

硬币不在乎1的顺序。无论概率$a$取什么值，含相同个1的单词都有相同概率。这个想法对每个字母表都适用。我们按每个字母出现的次数给单词分类。

::: definition def:aepr-type (类型与类型类) {lean="none: not in Mathlib"}
单词$x^n \in \mathcal{X}^n$的类型是$\mathcal{X}$上的分布$P$，其定义为
$$ P(a) = \frac{\text{number of places } i \text{ with } x_i = a}n \qquad (a \in \mathcal{X}) . $$ {#eq:aepr-type}
长度为$n$的类型是各取值都是$\frac1n$的倍数的分布。所有长度为$n$、类型为$P$的单词构成的集合$T(P)$是$P$的**类型类**。
:::

单词$abacadab$在字母$a, b, c, d$上的类型为$(\frac48, \frac28, \frac18, \frac18)$。由@thm:multinomial-count，它的类型类有$\frac{8!}{4! \, 2! \, 1! \, 1!} = 840$个单词。

长度为$n$的类型有多少个？$\lvert \mathcal{X} \rvert$个取值中的每一个都取自$0, \frac1n, \ldots, 1$，所以至多有$(n + 1)^{\lvert \mathcal{X} \rvert}$个。精确数目更小。对四个字母和$n = 100$，一个类型是非负整数$\ge 0$满足$n_1 + n_2 + n_3 + n_4 = 100$的一个解，共有$\binom{103}3 = 176{,}851$个解（@thm:stars-and-bars）。简单的上界是$101^4$，约为$10^8$。这里这并不重要。单词数为$4^{100}$，而类型的数量只像$n$的幂那样增长。

所以类型类的数量少，而单词数多，有些类型类必然是指数大的。下一个引理给出每个类型类的大小，只差一个$n$的幂的因子。

::: lemma lem:aepr-type-class (类型类的大小与概率) {lean="none: not in Mathlib"}
设$P$为长度$n$的类型，设$q$为$\mathcal{X}$上的任意分布。记$c_n = (n + 1)^{\lvert \mathcal{X} \rvert}$。

1. $T(P)$中每个单词在$q$下的概率都是$2^{-n(H(P) + D(P \,\Vert\, q))}$；当$D(P \,\Vert\, q) = \infty$时，它就是$0$。
2. $\frac1{c_n} \, 2^{nH(P)} \le \lvert T(P) \rvert \le 2^{nH(P)}$.
3. $\frac1{c_n} \, 2^{-nD(P \,\Vert\, q)} \le q^n(T(P)) \le 2^{-nD(P \,\Vert\, q)}$.
:::

::: proof
*第一部分。* 字母 $a$ 出现 $nP(a)$ 次，所以概率是 $\prod_a q(a)^{nP(a)}$，其中 $0^0 = 1$。如果对某个 $a$，$q(a) = 0 < P(a)$ 成立，那么这是 $0$，且 $D(P \,\Vert\, q) = \infty$。否则它的对数就是 $n \sum_a P(a) \log q(a)$，其中求和遍历 $P(a) > 0$，并且由 @eq:mutu-cross 可得 $-\sum_a P(a) \log q(a) = H(P) + D(P \,\Vert\, q)$。

第二部分，上界。取第一部分中的$q = P$。$T(P)$中的每个词在$P$下的概率为$2^{-nH(P)}$，它们共同的概率至多为$1$。

*第二部分，下界。* 我们证明：在 $P$ 本身之下，$T(P)$ 是最可能的类型。设 $R$ 是长度为 $n$ 的另一种类型，并记 $k_a = nP(a)$、$m_a = nR(a)$。如果对某个 $a$ 有 $m_a > 0 = k_a$，那么 $P^n(T(R)) = 0$。否则，下面的乘积遍历满足 $k_a > 0$ 的字母，并且
$$ \frac{P^n(T(P))}{P^n(T(R))} = \frac{\frac{n!}{\prod_a k_a!} \prod_a \bigl( \frac{k_a}n \bigr)^{k_a}}{\frac{n!}{\prod_a m_a!} \prod_a \bigl( \frac{k_a}n \bigr)^{m_a}} = \prod_a \frac{m_a!}{k_a!} \Bigl( \frac{k_a}n \Bigr)^{k_a - m_a} . $$
对于整数 $k \ge 1$ 和 $m \ge 0$，我们有 $\frac{m!}{k!} \ge k^{m - k}$。当 $m \ge k$ 时，左边是 $m - k$ 个都大于 $k$ 的因数的乘积。当 $m < k$ 时，它等于 $1$ 除以 $k - m$ 个都不超过 $k$ 的因数的乘积。所以这个商至少为
$$ \prod_a k_a^{m_a - k_a} \Bigl( \frac{k_a}n \Bigr)^{k_a - m_a} = \prod_a n^{m_a - k_a} = n^{n - n} = 1 , $$
因为 $\sum_a m_a = \sum_a k_a = n$。所有类别在 $P$下的概率之和为 $1$。类别最多有 $c_n$个，且 $T(P)$的概率最大。所以 $P^n(T(P)) \ge \frac1{c_n}$。由第1部分结合 $q = P$，这等于 $\lvert T(P) \rvert \, 2^{-nH(P)} \ge \frac1{c_n}$。

*第三部分。* 把第二部分的结果乘以第一部分中的概率。
:::

对于两个字母，若 $1000$ 个位置中有 $100$ 个 1，那么该类型含 $2^{464.4}$ 个词，且 $nH(P) = 469.0$。所以损失是 $4.6$ 比特，而这个界允许 $2 \log 1001 = 19.9$。对于四个字母上长度为 $100$ 的词，若其类型为 $(0.3, 0.3, 0.2, 0.2)$，那么该类型含 $2^{187.2}$ 个词，且 $nH(P) = 197.1$。

第三部分说明了为什么偏离度会出现在这么多极限中。如果字母服从律 $q$，那么出现类型 $P$ 的几率按 $2^{-nD(P \,\Vert\, q)}$ 下降。@fig:aepr-types 画出了 $n = 12$ 时、三个字母的所有类型，作为三角形上的点。

::: figure fig:aepr-types {fig=p5-aepr-types width=0.8}
长度 $12$、字母表为 $a, b, c$ 时的 $91$ 种类型。三角形的顶点是只含一种字母的词的类型。填充点是熵至多为 $1.2$ 比特的 $51$ 种类型。它们只包含全部 $531{,}441$ 个词中的 $28{,}521$ 个，因为大的类型位于中间。
:::

对于两个字母，引理给出了帕斯卡三角形某一行开头的上界。直接证明不需要额外的因子。

::: corollary cor:aepr-ball (球的大小) {lean="none: not in Mathlib"}
对于$n \ge 1$和$0 \le a \le \frac12$，以$h$为二进制熵函数，
$$ \sum_{0 \le k \le an} \binom nk \le 2^{n h(a)} . $$ {#eq:aepr-ball}
数 $an$ 不必是整数。
:::

::: proof
当 $a = 0$ 时，两边都是 $1$。设 $0 < a \le \frac12$。当 $k \le an$ 时，我们有 $\bigl( \frac a{1 - a} \bigr)^k \ge \bigl( \frac a{1 - a} \bigr)^{an}$，因为 $\frac a{1 - a} \le 1$。由二项式定理
$$ 1 = (a + (1 - a))^n \ge \sum_{k \le an} \binom nk (1 - a)^n \Bigl( \frac a{1 - a} \Bigr)^k \ge (1 - a)^n \Bigl( \frac a{1 - a} \Bigr)^{an} \sum_{k \le an} \binom nk , $$
这就得到 $(1 - a)^n \bigl( \frac a{1 - a} \bigr)^{an} = a^{an} (1 - a)^{(1 - a)n} = 2^{-n h(a)}$。
:::

这个和计数的是与给定词至多在 $an$ 个位置上不同的词。这个集合叫作球，第 7 章和第 11 章需要知道它的大小。当 $n = 1000$、a = $a = 0.1$ 时，精确的大小是 $2^{464.6}$，而这个界是 $2^{469.0}$。条件 $a \le \frac12$ 是必需的：当 $a = 1$ 时，该和是 $2^n$，右边是 $1$。在 @fig:aepr-ball 中，当 $n = 20$、$100$、$1000$ 时，指数的值都从下方接近 $h(a)$。

::: figure fig:aepr-ball {fig=p5-aepr-ball width=1.0}
球的大小的指数 $\frac1n \log \sum_{k \le an} \binom nk$，其中横轴为 $a$，曲线分别对应 $n = 20$（阶跃）、$n = 100$（细曲线）和 $n = 1000$（虚线）。上面的曲线是 $a \le \frac12$ 时的 $h(a)$。超过 $\frac12$ 之后，球至少包含全部词的一半，它的指数保持在接近 $1$ 的水平。
:::

## 适用于所有信源的同一份清单

典型集依赖于 $p$。如果不知道 $p$，我们该怎么办？我们只知道熵很小，例如小于 $0.6$ 比特。令人惊讶的是，同一份词的清单适用于所有这样的信源。每个字母只需大约 $0.6$ 比特，不超过这些信源中最坏情况所需的数量。

::: theorem thm:aepr-universal (对所有信源都适用的一组词) {lean="none: not in Mathlib"}
设 $R > 0$，并设 $A_n$ 是 $\mathcal{X}^n$ 中所有类型 $P$ 满足 $H(P) \le R$ 的词组成的集合。那么对所有 $n$ 都有 $\lvert A_n \rvert \le (n + 1)^{\lvert \mathcal{X} \rvert} \, 2^{nR}$。对 $\mathcal{X}$ 上每个满足 $H(p) < R$ 的律 $p$，都存在一个指数 $E$，满足 $0 < E \le \infty$，使得对所有 $n$ 都有
$$ p^n(A_n^c) \le (n + 1)^{\lvert \mathcal{X} \rvert} \, 2^{-nE} . $$ {#eq:aepr-universal}
这里 $E$ 是 $D(P \,\Vert\, p)$ 在 $\mathcal{X}$ 上满足 $H(P) \ge R$ 的律 $P$ 中的最小值。如果不存在这样的律，或者所有这些偏离度都是无穷大，那么 $E = \infty$，并且 $p^n(A_n^c) = 0$。
:::

::: proof
集合 $A_n$ 由类型类组成。这样的类至多有 $(n + 1)^{\lvert \mathcal{X} \rvert}$ 个，由 @lem:aepr-type-class 可知每个类至多含 $2^{nH(P)} \le 2^{nR}$ 个词。

集合 $A_n^c$ 由满足 $H(P) > R$ 的类型类组成。由引理第 3 部分，每个这样的类的概率至多为 $2^{-nD(P \,\Vert\, p)} \le 2^{-nE}$，且这样的类至多有 $(n + 1)^{\lvert \mathcal{X} \rvert}$ 个。这就得到 @eq:aepr-universal。还需证明这个最小值存在且为正数。

设 $S$ 是 $p$ 的支撑集，并设 $K$ 是所有满足 $H(P) \ge R$ 且对所有 $a \notin S$ 都有 $P(a) = 0$ 的律 $P$ 组成的集合。如果律满足在 $K$ 之外 $H(P) \ge R$，那么 $D(P \,\Vert\, p) = \infty$。如果 $K$ 是空集，那么 $E = \infty$。例如当 $R > \log \lvert \mathcal{X} \rvert$ 时就会这样。如果 $K$ 不是空集，就把它看作 $\mathbb{R}^{\mathcal{X}}$ 的子集。它有界。它也是闭集：它的条件都是连续函数之间的等式和不等式，因为由 @eq:entr-small 可知 $H$ 是连续的。所以 $K$ 是紧集（@thm:cpt-heine-borel）。在 $K$ 上，函数 $D(P \,\Vert\, p) = -H(P) + \sum_{a \in S} P(a) \log \frac1{p(a)}$ 连续且有限，所以它有最小值 $E$（@thm:mcont-extreme-value）。如果 $E$ 是 $0$，那么由 @thm:mutu-nonnegative 可知，对某个 $P \in K$ 有 $P = p$。但是 $H(p) < R$，所以 $p \notin K$。
:::

对于比特和 $R = 0.6$，集合 $A_{1000}$ 至多含 $2^{620}$ 个词，精确的数目是 $2^{596.2}$。至多含 $146$ 个 1 的词都在其中，至多含 $146$ 个 0 的词也都在其中。对于成功的概率为 $0.1$ 的硬币，指数是 $E = d(0.1461 \,\Vert\, 0.1) = 0.0151$，因为 $h(0.1461) = 0.6$。两个字母只有 $n + 1$ 种类型，所以 $p^n(A_n^c) \le 1001 \cdot 2^{-15.1} = 0.028$。精确值是 $1.8 \cdot 10^{-6}$。当概率为 $0.05$ 时，指数是 $0.0946$，用的还是同一个集合。

如果信源的熵大于 $R$，那么集合 $A_n$ 就没有用了：由 @thm:aepr-source-coding 可知，它的概率趋于 $0$。所以 $R$ 是一个必须正确的猜测。第 6 章去掉了这最后一个猜测，让码长随词而定。

::: check chk:aepr-types
1. 三个字母、长度为 $n$ 时有多少种类型？在 $\{a, b, c\}$ 上、长度为 $4$ 且类型为 $(\frac12, \frac12, 0)$ 的词有多少个？
2. 一枚骰子被抛掷 $n$ 次。每次都是 $6$ 的概率的指数是多少？用 @lem:aepr-type-class 求它，也直接求它。
3. 当 $a > \frac12$ 时，@cor:aepr-ball 的哪一部分不再成立？在这种情况下，这个和的一个好上界是什么？
:::

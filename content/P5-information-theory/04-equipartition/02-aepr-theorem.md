---
title: 定理
---

设$X_1, X_2, \ldots$是取值于$\mathcal{X}$、服从分布$p$的独立随机变量。一个词的概率是乘积，所以它的对数是一个和：
$$ \log \frac1{p(x^n)} = \sum_{i=1}^n \log \frac1{p(x_i)} . $$ {#eq:aepr-sum}
现在把随机词代入它自己的概率。数$p(X^n)$是随机变量：我们先抽出一个词，再问这个词有多大的可能性。由@eq:aepr-sum，它的对数是一些独立随机变量之和，这些变量服从同一分布，其中每一个的均值都是
$$ \mathbb{E} \log \frac1{p(X_1)} = \sum_x p(x) \log \frac1{p(x)} = H(p) . $$ {#eq:aepr-mean}
所以大数定律立刻说明，$\frac1n \log \frac1{p(X^n)}$接近$H(p)$。

取一个由四个字母$a, b, c, d$组成、概率为$\frac12, \frac14, \frac18, \frac18$的分布。对数值$\log \frac1{p(x)}$分别是$1, 2, 3, 3$，且$H(p) = 1.75$。词$abacadab$的对数值为$1 + 2 + 1 + 3 + 1 + 3 + 1 + 2 = 14$，所以它的概率是$2^{-14}$，而$\frac{14}8 = 1.75$恰好是熵。词$aaaaaaaa$的平均值是$1$，词$dddddddd$的平均值是$3$。实际出现的长词的平均值接近$1.75$。

有多接近？这由一个项的方差决定。

::: definition def:aepr-varentropy (变熵) {lean="none: not in Mathlib"}
设$X$是取值于$\mathcal{X}$、服从分布$p$的随机变量。$p$的**变熵**是$\log \frac1{p(X)}$的方差，
$$ V(p) = \sum_{x : p(x) > 0} p(x) \Bigl( \log \frac1{p(x)} - H(p) \Bigr)^2 . $$ {#eq:aepr-varentropy}
:::

对于四个字母 $V = \frac12 \cdot 0.75^2 + \frac14 \cdot 0.25^2 + \frac14 \cdot 1.25^2 = 0.6875$。对于一枚概率为 $a$ 的硬币，其中 $0 < a < 1$，变量取两个值 $\log \frac1a$ 和 $\log \frac1{1 - a}$，所以
$$ V = a(1 - a) \Bigl( \log \frac{1 - a}a \Bigr)^2 . $$ {#eq:aepr-coin-varentropy}
对于$a = 0.1$，这是$0.09 \cdot (\log 9)^2 = 0.9044$。对于公平硬币，它是$0$。

一个概率为$p(x) = 0$的字母会给出对数$\infty$。这样的字母在$\mathcal{X}$中是允许的，但它们不会出现，证明会说明为什么它们没有妨碍。

::: theorem thm:aepr-iid (渐近等分性质) {lean="none: not in Mathlib"}
设$X_1, X_2, \ldots$是取值于有限集$\mathcal{X}$、服从分布$p$的独立随机变量。以概率1，对所有$n$都有$p(X^n) > 0$。对所有$n \ge 1$和$\varepsilon > 0$，
$$ \mathbb{P}\Bigl( \Bigl\lvert \frac1n \log \frac1{p(X^n)} - H(p) \Bigr\rvert \ge \varepsilon \Bigr) \le \frac{V(p)}{n \varepsilon^2} . $$ {#eq:aepr-chebyshev}
所以$\frac1n \log \frac1{p(X^n)} \to H(p)$依概率收敛到【H(p)】。这几乎必然也成立。这就是**渐近等分性质**。
:::

::: proof
事件$p(X_i) = 0$的概率是$\sum_{x : p(x) = 0} p(x) = 0$。概率为$0$的事件组成可数并，其概率为$0$。所以以概率1，所有$p(X_i)$都为正，于是对所有$n$有$p(X^n) > 0$。

若$p(X_i) > 0$，令$L_i = \log \frac1{p(X_i)}$，否则令$L_i = 0$。变量$L_1, L_2, \ldots$相互独立，且服从同一分布。它们有界：取$m = \min \{ p(x) : p(x) > 0 \}$，则有$0 \le L_i \le \log \frac1m$，因为字母只有有限个。均值为$H(p)$，方差为$V(p)$。

以概率1，对所有$n$，$\frac1n \log \frac1{p(X^n)}$都是$L_1, \ldots, L_n$的均值。弱大数定律（@thm:weak-law）给出@eq:aepr-chebyshev，其右边趋于$0$。这些变量有界，所以$\mathbb{E}(L_i - H(p))^4$是一个有限数。因此，由@thm:strong-law-fourth-moment得到以概率1收敛。
:::

对于$a = 0.1$的硬币，当$n = 1000$和$\varepsilon = 0.05$时，这个上界是$\frac{0.9044}{1000 \cdot 0.0025} = 0.362$。真实概率要小得多。含有$k$个1的词的均值$\frac1n \log \frac1{p(x^n)}$是$0.152 + 3.170 \, \frac kn$。它恰好当$85 \le k \le 115$时与$0.469$相差不超过$0.05$。所以真实概率是$1 - 0.898 = 0.102$。切比雪夫不等式虽然粗糙，但对每个分布和每个$n$都成立，并且趋于$0$。@exr:aepr-hoeffding给出了一个指数衰减的上界。

@fig:aepr-paths展示了定理的强形式。每行表示一次抛掷序列，各行在高度$0.469$处相连。

::: figure fig:aepr-paths {fig=p5-aepr-paths width=1.0}
二十组来自概率为$0.1$的硬币的随机序列。每行显示$\frac1n \log \frac1{p(X^n)}$在$n$从$10$到$2000$之间的值。虚线表示熵$h(0.1) = 0.469$。在$n = 2000$时，所有数值介于$0.432$与$0.508$之间。
:::

## 这里的“相等”是什么意思

“等分”这个词的意思是，概率被平均分配。但这只对指数成立。

::: pitfall pit:aepr-equal (指数几乎相等，并不意味着概率几乎相等。)
取带宽中的两个词，一个含$85$个1，另一个含$115$个1。它们的概率分别为$2^{-421.4}$和$2^{-516.5}$。前者是后者的$9^{30} = 2^{95}$倍。真正几乎相等的是每个字母的指数，即$0.421$和$0.517$。由@eq:aepr-chebyshev可知，指数$\log \frac1{p(X^n)}$与$nH(p)$相差通常不超过$\sqrt n$的某个倍数，但倍数$2^{c \sqrt n}$会无限增长。它只是相对于$2^{nH}$才显得很小。
:::

该定理也不是关于$p(X^n)$的均值。$(0.1^2 + 0.9^2)^n = 0.82^n = 2^{-0.286 n}$这个均值远大于$2^{-0.469 n}$。决定这个均值的，是一些几乎不会出现、但概率较高的词。对数的均值没有这个问题。

再换一种方式理解也很有用。由@thm:aepr-iid可知，每个源都有自己的指数，错误的分布也有另一个指数。如果字母服从分布$p$，而我们用分布$q$计算概率，那么$\frac1n \log \frac1{q(X^n)}$趋于$\sum_x p(x) \log \frac1{q(x)} = H(p) + D(p \,\Vert\, q)$。这就是@eq:mutu-cross；只要对所有满足$p(x) > 0$的字母都有$q(x) > 0$，证明就相同。因此，一个长词能从自身的指数看出哪种分布更适合它。

::: check chk:aepr-theorem
1. 设 $p = (\frac12, \frac14, \frac18, \frac18)$。对于哪些 $n$，@eq:aepr-chebyshev表明 $\frac1n \log \frac1{p(X^n)}$以至少 $0.99$的概率在 $0.1$之内接近 $1.75$？
2. 如果$\mathcal{X}$只有一个字母，定理说明什么？对于在$6$个字母上的均匀分布，定理又说明什么？
3. 一个源服从分布$p = (0.1, 0.9)$，我们使用分布$q = (0.5, 0.5)$。$\frac1n \log \frac1{q(X^n)}$的极限是什么？验证它等于$H(p) + D(p \,\Vert\, q)$。
:::

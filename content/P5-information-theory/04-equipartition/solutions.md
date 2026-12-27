---
title: 答案与解法
---

## 自我检测

::: answer chk:aepr-opening
1. 全零词的似然是另一个词的$9^{100}$倍。但$100$个1的词的概率是$0.0420$，$0$个1的词的概率是$1.7 \cdot 10^{-46}$。
2. 所有$2^{1000}$个词的概率都相同。因此需要$0.898 \cdot 2^{1000}$个词，即$2^{999.8}$。什么都省不下来。
3. 它是$2^{464.4} \cdot 2^{-469.0}$，即含$100$个1的词数乘以每个词的概率。所以它就是恰有$100$个1的概率，约为$0.042$。
:::

::: answer chk:aepr-theorem
1. 条件是$\frac{0.6875}{n \cdot 0.01} \le 0.01$，所以$n \ge 6875$。
2. 只有一个字母时，$p(X^n) = 1$，两边对所有$n$都等于$0$。对于$6$个字母上的均匀分布，每个词$p(x^n) = 6^{-n}$，所以商对每个$n$都等于$\log 6 = 2.585$，没有任何误差。
3. 对每个词，$q(x^n) = 2^{-n}$，所以极限是$1$。并且$H(p) = 0.469$与$D(p \,\Vert\, q) = \log 2 - H(p) = 0.531$之和为$1$。
:::

::: answer chk:aepr-typical
1. 每个词的概率是$\lvert \mathcal{X} \rvert^{-n}$，所以每个词的每个字母对应的指数是$\log \lvert \mathcal{X} \rvert = H(p)$。每个词的差值是$0$。
2. 至多存储$2^{2n}$个数字，因此至多有$2^{2n}$个词能无错恢复。由于$2 < 2.1$，对每个固定的$\delta < 1$和所有足够大的$n$，这都小于$N_n(\delta)$。所以错误概率趋于$1$。
3. 对于两个事件，$\mathbb{P}(A \cap T) \ge \mathbb{P}(A) + \mathbb{P}(T) - 1$。代入$1 - \delta$和$1 - \frac V{n \varepsilon^2}$。
:::

::: answer chk:aepr-speed
1. 它是$\sqrt{687.5} \cdot 2.326 = 61.0$位。因此大约需要$1811$位来代替$1750$。
2. 当$\delta = 0.01$时，$Q^{-1}(\delta) > 0$，所以变熵较大的信源需要更多比特。当$\delta = 0.99$时，$Q^{-1}(\delta)$是负数，该信源需要更少比特。
3. 证明中用$\sqrt{nV}$作除数，而中心极限定理要求方差为正。
:::

::: answer chk:aepr-types
1. 由@thm:stars-and-bars，共有$\binom{n + 2}2$种类型。这一类有$\binom42 = 6$个词。
2. 类型$P$在字母$6$处的概率质量为$1$，所以$H(P) = 0$；对均匀骰子，$D(P \,\Vert\, q) = \log 6$。这一类只有一个词，其概率为$6^{-n} = 2^{-n \log 6}$。指数是$\log 6 = 2.585$。
3. 当$a > \frac12$时，商$\frac a{1 - a}$大于$1$，所以$\bigl( \frac a{1-a} \bigr)^k \ge \bigl( \frac a{1-a} \bigr)^{an}$对$k < an$不成立。界$2^n$总是成立。它很不错，因为当$a \ge \frac12$时，和式中至少包含全部词的一半。
:::

::: answer chk:aepr-rate
1. 走一步后，在块中的位置又均匀了，所以后面字母的分布不变。出现$1$的概率是$\frac23$，且$H(X_1) = h(\frac13) = 0.918$。在$0$之后，下一个字母是$1$。在$1$之后，它是一个$1$或一个$0$，概率相等。所以$H(X_2 \mid X_1) = \frac23$。由前两个字母就能知道位置，所以对$n \ge 3$，$H(X_n \mid X^{n-1}) = 0$，并且$\overline H = 0$。
2. $0 \le \overline H \le 1.2$。块$X^{10}$至少有$H(X_1) + H(X_2 \mid X_1) = 2.7$比特，至多有$1.5 + 9 \cdot 1.2 = 12.3$比特。
3. 把$Y$平移一个位置，相当于把$X$平移两个位置，而且不改变分布。又$H(Y^n) = H(X^{2n})$，所以$\frac1n H(Y^n) = 2 \cdot \frac1{2n} H(X^{2n}) \to 2 \overline H$。
:::

::: answer chk:aepr-markov
1. 每行的熵为$h(0.25) = 0.811$，因此对每个平稳分布，熵率都是$0.811$。
2. 所有满足$\pi(x) > 0$的行$P(x, \cdot)$的熵都必须是$0$。所以每个出现的状态只有一个后继状态。对不可约链来说，这意味着链沿一个环循环。
3. 于是由$Y_1$得$X_1$，所以两边都等于$H(Y_2 \mid Y_1) = H(X_2 \mid X_1)$。两个界在$n = 2$处重合。
:::

::: answer chk:aepr-ergodic
1. 它不是遍历的：$1$的频率是$0$或$1$，而不是$\frac12$。但$p(X^n) = \frac12$，所以$\frac1n \log \frac1{p(X^n)} = \frac1n \to 0 = \overline H$。因此，一个没有遍历性的信源可以具有等分性质。
2. 序列是$0101\ldots$或$1010\ldots$。$0$的频率趋于$\frac12$，这正是$\mathbb{P}(X_1 = 0)$。词$01$从每隔一个的位置开始，所以它的频率趋于$\frac12$，并且$\mathbb{P}(X_1 X_2 = 01) = \frac12$。
3. 两枚硬币的熵都是$h(0.1) = 0.469$。第一枚硬币产生的词在第二枚硬币下的指数大得多，所以较大的项来自实际选中的那枚硬币。极限以概率一等于$0.469$，尽管信源不是遍历的。
:::

## 练习题

::: solution exr:aepr-four-tosses
这里 $H = h(\frac14) = 0.811$。一个含有 $k$ 个 1 的词，每个字母的指数是 $\frac k4 \cdot 2 + (1 - \frac k4) \log \frac43 = 0.415 + 0.396 k$。对于 $k = 0, 1, 2, 3, 4$，分别是 $0.415$、$0.811$、$1.208$、$1.604$ 和 $2$。

当$\varepsilon = 0.1$时，只允许$k = 1$。该集合包含$4$个词：$1000$、$0100$、$0010$、$0001$，其概率为$4 \cdot \frac14 \cdot \frac{27}{64} = 0.422$。

对于$\varepsilon = 0.4$，允许的值为$k = 0, 1, 2$，因为距离分别为$0.396$、$0$和$0.396$。该集合有$1 + 4 + 6 = 11$个词，概率为$\frac{81 + 108 + 54}{256} = 0.949$。

最可能的词是$0000$。它属于$T_{0.4}^4$，不属于$T_{0.1}^4$。
:::

::: solution exr:aepr-count-types
1. 一的个数可以是$0, 1, \ldots, n$，它决定了类型。所以共有$n + 1$种类型。
2. 对$(\frac12, \frac12)$，这一类有$\binom{10}5 = 252$个词，且$2^{nH(P)} = 2^{10} = 1024$。对$(\frac15, \frac45)$，它有$\binom{10}2 = 45$个词，且$2^{10 h(0.2)} = 2^{7.219} = 149$。两种情况下，商都远大于引理中的界$\frac1{121}$。
:::

::: solution exr:aepr-triangle
转移矩阵的列之和也等于$1$，所以均匀分布是平稳的。每行的熵为$h(a)$，所以由@thm:aepr-markov-rate得$\overline H = h(a)$。这在$a = \frac12$时最大，为$1$。当$a = 0$或$a = 1$时，它为$0$，此时游走者只朝一个方向循环。
:::

::: solution exr:aepr-uniform-variance
对于均匀分布，$\log \frac1{p(X)} = \log k$总是成立，因此$V = 0$。对于$(\frac12, \frac14, \frac14)$，对数是$1$或$2$，各占概率$\frac12$。所以$H = 1.5$且$V = \frac14$。对于$n = 400$，修正值是$\sqrt{100} \cdot 2.326 = 23.3$比特，加上$nH = 600$。
:::

::: solution exr:aepr-graph-walk
1. 平稳定律由@ex:markov-graph-walk给出，为$\pi(v) = \frac{\deg v}{2m}$。$v$这一行的分布在它的$\deg(v)$个邻居上是均匀的，因此其熵为$\log \deg(v)$。把两者都代入@eq:aepr-markov-rate。

2. 在一颗星中，中心点的度为$m$，每个叶点的度为$1$。因此，速率是$\frac1{2m} m \log m = \frac12 \log m$。每第二步是自由选择一个叶点，其余步骤都是被决定的。

一条有$m$条边的路径，有$m - 1$个度为$2$的内部顶点，以及两个度为$1$的端点。速率是$\frac{2(m - 1)}{2m} = 1 - \frac1m$。
:::

::: solution exr:aepr-mean-falls
设$h_k = H(X_k \mid X^{k-1})$，其中$h_1 = H(X_1)$。由链式法则，$H(X^n) = h_1 + \cdots + h_n$。由@eq:aepr-decrease，每个满足$k \le n$的$h_k$至少为$h_{n+1}$，因此$H(X^n) \ge n h_{n+1}$。所以
$$ n H(X^{n+1}) = n H(X^n) + n h_{n+1} \le n H(X^n) + H(X^n) = (n + 1) H(X^n) . $$
除以$n(n + 1)$。

相等需要$h_1 + \cdots + h_n = n h_{n+1}$，这意味着$h_1 = h_2 = \cdots = h_{n+1}$。如同@thm:aepr-rate-exists的第3部分一样，这成立当且仅当$X_1, \ldots, X_{n+1}$相互独立。
:::

::: solution exr:aepr-hoeffding
1. 设$L_i = \log \frac1{p(X_i)}$。以概率 1，这些数都落在从$\log \frac1{p_{\max}}$到$\log \frac1{p_{\min}}$的区间内，区间长度为$\Delta > 0$。它们相互独立，均值为$H(p)$。现在把@thm:hoeffding用于$L_1, \ldots, L_n$的均值，就得到$\mathbb{P}(\lvert \frac1n \sum L_i - H(p) \rvert \ge \varepsilon)$的界。落在$T_\varepsilon^n$之外的概率不超过这个界。

2. 这里$\Delta = \log 9 = 3.170$，指数是$2n \cdot 0.0025/10.05 = 0.000498 \, n$。Hoeffding 给出的界是$1.22$、$0.166$和$0.014$。Chebyshev 给出的界是$0.362$、$0.072$和$0.036$。对于$n = 1000$，Hoeffding 的界什么也说明不了。它在$n = 5000$到$n = 10{,}000$之间变得更好，之后下降得快得多。
:::

::: solution exr:aepr-random-box
对数把乘积变成和：$\ln W_n^{1/n} = \frac1n \sum_{i=1}^n \ln X_i$。变量$\ln X_i$独立同分布。它们的均值是$\int_0^1 \ln x \, dx = -1$，并且$\mathbb{E} (\ln X_i)^4 = \int_0^1 (\ln x)^4 \, dx = 24$有限。所以关于均值的四阶矩也有限，由@thm:strong-law-fourth-moment可得$\frac1n \sum \ln X_i \to -1$以概率 1 成立。指数函数是连续的，所以$W_n^{1/n} \to e^{-1} = 0.368$。

由独立性$\mathbb{E} W_n = 2^{-n}$，因此体积为该值的立方体其边长为$\frac12$。这个数值更大。体积的平均值来自少数几个远大于通常情况的盒子。在@sec:aepr-theorem中，$p(X^n)$的平均值也出现同样的现象。
:::

::: solution exr:aepr-function-rate
1. 源$Y$是平稳的，因为它的词是$X$的词的函数。$Y^n$这个词是$X^n$的函数，所以由@prop:entr-functions得$H(Y^n) \le H(X^n)$。两边除以$n$，再令$n \to \infty$。

2. 设$S_1, S_2, \ldots$是相互独立的公平比特，且$X_i = (S_i, S_{i+1})$、$f(s, t) = s$。那么$H(X_1) = 2$，$H(Y_1) = 1$。序列$X^n$和$S^{n+1}$相同，所以$H(X^n) = n + 1$，速率是$1$。源$Y$就是$S$本身，其速率为$1$。
:::

::: solution exr:aepr-golden
平稳分布满足$\pi(1) = a \pi(0)$，所以$\pi(0) = \frac1{1 + a}$。$0$这一行的熵是$h(a)$，$1$这一行的熵是$0$。所以速率是$\frac{h(a)}{1 + a}$。

设 $\varphi = \frac{1 + \sqrt5}2$。则 $\varphi^2 = \varphi + 1$，所以 $\frac1\varphi + \frac1{\varphi^2} = 1$，且 $(\frac1\varphi, \frac1{\varphi^2})$是法则。由 @lem:entr-gibbs对法则 $(1 - a, a)$ 和 $(\frac1\varphi, \frac1{\varphi^2})$，
$$ h(a) \le (1 - a) \log \varphi + a \log \varphi^2 = (1 + a) \log \varphi . $$
所以速率最多为$\log \varphi = 0.694$。当且仅当$a = \frac1{\varphi^2} = 0.382$时取等。

长度为$n$且不含$11$的单词个数是一个斐波那契数，并以$\varphi^n$的速度增长。因此，最优链几乎等量地使用所有这些单词。
:::

::: solution exr:aepr-exact-type
1. 阶乘公式表示为 $\ln n! = n \ln n - n + \frac12 \ln(2 \pi n) + o(1)$。利用 $k = an$ 和 $l = (1 - a)n$，两者均趋近于 $\infty$，我们得到
$$ \ln \binom nk = n \ln n - k \ln k - l \ln l + \frac12 \ln \frac{2 \pi n}{2 \pi k \cdot 2 \pi l} + o(1) . $$
前三个项是 $-n(a \ln a + (1 - a) \ln(1 - a))$，该分数为 $\frac1{2 \pi n a (1 - a)}$。除以 $\ln 2$ 可得该命题。对于 $n = 1000$ 和 $a = 0.1$，公式给出 $468.996 - 4.572 = 464.424$。精确值为 $464.423$。

2. 个数的编码需要$\lceil \log(n + 1) \rceil$比特，列表中的数的编码需要$\lceil \log \binom nk \rceil$比特。当$k = an$时，两者之和为$n h(a) + \log n - \frac12 \log n + O(1)$。所以这个方法比$n h(\frac kn)$多花约$\frac12 \log n$比特。对所有$k$，由@lem:aepr-type-class有$\log \binom nk \le n h(\frac kn)$，所以它从不超过$n h(\frac kn) + \log(n + 1) + 2$比特。它不需要知道$1$的概率。当$n = 1000$和$k = 100$时，需要$10 + 465 = 475$比特。
:::

::: solution exr:aepr-rate-zero
*平稳性。* 固定$M = m$。该序列恰在位置$i$处取 1，这些位置满足$i \equiv U$（模$m$），而$U$在模$m$下均匀分布。平移后的序列$X_2, X_3, \ldots$具有同样的形式，只是满足$U - 1$（模$m$），这同样均匀分布。所以在每一个$m$下，两种起点处的词的概率相同。总概率是对$m$的加权求和，权重为$2^{-m}$，因此也相同。

*速率$0$。* 长度为$n$的词由它的第一个和第二个$1$的位置决定（如果存在的话），因为两者之间的距离是$M$。所以最多只有$1 + n + \binom n2 \le (n + 1)^2$个词会出现。由@thm:entr-bounds得$H(X^n) \le 2 \log(n + 1)$，并且$\frac1n H(X^n) \to 0$。

总是存在一些不确定性。设 $n \ge 1$。以正概率有 $M = 2n$ 和 $U = n$，然后前 $n - 1$ 个字母是 $0$ 和 $X_n = 1$。以正概率有 $M = 2n$ 和 $U = n + 1$（或 $M = 2$ 和 $U = 0$ 对于 $n = 1$）。那么前 $n$ 个字母是 $0$。因此，在给定有 $n - 1$ 个零的词的情况下，$X_n$ 同时取两个值的概率为正，且 $H(X_n \mid X^{n-1}) > 0$。
:::

::: solution exr:aepr-graph-rate
1. 所有$Q(x, y)$都$\ge 0$，并且$\sum_y Q(x, y) = \frac{\lambda v(x)}{\lambda v(x)} = 1$。它们恰在边处为正。图中从每个顶点到每个顶点都有路径，所以这条链是不可约的。设$\pi$是它的平稳分布。对一条边，$\log \frac1{Q(x, y)} = \log \lambda + \log v(x) - \log v(y)$。所以速率等于
$$ \sum_{x, y} \pi(x) Q(x, y) \log \frac1{Q(x, y)} = \log \lambda + \sum_x \pi(x) \log v(x) - \sum_y \pi(y) \log v(y) = \log \lambda , $$
其中最后一项求和使用了$\sum_x \pi(x) Q(x, y) = \pi(y)$。

2. 设$P$是沿边走的链的矩阵，$\pi$是$P$的一个平稳分布。若$P(x, y) > 0$，则$Q(x, y) > 0$。对每一行应用@lem:entr-gibbs，得$H(P(x, \cdot)) \le \sum_y P(x, y) \log \frac1{Q(x, y)}$。乘以$\pi(x)$再求和。与第 1 部分相同的计算，现在利用$\sum_x \pi(x) P(x, y) = \pi(y)$，给出速率$\le \log \lambda$。

3. 设$A w = \mu w$，$w \ne 0$，其中$\mu$和$w$可以是复数。设$c$是数$\frac{\lvert w(x) \rvert}{v(x)}$中的最大者，并在$x$处取得。则$c > 0$，并且
$$ \lvert \mu \rvert \, c \, v(x) = \Bigl\lvert \sum_y A(x, y) w(y) \Bigr\rvert \le \sum_y A(x, y) \, c \, v(y) = c \lambda v(x) . $$
所以 $\lvert \mu \rvert \le \lambda$。在 @exr:aepr-golden中，边是 $0 \to 0$、$0 \to 1$和 $1 \to 0$。方程是 $v(0) + v(1) = \lambda v(0)$和 $v(0) = \lambda v(1)$，因此 $\lambda^2 = \lambda + 1$和 $\lambda = \varphi$。最佳速率是 $\log \varphi$，正如我们所发现的。
:::

::: solution exr:aepr-universal-exponent
由@eq:aepr-universal，$-\frac1n \log p^n(A_n^c) \ge E - \frac{\lvert \mathcal{X} \rvert}n \log(n + 1)$。所以只需对每个$\eta > 0$，找到$p^n(A_n^c)$的不小于$E + 2\eta$的下界。

由于$R < \log \lvert \mathcal{X} \rvert$，存在具有$H(P) \ge R$的规律，且所有偏离$p$的情况都是有限的，因为$p$为正。设$P^*$为具有$H(P^*) \ge R$和$D(P^* \,\Vert\, p) = E$的规律。设$r$为均匀规律，且$P_t = (1 - t) P^* + t r$适用于$0 < t < 1$。熵是凹函数（@thm:entr-concave），因此$H(P_t) \ge (1 - t) R + t \log \lvert \mathcal{X} \rvert > R$。函数$P \mapsto D(P \,\Vert\, p)$在正的$p$下是连续的。因此我们可以选择$t$，使其满足$D(P_t \,\Vert\, p) < E + \eta$。

对每个$n$，存在长度为$n$的类型$Q_n$，使得对所有$a$有$\lvert Q_n(a) - P_t(a) \rvert \le \frac1n$。构造方法是：把所有$n P_t(a)$向下取整。这样总和比实际需要的少一个小于$\lvert \mathcal{X} \rvert$的整数，然后给这么多个字母各加$1$。由连续性，$H(Q_n) \to H(P_t) > R$和$D(Q_n \,\Vert\, p) \to D(P_t \,\Vert\, p)$。所以对所有足够大的$n$，类$T(Q_n)$落在$A_n^c$中，且$D(Q_n \,\Vert\, p) < E + 2 \eta$。由@lem:aepr-type-class的第 3 部分，
$$ p^n(A_n^c) \ge p^n(T(Q_n)) \ge (n + 1)^{-\lvert \mathcal{X} \rvert} \, 2^{-n(E + 2\eta)} . $$
对于较大的 $n$，指数位于 $E - \eta$ 和 $E + 3 \eta$ 之间，对每个 $\eta > 0$ 成立。
:::

::: solution exr:aepr-zero-variance
1. 每个可能出现的词的概率是$k^{-n}$，所以一个集合的概率为$1 - \delta$当且仅当它至少包含$y = (1 - \delta) k^n$个这样的词。因此$N_n(\delta) = \lceil y \rceil$，并且$\log y \le \log N_n(\delta) \le \log(y + 1)$。这里$nH(p) = n \log k$，所以$\log y = nH(p) + \log(1 - \delta)$。由于$k \ge 2$，有$y \to \infty$，并且$\log(y + 1) - \log y = \log(1 + \frac1y) \to 0$。

2. 假设 $V(p) > 0$。由 @thm:aepr-second-order 可知，差值除以 $\sqrt n$ 趋于 $\sqrt V \, Q^{-1}(\delta)$。这并不等于 $0$，因为 $Q^{-1}(\delta) = 0$ 仅在 $\delta = \frac12$ 时成立。所以差值的无界，即该差值无界。因此 $V(p) = 0$，再由 @rem:aepr-zero-variance，$p$ 在其支撑集上均匀分布。

3. 对于$\delta = \frac12$，该定理只说明差值除以$\sqrt n$趋于$0$，并没有说明差值是否有界。@exr:aepr-least-table中的数值表明，对于有偏硬币，差值可能像$\log n$那样增长，但我们还没有证明这一点。
:::

::: solution exr:aepr-exponential
1. 若 $f(x_i) = y_i$ 对所有 $i \le n - 1$ 成立，则$X^n = x^n$与$Y^{n-1} = y^{n-1}$同时发生的概率是$\pi(x_1) \prod_{i=1}^{n-1} P(x_i, x_{i+1})$，否则为$0$。对 $j \le n - 1$，设 $\beta_j(x)$ 是在 $X_j = x$ 条件下$Y_j^{n-1} = y_j^{n-1}$的概率，并设 $\beta_n(x) = 1$。由马尔可夫性质，给定 $Y^{n-1} = y^{n-1}$ 和 $X_1, \ldots, X_i$，且满足 $X_i = x$ 时，下一状态为 $x'$ 的概率是
$$ K_i(x, x') = \frac{P(x, x') \, \beta_{i+1}(x')}{\sum_z P(x, z) \, \beta_{i+1}(z)} . $$
它仅取决于$x$，所以在此条件下，状态构成一条链。分母中的和对每个$x$都为正，因为$P$为正，而$\beta_{i+1}$并非处处等于$0$：词$y^{n-1}$的概率为正。

2. 分子至少为$m \beta_{i+1}(x')$，分母至多为$M \sum_z \beta_{i+1}(z)$。所以当$\nu_i(x') = \frac{\beta_{i+1}(x')}{\sum_z \beta_{i+1}(z)}$时，$K_i(x, x') \ge \theta \nu_i(x')$成立，而这是一个分布律。

3. 这里所有信息都是关于$Y^{n-1} = y^{n-1}$这一条件的。若$\theta = 1$，则$K_i(x, \cdot) = \nu_i$，且$X_{i+1}$与$X_1$独立。令$\theta < 1$。则当$K'_i(x, \cdot)$是一个分布律时，$K_i(x, \cdot) = \theta \nu_i + (1 - \theta) K'_i(x, \cdot)$成立。因此我们可以分两步构造$X_{i+1}$。第一步，$X_i$通过一个擦除信道，该信道以概率$\theta$将它替换为$e$，其结果是$Z$。若$Z = e$，我们按分布律$\nu_i$抽取$X_{i+1}$；否则按分布律$K'_i(Z, \cdot)$抽取。因此$X_1 \to X_i \to Z \to X_{i+1}$，再由@thm:mutu-data-processing和@exr:mutu-erasure
$$ I(X_1; X_{i+1}) \le I(X_1; Z) = (1 - \theta) \, I(X_1; X_i) . $$
从$I(X_1; X_1) = H(X_1 \mid Y^{n-1} = y^{n-1})$出发，经过$n - 1$步后得到$I(X_1; X_n) \le (1 - \theta)^{n-1} H(X_1 \mid Y^{n-1} = y^{n-1})$。

字母$Y_n$是$X_n$的函数，因此在相同的条件下，$I(X_1; Y_n) \le I(X_1; X_n)$成立。对词$y^{n-1}$求平均。然后
$$ H(Y_n \mid Y^{n-1}) - H(Y_n \mid Y^{n-1}, X_1) = I(X_1; Y_n \mid Y^{n-1}) \le (1 - \theta)^{n-1} H(X_1 \mid Y^{n-1}) \le (1 - \theta)^{n-1} H(X_1) . $$
对于@sec:aepr-markov中的噪声视图，我们有$m = 0.01$和$M = 0.81$，所以$\theta = 0.012$。真实速度远好于这个界。结论是：速度是指数级的。
:::

::: solution exr:aepr-least-table
函数`LogLeast`在`examples/P5/typical/`中给出精确值。表中列出了这些值，括号内是$nH + \sqrt{nV} \, Q^{-1}(\delta)$偏大的量。

| $n$ | $nH$ | $\delta = 0.01$ | $\delta = 0.1$ | $\delta = 0.5$ |
| --- | --- | --- | --- | --- |
| $100$ | $46.90$ | $62.86$ ($6.17$) | $54.68$ ($4.41$) | $42.95$ ($3.95$) |
| $200$ | $93.80$ | $118.49$ ($6.60$) | $105.49$ ($5.55$) | $89.36$ ($4.44$) |
| $500$ | $234.50$ | $277.01$ ($6.96$) | $256.07$ ($5.68$) | $229.40$ ($5.10$) |
| $1000$ | $469.00$ | $531.54$ ($7.42$) | $501.11$ ($6.42$) | $463.40$ ($5.60$) |
| $2000$ | $937.99$ | $1029.19$ ($7.74$) | $985.51$ ($6.99$) | $931.89$ ($6.10$) |
| $5000$ | $2344.98$ | $2493.00$ ($8.41$) | $2423.51$ ($7.65$) | $2338.22$ ($6.76$) |

从$n = 500$到$n = 5000$，误差增加了$1.45$、$1.97$和$1.66$比特。项$\frac12 \log n$增大了$1.66$。所以第三项的一个好估计是$-\frac12 \log n$，其误差保持有界。对于$\delta = 0.5$，每一行的误差都是$\frac12 \log n + 0.62$，最多相差$0.02$。对于其他值，这些量会稍微跳动，因为该集合通常终止于“含相同个数的 1”的一类词之内。
:::

::: solution exr:aepr-lean-choose
设$p = \frac kn$，它严格位于$0$和$1$之间。二项和中的一项给出$\binom nk p^k (1 - p)^{n - k} \le 1$。而$e^{n h(p)}$是$p^k (1 - p)^{n - k}$的倒数，因为$np = k$且$n(1 - p) = n - k$。下面的第一个定理就是只取一项的那一步。

```lean
import Mathlib.Analysis.SpecialFunctions.BinaryEntropy
import Mathlib.Data.Nat.Choose.Sum
import Mathlib.Tactic

/-- One term of the binomial sum is at most the whole sum. -/
theorem choose_term_le_one {n k : ℕ} (hkn : k ≤ n) {p q : ℝ} (hp : 0 ≤ p) (hq : 0 ≤ q)
    (hpq : p + q = 1) : p ^ k * q ^ (n - k) * (n.choose k : ℝ) ≤ 1 := by
  have h := add_pow p q n
  rw [hpq, one_pow] at h
  rw [h]
  have hk : k ∈ Finset.range (n + 1) := Finset.mem_range.mpr (by omega)
  refine Finset.single_le_sum (f := fun m => p ^ m * q ^ (n - m) * (n.choose m : ℝ)) ?_ hk
  intro m _
  exact mul_nonneg (mul_nonneg (pow_nonneg hp _) (pow_nonneg hq _)) (Nat.cast_nonneg _)

theorem choose_le_exp_binEntropy {n k : ℕ} (hk : 0 < k) (hkn : k < n) :
    (n.choose k : ℝ) ≤ Real.exp (n * Real.binEntropy (k / n)) := by
  have hn : (0 : ℝ) < n := by exact_mod_cast hk.trans hkn
  have hk' : (0 : ℝ) < k := by exact_mod_cast hk
  have hkn' : (k : ℝ) < n := by exact_mod_cast hkn
  obtain ⟨p, hp⟩ : ∃ p : ℝ, p = k / n := ⟨_, rfl⟩
  have hp0 : 0 < p := hp ▸ div_pos hk' hn
  have hp1 : 0 < 1 - p := by
    rw [hp, sub_pos, div_lt_one hn]
    exact hkn'
  have hnp : (k : ℝ) = n * p := by
    rw [hp]
    field_simp
  have term := choose_term_le_one hkn.le hp0.le hp1.le (add_sub_cancel p 1)
  have e1 : p ^ k = Real.exp (k * Real.log p) := by
    rw [← Real.log_pow, Real.exp_log (pow_pos hp0 k)]
  have e2 : (1 - p) ^ (n - k) = Real.exp (((n - k : ℕ) : ℝ) * Real.log (1 - p)) := by
    rw [← Real.log_pow, Real.exp_log (pow_pos hp1 _)]
  have weight : p ^ k * (1 - p) ^ (n - k) = Real.exp (-(n * Real.binEntropy p)) := by
    rw [e1, e2, ← Real.exp_add, Nat.cast_sub hkn.le, Real.binEntropy, Real.log_inv,
      Real.log_inv, hnp]
    congr 1
    ring
  rw [← hp]
  rw [weight, Real.exp_neg, inv_mul_le_iff₀ (Real.exp_pos _), mul_one] at term
  exact term
```

对于$k = 0$和$k = n$，两边都是$1$，因为 Mathlib 中有$\ln 0 = 0$。
:::

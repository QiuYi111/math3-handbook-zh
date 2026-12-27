---
title: 答案与解法
---

## 自测

::: answer chk:mutu-opening
1. 它是$\frac12 \log 1.5 + \frac12 \log 0.5 = -0.208$。
2. 第一种尾部情况会拿走他所有的钱，所以对数变为$-\infty$。代价中有项$0.5 \log \frac{0.5}0 = \infty$。在可能发生的一侧下注零，是最严重的错误。
:::

::: answer chk:mutu-divergence
1. $D(p \,\Vert\, q) = 2 \cdot \frac12 \log 2 = 1$. 对于另一个方向，$q$在第三位是正数，而$p$在那里的值是$0$，所以$D(q \,\Vert\, p) = \infty$。
2. 对于$x \in A$，商$p_A(x)/p(x)$等于$1/p(A)$。因此$D(p_A \,\Vert\, p) = \log \frac1{p(A)}$。
3. 相等需要$a_i n = a$适用于所有$i$。因此所有$a_i$都相等，这包括所有都为$0$的情况。
:::

::: answer chk:mutu-information
1. $Y$是$X$的函数，所以$H(Y \mid X) = 0$，且$I(X; Y) = H(Y) = 1$。
2. 至多 $I(X; Y) \le H(Y) \le 20$ 比特，由 @thm:entr-bounds 可得。若哈希值在 $20$ 比特的单词上均匀分布，则它是 $20$。
3. $I(X_1; Y) = 0$ 和 $I(X_2; Y \mid X_1) = 0$，因为 $X_3$ 使 $Y$ 成为公平比特，无论 $X_1$ 和 $X_2$ 取什么值。若 $X_1$ 和 $X_2$ 已知，则 $Y$ 给出 $X_3$，所以 $I(X_3; Y \mid X_1, X_2) = 1$。全部信息都来自最后一个比特。
:::

::: answer chk:mutu-convexity
1. 设$U$是一个比特，且$\mathbb{P}(U = 1) = \lambda$。设$X$在$U = 1$时服从$p_1$，在$U = 0$时服从$p_2$。那么$X$服从$p$。由@eq:mutu-mean-divergence可知，左边是$I(U; X)$，且$I(U; X) \le H(U) = h(\lambda)$。
2. 两个信道都给出$1$比特，因为从输出可以确定输入。混合信道对每个输入都有公平的输出比特，所以信息量是$0$。
:::

::: answer chk:mutu-data-processing
1. 它介于 $0$ 和 $0.1$ 之间。它至多是两个数中较小的一个，且可以等于 $0$。
2. 经过 $k + 1$ 步后的两个分布是 $p_k W$ 和 $q_k W$，其中 $W$ 是单步信道。由 @thm:mutu-divergence-processing 得 $D(p_{k+1} \,\Vert\, q_{k+1}) \le D(p_k \,\Vert\, q_k)$。
3. 设$X$和$R$是相互独立的公平比特，且$Y = (X, R)$，$Z = g(Y) = X$。这两个数都是$1$。在$R$中，$Y$不提供关于$X$的信息。
:::

::: answer chk:mutu-contraction
1. 两个噪声合在一起，以概率$0.1 * 0.2 = 0.26$翻转比特。我们有$(1 - 0.52)^2 = 0.2304$，这等于$0.64 \cdot 0.36$。
2. 同@ex:mutu-three-bits，$I(U; Y^n) = 1 - h(p_n)$，其中$1 - 2p_n = (1 - 2p)^n$。它至多为$(1 - 2p)^{2n}$，而定理给出$(1 - 2p)^2$。当$n$很大时，奇偶性几乎丢失全部信息。
3. 若$X_n$和$X^{n-1}$独立，则@eq:mutu-independent-condition。当$U = X_1 = X_2$时，我们有$J = I(U; X_1 \mid X_2) = 0$，但$I(U; Y_1) > 0$。
:::

::: answer chk:mutu-pinsker
1. 总变差至多为 $\sqrt{0.001 \cdot \frac{\ln 2}2} = 0.0186$。因此概率介于 $0.281$ 和 $0.319$ 之间。
2. 仅当$a = \frac12$时成立。当$a \ne \frac12$时，导数@eq:mutu-pinsker-derivative在$b$从$a$到$\frac12$之间（除$b = \frac12$外）严格同号。因此$b = \frac12$处的值大于$b = a$处的值，二者之差为$0$。
3. 两者都允许，因为总变差是对称的。数值$D(q \,\Vert\, p) = 0.02905$略小于$D(p \,\Vert\, q) = 0.02945$，所以它给出更好的界$n \ge 81$，而不是$n \ge 80$。
:::

::: answer chk:mutu-testing
1. 误报是在 $p$ 下犯的错误，漏诊的病人是在 $q$ 下犯的错误。所以指数是$D(p \,\Vert\, q)$，即健康分布相对于患病分布的散度。
2. $10^{-6}$等于$2^{-19.9}$。所以$n$约为$\frac{19.9}{0.5} \approx 40$，误差是阶为$\sqrt n$的项。
3. 在$p$下，前两个字母的每个$2^n$个单词的概率为$2^{-n}$；在$q$下，每个单词的概率为$4^{-n}$。我们需要其中$\lceil 0.99 \cdot 2^n \rceil$个，所以$\beta_n = \lceil 0.99 \cdot 2^n \rceil 4^{-n} \approx 0.99 \cdot 2^{-n}$。这里$D = 1$，$\sigma = 0$。下界和上界分别是$n$和$n + \log \frac2{0.99} = n + 1.01$，真值约为$n + 0.01$。
:::

::: answer chk:mutu-max-entropy
1. 均匀分布的均值是$1$，它在三个字母上的所有分布中熵最大。均值为$2$时，只有一种可能的分布，即全部概率都在字母$2$上。
2. 两个独立比特的分布。$X$和$Y$的分布固定，且$H(X, Y) = H(X) + H(Y) - I(X; Y)$。所以前两项是固定的。最大值在$I(X; Y) = 0$时取到。
3. 在唯一性证明中需要中点属于$C$，在$p_t \in C$这一步中也需要。存在性部分不用它。
:::

## 练习题

::: solution exr:mutu-loaded-dice
1. $p(x)/q(x)$的对数是$-1, 0, 0, 1, 2, 2$。所以$D(p \,\Vert\, q) = -\frac14 + \frac18 + \frac28 + \frac28 = 0.375$。反过来，符号改变，且$D(q \,\Vert\, p) = \frac12 - \frac1{16} - \frac2{32} - \frac2{32} = 0.3125$。
2. 各个问题数分别为$\log \frac1{q(x)}$，所以平均数是$H(p) + D(p \,\Vert\, q)$，由@eq:mutu-cross得。这里$H(p) = 2 \cdot \frac14 \cdot 2 + 4 \cdot \frac18 \cdot 3 = 2.5$。他需要$2.875$个问题。若有$2, 2, 3, 3, 3, 3$个问题，平均数是$2.5$。
:::

::: solution exr:mutu-three-bits-sum
$S$的分布是$(\frac18, \frac38, \frac38, \frac18)$，熵为$H(S) = 1.811$。若已知$X_1$，则$S - X_1$是两个公平比特之和，熵为$1.5$。所以$I(X_1; S) = 0.311$。若已知$X_1$和$X_2$，则剩下一个公平比特，所以$I(X_1, X_2; S) = 0.811$。已知$X_2$时，和$S$与$X_1 + X_3$告诉的信息相同，所以由@ex:mutu-two-bits得$I(X_1; S \mid X_2) = 0.5$。这与链式法则一致：$I(X_2; S) + I(X_1; S \mid X_2) = 0.311 + 0.5$。
:::

::: solution exr:mutu-infinite
1. $D(p \,\Vert\, q) = \infty$，因为$q$给第二个字母的概率为$0$。因此$D(q \,\Vert\, p) = \log \frac1{0.9} = 0.152$。
2. 当且仅当第二个字母出现时，输出“$p$”。这在$q$下不会发生。唯一另一个单词是所有位置都是第一个字母的单词，它在$q$下的概率是$1$，所以它不能属于$A$。在$p$下的错误概率是$0.9^n$。当$n \ge \frac{\ln 100}{\ln(1/0.9)} = 43.7$时，它至多为$0.01$，所以从$n = 44$起成立。
:::

::: solution exr:mutu-self
使用$I(X; Y) = H(Y) - H(Y \mid X)$。当$Y = X$时和当$Y = g(X)$时，第二项都是$0$。所以两个值分别是$H(X)$和$H(g(X))$。

因为$I(X; Y) = H(X) - H(X \mid Y)$，等式$I(X; Y) = H(X)$成立当且仅当$H(X \mid Y) = 0$。也就是说，对每个概率为正的$y$，给定$Y = y$时$X$的分布集中在一个点上。因此，存在函数$g$，使得以概率$1$有$X = g(Y)$。
:::

::: solution exr:mutu-markov-condition
1. 这是@thm:mutu-data-processing证明的第一行：$I(X; Y) + 0 = I(X; Z) + I(X; Y \mid Z)$。所以$I(X; Y \mid Z) \le I(X; Y)$。
2. $X_0 \to X_1 \to X_2$是马尔可夫三元组。所以值为$I(X_0; X_1) - I(X_0; X_2) = 0.531 - 0.320 = 0.211$。
:::

::: solution exr:mutu-entropy-concave
设$0 < \lambda < 1$和$s = \lambda p + (1 - \lambda) r$。对固定的$x$，把引理用于$a_1 = \lambda p(x)$、$a_2 = (1 - \lambda) r(x)$、$b_1 = \lambda$和$b_2 = 1 - \lambda$。则$b = 1$，且
$$ \lambda p(x) \log p(x) + (1 - \lambda) r(x) \log r(x) \ge s(x) \log s(x) . $$
将$x$相加并改变符号。当且仅当对每个$x$成立时等式成立，即当$a_1 = b_1 a$成立。这即是$\lambda p(x) = \lambda s(x)$，所以$p(x) = s(x)$，因而$p(x) = r(x)$。等式恰好在$p = r$时成立。
:::

::: solution exr:mutu-sufficient
1. 对于$u$和$t$，当$\mathbb{P}(U = u, T = t) > 0$时，有$\mathbb{P}(T = t \mid U = u) = g(t, u) \sum_{x' : T(x') = t} k(x')$。所以对于$T(x) = t$，
$$ \mathbb{P}(X = x \mid T = t, U = u) = \frac{k(x)}{\sum_{x' : T(x') = t} k(x')} . $$
这与$u$无关，所以$U \to T \to X$。由于$T$是$X$的函数，因此$U \to X \to T$。由@thm:mutu-data-processing中的等号情形得$I(U; T) = I(U; X)$。

2. 一个$j$面骰子投掷$n_j$次所得序列的概率为$\prod_j u(j)^{n_j}$。它是$u$、$T = (n_1, \ldots, n_6)$和$k = 1$的函数。所以六个数字$n_j$没有丢失任何信息。
:::

::: solution exr:mutu-binomial
1. 设$p^n$和$q^n$分别为两枚硬币所得序列的分布。则由@prop:mutu-divergence-chain得$D(p^n \,\Vert\, q^n) = n \, d(a \,\Vert\, b)$。正面次数是序列的函数，因此$D(B_{n,a} \,\Vert\, B_{n,b}) \le n \, d(a \,\Vert\, b)$。出现$k$个正面时，序列的概率之比为$\frac{a^k (1 - a)^{n - k}}{b^k (1 - b)^{n - k}}$，对所有含$k$个正面的序列都相同，所以$B_{n,a}(k)/B_{n,b}(k)$是同一个数。因此两种散度是同一对数的平均，二者相等。
2. $100 \cdot 0.02945 = 2.945$ 比特。
:::

::: solution exr:mutu-chi-square
1. 对数在$(0, \infty)$上是凹的。由@prop:jensen-finite，应用于$-\log$及点$x$与$p(x) > 0$，
$$ \sum_x p(x) \log \frac{p(x)}{q(x)} \le \log \sum_x \frac{p(x)^2}{q(x)} . $$
因为$\frac{(p - q)^2}q = \frac{p^2}q - 2p + q$在每一位上，$\sum_x \frac{p(x)^2}{q(x)} = 1 + \chi^2(p, q)$。第二个不等式是$\ln(1 + t) \le t$。

2. 设 $t = d_{TV}(p, q)$。每个 $\lvert p(x) - q(x) \rvert$至多为 $t$，且它们的和为 $2t$。因此 $\sum_x (p(x) - q(x))^2 \le 2t^2$和$\chi^2(p, q) \le 2t^2/q_0$。使用第1部分。

3. 这里$\chi^2 = 2 \cdot \frac{0.01}{0.5} = 0.04$。两个上界分别是$\log 1.04 = 0.0566$和$\frac{0.04}{\ln 2} = 0.0577$。散度为$0.0290$，而 Pinsker 不等式给出的下界为$0.0289$。所以第一部分的界大约是真实值的两倍。
:::

::: solution exr:mutu-uniform-chain
设$u$为均匀分布，因此$uW = u$。由@thm:mutu-divergence-processing得$D(p_{k+1} \,\Vert\, u) = D(p_k W \,\Vert\, uW) \le D(p_k \,\Vert\, u)$。由于$D(p \,\Vert\, u) = \log m - H(p)$，这表示$H(p_{k+1}) \ge H(p_k)$。
:::

::: solution exr:mutu-stationary
1. 我们有 $\pi W = \pi$。所以 $D(p_{k+1} \,\Vert\, \pi) = D(p_k W \,\Vert\, \pi W) \le D(p_k \,\Vert\, \pi)$。
2. 由$0.1 \pi_1 = 0.4 \pi_2$得$\pi = (0.8, 0.2)$。各分布为$(0, 1)$、$(0.4, 0.6)$、$(0.6, 0.4)$和$(0.7, 0.3)$。各散度为$2.322$、$0.551$、$0.151$和$0.041$。各熵为$0$、$0.971$、$0.971$和$0.881$。熵先上升后下降，因此需要@exr:mutu-uniform-chain中的均匀平稳分布。
:::

::: solution exr:mutu-erasure
若字母丢失，则为$E = 1$；否则为$E = 0$。$E$是$Y$的函数，且与$(U, X)$无关。因此$I(U; Y) = I(U; E, Y) = I(U; E) + I(U; Y \mid E) = I(U; Y \mid E)$。已知$E = 1$时，$Y = e$为常数，信息为$0$。已知$E = 0$和$Y = X$，且在该条件下$(U, X)$定律不变，因此信息为$I(U; X)$。均值为$(1 - \alpha) I(U; X)$。
:::

::: solution exr:mutu-small-tilt
设$\lvert g \rvert \le M$和$\lvert \varepsilon \rvert M \le \frac12$。则所有$q_\varepsilon(x) \ge 0$，其和为$1$。

1. $D(p \,\Vert\, q_\varepsilon) = -\frac1{\ln 2} \sum_x p(x) \ln(1 + \varepsilon g(x))$. 由@thm:taylor-lagrange，得$\ln(1 + t) = t - \frac{t^2}2 + O(t^3)$适用于$\lvert t \rvert \le \frac12$。线性项相加得到$0$，因为$\sum_x p(x) g(x) = 0$。二次项得出该结论。
2. $D(q_\varepsilon \,\Vert\, p) = \frac1{\ln 2} \sum_x p(x) (1 + \varepsilon g(x)) \ln(1 + \varepsilon g(x))$，且$(1 + t) \ln(1 + t) = t + \frac{t^2}2 + O(t^3)$。线性项又是$0$。
:::

::: solution exr:mutu-chernoff
1. 对$0 \le \lambda \le 1$，令$r_\lambda(x) = p(x)^\lambda q(x)^{1 - \lambda} 2^{-\varphi(\lambda)}$，它是一个概率分布，并令$v(x) = \log \frac{p(x)}{q(x)}$。由于$p^\lambda q^{1 - \lambda} = q \, 2^{\lambda v}$，对@eq:mutu-mean-derivative的计算给出
$$ \varphi'(\lambda) = \sum_x r_\lambda(x) v(x) , \qquad \varphi''(\lambda) = \ln 2 \cdot \Big( \sum_x r_\lambda(x) v(x)^2 - \varphi'(\lambda)^2 \Big) . $$
方括号内的内容是$v$在$r_\lambda$下的方差。如果$v$为常数，则$p$是$q$的倍数，因此$p = q$。故得$\varphi'' > 0$，且$\varphi$严格凸。

   也 $\varphi(0) = \varphi(1) = 0$。因此最小值为负数，且在某个 $\lambda^* \in (0, 1)$ 处取得，满足 $\varphi'(\lambda^*) = 0$。令 $r = r_{\lambda^*}$。由 $\log \frac{r}{q} = \lambda^* v + C$ 和 $\log \frac rp = (\lambda^* - 1) v + C$ 以及 $\sum_x r(x) v(x) = 0$ 得到 $D(r \,\Vert\, q) = C = D(r \,\Vert\, p)$。

2. 设$A$为满足$p^n(x^n) > q^n(x^n)$的字组成的集合。在$A$上成立$q^n \le (p^n)^{\lambda^*} (q^n)^{1 - \lambda^*}$，而在$A$之外，对$p^n$也成立同样的界。所有字上的$(p^n)^{\lambda^*} (q^n)^{1 - \lambda^*}$之和为$\big( \sum_x p(x)^{\lambda^*} q(x)^{1 - \lambda^*} \big)^n = 2^{-nC}$。因此$q^n(A) \le 2^{-nC}$且$p^n(A^c) \le 2^{-nC}$。

3. 设$A$为任一检验。则$r^n(A) \ge \frac12$或$r^n(A^c) \ge \frac12$。在第一种情形下，对配对$(r, q)$和$\varepsilon = \frac12$使用@eq:mutu-stein的右半部分。它给出$q^n(A) \ge 2^{-nC - 2\sigma \sqrt n - 2}$，其中$\sigma^2$是$\log \frac{r}{q}$在$r$下的方差。在第二种情形下，配对$(r, p)$对$p^n(A^c)$给出同类上界。令$c$为两个数$2 \sigma$中的较大者。

对于硬币$0.5$和$0.6$，我们得到$C = 0.0073$。这是$D(p \,\Vert\, q)$的四分之一：两个误差合计需要大约四倍的样本量。
:::

::: solution exr:mutu-best-constant
给定$U$，比特$X$有概率$\frac12 \pm \delta$，而$Y$有概率$\frac12 \pm (1 - 2p) \delta$由@eq:mutu-star得出。$X$和$Y$是公平的。因此$I(U; X) = d(\frac12 + \delta \,\Vert\, \frac12)$和$I(U; Y) = d(\frac12 + (1 - 2p) \delta \,\Vert\, \frac12)$。根据@thm:mutu-pinsker证明的最后一步，得$d(\frac12 + \varepsilon \,\Vert\, \frac12)/\varepsilon^2 \to \frac2{\ln 2}$。所以商趋于$(1 - 2p)^2$，且不存在更小的因子对所有$\delta$成立。
:::

::: solution exr:mutu-tree
设$\eta = (1 - 2p)^2$。树的所有位均为公平的，由深度的归纳法可得。

1. 设 $S' = S + N$ 模 $2$，噪声 $N$ 与 $S$ 独立。对所有 $s', z$，有 $\mathbb{P}(S' = s', N = z) = \mathbb{P}(S = s' + z) \, \mathbb{P}(N = z) = \frac12 \mathbb{P}(N = z)$ 成立，其中 $s' + z$ 模 $2$。因此 $N$ 与 $S'$ 独立，而 $S = S' + N$ 是 $S'$ 的含噪副本。字 $L'$ 由 $S'$ 及子节点下方的噪声组成。这些噪声与 $(S', N)$ 独立，因此 $N$ 与 $(S', L')$ 独立。故 $L' \to S' \to S$，其中第二步用到二元对称信道。@thm:mutu-contraction 取 $U = L'$、$X = S'$ 和 $Y = S$ 时给出 $I(S; L') \le \eta \, I(S'; L')$。

2. 设$L^{(1)}, \ldots, L^{(b)}$为$L_n$中位于$b$个子节点之下的部分。给定$S$时，它们相互独立。所以
$$ I(S; L_n) = H(L_n) - H(L_n \mid S) \le \sum_{i=1}^b H(L^{(i)}) - \sum_{i=1}^b H(L^{(i)} \mid S) = \sum_{i=1}^b I(S; L^{(i)}) , $$
由@cor:entr-subadditivity及熵的链式法则。根据第1部分，每一项至多是孩子与它下方深度为$n - 1$的比特之间的信息量的$\eta$倍。这等于$I(S; L_{n-1})$，因为孩子下方的树属于同一类树。所以$I(S; L_n) \le b \eta \, I(S; L_{n-1})$。当$I(S; L_0) = H(S) = 1$成立时，由归纳法可得结论。

   @thm:mutu-contraction-many要求噪声之前的比特相互独立。深度为$n - 1$的比特并不独立，因为它们来自同一个根节点。有$b$个子节点的节点在噪声之前给出$b$个相等的比特。当深度为$1$且$b = 2$时，这就是@sec:mutu-contraction中两次带噪观测的例子，其中因子$\eta$太小。

3. $I(S; L_n)$ 是联合分布的 $(S, L_n)$ 的散度，相对于其边际分布的乘积。事件 $\{(s, l) : g(l) = s\}$ 在乘积分布下具有概率 $\frac12$，因为在该情形下 $S$ 是一个独立于 $L_n$ 的公平比特。根据 @thm:mutu-pinsker、$I(S; L_n) \ge \frac2{\ln 2} \big( \mathbb{P}(g(L_n) = S) - \frac12 \big)^2$，即该主张。对于 $b \eta < 1$，信息趋于 $0$，且每次猜测正确的概率至多为 $\frac12 + o(1)$。叶子数量增加，但根节点丢失了。例如，$b = 2$ 和 $p = 0.2$ 给出 $b \eta = 0.72$，而对于 $n = 10$，每次猜测正确的概率至多为 $0.614$。
:::

::: solution exr:mutu-four-bits
1. 对五种噪声，最大值都是$1 - h(p)$，具体为$0.9192$、$0.7136$、$0.5310$、$0.1887$和$0.0290$。只有八个函数取到它：$x_i$和$1 - x_i$。程序位于`examples/P5/divergence/`中的`All`处，其测试验证了这一点。
2. 第二个值分别为$0.8947$、$0.6687$、$0.4810$、$0.1606$和$0.0241$。对五种噪声，它们都属于同一类共$128$个函数：与某个函数$x_i$或$1 - x_i$恰好在一个字上不同的函数。例如，在所有满足$x_4 = 0$的字上取$1$，仅有一个字例外。
:::

::: solution exr:mutu-lean-log-sum
对$t > 0$，引理`Real.log_le_sub_one_of_pos`在$\frac{bt}a$处给出$a - bt \le a \ln \frac ab - a \ln t$。对两项及$t = (a_1 + a_2)/(b_1 + b_2)$，左端相加为$0$。

```lean
import Mathlib.Analysis.SpecialFunctions.Log.Basic
import Mathlib.Tactic

theorem log_sum_term {a b t : ℝ} (ha : 0 < a) (hb : 0 < b) (ht : 0 < t) :
    a - b * t ≤ a * Real.log (a / b) - a * Real.log t := by
  have h := Real.log_le_sub_one_of_pos (show 0 < b * t / a by positivity)
  rw [Real.log_div (mul_pos hb ht).ne' ha.ne', Real.log_mul hb.ne' ht.ne'] at h
  rw [Real.log_div ha.ne' hb.ne']
  have ha0 : a ≠ 0 := ha.ne'
  have h1 : a * (b * t / a) = b * t := by
    field_simp
  have h2 := mul_le_mul_of_nonneg_left h ha.le
  rw [mul_sub a (b * t / a), h1] at h2
  linarith

theorem log_sum_two {a₁ a₂ b₁ b₂ : ℝ} (ha₁ : 0 < a₁) (ha₂ : 0 < a₂)
    (hb₁ : 0 < b₁) (hb₂ : 0 < b₂) :
    (a₁ + a₂) * Real.log ((a₁ + a₂) / (b₁ + b₂)) ≤
      a₁ * Real.log (a₁ / b₁) + a₂ * Real.log (a₂ / b₂) := by
  have ht : 0 < (a₁ + a₂) / (b₁ + b₂) := by positivity
  have h₁ := log_sum_term ha₁ hb₁ ht
  have h₂ := log_sum_term ha₂ hb₂ ht
  have h₃ : b₁ * ((a₁ + a₂) / (b₁ + b₂)) + b₂ * ((a₁ + a₂) / (b₁ + b₂)) = a₁ + a₂ := by
    have hb : b₁ + b₂ ≠ 0 := by positivity
    rw [← add_mul]
    field_simp
  linarith
```
:::

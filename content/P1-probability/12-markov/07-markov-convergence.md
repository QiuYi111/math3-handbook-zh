---
title: 收敛到平稳分布
---

@fig:n-step中的分布趋近于平稳分布，而@fig:periodic-chain中的分布不趋近。本节证明：有限、不可约、非周期的链，从每个初始状态出发，其分布都收敛到平稳分布。证明不用矩阵，也不用特征值。它让两个链的副本一直运行到相遇为止；这个想法出自 Wolfgang Doeblin，1938年[@doeblin1938]。

## 定律之间的距离

::: definition def:total-variation (总变差距离)
$S$上两个分布$\mu$和$\nu$之间的**总变差距离**是
$$ d_{TV}(\mu, \nu) = \max_{B \subseteq S} |\mu(B) - \nu(B)| . $$
:::

::: lean def:total-variation
:::

距离是两个分布对同一事件给出的概率之差的最大值。它在0和1之间。当$\mu = \nu$时距离为0；当这两个分布分别集中在不相交的集合上时，距离为1。当$S$无限时，这个最大值是上确界，但下一个命题表明它确实能达到。

::: proposition prop:markov-tv-formula (距离的公式)
设$B^* = \{i : \mu(i) > \nu(i)\}$。则
$$ d_{TV}(\mu, \nu) = \mu(B^*) - \nu(B^*) = \frac12 \sum_{i \in S} |\mu(i) - \nu(i)| . $$ {#eq:markov-tv}
:::

::: proof
证明留待@exr:markov-tv-formula。
:::

::: lean prop:markov-tv-formula
:::

Go 包中的函数`TV`计算@eq:markov-tv。在天气链中，从晴天出发和从雨天出发各走一步后的分布分别是$(0.7, 0.2, 0.1)$和$(0.2, 0.3, 0.5)$。它们的距离是$\frac12 (0.5 + 0.1 + 0.4) = 0.5$，在事件“晴天”上取得。

## 耦合

::: definition def:coupling (耦合)
$S$上两个分布$\mu$和$\nu$的一个**耦合**，是在同一个概率空间上的一对随机变量$(X, Y)$，满足$X \sim \mu$和$Y \sim \nu$。
:::

::: lean def:coupling
:::

任何一对分布都有耦合：取相互独立的$X$和$Y$即可。另一些耦合则尽量让$X$和$Y$取相同的值。

::: lemma lem:coupling-inequality (耦合不等式)
如果$(X, Y)$是$\mu$和$\nu$的耦合，那么$d_{TV}(\mu, \nu) \le \mathbb{P}(X \ne Y)$。
:::

::: proof
对于每一个事件 $B$，
$$ \mu(B) - \nu(B) = \mathbb{P}(X \in B) - \mathbb{P}(Y \in B) \le \mathbb{P}(X \in B, Y \notin B) \le \mathbb{P}(X \ne Y) , $$
因为$\{X \in B\}$包含在$\{X \in B, Y \notin B\}$与$\{Y \in B\}$的并集中。交换$X$和$Y$即得另一个方向的不等式。
:::

::: lean lem:coupling-inequality
:::

要估计两个分布之间的距离，可以构造服从这两个分布的变量，使它们以高概率相等。对于马尔可夫链，这两个变量取链的两个副本。

## 收敛定理

::: theorem thm:markov-convergence (收敛定理)
设$P$为定义在有限集合$S$上的不可约非周期链的转移矩阵，其平稳分布为$\pi$。存在常数$C$和$\alpha < 1$，使得
$$ d_{TV}(\mu P^n, \pi) \le C \alpha^n $$
对每个初始分布$\mu$和每个$n \ge 0$都成立。特别地，对所有状态$i$和$j$，有$P^n(i, j) \to \pi(j)$。
:::

::: proof
设$\nu$是$S$上的任意分布。设$(X_n)$是从$\mu$出发的链，$(Y_n)$是从$\nu$出发的链，二者相互独立。对$W_n = (X_n, Y_n)$是$S \times S$上的马尔可夫链，其转移矩阵为
$$ Q\big((x, y), (x', y')\big) = P(x, x') \, P(y, y') , $$
因为由@prop:markov-path，这一对链的一条路径的概率等于其两部分路径概率的乘积。对n归纳得$Q^n((x, y), (x', y')) = P^n(x, x') P^n(y, y')$。由@prop:markov-positive-power，存在$n_0$，使得对所有$n \ge n_0$都有$P^n > 0$，所以$Q^{n_0}$的每个元素都为正，对链是不可约的。固定状态$k$，令$T$为满足$X_n = Y_n$的第一个$n$时刻。那么$T \le H_{(k, k)}$，即对链中状态$(k, k)$的首达时间。对这对链应用@lem:markov-geometric-tail，存在$m$和$\varepsilon > 0$，使得$\mathbb{P}(T > tm) \le (1 - \varepsilon)^t$。

在时刻$T$，两个副本处于同一状态，此后它们的未来分布相同。确切地说，令$m \le n$和$l, j \in S$。事件$\{T = m, X_m = l\}$只依赖于$W_0, \dots, W_m$，且包含在$\{W_m = (l, l)\}$中。给定这个事件，由@prop:markov-restart可知，这一对副本从$(l, l)$重新开始，因此$X_n$和$Y_n$都以概率$P^{n-m}(l, j)$等于$j$。对$m \le n$和$l$求和：
$$ \mathbb{P}(X_n = j, \ T \le n) = \mathbb{P}(Y_n = j, \ T \le n) . $$
所以$X_n$和$Y_n$的分布只在事件$\{T > n\}$上不同：
$$ \sum_j |\mathbb{P}(X_n = j) - \mathbb{P}(Y_n = j)| = \sum_j |\mathbb{P}(X_n = j, T > n) - \mathbb{P}(Y_n = j, T > n)| \le 2 \, \mathbb{P}(T > n) . $$
由@prop:markov-tv-formula得$d_{TV}(\mu P^n, \nu P^n) \le \mathbb{P}(T > n)$。现在取$\nu = \pi$，使$\nu P^n = \pi$。当$tm \le n < (t + 1) m$时，
$$ d_{TV}(\mu P^n, \pi) \le (1 - \varepsilon)^t \le \frac{1}{1 - \varepsilon} \big((1 - \varepsilon)^{1/m}\big)^n , $$
这就是要证的结论，其中$C = \frac{1}{1 - \varepsilon}$和$\alpha = (1 - \varepsilon)^{1/m}$。引理中的常数$m$和$\varepsilon$对这对链的每个起点都成立，所以$C$和$\alpha$不依赖于$\mu$。取$\mu$为集中在$i$处的分布，得$|P^n(i, j) - \pi(j)| \le d_{TV}(\mu P^n, \pi) \to 0$。
:::

::: lean thm:markov-convergence
:::

证明不仅说明收敛性：$d_{TV}(\mu P^n, \nu P^n) \le \mathbb{P}(T > n)$对任意两个起点成立。@exr:markov-coupling-glue构造了这个不等式背后引理的耦合。一条链按$Y$运行到时刻$T$，之后在$X$下继续运行，它仍是从$\nu$出发的链，并且只有在$T > n$时与$X_n$不同。

Go 包中的函数`CouplingTime`让两个副本运行，直到它们相遇。

::: example ex:markov-coupling-weather (耦合两条天气链)
一个天气链副本从晴天出发，另一个从雨天出发。@fig:coupling展示了一次运行，它们在时刻 6 相遇；精确的尾部概率$\mathbb{P}(T > n)$由 6 对状态$x \ne y$上的对链算出。平均相遇时间为$\mathbb{E}[T] = 3.572$，且$\mathbb{P}(T > 5) = 0.1886$。经过$n$步后，两个分布的差距在$n = 1$时为$0.5$，在$n = 2$时为$0.24$，在$n = 5$时为$0.0256$，远低于$\mathbb{P}(T > 5)$。独立副本是不好的耦合：它们只能偶然相遇。更好的耦合使界更紧。
:::

::: figure fig:coupling {fig=p1-coupling width=1}
(a) 天气链的两个副本分别从晴天和雨天出发（S、C、R 分别表示晴、阴、雨）。它们独立移动，直到首次处于同一状态，时刻为$T = 6$，此后一起移动。(b) 对数刻度下，相遇时间的尾部概率$\mathbb{P}(T > n)$（点）与经过$n$步后从晴天和雨天出发的两个分布之间的差距$d_n$（圆圈）。耦合不等式使每个圆圈都在对应点的下方。差距在$n = 1$、2 和 6 时分别为$0.5$、$0.24$和$0.0121$。
:::

@fig:convergence-tv展示了天气链和厄伦费斯特链到平稳分布的距离。对从晴天出发的天气链，距离在$n = 5$时为$0.01196$，在$n = 10$时为$2.837 \cdot 10^{-4}$，在$n = 20$时为$1.597 \cdot 10^{-7}$。这些值每步约缩小为原来的$\lambda_2 = 0.4732$，即第 2 节的第二特征值。耦合证明给出了某个速率$\alpha < 1$，而特征值给出了最佳速率。

::: figure fig:convergence-tv {fig=p1-convergence-tv width=1}
对数刻度下的距离 $d_{TV}(\mu P^n, \pi)$。(a) 从各状态出发的天气链，虚线为$\lambda_2^n$，$\lambda_2 = 0.4732$。从晴天出发，距离在$n = 5$时为$0.01196$，在$n = 20$时为$1.597 \cdot 10^{-7}$。(b) 有 3 个球、从状态 0 出发的厄伦费斯特链（圆圈）周期为 2，其距离在$n \ge 2$时保持为$\frac12$。懒惰链$\frac12 (P + I)$（点）是非周期的，其距离像$\left(\frac23\right)^n$那样下降；在$n = 5$时为$\frac{8}{81}$。
:::

周期性的厄伦费斯特链说明了为什么定理需要非周期性。从状态 0 出发，在每个偶数时刻，链都处于$\{0, 2\}$，其平稳概率为$\frac18 + \frac38 = \frac12$，因此距离至少是$\frac12$。从 0 和从 1 出发的两个副本永远不会相遇：它们的状态奇偶性始终不同。懒惰链以概率$\frac12$保持原地，两个副本可以相遇，距离趋于 0。

多少步能使距离变小？对所有初始分布$\mu$，第一个满足$d_{TV}(\mu P^n, \pi) \le \frac14$的$n$称为混合时间。这是现代马尔可夫链理论的核心问题，参见 David Levin、Yuval Peres 和 Elizabeth Wilmer 的著作[@levin2017]。一个著名的结论：大约 7 次鸽尾式洗牌就能混合一副 52 张的牌。

::: pitfall pit:markov-convergence-path
这个定理讲的是分布，不是路径。$X_n$的分布收敛到$\pi$，但链本身一直在动：天气一直在变，$X_n$没有极限。收敛的是每个状态的概率。另外，定理中的速率取决于链。一条很少在两个状态组之间移动的链混合得慢，即使它是不可约且非周期的。
:::

::: check chk:markov-convergence
1. 计算$\mu = (0.5, 0.3, 0.2)$和$\nu = (0.2, 0.3, 0.5)$的$d_{TV}(\mu, \nu)$。
2. 对天气链，取$\pi = \frac{1}{46}(21, 13, 12)$，计算$d_{TV}(P(0, \cdot), \pi)$。
3. 在 6 个顶点的环上，从相邻顶点出发的两个独立简单随机游走，为什么永远不会相遇？
:::

---
title: 练习
---

::: exercise exr:markov-weather-paths {level=1}
在天气链@ex:markov-weather中，今天是晴天。

1. 求接下来三天为多云、多云、下雨的概率。
2. 求三天后下雨的概率，即在@ex:markov-weather-two中从$P^2$的行读取$P^3(0, 2)$。
3. 求接下来三天都不下雨的概率。
:::

::: exercise exr:markov-two-state {level=1}
一条在$\{0, 1\}$上的马尔可夫链，转移概率$P(0, 1) = a$，$P(1, 0) = b$，其中$0 < a + b < 2$。

1. 由数学归纳法证明$P^n(0, 0) = \frac{b}{a + b} + \frac{a}{a + b} (1 - a - b)^n$。
2. 求平稳分布，并求$P^n(0, 0)$的极限。
3. $a = b = 1$会发生什么？
:::

::: exercise exr:markov-doubly-stochastic {level=1}
有限集合$S$上的一个转移矩阵，如果各列之和也等于1，就称为双随机矩阵。证明在$S$上的均匀分布是它的平稳分布。一副牌按某种规则洗牌：每次从所有排列中等概率地选出一种，并且每次洗牌的分布都相同。解释为什么在牌的$52!$种排列上取均匀分布时，它是平稳分布。
:::

::: exercise exr:markov-classes-find {level=1}
一条在$\{1, 2, 3, 4, 5, 6\}$上的链，转移箭头有$1 \to 2$、$2 \to 1$、$2 \to 3$、$3 \to 4$、$4 \to 5$、$5 \to 3$、$5 \to 6$、$6 \to 6$，每个箭头概率为正，没有别的箭头。求各个互通类，指出哪些是闭的，并求每个状态的周期。
:::

::: exercise exr:markov-roulette {level=1}
兰兰玩轮盘赌，每次押一单位赌红色，赢的概率为$p = \frac{18}{37}$。她一开始有10单位，资金达到0或20时停止。用@prop:gamblers-ruin求破产的概率和下注次数的期望。并与公平游戏比较。
:::

::: exercise exr:markov-function {level=2}
设$(X_n)$是$\{1, 2, 3\}$上的链，从均匀分布出发，以概率1按$1 \to 2 \to 3 \to 1$移动。设$Y_n = f(X_n)$，其中$f(1) = f(2) = a$，$f(3) = b$。证明$(Y_n)$不是马尔可夫链：比较$\mathbb{P}(Y_2 = a \mid Y_1 = a, Y_0 = a)$与$\mathbb{P}(Y_2 = a \mid Y_1 = a, Y_0 = b)$。
:::

::: exercise exr:markov-patterns {level=2}
抛一枚公平的硬币。

1. 用第一步分析法证明：等到第一次出现“正、反”这一模式时，平均要抛掷4次。
2. 求第一次出现连续三个正面时，抛掷次数的期望。
3. HH和HT在每对相邻时刻出现的概率都等于$\frac14$。用文字解释为什么HH平均需要更长的时间。
:::

::: exercise exr:markov-reflecting-walk {level=2}
在$\{0, 1, \dots, N\}$上的一条游走，从0以概率1走到1，从每个$0 < i < N$以$\frac12$的概率走到$i \pm 1$中的每一处。设$k_i$为从$i$首次到达$N$的平均时间。写出第一步方程，并证明$k_i = N^2 - i^2$。因此，从0出发的游走平均需要$N^2$步才能走到距离为$N$的位置。
:::

::: exercise exr:markov-period-gcd {level=2}
一个状态$i$位于转移图的两个环上，环长分别为3和5。该链回到$i$只能依次绕这些环。求$i$的周期。求集合$R(i)$，并对每个$n \ge N$求满足$n \in R(i)$的最小$N$。与@exr:markov-large-returns中的上界$q^2$比较。
:::

::: exercise exr:markov-biased-walk {level=2}
设$(X_n)$为$\mathbb{Z}$上的游走，$P(i, i + 1) = p$，$P(i, i - 1) = q = 1 - p$，其中$p \ne \frac12$。

1. 证明 $P^{2n}(0, 0) = \binom{2n}{n} (pq)^n \le (4pq)^n$，并证明 $4pq < 1$。
2. 由此可知该游走是常返的，由@thm:recurrence-criterion。
3. 用强大数定律解释这个结果。
:::

::: exercise exr:markov-king {level=2}
王在空棋盘上移动，每一步在其合法落点中等概率选一个。在角落的王有3种走法，在边上的有5种，在棋盘内部的有8种。求平稳分布，以及从角落出发的王回到该角落的平均步数。
:::

::: exercise exr:markov-restart {level=2}
证明@prop:markov-restart。把$A$写成事件$\{X_0 = i_0, \dots, X_m = i_m\}$的不相交并，其中$i_m = i$，再对这些路径求和@eq:markov-path。
:::

::: exercise exr:markov-large-returns {level=2}
证明@lem:markov-aperiodic-power。先把1写成$A$中有限个元素的整数线性组合$c_1 a_1 + \dots + c_r a_r$，用@thm:bezout，并对$r$归纳。再把正项和负项分别合并成$p$和$q$，使$p - q = 1$，并把每个$n \ge q^2$写成若干个$p$与$q$之和。
:::

::: exercise exr:markov-mean-time-eq {level=2}
证明@thm:first-step-analysis的第2部分。从$k_i = \sum_{m \ge 1} \mathbb{P}_i(H_A \ge m)$（@prop:tail-formula）出发；最小性部分按第1部分的归纳法来证。
:::

::: exercise exr:markov-central-binomial {level=2}
证明 @lem:markov-central-binomial。说明 $a_n = \prod_{k=1}^{n} \frac{2k - 1}{2k}$，并将每个因式的平方与 $\frac{2k - 1}{2k + 1}$ 和 $\frac{k - 1}{k}$ 比较。
:::

::: exercise exr:markov-geometric-tail {level=2}
证明@lem:markov-geometric-tail。选取$m_i$使$P^{m_i}(i, k) > 0$。令$m$为最大的$m_i$，$\varepsilon$为满足$P^{m_i}(i, k)$的最小非负整数，对$t$归纳，结合@prop:markov-restart证明$\mathbb{P}_i(H_k > tm)$。然后用尾公式和第一步分析。
:::

::: exercise exr:markov-tv-formula {level=2}
证明 @prop:markov-tv-formula。对于一个事件 $B$，将 $\mu(B) - \nu(B)$ 与 $\mu(i) - \nu(i)$ 在 $B \cap B^*$ 上的和进行比较，并利用两种分布的总质量均为 1。
:::

::: exercise exr:markov-lean {level=2 lean=true}
在 Mathlib 中，`Matrix.rowStochastic R n`是所有元素非负、每行之和为1的方阵的集合，也就是有限集上@def:transition-matrix的转移矩阵。它是矩阵乘法下的子幺半群。完成证明。

```lean
open Matrix

example {n : Type*} [Fintype n] [DecidableEq n] (P Q : Matrix n n ℝ)
    (hP : P ∈ rowStochastic ℝ n) (hQ : Q ∈ rowStochastic ℝ n) :
    P * Q ∈ rowStochastic ℝ n := by
  sorry

example {n : Type*} [Fintype n] [DecidableEq n] (P : Matrix n n ℝ)
    (hP : P ∈ rowStochastic ℝ n) (k : ℕ) :
    P ^ k ∈ rowStochastic ℝ n := by
  sorry
```

然后说明第二例题表达了本章的哪个命题，并解释第一个例题为何是该命题的归纳步骤。
:::

::: lean exr:markov-lean
:::

::: exercise exr:markov-pagerank-compute {level=2 compute=true}
用`examples/P1/markov`中的函数`Google`和`PowerIteration`，在@ex:markov-pagerank的网络取阻尼因子$d = 0.5$、$0.85$、$0.99$和容差$10^{-12}$进行计算。对每个$d$报告PageRank和步数。当$d$增大时，第3、4、5页的排名如何变化，为什么？
:::

::: exercise exr:markov-return-compute {level=2 compute=true}
用`examples/P1/markov`中的函数`ReturnFraction`估计$\mathbb{Z}^d$上的简单随机游走在$10^4$步内回到0的概率，对$d = 1, 2, 3$做$10^4$次游走。与返回概率1、1和$0.3405$比较。取$d = 1$时，把没有返回的游走所占比例与$a_{5000} = \binom{10000}{5000} 2^{-10000}$比较。
:::

::: exercise exr:markov-excursions {level=3}
设$(X_n)$是常返不可约链，从$k$出发，$\tau_1 < \tau_2 < \cdots$为它访问$k$的时刻$n \ge 1$。令$L_1 = \tau_1$，对$r \ge 2$令$L_r = \tau_r - \tau_{r-1}$。用@prop:markov-restart证明：对所有正整数$l_1, \dots, l_r$，
$$ \mathbb{P}_k(L_1 = l_1, \dots, L_r = l_r) = \prod_{s=1}^{r} \mathbb{P}_k(T_k = l_s) . $$
所以各次游程的长度相互独立，每个都与$T_k$同分布。这一步在@thm:markov-ergodic的证明中留给你完成。
:::

::: exercise exr:markov-coupling-glue {level=3}
在@thm:markov-convergence的证明中，令$Z_n = Y_n$对$n < T$成立，$Z_n = X_n$对$n \ge T$成立。

1. 证明$(Z_n)$是马尔可夫链，转移矩阵为$P$，初始分布为$\nu$。提示：已知到时刻$n$为止这一对变量的过去，无论$T \le n$是否成立，$Z$的下一个状态都服从分布$P(Z_n, \cdot)$。
2. 由@lem:coupling-inequality推导出$d_{TV}(\mu P^n, \nu P^n) \le \mathbb{P}(T > n)$。
:::

::: exercise exr:markov-pagerank-rate {level=3}
设$G$为PageRank矩阵，阻尼因子为$d$，作用于$m$个页面。写出$G = (1 - d) U + d Q$，其中$U$的每一行是均匀分布律，$Q$是仅遵循链接的浏览者矩阵，对于没有链接的页面，其行采用均匀分布。

1. 证明对任意两个分布律$\mu$和$\nu$，都有$\mu U = \nu U$，因此$\mu G - \nu G = d (\mu - \nu) Q$。
2. 证明对每个转移矩阵$Q$，都有$\sum_j |(\mu - \nu) Q (j)| \le \sum_i |\mu(i) - \nu(i)|$。
3. 由此可得$d_{TV}(\mu G^n, \pi) \le d^n$，其中$\pi$是PageRank平稳分布。
:::

::: exercise exr:markov-tree-reversible {level=3}
设$P$是有限集合上的不可约转移矩阵，$P(i, j) > 0$当且仅当$P(j, i) > 0$。假设对每个这样的有序对$i \ne j$，以$ij$为边构成的图是一棵树。证明该链是可逆的。提示：固定一个根$r$，设$\pi(r) = 1$，沿从$r$到每个顶点的唯一路径定义$\pi$，并满足@eq:markov-detailed-balance。然后进行归一化。
:::

::: exercise exr:markov-polya-three {level=4 source=polya1921}
本题完成对@thm:polya-recurrence在$d = 3$情形下的证明。设$Q_n$为数$\frac{n!}{i! \, j! \, k!} 3^{-n}$除以$i + j + k = n$中的最大值。

1. 证明最大值在$i$、$j$、$k$相差至多1时取得。提示：若$i \ge j + 2$，比较$(i, j, k)$与$(i - 1, j + 1, k)$的项。
2. 利用斯特林公式（@thm:stirling）证明，存在常数$c$，使得对所有$n \ge 1$都有$Q_n \le \frac{c}{n}$。
3. 由此推出，在$\mathbb{Z}^3$上的随机游走满足$\sum_n P^{2n}(0, 0) < \infty$。
4. 波利亚还证明了，在$\mathbb{Z}^d$上的随机游走对每个$d \ge 3$都是暂留的。将这一论证推广到$\mathbb{Z}^4$。
:::

## 议一议

1. 棋盘游戏中，掷骰子决定棋子走几步。棋子的位置构成马尔可夫链吗？纸牌游戏中，打出的牌不放回，这又构成马尔可夫链吗？
2. 天气链是不可逆的。现实中的天气是可逆的吗？如果将天空的景象倒放成电影，会是什么样子？
3. 页秩指出，如果重要页面链接到某页面，则该页面就很重要。这种定义是否循环？平稳定律如何解决这一问题？
4. 在公平的赌博中与财力雄厚的赌场对赌，赌徒最终以概率1破产，但平均财富始终等于初始财富。这两件事怎么会同时成立？

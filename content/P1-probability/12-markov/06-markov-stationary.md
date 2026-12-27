---
title: 平稳分布
---

在@fig:n-step中，经过$n$天后，天气的分布趋于$\frac{1}{46}(21, 13, 12)$。链一旦具有某种分布并保持它，这种分布就是平稳分布。本节说明：有限不可约链恰好有一个平稳分布，并把这一分布与平均返回时间联系起来。

::: definition def:stationary-distribution (平稳分布)
状态空间$S$上的分布$\pi$是转移矩阵$P$的**平稳分布**，也称平稳律，如果
$$ \sum_{i \in S} \pi(i) \, P(i, j) = \pi(j) \quad \text{for each } j \in S . $$ {#eq:markov-stationary}
行形式为$\pi P = \pi$。
:::

::: lean def:stationary-distribution
:::

如果$X_0$具有分布$\pi$，那么由@thm:chapman-kolmogorov，$X_1$具有分布$\pi P = \pi$；再由归纳法，每个$X_n$都具有分布$\pi$。还有更多成立。由@prop:markov-path，序列$X_1, X_2, \dots$是转移矩阵为$P$、初始分布为$\pi P = \pi$的链。因此它与$X_0, X_1, \dots$具有相同的分布：从$\pi$开始的链，从每个时刻起看起来都一样。链仍在移动，只是它的分布保持不变。

方程@eq:markov-stationary是流量的平衡。把$\pi(i)$看作$i$处的沙量，每一步都把其中的比例$P(i, j)$移到$j$。到达$j$的沙量是$\sum_i \pi(i) P(i, j)$，当它等于原来在那里的沙量时，该分布就是平稳的。

::: example ex:markov-weather-stationary (天气的平稳规律)
对于天气链，方程@eq:markov-stationary是
$$ \pi_0 = 0.7 \pi_0 + 0.3 \pi_1 + 0.2 \pi_2 , \quad \pi_1 = 0.2 \pi_0 + 0.4 \pi_1 + 0.3 \pi_2 , \quad \pi_2 = 0.1 \pi_0 + 0.3 \pi_1 + 0.5 \pi_2 . $$
三个方程相加得$\pi_0 + \pi_1 + \pi_2 = \pi_0 + \pi_1 + \pi_2$，因此其中一个方程可由其余两个推出。利用前两个方程及条件$\pi_0 + \pi_1 + \pi_2 = 1$。第一个方程给出$3 \pi_0 = 3 \pi_1 + 2 \pi_2$，第二个方程给出$6 \pi_1 = 2 \pi_0 + 3 \pi_2$。它们的解与$(21, 13, 12)$成正比，所以
$$ \pi = \left(\tfrac{21}{46}, \tfrac{13}{46}, \tfrac{12}{46}\right) \approx (0.4565, 0.2826, 0.2609) . $$
检查第三个方程：$0.1 \cdot 21 + 0.3 \cdot 13 + 0.5 \cdot 12 = 2.1 + 3.9 + 6 = 12$。
:::

::: example ex:markov-ehrenfest-stationary (埃伦费斯特罐模型)
对于有$M$个球的埃伦费斯特链，分布$\pi(k) = \binom{M}{k} 2^{-M}$是平稳的。这是参数为$M$和$\frac12$的二项分布（@def:binomial）：每个球独立地以概率$\frac12$在左罐中。为验证@eq:markov-stationary，状态$k$可由$k - 1$和$k + 1$到达：
$$ \binom{M}{k - 1} \frac{M - k + 1}{M} + \binom{M}{k + 1} \frac{k + 1}{M} = \binom{M}{k} \frac{k}{M} + \binom{M}{k} \frac{M - k}{M} = \binom{M}{k} , $$
利用恒等式$\binom{M}{k-1}(M - k + 1) = \binom{M}{k} k$和$\binom{M}{k+1}(k + 1) = \binom{M}{k}(M - k)$。当$M = 3$时，分布为$\frac18 (1, 3, 3, 1)$。
:::

## 存在性与唯一性

有限不可约链会很快回到每个状态。下一个引理精确地说明了这一点。对于状态$k$，回顾第 4 节中的击中时间$H_k = H_{\{k\}}$和第 5 节中的返回时间$T_k$。

::: lemma lem:markov-geometric-tail (击中时间具有几何尾。)
设链在有限集合$S$上是不可约的，且$k$是一个状态。存在整数$m \ge 1$和数$\varepsilon > 0$，使得对每个状态$i$和每个$t \ge 0$都有$\mathbb{P}_i(H_k > tm) \le (1 - \varepsilon)^t$。特别地，有$\mathbb{E}_i[H_k] \le \frac{m}{\varepsilon}$和$\mathbb{E}_k[T_k] < \infty$。
:::

::: proof
证明留待@exr:markov-geometric-tail。
:::

::: lean lem:markov-geometric-tail
:::

::: theorem thm:stationary-exists-unique (平稳分布的存在性与唯一性)
有限集$S$上的不可约链恰有一个平稳分布$\pi$。它对每个$k$都有$\pi(k) > 0$，并且
$$ \pi(k) = \frac{1}{\mathbb{E}_k[T_k]} . $$ {#eq:markov-kac}
:::

::: proof
存在性。固定一个状态$k$，对每一个$j$，令$\nu(j)$为从$k$出发的一次游走中，在时间$0, 1, \dots, T_k - 1$访问$j$的平均次数。
$$ \nu(j) = \sum_{n=0}^{\infty} \mathbb{P}_k(X_n = j, \ n < T_k) . $$
然后 $\nu(k) = 1$，因为$k$在$T_k$之前唯一的访问时间是时刻0。也由尾部公式得$\sum_j \nu(j) = \sum_n \mathbb{P}_k(T_k > n) = \mathbb{E}_k[T_k]$，且由@lem:markov-geometric-tail可知其为有限值。

现在在时间$1, \dots, T_k$处统计访问次数，代替$0, \dots, T_k - 1$。链在时间0和$T_k$时处于$k$，中间没有任何时刻处于该状态，因此对于任何$j$，访问次数均不变：
$$ \nu(j) = \sum_{n=1}^{\infty} \mathbb{P}_k(X_n = j, \ n \le T_k) . $$
事件$\{n \le T_k\}$表示$X_1, \dots, X_{n-1}$不为$k$。因此$\{X_{n-1} = i, \ n \le T_k\}$只依赖于$X_0, \dots, X_{n-1}$，并且在此条件下，由@prop:markov-restart，$X_n = j$的概率为$P(i, j)$。按$X_{n-1}$的取值$i$分类：
$$ \nu(j) = \sum_{n=1}^{\infty} \sum_i \mathbb{P}_k(X_{n-1} = i, \ n - 1 < T_k) \, P(i, j) = \sum_i \nu(i) \, P(i, j) . $$
所以$\pi = \nu / \mathbb{E}_k[T_k]$是一个平稳定律，具有$\pi(k) = \frac{1}{\mathbb{E}_k[T_k]}$。

唯一性。设$\pi$为任意平稳分布，以$X_0 \sim \pi$运行链。固定$k$。对$s \ge 0$，令$b_s = \mathbb{P}_\pi(X_0 \ne k, X_1 \ne k, \dots, X_s \ne k)$，并令$b_{-1} = 1$。对$n \ge 1$，
$$ \mathbb{P}_\pi(X_0 = k, X_1 \ne k, \dots, X_{n-1} \ne k) = \mathbb{P}_\pi(X_1 \ne k, \dots, X_{n-1} \ne k) - b_{n-1} = b_{n-2} - b_{n-1} , $$
其中最后一步利用了$X_1, X_2, \dots$与$X_0, X_1, \dots$同分布。左边是$\pi(k) \mathbb{P}_k(T_k \ge n)$。对$n = 1, \dots, N$求和；右边逐项相消：
$$ \pi(k) \sum_{n=1}^{N} \mathbb{P}_k(T_k \ge n) = 1 - b_{N-1} . $$
当$N \to \infty$时，由尾部公式，左边趋于$\pi(k) \mathbb{E}_k[T_k]$。右边，由@lem:markov-geometric-tail知$b_{N-1} \le \sum_i \pi(i) \mathbb{P}_i(H_k > N - 1)$，而它趋于0。所以，对每个$k$都有$\pi(k) \mathbb{E}_k[T_k] = 1$。这就确定了$\pi$，因此平稳分布唯一，并且它正是存在性部分中所得到的分布：
:::

::: lean thm:stationary-exists-unique
:::

公式@eq:markov-kac是卡克引理，以马克·卡克命名，他于1947年为一般的平稳过程证明了该引理[@kac1947]。它将一个定律转化为时间：具有平稳概率$\pi(k)$的状态，平均每隔$\frac{1}{\pi(k)}$步被访问一次。在天气链中，一个雨天之后，平均经过$\frac{46}{12} \approx 3.83$天才会出现下一个雨天；一个晴天之后，平均经过$\frac{46}{21} \approx 2.19$天才会出现下一个晴天。

## 计算平稳分布

对于小链，解线性方程组@eq:markov-stationary，并加上条件$\sum_i \pi(i) = 1$，如@ex:markov-weather-stationary所示。对于大链，反复把分布向前推进一步，直到它不再改变。第7节证明：当链是非周期的时，分布会收敛。

::: algorithm alg:power-iteration (幂迭代法)
输入：状态$0, \dots, m - 1$上的转移矩阵$P$，容差$\delta > 0$，最大步数。输出：平稳分布的近似值。

1. 设$\mu$为均匀分布，$\mu(i) = \frac1m$。
2. 重复：
3. | 计算 $\mu' = \mu P$，即 $\mu'(j) = \sum_i \mu(i) P(i, j)$。
4. | 若 $\frac12 \sum_j |\mu'(j) - \mu(j)| < \delta$，返回 $\mu'$。
5. | 令$\mu = \mu'$。
:::

::: lean alg:power-iteration
:::

第4步中的量是第7节中两个分布之间的距离。Go 包中的方法`PowerIteration`就是这个算法，第3步用`Forward`。

对于有$\delta = 10^{-12}$的天气链，该方法在35步后停止，其结果与$\frac{1}{46}(21, 13, 12)$在小数点后11位一致。每一步误差都缩小为原来的$0.4732$倍，这就是第2节中的第二特征值；并且$0.4732^{35} \approx 4 \cdot 10^{-12}$。

## 无限状态空间

在无限集$S$上，不可约链未必有平稳分布。$\mathbb{Z}$上的简单随机游走就没有。它的方程@eq:markov-stationary写成$\pi(j) = \frac12 \pi(j - 1) + \frac12 \pi(j + 1)$，因此$\pi(j + 1) - \pi(j) = \pi(j) - \pi(j - 1)$：（相邻差为）常数，并且$\pi(j) = a + bj$。分布对所有$j$都非负，所以$b = 0$，进而$\sum_j \pi(j)$要么是0，要么是$\infty$，不可能是1。一般结论是：可数集上的不可约链有平稳分布，当且仅当它的状态都是正常返的；这时平稳分布唯一，由@eq:markov-kac给出[@norris1997]。在$\mathbb{Z}$上的游走是零常返的（@ex:markov-walk-null），这就是它没有平稳分布的原因。

::: pitfall pit:markov-stationary-not-limit
平稳分布不一定是极限。Ehrenfest 链有平稳分布$\frac18(1, 3, 3, 1)$，其中$M = 3$。但从状态0出发时，$X_n$的分布不收敛：偶数时刻链在$\{0, 2\}$中，奇数时刻在$\{1, 3\}$中。另外，可约链可以有多个平稳分布。在@ex:markov-classes的链中，集中于点5的分布是平稳的，$\{3, 4\}$上的均匀分布也是。
:::

::: check chk:markov-stationary
1. 求@ex:markov-three中链的平稳分布，以及回到状态1的平均返回时间。
2. 一个两状态链满足$P(0, 1) = a$和$P(1, 0) = b$，其中$0 < a, b \le 1$。求它的平稳分布。
3. 用@eq:markov-kac求$M = 3$的 Ehrenfest 链回到状态1的平均返回时间。
:::

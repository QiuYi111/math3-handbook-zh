---
title: 常返与不变分布
---

跳跃链决定链是否能回到某个状态。平稳分布也依赖于时钟。在本节中，$Q$是不可约的，这意味着$\Pi$是不可约的。如果$S$至少有两个状态，则对所有$x$有$q(x) > 0$。我们假设这一点，因为单状态上的链永远不会移动。

## 常返 {#sec:ctq-recurrence}

状态 $x$ 对于最小链是复发的，当且仅当在 $\mathbb{P}_x$ 下，集合 $\{t : X_t = x\}$ 几乎必然无界；若是几乎必然有界，则为瞬态。

::: proposition prop:ctq-recurrence (由跳跃链判定常返) {lean="none: the proof rests on recurrence theory for chains and on the Markov property of the minimal chain, which are not in Lean yet"}
每个状态要么是常返的，要么是暂态的，且其最小链与跳跃链具有相同的类型。所有状态具有相同的类型。对所有 $x$，
$$ \int_0^\infty P_t(x, x) \, dt = \frac{1}{q(x)} \sum_{n=0}^{\infty} \Pi^n(x, x) , $$ {#eq:ctq-green}
且$x$在该式为无穷时是复发的。复发链不会爆炸。此外$P_t(x, y) > 0$对所有$x, y \in S$和所有$t > 0$成立。
:::

::: proof
设$x$对跳跃链是常返的。由@prop:ctq-nonexplosion，从$x$出发的链不爆炸，因此$J_n \to \infty$。跳跃链在无穷多个$n$时刻处于$x$，所以$X$在任意大的时刻处于$x$。设$x$对跳跃链是暂态的。则$Y_n = x$只对有限多个$n$成立。最后一次访问结束于某个有限跳跃时刻，因此时间集合有界。跳跃链不可约，所以所有状态类型相同（@prop:markov-recurrence-class）。@eq:ctq-green的左边是在$x$的平均总时间。跳跃链每次访问$x$都加上一个平均为$1/q(x)$的停留时间，这就得到右边。由@thm:recurrence-criterion，该和恰对常返的$x$为无穷。最后，设$x = y_0, y_1, \ldots, y_n = y$是一条速率全为正的路径。则对每个$t > 0$，@eq:ctq-path-weight为正，且$P_t(x, y)$至少为此数。
:::

## 平均返回时间 {#sec:ctq-return}

设$H_x = \inf \{t \ge J_1 : X_t = x\}$为首次回到$x$的时间，若不存在则取$H_x = \infty$，并设$m_x = \mathbb{E}_x[H_x]$。若$m_x < \infty$，则称该状态为正常返；若$m_x = \infty$，则称为零常返。这里$m_x$包含停留时间。

一个定律 $\pi$ 的方程 $\pi Q = 0$ 表示，对于每一个 $y$，流入 $y$ 的流量等于流出的流量：
$$ \sum_{x \ne y} \pi(x) q(x, y) = \pi(y) q(y) . $$ {#eq:ctq-balance}
就$\nu(x) = \pi(x) q(x)$而言，这是$\nu \Pi = \nu$。因此，$\pi Q = 0$成立当且仅当$\nu$是跳跃链的不变测度。测度$\nu$统计跳跃次数，而$\pi$则以每次访问的平均长度$1/q(x)$对访问进行加权。

::: theorem thm:ctq-invariant (不变分布与正常返) {lean="none: the proof rests on the Markov property of the minimal chain, which is not in Lean yet"}
设$Q$不可约且不爆炸。下列条件等价。

1. 某个状态是正回返的。
2. 每个状态都是正回返的。
3. 存在一个关于$\pi$的定律，具有$S$和$\pi Q = 0$。

在这种情况下，$\pi$是唯一的，$\pi P_t = \pi$对所有$t \ge 0$成立，且
$$ \pi(x) = \frac{1}{q(x) \, m_x} \quad \text{for each } x \in S . $$ {#eq:ctq-kac}
:::

::: proof
对于$x \in S$，设$\mu_x(y)$为跳跃链在首次返回$x$前访问$y$的平均次数，其中时间$0$计入（@eq:cmc-excursion-measure）。已知跳跃链，每次访问$y$的平均持续时间为$1/q(y)$。所以
$$ \lambda_x(y) = \mu_x(y) / q(y) , \qquad \sum_y \lambda_x(y) = \mathbb{E}_x[\min(H_x, \zeta)] , $$ {#eq:ctq-occupation}
其中 $\lambda_x(y)$ 是从 $x$ 到 $\min(H_x, \zeta)$ 在 $y$ 中的平均停留时间。

（1 蕴含 3）设$x$是正常返的。那么跳跃链是常返的。由@thm:cmc-invariant-measure可知，$\mu_x$是不变测度，且满足$\mu_x(x) = 1$。因此$\lambda_x Q = 0$。$\lambda_x$的总质量为$m_x < \infty$。所以$\pi = \lambda_x / m_x$是一个概率分布，满足$\pi Q = 0$和$\pi(x) = 1/(q(x) m_x)$。

(3 推出 2，并且具有唯一性。) 设 $\pi$为具有 $\pi Q = 0$的法则，且设 $\nu(y) = \pi(y) q(y)$，则 $\nu \Pi = \nu$。若 $\nu(x) > 0$且 $\Pi(x, y) > 0$，则 $\nu(y) > 0$。因此 $\nu > 0$处处成立，因为 $\Pi$是不可约的。固定 $x$，并令 $\tau$为跳跃链首次返回到 $x$的时间。我们断言，对每个 $n \ge 1$和 $y \ne x$，
$$ \nu(y) \ge \nu(x) \sum_{k=1}^{n} \mathbb{P}_x(Y_k = y, k < \tau) . $$
当$n = 1$时，这就是$\nu(y) \ge \nu(x) \Pi(x, y)$。若它对$n$成立，将其代入$\nu(y) = \nu(x) \Pi(x, y) + \sum_{z \ne x} \nu(z) \Pi(z, y)$，则由马尔可夫性可得它对$n + 1$成立。所以$\nu \ge \nu(x) \mu_x$。除以$q(y)$，对$y$求和，得$\mathbb{E}_x[\min(H_x, \zeta)] \le \frac{1}{\nu(x)} \sum_y \pi(y) = \frac{1}{\pi(x) q(x)} < \infty$。所以$\min(H_x, \zeta) < \infty$几乎必然成立。这里用到$Q$不爆炸：$\zeta = \infty$，因此$H_x < \infty$几乎必然成立，且$m_x < \infty$。故$x$是正常返的。跳跃链是常返的，所以由@thm:cmc-invariant-measure得$\nu = \nu(x) \mu_x$。那么$\pi$是$\lambda_x$的倍数。由于它是概率分布，它等于$\lambda_x / m_x$。这就证明了唯一性和@eq:ctq-kac。显然，2 蕴含 1。

（$\pi P_t = \pi$）固定 $x$，写出 $H = H_x$。事件 $\{s < H\}$位于 $\mathcal{F}_s$中，因此由 @lem:ctq-markov
$$ (\lambda_x P_t)(y) = \int_0^\infty \mathbb{P}_x(s < H, X_{s+t} = y) \, ds = \mathbb{E}_x \int_t^{H + t} \mathbf{1}\{X_s = y\} \, ds . $$
与从$0$到$H$的积分相比，后者均值为$\lambda_x(y)$。我们去掉从$0$到$t$的部分，加上从$H$到$H + t$的部分。在$H$之后，链从$x$重新开始，所以这两部分的均值相同且有限。因此$\lambda_x P_t = \lambda_x$。
:::

满足$\pi P_t = \pi$对所有$t$成立的概率分布$\pi$称为平稳分布：若$X_0 \sim \pi$，则链在每个时刻都服从分布$\pi$。对于第 6.7 节求得$\pi(0) = \frac19$的服务台，@eq:ctq-kac给出$m_0 = 9 / \lambda = 13.5$分钟。所以服务台平均每$13.5$分钟变空一次。

证明只在从 3 推出 2 的那一步用到不爆炸性，而且那一步确实需要它。

::: example ex:ctq-false-law (对一条会爆炸的链，满足 πQ = 0 的概率分布)
设$S = \{0, 1, 2, \ldots\}$，出生率$\lambda_k = 2 \cdot 4^k$，其中$k \ge 0$；死亡率$\mu_k = 4^k$，其中$k \ge 1$。概率分布$\pi(k) = 2^{-(k+1)}$满足$\pi(k) \lambda_k = 2^k = \pi(k+1) \mu_{k+1}$。所以$\pi Q = 0$（@prop:mkv-birth-death-stationary）。但跳跃链从每个$k \ge 1$以概率$\frac23$向上跳。它位于一个平均步长为$\frac13$的随机游走之上，所以由强大数定律，对所有充分大的$n$有$Y_n \ge n/4$。因此它是暂留的。又因$q(k) \ge 4^k$，所以$R = \sum_n 1/q(Y_n) < \infty$。该链几乎必然爆炸，没有常返状态。

概率分布$\pi$不是平稳的。$\pi P_t$之和为$\mathbb{P}_\pi(\zeta > t)$，当$t \to \infty$时它趋于$0$。
:::

::: pitfall pit:ctq-invariant (解 πQ = 0，再检验是否爆炸)
在排除爆炸之前，$\pi Q = 0$的归一化解不能说明长期行为。速率有界或跳跃链常返，就足够了。条件@eq:ctq-drift-condition也足够，只需对每个$K$，$\{V \le K\}$有限。
:::

::: check chk:ctq-invariant
1. 一个两状态链的转移速率是$q(1, 2) = 1$和$q(2, 1) = 3$。求$\pi$、$m_1$以及跳跃链的平稳分布。
2. 在@ex:ctq-false-law中，证明“3 推出 2”失败的地方在哪里？
:::

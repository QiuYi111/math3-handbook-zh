---
title: 强平稳时刻
---

在@fig:mixt-hypercube中的时刻$\tau$，状态的每一位都已被换成一个公平比特。因此无论起点是什么，也无论$\tau$取何值，状态不仅接近均匀分布，而且恰好是均匀分布。这样的时刻甚至比耦合更好。

为了利用从模型路径$(X_t)$中看不出来的随机选择，我们让链相对于一个滤子$(\mathcal{F}_t)$存在。过程$(X_t)$相对于$(\mathcal{F}_t)$是一条链，如果$X_t$是$\mathcal{F}_t$-可测的，并且
$$ \mathbb{P}(X_{t + 1} = y \mid \mathcal{F}_t) = P(X_t, y) \quad \text{almost surely, for all } t \text{ and } y . $$ {#eq:mixt-filtration}
在超立方体上，$\mathcal{F}_t$包含前$t$步所选坐标以及各随机比特。

::: definition def:mixt-sst (强平稳时间)
设$(X_t)$是从起点$x$出发、相对于$(\mathcal{F}_t)$的一条链。关于$(\mathcal{F}_t)$的停时$\tau$称为**强平稳时刻**，如果$\mathbb{P}_x(\tau < \infty) = 1$，并且
$$ \mathbb{P}_x(\tau = t, \, X_t = y) = \mathbb{P}_x(\tau = t) \, \pi(y) \qquad \text{for all } t \ge 0 \text{ and } y \in S . $$ {#eq:mixt-sst}
:::

::: lean def:mixt-sst
:::

这个条件说的是两件事：状态$X_\tau$服从分布$\pi$，并且它与$\tau$独立。两者都需要。这里的界比耦合情形更强，用的是一个新的距离。

::: definition def:mixt-separation (分离距离)
链在时刻$t$的**分离距离**为
$$ s(t) = \max_{x, y \in S} \Big( 1 - \frac{P^t(x, y)}{\pi(y)} \Big) . $$
:::

::: lean def:mixt-separation
:::

所以$s(t) \le \varepsilon$表示对所有$x$和$y$都有$P^t(x, y) \ge (1 - \varepsilon) \pi(y)$。没有哪个状态分到的概率比它的份额小很多。分离距离是比总变差更严格的一种度量：如果某个状态在$t$步内无法到达，那么$s(t) = 1$，尽管$d(t)$可能很小。

::: theorem thm:mixt-sst-bound (强平稳时刻界) {lean="none: this library has not stated the bound by strong stationary times yet"}
假设对每个起点$x$，都存在一个强平稳时刻$\tau_x$。那么对每个$t \ge 0$，
$$ d(t) \le s(t) \le \max_{x \in S} \mathbb{P}_x(\tau_x > t) . $$
:::

::: proof
*第二个不等式。* 设$\tau = \tau_x$。先证明状态在时刻$\tau$之后保持不变，即对$r \le t$
$$ \mathbb{P}_x(\tau = r, \, X_t = y) = \mathbb{P}_x(\tau = r) \, \pi(y) . $$ {#eq:mixt-after-tau}
事件$\{\tau = r, X_r = z\}$属于$\mathcal{F}_r$。所以用@eq:mixt-filtration和$t - r$次，便得左边为$\sum_z \mathbb{P}_x(\tau = r, X_r = z) P^{t - r}(z, y)$。由@eq:mixt-sst，这等于$\mathbb{P}_x(\tau = r) \sum_z \pi(z) P^{t - r}(z, y) = \mathbb{P}_x(\tau = r) \, \pi(y)$。对@eq:mixt-after-tau关于$r \le t$求和：
$$ P^t(x, y) \ge \mathbb{P}_x(\tau \le t, \, X_t = y) = \mathbb{P}_x(\tau \le t) \, \pi(y) . $$ {#eq:mixt-sst-lower}
除以$\pi(y)$。于是$1 - P^t(x, y)/\pi(y) \le \mathbb{P}_x(\tau > t)$。

*第一个不等式。* 由@eq:mixt-tv，
$$ d_{TV}(P^t(x, \cdot), \pi) = \sum_y \pi(y) \Big( 1 - \frac{P^t(x, y)}{\pi(y)} \Big)^+ \le s(t) , $$
因为$s(t) \ge 0$：数$P^t(x, y)$和$\pi(y)$对$y$求和的结果相同，所以某个比值至多为1。
:::

::: example ex:mixt-cube-sst (再次来看超立方体)
设$\tau$为$\{0, 1\}^n$上的懒惰游走中所有坐标都已被选出的时刻。给定所有坐标的选择，$\tau$是固定的，而最后放入$n$个位置的比特相互独立且公平。因此，在给定$\tau$的条件下，时刻$\tau$的状态是均匀的。这就是@eq:mixt-sst，而@thm:mixt-sst-bound给出了$s(t) \le n(1 - \frac1n)^t$。@prop:mixt-hypercube的界对分离距离也成立。
:::

::: pitfall pit:mixt-hitting-top (仅有均匀状态还不够)
在循环上，设$U$是均匀状态，在时刻$0$抽取，且与游走独立；设$\tau$是首次满足$X_\tau = U$的时刻。那么$X_\tau = U$是均匀的。但$\tau$不是强平稳时间：给定$\tau = 0$，状态就是起点。一般地，对每个$\tau$的取值都要检查@eq:mixt-sst。
:::

## 顶部随机

取一副$n$张牌的最上面一张，把它放回随机选择的$n$个位置之一，包括顶部。这种顶部随机洗牌是$n!$种排列上的一个链。每个排列都能到达，且每个排列以概率$\frac1n$保持原样，所以这个链是不可约且非周期的。这个矩阵的列和也是1：一个排列恰好可以从$n$个排列得到，对应它最后移动的那张牌所在的每个位置。所以均匀分布是平稳分布。

::: proposition prop:mixt-top-to-random (顶部随机洗牌) {lean="none: the proof needs the mixing bound by a strong stationary time, which is not in Lean yet"}
设$B$是最初位于底部的牌，设$\tau$是$B$首次到达顶部之后的一步。那么$\tau$是强平稳时间，服从$n$种优惠券的收集者时间分布。因此
$$ d(t) \le s(t) \le n \Big( 1 - \frac1n \Big)^t \le n e^{-t/n} \qquad \text{and} \qquad t_{\mathrm{mix}}(\varepsilon) \le \Big\lceil n \log n + n \log \frac1\varepsilon \Big\rceil . $$
当$n \ge 4$时，也有$t_{\mathrm{mix}}(\frac14) > n \log n - 2.4 \, n$。
:::

::: proof
计划：在给定$B$的位置历史的条件下，证明位于$B$以下的牌在每个时刻都处于均匀顺序。下界方面，考察最后四张牌。

*一个强的平稳时间。* 设 $K_t$ 为在时间 $t$ 时，$B$ 以下的卡片数量，直到 $B$ 到达顶部为止。那么 $K_0 = 0$ 和 $K$ 会增加 1 或保持不变。我们断言，对于每个在 $\tau$ 之前的 $t$，给定 $K_0, \ldots, K_t$ 以及给定 $B$ 之上的卡片顺序，$B$ 以下所有 $K_t!$ 种卡片顺序都是等可能的。这在 $t = 0$ 时成立。一步操作中，顶部卡片被放到 $B$ 上方或下方。若放到上方，则 $B$ 以下的卡片不变。若放到下方，与 $K_t = k$ 一起，则它以相同的概率占据 $B$ 以下的任意一个 $k + 1$ 位置，无论 $k$ 卡片的顺序如何。因此，$(k + 1)!$ 的顺序是等可能的。

当$B$在顶部时，$K = n - 1$，且其余$n - 1$张牌在给定该时间的条件下处于均匀顺序。下一步中，$B$被放在一个均匀的位置，且与过去独立。所以在时刻$\tau$，给定$\tau$，$n!$种顺序都是等可能的。这就是@eq:mixt-sst，取链本身的滤子。

*$\tau$定律。* 当有$k$张牌位于$B$与$k \le n - 2$之下时，顶牌移至$B$下方的概率为$\frac{k + 1}{n}$。因此$\tau$是若干个成功概率为$\frac1n, \frac2n, \ldots, \frac{n - 1}{n}$的几何分布时间之和，最后一步加上1，这是一个成功概率为$\frac nn$的几何分布时间。一个拥有$n - j$张$n$种类型卡片的收藏者，等待获得新一种卡片的时间服从成功概率为$\frac jn$的几何分布。所以$\tau$具有收藏者等待时间的分布规律，且证明@prop:mixt-hypercube中的尾部界限适用。

*下界。* 设$C$是从底部数起第四个卡片，设$\sigma$是$C$首次位于顶部的时间。在$\sigma$之前，起始牌的后四张卡片尚未被手动移动，因此它们仍保持最初的相对顺序。在均匀分布下，该事件的概率为$\frac{1}{4!}$。所以$d(t) \ge \mathbb{P}(\sigma \ge t) - \frac{1}{24}$。如上所述，$\sigma$是若干独立的几何分布时间之和，每个$j = 4, \ldots, n - 1$的概率为$\frac jn$。其期望值和方差满足
$$ \mathbb{E}[\sigma] = \sum_{j = 4}^{n - 1} \frac nj \ge n \log \frac n4 , \qquad \operatorname{Var}(\sigma) \le \sum_{j \ge 4} \frac{n^2}{j^2} \le \frac{n^2}{3} . $$
设$t \le n \log n - 2.4 n$。由于$\log 4 < 1.4$，$\sigma$的均值大于$t + n$。由切比雪夫不等式，$\mathbb{P}(\sigma < t) \le \frac13$。所以$d(t) \ge 1 - \frac13 - \frac1{24} = \frac58 > \frac14$。
:::

所以这种洗牌大约需要$n \log n$步，误差为$n$阶（@fig:mixt-top-to-random）。当$n = 52$时，界为$80 < t_{\mathrm{mix}}(\frac14) \le 278$。@exr:mixt-random-to-top求出了精确距离，并由此得到精确值179。每次只移动一张牌的玩家需要179次移动才能使距离达到$\frac14$或更小，而洗牌只需8次。

::: figure fig:mixt-top-to-random {fig=p4-mixt-top-to-random width=1.0}
8张牌的顶部随机洗牌的模拟。各列对应时间，牌堆顶部在上方。数字8（深蓝色）起初在底部。它下方的牌（浅蓝色）在每个时刻都处于均匀顺序。数字8在时刻22位于顶部，所以$\tau = 23$。
:::

::: check chk:mixt-sst
1. 第一次$B$出现在顶部是否满足@eq:mixt-sst？
2. 设$s(t) \le \varepsilon$。证明：对每个函数$f \ge 0$，有$\mathbb{E}_x[f(X_t)] \ge (1 - \varepsilon) \pi(f)$，其中$\pi(f) = \sum_y \pi(y) f(y)$。
3. 常数时间$\tau = m$对每个起点都是强平稳时间。这对$P^m$说明了什么？
:::

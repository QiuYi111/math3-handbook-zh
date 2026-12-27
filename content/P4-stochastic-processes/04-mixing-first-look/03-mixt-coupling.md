---
title: 两个概率律的耦合
---

两个概率律的耦合把两者放在同一个概率空间上（@def:coupling）。这里我们把整条路径耦合起来。从$x$出发和从$y$出发的这条链的耦合，是同一个概率空间上的一对过程$(X_t, Y_t)$。它们都是链，转移矩阵为$P$，$(X_t)$从$x$出发，$(Y_t)$从$y$出发。两者可以以任意方式相互依赖。令
$$ T_{x, y} = \min \{ t \ge 0 : X_s = Y_s \text{ for all } s \ge t \} $$
为它们从此刻起一致的时刻，若没有这样的时刻，则为$T_{x, y} = \infty$。

::: theorem thm:mixt-coupling-bound (耦合界) {lean="none: this library has the coupling inequality for two laws, but not the coupling of the chain"}
假设对每一对状态$x, y$，都存在从$x$出发和从$y$出发的这条链的一个耦合。那么
$$ d(t) \le \bar d(t) \le \max_{x, y \in S} \mathbb{P}(T_{x, y} > t) . $$
:::

::: proof
对$(X_t, Y_t)$是概率律$P^t(x, \cdot)$与$P^t(y, \cdot)$的一个耦合。P1（@lem:coupling-inequality）中的耦合不等式给出$d_{TV}(P^t(x, \cdot), P^t(y, \cdot)) \le \mathbb{P}(X_t \ne Y_t)$。若$X_t \ne Y_t$，则$T_{x, y} > t$。对$x$和$y$取最大值，并应用$d(t) \le \bar d(t)$。
:::

耦合通常是逐步构造的：每一步用一条规则移动这对粒子，如果单独看每个粒子，它每一步都按$P$移动。相遇之后，规则可以让两条游走一起移动。于是$T_{x, y}$是首次出现$X_t = Y_t$的时刻。该定理把对矩阵的分析转化为对规则的设计，而一条好的规则能让两个副本很快相遇。

## 环

::: proposition prop:mixt-cycle (环上的懒惰游走) {lean="none: the lower and upper bounds for the cycle need the coupling time of two walks, which is not in Lean yet"}
设$n \ge 3$。在$\mathbb{Z}_n$上的懒惰游走对每个$t \ge 1$都有$d(t) \le \frac{n^2}{4t}$，因此$t_{\mathrm{mix}}(\frac14) \le n^2$。当$n \ge 5$时，也有$t_{\mathrm{mix}}(\frac14) > \frac{n^2}{64}$。
:::

::: proof
思路：在耦合中，每一步恰好有一个游走移动（@fig:mixt-cycle-coupling），所以它们的差是一维简单随机游走。为了得到下界，我们证明这个游走不可能走得很远。

*上界。* 设两条游走处于不同的状态。用一枚公平硬币决定哪条游走移动，再用一枚公平硬币决定它移动的方向。另一条游走不动。每条游走移动的概率为$\frac12$，移动时向两个方向各自的概率为$\frac12$，所以每条游走都是懒惰游走。第一次相遇之后，它们一起移动。

设$k \in \{1, \ldots, n - 1\}$为从$x$到$y$的正向距离。两条路径的差值$D_t$在每一步中以概率$\frac12$变化$+1$或$-1$，当达到$0$或$n$时，它们相遇。因此，$T_{x, y}$是从$k$出发的公平赌徒游戏的长度，其端点为$0$和$n$。其期望值为$k(n - k) \le \frac{n^2}{4}$（@prop:gamblers-ruin）。马尔可夫不等式给出$\mathbb{P}(T_{x, y} > t) \le \frac{n^2}{4t}$，且@thm:mixt-coupling-bound成立。对于$t = n^2$，其上界为$\frac14$。

*下界。* 把$X_t = S_t \bmod n$写成从$0$出发、在$\mathbb{Z}$上做懒惰游走$S_t$。它的一步均值为$0$，方差为$\frac12$，所以$\operatorname{Var}(S_t) = \frac t2$。令$A$为满足$|y| < \frac n4$的状态$y \bmod n$的集合。对$r = 0, 1, 2, 3$检验$n = 4m + r$可知，$A$至多有$\frac{n + 1}{2}$个元素。若$X_t \notin A$，则$|S_t| \ge \frac n4$，于是由切比雪夫不等式
$$ \mathbb{P}_0(X_t \notin A) \le \frac{t/2}{(n/4)^2} = \frac{8t}{n^2} . $$
所以当$t \le \frac{n^2}{64}$时，我们得到
$$ d(t) \ge P^t(0, A) - \pi(A) \ge 1 - \frac{8t}{n^2} - \frac{n + 1}{2n} \ge \frac38 - \frac{1}{2n} . $$
当$n \ge 5$时，它比$\frac14$大。
:::

所以环的混合时间的数量级是$n^2$。原因在两部分中都能看出：随机游走大约需要$r^2$步才能走完距离$r$。当$n = 20$时，该命题给出$6.25 < t_{\mathrm{mix}}(\frac14) \le 400$，而真实值是38。当$n = 10, 20, 40, 80$时，程序得到10、38、152和608，所以它们与$n^2$的比值接近$0.095$。证明中的常数估计很粗糙，但数量级是对的。

::: figure fig:mixt-cycle-coupling {fig=p4-mixt-cycle-coupling width=1.0 panels=2}
证明中$n = 20$的耦合，从状态$0$和$10$开始模拟。在（a）中，每一步只有一条游走移动，经过116步后它们相遇，此后一起移动。在（b）中，差值$D_t$是一维简单随机游走，到$0$或$20$时停止。它的平均用时为$10 \cdot 10 = 100$。
:::

## 超立方体

超立方体$\{0, 1\}^n$上的懒惰游走以概率$\frac12$停在原地，否则等概率地从$n$个坐标中选一个翻转。同样的过程可以更简洁地描述为：

> 等概率地选一个坐标，把它的值换成一个公平的随机比特。

新比特与旧比特不同的概率为$\frac12$，所以到达每个邻居的概率都是$\frac{1}{2n}$。平稳分布是在全部$2^n$个状态上的均匀分布。

::: proposition prop:mixt-hypercube (超立方体上的懒惰游走) {lean="none: the proof needs a coupling of the walk on the hypercube with the coupon collector time, which is not in Lean yet"}
对于$\{0, 1\}^n$上的懒惰游走和$t \ge 0$，
$$ d(t) \le n \Big( 1 - \frac1n \Big)^t \le n e^{-t/n} . $$
所以$t_{\mathrm{mix}}(\varepsilon) \le \lceil n \log n + n \log \frac1\varepsilon \rceil$。
:::

::: proof
用相同的选择来耦合从$x$和$y$出发的游走：每一步两者选同一个坐标，并在该坐标上放同一个随机比特。这样每个都是懒惰游走。一个坐标一旦被选中，两条游走在它上面就从此相同。令$\tau$为所有$n$个坐标都至少被选中过一次的时刻。于是$T_{x, y} \le \tau$。在$t$步内某个给定坐标从未被选中的概率是$(1 - \frac1n)^t$。由并集界（@thm:union-bound），$\mathbb{P}(\tau > t) \le n (1 - \frac1n)^t \le n e^{-t/n}$。当$t \ge n \log n + n \log \frac1\varepsilon$时，这个量至多为$\varepsilon$。
:::

时间$\tau$就是D1中收集优惠券的时间，其中坐标相当于优惠券（@fig:mixt-hypercube）。它的均值为$n (1 + \frac12 + \cdots + \frac1n)$（@prop:coupon-collector），约为$n \log n$。当$n = 20$时，该界为$t_{\mathrm{mix}}(\frac14) \le 88$，而这条链大约有一百万个状态。真实值是39，由状态中1的个数算出。从起点$0$出发，$X_t$的分布只依赖于这个数，所以只需要一条状态空间为$\{0, \ldots, n\}$的链。

::: figure fig:mixt-hypercube {fig=p4-mixt-hypercube width=1.0}
在$\{0, 1\}^8$上从状态$0$开始的一次模拟懒惰游走。各列表示时间。每一步中，加框的坐标获得一个公平比特。有阴影的坐标已经被选中过至少一次。在时刻$\tau = 20$，最后一个坐标被选中，此时状态是8个公平比特的列表。
:::

::: pitfall pit:mixt-coupling-upper (慢耦合不能证明混合慢)
该定理从上方给出$d(t)$的界。如果两个副本相遇得晚，可能是链本身慢，也可能是耦合规则不好。取从均匀分布出发、在$\{0, 1\}^{20}$上独立走动的两个副本。在任何时刻它们相等的概率为$2^{-20}$，所以由并集界，它们在时刻500000之前相遇过的概率小于$\frac12$。但这条链只要39步就混合了。下界需要一个链能证明它到达不了的事件，比如环上的集合$A$。
:::

::: check chk:mixt-coupling
1. 如果游走分开后还能再次离开一致状态，那么只要在某个时刻$t$有$X_t = Y_t$成立，对定理来说就够吗？
2. 在超立方体上的耦合中，两条游走从$x$和$y$出发，它们在$m$个坐标上不同。试改进$\mathbb{P}(T_{x, y} > t)$的界。
3. 对$\{0, 1\}^{100}$，至少需要多少步才能保证$d(t) \le 0.01$？
:::

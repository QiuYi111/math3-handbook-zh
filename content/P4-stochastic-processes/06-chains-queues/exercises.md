---
title: 练习
---

::: exercise exr:ctq-mm2-matrix {level=1}
两位服务台，每位的服务速率均为$\mu$，为以速率$\lambda$到达的顾客服务。

1. 写出 M/M/2 队列的 Q 矩阵的前四行，以及其跳跃矩阵的前四行。
2. 仅用$\rho$求$\rho = \lambda/(2\mu) < 1$的平稳分布。
:::

::: exercise exr:ctq-mean-holding {level=1}
为 6.1 节的服务台，以分钟为单位计算时间。

1. 求每个状态 $k$ 的平均停留时间。
2. 过去四分钟内，来电人数一直是 $2$。直到它改变的平均时间是多少？它上升的概率是多少？
3. 长期来看，这条链每小时跳多少次？使用$\pi(0) = \frac19$和$\pi(1) = \pi(2) = \frac29$。
:::

::: exercise exr:ctq-yule-geometric {level=1}
设$N$为从$1$开始、速率为$1$的尤尔过程。用前向方程证明$\mathbb{P}(N_t = n) = e^{-t} (1 - e^{-t})^{n-1}$对$n \ge 1$成立。说明为什么验证方程就是证明。求$\mathbb{E}[N_t]$。
:::

::: exercise exr:ctq-nonexplosion {level=2}
直接证明@prop:ctq-nonexplosion，并检验其边界。

1. 设$q(y) \le M$对所有$y$成立。只用时钟的强数律$E_n = q(Y_{n-1}) S_n$证明$\zeta = \infty$几乎必然成立。
2. 设$x$对跳跃链是常返的。用同样的方法证明$\zeta = \infty$。
3. 对于满足$\beta \ge 0$的纯生链，若其速率为$b_n = n (\ln (n + 1))^\beta$，它在何种情况下会发生爆炸？
:::

::: exercise exr:ctq-uniformization {level=2}
设 $S = \{1, 2\}$，并设 $q(1, 2) = 2$ 和 $q(2, 1) = 1$。

1. 计算$K = I + Q/3$及其各次幂，并利用@eq:ctq-uniformization求出$P_t$。
2. 从反向方程中求出$P_t$，并进行比较。
:::

::: exercise exr:ctq-mmc-loss {level=2}
一个服务台有$c$名接线员，不设排队：来电者发现所有接线员都忙时就会离开。来电按速率为$\lambda$的泊松过程到达，每项服务以速率$\mu$完成。设$a = \lambda/\mu$。

1. 对每个$a > 0$，求忙碌接线员人数的平稳分布。
2. 呼叫中丢失的比例趋于$B_c$的@prop:ctq-erlang-c。
3. 对$c = 3$和$a = 2$，计算这一比例。解释它为什么小于$C(3, 2)$。
:::

::: exercise exr:ctq-erlang-c {level=2}
两名接线员各自以速率$\lambda$接到属于自己线路的来电，并以速率$\mu$完成服务，且$\rho = \lambda/\mu < 1$。他们考虑改用一条公共线路。

1. 验证 $C(1, \rho) = \rho$，并求出 $C(2, 2\rho)$。
2. 证明：共用一条线路时，来电者需要等待的概率更小，并且平均等待时间不到分开设线路时平均等待时间的一半。
:::

::: exercise exr:ctq-series {level=2}
顾客以速率$\lambda$的泊松过程到达第一个服务站，该站有$c_1$个服务台，每个服务台的速率为$\mu_1$。之后顾客前往第二个服务站，该站有$c_2$个服务台，每个服务台的速率为$\mu_2$。对$i = 1, 2$，设$\lambda < c_i \mu_i$。设第一个队列处于平稳状态，第二个队列以自身的平稳分布开始，且与第一个队列独立。利用Burke定理、不用@prop:ctq-jackson，证明在固定时刻$t$时，两个站点的顾客人数相互独立。这两个过程是否也相互独立？
:::

::: exercise exr:ctq-explosion-drift {level=3}
设$V \ge 0$满足@eq:ctq-drift-condition且$c > 0$，并对每个$K$，$\{V \le K\}$为有限值。

1. 证明$M_n = V(Y_n) \prod_{k=0}^{n-1} \frac{q(Y_k)}{q(Y_k) + c}$是$x$出发的跳跃链的非负上鞅。
2. 设 $R = \sum_k 1/q(Y_k) < \infty$。证明 $M_n$中的乘积始终大于一个正数，并且 $V(Y_n)$沿几乎每条这样的路径是有界的。
3. 利用@thm:ctq-explosion得出结论。
4. 证明：无论死亡率如何，出生率满足$\lambda_k \le c (k + 1)$的生灭链都不会爆炸。
:::

::: exercise exr:ctq-explosion-law {level=2}
设$\zeta$为纯生链的爆炸时间，该链的速率为$n^2$，从$1$出发。

1. 求$\zeta$的期望与方差。
2. 证明对$s \ge 0$有$\mathbb{E}[e^{-s \zeta}] = \prod_{n \ge 1} (1 + s/n^2)^{-1}$。由此得出：当$t$很小时，$\mathbb{P}(\zeta \le t)$小于$t$的任意次幂。
:::

::: exercise exr:ctq-yule-limit {level=3}
证明 @prop:ctq-yule。

1. 证明从$n$出发的链，其分布等于从$1$出发的$n$个相互独立的Yule过程之和的分布。由此得出：对每个$h > 0$，变量$M_k = e^{-kh} N_{kh}$构成鞅。
2. 证明$M_k$几乎必然收敛，其极限与$h = 1/m$时的$h$无关，且$e^{-t} N_t$对所有实数$t$都收敛。
3. 求@exr:ctq-yule-geometric中极限的分布。
:::

::: exercise exr:ctq-backward-many {level=3}
设$Q$是爆炸的，并设$g_t(x) = \mathbb{P}_x(\zeta \le t)$。

1. 证明 $g_0 = 0$ 和 $\frac{d}{dt} g_t(x) = \sum_y q(x, y) g_t(y)$。
2. 设$\nu$是$S$上的任意分布。证明$u_t(x, y) = P_t(x, y) + g_t(x) \nu(y)$满足后向方程，且每行之和都等于$1$。
3. 由此得出：后向方程在行和不超过$1$的非负矩阵中恰有一个解，当且仅当$Q$不爆炸。
:::

::: exercise exr:ctq-invariant {level=3}
计时器可以改变常返的类型。在$\{0, 1, 2, \ldots\}$上使用生灭链，其跳跃链从$0$跳到$1$，从$k \ge 1$以概率$p$上跳、以概率$1 - p$下跳。

1. 设$p = \frac13$，使跳跃链为正常返。求速率$q(k)$，使$X$为零常返。
2. 设$p = \frac12$，使跳跃链为零常返。证明$X$在$q(k) = (k + 1)^2$时为正常返，并求$m_0$。
3. 在第2部分中，速率是无界的。为什么链不爆炸？
:::

::: exercise exr:ctq-burke {level=3}
1. 一个M/M/1队列从空队列开始。证明$\mathbb{P}(D_h \ge 1) \le \lambda \mu h^2$。由此得出：$D$不是速率为$\lambda$的泊松过程。@thm:ctq-burke的哪个假设不成立？
2. 在满足$\rho < 1$的平稳M/M/1队列中，设$D'$为$(t, t + h]$内的离去人数。证明当$h$很小时有$\mathbb{P}(D' \ge 1 \mid X_t = 0) < \mathbb{P}(D' \ge 1)$。
:::

::: exercise exr:ctq-feller {level=4 source=feller1940}
考虑$\{1, 2, \ldots\}$上速率为$n^2$的纯生链。到达爆炸时刻时，我们让链回到$1$，用新的计时器重新开始。每次爆炸都这样做。设$\tilde P_t(x, y)$为新过程$\tilde X$的转移概率。

1. 证明$\tilde X$的爆炸时刻$\zeta_1 < \zeta_2 < \cdots$趋于$\infty$，从而$\tilde P_t$的所有行和都等于$1$。
2. 证明$\tilde P$满足反向方程，证明$\tilde P_{s+t} = \tilde P_s \tilde P_t$，并证明$\tilde P \ne P$。
3. 证明$\tilde P$不满足前向方程。观察第$y = 1$列。
:::

::: exercise exr:ctq-jackson {level=4 source=jackson1957}
设杰克逊网络满足@prop:ctq-jackson的假设，且处于平稳状态。

1. 证明反向链就是参数为$\hat \alpha_i$、$\hat r_{ij}$的杰克逊网络所对应的链，并且这个网络是开放的。
2. 设$D^i_t$为$(0, t]$内从站点$i$离开网络的顾客人数。证明$D^1, \ldots, D^N$是速率分别为$\lambda_i r_{i0}$的相互独立的泊松过程，且它们在$t$之前的值与$X_t$独立。
3. 在@ex:ctq-jackson的网络中，所有外部速率都乘以同一因子$\gamma$。对哪些$\gamma$，@prop:ctq-jackson适用？哪些站点最先达到极限？
:::

::: exercise exr:ctq-agents {level=2 compute=true}
一个服务台每小时接到$100$个电话，平均服务时间为$3$分钟。至多$20$%的来电者需要等待。

1. 用厄兰公式计算最少所需代理数量。
2. 用这个接线员人数模拟服务台，再用少一个接线员模拟。把需要等待的来电者比例与公式算出的比例作比较。
:::

::: exercise exr:ctq-lean-semigroup {level=2 lean=true}
设$Q$是有限指标集上的实矩阵。在Lean中证明对实数$s$和$t$有$e^{(s + t) Q} = e^{sQ} e^{tQ}$。使用`Matrix.exp_add_of_commute`。证明中在哪里用到了两个因子中的$Q$相同？
:::

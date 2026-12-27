---
title: 答案与解法
---

## 自我检测

::: answer chk:ctq-opening
1. 两位代理。长期来看所有来电都会得到服务，因此每小时无论代理人数多少，都完成$120$分钟的工作。
2. $\operatorname{Exp}(2\mu)$的速率参数为$\mu = 20$，所以平均值是$1.5$分钟。
3. 从$k$到$k - 1$的速率变为$\mu \min(k, 4)$。到达速率保持不变。
:::

::: answer chk:ctq-construction
1. $P_t(x, x) = 1$，而当$y \ne x$时，$P_t(x, y) = 0$。
2. 对于每一个$t > 0$。某些跳跃链的路径具有$R < \infty$，且独立的指数时间，其均值之和为有限值，其总和低于$t$的概率为正。
3. $1 - e^{-0.2} \approx 0.181$.
:::

::: answer chk:ctq-explosion
1. 第一个爆炸，因为$\sum n^{-3/2} < \infty$。第二个不会爆炸，因为$\sum 1/(5n + 7) = \infty$。
2. 从状态$0$以速率$1$转移到吸收态，以速率$1$转移到纯生过程的态$1$，其生速率分别为$n^2$。则$\mathbb{P}_0(\zeta < \infty) = \frac12$。
3. 不，根据@prop:ctq-nonexplosion的第二种情况。
:::

::: answer chk:ctq-kolmogorov
1. 填写$u_t(x, n)$中的内容。反向：$\frac{d}{dt} u_t(1, n) = -u_t(1, n) + u_t(2, n)$。正向：$\frac{d}{dt} u_t(1, n) = -n \, u_t(1, n) + (n - 1) u_t(1, n - 1)$。
2. 它给出$\sum_z P_t(x, z) \sum_y q(z, y) = 0$，因此行和恒为$1$。对每个爆炸链这都不成立，所以不能交换求和。
:::

::: answer chk:ctq-invariant
1. $\pi = (\frac34, \frac14)$，因为$\frac34 \cdot 1 = \frac14 \cdot 3$。此外$m_1 = 1 + \frac13 = \frac43 = 1/(q(1) \pi(1))$。跳跃链交替进行，其平稳分布为$(\frac12, \frac12)$。
2. $\min(H_0, \zeta)$的均值是有限的，但这成立是因为$\zeta$是有限的。以正概率存在$H_0 = \infty$。
:::

::: answer chk:ctq-ergodic
1. 从$1$出发的跳跃链在偶数时刻处于$1$，在奇数时刻处于$2$，因此其分布不收敛。$X_t$的分布趋近于$(\frac12, \frac12)$。
2. 正回返蕴含回返，而回返链不会爆炸。
:::

::: answer chk:ctq-mmc
1. 这里 $\rho = \frac12$，所以 $1/\pi(0) = 1 + 1 + \frac12 \cdot 2 = 3$ 和 $C(2, 1) = \frac{1}{2 \cdot \frac12} \cdot \frac13 = \frac13$。递推关系给出 $B_1 = \frac12$、$B_2 = \frac{1/2}{5/2} = \frac15$ 和 $C = \frac{1/5}{1 - \frac12 \cdot \frac45} = \frac13$。
2. 负载是$\frac12$。用$B_4 = \frac{8/19}{4 + 8/19} = \frac{2}{21}$可得$C(4, 2) = \frac{2/21}{1 - 19/42} = \frac{4}{23} \approx 0.174$。平均等待时间是$\frac{4}{23} \cdot 1.5 \approx 0.26$分钟。
:::

::: answer chk:ctq-networks
1. $\pi = (\frac13, \frac13, \frac13)$。反向转移的速率为$\hat q(2, 1) = \hat q(3, 2) = \hat q(1, 3) = 1$。
2. $\rho = \frac34 < 1$，因此离去事件构成一个速率为$3$的泊松过程，其概率为$e^{-3} \approx 0.050$。
3. 交通方程保持不变，所以$\lambda_2 = 10$等于$c_2 \mu_2$。条件$\lambda_2 < c_2 \mu_2$不成立，站点$2$处的几何分布不存在。
:::

## 练习题

::: solution exr:ctq-mm2-matrix
1. 我们列出非$0$的项。在$Q$中，第$0$行在状态$0, 1$处的值为$-\lambda, \lambda$。第$1$行在状态$0, 1, 2$处的值为$\mu, -(\lambda + \mu), \lambda$。第$k = 2, 3$行在状态$k - 1, k, k + 1$处的值为$2\mu, -(\lambda + 2\mu), \lambda$。在跳跃矩阵中，第$0$行在状态$1$处的值为$1$。第$1$行在状态$0$处的值为$\frac{\mu}{\lambda + \mu}$，在状态$2$处的值为$\frac{\lambda}{\lambda + \mu}$。第$k = 2, 3$行在状态$k - 1$处的值为$\frac{2\mu}{\lambda + 2\mu}$，在状态$k + 1$处的值为$\frac{\lambda}{\lambda + 2\mu}$。
2. 由@eq:ctq-mmc-law，取$a = 2\rho$，得$\pi(k) = 2 \pi(0) \rho^k$对所有$k \ge 1$成立。和为$\pi(0) \big(1 + \frac{2\rho}{1 - \rho}\big) = \pi(0) \frac{1 + \rho}{1 - \rho}$，所以$\pi(0) = \frac{1 - \rho}{1 + \rho}$。
:::

::: solution exr:ctq-mean-holding
1. 每分钟 $q(k) = \frac23 + \frac13 \min(k, 3)$。因此，在状态 $0$、$1$ 和 $2$ 中，平均停留时间为 $1.5$、$1$ 和 $0.75$ 分钟，在每个状态 $k \ge 3$ 中为 $0.6$ 分钟。
2. 由于无记忆性，最后四分钟无关紧要。平均时间是$0.75$分钟，过程向上跳的概率为$\frac{2/3}{4/3} = \frac12$。
3. 每次到达相当于向上跳一次，速率是每小时$40$次。长期来看，向下的跳跃同样频繁，因此每小时共有$80$次跳跃。这与每分钟的总跳跃数$\sum_k \pi(k) q(k) = \frac43$相符。
:::

::: solution exr:ctq-yule-geometric
令$z = e^{-t}$，并令$p_t(n) = z (1 - z)^{n-1}$，于是得$\frac{dz}{dt} = -z$和$\frac{d}{dt} p_t(n) = z (1 - z)^{n-2} (nz - 1)$。前向方程要求的是$-n p_t(n) + (n - 1) p_t(n - 1) = z (1 - z)^{n-2} \big( -n(1 - z) + n - 1 \big)$，而两者相同。在$t = 0$时，有$p_0(n) = \mathbf{1}\{n = 1\}$。$p_t(n)$非负，且总和为$1$。Yule过程不会爆炸。把@prop:ctq-uniqueness中用于前向方程第$1$行的论证用到此处，可说明$p_t(n)$是一个概率。参数为$z$的几何分布均值为$1/z$，所以$\mathbb{E}[N_t] = e^t$。
:::

::: solution exr:ctq-nonexplosion
1. $\zeta = \sum_n E_n / q(Y_{n-1}) \ge \frac1M \sum_n E_n$。$E_n$独立同分布，均值为$1$，所以$\frac1n \sum_{k \le n} E_k \to 1$，并且该和几乎必然为无穷大。
2. 设$n_1 < n_2 < \cdots$为$Y_{n-1} = x$的时刻，且这些时刻是无穷多个。它们仅依赖于跳跃链，因此$E_{n_1}, E_{n_2}, \ldots$再次是独立同分布的，其分布律为$\operatorname{Exp}(1)$。所以$\zeta \ge \frac{1}{q(x)} \sum_i E_{n_i} = \infty$。若$q(x) = 0$，则$\zeta = \infty$立即成立。
3. 由积分判别法，$\sum_n \frac{1}{n (\ln(n + 1))^\beta}$有限当且仅当$\beta > 1$。因此该链爆炸当且仅当$\beta > 1$。
:::

::: solution exr:ctq-uniformization
1. $Q = \begin{pmatrix} -2 & 2 \\ 1 & -1 \end{pmatrix}$和$K = \begin{pmatrix} \frac13 & \frac23 \\ \frac13 & \frac23 \end{pmatrix}$。两行都是$\pi = (\frac13, \frac23)$，所以$K^n = K$适用于$n \ge 1$。因此$P_t = e^{-3t} I + (1 - e^{-3t}) K$。
2. 令$d_t = P_t(1, 1) - P_t(2, 1)$。反向方程给出$\frac{d}{dt} P_t(1, 1) = -2 d_t$和$\frac{d}{dt} P_t(2, 1) = d_t$，所以$d_t = e^{-3t}$。再如第1部分那样，得$P_t(1, 1) = 1 - 2 \int_0^t e^{-3s} \, ds = \frac13 + \frac23 e^{-3t}$。
:::

::: solution exr:ctq-mmc-loss
1. 这是一个状态空间为$\{0, \ldots, c\}$的生灭链，$\lambda_k = \lambda$在$k < c$时成立，$\mu_k = k \mu$也成立。在有限集上不会爆炸，由@prop:mkv-birth-death-stationary可得$\pi(k) = \frac{a^k / k!}{G_c}$，其中$G_c = \sum_{j \le c} a^j / j!$。对$a$没有条件限制。
2. 所有呼叫构成泊松过程，因此它们以长期速率$\lambda$到达。由@thm:ctq-ergodic，被接受的呼叫到达速率为$\sum_{k < c} \pi(k) \lambda = (1 - \pi(c)) \lambda$。所以丢失比例趋于$\pi(c) = b_c = B_c$，这可由@prop:ctq-erlang-c的证明的第3部分得出。
3. $B_3 = \frac{4}{19} \approx 0.211$，而$C(3, 2) = \frac49$。挂断的呼叫者不会形成队列。
:::

::: solution exr:ctq-erlang-c
1. $B_1 = \frac{\rho}{1 + \rho}$，所以$C(1, \rho) = \frac{\rho/(1 + \rho)}{1 - \rho/(1 + \rho)} = \rho$。对于两个服务器和$a = 2\rho$，由@exr:ctq-mm2-matrix给出$\pi(0) = \frac{1 - \rho}{1 + \rho}$，所以$C(2, 2\rho) = \frac{(2\rho)^2}{2(1 - \rho)} \cdot \frac{1 - \rho}{1 + \rho} = \frac{2\rho^2}{1 + \rho}$。
2. 分开排队时，来电者等待的概率是$\rho$，并且$\frac{2\rho}{1 + \rho} < 1$。分开排队时平均等待时间为$\frac{\rho}{\mu - \lambda}$，共用一条队时为$\frac{2\rho^2/(1 + \rho)}{2\mu - 2\lambda}$。两者之比为$\frac{\rho}{1 + \rho} < \frac12$。
:::

::: solution exr:ctq-series
设$X^1$和$X^2$是两个服务站点的顾客数，设$D$计数第一个站点的离去。由@thm:ctq-burke，$D$是速率为$\lambda$的泊松过程，且$(D_s)_{s \le t}$与$X^1_t$独立。$X^2_t$是$X^2_0$、站点$2$的服务时间以及$(D_s)_{s \le t}$的函数。前两者与整个第一个队列独立，所以$X^2_t$与$X^1_t$独立。第二个队列的到达是泊松过程，且与其初始状态及服务时间独立，所以它是一个平稳的M/M/$c_2$队列。

这些过程并不独立。从站点$1$的每次离去，同时就是到达站点$2$。
:::

::: solution exr:ctq-explosion-drift
1. 若$q(x) > 0$，则@eq:ctq-drift-condition除以$q(x)$给出$\sum_y \Pi(x, y) V(y) \le \big(1 + \frac{c}{q(x)}\big) V(x) = \frac{q(x) + c}{q(x)} V(x)$。所以给定过去时，$V(Y_{n+1}) \frac{q(Y_n)}{q(Y_n) + c}$的条件期望至多为$V(Y_n)$。若$q(Y_n) = 0$，则该因子为$0$，$M_{n+1}$也一样。再乘以截至$n - 1$的乘积，该乘积在时刻$n$已知。
2. 由$1 + u \le e^u$，$\prod_k \big(1 + \frac{c}{q(Y_k)}\big)^{-1} \ge e^{-cR} > 0$。超级鞅$M_n \ge 0$几乎必然收敛到有限极限（@prop:mconv-supermartingale），因此沿几乎每一个路径是有界的。所以$V(Y_n) \le e^{cR} M_n$也是有界的。
3. 在 $\{R < \infty\}$ 中，跳跃链的几乎每条路径都停留在一个集合 $\{V \le K\}$ 内，该集合是有限的。在该集合内，$q$ 有界，因此 $R = \infty$。这一矛盾说明 $R = \infty$ 几乎必然成立。由 @thm:ctq-explosion 可知，该链不会爆炸。
4. 取 $V(k) = k + 1$。则 $\sum_y q(k, y) V(y) = \lambda_k - \mu_k \le c V(k)$，其中 $\mu_0 = 0$。
:::

::: solution exr:ctq-explosion-law
1. $\zeta$是独立的$S_n \sim \operatorname{Exp}(n^2)$的和，其期望为$n^{-2}$，方差为$n^{-4}$。因此$\mathbb{E}[\zeta] = \pi^2/6$且$\operatorname{Var}(\zeta) = \pi^4/90 \approx 1.082$。
2. $e^{-s S_n}$的期望为$\frac{n^2}{n^2 + s}$，乘积可由独立性和控制收敛定理得到。当$s = 1/t$时，对每个$m$都有$\mathbb{P}(\zeta \le t) \le e \, \mathbb{E}[e^{-\zeta/t}] \le e \prod_{n \le m} \frac{n^2 t}{n^2 t + 1} \le e \, (m!)^2 \, t^m$。
:::

::: solution exr:ctq-yule-limit
1. 设$n$个独立的Yule过程从$1$开始。当它们的变化总数达到$k$时，在$k$个独立计时器中，第一个（其分布为$\operatorname{Exp}(1)$）在服从$\operatorname{Exp}(k)$的时间后响起，之后变化总数增加$1$。所以它就是从$n$出发的纯生链。由@exr:ctq-yule-geometric，它在时刻$h$的期望为$n e^h$。由马尔可夫性，$\mathbb{E}[N_{(k+1)h} \mid \mathcal{F}_{kh}] = e^h N_{kh}$，所以$(M_k)$是鞅。
2. 鞅 $M_k \ge 0$ 几乎必然收敛（@thm:mconv-doob）。对于 $h = 1/m$，时间 $kh$ 包含整数，因此极限是沿整数的极限 $W$。对于 $kh \le t \le (k + 1)h$，单调性 $N$ 给出 $e^{-h} M_k \le e^{-t} N_t \le e^h M_{k+1}$。所以 $e^{-t} N_t$ 的下极限和上极限都位于 $[e^{-h} W, e^h W]$。这对所有 $h = 1/m$ 都成立，故 $e^{-t} N_t \to W$。
3. 对于$w \ge 0$，$\mathbb{P}(N_t > w e^t) = (1 - e^{-t})^{n}$成立，其中$n = \lfloor w e^t \rfloor$。这趋于$e^{-w}$。因此$e^{-t} N_t$依分布收敛到$\operatorname{Exp}(1)$，且$W$服从该分布。
:::

::: solution exr:ctq-backward-many
1. 由@eq:ctq-row-sum、$g_t(x) = 1 - \sum_y P_t(x, y)$及$g_0 = 0$可得，因为$\zeta > 0$。第一次跳跃得到@eq:ctq-first-jump，其中以$g_t(x)$和$g_{t-s}(z)$代替$P_t(x, y)$和$P_{t-s}(z, y)$，且去掉第一项。由@lem:ctq-markov，得$1 - g_{t+h}(x) = \sum_z P_h(x, z) (1 - g_t(z))$。如同证明@eq:ctq-continuity时那样，$|g_{t+h}(x) - g_t(x)| \le 1 - e^{-q(x) h}$，因此$g$关于$t$连续。现在，@thm:ctq-backward证明中的第二步完全适用。
2. 这个方程是线性的，且只作用于$x$。因此，$g_t(x) \nu(y)$以初值$0$满足该方程，$u$以初值$I$满足该方程。行和为$1 - g_t(x) + g_t(x) = 1$。
3. 若$Q$非爆炸，则@prop:ctq-uniqueness给出一个解。若$Q$爆炸，则对某些$x$和$t$有$g_t(x) > 0$，因此$P$和$u$是两个解。
:::

::: solution exr:ctq-invariant
设$\nu$为跳跃链的不变分布。由定理及其证明，一个常返的$X$是正常返的，当且仅当$\sum_k \nu(k)/q(k) < \infty$。在每一部分中，跳跃链都是常返的，因此$X$常返且不爆炸。这回答了第3部分。

1. 平衡$\nu(0) = \frac23 \nu(1)$和$\frac13 \nu(k) = \frac23 \nu(k + 1)$得到$\nu(k) = 3 \cdot 2^{-k}$（$k \ge 1$），其中$\nu(0) = 1$。对于$q(k) = 2^{-k}$，$\nu(k)/q(k)$的和为无穷大，因此$X$是零常返的。
2. 现在，$\nu(0) = 1$，且对$k \ge 1$有$\nu(k) = 2$。该和为$1 + \sum_{k \ge 1} \frac{2}{(k + 1)^2} = 1 + 2 \big(\frac{\pi^2}{6} - 1\big) = \frac{\pi^2}{3} - 1$，因此$X$是正常返的。由于$\nu(0) = 1$，我们有$\nu = \mu_0$，并且由@eq:ctq-occupation可知该和为$m_0 = \frac{\pi^2}{3} - 1 \approx 2.290$。
:::

::: solution exr:ctq-burke
1. 在$(0, h]$中发生一次离去，需要先有一次到达，然后一次服务结束。因此，两个分别服从$\operatorname{Exp}(\lambda)$和$\operatorname{Exp}(\mu)$的独立变量之和至多为$h$，且两者都至多为$h$。该概率至多为$\lambda h \cdot \mu h$。对于速率为$\lambda$的泊松过程，该概率为$1 - e^{-\lambda h}$，接近$\lambda h$，且在$h$较小时更大。该队列并不以平稳分布开始。
2. 由第1部分，左边至多为$\lambda \mu h^2$。由@thm:ctq-burke，右边等于$1 - e^{-\lambda h}$，它在$h$较小时更大。
:::

::: solution exr:ctq-feller
1. 在$\zeta_1$之后，间隔$\zeta_{k+1} - \zeta_k$独立同分布，服从从$1$出发的爆炸时间分布。它们的均值为$\pi^2/6 > 0$，因此由强大数定律（@prop:slaw-iid-truncation），$\zeta_k \to \infty$。所以对每个$t$，$\tilde X_t$是一个状态。
2. 重启使用新的时钟，而时钟是无记忆的，因此$\tilde X$是马尔可夫过程，且$\tilde P_{s+t} = \tilde P_s \tilde P_t$。第一次跳跃之后，$\tilde X$从新状态重新开始。因此$\tilde P$满足@eq:ctq-first-jump，并且由@eq:ctq-continuity可知它关于$t$连续。于是@thm:ctq-backward证明中的第二步给出后向方程。$\tilde P_t$的行和为$1$，而$P_t$的行和对于$t > 0$为$\mathbb{P}_x(\zeta > t) < 1$。
3. 没有状态有进入$1$的正速率。因此进入$(1, 1)$的前向方程将是$\frac{d}{dt} \tilde P_t(1, 1) = -\tilde P_t(1, 1)$，其解为$e^{-t} = P_t(1, 1)$。但$\tilde P_t(1, 1)$更大，因为该链可能在$t$之前爆炸，并在时刻$t$再次处于$1$。该方程漏掉了从无穷远返回的流量。
:::

::: solution exr:ctq-jackson
1. 方程@eq:ctq-kelly表明$\hat q$是@def:ctq-reversal的反向 Q 矩阵。它具有形式@eq:ctq-jackson-rates，其中$\hat \alpha$和$\hat r$。由于$\lambda_i > 0$，存在路径$j_1, \ldots, j_m = i$，使得$\alpha_{j_1} > 0$且各路由概率为正。在反向网络中，顾客可以沿该路径从$i$回到$j_1$并在那里离开，因为$\hat r_{j_1 0} = \alpha_{j_1}/\lambda_{j_1} > 0$。因此这个网络是开放的。
2. 在反向网络中，每个状态的到达过程中，来自外部的到达以速率$\hat \alpha_i = \lambda_i r_{i0}$进入站点$i$。如同@lem:ctq-arrivals中那样，每个$i$对应一个时钟，这说明这些到达构成相互独立且与$\hat X_0$独立的泊松过程。在原网络中于时刻$s$从$i$离开的顾客，在反向网络中就是于时刻$T - s$从外部进入$i$的到达。现在类比@thm:ctq-burke进行论证。
3. 交通方程的解为$\gamma (40, 10, 8)$。各代理的负载为$\frac23 \gamma$、$\frac23 \gamma$和$\frac12 \gamma$，因此条件为$0 < \gamma < \frac32$。站点$1$和$2$同时达到极限。
:::

::: solution exr:ctq-agents
1. 提供的负载是$a = 100 \cdot \frac{3}{60} = 5$。函数`ErlangC`给出$C(6, 5) \approx 0.5875$、$C(7, 5) \approx 0.3241$和$C(8, 5) \approx 0.1673$。因此八个代理就足够了。
2. 函数`CallCentre`对每个服务台运行$2 \cdot 10^5$个平均服务时间，约有一百万次呼叫。对于$c = 8$和种子$8$，等待的呼叫者比例为$0.1663$；对于$c = 7$和种子$7$，该比例为$0.3241$。
:::

::: solution exr:ctq-lean-semigroup
两个矩阵$sQ$和$tQ$是同一矩阵的倍数，因此它们可交换。

```lean
import Mathlib.Analysis.Normed.Algebra.MatrixExponential

example {n : Type*} [Fintype n] [DecidableEq n] (Q : Matrix n n ℝ) (s t : ℝ) :
    NormedSpace.exp ((s + t) • Q) = NormedSpace.exp (s • Q) * NormedSpace.exp (t • Q) := by
  rw [add_smul]
  exact Matrix.exp_add_of_commute _ _ (((Commute.refl Q).smul_left s).smul_right t)
```
:::

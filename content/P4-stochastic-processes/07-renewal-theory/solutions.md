---
title: 答案与解法
---

## 自我检测

::: answer chk:renw-opening
1. 每个间隔为10分钟，所以等待时间在$[0, 10]$上服从均匀分布，均值为5分钟。
2. 你击中15分钟间隔的概率是$\frac34$。你击中的平均间隔为$\frac34 \cdot 15 + \frac14 \cdot 5 = 12.5$分钟。平均等待时间是它的一半，即$6.25$分钟，尽管平均间隔为10分钟。
3. 该乘积为$87.12$。在时间$87.6$之前记录的失效漏掉了那只仍亮着的灯泡，而这只灯泡并不典型。第7.2节给出了精确关系：$2 \cdot (43.56 + 1) = 89.12$ 是当前灯泡失效的平均时间，约为$87.6 + 1.5$。
:::

::: answer chk:renw-process
1. $N_t = n$表示$n$是具有$S_n \le t$的最后一个下标。由于$S_k$递增，因此这是$S_n \le t < S_{n+1}$。该事件由$X_1, \ldots, X_{n+1}$决定。
2. $N_t = U(t) = \lfloor t/c \rfloor$与$R_t = c (\lfloor t/c \rfloor + 1) - t$。@eq:renw-count-residual的右边是$\frac tc - 1 + \lfloor \frac tc \rfloor + 1 - \frac tc = \lfloor \frac tc \rfloor$。
3. $\mathbb{E}[R_t] = 2 (U(t) + 1) - t = \frac32 + \frac12 e^{-2t}$。在$t = 0$处它等于$2$，即平均寿命，因为灯泡是新的。
:::

::: answer chk:renw-elementary
1. 令$Y = X_1 + X_2$。若$Y > t$，则$N_t$为$0$或$1$；当$X_1 > t$时，它是偶数。若$Y \le t$，则两次更新都已结束，奇偶性重新开始。因此$Z(t) = \mathbb{P}(X_1 > t) + \mathbb{E}[Z(t - Y) \mathbf{1}_{\{Y \le t\}}]$。
2. 证明需要平均剩余寿命$\mathbb{E}[S_{N_t + 1}] - t$的一个上界。若$\mathbb{E}[X^2] = \infty$，则这个平均值随$t$增大而没有上界。
3. 对于$t \le 1$，方程是$U(t) = t + \int_0^t U(s) \, ds$。所以$U' = 1 + U$，其中$U(0) = 0$，并且$U(t) = e^t - 1$。
:::

::: answer chk:renw-key
1. 跨度为$2$和$\frac16$，因为$\frac12 = \frac36$和$\frac13 = \frac26$。由于$\sqrt 2$是无理数，所以第三个分布是非算术的。
2. 间隔的均值为$7$，跨度为$1$，因为$2$和$3$都可能出现。所以概率趋于$\frac17$。
3. 由@lem:renw-dri-monotone可知，第一个成立。第二个不成立，因为它的积分无穷大。
:::

::: answer chk:renw-age
1. $\frac12 \int_1^\infty (1 + s) e^{-s} \, ds = \frac12 \cdot 3 e^{-1} \approx 0.552$.
2. 密度是$2 (1 + r)^{-3}$，所以$\mathbb{P}(R_t > r) \to (1 + r)^{-2}$。它的均值为$\int_0^\infty (1 + r)^{-2} \, dr = 1$，是平均间隔的两倍。这与$\mathbb{E}[X^2] / (2 \mu) = 1$一致。
3. 对于整数长度的间隔和整数$t$，年龄是整数，所以其极限分布没有密度。由@thm:renw-key的第2部分，若跨度为$1$，则$\mathbb{P}(A_n = i) \to \mathbb{P}(X > i)/\mu$。对于实数$t$，极限不存在，因为$A_t$和$t$的小数部分相同。
:::

::: answer chk:renw-reward
1. 它工作$\frac{9}{10}$的时间。工作时间与下次维修时间的配对必须是独立同分布的，但配对中的两个时间可能相互依赖。
2. 取$Q_t = A_t$和$B = (1, \infty)$。一个周期中在$B$内的平均时间为$\mathbb{E}[(X - 1)^+] = \int_1^\infty \mathbb{P}(X > s) \, ds$；按$\mu$平均后，又得到$0.552$。
3. 不对。由@thm:renw-reward可知，每小时收入趋于$\mathbb{E}[Y_1] / \mathbb{E}[X_1]$。取比值的平均，会使短途行程被赋予过大的权重。
:::

::: answer chk:renw-queues
1. $L = \lambda W = 40 \cdot 6 = 240$张床。
2. 取$\mathbb{E}[B] = 1$和$\lambda = \frac12$。对于常数服务$L = 0.5 + \frac{0.25}{2 \cdot 0.5} = 0.75$，以及对于指数服务$\mathbb{E}[B^2] = 2$和$L = 0.5 + 0.5 = 1$。
3. 在服务器处的停留时间为$B$，在服务器处的顾客数为$0$或$1$。所以服务器忙碌的时间比例为$\lambda \, \mathbb{E}[B] = \rho$。这与$\pi(0) = 1 - \rho$一致。
:::

::: answer chk:renw-chain-clt
1. 若$1 - a = b$，则$P$的两行都是$(b, a)$，所以下一状态不依赖于当前状态。于是$\lambda = 0$，且$\sigma^2 = \pi_0 \pi_1 = ab$，这就是一次独立抽取的方差。
2. $\lambda = 0.98$，所以$\sigma^2 = \pi_0 \pi_1 \cdot \frac{1.98}{0.02} = 99 \, \pi_0 \pi_1$。大约需要$9900$步。
3. $\lambda = -1$，所以$\sigma^2 = 0$。各项$\bar f(X_k)$依次为$-\frac12$和$\frac12$，因此对所有$n$都有$|T_n| \le \frac12$。
:::

## 练习题

::: solution exr:renw-exponential
1. $S_n$的密度为$\lambda^n s^{n-1} e^{-\lambda s} / (n - 1)!$。这些密度在$n \ge 1$上的总和为$\lambda e^{-\lambda s} e^{\lambda s} = \lambda$。因此$U(t) = \int_0^t \lambda \, ds = \lambda t$。
2. $1 - e^{-\lambda t} + \int_0^t \lambda (t - s) \lambda e^{-\lambda s} \, ds = 1 - e^{-\lambda t} + \lambda t - (1 - e^{-\lambda t}) = \lambda t$.
3. $\lambda t = \lambda t - 1 + \lambda \, \mathbb{E}[R_t]$，因此 $\mathbb{E}[R_t] = 1/\lambda$ 对每个 $t$ 成立。
:::

::: solution exr:renw-cost
1. 一个周期的平均长度为$2$，费用为$15$。由@thm:renw-reward可知，每千小时的费用为$7.5$，每年的费用为$7.5 \cdot 8.76 = 65.7$。
2. 更好的灯泡每千小时花费$20 / 3 \approx 6.67$，每年花费$58.4$。它更便宜，因为减少了上门更换的次数。
:::

::: solution exr:renw-uniform
这里$\mu = 1$和$\mathbb{P}(X > s) = 1 - \frac s2$在$[0, 2]$上。$R_t$的密度在$[0, 2]$上趋于$1 - \frac r2$，其均值为$\int_0^2 r (1 - \frac r2) \, dr = 2 - \frac43 = \frac23$。$L_t$的密度在$[0, 2]$上趋于$x \cdot \frac12$，其均值为$\mathbb{E}[X^2]/\mu = \frac43$。因此$\mathbb{P}(L_t \le 1) \to \frac14$，尽管一半的灯泡寿命最多为1。由@eq:renw-mean-residual知$U(t) - t \to \frac23 - 1 = -\frac13$。
:::

::: solution exr:renw-stock
均值是$t / \mu = 43.8$，标准差是$\sqrt{t/4} = \sqrt{21.9} = 4.68$。

1. $\mathbb{P}(N_t \le 52) \approx \Phi\big( \frac{52.5 - 43.8}{4.68} \big) = \Phi(1.86) \approx 0.968$。精确值是$0.969$：由@ex:renw-gamma可知，它是均值为$87.6$的泊松变量取值不超过$105$的概率。
2. 我们需要$\frac{n + 0.5 - 43.8}{4.68} \ge 2.326$，所以$n \ge 54.2$，而正态近似需要$55$个灯泡。精确概率为：$54$个时是$0.988$，$55$个时是$0.993$。
:::

::: solution exr:renw-finite-zero
1. 由于$X \ge 0$且$\mathbb{P}(X = 0) < 1$，我们有$e^{-X} \le 1$，并且存在正概率使其中不等号严格成立，所以$q < 1$。证明的其余部分没有用到$X > 0$。
2. $N_0 \ge n$表示$S_n = 0$，即$X_1 = \cdots = X_n = 0$，概率为$r^n$。因此$U(0) = \sum_{n \ge 1} r^n = \frac{r}{1 - r}$。
:::

::: solution exr:renw-replace-exponential
1. $\mathbb{P}(X > c) = e^{-c/2}$，$\mathbb{E}[\min(X, c)] = 2 (1 - e^{-c/2})$。令$v = e^{-c/2}$，则单位时间的费用为$\frac{5 - 4v}{2 (1 - v)} = 2 + \frac{1}{2 (1 - v)}$。它随$c$增大而下降，当$c = \infty$时趋于$\frac52$。
2. 对于$c \le 2$，我们有$\mathbb{P}(X \le c) = \frac c2$和$\mathbb{E}[\min(X, c)] = \int_0^c (1 - \frac s2) \, ds = c - \frac{c^2}{4}$。单位时间的费用是$\frac{1 + 2c}{c - c^2/4}$。它的导数为零时满足$2 (c - \frac{c^2}{4}) = (1 + 2c)(1 - \frac c2)$，即$c^2 + c - 2 = 0$，所以$c = 1$。费用为$\frac{3}{3/4} = 4$。当$c = 2$时，费用为$5$，所以这个方案节省了20%。
:::

::: solution exr:renw-pk-wait
1. 由利特尔定律和@eq:renw-pk可得$W = L / \lambda = \mathbb{E}[B] + \frac{\lambda \mathbb{E}[B^2]}{2(1 - \rho)}$。第二种形式由$\lambda = \rho / \mathbb{E}[B]$得到。因子$\mathbb{E}[B^2] / (2 \mathbb{E}[B])$是@eq:renw-mean-residual中正在进行的服务约剩余寿命。
2. 对于$B = m$，我们有$\lambda^2 \mathbb{E}[B^2] = \rho^2$。对于指数服务，$\mathbb{E}[B^2] = 2 m^2$，所以$W_q$是两倍大。
3. 取$\mathbb{E}[B] = 1$。指数服务时$W_q = \frac{0.8}{0.2} = 4$。服务时间相等时$2$。服务时间缩短10%时，负荷为$0.72$，且$W_q = \frac{0.72}{0.28} \cdot 0.9 = 2.31$。服务时间相等略好一些。
:::

::: solution exr:renw-last-first
1. 服务器取用下一个服务时间，它不依赖于是哪位顾客。所以两种规则可以使用相同的到达过程和相同的服务时间序列。于是离去时刻相同，循环的路径$(Q_t)$和一对量$(X_1, \nu_1)$也相同。由于$V_1 = \int_0^{X_1} Q_t \, dt$，@thm:renw-little给出相同的$W$。
2. 按到达顺序，顾客分别在$3$、$4$和$6$离开，停留时间为$3$、$3$和$4$。按照新规则，第三位顾客在$4$离开，第二位在$6$离开，因此他们停留的时间分别为$3$、$5$和$2$。两个总和都是$10$。
:::

::: solution exr:renw-on-off
1. 机器在第一个周期中工作到$t$，当且仅当$Y_1 > t$。已知$X_1 = x \le t$，机器从$x$重新开始，所以它工作到$t$的概率为$p(t - x)$。因此$p$满足@eq:renw-equation，其中$z(t) = \mathbb{P}(Y_1 > t)$。
2. $z$随着$z(0) \le 1$递减，其积分是$\mathbb{E}[Y_1] \le \mu < \infty$。由@lem:renw-dri-monotone和@thm:renw-key可知，$p(t) \to \mathbb{E}[Y_1] / \mu$。
3. 于是$X = 2$，这是算术分布。机器在$[0, 1)$上运行，在$[1, 2)$上停止，如此循环。所以$p(t)$依次取$1$和$0$，没有极限。机器工作的时间比例仍趋于$\frac12$（@thm:renw-reward）。
:::

::: solution exr:renw-two-state-check
1. 从$1$出发的一次游走先到$1$，然后以概率$b$得到$H'$个零，个数服从参数为$a$的几何分布。所以$Y = 1 - \pi_1 (1 + I' H') = \pi_0 - \pi_1 I' H'$和$s^2 = \pi_1^2 \, b (1 + \lambda) / a^2$，正如$a$与$b$互换后的例子。平均返回时间是$1 / \pi_1$，所以$\sigma^2 = \pi_1^3 b (1 + \lambda) / a^2$。由$b \pi_1 = a \pi_0$和$a = \pi_1 (1 - \lambda)$，这等于$\pi_0 \pi_1 \frac{1 + \lambda}{1 - \lambda}$。
2. 函数$\bar f$在$0$处取值$-\pi_1$，在$1$处取值$\pi_0$。我们有$P \bar f(1) = (1 - b) \pi_0 - b \pi_1 = \pi_0 - b = \pi_0 \lambda$，因为$b = \pi_0 (1 - \lambda)$。同样地，$P \bar f(0) = -\pi_1 \lambda$成立。所以$P^k \bar f = \lambda^k \bar f$，协方差为$\pi(\bar f \, P^k \bar f) = \lambda^k \pi(\bar f^2) = \lambda^k \pi_0 \pi_1$。和的方差是$\pi_0 \pi_1 \big( n + 2 \sum_{k=1}^{n-1} (n - k) \lambda^k \big)$，且$\sum_{k=1}^{n-1} (n - k) \lambda^k = \frac{n \lambda}{1 - \lambda} - \frac{\lambda (1 - \lambda^n)}{(1 - \lambda)^2}$。
3. 第二项是$2 \cdot 0.1602 \cdot \frac{0.3748}{0.6252^2} = 0.307$。方差从$31.70$降到$31.39$，标准差从$5.63$降到$5.60$。
:::

::: solution exr:renw-clt-infinite
链从$0$出发，一步就能到达每个状态，再返回到$0$，因此是不可约的。返回到$0$的时间服从$X$的分布，均值有限，所以该链是正常返的，且$\pi(0) = 1/\mu$。当$x = 0$时，块和为$1 - X/\mu$，因此$s^2 = \operatorname{Var}(X) / \mu^2$且$\sigma^2 = \operatorname{Var}(X) / \mu^3$。它恰好当$\mathbb{E}[X^2] = \infty$时为无穷大。和$T_n$除一项外等于$N_n - n/\mu$，而$\sigma^2$是@cor:renw-clt-counts的方差。
:::

::: solution exr:renw-stationary
1. $V(t) = \sum_{n \ge 0} \mathbb{P}(S'_0 + S_n \le t)$。项$n = 0$是$G(t)$。在项$n \ge 1$中，对$X_1 = x$取条件。它是项$n - 1$在$t - x$处的值，因此对$n \ge 1$求和得$\mathbb{E}[V(t - X) \mathbf{1}_{\{X \le t\}}]$。又有$V(t) \le 1 + U(t)$，所以$V$局部有界。
2. 由@prop:renw-equation可知，只要$t / \mu$是解即可。我们有$G(t) = \frac1\mu \int_0^t \mathbb{P}(X > s) \, ds$和$\mathbb{E}[(t - X)^+] = \int_0^t \mathbb{P}(X \le s) \, ds$。所以$G(t) + \frac1\mu \mathbb{E}[(t - X)^+] = \frac1\mu \int_0^t 1 \, ds = \frac t\mu$。
3. 按最后一个满足$S'_n \le t$的项分割。由第2部分可知，时间集合（博雷尔集）中$S'_n$的平均个数等于该集合的长度除以$\mu$。所以
$$ \begin{aligned} \mathbb{P}(R'_t > r) &= \mathbb{P}(S'_0 > t + r) + \frac1\mu \int_0^t \mathbb{P}(X > t + r - s) \, ds \\ &= \frac1\mu \int_{t + r}^\infty \mathbb{P}(X > v) \, dv + \frac1\mu \int_r^{t + r} \mathbb{P}(X > v) \, dv . \end{aligned} $$
该和为$\frac1\mu \int_r^\infty \mathbb{P}(X > v) \, dv = \mathbb{P}(S'_0 > r)$。
:::

::: solution exr:renw-blackwell-infinite
1. 设$p_k > 0$，并假设$\liminf_i u_{n_i - k} < \alpha$。取子列使得$u_{n_i - k} \to \beta < \alpha$。对每个$\varepsilon > 0$，当$m$很大时，所有$u_m$都至多为$\alpha + \varepsilon$；而当$j$很大时，项$p_j u_{n - j}$的和至多为$\varepsilon$。因此$\alpha = \lim u_{n_i} \le p_k \beta + (1 - p_k)(\alpha + \varepsilon) + \varepsilon$。当$\varepsilon$很小时，这小于$\alpha$，矛盾。由于$\limsup u_{n_i - k} \le \alpha$，极限为$\alpha$。
2. 平移后的序列$n_i - k$具有同样的性质，因此可以重复第1部分的论证。于是，对每个可写成若干数$k$之和的$j$，都有$u_{n_i - j} \to \alpha$，其中$p_k > 0$。这些$k$的最大公因数为$1$，因为步长是$1$。因此所有充分大的$j$都是这样的和（@lem:markov-aperiodic-power）。
3. 事件“$n - j$是截至$n$的最后一次更新时间”，对$j = 0, \ldots, n$取遍，构成一个划分，其概率分别为$u_{n-j} \, \mathbb{P}(X > j)$。在$n = n_i - j_0$处应用此结论。对每个$M$，满足$j \le M$的项给出$\sum_{j \le M} \mathbb{P}(X > j) \, u_{n_i - j_0 - j} \le 1$；并且当$i \to \infty$时，$\alpha \sum_{j \le M} \mathbb{P}(X > j) \le 1$。当$M \to \infty$时，该和趋于$\mu = \infty$，因此$\alpha = 0$。
:::

::: solution exr:renw-uniform-split
1. 在@eq:renw-age-z中，当$a \le u y$且$y \le x$时取$g(a, y) = 1$，否则取$0$。条件$s \le uX$蕴含$X > s$，所以$z(s) = \mathbb{P}(\frac su \le X \le x)$。它关于$s$递减，且其积分为$\mathbb{E}[u X \mathbf{1}_{\{X \le x\}}]$，是有限的。因此由@lem:renw-dri-monotone和@thm:renw-key得到极限。
2. 设$(V, L)$具有极限分布：其中$V$在$[0, 1]$上服从均匀分布，并与$L$独立，而后者服从长度偏倚分布。$(A_t, R_t)$的极限是$(VL, (1 - V) L)$的分布，因为$(A_t / L_t, L_t)$依分布收敛。给定$L = y$时，事件$VL > a$、$(1 - V) L > r$的概率为$(y - a - r)^+ / y$。因此总概率为$\frac1\mu \mathbb{E}\big[X \cdot \frac{(X - a - r)^+}{X}\big] = \frac1\mu \int_{a + r}^\infty \mathbb{P}(X > s) \, ds$。极限分布在该事件的边界上没有质量，所以这些概率收敛。
:::

::: solution exr:renw-blackwell-coupling
1. 步骤$X_n - X'_n$独立同分布，均值为$0$。其分布有密度，所以没有任何离散的数群能承载它，最小的闭群是$\mathbb{R}$。这两个事实说明，$D_n = S_n - S_n^\circ$与$S_n^\circ = X'_1 + \cdots + X'_n$会无穷多次地接近每个实数。现在有$S_n - S'_n = D_n - S'_0$，且$S'_0$与$(D_n)$独立。所以$K < \infty$几乎必然成立。
2. $K$是关于$\sigma$-代数$\mathcal{G}_n$的停时，这些代数由$S'_0$和前$n$对$(X_i, X'_i)$生成。给定$\mathcal{G}_K$，间隙$X_{K+1}, X_{K+2}, \ldots$和$X'_{K+1}, X'_{K+2}, \ldots$都服从$X$的分布，并且相互独立且同分布。因此，在$K$之后从第二个列表切换到第一个列表，不改变分布。
3. 设$M = N_t + 1$为$S$在$t$之后的第一次更新的序号。满足$S_n \in J$的$n < K$的个数为$0$，除非发生$M < K$，而该事件属于$\mathcal{G}_M$。给定$\mathcal{G}_M$时，$S$在$J$内的所有更新次数的平均至多为$1 + U(h)$。因此所求的平均数至多为$(1 + U(h)) \, \mathbb{P}(K > N_t + 1)$；由于$N_t \to \infty$，它趋于$0$。同样的证明对$S''$和序号$n < K$也成立，因为在$S''_n = S'_n$处二者相等。
4. 当$n \ge K$时，有$S_n - S''_n = S_K - S'_K$，所以$|S_n - S''_n| < \varepsilon$。因此，在误差趋于$0$的意义下，$S_n$在$(t, t + h]$中的平均个数至多是$S''_n$在$(t - \varepsilon, t + h + \varepsilon]$中的平均个数；由第2部分和@exr:renw-stationary知，后者为$(h + 2 \varepsilon)/\mu$。同样地，它至少为$(h - 2 \varepsilon)/\mu$，这来自窗口$(t + \varepsilon, t + h - \varepsilon]$。因此，对每个$\varepsilon > 0$，$U(t + h) - U(t)$的所有极限点都落在$[\frac{h - 2 \varepsilon}{\mu}, \frac{h + 2 \varepsilon}{\mu}]$中。

对于一般的非算术分布，需要对第1部分更仔细，因为$X - X'$可能是算术的，而$X$不是。
:::

::: solution exr:renw-smith
1. $|z|$的上和不超过$g$的上和，而后者由@lem:renw-dri-monotone可知是有限的。设$\varepsilon > 0$，并选取$b$使得$\int_{b - 1}^\infty g(s) \, ds \le \varepsilon$。对于$\delta \le 1$，在$b$之后开始的区间对@eq:renw-dri中的和最多增加$2 \delta \sum_{k \delta \ge b} g(k \delta) \le 2 \int_{b - 1}^\infty g(s) \, ds \le 2 \varepsilon$。其余区间都位于$[0, b + 1]$内。在那里，$z$有界，且在几乎每个点连续，因此是黎曼可积的；当$\delta \to 0$时，这部分趋于$0$。
2. 如同@eq:renw-age-z，有$\mathbb{P}(Q_t = y) = \mathbb{E}\big[\sum_{n \le N_t} z(t - S_n)\big]$，其中$z(s) = \mathbb{P}(X_1 > s, \, Q_s = y)$，而$Q_s$是第一个周期中的路径。我们有$z(s) \le g(s) = \mathbb{P}(X > s)$，还有$\int_0^\infty g(s) \, ds = \mu$。函数$\mathbf{1}_{\{X_1 > s, \, Q_s = y\}}$在$s$处连续，除非路径在$s$处或$X_1 = s$处跳跃。每条路径都只有可数多个这样的$s$。因此由Fubini定理，对几乎每个$s$，在$s$处发生跳跃的概率为$0$；再由控制收敛定理，$z$在这样的$s$处连续。第1部分和@thm:renw-key给出极限$\frac1\mu \int_0^\infty z(s) \, ds$，这就是所证结论。
3. 该系统中的个体数过程以第7.7节中的循环为再生单位。一个循环是指数空闲时间加上独立忙碌时间，所以它的分布有密度，且是非算术的。它的均值为$\mu = \frac{1}{\lambda (1 - \rho)}$，在一个循环中处于状态$0$的平均时间为$\frac1\lambda$。因此极限为$\frac{1/\lambda}{\mu} = 1 - \rho$。$\pi(0) = 1 - \rho$的证明和这个均值的证明都只用到$\mathbb{E}[B] < \infty$。
:::

::: solution exr:renw-compute
1. 该程序给出$U(1) = 0.1956$、$U(2) = 0.6646$和$U(10) = 4.6667$。
2. 对每个时刻都从种子2开始，模拟得到的均值分别是$0.1951$、$0.6639$和$4.6651$。$N_{10}$的方差接近$\sigma^2 t / \mu^3 = \frac43 \cdot \frac{10}{8} \approx 1.7$，因此第三个均值的标准误约为$0.0013$。差$0.0016$的大小与此相当。前两个标准误分别约为$0.0004$和$0.0006$，差$0.0005$和$0.0007$也属正常范围。
3. $\mathbb{E}[X^2] = \mu^2 + \sigma^2 = 4 + \frac43 = \frac{16}{3}$，所以这条直线的方程是$\frac t2 + \frac23 - 1 = \frac t2 - \frac13$。在$t = 10$处，它的值为$4.6667$。它与$U(10)$之差远低于模拟误差。
:::

::: solution exr:renw-lean-slln
整个族独立，意味着该定理所要求的那几对也独立。对于第二个结论，我们把$S_n = (S_n / n) \cdot n$写成$n > 0$。第一个因子趋于$\mu > 0$，第二个因子趋于无穷大。

```lean
import Mathlib.Probability.StrongLaw
open MeasureTheory ProbabilityTheory Filter Topology

example {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω} (X : ℕ → Ω → ℝ)
    (hint : Integrable (X 0) P) (hindep : iIndepFun X P)
    (hident : ∀ i, IdentDistrib (X i) (X 0) P P) :
    ∀ᵐ ω ∂P, Tendsto (fun n : ℕ => (∑ i ∈ Finset.range n, X i ω) / n) atTop
      (𝓝 (∫ ω, X 0 ω ∂P)) :=
  strong_law_ae_real X hint (fun _ _ hij => hindep.indepFun hij) hident

example (S : ℕ → ℝ) (μ : ℝ) (hμ : 0 < μ)
    (h : Tendsto (fun n : ℕ => S n / n) atTop (𝓝 μ)) : Tendsto S atTop atTop := by
  have h2 : Tendsto (fun n : ℕ => S n / n * n) atTop atTop :=
    h.pos_mul_atTop hμ tendsto_natCast_atTop_atTop
  refine h2.congr' ?_
  filter_upwards [eventually_gt_atTop 0] with n hn
  have : (n : ℝ) ≠ 0 := by positivity
  field_simp
```
:::

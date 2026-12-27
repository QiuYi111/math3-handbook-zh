---
title: 答案与解法
---

## 自我检测

::: answer chk:cmc-opening
1. 在有后一天的$530$个湿润日中，有$265$个的下一天仍是湿润日，比例为$\frac12$。这远高于所有日子中湿润日的比例$0.1979$，所以这些日子并不独立。
2. 一段干旱期超过$14$天，当且仅当它第一天之后的$14$天都是干的。这个概率是$(1 - a)^{14} = (1879/2148)^{14} \approx 0.1536$。
3. 在$0$处，$\pi(0)(1 - p) + \pi(1)(1 - p) = 0.6 \big(\frac13 + \frac29\big) = \frac13 = \pi(0)$。在$1$处，$\pi(0) p + \pi(2)(1 - p) = 0.4 \cdot \frac13 + 0.6 \cdot \frac{4}{27} = \frac{2}{15} + \frac{4}{45} = \frac29 = \pi(1)$。
:::

::: answer chk:cmc-hitting
1. $\{\tau_x^+ = n\} = \{X_1 \ne x, \ldots, X_{n-1} \ne x, X_n = x\}$在$\mathcal{F}_n$中。第一次访问$x$的时间是$n \ge 1$，等于$1$加上路径$(X_{k+1})_{k \ge 0} = (X_k \circ \theta_1)_k$在时间$n \ge 0$内第一次访问$x$的时间。
2. 从一个湿润日开始，$\tau_0 > n$表示第$0$到$n$天都是湿润的，因此$\mathbb{P}_1(\tau_0 > n) = (1 - b)^n = 2^{-n}$。于是$\mathbb{E}_1[\tau_0] = \sum_{n \ge 0} 2^{-n} = 2$。
3. 类$\{1, 2\}$是闭的，而且是常返的，因为链在$1$和$2$之间交替。类$\{0\}$不是闭的，因为$P(0, 1) > 0$。它是暂留的：$\mathbb{P}_0(\tau_0^+ < \infty) = \frac12$。
:::

::: answer chk:cmc-excursions
1. 从$0$出发的一次偏移，若下一天是干的，则长度为$1$，概率为$1 - a$。否则它在一段湿润期之后结束，长度$k \ge 2$的概率为$a (1 - b)^{k-2} b$。均值为$1 + a/b = 1 + 2a = 1343/1074$，即$1/\pi(0)$。
2. 是的。一段干旱期是从干燥状态出发、由长度为$1$的偏移组成的连续段，最后以一个更长的偏移结束。各段干旱期由湿润期隔开；在状态$0$处应用@prop:cmc-excursions-iid，这些长度独立同分布，服从均值为$1/a$的几何分布。
3. 偏移只在返回时刻$\tau_x^{(k)}$有限时有定义。对于暂留的$x$，返回会以正概率不发生，于是路径只有有限次偏移。
:::

::: answer chk:cmc-invariant
1. $\lambda P = \lambda$即$a \lambda(0) = b \lambda(1)$。因此不变测度是$c \, (b, a)$，或$c \, (1074, 269)$，其中$c > 0$。
2. 由 @thm:cmc-invariant-measure 及随机游走的常返性，每个不变测度都是计数测度 $\mu_0$ 的倍数。其总质量为无穷，故没有倍数能成为概率测度。
3. 在$0$处，@eq:cmc-invariant即$\lambda(0) = 0$，因为没有状态能到达$0$。在$k \ge 1$处，它即$\lambda(k) = \lambda(k - 1)$。因此$\lambda = 0$，这不是不变测度。
:::

::: answer chk:cmc-positive
1. 对于$p = 0.25$，$\pi(k) = (1 - r) r^k$中的$r = p/(1 - p) = \frac13$，所以$\pi(0) = \frac23$和$m_0 = 1/\pi(0) = 1.5$。这与@eq:cmc-reflected-m0一致：$(1 - p)/(1 - 2p) = 0.75/0.5$。
2. 这里$w_k = p^k / q^k$，且$\sum_k w_k < \infty$当且仅当$p < q$。
3. $\mathbb{P}_0(\tau_0^+ > 200) = u_{100} \le 1/\sqrt{201} \approx 0.0705$.
:::

::: answer chk:cmc-ergodic
1. 取$f = \mathbf{1}_{\{3, 4, \ldots\}}$。极限是$\pi(f) = \sum_{k \ge 3} \frac13 (\frac23)^k = (\frac23)^3 = \frac{8}{27}$。
2. 这条链是不可约的，且$\pi = (\frac12, \frac12)$。定理指出，处于状态$0$的时间占比趋于$\frac12$，这显然成立，因为路径交替进行。但$P^n(0, 0)$在偶数$n$时为$1$，在奇数$n$时为$0$，因此它不收敛。
3. $\pi(f) = \frac13 \sum_k (\frac43)^k = \infty$，因此 $f$ 不是 $\pi$-可积的，且该定理不适用于 $f$。它适用于每个 $M$ 的 $f \wedge M$，因此 $f$ 平均值的下限至少为 $\pi(f \wedge M)$，其趋于 $\infty$。平均值趋于 $\infty$。
:::

::: answer chk:cmc-convergence
1. $P^n(0, 1) - \pi(1) = -\lambda^n \pi(1)$，其中$\lambda = 1 - a - b \approx 0.3748$。界$\lambda^n \pi(1) < 10^{-3}$从$n = 6$起才成立。
2. 由@lem:cmc-product-chain可知，该乘积链是不可约的。正返性给出乘积链的平稳分布$\pi$和分布$\pi \otimes \pi$，因此乘积链是常返的，且耦合时间有限。
3. $4 \in C_2$且$0 \in C_0$，所以对每个$n$都有$P^{3n+1}(0, 4) = 0$。由$C_0$可知，链在时刻$3n + 2$处于$C_2$，而@eq:cmc-cyclic给出$P^{3n+2}(0, 4) \to 3 \pi(4) = 3 \cdot \frac{8}{42} = \frac47$。
:::

## 练习题

::: solution exr:cmc-rain-spells-law
1. 从第一个雨天开始，由马尔可夫性质，这个过程每天以概率$1 - b$持续。因此，长度$L$的分布满足：当$k \ge 1$时，$\mathbb{P}(L = k) = (1 - b)^{k-1} b = 2^{-k}$；并且$\mathbb{E}[L] = 1/b = 2$。该记录为$1.97$。
2. 长度服从参数为$a$的几何分布，均值为$1/a = 2148/269 \approx 7.985$。记录为$7.17$。记录只统计开始和结束都在冬季内的连雨期，而较长的连雨期更可能被冬季结束截断。因此，记录中的完整连雨期偏向较短的那些（@exr:cmc-winters-compute）。
3. $\mathbb{P}(L \ge 44) = (1 - a)^{43} \approx 0.0032$。在$241$个连雨期中，期望个数约为$0.76$，所以出现一个持续$44$天的连雨期并不奇怪。
:::

::: solution exr:cmc-walk-transient
从$0$到$0$一条长$2n$步的路径有$n$步上、 $n$步下，所以$P^{2n}(0, 0) = \binom{2n}{n} p^n q^n$，且$P^{2n+1}(0, 0) = 0$。由于$\binom{2n}{n} \le \sum_k \binom{2n}{k} = 4^n$，这至多为$(4pq)^n$。另外$4pq = 1 - (p - q)^2 < 1$，所以$\sum_n P^n(0, 0) \le \sum_n (4pq)^n < \infty$，由@thm:recurrence-criterion可知$0$是暂态的。该链不可约，所以每个状态都是暂态的。由@prop:cmc-srw-null证明中的级数，精确和为$\sum_n \binom{2n}{n} (pq)^n = (1 - 4pq)^{-1/2} = 1/\lvert p - q \rvert$。当$p = 0.6$时，该随机游走平均访问$0$$5$次，返回的概率为$1 - \frac15 = 0.8$。
:::

::: solution exr:cmc-two-step
在时刻$2n$由马尔可夫性质，$\mathbb{P}(X_{2n+2} = y \mid \mathcal{F}_{2n}) = P^2(X_{2n}, y)$。这在给定较小的$Y_0, \ldots, Y_n$的$\sigma$-代数时也成立，所以$Y$是以$P^2$为转移矩阵的马尔可夫链。由@eq:cmc-rain-chain，
$$ P^2(0, 1) = (1 - a) a + a (1 - b) = a (2 - a - b) \approx 0.1722 , \qquad P^2(1, 1) = b a + (1 - b)^2 \approx 0.3126 . $$
由$\pi P = \pi$得$\pi P^2 = \pi P = \pi$。链$Y$不可约，因为$P^2(0, 1) > 0$且$P^2(1, 0) > 0$，所以其平稳分布唯一。
:::

::: solution exr:cmc-finite-recurrent
1. 设$X_0 = x$。路径在有限集$S$上走无穷多步，所以存在某个状态$y$，使$\sum_n \mathbf{1}_{\{X_n = y\}} = \infty$以正概率成立。如果每个状态都是暂态的，那么由@prop:markov-returns-geometric和强马尔可夫性质，每个状态几乎必然只被访问有限次。所以存在常返状态。
2. 闭类$C$就是链限制在$C$上的状态空间，它是有限集上的链。由第1部分可知它有一个常返状态，再由@prop:markov-recurrence-class可知$C$中每个状态都是常返的。
3. 由@thm:stationary-exists-unique可知，$S$上的不可约链有平稳分布。由@thm:cmc-positive-recurrence可知，每个状态都是正常返的。
:::

::: solution exr:cmc-reflected-walk
1. 设$\xi_1, \xi_2, \ldots$为步长$\pm 1$，独立同分布，且满足$\mathbb{P}(\xi_k = 1) = p$。设$S_n = \xi_1 + \cdots + \xi_n$，并设$X_{n+1} = \max(X_n + \xi_{n+1}, 0)$，其中$X_0 = 0$。则$X$是反射随机游走。用归纳法可得$X_n \ge S_n$：若$X_n \ge S_n$，则$X_{n+1} \ge X_n + \xi_{n+1} \ge S_{n+1}$。由强大数定律，$S_n / n \to p - q > 0$，所以$X_n \to \infty$几乎必然成立，且$0$只被访问有限次。该随机游走是暂态的。
2. 设$x \ge 1$。则$g(x \pm 1) = g(x) \pm 1$；当$x \le -2$时，$g(x \pm 1) = g(x) \mp 1$。在两种情形下都有$g(S_{n+1}) = g(S_n) \pm 1$，各自概率为$\frac12$。在$x = 0$和$x = -1$处，$g(x) = 0$，且$g$的下一个值是$0$或$1$，各自概率为$\frac12$。这些概率只依赖于$g(S_n)$，且与$p = \frac12$时@eq:cmc-reflected-walk的概率相同。所以$g(S_n)$是反射随机游走。
3. 随机游走$S$无穷多次访问$0$（@thm:polya-recurrence），于是$g(S_n) = 0$。所以反射随机游走是常返的。计数测度$\lambda = 1$满足@eq:cmc-invariant：在$0$处它等于$\frac12 + \frac12 = 1$，在$y \ge 1$处它等于$\frac12 + \frac12 = 1$。由@thm:cmc-invariant-measure，$\mu_0 = \lambda$，所以$m_0 = \sum_y \mu_0(y) = \infty$，该游走是零常返的。
:::

::: solution exr:cmc-ehrenfest
1. 该链在$\{0, \ldots, N\}$上不可约，所以是正常返的（@exr:cmc-finite-recurrent），而@eq:cmc-kac给出$m_N = 2^N$和$m_{N/2} = 2^N / \binom{N}{N/2}$。
2. 对于$N = 10$，$m_{10} = 1024$且$m_5 = 1024/252 \approx 4.06$。模拟给出$1023.0$和$4.06$。
3. $2^{100}$秒约为$4 \cdot 10^{22}$年。一条链从所有球都在一个容器中的状态出发，终会回到那里，但所需时间远远超出我们能观测的范围。
:::

::: solution exr:cmc-dry-counter
1. 由于$X_0 = 1$，每个时刻都有一个不晚于该时刻的最后雨天，$Z_n$是$X_0, \ldots, X_n$的函数，且$Z_n = 0$当且仅当$X_n = 1$。所以当$X_{n+1} = 1$时$Z_{n+1} = 0$，否则$Z_{n+1} = Z_n + 1$。在已知过去的条件下，当$Z_n = 0$时$X_{n+1} = 1$的概率为$1 - b$，当$Z_n \ge 1$时为$a$。这就给出所述的矩阵。
2. 方程$\pi(k) = (1 - a) \pi(k - 1)$对$k \ge 2$和$\pi(1) = b \, \pi(0)$给出$\pi(k) = \pi(0) \, b (1 - a)^{k-1}$，对$k \ge 1$成立。在$0$处的方程于是为$\pi(0) = (1 - b) \pi(0) + a \sum_{k \ge 1} \pi(k) = (1 - b) \pi(0) + b \, \pi(0)$，它成立。总质量为$\pi(0) (1 + b/a) = 1$，所以$\pi(0) = a/(a + b) = 269/1343$，即雨天的平稳概率。
3. $\sum_k k \, \pi(k) = \pi(0) \, b \sum_{k \ge 1} k (1 - a)^{k-1} = \pi(0) \, b / a^2 \approx 6.39$天。
:::

::: solution exr:cmc-all-invariant
方程@eq:cmc-invariant对每个$y \in \mathbb{Z}$可写成$\lambda(y) = p \lambda(y - 1) + q \lambda(y + 1)$。这是二阶线性递推，所以它的解构成二维空间。方程$q t^2 - t + p = 0$的根是$1$和$p/q$，所以解为$\alpha + \beta (p/q)^y$。若$\alpha < 0$且$p < q$，则当$y \to \infty$时$(p/q)^y \to 0$，且当$y$较大时解为负；情形$p > q$与$y \to -\infty$同理。所以$\alpha \ge 0$，同样地$\beta \ge 0$。当$p = \frac12$时两根重合，解为$\alpha + \beta y$，唯一的非负解是常数$\alpha \ge 0$，正如@thm:cmc-invariant-measure对常返链所说的那样。
:::

::: solution exr:cmc-lazy
1. $x$的周期整除所有满足$P^n(x, x) > 0$的$n$，而$n = 1$是其中之一。由@prop:markov-period-class可知，所有状态的周期都是$1$。
2. 对$x \ne y$有$Q(x, y) \ge \frac12 P(x, y)$，所以$P$的每条路径都是$Q$的路径，且$Q$不可约。因$Q(x, x) \ge \frac12$，由第1部分可知$Q$是非周期的。最后$\pi Q = \frac12 \pi + \frac12 \pi P$，它等价于$\pi$当且仅当$\pi P = \pi$。
3. $Q$不可约且非周期，平稳分布为$\pi$，所以由@thm:cmc-positive-recurrence可知它是正常返的，而@thm:cmc-convergence给出$Q^n(x, y) \to \pi(y)$。
:::

::: solution exr:cmc-descent
1. 规则@eq:cmc-reflected-walk与$\mathbb{Z}$上的游走只在$0$处不同。在$\tau_0$之前游走不处于$0$，所以步长相同的两条游走在时刻$\tau_0$之前一致。
2. 设$S_n = k + \xi_1 + \cdots + \xi_n$，平均步长为$p - q < 0$，并设$T = \min\{n : S_n = 0\}$。在有界时刻$T \wedge n$应用 Wald 恒等式得$\mathbb{E}[S_{T \wedge n}] = k + (p - q) \, \mathbb{E}[T \wedge n]$。由于$S_{T \wedge n} \ge 0$，$\mathbb{E}[T \wedge n] \le k/(q - p)$，而由单调收敛定理得$\mathbb{E}[T] < \infty$。再在$T$应用 Wald 恒等式得$0 = k + (p - q) \mathbb{E}[T]$，所以$\mathbb{E}_k[\tau_0] = k/(q - p) = k/(1 - 2p)$。
3. 由$0$可知，该游走以概率$1 - p$停住，以概率$p$走到$1$。所以$m_0 = (1 - p) \cdot 1 + p \, (1 + \mathbb{E}_1[\tau_0])$，它等于@eq:cmc-reflected-m0。对于$p = 0.4$和$k = 40$，$40/(1 - 0.8) = 200$。
:::

::: solution exr:cmc-pairs
1. $Y$从$(x, y)$以概率$P(y, z)$转到$(y, z)$，该概率只依赖于$Y_k$。在$S_2$中从$(x, y)$到$(u, v)$：先取一条从$y$到$u$的$P$路径，再走从$u$到$v$的一步。所以$Y$不可约。又$\sum_x \pi(x) P(x, y) P(y, z) = \pi(y) P(y, z)$，所以$\pi_2$是平稳的。
2. 由@thm:cmc-positive-recurrence可知链$Y$是正常返的，而@thm:cmc-ergodic对$Y$及有界函数$g$给出极限$\pi_2(g)$，且该极限从$Y_0 = (X_0, X_1)$的每个初始分布出发都成立。
3. 取$g = \mathbf{1}_{\{(x, y)\}}$和$g = \mathbf{1}_{\{x\} \times S}$，再取$N_n(x, y)/n \to \pi(x) P(x, y)$和$N_n(x)/n \to \pi(x) > 0$，其比值趋于$P(x, y)$。估计值$a = 269/2148$是按记录算出的$N(0, 1)/N(0)$。若这些天构成链的一条长路径，那么当记录增长时，它将趋于真正的$P(0, 1)$。
4. $\pi_2(0, 0) = \pi(0) (1 - a) = \frac{1074}{1343} \cdot \frac{1879}{2148} \approx 0.6996$，而记录给出$1879/2678 \approx 0.7016$。这两个数在构造上很接近：$a$和$b$是对同一批配对数据拟合的，所以这种比较并不能检验模型。检验需要一个拟合无法固定的量，例如@exr:cmc-winters-compute中的游程长度。
:::

::: solution exr:cmc-birth-death-recurrence
1. $\varphi(k + 1) - \varphi(k) = \rho_k$ 和 $p_k \rho_k = q_k \rho_{k-1}$。所以 $P\varphi(k) - \varphi(k) = p_k \rho_k - q_k \rho_{k-1} = 0$。
2. 设 $T = \tau_0 \wedge \tau_n$。链几乎必然离开有限集 $\{1, \ldots, n - 1\}$，因为其每个状态都有正概率导致离开该集合，所以 $T < \infty$。由第1部分可知，$M_m = \varphi(X_{m \wedge T})$在$\mathbb{P}_k$下是有界的鞅，因此 $\mathbb{E}_k[M_m] = \varphi(k)$。设 $m \to \infty$：$\varphi(k) = \varphi(n) \, \mathbb{P}_k(\tau_n < \tau_0)$，因为 $\varphi(0) = 0$。
3. 链的移动至多为$1$，所以在$\mathbb{P}_1$下$\tau_n \ge n - 1$成立，且$\mathbb{P}_1(\tau_0 < \infty) = \lim_n \mathbb{P}_1(\tau_0 < \tau_n) = 1 - \lim_n 1/\varphi(n)$。这等于$1$，当且仅当$\varphi(n) = \sum_{j < n} \rho_j \to \infty$。最后$\mathbb{P}_0(\tau_0^+ < \infty) = 1 - p_0 + p_0 \, \mathbb{P}_1(\tau_0 < \infty)$，在相同条件下它等于$1$。
4. 对于反射路径，$\rho_j = (q/p)^j$，且$\sum_j \rho_j = \infty$当且仅当$p \le \frac12$。这与@sec:cmc-positive和@exr:cmc-reflected-walk一致。
:::

::: solution exr:cmc-product-walks
1. 这对位置从$(x, y)$移到$(x \pm 1, y \pm 1)$，由独立性可知，四种符号选择的概率各为$\frac14$。这只取决于当前的位置对。在时间$2n$，两条游走各自位于$0$，彼此独立，所以概率为$u_n^2$。
2. 由@eq:cmc-srw-tail、$u_n^2 \ge \frac{1}{4n}$和$\sum_n \frac{1}{4n} = \infty$可得。由@thm:recurrence-criterion可知，状态$(0, 0)$是常返的。
3. 现在在时间$2n$的返回概率是$u_n^3 \le (2n + 1)^{-3/2}$，且总和为有限值。所以$(0, 0, 0)$是瞬态的，其类也是瞬态的。
4. 每一步使$x + y$改变$-2$、$0$或$2$，因此$x + y$始终为偶数。步$(1, 1)$、步$(1, -1)$及其负步可到达每个满足$x + y$为偶数的点。$(0, 0)$所在的类是$\{(x, y) : x + y \text{ even}\}$，而$(1, 0)$所在的类是剩下的部分。
5. 设$C$为$(0, 0)$所在的类。由第4部分可知，在$C$上的位置对链是不可约的；由第2部分可知，它是常返的，因为$\sum_n u_n^2 = \infty$。$C$中的每一点在$(x \pm 1, y \pm 1)$中的$C$内有四个邻点，每个邻点以概率$\frac14$转移到该点。因此$C$上的计数测度是不变的。由@thm:cmc-invariant-measure可知，每个不变测度都是它的倍数，所以不变测度的总质量都不可能是$1$。该链没有平稳分布，由@thm:cmc-positive-recurrence可知它是零常返的。从$(0, 0)$出发的两个独立副本构成四条独立的简单随机游走。它们的乘积链在时间$2n$回到起点的概率为$u_n^4 \le (2n + 1)^{-2}$，且$\sum_n (2n + 1)^{-2} < \infty$。由@thm:recurrence-criterion可知，起点是瞬态的，因此乘积链中包含起点的类也是瞬态的。
:::

::: solution exr:cmc-ratio-limit
1. 设$W_j(y)$为游程$E_j$中访问$y$的次数。由@prop:cmc-excursions-iid可知，$W_j(y)$独立同分布，均值为$\mu_x(y) < \infty$，所以由强大数定律得$\frac1k \sum_{j \le k} W_j(y) \to \mu_x(y)$。对满足$\tau_x^{(k-1)} < n \le \tau_x^{(k)}$的情形，有$V_x(n) = k$，且
$$ \sum_{j < k} W_j(y) \le V_y(n) \le \sum_{j \le k} W_j(y) . $$
除以$k$，令$n \to \infty$，于是得$k \to \infty$。
2. 由@prop:cmc-transient-invariant后的正文可知，对每个$y$有$\mu_0(y) = 1$。该游走是零常返的，所以由@prop:cmc-null-fraction得$V_y(n)/n \to 0$。
3. 设 $M > 0$。由于 $\sum_y \mu_x(y) = m_x = \infty$，存在一个有限集合 $F$，满足 $\sum_{y \in F} \mu_x(y) > M$。由于 $n \ge \sum_{y \in F} V_y(n)$，
$$ \frac{V_x(n)}{n} \le \frac{V_x(n)}{\sum_{y \in F} V_y(n)} \to \frac{1}{\sum_{y \in F} \mu_x(y)} < \frac1M . $$
所以$V_x(n)/n$的上极限是$0$。
:::

::: solution exr:cmc-doeblin1938
有限集上耦合论证的一种形式如下。令$X$从$x$出发、$Y$从$\pi$出发，独立地运行链的两个副本，直到时刻$T$，此时代理首次在同一时刻处于同一状态。此后让它们一起移动。第二个副本保持分布$\mathbb{P}_\pi$，所以它在每个时刻的分布都是$\pi$，且两个副本在$T$之后一致。如@thm:cmc-convergence的证明中那样，$d_{TV}(P^n(x, \cdot), \pi) \le \mathbb{P}(T > n)$。取$P^m$的最小元素为$\delta$；由于集合有限，它为正。固定一个状态$z$。从每对状态$(u, v)$出发，两个独立副本在时刻$m$都位于$z$的概率至少为$\delta^2 = \varepsilon$，所以它们在$m$步内相遇的概率至少为这个值。由位置对在时刻$m, 2m, \ldots$的马尔可夫性，它们在$km$步内不相遇的概率至多为$(1 - \varepsilon)^k$。所以$\mathbb{P}(T > n) \le (1 - \varepsilon)^{\lfloor n/m \rfloor}$，且收敛是几何的。只有界$\delta > 0$需要有限状态空间。@thm:cmc-convergence的证明用乘积链的常返性代替它，这给出了有限的相遇时间，但没有给出速率。
:::

::: solution exr:cmc-kac1947
1. 设 $b_0 = 1$。由平稳性，$b_n = \mathbb{P}(X_1 \notin A, \ldots, X_n \notin A)$，和
$$ \mathbb{P}(X_0 \in A, \, X_1 \notin A, \ldots, X_n \notin A) = b_n - b_{n+1} \quad (n \ge 0) . $$
左边是$\mathbb{P}(X_0 \in A, \, r > n)$。对$n \ge 0$求和得$\mathbb{E}[r; X_0 \in A] = \sum_{n \ge 0} \mathbb{P}(X_0 \in A, \, r > n) = 1 - \lim_n b_n$。$b_n$的极限是没有任何$X_n$进入$A$的概率，由假设它等于$0$。所以$\mathbb{E}[r; X_0 \in A] = 1$，再除以$\mathbb{P}(X_0 \in A)$。此证明只用了平稳性，没有用马尔可夫性。
2. 设对所有$n$有$X_n = \xi$，其中$\mathbb{P}(\xi = 0) = \mathbb{P}(\xi = 1) = \frac12$。该序列是平稳的，且$\mathbb{P}(X_0 \in A) = \frac12$。在$X_0 = 1$的条件下，有$r = 1$，所以$\mathbb{E}[r \mid X_0 \in A] = 1 \ne 2$。满足$\xi = 0$的路径从不访问$A$，第1部分的求和给出$1 - \lim_n b_n = \frac12$。
3. 设$P$不可约且正常返，并从$\pi$出发。该序列是平稳的，由@prop:cmc-recurrent-closed可知几乎每条路径都访问$x$。在$X_0 = x$的条件下，该序列是从$x$出发的链，所以$\mathbb{E}[r \mid X_0 = x] = m_x$，第1部分给出$m_x = 1/\pi(x)$，即@eq:cmc-kac。对于有$N$个球的埃伦费斯特模型，$\pi(k) = \binom{N}{k} 2^{-N}$，所以回到$k$的平均返回时间为$2^N / \binom{N}{k}$。当$k$远离$N/2$且$N$很大时，这个值极大。当$k = N/2$时，其量级为$\sqrt{N}$：对$N = 10$，$2^{10}/\binom{10}{5} \approx 4.06$，由斯特林公式得$\sqrt{\pi N / 2} \approx 3.96$。
:::

::: solution exr:cmc-winters-compute
1. 全部干旱期的$1000$个均值，其平均值为$7.31$，标准差为$0.41$。
2. 占比为$0.383$的这组集合，其均值至多为$7.17$。该记录是模型的一个典型抽样。
3. 游程只有在起止都在一个约$90$天的冬季内时才计入。长度为$\ell$的游程约有$90 - \ell$个位置可放，所以长游程被截去的次数更多，完好的游程偏向较短的长度。同样的效应使完整湿期的均值为$1.98$，略小于$1/b = 2$。
:::

::: solution exr:cmc-lean-reversible
`Kernel.IsReversible.invariant`给出`κ.Invariant π`，其中说明了`π.bind κ = π`。复合核的不变性由此得证，依据`Kernel.Invariant.comp`。对于积分而言，`Measure.bind_apply`将`(π.bind κ) s`表示为`κ x s`关于`π`的积分。

```lean
import Mathlib.Probability.Kernel.Invariance
open MeasureTheory ProbabilityTheory

example {α : Type*} [MeasurableSpace α] (κ : Kernel α α) [IsMarkovKernel κ] (π : Measure α)
    (h : κ.IsReversible π) : (κ ∘ₖ κ).Invariant π := by
  have hi := h.invariant
  exact hi.comp hi

example {α : Type*} [MeasurableSpace α] (κ : Kernel α α) [IsMarkovKernel κ] (π : Measure α)
    (h : κ.IsReversible π) (s : Set α) (hs : MeasurableSet s) : ∫⁻ x, κ x s ∂π = π s := by
  rw [← Measure.bind_apply hs κ.aemeasurable, h.invariant.def]
```
:::

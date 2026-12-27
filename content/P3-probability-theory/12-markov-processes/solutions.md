---
title: 答案与解法
---

## 自我检测

::: answer chk:mkv-kernels
1. $Pf(x) = \frac{x^2}{4} + 1$，所以$P^2 f(x) = \frac14 \big(\frac{x^2}{4} + 1\big) + 1 = \frac{x^2}{16} + \frac54$。又有$P^2(x, \cdot) = \mathcal{N}(\frac{x}{4}, \frac54)$，其二阶矩为$\frac{x^2}{16} + \frac54$。
2. $(\pi P)(1) = \frac14 \cdot 0.5 + \frac12 \cdot 0.25 = \frac14$、$(\pi P)(2) = 0.5 \, (\frac14 + \frac12 + \frac14) = \frac12$和$(\pi P)(3) = \frac14$由对称性得来。
3. 每一个$\delta_{2x}$都是一个概率，而$x \mapsto \delta_{2x}(B) = \mathbf{1}_B(2x)$是可测的，因为$x \mapsto 2x$是可测的。该链是序列$X_n = 2^n X_0$，在开始之后不再包含随机性。
:::

::: answer chk:mkv-canonical
1. $\mathbb{P}(X_0 \in B_0, X_1 \in B_1, X_2 \in B_2) = \sum_{x_0 \in B_0} \sum_{x_1 \in B_1} \sum_{x_2 \in B_2} \mu(x_0) P(x_0, x_1) P(x_1, x_2)$.
2. $C = \{\omega : \omega_k \in B \text{ for some } k \ge 0\} = \bigcup_k \{X_k \in B\}$，因为 $X_k \circ \theta_5 = X_{k+5}$。
3. 每个$\nu_{n+1}$都给$S^{n+1}$赋予质量$1$，因此极限分布给每个集合$\{x_n \in S\}$赋予质量$1$。集合$S^{\mathbb{N}}$是这些集合的可数交集。
:::

::: answer chk:mkv-strong-markov
1. $\{\tau + 1 = n\} = \{\tau = n - 1\} \in \mathcal{F}_{n-1} \subseteq \mathcal{F}_n$，所以$\tau + 1$是停时。一般而言$\tau - 1$不是停时：因为$\{\tau - 1 = n\} = \{\tau = n + 1\}$需要知道$X_{n+1}$。对首次到达$3$而言，这是随机游走在时刻$n$位于$2$且下一步向上的事件。
2. 路径从$3$下方开始，每次移动$\pm 1$，因此首先由$2$向上一步到达$3$。在$\tau$之后，路径重新开始，其下一步向上发生的概率为$0.6$。
3. $\frac12 \big(\frac{i-1}{6} + \frac{i+1}{6}\big) = \frac{i}{6}$。步行几乎必然到达$\{0, 6\}$，因此由@prop:mkv-harmonic-hitting得到$\mathbb{P}_2(\text{reach } 6 \text{ before } 0) = \frac13$。
:::

::: answer chk:mkv-poisson
1. $\mathbb{P}(T_1 > t) = \mathbb{P}(G_1 > t) = e^{-\lambda t}$，以及$\mathbb{P}(N_t = 0) = e^{-\lambda t}$。它们一致，因为$\{T_1 > t\} = \{N_t = 0\}$。
2. $\mathbb{E}[N_t N_s] = \mathbb{E}[N_s^2] + \mathbb{E}[N_s] \, \mathbb{E}[N_t - N_s] = \lambda s + \lambda^2 s^2 + \lambda s \cdot \lambda (t - s) = \lambda s + \lambda^2 s t$.
3. 由@prop:mkv-order-statistics可知，给定$N_1 = 1$时，时间$T_1$在$[0, 1]$上服从均匀分布。给定$N_1 = 2$，$T_1$是两个独立均匀随机变量中的较小者，其分布满足$\mathbb{E}[T_1] = \int_0^1 (1 - u)^2 \, du = \frac13$。
:::

::: answer chk:mkv-poisson-operations
1. 根据@thm:mkv-thinning，长时间的通话构成速率为每小时$1$的泊松过程。两小时内没有通话的概率是$e^{-2} \approx 0.135$。
2. 由$r = \lambda_1 / (\lambda_1 + \lambda_2)$和$\mathbb{P}(N^1_1 = k \mid N_1 = 5) = \mathbb{P}(N^1_1 = k) \mathbb{P}(N^2_1 = 5 - k) / \mathbb{P}(N_1 = 5) = \binom{5}{k} r^k (1 - r)^{5-k}$可知，它是$\operatorname{Bin}(5, r)$。
3. 使用@prop:mkv-inspection的第1部分。以概率$e^{-\lambda t}$，年龄为$t$，此时$L_t > x$表示$R_t > x - t$。否则，年龄$a < t$的密度为$\lambda e^{-\lambda a}$。所以
$$ \mathbb{P}(L_t > x) = e^{-\lambda t} e^{-\lambda (x - t)} + \int_0^t \lambda e^{-\lambda a} e^{-\lambda (x - a)} \, da = (1 + \lambda t) e^{-\lambda x} . $$
当$x > t$时，这小于$(1 + \lambda x) e^{-\lambda x}$，因为年龄至多为$t$。
:::

::: answer chk:mkv-continuous-time
1. 出口速率是 $q = (3, 2, 3)$。跳跃矩阵的行是 $(0, \frac23, \frac13)$、$(\frac12, 0, \frac12)$ 和 $(\frac13, \frac23, 0)$。平均停留时间是 $\frac13$、$\frac12$ 和 $\frac13$。
2. $\mathbb{P}_1(X_t = 2) = \frac12 + e^{-4t} (0 - \frac12) = \frac12 - \frac12 e^{-4t}$。在$t = 0.5$时，这等于$\frac12 - \frac12 e^{-2} = 0.4323$。
3. 对于每一个$y$、$\sum_{x \ne y} \pi(x) q(x) \Pi(x, y) = \sum_{x \ne y} \pi(x) q(x, y) = \pi(y) q(y)$，根据$\pi Q = 0$的第$y$列。因此$\tilde\pi$对跳跃矩阵是平稳的。这里$\pi(x) q(x) = (\frac34, 1, \frac34)$和$\tilde\pi = (0.3, 0.4, 0.3)$，所以$0.4$个跳跃会形成$2$。每次形成$2$的访问平均持续$\frac12$，而其他情况为$\frac13$，因此较少的访问使其拥有半数的时间。
:::

::: answer chk:mkv-queue
1. $\sum_{k \ge 3} \frac13 (\frac23)^k = (\frac23)^3 = \frac{8}{27} \approx 0.296$.
2. $L = \rho / (1 - \rho)$和$W = 1 / (\mu - \lambda)$都趋于$\infty$。当$\rho = 0.9$时，$L = 9$；当$\rho = 0.99$时，$L = 99$。
3. 根据@prop:mkv-little，经过$W = L / \lambda = 10 / 40$小时，即$15$分钟。
:::

## 练习题

::: solution exr:mkv-ar1-square
1. 归纳法得到$P^n f(x) = a^{2n} x^2 + 1 + a^2 + \cdots + a^{2(n-1)}$，它对$a^2 \ne 1$是$a^{2n} x^2 + \frac{1 - a^{2n}}{1 - a^2}$，对$a^2 = 1$是$x^2 + n$。这是$P^n(x, \cdot) = \mathcal{N}(a^n x, \frac{1 - a^{2n}}{1 - a^2})$的平方均值加上其方差。
2. 由$\mathbb{E}[\varepsilon^2] = 1$、 $\mathbb{E}[\varepsilon^4] = 3$以及奇数阶矩$0$，可得$Pg(x) = \mathbb{E}[(ax + \varepsilon)^4] = a^4 x^4 + 6 a^2 x^2 + 3$。
:::

::: solution exr:mkv-no-arrival
1. $N_{s+t} - N_s \sim \operatorname{Poisson}(\lambda t)$，所以概率是 $e^{-\lambda t}$。
2. 令$u = \lambda t$，则$\mathbb{P}(N_t \ge 2) = 1 - e^{-u}(1 + u)$。这个关于$u$的函数在$0$处为$u = 0$，导数为$u e^{-u} \le u$，所以它至多为$u^2 / 2$。于是$\mathbb{P}(N_t \ge 2) / t \le \lambda^2 t / 2 \to 0$。
:::

::: solution exr:mkv-order-mean
由@prop:mkv-order-statistics可知，$T_k$是$n$个相互独立的$[0, t]$均匀分布点中第$k$小的点。这些点把$[0, t]$分成$n + 1$个间距$D_1, \ldots, D_{n+1}$，它们的和为$t$。在单纯形上，密度$n! / t^n$在间距的任意排列下保持不变；这种排列是$(D_1, \ldots, D_n)$的仿射变换，行列式为$\pm 1$，并把单纯形映到自身。所以这些间距同分布，每个的均值为$t / (n + 1)$，且$\mathbb{E}[T_k] = \mathbb{E}[D_1 + \cdots + D_k] = k t / (n + 1)$。
:::

::: solution exr:mkv-two-state-q
$$ Q = \begin{pmatrix} -\alpha & \alpha \\ \beta & -\beta \end{pmatrix} , \qquad \Pi = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} . $$
方程 $\pi Q = 0$写成 $\alpha \pi(0) = \beta \pi(1)$，所以 $\pi = \big(\frac{\beta}{\alpha + \beta}, \frac{\alpha}{\alpha + \beta}\big)$。
:::

::: solution exr:mkv-ar1-stationary
1. $P^n(x, \cdot)$的特征函数是$\exp\big(i s a^n x - \frac{s^2}{2} \frac{1 - a^{2n}}{1 - a^2}\big)$。对每个$s$，它趋于$\exp\big(-\frac{s^2}{2(1 - a^2)}\big)$，即$\pi$的特征函数。所以由@thm:chf-levy-continuity可得$P^n(x, \cdot) \Rightarrow \pi$。
2. 设$\nu$为平稳的，因此$\nu = \nu P^n$。对于有界连续函数$h$，有$\int h \, d\nu = \int P^n h(x) \, \nu(dx)$。由第1部分可知，对每个$x$，有$P^n h(x) \to \int h \, d\pi$，且$\lvert P^n h \rvert \le \sup \lvert h \rvert$。控制收敛定理给出，对所有有界连续函数$h$，有$\int h \, d\nu = \int h \, d\pi$，因此$\nu = \pi$。
3. 当$a = 1$时，$P^n(x, \cdot) = \mathcal{N}(x, n)$，且$P^n(x, [-K, K]) \le K / \sqrt{n}$，因为$\mathcal{N}(x, n)$的密度至多为$1 / (2 \sqrt{n})$。平稳分布$\nu$会对每个$n$满足$\nu([-K, K]) = \int P^n(x, [-K, K]) \, \nu(dx) \le K / \sqrt{n}$，所以$\nu([-K, K]) = 0$对每个$K$成立，从而$\nu(\mathbb{R}) = 0$。
:::

::: solution exr:mkv-superposition-race
设$S \sim \operatorname{Exp}(\lambda_2)$为$N^2$的首次到达时刻。它与$N^1$独立，且$K = N^1_S$。因此
$$ \mathbb{P}(K = k) = \int_0^\infty \lambda_2 e^{-\lambda_2 s} e^{-\lambda_1 s} \frac{(\lambda_1 s)^k}{k!} \, ds = \frac{\lambda_2 \lambda_1^k}{(\lambda_1 + \lambda_2)^{k+1}} = r^k (1 - r) , $$
由$\int_0^\infty s^k e^{-cs} \, ds = k! / c^{k+1}$可得。
:::

::: solution exr:mkv-two-state-exp
直接相乘得到$Q^2 = (\alpha + \beta) \begin{pmatrix} \alpha & -\alpha \\ -\beta & \beta \end{pmatrix} = -(\alpha + \beta) Q$。令$c = \alpha + \beta$，则对$k \ge 1$有$Q^k = (-c)^{k-1} Q$，所以
$$ e^{tQ} = I + \sum_{k \ge 1} \frac{t^k (-c)^{k-1}}{k!} Q = I + \frac{1 - e^{-ct}}{c} Q . $$
所以$P_{00}(t) = 1 - \alpha \frac{1 - e^{-ct}}{c} = \frac{\beta + \alpha e^{-(\alpha + \beta) t}}{\alpha + \beta}$，趋近于$\pi(0) = \beta / (\alpha + \beta)$。
:::

::: solution exr:mkv-mm1-line
等待的人数为$(Q - 1)^+$，所以$L_q = L - \mathbb{P}(Q \ge 1) = \frac{\rho}{1 - \rho} - \rho = \frac{\rho^2}{1 - \rho}$。在系统中的时间是等待时间加上平均$1 / \mu$的服务时间，所以$W_q = \frac{1}{\mu - \lambda} - \frac{1}{\mu} = \frac{\lambda}{\mu (\mu - \lambda)}$。于是$\lambda W_q = \frac{\lambda^2}{\mu (\mu - \lambda)} = \frac{\rho^2}{1 - \rho} = L_q$，这就是排队队伍的利特尔定律。当$\lambda = 2$、$\mu = 3$时，$L_q = \frac43$、$W_q = \frac23$。
:::

::: solution exr:mkv-expected-exit
设$H = H_A$。当$k < H$时，$(Pg - g)(X_k) = -1$，所以@prop:mkv-chain-martingale在$H$处停止所得的鞅是$g(X_{n \wedge H}) - g(i) + n \wedge H$。停止的鞅仍是鞅（@thm:mart-transform），所以$\mathbb{E}_i[n \wedge H] = g(i) - \mathbb{E}_i[g(X_{n \wedge H})] \le 2 \sup \lvert g \rvert$。由单调收敛定理，$\mathbb{E}_i[H] < \infty$，故几乎必然有$H < \infty$。于是$g(X_{n \wedge H}) \to g(X_H) = 0$有界成立，且$g(i) = \mathbb{E}_i[H]$。

方程为$0.4 \, g(i+1) + 0.6 \, g(i-1) - g(i) = -1$。特解是$5i$，因为$q - p = 0.2$；把$-1$换成$0$后，方程的解是$A + B \cdot 1.5^i$。由边界值可得
$$ g(i) = 5i - 30 \, \frac{1.5^i - 1}{1.5^6 - 1} = 5 \big(i - 6 f(i)\big) , $$
其中$f$是到达$6$的概率。所以$g(3) = 15 - 30 \cdot \frac{8}{35} = \frac{57}{7} \approx 8.14$。
:::

::: solution exr:mkv-inspection-limit
1. 由@prop:mkv-inspection的第3部分可知，只要$t \ge x$，就有$\mathbb{P}(L_t \le x) = \int_0^x \lambda^2 y e^{-\lambda y} \, dy$。因此分布函数在每个$x$处收敛，由@prop:wconv-cdf可得依分布收敛。
2. $\int_0^\infty y g(y) \, dy = 1 / \lambda$，且$x g(x) \lambda = \lambda^2 x e^{-\lambda x}$。在很长一段时间内，长度接近$x$的间隙所覆盖的时间比例，正比于其个数乘以$x$。远处的固定时刻落入这种间隙的概率正比于$x g(x)$。这就是覆盖固定时刻的间隙的尺寸偏倚。
:::

::: solution exr:mkv-restart-route
对于 $n \ge 0$ 让 $A_n = A \cap \{\tau = n, X_n = y\}$。由于 $A \in \mathcal{F}_\tau$，事件 $A \cap \{\tau = n\}$ 仅依赖于 $X_0, \ldots, X_n$，$A_n$ 也仅依赖于 $A_n \subseteq \{X_n = y\}$。如果 $\mathbb{P}(A_n) > 0$，P1，@prop:markov-restart 给出
$$ \mathbb{P}(A_n, X_{n+i} = z_i \text{ for } 1 \le i \le m) = \mathbb{P}(A_n) \, \mathbb{P}_y(X_i = z_i \text{ for } 1 \le i \le m) , $$
且若$\mathbb{P}(A_n) = 0$，两边都等于$0$。在$A_n$上，$X_{\tau + i} = X_{n+i}$。对$n$求和：事件$A_n$互不相交，其并集为$A \cap \{\tau < \infty, X_\tau = y\}$。这个论证只用到$\tau$是停时，因此也涵盖$H_B$。
:::

::: solution exr:mkv-grid-route
1. 区间$(t_{i-1}, t_i]$上的增量计数的是不相交时段内的成功次数，所以它们独立，分布为$\operatorname{Bin}(n_i, \lambda / m)$。这里$n_i$是$(t_{i-1}, t_i]$内的时段数，满足$\lvert n_i - m (t_i - t_{i-1}) \rvert \le 1$，所以$n_i \lambda / m \to \lambda (t_i - t_{i-1})$。由P1和@thm:poisson-limit可得联合概率函数每个因子的极限，极限是泊松分布的乘积。
2. 成功槽位编号之间的间隔$G^{(m)}_1, G^{(m)}_2, \ldots$相互独立，服从参数为$\lambda / m$的几何分布，且$\mathbb{P}(G^{(m)}_1 / m > x) = (1 - \lambda / m)^{\lfloor m x \rfloor} \to e^{-\lambda x}$。所以$G^{(m)}_1 / m \Rightarrow E$，其中$E \sim \operatorname{Exp}(\lambda)$（@prop:wconv-cdf），且特征函数收敛。对$s \in \mathbb{R}^K$，$\sum_j s_j G^{(m)}_j / m$的特征函数是各项特征函数之积，因此它趋于$\sum_j s_j E_j$的特征函数，其中$E_1, \ldots, E_K$个相互独立的$E$。由@thm:chf-levy-continuity和@thm:chf-cramer-wold可知，$(G^{(m)}_j / m)_{j \le K}$依分布收敛到$(E_j)_{j \le K}$。部分和是连续映射，所以由@thm:wconv-mapping即得结论。
3. 固定 $n_1, \ldots, n_k \ge 0$，令 $s_i = n_1 + \cdots + n_i$，并令 $K = s_k + 1$。增量等于 $n_1, \ldots, n_k$ 的事件是 $\{T_{s_i} \le t_i < T_{s_i + 1} \text{ for each } i\}$，其概率为 $T_0 = 0$，对 $N$ 成立，对 $N^{(m)}$ 同样成立。对边界位于集合 $\{T_j = t_i\}$ 的并集中的集合 $D$，该事件的概率为 $\{(T_1, \ldots, T_K) \in D\}$。这些集合的概率为 $0$，因为 $T_j$ 具有密度。由 @thm:wconv-portmanteau 及第2部分可知，$N^{(m)}$ 的概率趋于 $N$ 的概率。由第1部分可知，它也趋于泊松概率的乘积。这就证明了第2和第3部分。
:::

::: solution exr:mkv-colouring
固定 $0 = t_0 < \cdots < t_k$，令 $\Delta_j = t_j - t_{j-1}$，并令 $a_{jc} \ge 0$ 满足 $n_j = \sum_c a_{jc}$。已知在区间内的点数为 $n_j$ 的 $N$，则区间 $j$ 中各点的颜色构成独立颜色的块。因此，在 $j$ 上，这些颜色的计数服从多项分布。于是，区间 $j$ 中每种颜色 $c$ 的点数为 $a_{jc}$，对每个 $j$ 和 $c$ 的概率是
$$ \prod_{j=1}^{k} e^{-\lambda \Delta_j} \frac{(\lambda \Delta_j)^{n_j}}{n_j!} \cdot \frac{n_j!}{\prod_c a_{jc}!} \prod_c p_c^{a_{jc}} = \prod_{j=1}^{k} \prod_{c=1}^{m} e^{-p_c \lambda \Delta_j} \frac{(p_c \lambda \Delta_j)^{a_{jc}}}{a_{jc}!} , $$
由于$\sum_c p_c = 1$。所以$mk$的增量是独立的，并且服从泊松分布，其均值为$p_c \lambda \Delta_j$。每个颜色过程计数$N$中的部分点，因此满足@def:mkv-poisson-process的第一部分。$m$过程的有限维分布是乘积形式，因此这些过程是独立的。
:::

::: solution exr:mkv-finite-queue
1. 将 $\pi Q = 0$ 的列 $y \in C$ 相加：$\sum_{y \in C} \sum_x \pi(x) q(x, y) = 0$。对于 $x \in C$，各行之和为 $0$，因此 $\sum_{y \in C} q(x, y) = -\sum_{y \notin C} q(x, y)$。总和变为 $-\sum_{x \in C, y \notin C} \pi(x) q(x, y) + \sum_{x \notin C, y \in C} \pi(x) q(x, y) = 0$。对于生灭链及 $C = \{0, \ldots, k\}$，只有速率 $q(k, k+1) = \lambda_k$ 和 $q(k+1, k) = \mu_{k+1}$ 跨过截面，从而得到 @eq:mkv-detailed-balance。反过来是 @prop:mkv-birth-death-stationary 证明的最后一步。
2. 这里 $\lambda_k = \lambda$ 对应 $k < N$，$\lambda_N = 0$ 和 $\mu_k = \mu$。因此 $\pi_N(k) = \rho^k (1 - \rho) / (1 - \rho^{N+1})$ 对应 $\rho \ne 1$。当队列达到 $N$ 时，到达的顾客会被拒之门外。顾客以速率 $\lambda$ 到达，无论系统状态如何，所以在稳态下，一个到达的顾客发现 $N$ 的概率为 $\pi_N(N) = \rho^N (1 - \rho) / (1 - \rho^{N+1})$。对于 $\rho < 1$、$\pi_N(k) \to (1 - \rho) \rho^k$，服从 @thm:mkv-mm1 的分布。对于 $\lambda = \mu$，其分布是均匀分布在 $\{0, \ldots, N\}$ 上的。
:::

::: solution exr:mkv-erlang1909
爱尔朗假设各次呼叫相互独立，在时间上均匀分布，单位时间内的平均呼叫次数固定。他发现，固定长度区间内的呼叫次数服从泊松分布，其均值与区间长度成正比。用我们的语言说，这些呼叫构成泊松过程：由 @def:mkv-poisson-process 的第3部分，长度为 $t$ 的区间内的计数服从 $\operatorname{Poisson}(\lambda t)$；由第2部分，不相交区间内的计数相互独立。@thm:mkv-poisson-increments 表明，呼叫之间呈指数分布的间隔给出同一个模型。
:::

::: solution exr:mkv-kolmogorov1931
柯尔莫哥洛夫从转移概率 $P(s, x; t, A)$ 出发，它们对 $s < u < t$ 满足查普曼-柯尔莫哥洛夫方程。对于有限多个状态，他假设短时间内的转移概率有导数，即从一个状态到另一个状态的转移速率。在这些条件下，他推导出两组方程，一组关于较晚的时刻，一组关于较早的时刻。对不依赖于时间的速率，这两组方程就是 @prop:mkv-forward-backward 中的 $P'(t) = P(t) Q$ 和 $P'(t) = Q P(t)$。对于 $\mathbb{R}$ 中的状态，他假设小位移的前两阶矩随时间线性变化，从而得到了扩散方程。
:::

::: solution exr:mkv-gillespie-compute
1. 以种子 $s = 1, \ldots, 5$ 和 $T = 10^4$ 为例，分数分别为 $(0.2485, 0.4988, 0.2527)$、$(0.2487, 0.4998, 0.2515)$、$(0.2509, 0.4987, 0.2504)$、$(0.2486, 0.5011, 0.2503)$ 和 $(0.2541, 0.4936, 0.2523)$。最大误差是 $0.0064$。
2. 这些游走每单位时间分别跳跃 $2.5068$、$2.5099$、$2.5213$、$2.5342$ 和 $2.5402$ 次，而 $\sum_x \pi(x) q(x) = \frac34 + 1 + \frac34 = 2.5$。
3. 以种子 $1$ 而言，最大的误差是 $0.0391$、$0.0144$、$0.0027$ 和 $0.0018$，分别对应 $T = 10^2$、$10^3$、$10^4$ 和 $10^5$。它们大致按 $1 / \sqrt{T}$ 的速度下降，这正是中心极限定理对时间平均所预示的速率。
:::

::: solution exr:mkv-lean-poisson-sum
应用 Mathlib 定理，并代入 `HasLaw.measureReal_eq` 和 `poissonMeasure_real_singleton`，计算和在 $\{k\}$ 处的分布。

```lean
open MeasureTheory ProbabilityTheory Real
open scoped NNReal Nat

example {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω} {X Y : Ω → ℕ}
    (hXY : IndepFun X Y P) (hX : HasLaw X Po(2) P) (hY : HasLaw Y Po(3) P) (k : ℕ) :
    P.real {ω | X ω + Y ω = k} = exp (-5) * 5 ^ k / k ! := by
  have h := hXY.hasLaw_add_poissonMeasure hX hY
  have e := h.measureReal_eq (p := fun n => n = k) (measurableSet_singleton k)
  simp only [Pi.add_apply] at e
  rw [e, Set.ofPred_eq_eq_singleton, poissonMeasure_real_singleton]
  norm_num
```
:::

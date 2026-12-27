---
title: 答案与解法
---

## 自我检测

::: answer chk:bmc-opening
1. 它是$2^{-8} \approx 0.0039$。最大的步长$0.0179$大约是$4.6$倍，量级为$\sqrt{2 \ln 65536} \approx 4.7$。
2. 不。在一段上，步长两半的增量相等，因而并不独立。在网格时刻，拼接后的路径具有正确的联合分布。
3. 第一个事件是可数个事件$\{B_q = 0\}$的交。乘积σ-代数中的事件由可数多个时刻的取值决定（@thm:kext-countable-coordinates）。如果第二个事件也是这样的可数事件，那么在另一个时刻函数值发生变化的零函数也应属于它，但实际上并不属于。
:::

::: answer chk:bmc-modifications
1. 存在某个$t \in T$使得$X_t \ne Y_t$成立的集合是可数个零测集的并集，因此是一个零测集。
2. 它们有相同的有限维分布，因为$-Z$与$Z$同分布。$Y$不是$X$的修正，因为当$t \ne 0$时$\mathbb{P}(tZ = -tZ) = \mathbb{P}(Z = 0) = 0$。
3. 不。在时刻$\frac13$，两个过程以概率$\frac12$不同。
:::

::: answer chk:bmc-chentsov
1. 这里$\alpha = 6$，$\beta = 1$，所以阶为下面的$\frac16$。
2. $\gamma < \beta/\alpha$使第一步中的和有限，而这样的$\gamma > 0$只在$\beta > 0$时存在。
3. 在$s$这一侧，链条从$\frac{8}{64}$依次到$\frac{12}{64}$、$\frac{14}{64}$和$\frac{15}{64}$，在$4$、$5$和$6$三处各走一步。在$t$这一侧，它在第$4$层从$\frac{16}{64}$到$\frac{20}{64}$，在第$5$层停留，再在第$6$层走到$\frac{21}{64}$。
:::

::: answer chk:bmc-existence
1. 它是$15 \lvert t - s \rvert^3$。所以$\alpha = 6$，$\beta = 2$，阶为下面的$\frac13$。
2. 矩$2m$给出下面的阶$\frac12 - \frac1{2m}$。当$m > 10$时，这大于$0.45$，所以$22$阶矩就足够了。
3. 定理一次只处理一个有限的$\alpha$，而常数$(2m - 1)!!$无界增长。每个$m$都有自己的零测集，且这样的集合只有可数多个。
:::

::: answer chk:bmc-sharp
1. 每步至多为$L \, 2^{-3n/4}$。因此总和至多为$2^n L^2 2^{-3n/2} = L^2 2^{-n/2}$。
2. $[a, b]$上的连续可微函数是利普希茨的，因此它具有阶$1 > \frac12$。
3. 由独立性，所有$2^n$个界都成立的概率是乘积$q^{2^n}$。
:::

::: answer chk:bmc-wiener-series
1. 项$k$的上确界是$\sqrt2 \, \lvert \xi_k \rvert / (k \pi)$。由强大数定律，当$2^n \le k < 2^{n+1}$时，$\lvert \xi_k \rvert$的平均值几乎必然趋于$\mathbb{E} \lvert \xi_1 \rvert > 0$。所以这些上确界的分块和不趋于$0$，上确界级数发散。
2. 所有正弦项在$t = 1$处为零，因此对每个$n$，方差都是$1$。它来自$\xi_0 t$。
3. $\frac14 + 2 \sum_{k \text{ odd}} \frac{1}{k^2 \pi^2} = \frac12$，所以 $\sum_{k \text{ odd}} \frac{1}{k^2} = \frac{\pi^2}{8}$。
:::

::: answer chk:bmc-dimensions
1. 第一个是$\langle u, B_t \rangle$，其中$u$是单位向量，所以它的分布是$N(0, t)$。第二个服从分布$N(0, 5t)$。
2. 当$w(t) = t$时，每个最大值都是$n \ge 1$，所以$\rho = \sum_n 2^{-n} = 1$。当$w = \frac12$时，它是$\frac12$。
3. 是。由连续性，它是所有有理数$q \in [0, 1]$对应事件$\{w(q) \ge 0\}$的交。而且它对$\rho$是封闭的，因为$[0, 1]$上的一致极限保持该不等式。
:::

::: answer chk:bmc-fields
1. 矩$2m$给出指数$m$，而我们需要$m > 3$。所以$m = 4$，即八阶矩。
2. $\operatorname{Var} X_{(1/2, 1/2)} = \frac12 \cdot \frac12 = \frac14$。协方差是$\min(\frac12, 1) \cdot \min(1, \frac12) = \frac14$。
3. 坐标$s_i$和$t_i$相差至多$r < 2^{-m}$。两个距离这么近的数向下取整到$2^{-m}$的倍数后，要么得到同一个倍数，要么得到两个相邻的倍数。
:::

## 练习题

::: solution exr:bmc-moments
1. 设$\sigma^2 = \lvert t - s \rvert$，并设$m_k$为各阶矩。$u^4$在$e^{-\sigma^2 u^2 / 2}$中的系数是$\frac{\sigma^4}{8}$，它等于$\frac{i^4 m_4}{4!}$。所以$m_4 = 3 \sigma^4$。$u^6$的系数是$-\frac{\sigma^6}{48} = \frac{i^6 m_6}{6!}$，所以$m_6 = 15 \sigma^6$。
2. $\mathbb{E} \lvert Z \rvert^3 = \frac{2}{\sqrt{2\pi}} \int_0^\infty z^3 e^{-z^2/2} \, dz = \frac{4}{\sqrt{2\pi}} = 2 \sqrt{2/\pi}$，并且该增量依分布等于$\lvert t - s \rvert^{1/2} Z$。
3. $\mathbb{E} \lvert B_t - B_s \rvert^\alpha = c_\alpha \lvert t - s \rvert^{\alpha/2}$，其中$c_\alpha = \mathbb{E} \lvert Z \rvert^\alpha < \infty$。这是@eq:bmc-moment，其中$\beta = \frac\alpha2 - 1$，当$\alpha > 2$时为正。阶为下面的$\beta/\alpha = \frac12 - \frac1\alpha$。
:::

::: solution exr:bmc-rational-shift
1. $\mathbb{P}(B'_t \ne B_t) = \mathbb{P}(V \in t - \mathbb{Q}) = 0$，因为$t - \mathbb{Q}$是可数的，且$V$有密度。
2. 令$t \ge 0$。在$t$附近，有时$p_n \to t$，且$p_n - V$为有理数；有时$q_n \to t$，且$q_n - V$为无理数。于是$B'_{p_n} = B_{p_n} + 1 \to B_t + 1$，$B'_{q_n} = B_{q_n} \to B_t$。所以$B'$在$t$处没有极限。
:::

::: solution exr:bmc-planar-angle
1. $\operatorname{Cov}(W^1_s, W^1_t) = (\cos^2 \theta + \sin^2 \theta) \min(s, t) = \min(s, t)$，对$W^2$也一样。此外$\operatorname{Cov}(W^1_s, W^2_t) = (\cos \theta \sin \theta - \sin \theta \cos \theta) \min(s, t) = 0$。$W$在有限多个时刻的取值是高斯向量的线性函数，因此是高斯分布，并且像@prop:bmc-rotation的证明中那样，这两组变量相互独立。对几乎每个$\omega$，路径都是连续的。
2. $\operatorname{Cov}(W^1_s, B^1_t) = \cos \theta \, \min(s, t)$。所有这些变量联合高斯，因此它们独立当且仅当$\cos \theta = 0$。那么$W^1$是$-B^2$或$B^2$。
3. 由@ex:bmc-direction可知$1 - e^{-1/2} \approx 0.393$。
:::

::: solution exr:bmc-small-index
1. 矩$2m$的指数是$2mH = 0.2 m$。当$m \ge 6$时，它大于$1$，所以十二阶矩是第一个满足条件的。于是$\beta = 0.2$，$\alpha = 12$，阶为下面的$\frac1{60}$。
2. 我们需要$H - \frac1{2m} > 0.05$，也就是$m > 10$。所以第一个满足条件的是$22$阶矩。
3. 现在需要$0.2 m > 2$，所以$m = 11$，因此取$22$阶矩。于是$\beta = 0.2$，阶为下面的$\frac{0.2}{22} = \frac1{110}$。更高阶矩给出所有低于$0.1$的阶。
:::

::: solution exr:bmc-left-limits
1. 对$t > 0$和$0 < h < t$，$\mathbb{P}(N_t \ne N_{t-}) \le \mathbb{P}(N_t - N_{t-h} \ge 1) = 1 - e^{-h}$，$h \downarrow 0$得到$0$。在$t = 0$处两者相等。在每条路径上，第一次跳跃时刻是$t$，且$N_t \ne N_{t-}$。所以所有取值都一致的事件是空集。
2. 取一个概率为$1$的事件，在其上$X_0 = Y_0$，对所有非零有理数$q > 0$都有$X_q = Y_q$，且两条路径在$(0, \infty)$上左连续。对$t > 0$，取有理数$q_n \uparrow t$满足$0 < q_n < t$，再取极限。时刻$0$左侧没有别的时刻，所以那里我们直接利用$\mathbb{P}(X_0 = Y_0) = 1$。
:::

::: solution exr:bmc-scaling
1. $W_t = T^{-1/2} B_{Tt}$是一个布朗运动（@thm:brown-invariance）。取$s = T s'$和$t = T t'$，该商为$T^{1/2 - \gamma} \lvert W_{t'} - W_{s'} \rvert / \lvert t' - s' \rvert^\gamma$。由连续性，上确界可以只取有理数对$s', t'$，所以它的分布只依赖于有限维分布。因此$L_T$与$T^{1/2 - \gamma} L_1$同分布。
2. 如果$B$在$[0, \infty)$上具有阶$\gamma$，且常数为$c$，那么对所有$T$，都有$L_T \le c$。由于$L_1 \ge \lvert B_1 \rvert$，
$$ \mathbb{P}(L_T \le c) = \mathbb{P}(L_1 \le c \, T^{\gamma - 1/2}) \le \mathbb{P}(\lvert B_1 \rvert \le c \, T^{\gamma - 1/2}) \to 0 \quad (T \to \infty) . $$
所以对每个$c = 1, 2, \ldots$，该事件的概率都是$0$，它们的并集也是如此。
:::

::: solution exr:bmc-linear-image
1. $B$在不相交区间上的增量是相互独立的，且$A$作用于每一个区间上。$A(B_t - B_s)$的协方差矩阵为$(t - s) A A^{\mathsf T}$。若$A A^{\mathsf T}$是单位矩阵，则@prop:bmc-rotation的证明成立，因为该证明仅使用了$Q Q^{\mathsf T} = I$。反之，一个$k$维布朗运动在时间$1$处的协方差矩阵为$I$。因此条件是$A A^{\mathsf T} = I$：$A$的行是正交归一的。
2. 设 $d = 2$、$X = B^1$ 和 $Y = \rho B^1 + \sqrt{1 - \rho^2} \, B^2$。则 $Y = \langle u, B \rangle$ 对于单位向量 $u$成立，因此是布朗运动，且 $\operatorname{Cov}(X_s, Y_t) = \rho \min(s, t)$。
3. 设 $\lvert x \rvert = \lvert y \rvert$。存在一个正交 $Q$，满足 $Qx = y$。则对所有 $t$有 $\lvert x + B_t \rvert = \lvert Qx + Q B_t \rvert = \lvert y + Q B_t \rvert$，且 $QB$服从 $B$的分布。
:::

::: solution exr:bmc-path-functions
1. 若$\rho(v, w) < \varepsilon/2$与$\varepsilon < 1$相乘，和的首项得$\max_{[0, 1]} \lvert v - w \rvert < \varepsilon$。然后$\lvert m(v) - m(w) \rvert < \varepsilon$。
2. 设 $w(0) = 0 < a$。由介值定理可知，$T_a(w) \le t$成立当且仅当 $\max_{[0, t]} w \ge a$。这个最大值是集合 $[0, t]$中有理数点的上确界，因此它是 $\mathcal{C}$-可测的。对于第二个结论，设 $w(t) = a \min(t, 1)$ 和 $w_k = (1 - \frac1k) w$。则 $w_k \to w$ 一致收敛且 $T_a(w) = 1$，但对所有 $k$ 都有 $T_a(w_k) = \infty$。
3. $H_\gamma$ 是对所有 $s, t \in [0, 1]$，$L = 1, 2, \ldots$ 与 $w$ 在 $\lvert w(t) - w(s) \rvert \le L \lvert t - s \rvert^\gamma$ 上的集合的并集。每个集合都是闭集，因为极限保持每个不等式。所以 $H_\gamma \in \mathcal{C}$。由 @cor:bmc-holder、@prop:bmc-half 和 @prop:bmc-not-holder，$\mathbb{W}(H_\gamma)$ 在 $\gamma < \frac12$ 下等于 $1$，且在 $\gamma \ge \frac12$ 下等于 $0$。
:::

::: solution exr:bmc-sheet-boxes
1. $X_s$与$X_t$的协方差是$\int \mathbf{1}_{R_s} \mathbf{1}_{R_t}$。与$\Delta$中指标相同的组合是盒子$S = (x, x'] \times (y, y']$的指标。协方差是双线性的，因此对两个盒子成立$\operatorname{Cov}(\Delta, \Delta') = \int \mathbf{1}_S \mathbf{1}_{S'} = \lvert S \cap S' \rvert$。对于$S = S'$，这是面积。对于没有公共内部点的盒子，它是$0$。有限个$\Delta$联合服从均值为$0$的高斯分布，因此不相关的量是独立的（@prop:lind-uncorrelated-independent）。
2. 这两个过程都是均值为$0$的高斯过程，且路径连续。它们的协方差分别为$\min(u, v)^2$和$\min(u^2, v^2)$，两者相等。因此，有限维分布一致。
:::

::: solution exr:bmc-coefficients
1. 被积函数在$t$处连续，因此每个$\xi_k$都是其沿任意路径的黎曼和的极限。这些黎曼和与$B_1$关于$B$的取值是线性的。因此，对每个$n$，向量$(\xi_0, \ldots, \xi_n)$是中心高斯向量的极限，且本身为高斯分布。由菲比定理，结合$\operatorname{Cov}(B_s - s B_1, B_t - t B_1) = \min(s, t) - st$以及证明@lem:bmc-sine-covariance中的积分，
$$ \mathbb{E}[\xi_j \xi_k] = 2 j k \pi^2 \int_0^1 \sin(j \pi s) \, \frac{\sin(k \pi s)}{k^2 \pi^2} \, ds = \begin{cases} 1 & j = k , \\ 0 & j \ne k , \end{cases} \qquad j, k \ge 1 . $$
变量$B_1$的方差为$1$和$\operatorname{Cov}(B_1, B_t - t B_1) = t - t = 0$，因此$\mathbb{E}[\xi_0 \xi_k] = 0$。一个不相关的高斯向量具有独立的坐标。
2. 由@thm:bmc-wiener-series可知，该级数几乎处处一致收敛，收敛到$W$。则$f(t) = (B_t - t B_1) - (W_t - t \xi_0)$在$f(0) = f(1) = 0$处连续。一致收敛的级数可以逐项积分。因此$\int_0^1 (W_t - t \xi_0) \sin(k \pi t) \, dt = \frac{\sqrt2 \, \xi_k}{k \pi} \cdot \frac12 = \frac{\xi_k}{\sqrt2 \, k \pi}$，且这同样是$\int_0^1 (B_t - t B_1) \sin(k \pi t) \, dt$。由@lem:bmc-sine-complete得$f = 0$，且$B = W$因为$\xi_0 = B_1$。
:::

::: solution exr:bmc-holder-moments
1. 设 $K = \sup_n 2^{n\gamma} M_n$与 $N = 1$。上确界不超过和，因此 @eq:bmc-max-step给出
$$ \mathbb{E}[K^\alpha] \le \sum_{n \ge 0} 2^{n \alpha \gamma} \, \mathbb{E}[M_n^\alpha] \le C \sum_{n \ge 0} 2^{-n(\beta - \alpha\gamma)} = \frac{C}{1 - 2^{-(\beta - \alpha\gamma)}} . $$
由 @eq:bmc-chain、$\lvert X_t - X_s \rvert \le \frac{2^{1 + \gamma} K}{1 - 2^{-\gamma}} \lvert t - s \rvert^\gamma$ 对于 dyadic $s, t \in [0, 1]$ 有 $\lvert t - s \rvert < 1$。由连续性可知，它对 $\tilde X$ 以及所有 $s, t \in [0, 1]$ 几乎必然成立。因此 $L \le \frac{2^{1 + \gamma}}{1 - 2^{-\gamma}} K$ 几乎必然成立，且 $A = \big(\frac{2^{1+\gamma}}{1 - 2^{-\gamma}}\big)^\alpha \, \frac{1}{1 - 2^{-(\beta - \alpha\gamma)}}$ 成立。$L$ 是一个随机变量，因为由连续性可知它是有理数对上的上确界。
2. 选择 $m$与$2m \ge p$和$\gamma < \frac12 - \frac1{2m}$，并使用$\alpha = 2m$、$\beta = m - 1$。几乎每条$B$的路径都是连续的，因此$B$与$\tilde B$无法区分，且几乎必然具有相同的$L$。所以$\mathbb{E}[L^{2m}] < \infty$，且$\mathbb{E}[L^p] < \infty$。最后在$[0, 1]$上进行$\lvert B_t \rvert = \lvert B_t - B_0 \rvert \le L t^\gamma \le L$。
:::

::: solution exr:bmc-fbm-rough
1. 增量服从$h^H Z$，具有$Z \sim N(0, 1)$。因此概率为$\mathbb{P}(\lvert Z \rvert \le L h^{\gamma - H}) \le \frac{2}{\sqrt{2\pi}} L h^{\gamma - H} \to 0$。
2. 对于有理数 $a \ge 0$ 和 $\gamma' > H$，以及整数 $L, j \ge 1$，设 $E$ 为在所有 $h \in (0, \frac1j]$ 上满足 $\lvert X_{a+h} - X_a \rvert \le L h^{\gamma'}$ 的事件。由第1部分 $\mathbb{P}(E) = 0$，这样的事件有可数多个。假设一条路径在区间 $[a', b']$ 上具有顺序 $\gamma > H$，且满足 $a' < b'$。选取一个有理数 $a \in [a', b')$ 和一个有理数 $\gamma' \in (H, \gamma)$。对于 $h \le 1$，我们有 $h^\gamma \le h^{\gamma'}$，因此该路径位于其中一个事件 $E$ 中。对于 $H = \frac12$，这再次证明了 @prop:bmc-not-holder，无需二次变差，也无需独立增量。
3. $\mathbb{E}[Q_n] = 2^n \cdot 2^{-2nH} = 2^{n(1 - 2H)}$趋近于$\infty$当$H < \frac12$趋于无穷，是$1$当$H = \frac12$趋于无穷，且趋近于$0$当$H > \frac12$趋于无穷。因此对于$H > \frac12$，平方和无法表明路径是粗糙的。
:::

::: solution exr:bmc-series-speed
1. 设 $\gamma < \delta < \frac12$。在第2步中使用水平 $2^{-n\delta}$。由于 $\sigma \le 2^{-n/2}/2$，它至少为 $2 \cdot 2^{n(1/2 - \delta)}$ 个标准差，因此在水平 @eq:bmc-block-tail 上的概率至多为 $2^n (4^n + 1) \exp(-2 \cdot 2^{n(1 - 2\delta)})$。对 $n$ 的求和是有限的。由马尔可夫不等式 $\mathbb{P}(4^{-n} R_n \ge 2^{-n\delta}) \le \sqrt2 \cdot 2^{-n(1 - \delta)}$，该求和也是有限的。因此几乎必然地，对所有足够大的 $n$ 和所有 $m$ 属于块 $n$，有 $\lVert P_{n,m} \rVert \le 2 \cdot 2^{-n\delta}$。设 $2^n \le m < 2^{n+1}$。则
$$ \lVert B - S_m \rVert \le \lVert P_{n, 2^{n+1} - 1} \rVert + \lVert P_{n,m} \rVert + \sum_{j > n} \lVert P_{j, 2^{j+1} - 1} \rVert \le c \, 2^{-n\delta} \le c \, 2^\delta m^{-\delta} , $$
有一个仅依赖于$\delta$的常数$c$。当$m$足够大时，其值最多为$m^{-\gamma}$。
2. 变量$B_{1/2} - S_m(\frac12)$服从均值为$0$、方差的正态分布
$$ v_m = 2 \sum_{k > m, \, k \text{ odd}} \frac{1}{k^2 \pi^2} \ge \frac{1}{\pi^2} \int_{m+2}^\infty \frac{dx}{x^2} = \frac{1}{\pi^2 (m + 2)} , $$
因为第一个奇数$k > m$至多为$m + 2$和$\frac{2}{k^2} \ge \int_k^{k+2} x^{-2} \, dx$。所以事件$A_m = \{\lVert B - S_m \rVert \le m^{-\gamma}\}$具有$\mathbb{P}(A_m) \le \mathbb{P}(\lvert Z \rvert \le m^{-\gamma} v_m^{-1/2}) \to 0$，因为$\gamma > \frac12$。对所有足够大的$m$，事件$A_m$成立的概率至多为$\liminf_m \mathbb{P}(A_m) = 0$。
:::

::: solution exr:bmc-log-field
1. 我们有 $\varphi'(r) = -1 / \big(r (1 + \ln(\sqrt d / r))\big)$。函数 $r (1 + \ln(\sqrt d / r))$ 的导数是 $\ln(\sqrt d / r) \ge 0$，因此 $\lvert \varphi' \rvert$ 减小。在事件 $\lvert t - U \rvert \ge R - h \ge R/2$ 下，且两个半径之差最多为 $h$。由中值定理可知 $\lvert X_t - X_s \rvert \le h \lvert \varphi'(R/2) \rvert = 2h / \big(R (1 + \ln(2 \sqrt d / R))\big)$，其值最多不超过所声称的界限。
2. 两个半径都在$3h$之下，且最多为$\sqrt d$，因此它们最多为$r$。由于$\varphi$递减，两个值至少为$\varphi(r)$，至多为$\varphi(r')$。结合$y = \ln(\sqrt d / r) \ge 0$，
$$ \varphi(r') - \varphi(r) = \ln \frac{1 + y + \ln(r/r')}{1 + y} \le \ln\big(1 + \ln(r/r')\big) \le \ln(r/r') . $$
3. 设$\omega_d$为单位球的面积。$U$的密度至多为$1$。由$v = \ln(\sqrt d / R)$，第一部分得
$$ \begin{aligned} \mathbb{E}\big[\lvert X_t - X_s \rvert^d ; \lvert s - U \rvert \ge 2h\big] &\le (2h)^d \int_0^{\sqrt d} \frac{\omega_d R^{d-1} \, dR}{R^d (1 + \ln(\sqrt d / R))^d} \\ &= (2h)^d \omega_d \int_0^\infty \frac{dv}{(1 + v)^d} = \frac{\omega_d (2h)^d}{d - 1} . \end{aligned} $$
这是有限的，因为$d \ge 2$。由第2部分可知，另一部分至多等于两个半径上的$\omega_d \int_0^r \ln(r/R)^d R^{d-1} \, dR = \omega_d r^d \int_0^1 \ln(1/u)^d u^{d-1} \, du$与$r \le 3h$之和。因此，该上界成立，且为$\alpha = d$和$\beta = 0$。设$Y$是$X$的一个修改版本。几乎必然地，对所有具有有理坐标的$q$，有$Y_q = X_q$，而$U$不是其中之一。当$q \to U$沿这些点趋于时，$Y_q = \varphi(\lvert q - U \rvert) \to \infty$成立。所以$Y$在紧致立方体上无界，其路径不连续。
:::

::: solution exr:bmc-chentsov1956
1. 固定$\gamma \in (0, \beta/\alpha)$，设$L^n$为$X^n$在$[0, 1]$上的$\gamma$阶霍尔德常数的最小值。$X^n$的路径连续，因此由@exr:bmc-holder-moments得$\mathbb{E}[(L^n)^\alpha] \le AC$对所有$n$成立。由马尔可夫不等式，存在$R$，使$\mathbb{P}(L^n > R) \le \varepsilon/2$对所有$n$成立。$X^n_0$的分布列在$\mathbb{R}$上弱收敛，因此是紧的，于是可取$R$充分大，使$\mathbb{P}(\lvert X^n_0 \rvert > R) \le \varepsilon/2$对所有$n$成立。设$F$为所有满足$\lvert f(0) \rvert \le R$且$\lvert f(t) - f(s) \rvert \le R \lvert t - s \rvert^\gamma$对所有$s, t$成立的$f$组成的集合。它是闭集，被$2R$所界，且等度连续，因此由阿尔泽拉–阿斯科利定理（@thm:asc-arzela-ascoli）可知它是紧集。
2. 由第1部分可知，$P_n$的$X^n$定律是紧致的。因此，每一子列都有一个进一步的子列，以弱意义收敛于某个定律$\nu$（@thm:wconv-prokhorov）。在有限多个时间点上的取值函数在$C[0, 1]$上是连续的。所以由@thm:wconv-mapping可知，$\nu$具有$X$的有限维定律。这些定律通过@prop:bmc-borel-cylinder的证明，在$C[0, 1]$的博雷尔集上由坐标生成的集合上确定了一个概率分布。因此，对于每个这样的子列，$\nu$都是$X$的分布。若$\int f \, dP_n$在某个有界连续函数$f$下不收敛至$\int f \, d\nu$，则某些子列将远离极限，这与假设矛盾。
3. *有限维分布定律。* 设 $S_k = \zeta_1 + \cdots + \zeta_k$ 和 $0 \le t_1 < \cdots < t_l \le 1$。$X^n_t$ 与 $n^{-1/2} S_{\lfloor nt \rfloor}$ 相差至多 $n^{-1/2} \lvert \zeta_{\lfloor nt \rfloor + 1} \rvert$，该差值在概率上趋于 $0$。$S$ 在不相交区间上的增量相互独立。根据中心极限定理（@thm:chf-clt），在 $\lfloor n t_{i-1} \rfloor$ 到 $\lfloor n t_i \rfloor$ 之间的增量，在 $\sqrt n$ 上收敛于 $N(0, t_i - t_{i-1})$。因此，有限维分布收敛于 $B$ 的分布。
*矩。* 注意$\kappa \ge (\mathbb{E} \zeta_1^2)^2 = 1$。展开幂次，得$\mathbb{E}[S_k^4] = k \kappa + 3 k (k - 1) \le 3 \kappa k^2$。因此对于格点时刻，$\mathbb{E} \lvert X^n_t - X^n_s \rvert^4 \le 3 \kappa (t - s)^2$。对于同一格点格内的$s, t$，有$X^n_t - X^n_s = \sqrt n \, (t - s) \zeta_k$，四阶矩为$n^2 (t - s)^4 \kappa \le \kappa (t - s)^2$。对于一般的$s < t$，把$[s, t]$截取为该格点格内第一个和最后一个格点时刻之间的区间，并用$(x + y + z)^4 \le 27 (x^4 + y^4 + z^4)$。这给出$\mathbb{E} \lvert X^n_t - X^n_s \rvert^4 \le 81 \kappa (t - s)^2$。因此第 2 部分适用于$\alpha = 4$和$\beta = 1$。
:::

::: solution exr:bmc-paley1933
1. 设$n$足够大，使得$(m + 1)/n \le \delta$成立，且设$k = \lceil tn \rceil \le n$。时间$\frac kn, \ldots, \frac{k+m}{n}$位于$[t, t + \frac{m+1}{n}]$内。对于$i = 1, \ldots, m$，由通过$B_t$的三角不等式得$\lvert B_{(k+i)/n} - B_{(k+i-1)/n} \rvert \le 2L \big(\frac{m+1}{n}\big)^\gamma$。第一步从$\frac kn \in [0, 1]$开始。
2. 设事件$E_n$表示这样的索引$k \in \{0, \ldots, n\}$存在。对于固定的$k$，$m$步是相互独立的，且每一步的分布均为$n^{-1/2} Z$。因此，某一步出现$k$的概率为
$$ \mathbb{P}\big(\lvert Z \rvert \le 2L (m+1)^\gamma \, n^{1/2 - \gamma}\big)^m \le \big(c \, n^{1/2 - \gamma}\big)^m , \qquad c = \tfrac{4}{\sqrt{2\pi}} L (m+1)^\gamma . $$
因此 $\mathbb{P}(E_n) \le (n + 1) \, c^m \, n^{-m(\gamma - 1/2)} \to 0$，因为 $m(\gamma - \frac12) > 1$。
3. 修正 $L$ 和 $\delta$。如同第1部分所述的路径，对所有大的 $n$ 都位于 $E_n$ 内。事件“$E_n$ 对所有大的 $n$ 成立”发生的概率至多为 $\liminf_n \mathbb{P}(E_n) = 0$，因此这些路径构成一个零测集。取关于 $L = 1, 2, \ldots$、关于 $\delta = 1, \frac12, \frac13, \ldots$ 以及关于有理数 $\gamma > \frac12$ 的并集。一个阶为 $\gamma$ 的界可推出对每个更小阶的 $\lvert s - t \rvert \le 1$ 的界，因此所有实数 $\gamma > \frac12$ 均被覆盖。对 $t \in [j, j + 1]$，将该结果应用于布朗运动 $B_{j + u} - B_j$。若 $B$ 在 $t$ 处可导，则在 $t$ 附近存在某个 $L$ 使得 $\lvert B_s - B_t \rvert \le L \lvert s - t \rvert$ 成立。这种情况属于 $\gamma = 1$ 且满足 $m = 3$。
:::

::: solution exr:bmc-compute
1. 对于种子 $4$ 从 @alg:bmc-levy 出发的路径，程序找到：

| $\gamma$ | $n = 4$ | $n = 8$ | $n = 12$ | $n = 16$ | $n = 20$ |
| --- | --- | --- | --- | --- | --- |
| $0.3$ | $1.719$ | $1.719$ | $1.719$ | $1.719$ | $1.719$ |
| $0.4$ | $1.988$ | $1.996$ | $1.996$ | $1.996$ | $1.996$ |
| $0.5$ | $2.623$ | $3.026$ | $4.006$ | $4.337$ | $5.362$ |
| $0.6$ | $3.461$ | $4.921$ | $8.587$ | $13.148$ | $21.448$ |
| $0.7$ | $4.567$ | $8.568$ | $19.702$ | $39.858$ | $85.791$ |

种子$5$和$6$产生$n = 20$的值$1.554$、$2.050$、$4.984$、$19.936$、$79.743$，以及$1.600$、$2.263$、$5.039$、$18.949$、$75.796$。
2. 对于$\gamma = 0.3$和$0.4$，最大值在粗网格上达到，为$n \le 8$，后续网格不会改变它。对于$\gamma \ge \frac12$，其值会增大。在$n = 20$处有$\sqrt{40 \ln 2} \approx 5.27$，而$\gamma = 0.5$、$0.6$和$0.7$的比较值分别为$5.27$、$21.1$和$84.2$。模拟值与这些值相差在$11$%以内。对于$\gamma = \frac12$，其增长量约为$\sqrt n$，在这样的表格中难以观察到。
:::

::: solution exr:bmc-lean
Mathlib 中的定理仅要求 $s \le t$具有协方差，其中最小值为 $s$。第二个陈述是库中的一个引理。在那儿，`nndist s t`是距离 $\lvert s - t \rvert$，作为 `ℝ≥0`中的一个元素，而 `gaussianReal`需要这种类型来定义方差。

```lean
import Mathlib.Probability.BrownianMotion.Basic
open MeasureTheory ProbabilityTheory
open scoped NNReal

variable {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω}

example (X : ℝ≥0 → Ω → ℝ) (hX : IsGaussianProcess X P)
    (hmean : ∀ t, ∫ ω, X t ω ∂P = 0) (hcov : ∀ s t, cov[X s, X t; P] = min s t) :
    IsPreBrownianReal X P := by
  refine hX.isPreBrownianReal_of_covariance hmean fun s t hst => ?_
  rw [hcov, min_eq_left (by exact_mod_cast hst)]

example (X : ℝ≥0 → Ω → ℝ) (hX : IsPreBrownianReal X P) (s t : ℝ≥0) :
    HasLaw (X s - X t) (gaussianReal 0 (nndist s t)) P :=
  hX.hasLaw_sub s t
```
:::

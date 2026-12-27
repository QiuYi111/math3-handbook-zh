---
title: 答案与解法
---

## 自我检测

::: answer chk:gpr-opening
1. 方差是$1$和$\operatorname{Cov}(X_0, X_1) = 1$。所以$\operatorname{Var}(X_0 - X_1) = 0$，同样地$\operatorname{Var}(X_1 - X_2) = 0$。然后$\operatorname{Var}(X_0 - X_2) = 0$，但$\operatorname{Cov}(X_0, X_2) = 0$给出方差$2$。
2. 该模型被选中是为了符合这些数据。它在已见过的值上的误差，并不能说明它在新值上的误差。
:::

::: answer chk:gpr-covariance
1. 不。所有 $t$ 的方差 $K(t, t) = 0$ 将导致所有协方差为 $0$。
2. 对于正时间的集合。时间$0$会带来一行零。关于正时间，见@exr:gpr-min。
3. 对所有$t$，$X_t = Z$，其中有一个变量$Z$，方差为$1$。
:::

::: answer chk:gpr-stationary
1. 不，因为$\operatorname{Var} B_t = t$。
2. 对所有$h$，$r(h) = 3$，所以$\operatorname{Var}(X_t - X_0) = 0$。对每个$t$，几乎必然有$X_t = X_0$，且方差为$3$。
3. 是的：$r(t - s) = \int \mathbf{1}_{[s, s+1]}(u) \mathbf{1}_{[t, t+1]}(u) \, du$，且$\sum a_i a_j r(t_i - t_j)$是一个平方函数的积分。对$x \ne 0$，密度为$f(x) = \frac1\pi \int_0^1 (1 - t) \cos(tx) \, dt = \frac{1 - \cos x}{\pi x^2}$，且$f(0) = \frac{1}{2\pi}$。
:::

::: answer chk:gpr-ou
1. $e^{-\lambda} = \frac12$，所以 $\lambda = \ln 2$。由马尔可夫性质可知，值 $X_0 = 5$ 并不重要：分布是 $\mathcal{N}(\frac12, \frac34)$。
2. 这是一个协方差，由@ex:gpr-four-covariances和@prop:gpr-closure的第一部分得出。它不是$\sigma^2 e^{-\lambda |h|}$的形式，因为$r(2) > r(1)^2$由平方的严格凸性可知，而$r(0) = 1$。由于$r$是连续的，该过程在概率意义下是连续的，因此由@prop:gpr-doob可知它不是马尔可夫过程。
:::

::: answer chk:gpr-bridge
1. $X_{1/2} + \frac32$定律，即为$\mathcal{N}(\frac32, \frac14)$。
2. 是的，它的协方差是$\min(1 - s, 1 - t) - (1 - s)(1 - t) = s + t - \max(s, t) - st = \min(s, t) - st$，路径保持连续。
3. 不，因为没有$H$：方差$t^{2H}$依赖于$t$。固定长度区间上的增量是平稳的。
:::

::: answer chk:gpr-karhunen
1. 一项：$\lambda_1 = 1$ 和 $e_1 = 1$。
2. 路径的连续性。它使得每个积分有限，而积分是黎曼和的极限，因此是可测的。
3. 函数$t, \sin(\pi t), \sin(2 \pi t), \ldots$在$L^2$中不正交。因此@eq:gpr-wiener-series是具有独立系数的级数，但不是$\min(s, t)$的特征函数的展开式。
:::

::: answer chk:gpr-regression
1. $A$有两行相等，因此是奇异的。这两个值几乎必然相等。如果数据相等，则去掉一行。如果不相等，说明无噪声的模型是错误的。
2. $k(100)$近似于$0$，因此均值是$0$，标准差是$1$。
3. $\hat K$只依赖于时间。异常值会体现在似然中，也会体现在由其他值预测$y_i$时的误差中。
:::

## 练习题

::: solution exr:gpr-min
1. 我们有$\min(t_i, t_j) = \sum_{k \le \min(i, j)} (t_k - t_{k-1})$。交换求和次序：区间$k$以因子$\sum_{i, j \ge k} a_i a_j = (a_k + \cdots + a_n)^2$出现。每一项都是$\ge 0$。时间$0$会带来一行一列零，且相同的时间可以合并，因此$\min(s, t)$是协方差函数。如果这个和等于$0$，那么所有$a_k + \cdots + a_n$都等于$0$，所以$a_n = 0$，进而$a_{n-1} = 0$，依此类推。
2. 由第1部分可知，$M = U D U^{\mathsf T}$中$D$为对角矩阵，对角线元素为$t_k - t_{k-1}$，而$U$为下三角矩阵，所有位于对角线及以下的元素均为$1$。因此，$\det M = \prod_k (t_k - t_{k-1})$。
3. 不对。$0$处的方差为$0$，但$0$与$1$处值的协方差为$1$。
:::

::: solution exr:gpr-bridge-numbers
1. 方差是 $t - 2t \cdot t + t^2 = t(1 - t)$。在 $\frac14, \frac34$ 处的协方差是 $\frac14 - \frac{3}{16} = \frac{1}{16}$，且两个方差都是 $\frac{3}{16}$。相关系数是 $\frac13$。
2. $X_{1/2}$的标准差为$\frac12$，因此概率是$\mathbb{P}(|Z| > 2) \approx 0.0455$。对于$B_{1/2}$，其值为$\mathbb{P}(|Z| > \sqrt2) \approx 0.157$。在结尾处的条件下，$\frac12$处的方差被减半。
:::

::: solution exr:gpr-cosine
1. $X_t = A \cos t + B \sin t$ 与独立的标准正态分布的 $A$ 和 $B$。其协方差是 $\cos s \cos t + \sin s \sin t = \cos(t - s)$。
2. 设 $D = X_t - X_0 \cos t - X_{\pi/2} \sin t$。这里 $\operatorname{Cov}(X_0, X_{\pi/2}) = 0$，$\operatorname{Cov}(X_t, X_0) = \cos t$ 和 $\operatorname{Cov}(X_t, X_{\pi/2}) = \sin t$。所以 $\operatorname{Var} D = 1 + \cos^2 t + \sin^2 t - 2 \cos^2 t - 2 \sin^2 t = 0$。
3. $t$的最大值是$\sqrt{A^2 + B^2}$，$A^2 + B^2$呈指数分布，其均值为$2$。概率为$e^{-x^2/2}$。
:::

::: solution exr:gpr-closure
1. 这是@prop:gpr-closure的第4部分，附带$f(t) = K(t, t)^{-1/2}$。
2. 幂$K^n$是协方差函数（第2部分），$K^0 = 1$也是协方差函数。因此$\sum_{n \ge 0} K^n$与$\sum_{n \ge 1} K^n/n$的部分和也是协方差函数。当$|K| < 1$时，它们在每一点都收敛到这两个函数，因此第3部分适用。
3. 取时间$0, u, 2u$和$a_1 = a_2 = a_3 = 1$。由@eq:gpr-psd给出的和为$3 + 4e^{-u} + 2 e^{-2u} - \frac92$，当$u$足够大时它是负的。
:::

::: solution exr:gpr-stationary
1. 对每个$h$，变量$U + h$模$2\pi$在$[0, 2\pi)$上均匀分布，因此$(X_{t_i + h})_i$与$(X_{t_i})_i$同分布。均值为$0$，且$\mathbb{E}[X_s X_t] = \mathbb{E}[\cos(s - t) + \cos(s + t + 2U)] = \cos(s - t)$。变量$X_0$以$\sqrt2$为界，方差为$1$，因此它不是正态的。
2. $(X_{t_1 + h}, \ldots, X_{t_n + h})$ 是移位序列 $(\xi_{n + h})$ 的相同函数，具有相同的规律。$r(0) = 1 + c^2$、$r(\pm 1) = c$ 和 $r(h) = 0$ 对应于 $|h| \ge 2$。
3. 在第二部分中，比值是$c/(1 + c^2)$。由于$1 + c^2 \ge 2|c|$，它恰好取值于$[-\frac12, \frac12]$。一般地，设$a_1, \ldots, a_n = \pm 1$在$r(1) < 0$时符号相同，在$r(1) > 0$时交替变化。则@eq:gpr-psd对每个$n$给出$n \, r(0) - 2(n - 1) |r(1)| \ge 0$，因此$|r(1)| \le \frac12 r(0)$。两个集合相等。
:::

::: solution exr:gpr-ou-inverse
有限个$W$的取值是高斯向量的线性像，所以$W$是中心化的高斯过程。对$0 < s \le t$，其协方差为$\sqrt{st} \, e^{-(\ln t - \ln s)/2} = \sqrt{st} \sqrt{s/t} = s$。由$W_0 = 0$可知，对所有$s, t \ge 0$，它等于$\min(s, t)$。其样本轨道在$(0, \infty)$上几乎必然连续。设$B$为布朗运动。对有理数$q \ge 0$，可数族$(W_q)$和$(B_q)$具有相同的分布（@prop:kext-fdd-determine）。事件“沿有理数$q \to 0$时$x_q \to 0$”是可测的，并且对$B$，其概率为$1$，因此对$W$也成立。由在$(0, \infty)$上的连续性，当$t \to 0$取遍所有实数时，有$W_t \to 0$。
:::

::: solution exr:gpr-bridge-time
$Y$是一个中心高斯过程。对于$s \le t < 1$，我们有$\frac{s}{1-s} \le \frac{t}{1-t}$，因此协方差为$(1 - s)(1 - t) \frac{s}{1 - s} = s - st$。对于$t = 1$，两边都是$0$。路径在$[0, 1)$上连续，而$B$的路径也在该处连续。由$u = t/(1-t)$可得$1 - t = 1/(1 + u)$和$Y_t = B_u/(1 + u) \to 0$均为$t \to 1$，几乎必然成立，依据@prop:brown-lln。

对于连续路径，左边的事件由可数个有理数$t$给出，因此对所有桥路径而言概率相同，我们可以取$X = Y$。将$Y_t \le a(1 - t) + bt$除以$1 - t$，得到$B_u \le a + bu$，且$u$随着$t$遍历$[0, 1)$而遍历$[0, \infty)$。在$t = 1$处，条件为$0 \le b$。
:::

::: solution exr:gpr-eigenvalues
对于连续的$f$，有$u(s) = \int_0^1 \min(s, t) f(t) \, dt = \int_0^s t f(t) \, dt + s \int_s^1 f(t) \, dt$。则$u'(s) = \int_s^1 f(t) \, dt$和$u'' = -f$成立，且$u(0) = 0$和$u'(1) = 0$成立。若$u = \lambda f$满足$\lambda > 0$，则$\lambda f'' = -f$、$f(0) = 0$和$f'(1) = 0$成立。因此$f$是$\sin(\omega t)$的倍数，且具有$\omega > 0$、$\lambda = 1/\omega^2$和$\cos \omega = 0$，即$\omega = (k - \frac12)\pi$。反之，对于这样的$f$，函数$u$和$f/\omega^2$具有相同的二阶导数和相同的边界条件，因此它们相等。如同@ex:gpr-bridge-expansion所示，@prop:gpr-mercer的列表包含这些内容。此外$\int_0^1 \sin^2(\omega t) \, dt = \frac12 - \frac{\sin 2\omega}{4 \omega} = \frac12$，从而得到因子$\sqrt2$。方程@eq:gpr-trace为$\frac12 = \sum_k \frac{4}{(2k-1)^2 \pi^2}$，或$\sum_k \frac{1}{(2k-1)^2} = \frac{\pi^2}{8}$。
:::

::: solution exr:gpr-hurst
1. $K_1(s, t) = \frac12 (s^2 + t^2 - (s - t)^2) = st$。过程$X_t = tZ$具有这个协方差。它的路径是带有随机斜率的直线。
2. 协方差为$K_H$的过程会有$\operatorname{Var}(X_2 - 2 X_1) = 2^{2H} - 4 \cdot \frac12 (2^{2H} + 1 - 1) + 4 = 4 - 2^{2H}$。当$H > 1$时，这个值为负。
3. 在 $0$ 附近，函数 $(1 - \cos x)|x|^{-1-2H}$ 的行为像 $\frac12 |x|^{1 - 2H}$；当 $H \ge 1$ 时，它不可积。所以 $C_H = \infty$。
:::

::: solution exr:gpr-existence
1. 设 $K_n$ 是前 $n$ 个时刻的矩阵，并假设 $K_n = L_n L_n^{\mathsf T}$，其中 $L_n$ 为下三角。令 $c = (K(t_i, t_{n+1}))_{i \le n}$ 与 $\kappa = K(t_{n+1}, t_{n+1})$。若 $K_n a = 0$，则向量 $(xa, 1)$ 对应的 @eq:gpr-psd 对所有实数 $x$ 等于 $2x \langle a, c \rangle + \kappa \ge 0$，故 $\langle a, c \rangle = 0$。于是 $c$ 与对称矩阵 $K_n$ 的核正交，且对某个 $b$ 有 $c = K_n b$。新的一行是 $(l, d)$，其中 $l = L_n^{\mathsf T} b$。它满足 $L_n l = K_n b = c$ 与 $|l|^2 = \langle b, K_n b \rangle = \langle b, c \rangle$。由 @eq:gpr-psd（取 $(-b, 1)$）得 $\kappa - \langle b, c \rangle \ge 0$，并取 $d = \sqrt{\kappa - |l|^2}$。起点为 $L_{11} = \sqrt{K(t_1, t_1)}$。过程 $X_{t_n} = \sum_{j \le n} L_{nj} Z_j$ 是高斯过程，协方差为 $K$。
2. 对于有理数$q, q' \to t$，我们有$\mathbb{E}[(X_q - X_{q'})^2] = K(q, q) - 2 K(q, q') + K(q', q') \to 0$。因此$X_q$在均方意义下有极限$X_t$；对有理数$t$，这个极限几乎必然是原来的$X_t$。值是$X_t$的线性组合是中心正态变量或零的均方极限，所以它们是正态的或为常数。由$K$的连续性，极限的协方差为$K$。
:::

::: solution exr:gpr-herglotz
如果$r$具有积分形式，那么$\sum a_j a_k r(j - k) = \int |\sum a_j e^{ijx}|^2 \mu_s(dx) \ge 0$，其中$\mu_s(A) = \frac12(\mu(A) + \mu(-A))$是$\mu$的对称形式，两者的余弦积分相同。因为$r$是偶函数，@thm:gpr-existence给出了这个过程。

反过来，设$r$是这样一个协方差。如果$r(0) = 0$，那么$r = 0$，且$\mu = 0$具有积分形式。现在设$r(0) > 0$。如同@thm:gpr-spectral的证明，对复数$z_j$有$\sum r(j - k) z_j \overline{z_k} \ge 0$，而$z_j = e^{-ijx}$给出$f_N \ge 0$。在配对$(j, k)$中，有$N - |n|$个满足$j - k = n$，所以
$$ \int_{-\pi}^{\pi} e^{inx} f_N(x) \, dx = \Big( 1 - \frac{|n|}{N} \Big) r(n) \qquad (|n| < N) . $$
当$n = 0$时，积分是$r(0)$。所以$f_N(x) \, dx / r(0)$是紧集$[-\pi, \pi]$上的概率分布，并且是紧的。由@thm:wconv-prokhorov，一个子列弱收敛到分布$\nu$。函数$e^{inx}$有界且连续，所以$\int e^{inx} \nu(dx) = r(n)/r(0)$。取$\mu = r(0) \nu$时的实部就是所证的结论。
:::

::: solution exr:gpr-markov
1. 设方程成立，并设$t < u$。令$W = X_u - \frac{K(t, u)}{K(t, t)} X_t$。对$s \le t$，有$\operatorname{Cov}(W, X_s) = K(s, u) - K(t, u) K(s, t)/K(t, t) = 0$。如同@prop:gpr-ou-time-change的证明，$W$与$\mathcal{F}_t$无关，并且在给定$\mathcal{F}_t$时，$X_u$的条件分布只依赖$X_t$。反过来，若$X$是马尔可夫过程，则$\mathbb{E}[X_u \mid \mathcal{F}_t] = \mathbb{E}[X_u \mid X_t] = \frac{K(t, u)}{K(t, t)} X_t$。两边同乘$X_s$，再取期望。
2. 对布朗运动，两边都是$st$。对桥，两边都是$s(1 - u) t (1 - t)$。对连续的平稳协方差，方程是$r(a + b) r(0) = r(a) r(b)$，@prop:gpr-doob的证明最后一步解出了它。
3. 设$a = 2H$。则$K(1, 3) = \frac12(1 + 3^a - 2^a)$，$K(2, 2) = 2^a$，$K(1, 2) = \frac12 2^a$，且$K(2, 3) = \frac12(2^a + 3^a - 1)$。方程变为$g(a) = 3^a - 3 \cdot 2^a + 3 = 0$。它对于$a = 1$和$a = 2$成立。导数$g'(a) = 2^a \big( (\frac32)^a \ln 3 - 3 \ln 2 \big)$只有一个零点，所以$g$至多有两个零点。在$0 < a < 2$中，唯一的零点是$a = 1$，它给出$H = \frac12$。在该点，过程由第2部分可知是马尔可夫的。
:::

::: solution exr:gpr-posterior
1. 设$Aa = 0$。则$\operatorname{Var}(\sum_i a_i X_{t_i}) = \langle a, Aa \rangle = 0$，所以$\langle a, k(s) \rangle = \operatorname{Cov}(X_s, \sum_i a_i X_{t_i}) = 0$。因此$k(s)$与对称矩阵$A$的核正交，并且位于它的值域中。
2. 两个解相差某个$a$，它满足$Aa = 0$，且$\langle a, Y - m_n \rangle$的均值为$0$、方差为$0$。令$R_s = X_s - \hat m(s)$。$R_s$与$Y$的协方差为$k(s) - A w(s) = 0$。定理证明的其余部分不变：$R$与$Y$独立，且$\operatorname{Cov}(R_s, R_t) = \operatorname{Cov}(R_s, X_t) = K(s, t) - \langle w(s), k(t) \rangle$。
3. 这里$k(s) = (\cos s, \sin s, -\cos s)$，而$A$的第三行是第一行的相反数。一个解是$w(s) = (\cos s, \sin s, 0)$。所以有$\hat m(s) = X_0 \cos s + X_{\pi/2} \sin s$和$\hat K(s, t) = \cos(s - t) - \cos s \cos t - \sin s \sin t = 0$。两个值确定路径，如同@exr:gpr-cosine中那样。
:::

::: solution exr:gpr-bridge-square
1. 设$S_n(t) = \sum_{k \le n} \sqrt{\lambda_k} Z_k e_k(t)$，这里$\|\cdot\|$是$L^2$上的范数。由@eq:gpr-kl，$\mathbb{E}\|X - S_n\|^2 \to 0$，所以$\|S_n\| \to \|X\|$在均方意义下收敛，并且沿一个子列几乎必然收敛。因为$e_k$是标准正交的，所以$\|S_n\|^2 = \sum_{k \le n} \lambda_k Z_k^2$，它随$n$增大。因此它几乎必然收敛到$\|X\|^2 = U$。
2. 由单调收敛，$\mathbb{E}[U] = \sum \lambda_k = \frac16$。这些部分和的方差为$2 \sum_{k \le n} \lambda_k^2$，并且由二阶矩的单调收敛，$\operatorname{Var} U = 2 \sum_k \frac{1}{k^4 \pi^4} = \frac{2}{90} = \frac{1}{45}$。
3. 对于$v \ge 0$，我们有$\mathbb{E}[e^{-v Z_1^2}] = \frac{1}{\sqrt{2\pi}} \int e^{-(1 + 2v) z^2/2} \, dz = (1 + 2v)^{-1/2}$。独立性给出部分和的乘积，控制收敛定理给出极限。
:::

::: solution exr:gpr-displacement
1. $D_t$是黎曼和的极限。这些黎曼和是中心化的正态变量，且方差收敛。所以$D_t$是正态的，方差为
$$ \int_0^t \!\! \int_0^t \sigma^2 e^{-\lambda |s - u|} \, ds \, du = 2 \sigma^2 \int_0^t (t - h) e^{-\lambda h} \, dh = \frac{2 \sigma^2}{\lambda^2} (\lambda t - 1 + e^{-\lambda t}) =: v(t) . $$
当$t$小时，它接近$\sigma^2 t^2$，如同速度恒定的情形。当$t$大时，它接近$2 \sigma^2 t/\lambda$，如同布朗运动的情形。
2. $D$是中心高斯过程，且对$s \le t$，$\mathbb{E}[(D_t - D_s)^2] = v(t - s)$成立，因为$V$是平稳的。所以$\operatorname{Cov}(D_s, D_t) = \frac12 (v(s) + v(t) - v(t - s))$。由$2\sigma^2/\lambda = c$，我们有$v(t) = c \big( t - (1 - e^{-\lambda t})/\lambda \big) \to ct$。因此协方差趋于$cs = c \min(s, t)$。向量$(D_{t_1}, \ldots, D_{t_n})$的特征函数收敛，因而它们的所有线性组合的特征函数也收敛。由@thm:chf-cramer-wold，分布收敛。
3. 两种情形的公式不同。论文摘要给定一个初始速度$u_0$，并说明$s - \frac{u_0}{\beta}(1 - e^{-\beta t})$是正态的，其中$s$是位移，$\beta$是我们这里的$\lambda$。所以在那里起点是固定的。如果$V_0 = v_0$固定，那么$D_t$的均值为$v_0 (1 - e^{-\lambda t})/\lambda$，方差为$\frac{\sigma^2}{\lambda^2} (2 \lambda t - 3 + 4 e^{-\lambda t} - e^{-2 \lambda t})$。对$v_0 \sim \mathcal{N}(0, \sigma^2)$取平均后，$D_t$的均方是$v(t)$。
:::

::: solution exr:gpr-mercer
1. 对连续的$f$，$\langle \mathcal{K} f, f \rangle = \iint K(s, t) f(s) f(t) \, ds \, dt$是和式$m^{-2} \sum_{i,j} K(\frac im, \frac jm) f(\frac im) f(\frac jm) \ge 0$的极限。连续函数在$L^2$中稠密，所以该不等式对所有$f$成立。因此$\lambda_k = \langle \mathcal{K} e_k, e_k \rangle \ge 0$，且$\lambda_k \ne 0$。因为$K$是一致连续的，函数$\mathcal{K} e_k$是连续的。所以$e_k = \mathcal{K} e_k/\lambda_k$有连续版本。
2. 设$K_n = K - \sum_{k \le n} \lambda_k e_k(s) e_k(t)$，并设$\mathcal{K}_n$为它的算子。则$\langle \mathcal{K}_n f, f \rangle = \sum_{k > n} \lambda_k \langle f, e_k \rangle^2 \ge 0$。如果$K_n(t_0, t_0) < 0$，那么在$J \times J$上，在$t_0$周围的一个小区间$J$上有$K_n < 0$，并且$f = \mathbf{1}_J$给出负值。所以$K_n(t, t) \ge 0$，并且上界可按$n \to \infty$得到。
3. 由柯西–施瓦茨不等式
$$ \sum_{m < k \le n} \lambda_k |e_k(s) e_k(t)| \le \Big( \sum_{m < k \le n} \lambda_k e_k(s)^2 \Big)^{1/2} K(t, t)^{1/2} . $$
当$m$大时，第一个因子很小，而$K(t, t)$有界。所以该级数在$t$上一致收敛到连续函数$q_s(t)$。令$f \in L^2$。则$\int q_s f = \sum_k \lambda_k e_k(s) \langle f, e_k \rangle$。由同一不等式，该级数在$s$上一致收敛，因为$\sum_k \lambda_k^2 e_k(s)^2 \le \lambda_1 K(s, s)$且$\sum_k \langle f, e_k \rangle^2 \le \|f\|^2$。在$L^2$中，它的和为$\mathcal{K} f$。两者在$s$上都连续，所以对每个$s$和每个$f$，$\int q_s f = \int K(s, t) f(t) \, dt$成立，且$q_s = K(s, \cdot)$。
4. 当$t = s$时，$\sum_k \lambda_k e_k(s)^2$的部分和连续，并递增到连续极限$K(s, s)$。由迪尼定理，它们一致收敛。然后第3部分的不等式给出在$[0, 1]^2$上的一致且绝对收敛。
5. 本部分需要论文@mercer1909。把其中关于$K$的假设与这里用到的两种形式作比较：对点的求和，以及用连续函数作二重积分。第1步和第2步的思路表明，对连续的$K$，这两种形式是等价的。
:::

::: solution exr:gpr-fit
第1部分和第2部分是第9.7节表格的两列，起自`FitMaunaLoa`，从$30$开始，种子为$1$。参数$\theta_1, \ldots, \theta_{11}$为

- $195.2$、$127.4$、$2.816$、$145.8$、$1.506$、$0.6870$、$1.213$、$1$、$0.1990$、$0.1293$、$0.1975$的对数似然为$-162.09$，平均误差为$2.30$ ppm，$120$个月中有$50$个月在带内，
- $60.29$、$35.65$、$2.804$、$143.8$、$1.504$、$0.5869$、$1.057$、$1$、$0.1956$、$0.1267$、$0.1971$ 与对数似然 $-162.27$，平均误差 $0.98$ ppm，$117$ 个月的 $120$。

第三部分。规则与正文相同：取对数似然最大者。到2005年12月共有$574$个月。$30$个起始点的终点落在三个极大值处。最好的是对数似然$-128.22$的那个，来自$19$个起始点，取$\theta_1 = 81.95$和$\theta_2 = 76.89$。对2006年至2015年，其平均误差为$1.84$ ppm，$120$个月中有$94$个月在带内。2015年12月的误差为$4.63$ ppm，半宽为$3.53$ ppm。所以这条规则又一次给出过窄的带。

第二个极大值来自$9$个起始点，对数似然为$-130.16$，取$\theta_1 = 37.03$和$\theta_2 = 20.08$。其平均误差为$-0.72$ ppm，全部$120$个月都在带内，但2015年12月的半宽为$9.84$ ppm。两次检验中，趋势长度较短的那个极大值表现更好。这是在新十年里尝试另一条规则的理由，并不能证明这条规则正确：提出它的那两个十年无法检验它。
:::

::: solution exr:gpr-lean-min
该矩阵是半正定的，这是关于其二次型的不等式。

```lean
import Mathlib.Probability.BrownianMotion.GaussianProjectiveFamily

open ProbabilityTheory

example (I : Finset NNReal) (a : I → ℝ) :
    0 ≤ a ⬝ᵥ (BrownianReal.covMatrix I).mulVec a := by
  simpa using (BrownianReal.posSemidef_covMatrix I).dotProduct_mulVec_nonneg a
```
:::

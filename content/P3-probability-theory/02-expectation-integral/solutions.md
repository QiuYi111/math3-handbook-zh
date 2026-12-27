---
title: 答案与解法
---

## 自我检测

::: answer chk:pexp-two-ways
1. 在 $\Omega$ 上： $\int_0^1 \omega^2 \, d\omega = \frac13$。关于 $V$ 的分布： $\int_0^1 v \cdot \frac{1}{2\sqrt{v}} \, dv = \int_0^1 \frac{\sqrt{v}}{2} \, dv = \frac13$。
2. 从简单函数过渡到可测的$g \ge 0$，需要单调收敛定理，以便在$\mathbb{E}[g_k(X)]$和$\int g_k \, d\mu_X$中取极限。简单函数取非负值，这样才能递增趋于$g$，定理才适用；如果有正有负，就可能出现形如$\infty - \infty$的均值。
3. 不成立。$\mathbb{E}[X^2] = \int \frac{x^2 \, dx}{\pi (1 + x^2)} = \infty$，因为被积函数趋于$\frac1\pi$。
:::

::: answer chk:pexp-inequalities
1. $\mathbb{P}(X \ge 3) = e^{-3} \approx 0.0498$，由马尔可夫不等式得$\frac13$。由切比雪夫不等式得$\mathbb{P}(|X - 1| \ge 2) \le \frac{1}{4}$，而精确值是$\mathbb{P}(X \ge 3) \approx 0.0498$，因为$X \ge 0$。
2. 取$p = 1$和$q = 2$代入@prop:pexp-lyapunov。
3. $\mathbb{P}(X > 0) + \mathbb{P}(X > 1) + \mathbb{P}(X > 2) = 1 + \frac23 + \frac13 = 2$，即$\mathbb{E}[X]$。
:::

::: answer chk:pexp-limits
1. $X_n \to 0$几乎必然成立，且$\mathbb{E}[X_n] = n \to \infty$。控制收敛定理不适用，因为不存在支配所有$X_n$的可积随机变量。Fatou 引理成立，它给出$0 \le \infty$。
2. $\mathbb{E}[N] \cdot \frac12 = 4 \cdot \frac12 = 2$.
3. 当$n > K$时，$X_n \mathbf{1}\{X_n > K\} = X_n$，所以尾均值是$1$。当$n \le K$时，$X_n \le K$，所以尾均值是$0$。
:::

::: answer chk:pexp-ui
1. 可以。$\mathbb{E}[X_n^2] = (\log n)^2 / n$有界（最大值约为$0.54$，在$n = 7$附近），所以@prop:pexp-bounded-lp-ui的第3部分适用，取$p = 2$。
2. $\mathbb{E}[X_n^2] = \sigma_n^2 \le 4$，所以@prop:pexp-bounded-lp-ui的第3部分适用，取$p = 2$。
3. $\mathbb{E}[|X| \mathbf{1}_A] \le 3 \, \mathbb{P}(A)$，所以取$\delta = \varepsilon / 3$即可。
:::

::: answer chk:pexp-vitali
1. $\bar X_n \to \frac12$依概率成立，所以$\bar X_n^2 \to \frac14$依概率成立。这些变量取值在$[0, 1]$中，因此一致可积，且有$\mathbb{E}[\bar X_n^2] \to \frac14$。事实上$\mathbb{E}[\bar X_n^2] = \frac14 + \frac{1}{4n}$。
2. 由@thm:pexp-vitali得$\mathbb{E}|X_n - 0| \to 0$，又由$\mathbb{E}[X_n] = \mathbb{E}|X_n|$。
3. 总变差距离是$\frac12 \cdot \frac{2}{n + 1} = \frac{1}{n + 1} = \frac{1}{10}$。
:::

::: answer chk:pexp-modes
1. 当$n > 1/U$时，就有$X_n = 0$，所以$X_n \to 0$几乎必然成立，从而依概率和依分布成立。$\mathbb{E}|X_n| = 1/\sqrt{n} \to 0$，所以它在$L^1$中收敛。$\mathbb{E}[X_n^2] = 1$，所以它在$L^2$中不收敛。
2. 在$\omega = 0$处，对每个$k$都有$X_{2^k}(0) = 1$，所以这个子列在该处不收敛。子列$n_k = 2^{k + 1} - 1$是$[1 - 2^{-k}, 1)$的指示函数，而它在每个$\omega \in [0, 1)$处都趋于$0$。
3. $\min(X_n, 1) = \mathbf{1}\{U < 1/n\}$，所以$d(X_n, 0) = 1/n$成立。
:::

::: answer chk:pexp-change-measure
1. $\mathbb{Q}(\{6\}) = \frac16 \cdot \frac{6}{3.5} = \frac27$，且$\mathbb{E}_\mathbb{Q}[X] = \sum_k k \cdot \frac{k}{21} = \frac{91}{21} = \frac{13}{3}$。
2. $\mathbb{Q}$的密度为$e^{\theta x - \theta^2/2} \cdot \frac{e^{-x^2/2}}{\sqrt{2\pi}} = \frac{e^{-(x - \theta)^2/2}}{\sqrt{2\pi}}$，是均值为$\theta$、方差为$1$的正态分布。
3. $\mathbb{Q}(\Omega) = \mathbb{E}[Z]$，而概率必须赋予$\Omega$值$1$。
:::

## 练习题

::: solution exr:pexp-two-ways-exp
在$\Omega$上：$e^{X/2} = (1 - \omega)^{-1/2}$，且$\int_0^1 (1 - \omega)^{-1/2} \, d\omega = 2$。不合法的情形：$\int_0^\infty e^{x/2} e^{-x} \, dx = 2$。一般地，$\mathbb{E}[e^{\theta X}] = \int_0^\infty e^{-(1 - \theta) x} \, dx$，当$\theta < 1$时$\frac{1}{1 - \theta}$，当$\theta \ge 1$时它是无穷大。
:::

::: solution exr:pexp-markov-poisson
马尔可夫不等式：$\mathbb{P}(X \ge 6) \le \frac{2}{6} = \frac13$。切比雪夫不等式：$\mathbb{P}(X \ge 6) \le \mathbb{P}(|X - 2| \ge 4) \le \frac{2}{16} = 0.125$。切尔诺夫不等式：$\mathbb{E}[e^{\theta X}] = e^{2(e^\theta - 1)}$，且$-6\theta + 2(e^\theta - 1)$在$e^\theta = 3$时取最小值，由此得到$e^{4} / 3^6 \approx 0.0749$。精确值为$1 - e^{-2} \sum_{k=0}^{5} 2^k / k! \approx 0.0166$。每个界都比前一个用到了更多信息，也都更优。
:::

::: solution exr:pexp-geometric-tail
由$q = 1 - p$：$\mathbb{E}[N] = \sum_{k \ge 0} q^k = \frac1p$，及$\mathbb{E}[N^2] = \sum_{k \ge 0} (2k + 1) q^k = \frac{2q}{p^2} + \frac1p = \frac{2 - p}{p^2}$。所以$\operatorname{Var}(N) = \frac{2 - p}{p^2} - \frac{1}{p^2} = \frac{1 - p}{p^2}$。对于该公式，取$p = 2$代入$\mathbb{E}[N^2] = \int_0^\infty 2t \, \mathbb{P}(N > t) \, dt$。在$[k, k + 1)$上，概率$\mathbb{P}(N > t)$等于$\mathbb{P}(N > k)$，因为$N$取整数值，且$\int_k^{k+1} 2t \, dt = 2k + 1$。
:::

::: solution exr:pexp-l2-l1
1. 由李雅普诺夫不等式，得$\mathbb{E}|X_n - X| \le (\mathbb{E}|X_n - X|^2)^{1/2} \to 0$，且$|\mathbb{E}[X_n] - \mathbb{E}[X]| \le \mathbb{E}|X_n - X|$。
2. 记$\|Y\|_2 = (\mathbb{E}[Y^2])^{1/2}$。由三角不等式得$\big|\|X_n\|_2 - \|X\|_2\big| \le \|X_n - X\|_2 \to 0$，因此$\mathbb{E}[X_n^2] \to \mathbb{E}[X^2]$。结合第1部分，得$\operatorname{Var}(X_n) = \mathbb{E}[X_n^2] - \mathbb{E}[X_n]^2 \to \operatorname{Var}(X)$。
3. $X_n = \sqrt{n} \, \mathbf{1}\{U < 1/n\}$有$\mathbb{E}|X_n| = 1/\sqrt{n} \to 0$和$\mathbb{E}[X_n^2] = 1$。
:::

::: solution exr:pexp-ui-sums
1. 使用 @prop:pexp-ui-forms。$\mathbb{E}|X_i + Y_i| \le \mathbb{E}|X_i| + \mathbb{E}|Y_i|$ 有界。给定 $\varepsilon$，取一个与 $\varepsilon/2$ 对两个族都适用的 $\delta$；然后在 $\mathbb{P}(A) < \delta$ 时使用 $\mathbb{E}[|X_i + Y_i| \mathbf{1}_A] < \varepsilon$。
2. $\mathbb{E}|\bar X_n| \le \mathbb{E}|X_1|$。对每个$K$和每个$i$，$\mathbb{E}[|X_i| \mathbf{1}_A] \le K \, \mathbb{P}(A) + \mathbb{E}[|X_i| \mathbf{1}\{|X_i| > K\}]$，而最后一项只依赖于分布，所以它等于$t(K) = \mathbb{E}[|X_1| \mathbf{1}\{|X_1| > K\}]$。因此$\mathbb{E}[|\bar X_n| \mathbf{1}_A] \le \frac1n \sum_i \mathbb{E}[|X_i| \mathbf{1}_A] \le K \, \mathbb{P}(A) + t(K)$。取$K$，使$t(K) < \varepsilon/2$且$\delta = \varepsilon/(2K)$。
3. 由第2部分及@thm:pexp-vitali，取极限后得到常数$\mathbb{E}[X_1]$。
:::

::: solution exr:pexp-typewriter
1. $|X_n|^p = X_n$是当$2^k \le n < 2^{k + 1}$时长度为$2^{-k}$的区间的指示函数，因此$\mathbb{E}|X_n|^p = 2^{-k} \to 0$。
2. 每个块都覆盖$[0, 1)$，因此每个点在每个块中只落在一个区间内，且$\sup_n X_n = 1$。控制收敛定理假设几乎必然收敛，并推出均值的收敛；它本身并不证明几乎必然收敛。
3. $n_k = 2^{k + 1} - 1 = 2^k + (2^k - 1)$是$[1 - 2^{-k}, 1)$的指示函数。当$\omega < 1$时，只要$2^{-k} < 1 - \omega$，这个区间就不会包含$\omega$。
:::

::: solution exr:pexp-scheffe-normal
1. $f_\mu(x) / f_0(x) = e^{\mu x - \mu^2/2}$大于$1$当且仅当$x > \mu/2$。
2. 由@prop:pexp-scheffe的证明可知，$\int |f_\mu - f_0| = 2 \int (f_\mu - f_0)^+ = 2\big(P_\mu(X > \frac\mu2) - P_0(X > \frac\mu2)\big) = 2\big(\Phi(\frac\mu2) - (1 - \Phi(\frac\mu2))\big)$成立，即$2(2\Phi(\mu/2) - 1)$。最大差异出现在$A = (\mu/2, \infty)$。
3. 对于$n = 1$，$\Phi(0.5) \approx 0.691462$得出$0.765850$。对于$n = 16$，$\Phi(1/32) \approx 0.512465$得出$0.049860$。
:::

::: solution exr:pexp-wald-stopping
1. $N > n$当且仅当$X_1 + \cdots + X_n \le 1$，且这一情况的概率为$1/n!$，即单纯形$\{x_i \ge 0, \sum x_i \le 1\}$的体积。由尾和公式，得$\mathbb{E}[N] = \sum_{n \ge 0} 1/n! = e$。
2. $\{N \ge i\} = \{X_1 + \cdots + X_{i - 1} \le 1\}$仅依赖于$X_1, \ldots, X_{i-1}$，因此与$X_i$无关。则$\mathbb{E}[X_1 + \cdots + X_N] = \frac12 e \approx 1.359$。
3. 设$S_n = X_1 + \cdots + X_n$。在$\{N = n + 1\}$上，$S_{N-1} = S_n$，而$N = n + 1$等价于$S_n \le 1 < S_n + X_{n+1}$，在给定$S_n \le 1$时其概率为$S_n$。所以$\mathbb{E}[S_{N - 1}] = \sum_{n \ge 1} \mathbb{E}[S_n^2 \mathbf{1}\{S_n \le 1\}] = \sum_{n \ge 1} \int_0^1 \frac{s^{n+1}}{(n-1)!} \, ds = \sum_{m \ge 0} \frac{1}{(m + 3) \, m!}$。这等于$\int_0^1 x^2 e^x \, dx = e - 2$。因此$\mathbb{E}[X_N] = \frac{e}{2} - (e - 2) = 2 - \frac{e}{2} \approx 0.641$。最后一项不一致有界：越过水平$1$的那一项会趋于很大。
:::

::: solution exr:pexp-tilt-laws
1. $M(\theta) = e^{\sigma^2 \theta^2/2}$，以及 $e^{\theta x} e^{-x^2/(2\sigma^2)} \propto e^{-(x - \sigma^2 \theta)^2/(2\sigma^2)}$：均值为 $\sigma^2 \theta$、方差为 $\sigma^2$的正态分布。$M'/M = \sigma^2 \theta$。
2. $M(\theta) = \frac{\lambda}{\lambda - \theta}$，且倾斜密度为 $(\lambda - \theta) e^{-(\lambda - \theta) x}$：以速率 $\lambda - \theta$ 和均值 $\frac{1}{\lambda - \theta} = M'/M$ 的指数分布。
3. $M(\theta) = e^{\lambda(e^\theta - 1)}$，倾斜的权重与$(\lambda e^\theta)^k / k!$成正比：泊松分布，均值为$\lambda e^\theta = M'/M$。
:::

::: solution exr:pexp-vitali-converse
$\mathbb{E}|X_n| \le \mathbb{E}|X| + \mathbb{E}|X_n - X|$有界。固定$\varepsilon > 0$和$n_0$，使$\mathbb{E}|X_n - X| < \varepsilon$对$n > n_0$成立。有限族$X_1, \ldots, X_{n_0}, X$一致可积，因此由@prop:pexp-ui-forms，存在$\delta$，使得对其中每个$Y$，当$\mathbb{P}(A) < \delta$时$\mathbb{E}[|Y| \mathbf{1}_A] < \varepsilon$。对$n > n_0$，有$\mathbb{E}[|X_n| \mathbf{1}_A] \le \mathbb{E}[|X| \mathbf{1}_A] + \mathbb{E}|X_n - X| < 2\varepsilon$。所以@prop:pexp-ui-forms的两部分都成立。
:::

::: solution exr:pexp-vallee-poussin-converse
1. 对每个$j$，一致可积性给出$K$，满足$\sup_i \mathbb{E}[|X_i| \mathbf{1}\{|X_i| > K\}] \le 2^{-j}$，进而$\sup_i \mathbb{E}[(|X_i| - K)^+] \le 2^{-j}$。按这种方式选取$K_j$，使$K_j > K_{j-1}$且$K_j \ge j$。
2. 每个$(x - K_j)^+$都凸且非减；对固定的$x$，只有有限多个$j$满足$K_j < x$，所以$G$有限、凸且非减。当$x \ge 2K_j$时，前$j$项每项至少为$x/2$，所以$G(x) \ge jx/2$，从而$G(x)/x \ge j/2$。
3. 由级数的单调收敛定理，得$\mathbb{E}[G(|X_i|)] = \sum_j \mathbb{E}[(|X_i| - K_j)^+] \le \sum_j 2^{-j} = 1$。
:::

::: solution exr:pexp-density-machine
对$g = \mathbf{1}_B$：由假设，$\mathbb{E}[\mathbf{1}_B(X)] = \mu_X(B) = \int \mathbf{1}_B f \, dx$。对$g \ge 0$非负的情形：利用两边的线性性。对可测的$g \ge 0$：取简单函数$0 \le g_k \uparrow g$（N6，@thm:mfn-simple-approx），于是$g_k(X) \uparrow g(X)$和$g_k f \uparrow g f$，并在两边应用单调收敛定理（N6，@thm:mct-monotone）。对$\int |g| f \, dx < \infty$：把$g \ge 0$的情形用于$|g|$，可知$g(X)$可积，再用$g^+$和$g^-$两部分即得该公式。取$g(x) = x$时，公式成为$\mathbb{E}[X] = \int x f(x) \, dx$；取$g(x) = (x - m)^2$时，成为$\operatorname{Var}(X) = \int (x - m)^2 f(x) \, dx$，这就是 P1 的公式。
:::

::: solution exr:pexp-metric-probability
1. 对常数$X = 1$：$d(2X, 0) = \min(2, 1) = 1$，但$2 \, d(X, 0) = 2$。
2. 选$n_k$，使$d(X_m, X_{n_k}) < 4^{-k}$对$m \ge n_k$成立。在@prop:pexp-metric-probability的证明中，取$\varepsilon = 2^{-k}$并用其左边的不等式，可得$\mathbb{P}(|X_{n_{k+1}} - X_{n_k}| > 2^{-k}) < 2^{-k}$。由博雷尔–坎特利引理，几乎必然地，对所有充分大的$k$有$|X_{n_{k+1}} - X_{n_k}| \le 2^{-k}$，因此$\sum_k |X_{n_{k+1}} - X_{n_k}| < \infty$，且$X_{n_k}$几乎必然收敛到一个极限$X$。于是由控制收敛得$d(X_{n_k}, X) \to 0$，而当$m$大时$d(X_m, X) \le d(X_m, X_{n_k}) + d(X_{n_k}, X)$很小。
3. 假设$\rho$存在。打字机$X_n$依概率趋于$0$，因此根据@prop:pexp-subsequence的第2部分，每个子列都存在一个进一步的子列，几乎必然地趋于$0$，即在$\rho$中。在度量空间中，这说明了$\rho(X_n, 0) \to 0$：否则某个子列始终与$0$保持距离$\ge \eta > 0$，其任何子列都无法趋于$0$。因此打字机几乎必然收敛，而这与事实不符。
:::

::: solution exr:pexp-escape-ui
因为对$x \ge 0$有$(x - K)^+ \le x \mathbf{1}\{x > K\} \le 2 (x - K/2)^+$，@prop:pexp-escape中的逃逸为$0$当且仅当$\lim_K \limsup_n \mathbb{E}[X_n \mathbf{1}\{X_n > K\}] = 0$。假设$\mathbb{E}[X_n] \to \mathbb{E}[X]$。则对$n \ge n_0$有$\mathbb{E}[X_n] < \infty$。给定$\varepsilon$，取$K$和$n_1$，使$\mathbb{E}[X_n \mathbf{1}\{X_n > K\}] < \varepsilon$对$n \ge n_1$成立。满足$n_0 \le n < n_1$的有限多个可积的$X_n$，在某个更大的$K'$处，其尾均值低于$\varepsilon$。因此$(X_n)_{n \ge n_0}$一致可积。反过来，由同一不等式和@prop:pexp-escape可得。需要下标$n_0$，是因为有限多个$X_n$可以具有均值$\infty$，而对极限毫无影响；且一致可积族本身可积。若每个$X_n$可积，则$n_0 = 1$即可。
:::

::: solution exr:pexp-vallee-poussin-1915
德·拉瓦莱·普桑提出的要求是：在测度很小的集合$A$上，积分$\int_A |f_n|$应一致地小，即@prop:pexp-ui-forms第2部分的“一致绝对连续性”。他证明了：在有限测度集上，这等价于一个界$\sup_n \int G(|f_n|) < \infty$，其中满足$G(x)/x \to \infty$。这就是@thm:pexp-vallee-poussin。对于带$x \log^+ x$的界：函数$G(x) = x \log^+ x$满足$\ge 0$和$G(x)/x = \log^+ x \to \infty$，因此定理的“若”部分适用；该证明没有用到凸性。一个一致可积但不满足该界的族是单变量$X \ge e$，其密度为$c / (x^2 \log^2 x)$，定义在$[e, \infty)$上。它是可积的，因为$\int_e^\infty \frac{dx}{x \log^2 x} < \infty$，而$\mathbb{E}[X \log X] = c\int_e^\infty \frac{dx}{x \log x} = \infty$。
:::

::: solution exr:pexp-scheffe-1947
舍菲定理指出：若概率密度$f_n$几乎处处趋于概率密度$f$，则$\int |f_n - f| \to 0$，于是$P_n(A) \to P(A)$对所有博雷尔集$A$一致成立。

1. $|F_n(x) - F(x)| = |P_n((-\infty, x]) - P((-\infty, x])| \le \frac12 \int |f_n - f| \to 0$对每个$x$都成立。
2. $F_n(x) = x + \frac{1 - \cos(2\pi n x)}{2\pi n} \to x$对$x \in [0, 1]$成立，所以$P_n \to$分布收敛于均匀律。但$\int_0^1 |\sin(2\pi n x)| \, dx = \frac{2}{\pi}$。
3. 由@eq:pexp-total-variation可知，对每个$n$，存在事件$A_n$，使得$P_n(A_n) - P(A_n) = \frac1\pi$成立；例如满足$\sin(2\pi n x) > 0$的集合。依分布收敛只控制每个固定区间，不控制所有事件同时成立。
:::

::: solution exr:pexp-ui-compute
兰兰画出$200\,000$次后，程序打印出@ex:pexp-ui-three-families的值。在每个$K$处，尖峰的值都约为$1.019$；$0.706$、$0.176$、$0.045$、$0$对应较小的尖峰；帕累托族的值从$16.2$到$12.1$，其精确值高于$1020$。在样本量为$m$的样本中，最大的值接近$m$，因此，当$n$很大时，$\mathbb{E}[X_n \mathbf{1}\{X_n > K\}]$的估计约为$(n + 1)(K^{-1/n} - m^{-1/n}) \approx \log(m/K)$再加上噪声。多画十倍，只增加约$\log 10 \approx 2.3$。要达到精确值$1025$，样本需要约$e^{1000}$次绘制。理论，而非模拟，表明该族不是一致可积的。
:::

::: solution exr:pexp-lean
第一个例子是`MeasureTheory.integral_map`，它要求$X$几乎处处可测，且$g$几乎处处强可测，以保证像测度。第二个例子是`MeasureTheory.mul_meas_ge_le_integral_of_nonneg`，即 Bochner 积分的马尔可夫不等式。

```lean
open MeasureTheory

example {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) {X : Ω → ℝ} (hX : Measurable X)
    {g : ℝ → ℝ} (hg : Measurable g) :
    ∫ x, g x ∂(P.map X) = ∫ ω, g (X ω) ∂P := by
  exact integral_map hX.aemeasurable hg.aestronglyMeasurable

example {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) {X : Ω → ℝ}
    (hX0 : 0 ≤ᵐ[P] X) (hXi : Integrable X P) (a : ℝ) :
    a * P.real {ω | a ≤ X ω} ≤ ∫ ω, X ω ∂P := by
  exact mul_meas_ge_le_integral_of_nonneg hX0 hXi a
```

两个命题都不需要`P`是概率。在第一个命题中，Mathlib 也处理了$g$不可积的情况：此时两边都按 Bochner 积分的约定取为$0$。
:::

::: hint exr:pexp-geometric-tail
在每个区间$[k, k + 1)$上，函数$t \mapsto \mathbb{P}(N > t)$是常数。
:::

::: hint exr:pexp-escape-ui
从两边比较$(x - K)^+$和$x \mathbf{1}\{x > K\}$。
:::

::: hint exr:pexp-wald-stopping
第一部分中，$\{x \in [0, 1]^n : x_1 + \cdots + x_n \le 1\}$的体积是$1/n!$。
:::

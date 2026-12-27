---
title: 答案与解法
---

## 自我检测

::: answer chk:sgv-opening
1. $e^{-2 \cdot 50^2/1000} = e^{-5} \approx 6.7 \cdot 10^{-3}$。精确值约小一个因子 8。
2. 仅对$\lambda = 0$成立。对于$\lambda \ne 0$，函数$e^{\lambda x}|x|^{-4}$在一侧无穷远处置不可积。因此不存在这样的界。
:::

::: answer chk:sgv-psi2
1. 这里 $K = 1/\sqrt{5}$。由证明中 $p \ge 2$ 的常数可知 $\lVert X \rVert_{\psi_2} \le \sqrt{3/5} \approx 0.77$，且 $\mathbb{E}[X^4] \le (K\sqrt{4})^4 = \frac{16}{25}$。
2. 对于$|\lambda|K \le 1$，项$\lambda\,\mathbb{E}[X]$为$\lambda$，并不消去。对于$\lambda > 0$，它是一阶项，而$K^2\lambda^2$是二阶项。
:::

::: answer chk:sgv-examples
1. 对于$X$，方程为$\frac{1}{2} + \frac{1}{2}e^{1/s^2} = 2$，所以范数为$1/\sqrt{\log 3} \approx 0.954$。变量$X - \frac{1}{2}$是随机符号的一半，其范数为$\frac{1}{2\sqrt{\log 2}} \approx 0.601$。
2. 记作 $X = 3 + 2g$。其范数至多为 $3/\sqrt{\log 2} + 2\sqrt{8/3} \approx 6.87$。
:::

::: answer chk:sgv-sums
1. 和是高斯随机变量，方差为 $n$，因此其范数为 $\sqrt{8n/3}$。该界为 $\sqrt{\frac{16}{3} \cdot n \cdot \frac{8}{3}}$，比实际值大 $\frac{4}{\sqrt{3}} \approx 2.3$ 倍。
2. 对于$X_1 = X_2 = \varepsilon_1$，和的范数的平方为$4\lVert \varepsilon_1 \rVert_{\psi_2}^2$，而平方和为$2\lVert \varepsilon_1 \rVert_{\psi_2}^2$。
:::

::: answer chk:sgv-psi1
1. $X/\mu$服从均值为 1 的指数分布，因此$\lVert X \rVert_{\psi_1} = 2\mu$。由@lem:sgv-product得$\lVert \sqrt{X} \rVert_{\psi_2} = \sqrt{2\mu}$。
2. $\lVert gg' \rVert_{\psi_1} \le \frac{8}{3}$，所以 $\mathbb{P}(|gg'| \ge t) \le 2e^{-3t/8}$。
:::

::: answer chk:sgv-bernstein
1. $V = 16n$，$M = 4$，所以转折点在$t = 2V/M = 8n$。对于$t > 8n$，项$\frac{t}{2M} = \frac{t}{8}$是较小的一项。
2. 霍夫丁给出$e^{-2 \cdot 50^2/(4 \cdot 10^4)} = e^{-1/8} \approx 0.88$。对于伯恩斯坦，$\sigma^2 = 100$，$M = 1$，界为$e^{-2500/(2 \cdot 116.7)} \approx 2.2 \cdot 10^{-5}$。
:::

::: answer chk:sgv-bennett
1. $e^{-h(4)} = e^{4 - 5\log 5} \approx 0.017$。该命题给出的下界为$0.0029$。
2. $d \ge 6 \cdot 100 \cdot \log 10^6 \approx 8290$.
:::

::: answer chk:sgv-maxima
1. 该界为$2\sqrt{2\log 500} \approx 7.05$。不需要协方差。
2. 该界为$N^{1/4}$，当$N = 10^4$时它等于 10。
:::

::: answer chk:sgv-computing
1. 差的绝对舍入误差约为$10^{-16}$。相对于$10^{-10}$，只有约 6 位数字正确，低于$10^{-16}$的尾部会丢失。
2. 由@eq:sgv-three-points及$q = \frac{1}{3}$与$a = 1$可知，该范数为$1/\sqrt{\log\frac{5}{2}} \approx 1.045$。
:::

## 练习题

::: solution exr:sgv-constant
$s \ge |a|/\sqrt{\log 2}$时$e^{a^2/s^2} \le 2$成立，因此$\lVert X \rVert_{\psi_2} = |a|/\sqrt{\log 2} \approx 1.20\,|a|$。同理，$\lVert X \rVert_{\psi_1} = |a|/\log 2 \approx 1.44\,|a|$成立。中心化变量为 0，其范数为 0。
:::

::: solution exr:sgv-sixes
均值为 100，方差为$600 \cdot \frac{1}{6} \cdot \frac{5}{6} = \frac{250}{3}$，且$t = 40$。

切比雪夫：$\frac{250}{3 \cdot 1600} \approx 0.052$。它只用到方差。

霍夫丁：$e^{-2 \cdot 1600/600} = e^{-16/3} \approx 4.8 \cdot 10^{-3}$。它用到独立性和区间$[0, 1]$。

伯恩斯坦：中心化指标满足 $|X_i| \le \frac{5}{6}$。该界为 $\exp(-\frac{1600}{2(83.3 + 11.1)}) = e^{-8.47} \approx 2.1 \cdot 10^{-4}$。它用到独立性、变量取值的界以及方差。
:::

::: solution exr:sgv-which
$X$是亚高斯分布，因此也是亚指数分布。$X^2$是具有范数$\frac{8}{3}$（@lem:sgv-product）的亚指数分布。它不是亚高斯分布，因为其矩生成函数在$\lambda \ge \frac{1}{2}$处为无穷大，而（4）会给出在$X^2 - 1$处的有限值。变量$e^X$两者都不是。它的矩为$\mathbb{E}[e^{pX}] = e^{p^2/2}$，所以$\lVert e^X \rVert_{L^p} = e^{p/2}$，这无法被$p$的倍数所限制。
:::

::: solution exr:sgv-best-lambda
抛物线在$\lambda_0 = \frac{t}{2V}$处取得最小值。若$\lambda_0 \le \frac{1}{M}$，即$t \le \frac{2V}{M}$，则最小值为$-\frac{t^2}{4V}$。若$\lambda_0 > \frac{1}{M}$，函数在整个区间上递减，最小值为$\frac{V}{M^2} - \frac{t}{M}$。精确指数与$-\frac{t}{2M}$之比为$2 - \frac{2V}{Mt}$。该比值小于 2，所以较简单的指数至多损失一个因子 2。
:::

::: solution exr:sgv-tails-moments
由托内利定理$\mathbb{E}|X|^p = \int_0^\infty pt^{p-1}\,\mathbb{P}(|X| \ge t)\,dt$。在假设及代换$t = K\sqrt{v}$下，
$$ \mathbb{E}|X|^p \le 2\int_0^\infty pt^{p-1}e^{-t^2/K^2}\,dt = 2K^p\,\frac{p}{2}\int_0^\infty v^{p/2 - 1}e^{-v}\,dv = 2\,\Gamma\Big(\frac{p}{2} + 1\Big)K^p . $$
我们需要$\Gamma(x + 1) \le x^x$用于$x \ge 1$。对于$1 \le x \le 2$和$v > 0$，$y \mapsto v^y$的凸性给出$v^{x - 1} \le (2 - x) + (x - 1)v$。乘以$e^{-v}$并积分：$\Gamma(x) \le (2 - x) + (x - 1) = 1$。因此$\Gamma(x + 1) = x\,\Gamma(x) \le x \le x^x$。如果该命题对某个$x \ge 1$成立，则$\Gamma(x + 2) = (x + 1)\Gamma(x + 1) \le (x + 1)x^x \le (x + 1)^{x + 1}$，所以它对$x + 1$也成立。

对于$p \ge 2$设$x = \frac{p}{2}$。则$\mathbb{E}|X|^p \le 2(\frac{p}{2})^{p/2}K^p = 2^{1 - p/2}\,p^{p/2}K^p \le (K\sqrt{p})^p$。对于$1 \le p < 2$我们使用$\lVert X \rVert_{L^p} \le \lVert X \rVert_{L^2} \le K\sqrt{2} \le K\sqrt{2p}$。
:::

::: solution exr:sgv-uniform
令$z = s^{-2}$，指数级数的各项非负，所以$\mathbb{E}[e^{zX^2}] = \sum_{k \ge 0} \frac{z^k}{k!}\int_0^1 x^{2k}\,dx = \sum_{k \ge 0} \frac{z^k}{k!\,(2k + 1)}$。项$k = 0$等于 1，总和必须为 2。满足$k \le 6$的项为
$$ \frac{z}{3} + \frac{z^2}{10} + \frac{z^3}{42} + \frac{z^4}{216} + \frac{z^5}{1320} + \frac{z^6}{9360} . $$
在$z = 1.67$处，该值为$0.9946$，总和小于$0.9953$，因为下一项小于$0.0005$，而之后的各项以超过 4 的因子递减。在$z = 1.68$处，六项之和给出$1.0046$。所以$1.67 < z < 1.68$，$0.771 < z^{-1/2} < 0.774$，从而$\lVert X \rVert_{\psi_2} \approx 0.77$。程序给出$0.7727$。所有满足$|X| \le 1$的变量的界为$1/\sqrt{\log 2} \approx 1.20$，且随机符号可达到该界。
:::

::: solution exr:sgv-psi1-proof
(3) 推出 (1)。由马尔可夫不等式得$\mathbb{P}(|X| \ge t) \le e^{-t/K}\,\mathbb{E}\,e^{|X|/K} \le 2e^{-t/K}$。

(1) 推出 (2)。如同@exr:sgv-tails-moments，$\mathbb{E}|X|^p \le 2\int_0^\infty pt^{p-1}e^{-t/K}\,dt = 2\,\Gamma(p + 1)K^p \le 2(Kp)^p$。所以$\lVert X \rVert_{L^p} \le 2^{1/p}Kp \le 2Kp$。

(2) 推出 (3)。设 $s = 2eK$。利用 $k! \ge (k/e)^k$ 得到 $\mathbb{E}\,e^{|X|/s} \le 1 + \sum_{k \ge 1} (\frac{e}{k})^k(\frac{Kk}{s})^k = 1 + \sum_{k \ge 1} 2^{-k} = 2$。

(1) 推出 (3)。对于$s > K$，如同@thm:sgv-equivalence，$\mathbb{E}\,e^{|X|/s} \le 1 + \frac{2}{s}\int_0^\infty e^{-u(1/K - 1/s)}\,du = 1 + \frac{2K}{s - K}$，当$s = 3K$时其值为 2。

(4) 给出的均值为 0，如同@thm:sgv-equivalence的证明，因为$e^{|X|/K} \le e^{X/K} + e^{-X/K}$和很小的$\lambda$已足够。

(4) 得到 (1)。对$X$和$-X$取$\lambda = \frac{1}{K}$，由切尔诺夫界得$\mathbb{P}(|X| \ge t) \le 2e^{1 - t/K}$。若$t \ge \frac{5}{3}K$，则$1 - \frac{t}{K} \le -\frac{2t}{5K}$，这即是取$\frac{5}{2}K$时的 (1)。若$t < \frac{5}{3}K$，则$2e^{-2t/(5K)} > 2e^{-2/3} > 1$，所以 (1) 没有给出任何信息。
:::

::: solution exr:sgv-poisson-lower
对于$\lambda \ge 0$，我们有$\mathbb{E}[e^{-\lambda(X - \mu)}] = \exp(\mu(e^{-\lambda} - 1 + \lambda)) \le e^{\mu\lambda^2/2}$，因为$e^{-\lambda} \le 1 - \lambda + \frac{\lambda^2}{2}$对$\lambda \ge 0$成立。对$\mu - X$取$\lambda = \frac{t}{\mu}$，切尔诺夫界给出$\mathbb{P}(\mu - X \ge t) \le e^{\mu\lambda^2/2 - \lambda t} = e^{-t^2/(2\mu)}$。对于$\mu = 100$和$t = 40$，该界为$e^{-8} \approx 3.4 \cdot 10^{-4}$，约为精确值的 30 倍。
:::

::: solution exr:sgv-nonnegative
对于$x \ge 0$我们有$e^{-x} \le 1 - x + \frac{x^2}{2}$。所以对于$\lambda \ge 0$
$$ \mathbb{E}[e^{-\lambda X_i}] \le 1 - \lambda\,\mathbb{E}[X_i] + \frac{\lambda^2}{2}\,\mathbb{E}[X_i^2] \le \exp\Big(-\lambda\,\mathbb{E}[X_i] + \frac{\lambda^2}{2}\,\mathbb{E}[X_i^2]\Big) . $$
由独立性及$-\sum_i X_i$的切尔诺夫不等式，该概率至多为$e^{\lambda^2B/2 - \lambda t}$。选择$\lambda = t/B$可得$e^{-t^2/(2B)}$。

上尾只假设前两阶矩存在。密度为$3x^{-4}$、定义在$[1, \infty)$上的随机变量具有有限的二阶矩，并且$\mathbb{P}(X \ge t) = t^{-3}$。
:::

::: solution exr:sgv-median-of-means
1. 一个区块的均值为$\mu$，方差为$\frac{\sigma^2}{m}$。由切比雪夫不等式可知，其偏离$\mu$的距离超过$2\sigma/\sqrt{m}$的概率为$q \le \frac{1}{4}$。若$\hat\mu > \mu + 2\sigma/\sqrt{m}$成立，则至少有一半的区块均值大于$\mu + 2\sigma/\sqrt{m}$，且这些均值都属于“坏”情况。另一边同样成立。因此，“坏”区块的数量$Z$至少为$\frac{k}{2}$。这些区块相互独立，所以$Z$是$k$个相互独立的指示变量之和，每个变量的期望值至多为$\frac{k}{4}$。应用霍夫丁不等式（@thm:hoeffding）并取$t = \frac{k}{4}$，可得$\mathbb{P}(Z \ge \frac{k}{2}) \le e^{-2(k/4)^2/k} = e^{-k/8}$。
2. 现在$e^{-k/8} \le \delta$，由$m = \frac{n}{k}$得$2\sigma/\sqrt{m} = 2\sigma\sqrt{k/n}$。其阶为$\sigma\sqrt{\log(1/\delta)/n}$，与高斯变量的均值相同。对普通均值，切比雪夫不等式给出的误差是$\sigma/\sqrt{n\delta}$。对于$\delta = 10^{-6}$，第一种情况的因子是$2\sqrt{111} \approx 21$，第二种情况是 1000。
:::

::: solution exr:sgv-gaussian-max
设 $L = \sqrt{2\log N}$、$Z_N = \max_{i \le N} g_i$ 和 $0 < \eta < 1$。由 @prop:sgv-maximum 得 $\mathbb{E}[Z_N] \le L$。对于下界，设 $u = (1 - \eta)L$。$g$ 的密度在 $[u, u + 1]$ 上递减，因此 $\mathbb{P}(g \ge u) \ge \frac{1}{\sqrt{2\pi}}e^{-(u + 1)^2/2}$。由于 $N = e^{L^2/2}$，
$$ N\,\mathbb{P}(g \ge u) \ge \frac{1}{\sqrt{2\pi}}\exp\Big(\frac{L^2}{2}\big(1 - (1 - \eta)^2\big) - (1 - \eta)L - \frac{1}{2}\Big) \to \infty . $$
由独立性$\mathbb{P}(Z_N < u) = (1 - \mathbb{P}(g \ge u))^N \le e^{-N\,\mathbb{P}(g \ge u)} \to 0$。在事件$Z_N < u$上使用$Z_N \ge g_1 \ge -|g_1|$。所以
$$ \mathbb{E}[Z_N] \ge u\,\mathbb{P}(Z_N \ge u) - \mathbb{E}|g_1| . $$
除以$L$。$\mathbb{E}[Z_N]/L$的下限至少为$1 - \eta$，且对每个$\eta$都成立。
:::

::: solution exr:sgv-khinchin-l1
1. 展开$S^4$。除非下标两两相等，否则$\varepsilon_i\varepsilon_j\varepsilon_k\varepsilon_l$的均值为 0。对形如$a_i^4$的项，四个下标都相等，且共有三种配对方式。因此$\mathbb{E}[S^4] = \sum_i a_i^4 + 3\sum_{i \ne j} a_i^2a_j^2 = 3|a|^4 - 2\sum_i a_i^4 \le 3|a|^4$。对$S^2 = |S|^{2/3}\,|S|^{4/3}$以指数$\frac{3}{2}$和 3 应用 Hölder 不等式，得$|a|^2 \le (\mathbb{E}|S|)^{2/3}(\mathbb{E}[S^4])^{1/3} \le (\mathbb{E}|S|)^{2/3}\,3^{1/3}|a|^{4/3}$。所以$\mathbb{E}|S| \ge |a|/\sqrt{3}$。
2. 设 $n = 1$ 和 $a_1 = 1$。设 $X$ 取值 $\pm\delta^{-1/2}$ 的概率为 $\frac{\delta}{2}$，其余情况取值为 0。则 $\mathbb{E}[X^2] = 1$ 和 $\mathbb{E}|X| = \sqrt{\delta}$。由 @eq:sgv-three-points 知范数为 $K_\delta = \big(\delta\log(1 + \frac{1}{\delta})\big)^{-1/2}$，当 $\delta \to 0$ 趋于无穷时，该范数趋于无穷大。因此 $c(K_\delta) \le \sqrt{\delta} \to 0$。函数 $c$ 单调递减，因为较大的 $K$ 允许更大的变量类，所以 $c(K) \to 0$。
:::

::: solution exr:sgv-boosting
1. 设$S$为正确答案的数量。若$S \le \frac{N}{2}$，即$S$低于其均值至少$\delta N$，则多数答案错误。霍夫丁不等式给出$e^{-2(\delta N)^2/N} = e^{-2\delta^2N}$。当$N \ge \frac{1}{2\delta^2}\log\frac{1}{\eta}$时，此值最多为$\eta$。对于$\delta = 0.1$和$\eta = 10^{-6}$，有$N = 691$。此时精确误差为$5.4 \cdot 10^{-8}$。
2. 设$N = 2m + 1$，并设$f(x)$是当一个答案正确的概率为$x$时多数正确的概率。则$f(x) = \sum_{k > m} \binom{N}{k}x^k(1 - x)^{N - k}$。在导数中，除一项外其余各项两两抵消，且$f'(x) = N\binom{2m}{m}\big(x(1 - x)\big)^m \le N\binom{2m}{m}4^{-m}$。设$w_m = \binom{2m}{m}4^{-m} = \prod_{k=1}^m \frac{2k - 1}{2k}$。则
$$ (2m + 1)\,w_m^2 = \prod_{k=1}^m \frac{(2k - 1)(2k + 1)}{(2k)^2} \le 1 , $$
所以 $f'(x) \le N/\sqrt{N} = \sqrt{N}$。由对称性 $f(\frac{1}{2}) = \frac{1}{2}$，且中值定理给出 $f(\frac{1}{2} + \delta) \le \frac{1}{2} + \delta\sqrt{N}$。要以概率 $\frac{3}{4}$正确，多数需要 $N \ge \frac{1}{16\delta^2}$。
:::

::: solution exr:sgv-sparse-degrees
设$\pi_n = \mathbb{P}(D_1 = k)$。$D_1$服从分布$\operatorname{Bin}(n - 1, p)$，其均值为$\mu$，所以
$$ \pi_n = \binom{n - 1}{k}p^k(1 - p)^{n - 1 - k} \to \pi = \frac{\mu^k}{k!}\,e^{-\mu} > 0 . $$
设事件$A$表示1和2相连。在$A$或其补事件成立的条件下，1和2处的其他边是不同的边，因此这两个位置上的边数相互独立，各自服从分布$\operatorname{Bin}(n - 2, p)$。设$\alpha_n$和$\beta_n$分别为事件$k$和$k - 1$在此分布下的概率。则
$$ \mathbb{P}(D_1 = D_2 = k) = (1 - p)\,\alpha_n^2 + p\,\beta_n^2 \to \pi^2 , $$
因为$p \to 0$和$\alpha_n \to \pi$如上所述。所以$\mathbb{E}[Y] = n\pi_n$和$\mathbb{E}[Y^2] = n\pi_n + n(n - 1)\,\mathbb{P}(D_1 = D_2 = k)$。切比雪夫不等式给出
$$ \mathbb{P}(Y = 0) \le \frac{\operatorname{Var}(Y)}{\mathbb{E}[Y]^2} \le \frac{1}{n\pi_n} + \frac{\mathbb{P}(D_1 = D_2 = k)}{\pi_n^2} - 1 \to 0 . $$
:::

::: solution exr:sgv-kearns-saul
设 $\ell = \log\frac{1 - p}{p} \ne 0$。则 $1 - 2p = \tanh\frac{\ell}{2}$，因此 $c = c(p) = \frac{1}{4\ell}\tanh\frac{\ell}{2} > 0$。写出 $s = \lambda - \ell$。由于 $1 - p + pe^\lambda = (1 - p)(1 + e^s)$，且有 $1 + e^s = 2e^{s/2}\cosh\frac{s}{2}$ 和 $1 - p = \frac{e^{\ell/2}}{2\cosh(\ell/2)}$，得
$$ \log\mathbb{E}[e^{\lambda(\xi - p)}] = -\lambda p + \frac{\ell}{2} + \frac{s}{2} + \log\frac{\cosh(s/2)}{\cosh(\ell/2)} = \frac{\lambda}{2}\tanh\frac{\ell}{2} + \log\frac{\cosh(s/2)}{\cosh(\ell/2)} . $$
通过选择$c$，我们得到$\frac{\lambda}{2}\tanh\frac{\ell}{2} = 2c\ell\lambda$，以及$c\lambda^2 - 2c\ell\lambda = cs^2 - c\ell^2$。因此该命题说明对偶函数$G(s) = cs^2 - \log\cosh\frac{s}{2}$，有$G(s) \ge G(\ell)$。对于$s > 0$
$$ G'(s) = \frac{s}{2}\Big(4c - \frac{\tanh(s/2)}{s}\Big) . $$
函数$\tanh$在$[0, \infty)$上关于$\tanh 0 = 0$严格凹，因此$\frac{\tanh(s/2)}{s}$严格递减。它在$s = |\ell|$处等于$4c$。所以$G$在$[0, |\ell|]$上递减，之后递增，其最小值为$G(|\ell|) = G(\ell)$。在$s = \ell$，即$\lambda = 2\ell$处取等，因此不存在更小的常数成立。

对服从$\operatorname{Bin}(n, p)$的$S$，这给出$\mathbb{P}(S - np \ge t) \le \exp(-\frac{t^2}{4c(p)n})$。对于$p = 0.01$，有$c = 0.0533$，所以霍夫丁不等式的指数要乘以$\frac{0.125}{0.0533} \approx 2.3$。
:::

::: solution exr:sgv-best-constant
设$\mathbb{E}[f]$是$f(\varepsilon_1, \ldots, \varepsilon_n)$的平均值。乘积$w_A$（其中$A \subseteq \{1, \ldots, n\}$）构成正交归一系：当$A = B$时为$\mathbb{E}[w_Aw_B] = 1$，否则为 0。共有$2^n$个这样的乘积，因此它们构成$\{-1, 1\}^n$上函数空间的一组基。写成$f = \sum_A \hat f(A)\,w_A$。若$i \in A$，则$w_A(x^{(i)}) = -w_A(x)$，否则两者相等。所以$Lw_A = |A|\,w_A$，其中$|A|$表示集合的大小，并且
$$ \mathbb{E}[f\,Lf] = \sum_A |A|\,\hat f(A)^2 . $$
函数$f(x) = |\sum_i a_ix_i|$是偶函数，所以当$|A|$为奇数时$\hat f(A) = 0$。对其余的$A \ne \emptyset$，有$|A| \ge 2$。由于$\hat f(\emptyset) = \mathbb{E}[f]$，
$$ \mathbb{E}[f\,Lf] \ge 2\sum_{A \ne \emptyset} \hat f(A)^2 = 2\big(\mathbb{E}[f^2] - \mathbb{E}[f]^2\big) . $$
现在我们从上方界估计 $Lf$。由 $s = \sum_i a_ix_i$及三角不等式得
$$ \sum_{i=1}^n f(x^{(i)}) = \sum_{i=1}^n |s - 2a_ix_i| \ge |ns - 2s| \ge (n - 2)f(x) , $$
所以$Lf \le \frac{1}{2}(nf - (n - 2)f) = f$。由于$f \ge 0$，这给出$\mathbb{E}[f\,Lf] \le \mathbb{E}[f^2]$。结合$\mathbb{E}[f^2] \ge 2\,\mathbb{E}[f^2] - 2\,\mathbb{E}[f]^2$，即得$\mathbb{E}[f]^2 \ge \frac{1}{2}\,\mathbb{E}[f^2] = \frac{1}{2}|a|^2$。

对于$a = (1, 1)$，有$\mathbb{E}|\varepsilon_1 + \varepsilon_2| = 1$和$|a| = \sqrt{2}$，所以等号成立。此证明取自 [@latalaoleszkiewicz1994]。
:::

::: solution exr:sgv-ratio
函数`LogBinomialTail`和`Bennett`结合$v = np(1 - p)$、$m = 1 - p$与$t = k - np$得：

| $p$ | $z$ | $n = 100$ | $n = 1000$ | $n = 10000$ | $\frac{1}{z\sqrt{2\pi}}$ |
| --- | --- | --- | --- | --- | --- |
| $0.5$ | $2$ | $0.186$ | $0.172$ | $0.170$ | $0.199$ |
| $0.5$ | $4$ | $0.048$ | $0.075$ | $0.089$ | $0.100$ |
| $0.1$ | $2$ | $0.216$ | $0.184$ | $0.173$ | $0.199$ |
| $0.1$ | $4$ | $0.119$ | $0.103$ | $0.097$ | $0.100$ |
| $0.01$ | $2$ | $0.294$ | $0.203$ | $0.184$ | $0.199$ |
| $0.01$ | $4$ | $0.205$ | $0.137$ | $0.110$ | $0.100$ |

当$n$较大时，两个数值都接近高斯变量的数值。Bennett界接近$e^{-z^2/2}$，精确尾部接近$\mathbb{P}(g \ge z) \approx \frac{1}{z\sqrt{2\pi}}e^{-z^2/2}$，略低于它。因此指数是正确的，而界损失了一个数量级为$z$的因子。对于$p = 0.5$、$z = 4$和$n = 100$，指数本身也丢失了，因为公平硬币的尾部比具有相同方差的泊松变量更轻。
:::

::: solution exr:sgv-lean-sign
若函数对两个测度都可积，则它对两个测度之和的积分等于它分别对两个测度积分之和。对点质量的倍数，积分等于该点的函数值乘以这个倍数。

```lean
open MeasureTheory

example (l : ℝ) :
    ∫ x, Real.exp (l * x)
        ∂((1 / 2 : ENNReal) • Measure.dirac 1 + (1 / 2 : ENNReal) • Measure.dirac (-1))
      = Real.cosh l ∧ Real.cosh l ≤ Real.exp (l ^ 2 / 2) := by
  refine ⟨?_, Real.cosh_le_exp_half_sq l⟩
  have h : ∀ a : ℝ, Integrable (fun x : ℝ => Real.exp (l * x))
      ((1 / 2 : ENNReal) • Measure.dirac a) := fun a =>
    (integrable_dirac (by simp)).smul_measure (by simp)
  rw [integral_add_measure (h 1) (h (-1)), integral_smul_measure,
    integral_smul_measure, integral_dirac, integral_dirac, Real.cosh_eq]
  simp
  ring
```
:::

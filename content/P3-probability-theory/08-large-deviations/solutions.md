---
title: 答案与解法
---

## 自我检测

::: answer chk:ldev-rare
1. $I(0.7) = 0.7 \log 1.4 + 0.3 \log 0.6 = 0.082283$。取$k = 70$，@eq:ldev-coin-bounds给出$e^{-8.2283}/101 = 2.6435 \times 10^{-6} \le \mathbb{P}(S_{100} \ge 70) \le e^{-8.2283} = 2.6699 \times 10^{-4}$。精确值为$3.9251 \times 10^{-5}$。
2. $n - S_n$与$S_n$同分布，所以$\mathbb{P}(S_n \le 0.4n) = \mathbb{P}(S_n \ge 0.6n)$，极限为$-I(0.6) = -0.020136$。一般地，$I(1 - x) = I(x)$。
3. $e^{-0.020136 n} < 10^{-6}$需要$n > \log(10^6)/0.020136 = 686.1$，所以$n \ge 687$。
:::

::: answer chk:ldev-legendre
1. $\Lambda(\theta) = \log \cosh \theta$，且$\Lambda'(\theta) = \tanh \theta = x$给出$\theta = \frac12 \log\frac{1 + x}{1 - x}$适用于$\lvert x \rvert < 1$。然后$\cosh \theta = 1/\sqrt{1 - x^2}$，以及$I(x) = \theta x - \Lambda(\theta) = \frac x2 \log\frac{1 + x}{1 - x} + \frac12 \log(1 - x^2)$，这就是所求公式。当$x = 1$时，$\theta - \log\cosh\theta = \log 2 - \log(1 + e^{-2\theta})$随$\theta \to \infty$增大到$\log 2$，所以$I(1) = \log 2$，这正是公式的值。由对称性，$I(-1) = \log 2$。当$\lvert x \rvert > 1$时，$I(x) = \infty$。
2. $\Lambda_Y(\theta) = b\theta + \Lambda_X(a\theta)$。令$s = a\theta$：$I_Y(y) = \sup_s \big( s\frac{y - b}{a} - \Lambda_X(s) \big) = I_X\big(\frac{y - b}{a}\big)$。
3. 不。对具有$0 < p < 1$的伯努利分布律，$I(x)$在$[0, 1]$上有限，满足$I(1) = -\log p$，且当$x > 1$时$I(x) = \infty$。因此$I$在$1$处跳跃。它是下半连续的，因为连续函数的上确界都是下半连续的。
:::

::: answer chk:ldev-upper
1. $N$具有均值为$1$的泊松变量的$S_{100}$定律。速率是$I(2) = 2\log 2 - 1 = 0.386294$，因此$\mathbb{P}(N \ge 200) \le e^{-38.6294} = 1.6728 \times 10^{-17}$。精确值为$9.3432 \times 10^{-19}$。
2. 均值为 $m = 3.5$。证明用到 $x_+ = 5$，即 $F$ 中位于 $m$ 上方的最近点，以及 $x_- = 2$，即 $F$ 中位于 $m$ 下方的最远点。
3. 对于$x < m$和$\theta \ge 0$，詹森不等式给出$\Lambda(\theta) \ge \theta m$，所以$\theta x - \Lambda(\theta) \le \theta(x - m) \le 0$。使用$\theta \ge 0$的切尔诺夫界只能给出$\mathbb{P}(S_n \ge nx) \le 1$。不可能得到更好的结果，因为由弱大数定律，$\mathbb{P}(S_n \ge nx) \to 1$。
:::

::: answer chk:ldev-tilting
1. $\mu_\theta$在$y > 0$上的密度为$e^{\theta y} e^{-y} (1 - \theta)$，其中$\theta < 1$。这是$\operatorname{Exp}(1 - \theta)$，均值为$1/(1 - \theta)$。均值为$2$时需要$\theta = \frac12$，倾斜分布律为$\operatorname{Exp}(\frac12)$。
2. $\mu_\theta$关于$\mu$的密度与$e^{\theta y}$成正比。用$t$倾斜，密度乘以$e^{ty}$，得到与$e^{(\theta + t)y}$成正比的密度。两者都是分布律，所以常数一致，结果为$\mu_{\theta + t}$。
3. $W = e^{-\theta S_n + n\Lambda(\theta)} = e^{-n(0.6\theta - \Lambda(\theta))} = e^{-nI(0.6)}$，因为$\theta = \log 1.5$取到上确界。当$n = 100$时，这是$e^{-2.0136} = 0.13351$。
:::

::: answer chk:ldev-cramer
1. $x = 1$是端点$s$。第二部分给出$\frac1n \log \mathbb{P}(S_n \ge n) \to -I(1) = -\log 2$。事实上$\mathbb{P}(S_n \ge n) = \mathbb{P}(S_n = n) = 2^{-n}$，精确成立。
2. $S_n$服从$N(0, n)$，所以$\mathbb{P}(S_n \ge nx) = 1 - \Phi(x\sqrt{n})$。对$z > 0$，有$\frac{z}{1 + z^2} \varphi(z) \le 1 - \Phi(z) \le \frac{\varphi(z)}{z}$，其中$\varphi(z) = e^{-z^2/2}/\sqrt{2\pi}$。取$z = x\sqrt{n}$时，两个界的对数都是$-nx^2/2 + O(\log n)$。所以极限是$-x^2/2 = -I(x)$。
3. 当$x = s$时，对每个$\theta$都有$g'(\theta) = s - \Lambda'(\theta) > 0$，因为$\Lambda'(\theta)$是$\mu_\theta$的均值，除非$X_1 = s$几乎必然成立，否则它小于$s$。所以$g$没有最大值点，也不存在均值为$s$的倾斜分布律。第5步处理这一情形。
:::

::: answer chk:ldev-sanov
1. $H(\mu \mid \nu) = 0.5 \log\frac{0.5}{0.4} + 0.5 \log\frac{0.5}{0.6} = 0.020411$，比$H(\nu \mid \mu) = 0.020136$稍大。相对熵不对称。
2. $\binom{6}{2} = 15$。满足$\nu_1 = 0$的五种类型是$(0, \frac j4, \frac{4 - j}4)$，其中$j = 0, \ldots, 4$。
3. 定律$(\frac{2}{15}, \ldots, \frac{2}{15}, \frac13)$。各个面$1$到$5$扮演相同的角色，因此应具有相同的质量，且$\nu_6$应尽可能小，以符合$\Gamma$的要求。@exr:ldev-sixes证明了这一点，其值为$0.082287$。
:::

::: answer chk:ldev-uses
1. $e^{-nI(x)}/p - 1 = 3.694$，因此上界为$\sqrt{3.694/10^6} = 0.0019$。
2. $\mathbb{E}[e^{RY_1}] = e^R$，因此@eq:ldev-lundberg可写为$e^R - 1 = 2R$。二分法得到$R = 1.256$。
3. $\Lambda$是凸函数，$\Lambda'(0) = \mathbb{E}_0[X_1] = -H(\mu_0 \mid \mu_1)$，$\Lambda'(1) = \mathbb{E}_1[X_1] = H(\mu_1 \mid \mu_0)$，其中$\mathbb{E}_1$是在$\mu_1$下的期望。在$0$和$1$处的切线位于$\Lambda$之下，因此对$0 \le t \le 1$，有$\Lambda(t) \ge -tH(\mu_0 \mid \mu_1) \ge -H(\mu_0 \mid \mu_1)$和$\Lambda(t) \ge -(1 - t) H(\mu_1 \mid \mu_0) \ge -H(\mu_1 \mid \mu_0)$。所以$C = -\min \Lambda$不超过两者中的每一个。
:::

## 练习题

::: solution exr:ldev-coin-rate
1. $I(0.05) = 0.05 \log\frac{0.05}{0.1} + 0.95 \log\frac{0.95}{0.9} = 0.016707$.
2. $0.05 \le m = 0.1$，所以$\mathbb{P}(S_{100} \le 5) \le e^{-1.6707} = 0.18812$。这个界限约为精确值$0.057577$的$3.3$倍。对于$n = 100$，界限中略去的多项式因子很大。
:::

::: solution exr:ldev-chernoff-100
1. $\operatorname{Var} S_{100} = 25$，因此切比雪夫不等式给出$\mathbb{P}(S_{100} \ge 60) \le \mathbb{P}(\lvert S_{100} - 50 \rvert \ge 10) \le 25/100 = 0.25$。切尔诺夫界为$e^{-100 I(0.6)} = e^{-2.0136} = 0.13351$。霍夫丁不等式给出$e^{-2 \cdot 100 \cdot 0.1^2} = e^{-2} = 0.13534$。精确值为$0.028444$，比切尔诺夫界小约$4.7$倍。
2. 由@eq:ldev-hoeffding-rate及$a = 0$与$b = 1$，得$I(x) \ge 2(x - \frac12)^2$。所以$e^{-nI(x)} \le e^{-2n(x - 1/2)^2}$。
:::

::: solution exr:ldev-poisson-cgf
1. $N$的分布与均值为$1$的泊松变量的$S_{20}$相同，且$\{N \le 10\} = \{S_{20} \le 0.5 \cdot 20\}$。速率是$I(0.5) = 0.5 \log 0.5 - 0.5 + 1 = 0.153426$。@thm:ldev-upper的第2部分给出$\mathbb{P}(N \le 10) \le e^{-3.0685} = 0.04649$。
2. 这个上界是精确值$0.010812$的$4.3$倍。
:::

::: solution exr:ldev-exponential-rate
1. $\mathbb{E}[e^{\theta X}] = \int_0^\infty e^{(\theta - 1)y} \, dy = 1/(1 - \theta)$对$\theta < 1$成立，对$\theta \ge 1$则为$\infty$。因此$\Lambda(\theta) = -\log(1 - \theta)$在$D_\Lambda = (-\infty, 1)$上成立。对$x > 0$，$\Lambda'(\theta) = 1/(1 - \theta) = x$给出$\theta = 1 - 1/x$，故$I(x) = x - 1 - \log x$。对$x \le 0$，$I(x) = \infty$。
2. $0$在$D_\Lambda$内且满足$2 \ge m = 1$，因此@thm:ldev-upper的第1部分给出$\mathbb{P}(S_n \ge 2n) \le e^{-nI(2)}$，其中$I(2) = 1 - \log 2 = 0.306853$。
3. 到达时间$n$出现在时间$2n$之后，当且仅当归区间$[0, 2n]$内的次数至多为$n - 1$。因此$\mathbb{P}(S_n \ge 2n) = \mathbb{P}(N \le n - 1)$，其中$N$是均值为$2n$的泊松变量。对$n = 10$，这是$0.0049954$，而界限为$0.04649$。对$n = 100$，则是$1.8439 \times 10^{-15}$，而界限为$4.7158 \times 10^{-14}$。$n = 10$的界限与@exr:ldev-poisson-cgf中的数值相同，因为$10 I_{\mathrm{Exp}}(2) = 10(1 - \log 2) = 20 I_{\mathrm{Poisson}}(0.5)$。这两个事件的区别仅在于$N \le 9$还是$N \le 10$。
:::

::: solution exr:ldev-poisson-tilt
1. $\mu_\theta(\{k\}) = e^{\theta k} e^{-\lambda} \frac{\lambda^k}{k!} e^{-\lambda(e^\theta - 1)} = e^{-\lambda e^\theta} \frac{(\lambda e^\theta)^k}{k!}$.
2. 由@prop:ldev-tilted-mean的第1部分，$\Lambda'(\theta)$是$\mu_\theta$的均值，即$\lambda e^\theta$。对$x > 0$，$\lambda e^\theta = x$给出$\theta = \log(x/\lambda)$。于是$I(x) = \theta x - \Lambda(\theta) = x \log(x/\lambda) - (x - \lambda)$。
3. $\mu_\theta(\{1\}) = pe^\theta / (1 - p + pe^\theta)$ 和 $\mu_\theta(\{0\}) = (1 - p)/(1 - p + pe^\theta)$。
:::

::: solution exr:ldev-rate-zero
1. $\mathbb{E}[X] = c \sum_k k^{-2} = c \pi^2 / 6 = 1.3684$。对$\theta > 0$，各项$c e^{\theta k} / k^3$趋于$\infty$，因此它们的和为$\infty$。
2. 只有$\theta \le 0$在@eq:ldev-rate中起作用。对它们，詹森不等式给出$\Lambda(\theta) \ge \theta m$，因此当$x \ge m$时，有$\theta x - \Lambda(\theta) \le \theta(x - m) \le 0$。在$\theta = 0$处的值为$0$。所以$I(x) = 0$。
3. 所有$X_i \ge 1 > 0$，所以$S_n \ge X_1$，且$\mathbb{P}(S_n \ge nx) \ge \mathbb{P}(X_1 = \lceil nx \rceil) = c / \lceil nx \rceil^3$。这仅以$n$的幂的速度下降，所以对每个$x$都有$\frac1n \log \mathbb{P}(S_n \ge nx) \to 0$。不存在形如$e^{-na}$、参数$a > 0$的上界。定理要求$0$在$D_\Lambda$的内部，而这里$D_\Lambda = (-\infty, 0]$。取一个大项，是得到大和的最省事方式。
:::

::: solution exr:ldev-type-count
1. $\binom{10 + 5}{5} = \binom{15}{5} = 3003$.
2. $\mathbb{P}(L_{10} = \nu) = \binom{10}{6} 2^{-10} = 0.20508$。取$H(\nu \mid \mu) = I(0.6) = 0.020136$，界限为$e^{-0.20136}/121 = 0.006757$和$e^{-0.20136} = 0.81762$。
3. 类型由前$k - 1$个计数确定，每个计数属于$\{0, \ldots, n\}$，因此至多有$(n + 1)^{k - 1}$种类型。在@prop:ldev-types-count第3部分的证明中，$\mathbb{P}^\nu(L_n = \nu)$是$(n + 1)^{k - 1}$个数中最大的一个，这些数的和为$1$。因此它至少为$(n + 1)^{-(k - 1)}$，下界也提升到相同的幂次。
:::

::: solution exr:ldev-sixes
1. 把$H(\nu \mid \mu)$中的和拆成面$6$和其他面。取$\nu_a = (1 - s)\nu'_a$和$\mu_a = \frac56 \cdot \frac15$，
$$ \sum_{a \le 5} \nu_a \log\frac{\nu_a}{1/6} = (1 - s) \sum_{a \le 5} \nu'_a \Big( \log\frac{\nu'_a}{1/5} + \log\frac{6(1 - s)}{5} \Big) , $$
这就是结论。
2. 由@prop:ldev-gibbs的第1部分，最后一项至少为$0$，当$\nu' = \mu'$时取等。因此$\inf_\Gamma H = \inf_{s \ge 1/3} J(s)$，其中$J(s) = s\log(6s) + (1 - s)\log\frac{6(1 - s)}{5}$。$J$是对应$p = \frac16$的伯努利速率，在$[\frac16, 1]$上递增，所以下确界为$J(\frac13) = \frac13 \log 2 + \frac23 \log 0.8 = 0.082287$。在内部$\{\nu_6 > \frac13\}$上，下确界相同，因为$J$连续。所以@thm:ldev-sanov的两个界限一致。
3. 六的个数是$n$个伯努利变量之和，参数为$p = \frac16$，因此克拉默定理给出相同的极限$-J(\frac13)$。这正是@thm:ldev-contraction，其中用$f(a) = \mathbf{1}\{a = 6\}$代替了$a$。
:::

::: solution exr:ldev-hoeffding-weak
1. $I(0.2) = 0.2 \log 2 + 0.8 \log\frac89 = 0.044403$，且$2(0.1)^2 = 0.02$。
2. 克拉默的界限是$e^{-4.4403} = 0.011792$，霍夫丁的界限是$e^{-2} = 0.13534$。精确值是$0.0019786$。克拉默的界限比霍夫丁的界限小，相差$11.5$倍。
3. $I(p) = I'(p) = 0$和$I''(p) = 1/\Lambda''(\theta_p) = 1/(p(1 - p))$，由@sec:ldev-legendre的曲率公式得出。所以$I(x) = (x - p)^2 / (2p(1 - p)) + O((x - p)^3)$，且比值趋于$1/(4p(1 - p))$。这是$2.78$在$p = 0.1$处的情形，只在$1$时成立，在$p = \frac12$时不成立。霍夫丁的界限只用到范围$[0, 1]$，所以它必须对该范围内的最大方差$\frac14$成立。
:::

::: solution exr:ldev-geometric
1. 当$e^\theta < 2$时，$\mathbb{E}[e^{\theta X}] = \sum_k (e^\theta/2)^k = \frac{e^\theta/2}{1 - e^\theta/2}$，否则为$\infty$。所以在$D_\Lambda = (-\infty, \log 2)$上有$\Lambda(\theta) = \theta - \log(2 - e^\theta)$。
2. 倾斜分布是几何分布，满足$\mathbb{P}_\theta(X = k) = (1 - q)^{k-1} q$，其中$1 - q = e^\theta/2$，其均值为$1/q$。均值$4$需要$q = \frac14$，因此$e^\theta = \frac32$。于是$\Lambda(\theta) = \log\frac32 - \log\frac12 = \log 3$，且$I(4) = 4 \log\frac32 - \log 3 = \log\frac{27}{16} = 0.523248$。
3. $T_n > 4n$表示前$4n$次抛掷中正面少于$n$次。硬币的速率给出$4 I_{\mathrm{coin}}(\frac14) = 4\big(\frac14 \log\frac12 + \frac34 \log\frac32\big) = \log\frac{27}{16}$，数值相同。由硬币的@thm:ldev-cramer，得$\frac1n \log \mathbb{P}(T_n > 4n) \to -4 I_{\mathrm{coin}}(\frac14)$。几何分布有$D_\Lambda \ne \mathbb{R}$，但@thm:ldev-upper仍给出$\mathbb{P}(T_n > 4n) \le e^{-nI(4)}$。所以$I(4) \le 4 I_{\mathrm{coin}}(\frac14)$。反向不等式来自@thm:ldev-cramer的下界。其第4步只用到$\theta = \log\frac32$处的倾斜分布，该点在$D_\Lambda$内，所以对$x = 4$附近的几何分布也成立。如同定理第2部分应用于$4$上方的小窗口，它给出$\liminf_n \frac1n \log \mathbb{P}(T_n > 4n) \ge -I(4)$。阈值用$n - 1$而非$n$没有影响：$\mathbb{P}(S_{4n} = n) = \frac{3n + 1}{n} \mathbb{P}(S_{4n} = n - 1)$，所以两个尾部至多相差$5$倍。这两个数都是同一概率的指数，所以必须相等，且$T_n$的切尔诺夫界具有精确的指数。对$n = 10$，精确值为$3.3977 \times 10^{-4}$，而界限$e^{-10 I(4)}$为$0.0053403$。
:::

::: solution exr:ldev-cycles
1. 由独立性可知，$\mathbb{E}[e^{\theta K_n}] = \prod_{j \le n} \big(1 + (e^\theta - 1)/j\big) \le \prod_j \exp\big((e^\theta - 1)/j\big)$，因为$1 + u \le e^u$。
2. 由马尔可夫不等式，对$\theta \ge 0$，$\mathbb{P}(K_n \ge aH_n) \le \exp\big(-\theta a H_n + (e^\theta - 1)H_n\big)$。取$\theta = \log a \ge 0$即得结论。指数$a \log a - a + 1$是均值为$1$的泊松分布的速率，所以$K_n$的偏离至多像均值为$H_n$的泊松变量。
3. $H_{1000} = 7.48547$，且$2H_{1000} = 14.97$，所以事件为$K_{1000} \ge 15$。该界限为$e^{-7.48547 \cdot 0.386294} = 0.055488$，约为精确值$0.0046183$的$12$倍。对$n = 100$，界限为$0.13481$，而$\mathbb{P}(K_{100} \ge 11) = 0.0059137$。速率在$H_n$尺度上是正确的，但$H_n$增长太慢，以至于多项式因子占主导。
:::

::: solution exr:ldev-window
1. 设$A$为窗口。如同第4步，$\mathbb{P}(A) \ge e^{-nI(x) - n\lvert\theta\rvert\delta} \, \mathbb{P}_\theta(A)$。在$\mathbb{P}_\theta$下，$S_n$的均值为$nx$，方差为$n\Lambda''(\theta)$，因此切比雪夫不等式给出$\mathbb{P}_\theta(A^c) \le n\Lambda''(\theta)/(n\delta)^2$。
2. $\theta = \log 1.5 = 0.405465$，且$\Lambda''(\theta) = 0.6 \cdot 0.4 = 0.24$。该界限为$e^{-100(0.020136 + 0.020273)} (1 - 0.96) = 0.00070328$，而精确值为$\mathbb{P}(56 \le S_{100} \le 64) = 0.13387$。
3. 窗子靠近$S_n = 0.55n$的左边部分，比靠近$0.6n$的部分可能性大得多，因为$I(0.55) = 0.005008$远小于$I(0.6)$。这个上界只看了中心$0.6n$，而为宽度付出了因子$e^{-n\lvert\theta\rvert\delta}$的代价。对于$n = 1000$，上界是$2.55 \times 10^{-18}$，精确值是$6.96 \times 10^{-4}$。在@thm:ldev-cramer的证明中这无关紧要，因为$\delta \to 0$。
:::

::: solution exr:ldev-gibbs-die
1. $H(\nu \mid \mu) = \sum_a \nu_a \log \nu_a + \sum_a \nu_a \log 6 = -h(\nu) + \log 6$.
2. 最大化$h$就等于最小化$H(\cdot \mid \mu)$。由@thm:ldev-contraction取$x = 4$，在均值为$4$的分布中，最小值只在倾斜分布$\mu_\theta$（其中$\theta = 0.174629$）处取得，其值为$0.043253$。所以最大的熵是$\log 6 - 0.043253 = 1.748506$。
3. 设$\mu$在$A$上服从均匀分布，则$h(\nu) = \log\lvert A \rvert - H(\nu \mid \mu)$。令$\Lambda(\beta) = \log \sum_a \mu_a e^{\beta f(a)}$。如同@thm:ldev-cramer证明中的第 4 步那样，将其应用于$\mu$下$f$的律，存在$\beta$满足$\Lambda'(\beta) = c$。于是@eq:ldev-gibbs给出：对每个满足$\sum_a \nu_a f(a) = c$的$\nu$，有$H(\nu \mid \mu) = \beta c - \Lambda(\beta) + H(\nu \mid \mu_\beta)$。这个值最小，而$h$最大，仅当$\nu = \mu_\beta$时成立，此时其质量为$e^{\beta f(a)}$的倍数。在统计物理中，$\mu_\beta$是以$\beta$为逆温度的吉布斯律。
:::

::: solution exr:ldev-sanov-empty-interior
1. $L_n$只取有理数值，而$1/\sqrt2$是无理数，所以$\mathbb{P}(L_n \in \Gamma_1) = 0$，且$\frac1n \log \mathbb{P}(L_n \in \Gamma_1) = -\infty$。$H$在$\Gamma_1$上的下确界是$I(1/\sqrt2) = 0.088425$，是有限值。所以上界成立，但取不到它。下界$-\inf_{\Gamma_1^\circ} H = -\infty$是紧的，因为内部为空。
2. $\mathbb{P}(L_{2m} = (\frac12, \frac12)) = \binom{2m}{m} 4^{-m}$。它是$2m + 1$个和为$1$的二项质量中最大的一个，所以介于$1/(2m + 1)$与$1$之间。于是它的$\frac1{2m} \log$趋于$0$，即$-H(\mu \mid \mu)$。
3. 对内部为空的集合，极限可以是$-\inf_\Gamma H$，如$\Gamma_2$；也可以是$-\infty$，如$\Gamma_1$。Sanov定理分不出这两种情况，也不可能分出，因为它只用下确界。
:::

::: solution exr:ldev-cramer1938
Cramér要求矩生成函数在$0$附近有限，并且分布有一部分具有密度。他的证明使用倾斜分布，后来称为共轭分布。他的主定理在$x \to \infty$且$x = o(\sqrt n)$时，把$\mathbb{P}(S_n > mn + x\sigma\sqrt n)$与正态尾部$1 - \Phi(x)$作比较。比值是$\exp\big(\frac{x^3}{\sqrt n} \lambda(\frac{x}{\sqrt n})\big)\big(1 + O(\frac{x + 1}{\sqrt n})\big)$，其中的幂级数$\lambda$如今以他的名字命名。所以当$x^3/\sqrt n \to 0$时正态近似成立，而当$x$达到$n^{1/6}$或更大的量级时失效。对于量级为$n$的偏差，同一方法给出$\frac1n \log \mathbb{P}(S_n \ge na) \to -I(a)$，即@thm:ldev-cramer的极限。他的证明把分布在点$x$处倾斜，再对倾斜后的和应用精细的中心极限定理，如第4步所示。
:::

::: solution exr:ldev-sanov1957
Sanov研究实数样本的经验分布函数，以及分布函数组成的集合。他的速率是$\int \log\frac{dG}{dF} \, dG$，即@def:ldev-relative-entropy的相对熵；他证明了，对足够规则的集合，其概率为$e^{-n \inf H + o(n)}$。有限情形是证明的核心。经验分布函数在有限多个点上的取值服从多项分布，且@prop:ldev-types-count中的计数法适用于这些取值。再对越来越细的点集取极限，就得到一般速率。
:::

::: solution exr:ldev-tilted-sim
1. 运行$10^4$次，Go 程序对$n = 500$给出：$4.6189 \times 10^{-6}$（相对误差$0.093$），$4.5779 \times 10^{-6}$（$0.022$），$5.0467 \times 10^{-6}$（$0.084$），以及$3.8146 \times 10^{-8}$（$0.80$），后者对应$q = 0.55, 0.6, 0.65, 0.7$。对$n = 1000$：$1.5342 \times 10^{-10}$（$0.38$），$1.3758 \times 10^{-10}$（$0.026$），$1.9693 \times 10^{-10}$（$0.35$）和$8.0791 \times 10^{-20}$（$0.58$）。
2. $q = 0.6$对两个$n$都最好，而且优势随$n$增大而增大。正如@prop:ldev-importance之后的讨论所示，只有倾斜$q = x$的相对方差不是指数增长。在$q = 0.55$下，命中的是到达$0.6n$的那些运行，它们的权重差别很大。在$q = 0.65$下，大多数运行都会命中，但$S_n = 0.6n$处的权重$W$很大，而到达那里的运行很稀少。
3. $q = 0.7$且$n = 500$时，一次运行落在$S_n = 300$附近的概率约为$10^{-5}$。这些运行承载了几乎全部的概率$p$，但在$10^4$次运行中一次也没有出现。这个估计只用$S_n$靠近$350$的运行，它们的权重极小。相对误差也是从这些同样的运行中估计的，所以同样漏掉了这些罕见运行，数值远远偏小。只有当运行观测到关键事件时，报告的误差才可靠。
:::

::: solution exr:ldev-lean
由独立性和同分布，和的矩生成函数是其幂。然后用 Mathlib 中的 Chernoff 不等式即可完成证明：

```lean
open MeasureTheory ProbabilityTheory Real Finset

example {Ω : Type*} {mΩ : MeasurableSpace Ω} {μ : Measure Ω} [IsProbabilityMeasure μ]
    {X : ℕ → Ω → ℝ} (hmeas : ∀ i, Measurable (X i)) (hindep : iIndepFun X μ)
    (hident : ∀ i, IdentDistrib (X i) (X 0) μ μ) (n : ℕ) (x t : ℝ) (ht : 0 ≤ t)
    (hint : Integrable (fun ω ↦ exp (t * ∑ i ∈ range n, X i ω)) μ) :
    μ.real {ω | n * x ≤ ∑ i ∈ range n, X i ω} ≤ exp (-t * (n * x)) * mgf (X 0) μ t ^ n := by
  have hsum : mgf (∑ i ∈ range n, X i) μ t = mgf (X 0) μ t ^ n := by
    rw [hindep.mgf_sum hmeas, Finset.prod_congr rfl
      (fun i _ ↦ mgf_congr_of_identDistrib (X i) (X 0) (hident i) t), prod_const, card_range]
  have h := measure_ge_le_exp_mul_mgf (X := ∑ i ∈ range n, X i) (μ := μ) (n * x) ht
    (by simpa only [Finset.sum_apply] using hint)
  rw [hsum] at h
  simpa only [Finset.sum_apply] using h
```
:::

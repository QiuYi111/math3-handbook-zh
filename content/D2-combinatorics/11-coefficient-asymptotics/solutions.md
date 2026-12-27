---
title: 答案与解法
---

## 自我检测

::: answer chk:acf-exponential-growth
1. 增长率是 3、$27/4$和 5。对于$\binom{3n}{n}$，比值是$\frac{(3n + 3)(3n + 2)(3n + 1)}{(n + 1)(2n + 2)(2n + 1)} \to 27/4$。对于第三个序列，只需无限多个$n$即可满足@def:acf-growth-rate的条件 2。
2. $3 - 15/(2n) = 3\bigl(1 - \frac{5}{2n}\bigr)$，所以 $K = 3$ 和 $\beta = -5/2$。
3. $1 - x - 2x^2 = (1 - 2x)(1 + x)$的根是$1/2$和$-1$，因此增长率为2。$4 + x^2$的根是$\pm 2i$，因此增长率为$1/2$。
:::

::: answer chk:acf-radius-link
1. 增长率是4和0，所以半径是$1/4$和$\infty$。
2. 在$1 - z - z^2$的根$(-1 \pm \sqrt5)/2$处。较近的根是$1/\varphi \approx 0.618$，所以$R = 1/\varphi$，增长率为$\varphi$。
3. 系数是非负的，函数在$0 \le r < 1$处有限，并且当$r \to 1$时趋向于$\infty$。所以$R = 1$。
:::

::: answer chk:acf-poles
1. 第一个函数$\rho = 1/2$很简单，具有$Q_1(1/2) = (1 - 1/2)^2 = 1/4$，所以$a_n \sim 4 \cdot 2^n$。精确值是$2^{n+2} - n - 3$。第二个函数$m = 2$和$Q_1 = 1$，所以$a_n \sim n 2^n$；精确值是$(n + 1) 2^n$。
2. 这个级数是 $1/(1 - 2x) - 2/(1 - x)$。简单根 $1/2$ 得到 $2^n$，较大绝对值的根 1 给出项 $-2$。
3. 对于$1/(1 - x^3)$，1的三个立方根均占主导。对于第二个函数，仅有$1/2$占主导。
:::

::: answer chk:acf-saddle-bound
1. $a(r) = 2nr/(1 + r) = n$给出$r = 1$，且上界为$4^n$。对于$n = 5$而言是1024，对比$\binom{10}{5} = 252$。
2. $a(r) = r/(1 - r)$，鞍点为$r = n/(n + 1)$。这个上界是$(n + 1)(1 + 1/n)^n < e(n + 1)$，真实值是 1。
3. $r_3 \approx 1.05$，上界为$6 \, e^{3/r_3 - 1}/r_3^3 \approx 33.2$，而实际值为$B_3 = 5$。
:::

::: answer chk:acf-saddle-point-link
1. $a(r) = b(r) = 2r$，所以 $r_n = n/2$ 和 $b(r_n) = n$。该估计值为 $e^n/\bigl((n/2)^n \sqrt{2\pi n}\bigr) = 2^n \big/ \bigl(\sqrt{2\pi n}(n/e)^n\bigr)$，由斯特林公式可知其为 $2^n/n!$。
2. $b(r_5) = 5(1 + r_5) \approx 11.63$，估算值为$120 \, e^{e^{r_5} - 1}/\bigl(r_5^5 \sqrt{2\pi \cdot 11.63}\bigr) \approx 54.4$，对比52。
3. 这里$r_n = n/(n + 1)$和$b(r_n) = n(n + 1)$，估计值约为$e/\sqrt{2\pi} \approx 1.08$，与$a_n = 1$不符。条件2不成立：权重$r^k(1 - r)$呈几何分布，不符合正态分布。
:::

::: answer chk:acf-singularity-link
1. $\binom{2n}{n} = 4^n [z^n](1 - z)^{-1/2} \sim 4^n/\sqrt{\pi n}$，和 $[z^n](1 - z)^{-3/2} \sim n^{1/2}/\Gamma(\tfrac32) = 2\sqrt{n/\pi}$。
2. 奇点是$1/2$和$1$，其中$1/2$占主导。在$1/2$附近，因子$1/(1 - z)$趋近于2，因此系数渐近于$2 \cdot 2^n \cdot \bigl(-1/(2\sqrt\pi n^{3/2})\bigr) = -2^n/(\sqrt\pi \, n^{3/2})$。
3. $\Gamma(\tfrac12) = -\tfrac12 \Gamma(-\tfrac12)$给出$\Gamma(-\tfrac12) = -2\sqrt\pi$。然后$\Gamma(-\tfrac32) = \Gamma(-\tfrac12)/(-\tfrac32) = \tfrac43\sqrt\pi$，且$[z^n](1 - z)^{3/2} \sim \frac{3}{4\sqrt\pi} n^{-5/2}$。
:::

::: answer chk:acf-partitions
1. 上界是$e^{\pi\sqrt{20/3}} \approx 3333$，下界$e^{2\sqrt{10} - 2\log 10 - 6} \approx 0.014$是显然成立的。两者对$p(10) = 42$都成立。
2. 该公式得出$e^{\pi\sqrt{10/3}}/(20\sqrt3) \approx 8.94$，因此比值约为$1.28$。
3. 这个公式涉及$2.44 \cdot 10^{31}$，所以$p(1000)$有32位数字。
:::

## 练习题

::: solution exr:acf-growth-small
1. 3，因为$3^n/n$是较大的项，并且$n^5 2^n = O(2.5^n)$。
2. 这些比值趋于 $\frac{4^4}{3^3} = \frac{256}{27}$。
3. 2：$\lvert a_n \rvert \le 2^n$，以及$\lvert a_n \rvert = 2^n$适用于$n$能被3整除的情况。
4. $n!/(2n)! \le 1/n!$的增长率为 0。$(n!)^2/(2n)! = 1/\binom{2n}{n}$介于$4^{-n}$与$(2n + 1)4^{-n}$之间，所以它的增长率为$1/4$。
:::

::: solution exr:acf-dominant-pole
1. $1 - 3x + 2x^2 = (1 - x)(1 - 2x)$，主根是$1/2$，具有$Q_1(1/2) = 1/2$，因此$a_n \sim 2^{n+1}$。事实上$a_n = 2^{n+1} - 1$。
2. 根是$1/2$（重数为3）和$-1/3$，其中$-1/3$更接近0。它是个单根，$P(-1/3) = 2/3$，$Q_1(-1/3) = (5/3)^3$，所以$a_n \sim \frac{18}{125} (-3)^n$。三重根不如较近的这个单根占主导。
3. 根 1 的重数为 2，而 $-1$ 的重数为 1，因此得到 $a_n \sim n/Q_1(1) = n/2$，并有 $Q_1(x) = 1 + x$。精确计数 $\lfloor n/2 \rfloor + 1$ 一致。
:::

::: solution exr:acf-factorial-bound
1. 对于$n = 10$，三个上界是$e^5/5^{10} \approx 1.5 \cdot 10^{-5}$、$e^{10}/10^{10} \approx 2.2 \cdot 10^{-6}$和$e^{20}/20^{10} \approx 4.7 \cdot 10^{-5}$，而实际值是$1/10! \approx 2.8 \cdot 10^{-7}$。鞍点$r = n$给出的上界最好。
2. $2^n/n! \le e^{2r}/r^n$，而$a(r) = 2r = n$给出$r = n/2$以及界$(2e/n)^n$。
3. $\binom{m}{n} \le (1 + r)^m / r^n \le e^{mr}/r^n$，且$r = n/m$给出$e^n (m/n)^n$。
:::

::: solution exr:acf-fibonacci-error
1. $\frac{1}{1 - x - x^2} = \frac{1}{\sqrt5}\Bigl(\frac{\varphi}{1 - \varphi x} - \frac{\psi}{1 - \psi x}\Bigr)$与$\psi = -1/\varphi$相乘，得到$F_{n+1} = (\varphi^{n+1} - \psi^{n+1})/\sqrt5$，误差为$-\psi^{n+1}/\sqrt5 = \pm\varphi^{-n-1}/\sqrt5$。
2. 牛顿法从$x = 0.5$得到$\rho \approx 0.543689$，因此增长率为$1/\rho \approx 1.839287$。常数为$-\rho/\bigl(\rho Q'(\rho)\bigr) = 1/(1 + 2\rho + 3\rho^2) \approx 0.336228$。
3. 对所有$n \le 30$，最接近$0.336228 \cdot 1.839287^n$的整数就是特波那契数。$1 - x - x^2 - x^3$另外两个根是共轭复数，三个根的乘积为1，所以它们的绝对值是$1/\sqrt\rho \approx 1.3562$。它们对应的项以$0.7374^n$的速度减小，并且始终小于$\tfrac12$。
:::

::: solution exr:acf-surjections
1. $k! \, S(n, k) = \sum_{j=0}^{k} (-1)^j \binom{k}{j} (k - j)^n$，且项$j = 0$是$k^n$。其余的是$O\bigl((k - 1)^n\bigr)$。
2. 函数$2 + z - e^z$在$\rho$处为0，它在那里的导数$1 - e^\rho = -(1 + \rho)$不为0。其他零点包括一个接近$-1.84$的实零点，以及模长至少为$7.64$的复数零点，这些复数零点可以用牛顿法求出。所以$\rho$处的极点是单极点，也是主极点，$(1 - z/\rho)A(z) \to 1/\bigl(\rho(1 + \rho)\bigr)$，由@thm:acf-meromorphic得到$a_n/n! \sim 1/\bigl((1 + \rho)\rho^{n+1}\bigr)$。
3. 公式与数量之比为$1.174$对于$n = 5$，$0.986$对于$n = 10$，以及$0.99988$对于$n = 20$。
:::

::: solution exr:acf-no-short-cycles
1. 根据第八章的指数公式，一个排列是一组循环，长度为$k \ge 3$的循环具有级数$\sum_{k \ge 3} z^k/k = -\log(1 - z) - z - z^2/2$，其指数为$e^{-z - z^2/2}/(1 - z)$。
2. 该函数在$z = 1$处不解析，其余地方是解析的，其中$(1 - z)A(z) \to e^{-3/2}$成立。因此@thm:acf-meromorphic给出$a_n/n! = e^{-3/2} + O(r^{-n})$对每一个$r > 1$，且$a_n \sim n! \, e^{-3/2}$。这个问题的答案是否定的。$a_n$的误差仅是$O(n!/r^n)$，而这个上界并不趋近于$0$，因为$n!$的增长速度比$r^n$快。计数结果为$1, 0, 0, 2, 6, 24, 160, 1140, \dots$。对于$n = 5$，我们有$a_5 = 24$，但$5! \, e^{-3/2} \approx 26.8$。对于$n = 10$，我们有$a_{10} = 809856$，但$10! \, e^{-3/2} \approx 809694.7$。只有比值接近：$a_{10}/10! \approx 0.223175$，对比$e^{-3/2} \approx 0.223130$。对于错排，$e^{-z}$的系数是$\pm 1/k!$，这使得误差很小。$e^{-z - z^2/2}$的系数下降得不快。
3. 级数$e^{-H_m(z)}/(1 - z)$满足$H_m(z) = \sum_{k \le m} z^k/k$，$a_n/n! \to e^{-H_m}$满足$H_m = 1 + \frac12 + \dots + \frac1m$。
:::

::: solution exr:acf-bell-bound
1. 用$r = \log n$、$e^{e^r - 1} = e^{n - 1}$和$r^n = (\log n)^n$。
2. $n! \le e \, n^{n+1} e^{-n}$，所以 $B_n \le e \, n^{n+1} e^{-n} e^{n - 1}/(\log n)^n = n(n/\log n)^n$。
3. 对于$n = 10$，其界限约为$2.4 \cdot 10^7$，对抗$115975$，在鞍点处的界限约为$1.6 \cdot 10^6$。
:::

::: solution exr:acf-motzkin-growth
1. 在$U$、$F$和$D$中，长度为$n$的单词数量为$3^n$。
2. 由@ex:acf-catalan-growth，对$2k \le n$有$C_k \ge 4^k/\bigl((k + 1)(2k + 1)\bigr) \ge 4^k/(n + 1)^2$。所以$M_n \ge \sum_k \binom{n}{2k} 4^k/(n + 1)^2 = \bigl(3^n + (-1)^n\bigr)/\bigl(2(n + 1)^2\bigr)$。该恒等式为$\bigl((1 + 2)^n + (1 - 2)^n\bigr)/2$。
3. 两个上界的$n$次方根都趋于 3。@ex:acf-motzkin找出了上界中仍未确定的因子$n^{-3/2}$。
:::

::: hint exr:acf-saddle-variance
1. 对$a(r) = \sum k a_k r^k / A(r)$求导，并乘以$r$。
2. 若对某些$m > N$有$a_m > 0$，则$a(r) \ge m \, a_m r^m / A(r)$，且权重移向较大的$k$。证明$\{k \le N\}$的权重趋于 0。
3. 用其最大值界住@eq:acf-cauchy的被积函数。
:::

::: hint exr:acf-central-binomial
1. $a(r) = 2nr/(1 + r)$ 和 $b(r) = 2nr/(1 + r)^2$。
2. $\cos^{2n}(\theta/2) = e^{2n \log\cos(\theta/2)}$，以及$\log\cos(\theta/2) = -\theta^2/8 + O(\theta^4)$。在$\lvert\theta\rvert = n^{-2/5}$处分开。被积函数的奇部积分为 0。
3. 鞍点为$r = 1/2$，其中$b = 2n/3$，估计值为$\frac{27^n}{4^n}\sqrt{\frac{3}{4\pi n}}$。
:::

::: hint exr:acf-involutions
1. $r = \bigl(\sqrt{1 + 4n} - 1\bigr)/2$.
2. 写出$r = \sqrt n - \tfrac12 + \varepsilon$，并把$r + r^2/2 - n \log r$展开到趋于 0 的项。阶为$\sqrt n$的项给出$e^{\sqrt n}$，常数项给出$e^{-1/4}$。
3. 闭式给出$0.923$、$0.973$和$0.991$；估计@eq:acf-saddle-estimate给出$1.014$、$1.0016$和$1.00017$。
:::

::: hint exr:acf-schroeder
1. 积是 $1 - x(\rho + 1/\rho) + x^2$，且 $\rho + 1/\rho = 6$。
2. 在$\rho$附近，$R(x) = c_0 - \frac{\sqrt{1 - \rho^2}}{2\rho}\sqrt{1 - x/\rho} + O(1 - x/\rho)$。
3. $\frac{c}{2}(3 + 2\sqrt2)^n n^{-3/2}$.
:::

::: hint exr:acf-fubini-poles
1. $2 - e^z$在$z_k$处的导数为$-2$。
2. 对应$k = \pm 1$的$1/(2 z_k^{n+1})$项互为共轭。对于$n = 5$，其贡献为$-1.239 \cdot 10^{-5}$，而误差为$-1.265 \cdot 10^{-5}$。
3. $z_1^{-n-1}$每步转$-1.461$，略小于四分之一转。
:::

::: hint exr:acf-distinct-parts
1. $\log Q(e^{-t}) = \sum_{m \ge 1} \log(1 + e^{-mt})$，且每一项至多等于它在$[m - 1, m]$上的积分。代入$u = xt$，并按$e^{-u}$的幂展开$\log(1 + e^{-u})$。
2. 最小化 $\pi^2/(12t) + nt$。
3. 这个形式大约等于$4.53 \cdot 10^5$，所以比值大约是$1.018$。
:::

::: hint exr:acf-flajolet-odlyzko
1. 在半径为$1 + 1/n$的圆上计算柯西积分时，会碰到奇点。其围道在 1 附近离开圆周，沿楔形前进。
2. 系数为 $\frac{1}{\sqrt{\pi n}}\bigl(\log n + \gamma + 2\log 2 + o(1)\bigr)$，其中 $\gamma$是欧拉常数。
3. 他们的定理涵盖了$(1 - z)$和$\log\frac{1}{1 - z}$的幂的乘积。
:::

::: hint exr:acf-hayman
1. $a(r) = r + r^2$和$b(r) = r + 2r^2$。展开式的三次项量级为$r^2 \delta^3$，它趋于 0；而$b(r)\delta^2 \to \infty$使条件 3 成立。
2. 条件2不成立：$\log\bigl(1/(1 - re^{i\theta})\bigr)$在尺度$1/\sqrt{b(r)}$上并非接近$\theta$的二次式。
3. Hayman 定理指出，对$k$一致地有$a_k r^k/A(r) = \frac{1}{\sqrt{2\pi b(r)}}\Bigl(e^{-(k - a(r))^2/(2b(r))} + o(1)\Bigr)$。
:::

::: hint exr:acf-erdos
1. $x P'(x)/P(x) = \sum_m m x^m/(1 - x^m) = \sum_k \sigma(k) x^k$.
2. Erdős 假定对$m < n$有$p(m) \le e^{c\sqrt m}$（或$\ge$），并把它代入恒等式；对$k$的求和与积分作比较。
3. $a = 1/(4\sqrt3)$.
:::

::: hint exr:acf-hardy-ramanujan
1. 第一项是带有$C = \pi\sqrt{2/3}$的$\frac{1}{2\pi\sqrt2}\frac{d}{dn}\frac{e^{C\lambda_n}}{\lambda_n}$。求导并保留最大项。
2. 第一项与$p(100)$的误差已在百分之几以内。
3. 八项，误差约为$0.004$。
:::

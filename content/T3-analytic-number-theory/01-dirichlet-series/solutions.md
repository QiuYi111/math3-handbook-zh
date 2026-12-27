---
title: 答案与解法
---

## 自我检查

::: answer chk:ands-opening
1. 在$\zeta(s)^2$中是$\tau(12) = 6$。在$\zeta(s)^3$中是满足$abc = 12$的三元组$(a, b, c)$的个数。素数2的指数2分给三个数有6种分法，素数3的指数1有3种分法，所以共有18种。
2. $\tau$在 205 附近的平均值约为$\log 205 + 2\gamma = 6.48$。所以我们预计约为$1098 + 65 = 1163$。
3. $a^{-s}$与$b \cdot b^{-s}$的乘积是$b\, (ab)^{-s}$。所以$n^{-s}$的系数是$n$的因数$b$之和，该序列是$\sigma(n)$。
:::

::: answer chk:ands-partial-summation
1. 左边是$1 + 4 + 9 = 14$。右边的$A(3) f(3) = 27$和$\int_1^3 \lfloor t \rfloor \cdot 2t\, dt = (4 - 1) + 2(9 - 4) = 13$，且$27 - 13 = 14$。
2. 第一个在$C = 6$处成立。第二个是错误的，因为$5x$无界。第三个成立，因为商是$1 + \frac5x$。
3. 取$a_n = \frac1n$、$f(t) = \log t$和$H(t) = \log t + \gamma + E(t)$，其中满足$\lvert E(t) \rvert \le \frac1t$。则和为$H(x) \log x - \int_1^x \frac{H(t)}{t}\, dt$。含有$\gamma$的项相互抵消。剩下的是$\log^2 x - \frac12 \log^2 x = \frac12 \log^2 x$，即项$E(x) \log x = O(\frac{\log x}{x})$和$-\int_1^x \frac{E(t)}{t}\, dt$。最后一个积分收敛，它在$x$之后的部分至多为$\frac1x$。所以对$x \ge 2$，该和等于$\frac12 \log^2 x + c + O(\frac{\log x}{x})$。
:::

::: answer chk:ands-convergence
1. $1 \le \sigma_c \le 2$，因此$1 \le \sigma_a \le 3$。
2. 各项的绝对值至多为$5 n^{1/2 - \sigma}$。所以级数在$\sigma > \frac32$时收敛，且绝对收敛。
3. 这里$0 \le A(x) \le 1$。所以绝对值至多为$\lvert s \rvert \int_1^\infty x^{-\sigma - 1}\, dx = \frac{\lvert s \rvert}{\sigma}$。
:::

::: answer chk:ands-uniqueness
1. 该函数为$\zeta(s)$，因此序列恒为1。恒等式是$\tau * \mu = \mathbf{1}$，这是$\tau = \mathbf{1} * \mathbf{1}$的默比乌斯反演。
2. 系数是$\mu * \mu$的系数。它们是$1$，然后是$2\mu(1)\mu(2) = -2$和$2\mu(1)\mu(3) = -2$，对$n = 4$，我们得到$2\mu(1)\mu(4) + \mu(2)^2 = 1$。
3. 不。对于实数 $s \to \infty$，狄利克雷级数趋于 $a_1$，正如 @thm:ands-uniqueness 的证明所示。但 $\sin s$ 没有极限。
:::

::: answer chk:ands-euler-product
1. 只有素数2处的因子改变，从$\frac{1}{1 - 2^{-s}}$变为1。级数是$(1 - 2^{-s})\, \zeta(s)$。
2. 当$k$为偶数时在$p^k$处取 1，当$k$为奇数时取 0。所以这个函数在平方数处取 1，在其他处取 0，它的级数是$\zeta(2s)$。
3. 该级数是$\zeta(s) \cdot \frac{1}{\zeta(2s)}$。所以$\mu^2 = \mathbf{1} * g$，其中$g(d^2) = \mu(d)$，且如果$n$不是平方数，则$g(n) = 0$。
:::

::: answer chk:ands-landau
1. 不对。当$n$任意大时，$\lambda(n)$仍可正可负，所以该引理不适用。
2. 有限的$\sigma_c$会是一个奇点。级数在某处收敛，因为$F$是它的和。所以$\sigma_c = -\infty$，级数处处收敛。
3. 中心$b = \sigma_c + 1$和点$c = \sigma_c - \delta$需要实数$\sigma_c$。若$\sigma_c = -\infty$，则没有点会使函数奇异。
:::

::: answer chk:ands-mean-values
1. 第一个和是$\lfloor \frac{10}{1} \rfloor + \lfloor \frac{10}{2} \rfloor = 15$。第二个是$10 + 5 + 3 + 2 + 2 = 22$。乘积是$2 \cdot 5 = 10$。所以$D(10) = 15 + 22 - 10 = 27$。
2. 对奇数$n$，$f(n) = 1$；对偶数$n$，$f(n) = 1 - 1 = 0$。平均值是$1 - \frac12 = \frac12$。
3. 切比雪夫界指出，当$x \ge 2$时，$\Lambda$的平均值$\frac{\psi(x)}{x}$保持在两个正常数之间。它们没有说明它有极限。该极限存在且等于1，是第三章的素数定理。
:::

::: answer chk:ands-mertens
1. $\log \log 10^{100} + B = \log 230.26 + 0.2615 = 5.70$。误差项很小，因为$\frac{1}{\log x}$是$0.004$。
2. 差是 $\log \log x^2 - \log \log x + O(\frac{1}{\log x}) = \log 2 + O(\frac{1}{\log x})$。极限是 $\log 2$。
3. 它是这些素数上$1 - \frac1p$的乘积，约为$\frac{\log 10^3}{\log 10^6} = \frac12$。精确的乘积是$0.5019$。
:::

::: answer chk:ands-computing
1. 不超过$\sqrt{122}$的素数是 2、3、5、7 和 11。对于$120 = 2^3 \cdot 3 \cdot 5$，其余部分是 1，此时$\tau = 16$和$\mu = 0$。对于$121 = 11^2$，其余部分是 1，此时$\tau = 3$和$\mu = 0$，以及$\Lambda = \log 11$，因为有一个素数。对于 122，其余部分是素数 61，所以$\tau = 4$和$\mu = 1$。
2. 值$\tau(n)$需要指数$e$。全部除完后剩下的数能说明是否存在一个大于$\sqrt v$的素数。
3. 两项，$k = 2$和$k = 3$。和$\frac1k \sum_{p > 1000} p^{-k}$在$k = 2$时为$6 \cdot 10^{-5}$，在$k = 3$时为$2 \cdot 10^{-8}$。项$k = 4$为0，项$k = 5$约为$7 \cdot 10^{-15}$。
:::

## 练习题

::: solution exr:ands-abscissas
对于$a_n = (-1)^n$我们有带相反符号的交错级数，因此得到$\sigma_c = 0$和$\sigma_a = 1$。

对于$a_n = \log n$，级数在$s = 1$处发散，因为$\frac{\log n}{n} \ge \frac1n$对$n \ge 3$成立。对于$\sigma > 1$，选取$\varepsilon$满足$0 < \varepsilon < \sigma - 1$。则$\log n = O_\varepsilon(n^\varepsilon)$，且级数绝对收敛。所以$\sigma_c = \sigma_a = 1$。

对于$a_n = 2^{-n}$，各项$2^{-n} n^{-\sigma}$对每个实数$\sigma$的和都收敛。所以$\sigma_c = \sigma_a = -\infty$。
:::

::: solution exr:ands-squarefree-series
这两个函数都是乘性的，且绝对值至多为1，所以级数在$\sigma > 1$时绝对收敛。当$X = p^{-s}$时，因子为
$$ 1 + X = \frac{1 - X^2}{1 - X} , \qquad 1 - X + X^2 - \cdots = \frac{1}{1 + X} = \frac{1 - X}{1 - X^2} . $$
所以$\mu(n)^2$的级数是$\frac{\zeta(s)}{\zeta(2s)}$，$\lambda(n)$的级数是$\frac{\zeta(2s)}{\zeta(s)}$。它们的乘积是1。由@thm:ands-product和@thm:ands-uniqueness得$\mu^2 * \lambda = \varepsilon$，所以这两个函数在卷积意义下互为逆。
:::

::: solution exr:ands-sqrt-sum
取$a_n = 1$和$f(t) = \sqrt t$。由$\lfloor t \rfloor = t - \{t\}$得
$$ \sum_{n \le x} \sqrt n = \lfloor x \rfloor \sqrt x - \int_1^x \frac{\lfloor t \rfloor}{2 \sqrt t}\, dt = x^{3/2} - \{x\} \sqrt x - \frac{x^{3/2} - 1}{3} + \int_1^x \frac{\{t\}}{2 \sqrt t}\, dt . $$
最后一个积分在 0 与$\sqrt x - 1$之间。所以和是$\frac23 x^{3/2} + \frac13 - \{x\} \sqrt x + O(\sqrt x)$，这就是要证的结论。对于$x = 100$，和是$671.463$，且$\frac23 \cdot 1000 = 666.667$。差$4.80$约为$\frac12 \sqrt x$，因为$\{t\}$平均为$\frac12$。
:::

::: solution exr:ands-loglog
取$a_n = \frac1n$、$m = 2$和$f(t) = \frac{1}{\log t}$。然后将$A(t) = H(t) - 1 = \log t + \gamma - 1 + E(t)$与$\lvert E(t) \rvert \le \frac1t$结合，再得$f'(t) = -\frac{1}{t \log^2 t}$。所以
$$ \sum_{2 \le n \le x} \frac{1}{n \log n} = \frac{A(x)}{\log x} + \int_2^x \frac{dt}{t \log t} + (\gamma - 1) \int_2^x \frac{dt}{t \log^2 t} + \int_2^x \frac{E(t)}{t \log^2 t}\, dt . $$
第一个积分是$\log \log x - \log \log 2$，第二个是$\frac{1}{\log 2} - \frac{1}{\log x}$。含$\frac{\gamma - 1}{\log x}$的两项相互抵消。第三个积分在$x \to \infty$时收敛，它在$x$之后的部分至多为$\frac{1}{\log^2 x} \int_x^\infty \frac{dt}{t^2} = \frac{1}{x \log^2 x}$。所以和是$\log \log x + c + O(\frac{1}{x \log x})$，其中
$$ c = 1 - \log \log 2 + \frac{\gamma - 1}{\log 2} + \int_2^\infty \frac{E(t)}{t \log^2 t}\, dt . $$
一个程序给出$c = 0.79468$。
:::

::: solution exr:ands-gap
对于$\delta = 0$，取$\zeta(s)$，满足$\sigma_c = \sigma_a = 1$。对于$\delta = 1$，取交错级数。对于$0 < \delta < 1$，令$a_n = (-1)^{n + 1} + n^{-\delta}$为交错级数与$\zeta(s + \delta)$之和。

交错级数在$\sigma > 0$时收敛，$\zeta(s + \delta)$的级数在$\sigma > 1 - \delta$时收敛、在$\sigma < 1 - \delta$时发散。所以和在$\sigma > 1 - \delta$时收敛。对于$0 < \sigma < 1 - \delta$，两个级数中一个收敛、另一个发散，所以和发散。由此得$\sigma_c = 1 - \delta$。当$n$很大时，有$\frac12 \le \lvert a_n \rvert \le 2$。所以绝对值级数收敛当且仅当$\zeta(\sigma)$收敛，从而$\sigma_a = 1$。距离为$\delta$。
:::

::: solution exr:ands-growth
设$L$为右边的上界。

首先，$L \ge 0$。若$A(x) \to 0$，则$\sum a_n$收敛。但它不收敛，因此存在一个$c > 0$，满足$\lvert A(n) \rvert \ge c$，对无穷多个$n$成立。对于这些$n$，其商至少为$\frac{\log c}{\log n}$，且该值趋于0。

其次，$L \le \sigma_c$。我们可以假设$\sigma_c$有限。对每个$\theta > \sigma_c \ge 0$，由@prop:ands-integral-formula得$A(x) = O(x^\theta)$。所以对所有这样的$\theta$，有$L \le \theta$。

第三，$\sigma_c \le L$。我们可以假设$L$有限。令$\sigma > \theta > L$。则$\theta > 0$，且对所有充分大的$x$有$\lvert A(x) \rvert \le x^\theta$。所以对所有$x \ge 1$有$\lvert A(x) \rvert \le C x^\theta$。在
$$ \sum_{n \le x} \frac{a_n}{n^\sigma} = \frac{A(x)}{x^\sigma} + \sigma \int_1^x \frac{A(u)}{u^{\sigma + 1}}\, du $$
第一项趋于0，且积分收敛。所以级数在每个实数$\sigma > L$处收敛。

对于$a_n = 2^{-n}$，级数收敛，且$A(x) \to 1$。因此右边为0，但$\sigma_c = -\infty$。对收敛级数，须用尾项$\sum_{n > x} a_n$代替$A(x)$，如@eq:ands-tail-formula所示。
:::

::: solution exr:ands-phi-mean
1. 由@prop:arf-phi-mobius得$\frac{\varphi(n)}{n} = \sum_{d \mid n} \frac{\mu(d)}{d}$。因此属于@thm:ands-mean-value的情形，其中$g(d) = \frac{\mu(d)}{d}$，再由@eq:ands-mean-sum
$$ \sum_{n \le x} \frac{\varphi(n)}{n} = x \sum_{d \le x} \frac{\mu(d)}{d^2} + O\Big( \sum_{d \le x} \frac1d \Big) = \frac{6}{\pi^2}\, x + O(\log x) . $$
这里$\sum_{d > x} \frac{1}{d^2} \le \frac2x$，所以整个级数的代价只需$O(1)$。再除以$x$。

2. 设$P(x) = \frac{6}{\pi^2} x + E(x)$为第1部分的和，其中$E(x) = O(\log x)$对$x \ge 2$成立，且$E$在$[1, 2]$上有界。取$f(t) = t$作分部求和得
$$ \sum_{n \le x} \varphi(n) = x P(x) - \int_1^x P(t)\, dt = \frac{6}{\pi^2} \Big( x^2 - \frac{x^2 - 1}{2} \Big) + O(x \log x) = \frac{3}{\pi^2}\, x^2 + O(x \log x) . $$
对于$x = 1000$，和为 304 192，主项是 303 963.6。
:::

::: solution exr:ands-two-omega-sum
1. 由@ex:ands-two-omega可知，$2^{\omega(n)}$的级数等于$\zeta(s)^2 \cdot \frac{1}{\zeta(2s)}$。第一个因子是$\tau$的级数。第二个因子在$d^2$处的系数是$\mu(d)$，其余处为0。乘积对应卷积，其系数唯一。

2. 以及第3步。将公式对$n \le x$求和。对固定的$d$，写出$n = d^2 k$。于是由@thm:ands-divisor得
$$ \sum_{n \le x} 2^{\omega(n)} = \sum_{d \le \sqrt x} \mu(d)\, D\Big( \frac{x}{d^2} \Big) = x \sum_{d \le \sqrt x} \frac{\mu(d)}{d^2} \big( \log x - 2 \log d + 2\gamma - 1 \big) + O\Big( \sum_{d \le \sqrt x} \frac{\sqrt x}{d} \Big) . $$
误差是$O(\sqrt x \log x)$。我们将对$d$的求和扩展到所有$d$。其中$d > \sqrt x$的部分，对$\frac{1}{d^2}$为$O(\frac{1}{\sqrt x})$，对$\frac{\log d}{d^2}$为$O(\frac{\log x}{\sqrt x})$。乘以$x$和$\log x$之后，这个结果又是$O(\sqrt x \log x)$。级数$\sum \mu(d) d^{-s} = \frac{1}{\zeta(s)}$的导数是$-\sum \mu(d) (\log d) d^{-s} = -\frac{\zeta'(s)}{\zeta(s)^2}$。因此
$$ \sum_{n \le x} 2^{\omega(n)} = \frac{6}{\pi^2}\, x \Big( \log x + 2\gamma - 1 - \frac{2\zeta'(2)}{\zeta(2)} \Big) + O(\sqrt x \log x) . $$
取$\zeta'(2) = -0.93755$，第二项是$0.78687\, x$。对于$x = 10^6$，求和为9185685。减去$\frac{6}{\pi^2} x \log x$，再除以$x$：结果是$0.78686$。
:::

::: solution exr:ands-circle
设 $R = \sqrt x \ge 1$，设 $N$为满足 $\lvert P \rvert \le R$的格点个数。在每个格点周围放置一个边长为 1 的正方形，其中心为 $P$，边与坐标轴平行。这些正方形仅在边界处相交，因此它们的并集 $U$的面积为 $N$。正方形上任意一点到其中心的距离至多为 $\frac{\sqrt2}{2}$。

因此$U$位于半径为$R + \frac{\sqrt2}{2}$的圆盘内，且$N \le \pi (R + \frac{\sqrt2}{2})^2$。

设点$Q$满足$\lvert Q \rvert \le R - \frac{\sqrt2}{2}$。把它的坐标四舍五入到最接近的整数，得到一个格点$P$，它所在的正方形满足$Q$，且$\lvert P \rvert \le \lvert Q \rvert + \frac{\sqrt2}{2} \le R$。因此$Q$在$U$内。于是$U$包含半径为$R - \frac{\sqrt2}{2}$的圆盘，且$N \ge \pi (R - \frac{\sqrt2}{2})^2$。综合起来
$$ \lvert N - \pi x \rvert \le \pi \Big( \sqrt2\, R + \frac12 \Big) \le \pi \Big( \sqrt2 + \frac12 \Big) \sqrt x < 6.02 \sqrt x . $$
从$n = 1$的和是$N - 1$。由于$1 \le \sqrt x$，其误差小于$7.02 \sqrt x$。
:::

::: solution exr:ands-omega-mean
$\omega(n)$统计的是满足$p$且整除$n$的质数的个数。交换求和顺序：
$$ \sum_{n \le x} \omega(n) = \sum_{p \le x} \Big\lfloor \frac xp \Big\rfloor = x \sum_{p \le x} \frac1p + O(\pi(x)) . $$
由@thm:cheb-bounds$\pi(x) = O(\frac{x}{\log x})$。除以$x$，并使用@eq:ands-mertens-second。对于$x = 10^6$，平均值为$2.8537$，且$\log \log x + B = 2.8873$。
:::

::: solution exr:ands-turan
1. 有$\omega(n)^2 = \sum_{p \mid n} \sum_{q \mid n} 1$，其中$p$和$q$是素数。若$p \ne q$，则$n$恰好当$pq$时被整除，而这在$n \le x$中至多有$\frac{x}{pq}$种情况成立。满足$p = q$的配对至多给出$\frac xp$。因此总和至多为$x \sum_{p, q \le x} \frac{1}{pq} + x \sum_{p \le x} \frac1p = x(P^2 + P)$。

2. 对于$x \ge 16$有$L > 1$。由梅滕斯$P = L + O(1)$得，因此$x(P^2 + P) = xL^2 + O(xL)$。由@exr:ands-omega-mean得$\sum_{n \le x} \omega(n) = xL + O(x)$。所以
$$ \sum_{n \le x} (\omega(n) - L)^2 = \sum_{n \le x} \omega(n)^2 - 2L \sum_{n \le x} \omega(n) + L^2 \lfloor x \rfloor \le xL^2 - 2xL^2 + xL^2 + O(xL) = O(xL) . $$
含有$L^2$的项相消。这就是整个证明的关键。

3. 每个例外对第2部分的和的贡献都大于$L^{3/2}$。因此例外至多有$O(xL)/L^{3/2} = O(x/\sqrt L)$个。除以$x$后趋于0。

在概率语言中，这便是方差的切比雪夫不等式。其收敛速度很慢：在$x = 10^6$处有$L = 2.63$和$L^{3/4} = 2.06$，有$4.5$%的整数是例外。
:::

::: solution exr:ands-lcm
由@eq:ands-mertens-first可知，存在常数$C_0$，使得对所有$x \ge 1$有$\big\lvert \sum_{m \le x} \frac{\Lambda(m)}{m} - \log x \big\rvert \le C_0$。因此对于$1 \le u < v$
$$ \log \frac vu - 2C_0 \le \sum_{u < m \le v} \frac{\Lambda(m)}{m} \le \log \frac vu + 2C_0 . $$

下界。取$v = n$和$u = \frac nK$，满足$K = e^{2C_0 + 1}$与$n \ge K$。其和至少为$\log K - 2C_0 = 1$。每一项至多为$\frac Kn \Lambda(m)$。所以$\psi(n) \ge \frac nK$，且$c = \frac1K$是可能的。

上界。取$v = x$和$u = \frac x2$，满足$x \ge 2$。每一项至少为$\frac{\Lambda(m)}{x}$，所以$\psi(x) - \psi(\frac x2) \le x(\log 2 + 2C_0)$。只要该数不小于2，就对$x = n, \frac n2, \frac n4, \dots$使用此结果，并注意对$t < 2$有$\psi(t) = 0$。总和至多为$n(1 + \frac12 + \frac14 + \cdots)(\log 2 + 2C_0)$，因此$C = 2(\log 2 + 2C_0)$是可能的。

我们证明@eq:ands-mertens-first时使用了切比雪夫的上界。此处的新信息是下界：$\frac{\Lambda(m)}{m}$的平均值表明，素数之间不会出现很长的间隔。
:::

::: solution exr:ands-tau-size
1. 把$n = \prod p^k$写在整除$n$的素数上，于是$k \ge 1$。因此$\frac{\tau(n)}{n^\delta} = \prod \frac{k + 1}{p^{k\delta}}$。若$p^\delta \ge 2$，则$p^{k\delta} \ge 2^k \ge k + 1$，该因子至多为1。若$p^\delta < 2$，则$p < 2^{1/\delta}$，所以这样的素数少于$2^{1/\delta}$个。对它们
$$ p^{k\delta} \ge 2^{k\delta} = e^{k\delta \log 2} \ge k \delta \log 2 , \qquad \frac{k + 1}{p^{k\delta}} \le \frac{k}{p^{k\delta}} + 1 \le \frac{1}{\delta \log 2} + 1 . $$

2. 设 $\varepsilon > 0$，取 $\delta = \frac{(1 + \varepsilon) \log 2}{\log \log n}$ 当 $n$ 足够大时。则 $2^{1/\delta} = (\log n)^{1/(1 + \varepsilon)}$。第一部分给出
$$ \log \tau(n) \le (1 + \varepsilon) \log 2 \cdot \frac{\log n}{\log \log n} + (\log n)^{1/(1 + \varepsilon)} \log \Big( 1 + \frac{\log \log n}{(1 + \varepsilon) \log^2 2} \Big) . $$
第二项除以$\frac{\log n}{\log \log n}$趋于0。由于$\varepsilon$是任意的，此即结论。

3. 设 $N = \prod_{p \le y} p$。则 $\tau(N) = 2^{\pi(y)}$，且 $\log N = \theta(y) \le \pi(y) \log y$。在证明 @prop:ands-phi-minimal时我们看到 $\log \log N = \log y + O(1)$。所以
$$ \log \tau(N) = \pi(y) \log 2 \ge \log 2 \cdot \frac{\log N}{\log y} = (1 + o(1)) \log 2 \cdot \frac{\log N}{\log \log N} . $$
:::

::: solution exr:ands-zeros
1. 假设并非所有$a_n$都为0，设$m$是满足$a_m \ne 0$的最小下标。选取一个实数$\sigma_1 > \sigma_a$。对于$\sigma \ge \sigma_1$及每一个$t$，证明@thm:ands-uniqueness中的估计给出
$$ \lvert m^s F(s) - a_m \rvert \le \Big( \frac{m}{m + 1} \Big)^{\sigma - \sigma_1} \sum_{n > m} \lvert a_n \rvert \Big( \frac mn \Big)^{\sigma_1} . $$
右边与$t$无关，并且当$\sigma \to \infty$时趋于0。在$s = s_k$处，左边对每一个$k$都是$\lvert a_m \rvert > 0$。这是一矛盾，因为$\sigma_k \to \infty$。

2. 函数$1 - 2^{-s}$是系数为$1, -1, 0, 0, \dots$的狄利克雷级数。它处处收敛，且在$s = \frac{2\pi i k}{\log 2}$处对每个整数$k$取值为0。这些零点位于半平面$\sigma > -1$内。它们没有极限点，因此不违反恒等定理，且其实部不增长。
:::

::: solution exr:ands-dirichlet-paper
1. 本部分为阅读内容。需注意以下几点：源文本以何种量从两个角度计数？它在求和中如何分割？对被重复计数的配对，它怎么处理？它如何处理$\frac1a$的求和，以及欧拉常数在哪里出现？对于$\varphi$，需看源文本是用函数$\mu$，还是用$\varphi$的求和之间的等式。对于$\tau$，源文本取最小整数$m \ge \sqrt n$和$k = \lfloor \frac nm \rfloor$，合并具有相同$\lfloor \frac nd \rfloor$的项。这得到引理中的$y = m$与$z = \frac nm$，且乘积$mk$被减去一次。

2. 用$0 \le r < d$写出$n = qd + r$。数$\lfloor \frac{2n}{d} \rfloor - 2 \lfloor \frac nd \rfloor$在$r \ge \frac d2$时为1，在$r < \frac d2$时为0。因此，具有$r \ge \frac d2$的$d \le n$的个数是
$$ \sum_{d \le n} \Big\lfloor \frac{2n}{d} \Big\rfloor - 2 \sum_{d \le n} \Big\lfloor \frac nd \Big\rfloor = \big( D(2n) - n \big) - 2 D(n) . $$
在第一个和中，我们从$n + 1$到$2n$中漏掉了$d$，其中每一项都有$\lfloor \frac{2n}{d} \rfloor = 1$。由@thm:ands-divisor，这等于
$$ 2n \log 2n + 2(2\gamma - 1) n - n - 2n \log n - 2(2\gamma - 1) n + O(\sqrt n) = (2 \log 2 - 1)\, n + O(\sqrt n) . $$
带有$r < \frac d2$的部分是$2 - 2 \log 2 + O(\frac{1}{\sqrt n})$。对于$n = 1000$，有620个这样的$d$，对于$n = 10^6$，有613 772个。
:::

::: solution exr:ands-mertens-paper
1. 设$L(t) = \sum_{p \le t} \frac{\log p}{p} = \log t + r(t)$，其中$\lvert r(t) \rvert \le C$，并设$f(t) = \frac{1}{t^\delta \log t}$。此函数递减趋于0。对素数$p > x$进行分部求和得
$$ \sum_{p > x} \frac{1}{p^{1 + \delta}} = -\int_x^\infty \big( L(t) - L(x) \big) f'(t)\, dt = -\int_x^\infty (\log t - \log x) f'(t)\, dt - \int_x^\infty \big( r(t) - r(x) \big) f'(t)\, dt . $$
无穷远处的边界项为0，因为$L(t) f(t) \to 0$。分部积分：第一个积分是$\int_x^\infty \frac{f(t)}{t}\, dt = \int_x^\infty \frac{dt}{t^{1 + \delta} \log t}$。第二个积分的绝对值至多为$2C \int_x^\infty \lvert f'(t) \rvert\, dt = 2C f(x) \le \frac{2C}{\log x}$。

2. 令$\log t = \frac v\delta$和$a = \delta \log x$。积分变成$\int_a^\infty \frac{e^{-v}}{v}\, dv = -e^{-a} \log a + \int_a^\infty e^{-v} \log v\, dv$。当$\delta \to 0$时，有$a \to 0$，所以它等于$-\log \delta - \log \log x + J + o(1)$，其中$J = \int_0^\infty e^{-v} \log v\, dv$。

为求$J$，用@eq:ands-mean-h，其中$H(u) = \log u + \gamma + \rho_1(u)$。这里当$u \ge 1$时$\lvert \rho_1(u) \rvert \le \frac1u$，当$0 < u < 1$时$\lvert \rho_1(u) \rvert \le \lvert \log u \rvert + 1$。如同在证明@lem:ands-mertens-constant时的$\delta \int_0^\infty \rho_1(u) e^{-\delta u}\, du \to 0$。作代换$v = \delta u$得$\delta \int_0^\infty e^{-\delta u} \log u\, du = J - \log \delta$。因此$-\log(1 - e^{-\delta}) = J - \log \delta + \gamma + o(1)$。左边是$-\log \delta + o(1)$。所以$J = -\gamma$。

3. 设$c = \sum_p \sum_{k \ge 2} \frac{1}{k p^k}$。由@eq:ands-log-zeta，$\sum_p p^{-1 - \delta} = -\log \delta - c + o(1)$对$\delta \to 0$成立。用第2部分减去第1部分的误差。含$\log \delta$的项相消：
$$ \sum_{p \le x} \frac{1}{p^{1 + \delta}} = \log \log x + \gamma - c + O\Big( \frac{1}{\log x} \Big) + o(1) . $$
左边是一个有限和，因此我们可以令 $\delta \to 0$。与 @eq:ands-mertens-second相比，得到 $x \to \infty$：常数是 $B = \gamma - c$，即 @lem:ands-mertens-constant。

4. 本部分是阅读内容。对于$\sum_{p \le x} \frac1p$的误差，要找一个显式上界：源材料给出$\frac{4}{\log(n + 1)} + \frac{2}{n \log n}$，其中$n = \lfloor x \rfloor$。把它与@sec:ands-mertens的表格进行比较。对于$x = 10^6$，上界是$0.29$，实际误差是$0.00004$。
:::

::: solution exr:ands-circle-error
填写$r_2(n)$的表格，用于$n \le 10^6$：对每一对满足$a, b \ge 0$和$a^2 + b^2 \le 10^6$的数，在$a^2 + b^2$处加 4；如果其中一个数是 0，则加 2；如果两个数都是 0，则加 1。然后把表格从左到右相加，并与$\pi x$比较。这大约需要$8 \cdot 10^5$对。

$\lvert E(x) \rvert\, x^{-1/2}$的最大值是$2.37$，在$x = 5$处已达到。因此，我们证明中的常数$6.02$并非最优，且$\sqrt x$对于大的$x$来说过大。$\lvert E(x) \rvert\, x^{-1/4}$的记录增长缓慢。

| $x$ | 5 183 | 40 320 | 201 600 | 574 560 |
| --- | --- | --- | --- | --- |
| $\lvert E(x) \rvert\, x^{-1/4}$ | 5.41 | 6.21 | 6.99 | 7.28 |

现在设$m(x)$为$E(n)^2$在整数$1 \le n \le x$上的平均值的平方根。

| $x$ | $10$ | $10^2$ | $10^3$ | $10^4$ | $10^5$ | $10^6$ |
| --- | --- | --- | --- | --- | --- | --- |
| $m(x)\, x^{-1/4}$ | 1.556 | 1.356 | 1.323 | 1.306 | 1.301 | 1.302 |

误差的典型大小是某个常数乘以$x^{1/4}$。最大误差略大一些，这与猜想$O_\varepsilon(x^{1/4 + \varepsilon})$相符。一次计算不能证明这一点。
:::

::: solution exr:ands-lean
Mathlib 中第一个命题记为 `vonMangoldt_sum`，对每一个自然数 $n$（当 $n = 0$ 时，两边均为 0）。第二个命题将 $\log n$ 表示为所有满足条件的 $d \le N$ 的和，交换求和顺序，并计算被 $d$ 整除且不超过 `Nat.Ioc_filter_dvd_card_eq_div` 的倍数。

```lean
import Mathlib

open Finset ArithmeticFunction

theorem sum_divisors (n : ℕ) : ∑ d ∈ n.divisors, Λ d = Real.log n :=
  vonMangoldt_sum

theorem sum_log (N : ℕ) :
    ∑ n ∈ Icc 1 N, Real.log n = ∑ d ∈ Icc 1 N, Λ d * (N / d : ℕ) := by
  have h : ∀ n ∈ Icc 1 N, Real.log n = ∑ d ∈ Icc 1 N, if d ∣ n then Λ d else 0 := by
    intro n hn
    rw [mem_Icc] at hn
    rw [← vonMangoldt_sum, ← sum_filter]
    apply sum_congr _ (fun _ _ => rfl)
    ext d
    simp only [Nat.mem_divisors, mem_filter, mem_Icc]
    constructor
    · rintro ⟨hd, h0⟩
      exact ⟨⟨Nat.pos_of_dvd_of_pos hd hn.1, (Nat.le_of_dvd hn.1 hd).trans hn.2⟩, hd⟩
    · rintro ⟨_, hd⟩
      exact ⟨hd, by omega⟩
  rw [sum_congr rfl h, sum_comm]
  apply sum_congr rfl
  intro d hd
  rw [← sum_filter, sum_const, nsmul_eq_mul, mul_comm]
  congr 2
  have := Nat.Ioc_filter_dvd_card_eq_div N d
  rw [← this]
  congr 1
```

在陈述`(N / d : ℕ)`中，是自然数的除法，即$\lfloor \frac Nd \rfloor$。
:::

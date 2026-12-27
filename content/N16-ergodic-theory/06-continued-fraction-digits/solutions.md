---
title: 答案与解法
---

## 自我检测

::: answer chk:gkm-opening
1. 我们有 $\frac{13}{5} = 2 + \frac35$、$\frac53 = 1 + \frac23$、$\frac32 = 1 + \frac12$ 和 $\frac21 = 2 + 0$。数字是 $2, 1, 1, 2$。然后轨道位于 $0$，数字停止。
2. $\lfloor \frac1x \rfloor = 3$说$3 \le \frac1x < 4$。所以$\frac14 < x \le \frac13$。
3. 这个条件是$\frac1x - 1 = x$，即$x^2 + x - 1 = 0$。所以$x = \frac{\sqrt 5 - 1}{2} = 0.6180$，所有数字都等于$1$。
:::

::: answer chk:gkm-convergents
1. 分子$p_1, p_2, p_3$是$1, 15, 16$，分母$q_1, q_2, q_3$是$7, 106, 113$。加上$3$后得到$3 + \frac{16}{113} = \frac{355}{113}$。
2. 这里$p_1 = 1$、$q_1 = 2$、$p_2 = 1$和$q_2 = 3$。两端是$\frac13$和$\frac{1 + 1}{3 + 2} = \frac25$，长度是$\frac{1}{3 \cdot 5} = \frac{1}{15}$。没有端点属于$I(2, 1) = (\frac13, \frac25)$，因为$a_2 = 1$。数字$\frac13$只有数字$3$，而$\frac25$有数字$2, 2$。
:::

::: answer chk:gkm-gauss-measure
1. 这个区间两端是$\frac{1}{k + 1}$和$\frac1k$。所以$\mu(I(k)) = \log_2 \frac{1 + 1/k}{1 + 1/(k + 1)} = \log_2 \frac{(k + 1)^2}{k (k + 2)}$。
2. 由@ex:gkm-interval可知$\log_2 \frac{1 + 3/4}{1 + 2/3} = \log_2 \frac{21}{20} = 0.0704$。长度为$\frac{1}{12} = 0.0833$。在该区间内，$\mu$的密度低于$1$。
3. 第一个坐标必须满足 $Gx = x$ 与数字 $1$，所以 $x = \frac{\sqrt 5 - 1}{2}$。第二个坐标也必须满足 $y = \frac{1}{1 + y}$，这是同一个方程。该点是 $\big( \frac{\sqrt 5 - 1}{2}, \frac{\sqrt 5 - 1}{2} \big)$。
:::

::: answer chk:gkm-ergodic
1. 我们有 $q_0 = q_1 = 1$，所以 $r = 1$ 和 $h(t) = \frac{2}{(1 + t)^2}$。它的积分是 $2 \big( 1 - \frac12 \big) = 1$。
2. 分母是 $5, 26, 135$，所以区间长度为 $\frac{1}{135 \cdot 161} = \frac{1}{21735}$。具有 $a_1 = 1$ 的点的长度为 $\frac12$。因此下界是 $\frac12 \cdot \frac12 \cdot \frac{1}{21735} = \frac{1}{86940}$，约为 $1.15 \cdot 10^{-5}$。
:::

::: answer chk:gkm-statistics
1. $c_1 + c_2 = \log_2 \big( \frac43 \cdot \frac98 \big) = \log_2 \frac32 = 0.585$.
2. 依@thm:gkm-lochs可知，我们需要约$\frac{1000}{0.9703} \approx 1031$位小数。
:::

::: answer chk:gkm-kuzmin
1. 对于$x = 0$，权重是$\frac{1}{k(k + 1)}$，值是$f(\frac1k) = \frac{k}{k + 1}$。所以$Pf(0) = \sum_k \frac{1}{(k + 1)^2} = \zeta(2) - 1 = 0.6449$。
2. 我们需要$\theta^n \log 2 < 10^{-3}$，即$n > \frac{\log(1000 \log 2)}{-\log \theta} = 23.7$。所以由上界可知，$24$步就足够了。在表中，误差在$n = 4$时已低于$10^{-3}$。
:::

::: answer chk:gkm-borel-bernstein
1. 否：$\sum \frac{1}{n^2}$收敛，因此仅发生有限次。对于常数界$10^6$，级数发散，所以$a_n \ge 10^6$对几乎每一个$x$无限次发生。
2. 将@eq:gkm-large累加到所有秩为$9$的区间上。该概率介于$\frac{1}{400}$与$\frac{2}{100}$之间。
3. 对于$s \le 2$。然后$q^{-s} \ge q^{-2}$，由@eq:gkm-error可知，收敛项是无穷多个这样的分数，即使对每一个无理数$x$也是如此。对于$s > 2$，使用$\psi(q) = q^{1 - s}$于@thm:gkm-khinchin-approx。该级数收敛，因此几乎每一个$x$仅有有限多个。
:::

::: answer chk:gkm-exceptions
1. 这里 $q_n = F_{n+1}$，其增长类似于 $\varphi^n$，与 $\varphi = \frac{1 + \sqrt 5}{2}$成正比。极限是 $\log \varphi = 0.4812$。
2. $\sqrt 3$和$\frac{1 + \sqrt 5}{2}$是二次无理数，因此它们的数字有界，且是难以逼近的。$e$的数字无界，所以$e$也无界。
3. 设$2^j$位上的数字为$j + 1$，对应$j \ge 1$；其余各位数字均为$1$。这些数字是无界的。在前$n$位中，至多有$\log_2 n$位与$1$不同，且$\frac{\log_2 n}{n} \to 0$。
:::

::: answer chk:gkm-computing
1. 开始是 $\frac uv = \frac{25}{100}$ 和 $\frac wz = \frac{26}{100}$。然后是 $k = \lfloor \frac{100}{26} \rfloor = 3$ 和 $l = \lfloor \frac{99}{25} \rfloor = 3$，所以第一位是 $3$。新的末尾是 $\frac{22}{26}$ 和 $\frac{25}{25}$。现在是 $k = 1$ 和 $l = \lfloor \frac{25}{22} \rfloor = 1$，所以第二位是 $1$。新的下端的分子是 $25 - 25 = 0$，算法结束。数字 $3, 1$ 是确定的。
2. 我们有$\frac1x < \frac vu$而不是$\frac1x = \frac vu$。如果$\frac vu$是整数，则首位数字至多为$\frac vu - 1$，即$\lfloor \frac{v - 1}{u} \rfloor$。如果$\frac vu$不是整数，两次四舍五入结果一致。
3. 在有理点意义下，$G^{n+1}x < t$精确成立当且仅当$G^n x$位于其中一个区间$(\frac{1}{k + t}, \frac1k)$内。这些区间互不相交，且满足$G^n x$在区间$k$内的$x$的集合长度为$\Phi_n(\frac1k) - \Phi_n(\frac{1}{k + t})$。对$k$求和。
:::

## 解法

::: solution exr:gkm-sqrt2
设 $x = \sqrt 2 - 1$。则 $\frac1x = \sqrt 2 + 1 = 2 + x$。所以 $a_1 = 2$ 且 $Gx = x$，并且所有数字都是 $2$。前四个是 $2, 2, 2, 2$。

数字$2$的频次是$1$，其余数字的频次都是$0$。该定律给出数字$2$的$c_2 = 0.1699$。这并不矛盾，因为@cor:gkm-frequencies讲的是几乎所有的$x$。数字$\sqrt 2 - 1$属于它所排除的零测集。
:::

::: solution exr:gkm-interval-111
分子 $p_1, p_2, p_3$ 是 $1, 1, 2$，分母是 $1, 2, 3$。根据 @prop:gkm-cylinder，两端分别是 $\frac23$ 和 $\frac{2 + 1}{3 + 2} = \frac35$。秩是奇数，因此右端点是 $\frac23$，又由于 $a_3 = 1$，它不属于该区间。所以 $I(1, 1, 1) = (\frac35, \frac23)$。

长度是 $\frac{1}{3 \cdot 5} = \frac{1}{15}$。高斯测度是 $\log_2 \frac{5/3}{8/5} = \log_2 \frac{25}{24} = 0.0589$。

$[0, \frac12]$的高斯测度是$\log_2 \frac32 = 0.5850$，大于长度$\frac12$：在$0$附近密度更大。
:::

::: solution exr:gkm-ten
我们有$a_1(x) \ge 10$当且仅当$0 < x \le \frac{1}{10}$。由@cor:bkh-time-space和@thm:gkm-ergodic可知，至少为$10$的数字所占比例几乎对每一个$x$都趋近于$\mu((0, \frac{1}{10}]) = \log_2 \frac{11}{10} = 0.1375$。这个集合的长度仅为$0.1$。高斯测度在$0$附近权重更大，因此大数字出现的频率高于长度所暗示的数值。
:::

::: solution exr:gkm-pair
由@cor:gkm-frequencies可知，频率是$\mu(I(1, 1))$。由@ex:gkm-interval得$I(1, 1) = (\frac12, \frac23)$。所以频率是$\log_2 \frac{5/3}{3/2} = \log_2 \frac{10}{9} = 0.1520$。

有$c_1 = 0.4150$比例的位置上数字为$1$。在这些位置中，下一个位置为$1$的比例是$\frac{0.1520}{0.4150} = 0.3662$，小于$0.4150$。所以$1$后面不太可能出现$1$。
:::

::: solution exr:gkm-arithmetic
设$K$是正整数。函数$f_K = \min(a_1, K)$有界，因此可积。由@cor:bkh-time-space和@thm:gkm-ergodic可知，存在一个零测集$Z_K$，使得对$x \notin Z_K$，$f_K$沿轨道的平均值趋于
$$ \int f_K \, d\mu \ge \sum_{k = 1}^K k \, c_k \ge \sum_{k=1}^K \frac{1}{k + 2} . $$
最后一步用了$\log_2(1 + u) \ge u$，其中$0 \le u \le 1$。这成立是因为对数是凹函数，且两边在$0$和$1$处相等。

设$x$在所有$Z_K$的并集之外，而该并集是零测集。由于$a_j \ge \min(a_j, K)$，
$$ \liminf_{n \to \infty} \frac1n (a_1 + \dots + a_n) \ge \sum_{k=1}^K \frac{1}{k + 2} $$
对每个$K$。当$K \to \infty$时，右边趋于$\infty$。
:::

::: solution exr:gkm-harmonic
调和平均的倒数是 $\frac1n \sum_{j \le n} \frac{1}{a_j}$。这是沿轨道的 $f(x) = \frac{1}{a_1(x)}$ 的平均值。我们有 $0 < f \le 1$，所以 $f$ 是可积的。由 @cor:bkh-time-space 和 @thm:gkm-ergodic 可知，对几乎每一个 $x$，平均值趋于
$$ \frac1H = \int f \, d\mu = \sum_{k=1}^\infty \frac{c_k}{k} = \sum_{k=1}^\infty \frac1k \log_2 \Big( 1 + \frac{1}{k(k + 2)} \Big) . $$
和是$0.5729$，且$H = 1.7454$。
:::

::: solution exr:gkm-error-rate
由@eq:gkm-error和$q_n \le q_{n+1}$可知，
$$ \frac{1}{2 q_{n+1}^2} \le \frac{1}{q_n (q_n + q_{n+1})} < \Big\lvert x - \frac{p_n}{q_n} \Big\rvert < \frac{1}{q_n q_{n+1}} \le \frac{1}{q_n^2} . $$
所以$\frac1n \log \lvert x - \frac{p_n}{q_n} \rvert$位于$-\frac{\log 2}{n} - \frac2n \log q_{n+1}$与$-\frac2n \log q_n$之间。由@thm:gkm-levy可知，对几乎每个$x$，$\frac1n \log q_n$和$\frac1n \log q_{n+1} = \frac{n+1}{n} \cdot \frac{1}{n+1} \log q_{n+1}$都趋于$\frac{\pi^2}{12 \log 2}$。所以两个界都趋于$-\frac{\pi^2}{6 \log 2}$。
:::

::: solution exr:gkm-pair-law
设$(x, y)$服从分布$\widehat\mu$。由@prop:gkm-extension知，$x$服从分布$\mu$，且对每个$n$，点$\widehat{G}^n(x, y) = (G^n x, y_n)$服从分布$\widehat\mu$。所以对每个$n$，$f(G^n x, y_n)$的期望是$\int f \, d\widehat\mu$。

设 $n \ge 1$。由 @eq:gkm-extension 有 $y_n = [0; a_n, \dots, a_2, a_1 + y]$。若用 $0$ 代替 $y$，就由 @eq:gkm-reverse 得到 $\frac{q_{n-1}}{q_n} = [0; a_n, \dots, a_1]$。这两个数都是 $\psi_w$ 在 $[0, 1]$ 上对应单词 $w = (a_n, \dots, a_1)$ 的值。所以它们位于以 $I(w)$ 为端点的闭区间内，由 @eq:gkm-length 和 @prop:gkm-convergents，该区间长度至多为 $F_{n+1}^{-2}$。

函数$f$在$[0, 1]^2$上一致连续。所以$\lvert f(u, v) - f(u, v') \rvert$在$\lvert v - v' \rvert \le F_{n+1}^{-2}$上的最大值$\varepsilon_n$趋于$0$。$f \big( G^n x, \frac{q_{n-1}}{q_n} \big)$的均值与$\int f \, d\widehat\mu$相差至多$\varepsilon_n$，这就证明了结论。

取一个仅依赖于第二个坐标的$f$。$\widehat\mu$的密度是对称的，因此$\frac{q_{n-1}}{q_n}$的极限分布也是$\mu$。
:::

::: solution exr:gkm-quadratic
*数字重复。* 设 $a_{n+r} = a_n$ 对所有 $n > s$ 成立，其中 $r \ge 1$。则 $y = G^s x$ 和 $G^r y$ 的数字相同，所以由 @prop:gkm-expansion 得 $G^r y = y$。设 $p_r$、$q_r$ 属于数字 $a_{s+1}, \dots, a_{s+r}$。由 @prop:gkm-convergents 的第 2 部分得 $y = \frac{p_r + p_{r-1} y}{q_r + q_{r-1} y}$，即
$$ q_{r-1} y^2 + (q_r - p_{r-1}) y - p_r = 0 . $$
这里 $p_r \ge 1$，因此这个关于 $y$ 的多项式不是 $0$。

数$x$是$w$的前$s$位数字对应的$\psi_w(y)$。$\psi_w$的矩阵元素都是整数，行列式为$\pm 1$。所以有整数$\alpha, \beta, \gamma, \delta$，使$y = \frac{\alpha x + \beta}{\gamma x + \delta}$成立。把它代入方程并乘以$(\gamma x + \delta)^2$，得到$A x^2 + B x + C = 0$，其中$A$、$B$、$C$为整数。它们不全为$0$：否则关于$y$的方程有无穷多解。若$A$为$0$，则$x$为有理数。所以$A \ne 0$，且$x$是二次无理数。

*二次无理数。* 设$A x^2 + B x + C = 0$，其中系数为整数，且$A \ne 0$。令$f(s, t) = A s^2 + B s t + C t^2$，$y_n = G^n x$。由@prop:gkm-convergents的第 2 部分，$x$是$p_n + p_{n-1} y_n$与$q_n + q_{n-1} y_n$的商。所以$f$在这个数对处等于$0$，也就是说
$$ A_n y_n^2 + B_n y_n + C_n = 0 , \qquad A_n = f(p_{n-1}, q_{n-1}) , \quad C_n = f(p_n, q_n) , $$
其中$B_n$为整数。@eq:gkm-matrix中的矩阵行列式为$\pm 1$，所以判别式不变：$B_n^2 - 4 A_n C_n = B^2 - 4AC$。这个数不为$0$，否则$x = -\frac{B}{2A}$将为有理数。所以$A_n$、$B_n$、$C_n$不全为$0$。

由@eq:gkm-error得$p_n = q_n x + \frac{\varepsilon}{q_n}$，其中$\lvert \varepsilon \rvert < 1$。所以
$$ C_n = q_n^2 (A x^2 + B x + C) + 2 A x \varepsilon + B \varepsilon + \frac{A \varepsilon^2}{q_n^2} , \qquad \lvert C_n \rvert \le 3 \lvert A \rvert + \lvert B \rvert . $$
对$n \ge 1$，有$A_n = C_{n-1}$，所以$A_n$有相同的界。$B_n^2 = B^2 - 4AC + 4 A_n C_n$也有界。所以只有有限个三元组$(A_n, B_n, C_n)$。每个至多有两个根，所以$y_n$只取有限多个值。因此对某些$j \ge 1$和$l \ge 1$，$G^j x = G^{j+l} x$成立。这意味着对所有$n > j$，$a_{n+l} = a_n$成立。
:::

::: solution exr:gkm-periodic
设$B = b_1 b_2 \cdots b_r$，且周期从第$s$位之后开始。当$n > s$时，前$n$位包含$\lfloor \frac{n - s}{r} \rfloor$个完整周期。其余数字至多有$s + r$个，且都来自有限集。所以$\log(a_1 \cdots a_n) = \frac{n - s}{r} \log B + O(1)$。除以$n$：几何均值趋于$B^{1/r}$，即周期的几何均值。

*大于$M$。* 取整数$b > M$，令所有数字都是$b$。由@exr:gkm-quadratic可知，这个数是二次无理数。极限是$b > M$。

*接近$K_0$。* 取一个周期，含$u$个数字$2$和$v$个数字$3$。极限的对数是$\frac{u \log 2 + v \log 3}{u + v} = (1 - t) \log 2 + t \log 3$，其中$t = \frac{v}{u + v}$。这里$t$可以是$[0, 1]$中的任意有理数。由于$2 < K_0 < 3$，存在实数$t_0 \in (0, 1)$使$\log K_0$。指数函数是连续的。所以取足够接近$t_0$的有理数$t$，就能使极限与$K_0$相差不到$10^{-6}$。
:::

::: solution exr:gkm-even
偶数数字对应点集$\bigcup_j I(2j)$中的点$x$，所以由@cor:bkh-time-space可知，其占比趋于
$$ \sum_{j \ge 1} c_{2j} = \log_2 \prod_{j=1}^\infty \frac{(2j + 1)^2}{2j (2j + 2)} = \log_2 \prod_{j=1}^\infty \frac{(j + \frac12)^2}{j (j + 1)} . $$
由$\Gamma(s + 1) = s \, \Gamma(s)$可知，前$N$个因数的乘积是
$$ \frac{\Gamma(N + \frac32)^2}{\Gamma(\frac32)^2} \cdot \frac{1}{\Gamma(N + 1) \, \Gamma(N + 2)} . $$
令$n = N + 1$。则$\Gamma(N + 2) = n \, \Gamma(n)$。所以乘积是$\Gamma(\frac32)^{-2}$乘以$\frac{\Gamma(n + 1/2)}{\Gamma(n)} n^{-1/2}$的平方，后者趋于$1$。由于$\Gamma(\frac32) = \frac12 \Gamma(\frac12) = \frac{\sqrt \pi}{2}$（@ex:tech-gamma-half），无穷乘积是$\frac4\pi$。

偶数的占比是 $\log_2 \frac4\pi = 0.3485$。约 $65$% 的数字是奇数。
:::

::: solution exr:gkm-bounded
整数平移不改变任何东西，所以设 $x \in X$。令 $\delta(q) = \min_p \lvert x - \frac pq \rvert$。数字都是整数，所以从某个 $n_0$ 起，对所有 $n$ 都有 $a_n \le M$，且对无穷多个 $n$，有 $a_n = M$。

*上界。* 对每个满足$a_{n+1} = M$的$n$，由@eq:gkm-error得$q_n^2 \, \delta(q_n) < \frac1M$。这样的$q_n$有无穷多个，且$q_n \to \infty$。

*下界。* 设$Q > q_{n_0}$为整数。$x$到分母小于$Q$的分数的最小距离为$\delta > 0$。设$\frac pq$是分母为$q^2 \delta \ge 1$的分数，$\frac{p'}{q'}$是它的最简形式，所以$q' \le q$。

- 如果 $q' < Q$，那么 $q^2 \lvert x - \frac pq \rvert \ge q^2 \delta \ge 1$。
- 如果$q' \ge Q$且该分数是一个收敛项$\frac{p_n}{q_n}$，那么$n > n_0$和$a_{n+1} \le M$。所以$q^2 \lvert x - \frac pq \rvert \ge q_n^2 \lvert x - \frac{p_n}{q_n} \rvert \ge \frac{1}{M + 2}$由@eq:gkm-error得出。
- 如果$q' \ge Q$且该分数不是收敛项，则$q^2 \lvert x - \frac pq \rvert \ge \frac12$由@lem:gkm-legendre得出。

由于$M \ge 1$，有$\frac{1}{M + 2} < \frac12$。所以对所有大的$q$，$q^2 \delta(q) \ge \frac{1}{M + 2}$成立。

若$a_n \le M$对所有$n \ge 1$成立，则后两种情况涵盖所有分数，无需$Q$。因此，界$\frac{1}{(M + 2) q^2}$对它们全部成立。
:::

::: solution exr:gkm-log
设对于$n \ge 1$，有$b_1 = 1$和$b_{n+1} = n \log 4$。所有这些数都至少为$1$，且$\sum \frac{1}{b_n} = \infty$。由@thm:gkm-borel-bernstein，几乎每一个$x$都有$a_{n+1} \ge n \log 4$对无穷多个$n$成立。

由 @thm:gkm-levy 几乎每个 $x$ 都有 $\frac1n \log q_n \to 1.18657$，且这一点小于 $\log 4 = 1.386$。因此，对于所有大的 $n$，都有 $\log q_n \le n \log 4$。对于同时具有这两个性质的 $n$，@eq:gkm-error 给出
$$ \Big\lvert x - \frac{p_n}{q_n} \Big\rvert < \frac{1}{a_{n+1} q_n^2} \le \frac{1}{n \log 4 \cdot q_n^2} \le \frac{1}{q_n^2 \log q_n} . $$
这样的分数有无穷多个，并且互不相同。
:::

::: solution exr:gkm-monotone
设$f$是定义在$[0, 1]$上不减少的函数，并且有界。设$0 \le x < x' \le 1$，并令$u_k = f(\frac{1}{k + x})$。则$f(\frac{1}{k + x'}) \le u_k$，因此$Pf(x') \le \sum_k \pi_k(x') \, u_k$。$u_k$关于$k$不增加。设$u$是它们的极限。在$s_k = \pi_1 + \dots + \pi_k \to 1$下，分部求和给出
$$ \sum_k \pi_k(x') \, u_k = u + \sum_k s_k(x') (u_k - u_{k+1}) \le u + \sum_k s_k(x) (u_k - u_{k+1}) = Pf(x) . $$
该不等式成立，因为$u_k - u_{k+1} \ge 0$，且$s_k = \frac{k}{k + 1 + x}$关于$x$递减（@eq:gkm-weights）。所以$Pf$不增加。用$-f$代替$f$，可知若$f$不增加，则$Pf$不减少。

$m$关于$\mu$的密度是$f_0(x) = (1 + x) \log 2$，它递增。所以，当$n$为偶数时$f_n = P^n f_0$不减少，当$n$为奇数时不增加。由@thm:gkm-kuzmin的证明，
$$ D_n(t) = m \{ G^n x < t \} - \log_2(1 + t) = \int_0^t (f_n - 1) \, d\mu , \qquad D_n(0) = D_n(1) = 0 . $$
设 $n$ 为偶数。则 $f_n - 1$ 不会减少。因此，在某一点之前不超过 $0$，之后至少为 $0$。所以 $D_n$ 首先不增加，然后不减少。两端值均为 $0$，故为 $D_n \le 0$。当 $n$ 为奇数时，符号相反，且为 $D_n \ge 0$。因此 $D_n(t)$ 的符号为 $(-1)^{n+1}$ 或为 $0$。
:::

::: solution exr:gkm-largest
*有间隔的数字。* 设$I = I(w)$的阶为$r$。由@cor:gkm-mixing的证明，$G^r$作用在$\mu$限制于$I$的部分上，再除以$\mu(I)$，所得结果关于$\mu$有密度$f$。由该处的公式和@eq:gkm-derivative，它等于一个常数乘以
$$ \frac{1 + t}{(1 + \psi_w(t)) (q_r + q_{r-1} t)^2} = \frac{1 + t}{\big( (q_r + p_r) + (q_{r-1} + p_{r-1}) t \big) (q_r + q_{r-1} t)} . $$
$\log f$的导数是$\frac{1}{1 + t}$减去两项。这两项都在$0$与$1$之间，因为$q_{r-1} \le q_r$且$q_{r-1} + p_{r-1} \le q_r + p_r$。所以$\lvert (\log f)' \rvert \le 2$。$f$的积分是$1$，所以存在某点使$f = 1$。由此得到$f \le e^2$和$\lvert f' \rvert \le 2 e^2 < 15$。由@thm:gkm-kuzmin，对每个$g \ge 0$和每个博雷尔集$B$，
$$ \lvert \mu(A \cap G^{-(r + g)}B) - \mu(A) \mu(B) \rvert \le 15 \, \theta^g \mu(A) \mu(B) \qquad (*) $$
对$A = I$。把这些不等式相加。于是，对每个$A$，若它是秩为$r$的区间之并，则$(*)$成立。

*事件。* 固定$s > 0$，令$N = \lfloor \frac{s n}{\log 2} \rfloor + 1$。令$A_j = \{ a_j \ge N \}$和$p = \mu(A_j) = \log_2(1 + \frac1N)$。则$n p \to \frac1s$。我们需要求$V = \{ L_n < N \}$的测度的极限，其中对任何满足$j \le n$的$A_j$都不发生。由$(*)$取$g = 0$，对$i < j$有$\mu(A_i \cap A_j) \le 16 p^2$。

*分块。* 固定$k$，令$l = \lfloor \frac nk \rfloor$和$g = \lfloor \sqrt n \rfloor$。对$i = 1, \dots, k$，设$V_i$为事件：对$(i - 1) l < j \le i l - g$中的任何$A_j$都不发生。集合$V_1 \cap \dots \cap V_i$除去有理点后是秩为$i l - g$的区间之并，且$V_{i+1} = G^{-i l} V_1$。所以我们分$k - 1$步使用$(*)$，得到
$$ \lvert \mu(V_1 \cap \dots \cap V_k) - \mu(V_1)^k \rvert \le 15 k \, \theta^g \to 0 \qquad (n \to \infty) . $$
至多有$k g + k$个位置在分块之外，且$(k g + k) p \to 0$。所以$\mu(V) - \mu(V_1)^k \to 0$。

*一个块。* 第一块中某个$A_j$发生的概率至多为$l p$，至少为$(l - g) p - \sum_{i < j \le l} \mu(A_i \cap A_j) \ge (l - g) p - 8 l^2 p^2$。由于$l p \to \frac{1}{k s}$且$g p \to 0$，$\mu(V_1)$的所有极限点都在$1 - \frac{1}{k s}$与$1 - \frac{1}{k s} + \frac{8}{k^2 s^2}$之间。所以，对$k > \frac1s$，$\mu(V)$的所有极限点都介于
$$ \Big( 1 - \frac{1}{k s} \Big)^k \qquad \text{and} \qquad \Big( 1 - \frac{1}{k s} + \frac{8}{k^2 s^2} \Big)^k . $$
这对每个这样的$k$都成立。当$k \to \infty$时，两个界都趋于$e^{-1/s}$。所以$\mu(V) \to e^{-1/s}$。最后，$L_n \le \frac{s n}{\log 2}$与$L_n < N$含义相同，因为$L_n$是整数。
:::

::: solution exr:gkm-nearest
设$h(x) = \frac{1}{\varphi + x} + \frac{1}{\varphi^2 - x}$。由@prop:mps-transfer，只需证明对几乎每个$y$，它在映射下的原像$x$上的$x^2 h(x)$之和为$h(y)$，因为$\lvert T'(x) \rvert = x^{-2}$。

*原像。* 设 $0 < y < \frac12$。我们有 $Tx = y$ 当且仅当 $\frac1x = k + y$ 或 $\frac1x = k - y$ 对某个整数 $k$ 成立。由于 $x \le \frac12$，我们需要 $\frac1x \ge 2$。因此在第一种情况下有 $k \ge 2$，在第二种情况下有 $k \ge 3$。

*一项。* 设$x = \frac1s$。由$\varphi^2 = \varphi + 1$，
$$ \frac{1}{s^2} \cdot \frac{1}{\varphi + \frac1s} = \frac{1}{s (\varphi s + 1)} = \frac1s - \frac{1}{s + \varphi^{-1}} , \qquad \frac{1}{s^2} \cdot \frac{1}{\varphi^2 - \frac1s} = \frac{1}{s (\varphi^2 s - 1)} = \frac{1}{s - \varphi^{-2}} - \frac1s . $$
令$u(s) = \frac{1}{s - \varphi^{-2}}$。我们有$\varphi^{-1} + \varphi^{-2} = 1$。所以这两项之和为$\frac{1}{s - \varphi^{-2}} - \frac{1}{s + \varphi^{-1}} = u(s) - u(s + 1)$。

*和。* 这两个级数都 telescoping，且$u(s) \to 0$。由$\varphi^{-2} = 2 - \varphi$，它们的和为
$$ u(2 + y) + u(3 - y) = \frac{1}{\varphi + y} + \frac{1}{1 + \varphi - y} = h(y) . $$
所以密度是不变的。

*常数。* $h$在$[0, \frac12]$上的积分是$\log \frac{\varphi + 1/2}{\varphi} + \log \frac{\varphi^2}{\varphi^2 - 1/2}$。由$\varphi^2 - \frac12 = \varphi + \frac12$，它等于$\log \varphi$。所以练习中的密度属于一个概率分布。
:::

::: solution exr:gkm-cube-root
`examples/N16/gauss/gauss.go`中的函数`CubeRootFraction`求出小数。把$2 \cdot 10^{3n}$的立方根取整后，所得整数部分为$1$，后面接着$\sqrt[3]{2}$的前$n$位小数。去掉这个$1$，把其余部分传给`Digits`，取$d = 10^n$。当$n = 10^4$时，结果在第$1$位小数之后有$9782$位数字。所以一位小数固定$0.9782$位数字，洛克斯数为$0.9703$。

| $k$ | $1$ | $2$ | $3$ | $4$ | $5$ |
| --- | --- | --- | --- | --- | --- |
| 占比 | 0.4173 | 0.1676 | 0.0951 | 0.0636 | 0.0420 |
| $c_k$ | 0.4150 | 0.1699 | 0.0931 | 0.0589 | 0.0406 |

几何平均数是$2.6534$，而$K_0 = 2.6855$。 $\frac1n \log q_n$的值是$1.1767$，而$1.1866$。最大的数字是$12737$，位于第$1990$位。所有数值都接近极限。就这些数字而言，统计上没有显示出与随机数的差别。但这不能证明关于极限的任何结论。
:::

::: solution exr:gkm-lean
```lean
import Mathlib.Tactic

/-- `num a n` is `p (n - 1)`: it starts with `p (-1) = 1` and `p 0 = 0`. -/
def num (a : ℕ → ℤ) : ℕ → ℤ
  | 0 => 1
  | 1 => 0
  | n + 2 => a (n + 1) * num a (n + 1) + num a n

/-- `den a n` is `q (n - 1)`: it starts with `q (-1) = 0` and `q 0 = 1`. -/
def den (a : ℕ → ℤ) : ℕ → ℤ
  | 0 => 0
  | 1 => 1
  | n + 2 => a (n + 1) * den a (n + 1) + den a n

theorem num_den_det (a : ℕ → ℤ) (n : ℕ) :
    num a n * den a (n + 1) - num a (n + 1) * den a n = (-1) ^ n := by
  induction n with
  | zero => simp [num, den]
  | succ n ih =>
    rw [pow_succ, ← ih]
    simp only [num, den]
    ring
```

Lean 从$0$开始计数，所以`num a n`是$p_{n-1}$，`den a n`是$q_{n-1}$。每个定义的前两行是$n = -1$和$n = 0$时的值，第三行是@eq:gkm-recurrence。证明是归纳法。起点是$1 \cdot 1 - 0 \cdot 0 = 1$。在归纳步骤中，递推关系给出$p_n q_{n+1} - p_{n+1} q_n = p_n q_{n-1} - p_{n-1} q_n$，因为含$a_{n+1}$的项相互抵消。策略`ring`完成了这一步。这个恒等式并不要求这些数字为正。

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::

---
title: 答案与解法
---

## 自我检测

::: answer chk:drift-opening
1. 从$0$可知，均值是$\rho = 0.8$。从$7$可知，它是$7 - 1 + 0.8 = 6.8$。
2. 每单位时间内到达的服务工作量为$2\rho$个服务单位，因此负载为$2\rho$。仅当$\rho < \frac12$时，队列才稳定。
3. 该不等式给出$X_n$的下界。当$\rho < 1$时，这个下界趋于$-\infty$，并且它对$X_n \ge 0$没有任何说明。
:::

::: answer chk:drift-harmonic
1. $y_1 y_2$在$x$的四个邻点上的平均值为$\frac14 \big( (x_1 + 1) x_2 + (x_1 - 1) x_2 + x_1 (x_2 + 1) + x_1 (x_2 - 1) \big) = x_1 x_2$。所以$x_1 x_2$是调和的。$y_1^2$的平均值为$x_1^2 + \frac12$，所以$x_1^2$不是调和的。
2. 这里 $r = \frac13$，所以 $h(2) = \frac19$。返回概率是 $0.25 + 0.75 \cdot \frac13 = \frac12$。
3. $c = \mathbf{1}_{\{y\}}$，$\varphi = 0$。于是成本统计满足$X_k = y$的$k < \tau_A$的次数。
:::

::: answer chk:drift-superharmonic
1. $P \min(f, g) \le Pf \le f$ 和 $P \min(f, g) \le Pg \le g$。所以 $P \min(f, g) \le \min(f, g)$。
2. 函数$(\frac23)^x$在$x \ge 1$处是调和的。在$0$处，走一步后的平均值为$0.4 + 0.6 \cdot \frac23 = 0.8 \le 1$。
3. $f(X_n)$的收敛需要一个有下界的超级鞅。函数$f(x) = x$是简单随机游走在$\mathbb{Z}$上的调和函数，该过程是常返的，且不是常数。这里$f(X_n) = X_n$不收敛。
:::

::: answer chk:drift-transience
1. $F = \{0\}$，且$f(x) = (\frac23)^x$。它在$x \ge 1$处是调和的，并且$f(1) = \frac23 < 1 = f(0)$。
2. 证明需要一个$\alpha$和$0 < \alpha < d - 2$。对于$d = 2$并不存在。@eq:drift-power-laplacian中的和是$\alpha^2 |z|^{-\alpha - 2} > 0$，所以$|x|^{-\alpha}$在远处不是超调和的。
3. 常数函数$f = 1$对每个链都是有界的且是超调和的，对常返链也是如此。
:::

::: answer chk:drift-recurrence
1. 漂移是$p_x (2x + 1) + (1 - p_x)(1 - 2x) = 1 + 2x (2 p_x - 1) = 1 + 4c$。
2. 在$x \ge 1$处，它是$\mathbb{E}[(A_1 - 1)^2] = 1$；在$0$处，它是$\mathbb{E}[A_1^2] = 2$。两者都是正的，所以$x^2$没有帮助。
3. 证明把路径保持在$\{V \le M\}$中，并需要该集合中的路径能无限次访问某个状态。对于$V = 1$，集合$\{V \le 1\}$是$S$，而瞬态路径会离开每个有限集合。
:::

::: answer chk:drift-foster
1. 在$x \ge 1$处，漂移是$p - (1 - p) = -(1 - 2p)$。取$F = \{0\}$和$\varepsilon = 1 - 2p$，得到$\mathbb{E}_x[\tau_0] \le x/(1 - 2p)$。
2. 在$x \ge x_0$处，漂移是$1 + 4c$。对$c < -\frac14$，它是一个负常数。
3. 平均步数为$50/(1 - 0.95) = 1000$。
:::

::: answer chk:drift-comparison
1. 由@eq:drift-queue-x得$PV = V - (1 - \rho) \mathbf{1}_{\{x \ge 1\}} + \rho \mathbf{1}_{\{0\}}$。所以$(1 - \rho)(1 - \pi(0)) \le \rho \, \pi(0)$，即$\pi(0) \ge 1 - \rho$。由@eq:drift-queue-empty可知，这里取等号。
2. $0.5 \cdot 1.5 / (2 \cdot 0.5) = 0.75$.
3. 设$V(x) = 0.8^{-x}$，并取$F = \{0\}$和$\lambda = 0.8 \, e^{0.2} \approx 0.97712$。那么$\mathbb{P}_{10}(\tau_0 \ge 301) \le 0.8^{-10} \lambda^{301} \approx 0.0088$。
:::

## 练习题

::: solution exr:drift-two-servers
1. 下一状态的均值为$\max(x - 2, 0) + 1.5$。在$1.5$处，漂移是$0$；在$0.5$处是$1$；在$-0.5$处是$x \ge 2$。
2. 这条链是不可约的：没有到达时，它会下降$2$，或者从$1$或$2$前往$0$，而从$0$一步就能到达每个状态。函数$V(x) = x$在$F = \{0, 1\}$之外的漂移是$\rho - 2 < 0$，且$PV$在$F$上有限。@thm:drift-foster适用。
3. @thm:drift-foster给出$\mathbb{E}_{10}[\tau_F] \le 10/0.5 = 20$。在$\tau_F$之前，队列中至少有$2$名顾客，所以$X_{\tau_F} = 10 + \sum_{i \le \tau_F} (A_i - 2)$。瓦尔德恒等式给出$\mathbb{E}_{10}[X_{\tau_F}] = 10 - \frac12 \mathbb{E}_{10}[\tau_F]$。所以$\mathbb{E}_{10}[\tau_F] = 2 (10 - \mathbb{E}_{10}[X_{\tau_F}])$。由于$X_{\tau_F} \in \{0, 1\}$，它介于$18$和$20$之间。
:::

::: solution exr:drift-walk-numbers
这里 $r = \frac37$。由 @ex:drift-walk-minimal可知，该随机游走从 $4$ 击中 $0$ 的概率为 $(\frac37)^4 = \frac{81}{2401} \approx 0.0337$。它返回 $0$ 的概率为 $0.3 + 0.7 \cdot \frac37 = 0.6$。由强马尔可夫性质，返回次数服从$k$，其概率为$0.6^k \cdot 0.4$。其期望值为 $0.6/0.4 = 1.5$。
:::

::: solution exr:drift-maximum
1. 设 $f$ 为调和的，且其最大值为 $M = f(x)$。那么 $M = \sum_y P(x, y) f(y)$ 是一些不超过 $M$ 的数的平均值。因此，对每个 $y$，有 $P(x, y) > 0$ 使得 $f(y) = M$ 成立。我们沿着路径重复这一过程。由于 $P$ 是不可约的，故 $f = M$ 在 $S$ 上成立。
2. 设$f$是超调和的，最小值是$m = f(x)$。那么$m \le Pf(x) \le f(x) = m$，所以对每个满足$P(x, y) > 0$的$y$，都有$f(y) = m$，于是$f = m$再次在$S$上成立。
3. 在无限集合$f$上，可能既没有最大值也没有最小值。例如，$f(x) = x$是简单随机游走在$\mathbb{Z}$上的调和函数。
:::

::: solution exr:drift-walk-mean
在$x \ge 1$处，$x^2$的漂移是$p(2x + 1) + (1 - p)(1 - 2x) = 1 - 2(1 - 2p) x$。在$0$处，它是$p$。所以，对$x \ge 1$，@eq:drift-comparison在取$g(x) = 2(1 - 2p) x$、$s(0) = p$和$s(x) = 1$时成立。平稳分布是$\pi(k) = (1 - r) r^k$，其中$r = p/(1 - p)$，所以$1 - \pi(0) = r$，并且
$$ \pi(s) = p (1 - r) + r = p + (1 - p) r = 2p . $$
因此 $\sum_x x \pi(x) \le p/(1 - 2p)$。精确均值为$r/(1 - r) = p/(1 - 2p)$，所以该上界取等号。对于$p = 0.4$，两者都等于$2$。
:::

::: solution exr:drift-uniqueness
设$\mathbb{P}_x(\tau_A < \infty) = 1$对所有$x$成立。由@prop:mkv-harmonic-hitting可知，每个解都是$f(x) = \mathbb{E}_x[\varphi(X_{\tau_A})]$，所以至多有一个解。这个函数是一个解。对于$\varphi \ge 0$，这相当于取@thm:drift-minimal-solution且$c = 0$，一般的做法是给$\varphi$加上一个常数。

反过来，取$\varphi = 1$。函数$1$和$h(x) = \mathbb{P}_x(\tau_A < \infty)$都有界，在$A$之外调和，并在$A$上都等于$1$。如果解唯一，那么$h = 1$。
:::

::: solution exr:drift-outward-bounded
1. 调和函数$f$满足$f(x) = p_x f(x + 1) + (1 - p_x) f(x - 1)$，其中$0 < p_x < 1$。所以$f(0)$和$f(1)$依次确定$f(2), f(3), \ldots$和$f(-1), f(-2), \ldots$。$h(0) = \frac12$和$h(1) = \frac23$不同，所以存在$\alpha$和$\beta$，使$\alpha + \beta h(0) = f(0)$和$\alpha + \beta h(1) = f(1)$成立。函数$\alpha + \beta h$也是调和的，且在两点取同样的值，所以它是$f$。
2. 它是$h(-3) = \frac12 (\frac23)^3 = \frac{4}{27} \approx 0.148$。
3. Liouville性质针对的是有界函数，而当$x \to -\infty$时，$(\frac23)^x$不是有界的。由@thm:drift-recurrence-superharmonic可知，该函数再次表明这条随机游走是瞬态的。
:::

::: solution exr:drift-least
1. $V(x) = \mathbb{E}_x[\tau_F]$在$F$之外满足$V = 1 + PV$，这是由@eq:drift-system得到的，其中$c = 1$且$\varphi = 0$。如果$w \ge 0$和$Pw \le w - 1$在$F$之外成立，那么$w \ge 0$在$F$上成立，且$w \ge 1 + Pw$在$F$之外成立，所以由@thm:drift-minimal-solution得$w \ge V$。
2. 函数$5x$在每个$x \ge 1$处的漂移是$5 (0.4 - 0.6) = -1$。两个解的差在每个$x \ge 1$处都是调和的。所以由@ex:drift-walk-minimal可知，解具有形式$V(x) = 5x + \alpha + \beta (\frac32)^x$。当$x \to \infty$时，需要$\beta \ge 0$；而当$0$时，需要$\alpha + \beta \ge 0$。在这两个条件下，$V(x) = 5x + (\alpha + \beta) + \beta \big( (\frac32)^x - 1 \big) \ge 5x$。所以最小解是$5x = \mathbb{E}_x[\tau_0]$，且$\alpha = \beta = 0$。
:::

::: solution exr:drift-general-arrivals
1. @cor:drift-queue对$\rho < 1$的证明只用到$A_1$的均值，所以该链是正常返的，且$\pi(0) = 1 - \rho$。对于$V(x) = x^2$，在$x \ge 1$处的漂移是$-2(1 - \rho) x + \mathbb{E}[(A_1 - 1)^2] = -2(1 - \rho) x + \sigma^2 + (1 - \rho)^2$，在$0$处是$\sigma^2 + \rho^2$。取$g(x) = 2(1 - \rho) x$，由@thm:drift-comparison得
$$ 2 (1 - \rho) \sum_x x \pi(x) \le (1 - \rho)(\sigma^2 + \rho^2) + \rho \big( \sigma^2 + (1 - \rho)^2 \big) = \sigma^2 + \rho (1 - \rho) . $$
2. 对于$x \ge 1$，$x^3$的漂移是$-3 (1 - \rho) x^2 + 3 x \, \mathbb{E}[(A_1 - 1)^2] + \mathbb{E}[(A_1 - 1)^3]$。对于所有充分大的$x$，它不超过$-(1 - \rho) x^2$。所以@eq:drift-comparison成立，其中$g(x) = (1 - \rho) x^2$，且函数$s$有界，并在$x$很大时为$0$。因此$\pi(x^2) < \infty$。所以$V(x) = x^2$关于$\pi$可积，我们可以把第1部分的恒等式$PV = V - g + s$乘以$\pi$，再消去$\pi(PV) = \pi(V)$。这就得到$\pi(g) = \pi(s)$。
3. 这里$\rho = 0.8$，且$\sigma^2 = 1.6 - 0.64 = 0.96$。平均队长是$0.4 + 0.96/0.4 = 2.8$。对于泊松到达，$\sigma^2 = 0.8$，均值为$2.4$。成对到达时波动更大，在相同负载下队列更长。
:::

::: solution exr:drift-tail
对于$x \ge 1$，有$PV(x) = \lambda V(x)$，其中$\lambda = \rho \, e^{1 - \rho}$。在$0$处，$PV(0) = \mathbb{E}[\rho^{-A_1}] = e^{1 - \rho}$。所以$PV = \lambda V + b \mathbf{1}_{\{0\}}$成立，其中$b = (1 - \rho) e^{1 - \rho}$。把@thm:drift-comparison和$g = (1 - \lambda) V$结合，得到$(1 - \lambda) \pi(V) \le b \, \pi(0) = b (1 - \rho)$，这就是要证的结论。由于对$x \ge k$有$V(x) \ge \rho^{-k}$，所以$\pi(\{k, k + 1, \ldots\}) \le \rho^k \pi(V)$。对于$\rho = 0.8$，$\pi(V)$的界约为$2.1355$，并且$2.1355 \cdot 0.8^{20} \approx 0.0246$。
:::

::: solution exr:drift-plane
设$g(z) = (\log |z|)^{1/2}$在$|z| > 1$上成立，并记$L = \log |z|$。对于平面上的函数$\phi(\log |z|)$，拉普拉斯算子是$\phi''(\log |z|)/|z|^2$。取$\phi(u) = u^{1/2}$，得到$-\frac14 L^{-3/2} |z|^{-2}$。$g$的三阶偏导数是若干项之和$\phi^{(k)}(L) q(z)$，其中$k = 1, 2, 3$，而$q$是$-3$次齐次函数。导数$\phi^{(k)}$在$[\log 2, \infty)$上有界。所以当$|z| \ge 2$时，三阶导数至多为$C |z|^{-3}$。如同@prop:drift-zd的证明，对于$|x| \ge 4$，
$$ PV(x) - V(x) = \frac14 \Big( -\frac{1}{4 |x|^2 (\log |x|)^{3/2}} + O(|x|^{-3}) \Big) . $$
由于$(\log |x|)^{3/2}/|x| \to 0$，所以当$|x|$足够大时它为负。函数$V$非负，且在$\mathbb{Z}^2$上趋于无穷。所以由@prop:drift-recurrence-criterion可知，这条随机游走是常返的。

函数$\log |z|$是调和的，所以它的主项是$0$，漂移的符号取决于误差项。这就是@pit:drift-critical-power的困难所在。
:::

::: solution exr:drift-green
1. 在$\tau_y$处使用强马尔可夫性质，得$G(x, y) = \mathbb{P}_x(\tau_y < \infty) \, G(y, y) \le G(y, y)$，它有限，因为$y$是瞬态的（@thm:recurrence-criterion）。另外，$\sum_z P(x, z) G(z, y) = \sum_{n \ge 0} P^{n+1}(x, y) = G(x, y) - \mathbf{1}_{\{x = y\}}$。所以$G(\cdot, y)$在$y$之外是调和的，在$y$处的漂移是$-1$。常数函数的漂移是$0$，所以$G(\cdot, y)$不是常数。
2. 若$P$是复发的，且$f$是关于$|f| \le M$的超调和函数，则$f + M \ge 0$为常数（由@thm:drift-recurrence-superharmonic）。若$P$是瞬态的，部分1表明存在一个有界超调和函数且不为常数。对于调和函数，逆命题不成立：@ex:drift-outward的第一步行走是瞬态的，其有界调和函数均为常数。
3. 对于$x \le 0$，随机游走几乎必然会到达$0$。对于$x > 0$，它以概率$(\frac23)^x$到达$0$。从$0$可知，它返回的概率为$0.6 \cdot \frac23 + 0.4 = 0.8$，所以$G(0, 0) = 1/0.2 = 5$。因此，对于$x \le 0$有$G(x, 0) = 5$，对于$x > 0$有$G(x, 0) = 5 (\frac23)^x$。在$0$处，漂移为$0.6 \cdot \frac{10}{3} + 0.4 \cdot 5 - 5 = -1$。
:::

::: solution exr:drift-finite-range
设$|\xi_1| \le K$，设$0 < \alpha < d - 2$和$g(z) = |z|^{-\alpha}$。设$f = g$在$\mathbb{Z}^d \setminus \{0\}$上且在$f(0) = 1$上。对于$|x| \ge 2K$，从$x$到$x + \xi_1$的线段位于$\{|z| \ge |x|/2\}$内，其中$g$的三阶导数至多为$C' |x|^{-\alpha - 3}$。在$x$处的泰勒公式给出
$$ \mathbb{E}[g(x + \xi_1)] - g(x) = \sum_i \partial_i g(x) \, \mathbb{E}[\xi_{1,i}] + \frac12 \sum_{i,j} \partial_i \partial_j g(x) \, \mathbb{E}[\xi_{1,i} \xi_{1,j}] + O(|x|^{-\alpha - 3}) . $$
第一个和是$0$，第二个是$\sigma^2$倍的拉普拉斯算子。由@eq:drift-power-laplacian可知右边等于$\frac{\sigma^2}{2} \alpha (\alpha + 2 - d) |x|^{-\alpha - 2} + O(|x|^{-\alpha - 3})$，当$|x| \ge R$时，该式为负。由于$f(x) \to 0$，@prop:drift-transience-criterion与$F = \{|x| < R\}$表明该随机游走是瞬态的。
:::

::: solution exr:drift-reducible
1. @thm:drift-foster的证明中，步骤 1 和 2 没有用到不可约性。因此，链条从每个起点出发都会到达$F$，并永远返回，于是链条$Y$在有限集合$F$上有定义。有限链条有一个闭类$D \subseteq F$。令$a \in D$。链条$Y$在$D$上是有限且不可约的，所以$\mathbb{E}_a[\kappa] < \infty$，而@eq:drift-foster-return给出$\mathbb{E}_a[\tau_a^+] < \infty$。因此，$a$对$X$是正常返的。由@prop:cmc-recurrent-closed，它的类是闭的；由@thm:cmc-positive-recurrence（应用于这个类上的链条），它的所有状态都是正常返的。
2. 设$C$为一个闭类。从$C$中的状态出发，链始终留在$C$中并到达$F$，所以$C$与$F$相交。不同的类互不相交，所以至多有$|F|$个闭类。在$C$上，链是不可约的，并且在把$F$换成$F \cap C$后满足@eq:drift-foster。因此，由@thm:drift-foster，$C$是正返的。
3. 从每个起点出发，链都会到达$F$。有限链$Y$几乎必然进入它的某个闭类。根据第1部分，这个类中的状态属于$X$的闭类。
:::

::: solution exr:drift-log-correction
设$V(x) = (\log x)^\beta$，其中$x \ge 2$且$\beta \ne 0$，并记$L = \log x$。漂移为$\frac12 (V(x + 1) + V(x - 1) - 2V(x)) + (p_x - \frac12)(V(x + 1) - V(x - 1))$。$V$的$3$阶和$4$阶导数分别为$O(x^{-3} L^{\beta - 1})$和$O(x^{-4} L^{\beta - 1})$。因此，漂移为
$$ \tfrac12 V''(x) + \Big( \frac{1}{2x} + \frac{2c}{xL} \Big) V'(x) + O(x^{-4} L^{\beta - 1}) . $$
利用$V' = \beta L^{\beta - 1}/x$和$V'' = \beta (\beta - 1) L^{\beta - 2}/x^2 - \beta L^{\beta - 1}/x^2$，式$L^{\beta - 1}$中的各项相互抵消，漂移为
$$ \frac{\beta L^{\beta - 2}}{x^2} \Big( \frac{\beta - 1}{2} + 2c + O(x^{-2} L) \Big) . $$
设$c < \frac14$，取$0 < \beta < 1 - 4c$。括号趋于一个负数，所以当$x$足够大时，漂移为负。函数$V$无论怎样取值$V(0), V(1) \ge 0$，都趋于无穷。由@prop:drift-recurrence-criterion，链是常返的。

设$c > \frac14$，取$1 - 4c < \beta < 0$。括号趋于一个正数，且$\beta < 0$，所以当$x$足够大时，漂移为负。现在$V$有界，并趋于$0$。当$R$足够大时，取$V(0) = V(1) = 1$和$F = \{0, \ldots, R - 1\}$，由@prop:drift-transience-criterion可知链是暂留的。
:::

::: solution exr:drift-foster-queue
1. 由$a_0 > 0$，链从每个$x \ge 1$都以正概率向下走$1$，因此从每个状态都能到达$0$。由$a_0 + a_1 < 1$，存在$k \ge 2$满足$a_k > 0$；从$x \ge 1$出发，链以正概率向上走$k - 1 \ge 1$，从$0$到$k$。因此，从$0$出发，链能到达任意大的状态，又能一步步向下到达每个状态。链是不可约的。@cor:drift-queue的证明只用到$A_1$的均值，因此适用。
2. 函数$a(s) - s$在$[0, 1]$上是凸函数，其在$1$处的函数值为$0$，左导数为$\rho - 1 < 0$。凸函数位于其切线之上，因此$a(s) - s \ge (1 - \rho)(1 - s) > 0$对$s < 1$成立。令$\Pi(s) = \sum_x \pi(x) s^x$，且令$X_0$服从分布$\pi$。则$X_1 = \max(X_0 - 1, 0) + A_1$也服从分布$\pi$，且$A_1$与$X_0$相互独立。因此对于$0 < s < 1$
$$ \Pi(s) = a(s) \Big( \pi(0) + \frac{\Pi(s) - \pi(0)}{s} \Big) , \qquad \Pi(s) \, (a(s) - s) = \pi(0) \, (1 - s) \, a(s) . $$
由@eq:drift-queue-empty，得$\pi(0) = 1 - \rho$。在$s = 0$处，公式为$\pi(0) = 1 - \rho$。作为验证，当$s \to 1$时，$(1 - s)/(a(s) - s) \to 1/(1 - \rho)$，所以$\Pi(1) = 1$。
3. $\pi(1)$是@eq:drift-generating在$0$处的导数。它在$0$处的对数导数为$-1 + \frac{a_1}{a_0} - \frac{a_1 - 1}{a_0} = \frac{1}{a_0} - 1$。因此$\pi(1) = (1 - \rho) \big( \frac{1}{a_0} - 1 \big)$，这是泊松分布的$(1 - \rho)(e^\rho - 1)$。对于$\rho = 0.8$，其值约为$0.2451$。
:::

::: solution exr:drift-general-state
1. $\mathbb{E}[1 + (ax + \xi_1)^2] = 2 + a^2 x^2 = a^2 (1 + x^2) + 2 - a^2$.
2. 设$b = 2 - a^2$。在$C$上，第1部分给出的上界是$\lambda V(x) + b$。在$C$之外，有$b < (\lambda - a^2) V(x)$，因此$a^2 V(x) + b < \lambda V(x)$。@eq:drift-exponential-moment的证明只用到马尔可夫性质和$V \ge 1$，不用到$S$可数，因此给出了第二个结论。
3. 集合$C$是一个区间$[-R, R]$。当$|x| \le R$时，$X_1$在$y$处的密度是$\varphi(y - ax) \ge \varphi(|y| + |a| R)$。这里$\varphi$是标准正态密度，它随自变量的绝对值增大而减小。设$\delta = \int \varphi(|y| + |a| R) \, dy > 0$，并设$\nu$的密度为$\varphi(|y| + |a| R)/\delta$。
4. 若$X_0$服从分布$\pi$，则$a X_0 + \xi_1$服从均值为$0$、方差为$a^2/(1 - a^2) + 1 = 1/(1 - a^2)$的正态分布。由$x$，$X_n$的分布是均值为$a^n x$、方差为$1 + a^2 + \cdots + a^{2(n - 1)} = (1 - a^{2n})/(1 - a^2)$的正态分布。它们分别趋向$0$和$1/(1 - a^2)$，所以这些分布弱收敛到$\pi$。这里$\int V \, d\pi = 1 + 1/(1 - a^2) = (2 - a^2)/(1 - a^2)$。对每个$\lambda > a^2$，这个值都小于$(2 - a^2)/(1 - \lambda)$，且当$\lambda \to a^2$时该上界趋于它。
:::

::: solution exr:drift-compute
1. 精确均值是 $50/0.05 = 1000$。进行 $10^4$ 次运行，测试种子为 $3$ 时，均值为 $1009.0$，标准误差为 $6.4$。
2. 设$M_n = \sum_{i \le n} (A_i - \rho)$，这是一个满足$\mathbb{E}[M_{n \wedge \tau_0}^2] = \rho \, \mathbb{E}_x[n \wedge \tau_0] \le \rho \, \mathbb{E}_x[\tau_0] < \infty$的鞅。因此$M_{n \wedge \tau_0}$在$L^2$中有界，并在$L^2$中收敛到$M_{\tau_0}$（@exr:mconv-l2-cauchy），且$\mathbb{E}_x[M_{\tau_0}^2] = \rho x/(1 - \rho)$。由于$0 = x + \sum_{i \le \tau_0} (A_i - 1)$，有$M_{\tau_0} = (1 - \rho) \tau_0 - x = (1 - \rho) (\tau_0 - \mathbb{E}_x[\tau_0])$。因此，$(1 - \rho)^2$与$\tau_0$的方差之积为$\rho x/(1 - \rho)$。当$\rho = 0.95$、$x = 50$时，方差为$380\,000$，标准差约为$616$。$10^4$次运行的均值标准误差约为$6.2$。差值$9.0$约为$1.5$个标准误差，属于正常范围。
3. 需要运行$616^2 \approx 3.8 \cdot 10^5$次。
:::

::: solution exr:drift-lean-supermartingale
过程$-f$是下鞅。对非负的$f_n$，$L^1$范数是积分，由整个空间上的上鞅性质，该积分至多为$\int f_0$。因此`Submartingale.exists_ae_tendsto_of_bdd`适用于$-f$，再将极限变号。

```lean
import Mathlib.Probability.Martingale.Convergence
open MeasureTheory Filter Topology

example {Ω : Type*} {m0 : MeasurableSpace Ω} {μ : Measure Ω} [IsFiniteMeasure μ]
    {ℱ : Filtration ℕ m0} {f : ℕ → Ω → ℝ} (hf : Supermartingale f ℱ μ)
    (h0 : ∀ n ω, 0 ≤ f n ω) :
    ∀ᵐ ω ∂μ, ∃ c, Tendsto (fun n => f n ω) atTop (𝓝 c) := by
  have hb : ∀ n, eLpNorm ((-f) n) 1 μ ≤ ENNReal.ofReal (∫ ω, f 0 ω ∂μ) := by
    intro n
    have hm : ∫ ω, f n ω ∂μ ≤ ∫ ω, f 0 ω ∂μ := by
      simpa using hf.setIntegral_le (Nat.zero_le n) MeasurableSet.univ
    rw [Pi.neg_apply, eLpNorm_neg,
      eLpNorm_one_eq_lintegral_eNorm (hf.integrable n).aestronglyMeasurable,
      ← ofReal_integral_norm_eq_lintegral_eNorm (hf.integrable n)]
    simp only [Real.norm_of_nonneg (h0 n _)]
    exact ENNReal.ofReal_le_ofReal hm
  have hs := (iSup_le hb).trans_lt ENNReal.ofReal_lt_top
  filter_upwards [hf.neg.exists_ae_tendsto_of_bdd hs] with ω ⟨c, hc⟩
  exact ⟨-c, by simpa using hc.neg⟩
```
:::

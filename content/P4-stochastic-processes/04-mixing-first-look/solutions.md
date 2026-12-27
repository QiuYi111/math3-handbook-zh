---
title: 答案与解法
---

## 自我检测

::: answer chk:mixt-opening
1. 九次洗牌，距离为$0.085$。
2. “你获胜”这一事件在两种法则下的概率最多相差$0.167$。因此，其概率介于$0.333$和$0.667$之间。
3. 设$B$是一次洗牌后所有可能的排列的集合。洗过的牌以概率1落在$B$中，而均匀的牌落在其中的概率至多为$2^{52}/52! < 10^{-51}$。
:::

::: answer chk:mixt-distance
1. $\bar d(100) \le 0.2$，所以 $d(300) \le d(100) \, \bar d(100)^2 \le 0.004$。
2. 每一行都是$\pi$，因为分布为$\mu$的随机变量，其$\mu P$等于这一行。所以$d(1) = 0$。由于$d(0) = 1 - \min_x \pi(x)$，当$\varepsilon$低于这个值时混合时间为1，否则为0。
3. 若初始分布为$\mu$，则$X_t$的分布是平均$\sum_x \mu(x) P^t(x, \cdot)$。对每个事件，它与$\pi$下的概率之差是若干差值的平均，而这些差值至多为$d(t)$。
:::

::: answer chk:mixt-coupling
1. 该定理用的是$T_{x, y}$，所以在$t$之前的某个随机时刻相遇还不够。但证明只需要在界所用的那个时刻$t$，$\mathbb{P}(X_t \ne Y_t)$很小。
2. 只需选取$m$个坐标，所以界是$m (1 - \frac1n)^t$。
3. $100 \log 100 + 100 \log 100 \approx 921.03$，所以$922$步就够了。
:::

::: answer chk:mixt-sst
1. 不对。此时$B$一定在最上面，而在均匀分布下，它在那里的概率只有$\frac1n$。
2. 我们对每一个$y$都有$P^t(x, y) \ge (1 - \varepsilon) \pi(y)$。乘以$f(y) \ge 0$，并对$y$求和。
3. 对一切$x, y$有$P^m(x, y) = \pi(y)$，所以$P^m$的每一行都是$\pi$，并且$d(m) = 0$。
:::

::: answer chk:mixt-riffle
1. 我们需要$2^t \ge 132600$。由于$2^{17} = 131072$，这便是$t = 18$。
2. 两个：$1, 2$和$3, 4, 5$。牌3排在牌2前面。
3. 逆序的牌有52个上升序列，而$k$次洗牌至多给出$2^k$个。所以$2^k \ge 52$，从而$k \ge 6$。
:::

::: answer chk:mixt-spectral
1. 第二个特征值是 $-0.8$。所以 $\gamma = 1.8$ 和 $\gamma_* = 0.2$。
2. 它们是$\frac12 (1 + \lambda_j)$，且特征函数相同。
3. $t_{\mathrm{rel}} = 100$。下界是$99 \log 2 \approx 68.6$，上界是$\lceil 100 \log 4000 \rceil = 830$。
:::

::: answer chk:mixt-conductance
1. 该分布是均匀的，集合$\{0\}$和$\{1\}$各有$\Phi = a$。所以$\Phi_* = a$。
2. $\Phi(A) = 10^{-6}/0.3$，所以 $t_{\mathrm{mix}}(\frac14) \ge \frac{0.3}{4 \cdot 10^{-6}} = 75000$。
3. 切格不等式及其推论@eq:mixt-cheeger-mixing。后者也需要懒惰链。$\Phi_*$的定义和瓶颈界不需要它。
:::

## 练习题

::: solution exr:mixt-three-values
差值$\mu - \nu$为$\frac16, 0, -\frac16$。所以$d_{TV}(\mu, \nu) = \frac16$，在$B = \{1\}$处取到。设$(X, Y)$以概率$\frac13, \frac13, \frac16, \frac16$分别取值$(1, 1)$、$(2, 2)$、$(3, 3)$和$(1, 3)$。则$X$的分布是$\mu$，$Y$是均匀的，且$\mathbb{P}(X \ne Y) = \frac16$。
:::

::: solution exr:mixt-lazy-weight
1. 对角线以外，$P_\delta$是$(1 - \delta) P$，所以同样的状态由路径相连。对角线上的元素至少为$\delta > 0$，所以链是非周期的。并且$\pi P_\delta = \delta \pi + (1 - \delta) \pi = \pi$。
2. 每一步以概率$1 - \delta$改变状态。设$u_t$是在时刻$t$位于起点的概率。则$u_{t + 1} - \frac12 = (2 \delta - 1)(u_t - \frac12)$，所以$d(t) = |u_t - \frac12| = \frac12 |2 \delta - 1|^t$。当$\delta = \frac12$时，链走一步后就是平稳的。
:::

::: solution exr:mixt-two-states
平稳分布是$\pi(0) = \frac{b}{a + b}$和$\pi(1) = \frac{a}{a + b}$。当$\lambda = 1 - a - b$时，归纳给出$P^t(0, 1) = \pi(1)(1 - \lambda^t)$和$P^t(1, 0) = \pi(0)(1 - \lambda^t)$。在只有两个状态时，总变差距离是一个状态上的差值。所以
$$ d(t) = \frac{\max(a, b)}{a + b} |\lambda|^t , \qquad \bar d(t) = |P^t(0, 1) - P^t(1, 1)| = |\lambda|^t . $$
若$0 < |\lambda| < 1$，则$d$严格递减。只有在$a = b = 1$时它是常数，此时链的周期为2。$\lambda = 0$时，从时刻1起它就是$0$。
:::

::: solution exr:mixt-not-submultiplicative
1. 由@prop:mixt-submultiplicative$d(2t) \le d(t) \, \bar d(t) \le 2 d(t)^2$。
2. 对于$a = b$我们有$d(t) = \frac12 |\lambda|^t$，所以$2 d(t)^2 = \frac12 |\lambda|^{2t} = d(2t)$。对于$a = b$和$\lambda \ne 0$，这大于$d(t)^2$。
:::

::: solution exr:mixt-biased-cube
设 $\pi(x) = \prod_i p^{x_i} (1 - p)^{1 - x_i}$。若 $y$ 是 $x$，其第 $i$ 个值由 $0$ 变为 $1$，则 $\pi(x) \frac pn = \pi(y) \frac{1 - p}{n}$，因为其他因子保持不变。所以 $\pi$ 是可逆的，并且是平稳的。该链是不可约的，且能在每个状态停留。

设$\tau$为所有坐标都被选取的首次时刻。在所有选取完成后，最后填入$n$处的值与分布$(1 - p, p)$相互独立，因此在给定$\tau$的条件下，$\tau$处的状态服从分布$\pi$。这是一个强平稳时间，其尾部分布如@prop:mixt-hypercube所示。

链条以概率$p$停留在状态$(1, \ldots, 1)$，以概率$1 - p$停留在状态$(0, \ldots, 0)$。因此它仅在$p = \frac12$处是懒惰的。
:::

::: solution exr:mixt-odd-cycle
@prop:mixt-eigenvalues证明中的函数$e_k$给出特征值$\cos \frac{2 \pi k}{n}$。第二大的是$\cos \frac{2 \pi}{n}$，因此$\gamma = 1 - \cos \frac{2 \pi}{n}$。对于$k = \frac{n \pm 1}{2}$，特征值是$\cos(\pi \pm \frac \pi n) = -\cos \frac \pi n$。它的绝对值最大，因为$\cos \frac \pi n > \cos \frac{2 \pi}{n}$，且没有角$\frac{2 \pi k}{n}$比$\pi$更接近。因此$\gamma_* = 1 - \cos \frac \pi n$。

对于$n = 21$，总是移动的路径具有$t_{\mathrm{rel}} \approx 89.5$，而懒惰的路径具有$t_{\mathrm{rel}} = \frac{2}{1 - \cos(2 \pi/21)} \approx 45.0$。懒惰的路径更好，尽管它移动的次数只有前者的一半。另一条路径必须忘记时间的奇偶性，在奇数环上，它只能通过绕圈来实现这一点。
:::

::: solution exr:mixt-tree
这棵树有 $n - 1$ 条边，所以所有顶点的度数之和为 $2(n - 1)$。设 $A$ 为包含根节点及其一个子节点的所有顶点的集合。它有 $\frac{n - 1}{2}$ 个顶点和 $\frac{n - 3}{2}$ 条内部边，还有一条向外的边。因此它的度数之和为 $n - 3 + 1 = n - 2$，且等于 $\pi(A) = \frac{n - 2}{2(n - 1)} < \frac12$。对于懒惰路径，这条边的流量是 $\frac{1}{2 \cdot 2(n - 1)}$。故得 $\Phi(A) = \frac{1}{2(n - 2)}$，而 @prop:mixt-bottleneck 得到结论。

有两个顶点之间的距离至多为$2 \log_2 n$。树具有短路径，但行走很少使用这些路径，因为在每个内部顶点，三条边中有两条向下延伸。对于$n = 31$，界限是$14.5$，一个程序算出混合时间是69。
:::

::: solution exr:mixt-cliques
每个团有 $\binom n2$ 条边，因此在它们之间加上边后，一个团内的度数之和为 $D = n(n - 1) + 1 = n^2 - n + 1$。总和是 $2D$。对于懒惰路径 $\Phi(A) = \frac{c}{2 v}$，其中 $c$ 是从 $A$ 离开的边数，$v$ 是 $A$ 内度数之和。这里 $v \le D$。

如果$A$是一个团，则$c = 1$和$v = D$，因此$\Phi(A) = \frac{1}{2D}$。对于其他每一个$A$与$0 < \pi(A) \le \frac12$，某个团在$A$中有$j$个顶点且满足$1 \le j \le n - 1$。所以$c \ge j(n - j) \ge n - 1 \ge 1$，并且$\Phi(A) \ge \frac{1}{2D}$再次成立。
:::

::: solution exr:mixt-depth
目标关于$15$对称，因此对$A = \{0, \ldots, 14\}$，$\pi(A) = \frac12(1 - \pi(15)) < \frac12$。Metropolis 规则给出$\pi(14) P(14, 15) = \frac12 \min(\pi(14), \pi(15)) = \frac12 \pi(15)$。另外$\pi(A) \ge \pi(7) = e^\beta \pi(15)$。所以$\Phi(A) \le \frac12 e^{-\beta}$，而@prop:mixt-bottleneck给出$t_{\mathrm{mix}}(\frac14) \ge \frac12 e^\beta$。对于$\beta = 6$，其值为$201.7$。例中的上界$607.5$使用了精确的$\pi(A)$。
:::

::: solution exr:mixt-eulerian
上升序列的数量等于1加上断裂数，其中断裂是指一个数$i$，使得卡片$i + 1$位于卡片$i$之上。每副$n$张牌的牌组都恰好来自一副$n - 1$张牌的牌组和一个底牌编号$c$。

将$c$放在底部。配对$c - 1, c$无断裂，因为$c$是最后的牌。配对$c, c + 1$有断裂，当且仅当$c \le n - 1$成立。对于$2 \le c \le n - 1$，这些配对取代了旧牌组中的配对$c - 1, c$。因此，如果$c = n$或如果$c - 1$是旧牌组中的断裂，则断裂数量保持不变；否则，断裂数量增加一。

一副有$r$个上升序列的旧牌组有$r - 1$个断裂。因此，断裂数在$r$个$c$值上保持不变，在其余$n - r$个值上增加一。一个有$r$个上升序列的新牌组，以$r$种方式来自有$r$个上升序列的旧牌组，或以$n - (r - 1)$种方式来自有$r - 1$个上升序列的旧牌组。
:::

::: solution exr:mixt-torus
让两条路径使用相同的坐标。如果它们在这个坐标上一致，那么它们就在此坐标上同步移动。如果不一致，则其中一个路径移动，如同@prop:mixt-cycle所示的耦合方式。每条路径单独运行时，就是该练习中的路径，而一致的坐标会保持不变。

考虑任意时刻的一个坐标。直到两条路径在该坐标上一致，所需步数的期望至多为$\frac{n^2}{4}$步。该坐标的取样间隔与移动过程相互独立，其期望为$m$。因此，总期望时间至多为$\frac{m n^2}{4}$。由马尔可夫不等式可知，以至多$\frac12$的概率需要超过$L = \lceil m n^2/2 \rceil$步。此性质对每一对状态均成立，因此由马尔可夫性质可知，在经过$j$个$L$步的块后，该坐标仍不一致的概率至多为$2^{-j}$。由并集界限可知，至少有一个坐标不一致的概率至多为$m \, 2^{-j}$。对于$j = \lceil \log_2 (4m) \rceil$，该概率至多为$\frac14$，且@thm:mixt-coupling-bound适用。
:::

::: solution exr:mixt-separation
1. 矩阵$R(x, y) = \frac{P(x, y) - c \, \pi(y)}{1 - c}$的元素非负且各行和为1。每一步之前抛一枚硬币，出现正面的概率为$c$。若为正面，则从$\pi$中抽取下一个状态；若为反面，则从$R(x, \cdot)$中抽取。则下一个状态的分布为$c \pi + (1 - c) R(x, \cdot) = P(x, \cdot)$，因此该过程构成一个马尔可夫链，其滤子由硬币结果和状态序列构成。令$\tau$为第一次出现正面之后的时间。在给定$\tau = t$的条件下，状态$X_t$是从$\pi$中独立重新抽取的。且$\mathbb{P}_x(\tau > t) = (1 - c)^t$。

2. 由可逆性，$P^t(z, y)/\pi(y) = P^t(y, z)/\pi(z)$。因此取$u(z) = P^t(x, z)$和$v(z) = P^t(y, z)$，
$$ \frac{P^{2t}(x, y)}{\pi(y)} = \sum_z \frac{u(z) v(z)}{\pi(z)} = \sum_z \pi(z) \Big( \frac{\sqrt{u(z) v(z)}}{\pi(z)} \Big)^2 \ge \Big( \sum_z \sqrt{u(z) v(z)} \Big)^2 , $$
由柯西-施瓦茨不等式结合$\sum_z \pi(z) = 1$。由于$\sqrt{uv} \ge \min(u, v)$和$\sum_z \min(u, v) = \sum_z (u - (u - v)^+) = 1 - d_{TV}(u, v) \ge 1 - \bar d(t)$，该比值至少为$(1 - \bar d(t))^2$。因此，对于可逆链，分离度在总变差变得小之后不久也会变得很小。
:::

::: solution exr:mixt-random-to-top
1. 在完成 $t$ 步骤后，所选的 $m$ 张牌位于顶部，最后选择的牌排在最前。其余的 $n - m$ 张牌则按递增顺序排列。按照选择的先后顺序列出所选牌。卡片名称的排列顺序不会改变选择的规律。因此，给定 $M = m$，该列表在所有 $\frac{n!}{(n - m)!}$ 个由 $m$ 张不同卡片构成的列表中是均匀分布的。因此，$\sigma$ 的条件概率为 $\frac{(n - m)!}{n!}$，当其最后 $n - m$ 张牌是递增的，即 $n - m \le \ell(\sigma)$，否则为 $0$。对 $m$ 求和。

2. 对$\ell \le n$，均匀随机排列的最后$\ell$张牌递增的概率为$\frac{1}{\ell!}$。因此，当$\ell < n$时，该排列满足$\ell(\sigma) = \ell$的占所有排列的比例为$\frac{1}{\ell!} - \frac{1}{(\ell + 1)!}$；当$\ell = n$时，比例为$\frac{1}{n!}$。和$\frac12 \sum_\sigma |\frac{1}{n!} q_{\ell(\sigma)} - \frac{1}{n!}|$就是该公式。它给出逆洗牌的分离度，由@lem:mixt-inverse可知它也给出随机顶牌洗牌的分离度。$M$的分布可逐步得到：从$m$张不同的牌中，下一次选取得到新牌的概率为$1 - \frac mn$。
:::

::: solution exr:mixt-l2
1. 根据带权重$\pi$的柯西-施瓦茨不等式，
$$ 4 \, d_{TV}(P^t(x, \cdot), \pi)^2 = \Big( \sum_y \pi(y) \Big| \frac{P^t(x, y)}{\pi(y)} - 1 \Big| \Big)^2 \le \sum_y \pi(y) \Big( \frac{P^t(x, y)}{\pi(y)} - 1 \Big)^2 . $$
由@eq:mixt-expansion可知，函数$y \mapsto \frac{P^t(x, y)}{\pi(y)} - 1$在正交归一基下的系数为$\lambda_j^t f_j(x)$，对应于$j \ge 2$。因此右边等于$\sum_{j \ge 2} \lambda_j^{2t} f_j(x)^2$。

2. 这里的特征函数是$\chi_A$，具有$\chi_A^2 = 1$。所以
$$ 4 \, d(t)^2 \le \sum_{k = 1}^n \binom nk \Big( 1 - \frac kn \Big)^{2t} \le \sum_{k = 1}^n \binom nk e^{-2tk/n} = (1 + e^{-2t/n})^n - 1 \le \exp(n e^{-2t/n}) - 1 . $$
当$t \ge \frac12 n \log n + \frac34 n$时，有$n e^{-2t/n} \le e^{-3/2}$，并且$\frac12 \sqrt{\exp(e^{-3/2}) - 1} < 0.25$。这就得到$n = 20$的情形下的$t_{\mathrm{mix}}(\frac14) \le 45$，以及$n = 100$的情形下的$306$；其中耦合给出$88$和$600$。主导项$\frac12 n \log n$是耦合项的一半，精确值$39$和$275$与之接近。
:::

::: solution exr:mixt-test-function
1. $\mathcal{E}(f)$ 和方差 $\pi(f^2) - \pi(f)^2$ 在减去一个常数时保持不变。因此我们可以取 $\pi(f) = 0$，然后该命题为 @eq:mixt-gap-minimum。

2. 对于偶数$n$，每一步都恰好使$f$改变1，在$0$处和$\frac n2$处也是如此。链以概率$\frac12$移动，所以$\mathcal{E}(f) = \frac14$。接下来，$\pi(f) = \frac n4$和
$$ \pi(f^2) = \frac1n \Big( 2 \sum_{k = 1}^{n/2 - 1} k^2 + \frac{n^2}{4} \Big) = \frac{(n - 1)(n - 2)}{12} + \frac n4 = \frac{n^2 + 2}{12} . $$
方差是$\frac{n^2 + 2}{12} - \frac{n^2}{16} = \frac{n^2 + 8}{48}$，比值是$\frac{12}{n^2 + 8}$。对于$n = 20$，比值是$0.0294$，真实的间隙是$0.0245$，且$2 \Phi_* = 0.1$。在这里，斜率平缓的检验函数胜过示性函数。
:::

::: solution exr:mixt-bayer-diaconis
1. 将卡片的各个比特看作二进制数，最后一位作为首位。这是一个从$\{0, 1\}^k$到$\{0, \ldots, a - 1\}$的双射，因此这些数相互独立且均匀分布。根据@prop:mixt-riffle-sst证明的第一步，牌组按这些数排序，数相同的牌保持原有顺序。

2. 设$\sigma$的牌从上到下为$\sigma_1, \ldots, \sigma_n$，设$s_i$为牌$\sigma_i$的编号。结果是$\sigma$当且仅当$s_1 \le s_2 \le \cdots \le s_n$，其中$s_i < s_{i + 1}$位于$e$位置，对应$\sigma_i > \sigma_{i + 1}$，因为编号相同的牌按升序排列。设$t_i$为$s_i$加上允许相等的位置数$j < i$。则$t_1 < \cdots < t_n$是$\{0, \ldots, a - 1 + (n - 1 - e)\}$中的任意严格递增列表。这样的列表共有$\binom{a + n - 1 - e}{n}$个。

3. 由2可知，逆洗牌以概率$a^{-n} \binom{a + n - 1 - e}{n}$得到$\sigma$。因此，根据@lem:mixt-inverse的证明，$k$次洗牌以这一概率得到逆排列$\rho = \sigma^{-1}$。在牌组$\rho$中，牌$i$位于位置$\sigma_i$。因此，牌$i + 1$恰好在牌$i$上方$e$个位置$i$处，且$\rho$有$r = e + 1$个上升序列。该概率为$2^{-nk} \binom{2^k + n - r}{n}$。
:::

::: solution exr:mixt-cheeger-sharp
1. 若$\gamma \ge 1$，则无需证明。设$\gamma < 1$和$u = \mathcal{E}(g)/\langle g, g \rangle_\pi$。则由@eq:mixt-cheeger-step得$u \le \gamma$。若没有最后的估计，证明的第3步给出$\Phi_*^2 \le u(2 - u)$。函数$u(2 - u)$在$[0, 1]$上递增，因此$\Phi_*^2 \le \gamma(2 - \gamma) = 1 - (1 - \gamma)^2$。解出$\gamma$。

2. 循环图上的懒散随机游走在$n$为偶数时具有$\Phi_* = \frac1n$和$\gamma \le \frac{\pi^2}{n^2}$。该界限会对所有偶数$n$给出$c \, n^{-\alpha} \le \pi^2 n^{-2}$，但当$\alpha < 2$且$n$较大时，这是错误的。

3. 如同@exr:mixt-cliques，$\Phi(A) = \frac{c}{2v}$因为图是连通的，所以$c \ge 1$；因为度数之和为$2m$，所以$v \le m$。因此$\Phi_* \ge \frac{1}{2m}$。这条链是懒惰且可逆的，具有$\pi_{\min} \ge \frac{1}{2m}$。由@eq:mixt-cheeger-mixing得$t_{\mathrm{mix}}(\frac14) \le \lceil 8m^2 \log(8m) \rceil$。
:::

::: solution exr:mixt-compute
`RiffleTV`函数起到了@alg:mixt-riffle的作用。

1. $k \le 10$的情形见第4.1节的表格。于是$d(11) \approx 0.022$和$d(12) \approx 0.011$。在最后几步中，距离减半。
2. 对于32张牌，$d(6) \approx 0.322$且$d(7) \approx 0.164$，所以需要7次洗牌。对于104张牌，$d(8) \approx 0.454$且$d(9) \approx 0.237$，所以需要9次。
:::

::: solution exr:mixt-lean-tv
该对称性就是引理`tvDist_comm`。第二个结论通过$\pi$应用三角不等式，再对第二项使用对称性得到。

```lean
import Mathlib.MeasureTheory.Measure.TotalVariation.Defs
open MeasureTheory

example {S : Type*} [MeasurableSpace S] (μ ν : Measure S) :
    tvDist μ ν = tvDist ν μ :=
  tvDist_comm μ ν

example {S : Type*} [MeasurableSpace S] (μ ν π : Measure S) [IsProbabilityMeasure π]
    (ε : ℝ) (hμ : tvDist μ π ≤ ε) (hν : tvDist ν π ≤ ε) : tvDist μ ν ≤ 2 * ε := by
  have h := tvDist_triangle μ π ν
  rw [tvDist_comm π ν] at h
  linarith
```
:::

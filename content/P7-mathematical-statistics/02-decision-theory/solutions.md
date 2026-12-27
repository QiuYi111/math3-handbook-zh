---
title: 答案与解法
---

## 自我检测

::: answer chk:dcsn-opening
1. 在$p = \frac12$处，偏差是$0$，方差是$\frac{10/4}{144}$，因此误差是$0.0174$。在$p = 0$处，估计值始终是$\frac{1}{12}$，误差是$\frac{1}{144} = 0.0069$。
2. 在$p = \frac12$处其误差为$0$。一个处处不更差的估计在$0$处也有相同的误差，因此它对$0, \ldots, 10$中的每一个$x$都是$\frac12$。这是一个相同的估计。
3. 如同@eq:dcsn-ten-tosses所示，它不依赖于$p$：$\frac{100 \cdot \frac14}{110^2} = \frac{1}{484} = 0.00207$。
:::

::: answer chk:dcsn-risk
1. 由@eq:dcsn-test-risk，当$p \le \frac12$时$R(p) = p^n$，当$p > \frac12$时$R(p) = 1 - p^n$。
2. 已知$X$，所有正反面排列的概率相同，因此第一次抛掷出现正面的概率为$X/n$。该规则为$X/n$。其风险为$\frac{p(1 - p)}{n}$，第一次抛掷的风险为$p(1 - p)$。
3. 由$\lvert a \rvert \le \lvert \theta \rvert + 1 + \lvert a - \theta \rvert^2$及有限风险可得$\int \int \lvert a \rvert \, \delta(x, da) \, P_\theta(dx) < \infty$。平方损失是凸函数，$A = \mathbb{R}^k$也是凸函数。
:::

::: answer chk:dcsn-bayes
1. 后验分布在概率$\frac23$处有质量$\frac23$，在$\frac13$处有质量$\frac13$。对于平方损失，贝叶斯规则给出其均值$\frac49 + \frac19 = \frac59$。检验把概率$\frac23$判为答案。
2. 后验分布是在$0$处的单位质量，$a$的后验损失为$a^2$。因此，贝叶斯规则是满足$\delta(X) = 0$$P_0$几乎处处成立的规则。这也$P_1$几乎处处成立，因为零测集相同。由@prop:dcsn-bayes-admissible的第1部分可知，它们是可容许的，尽管对$\theta = 1$没有用。
3. $N(\bar\theta, v)$的中位数是$\bar\theta$。损失函数中的常数不会影响最小值，因此第二条规则是后验均值。
:::

::: answer chk:dcsn-minimax
1. 不对。函数$p(1 - p)$在$[0, \frac14]$上递增，因此最大风险是$\frac{3}{16n}$。关于$\delta_n$的证明不成立，因为其先验在$[0, \frac14]$之外有质量。对于$n \ge 42$，数值$\frac{3}{16n}$小于$\frac{1}{4(\sqrt n + 1)^2}$，所以$\delta_n$在那里不是最小最大规则。
2. 贝叶斯风险是$0.3$，且风险处处不大于它。由@thm:dcsn-minimax可知，该规则是最小最大规则，$\pi$是最不利先验。
3. 方差与偏差的平方之和为$\frac{c^2 d \sigma^2}{n} + (1 - c)^2 \lvert \theta \rvert^2$。当$c \ne 1$时，该值无界。因此只有$c = 1$是最小最大规则。
:::

::: answer chk:dcsn-admissibility
1. 方差是$\frac{j^2}{(1 + j)^2}$，偏差是$-\frac{\theta}{1 + j}$。风险$\frac{j^2 + \theta^2}{(1 + j)^2}$比$1$小，当且仅当$\theta^2 < 1 + 2j$。
2. 对于$N(0, j)$，性质2不成立：有界集$U$的质量趋于$0$。对于$j \cdot N(0, j)$，性质3不成立：差值为$\frac{j}{1 + j} \to 1$。
3. 不对。规则$\max(X, 0)$更好：对于$\theta \ge 0$，它始终距离$\theta$不超过$X$，且在$X < 0$时更近。
:::

::: answer chk:dcsn-stein
1. 取$g(x) = (c - 1) x$。则$\operatorname{div} g = (c - 1) d$，且$E_\theta \lvert g(X) \rvert^2 = (c - 1)^2 (d + \lvert \theta \rvert^2)$。由方差和偏差可得风险为$d + 2(c - 1) d + (c - 1)^2 (d + \lvert \theta \rvert^2) = c^2 d + (1 - c)^2 \lvert \theta \rvert^2$。
2. 数$d - 2$为$0$，规则就是$X$本身。其风险为$2$。证明用到$E_\theta \lvert X \rvert^{-2} < \infty$，而它在$d = 2$时不成立。其他证明也无济于事，因为$X$在$d = 2$时可容许（@exr:dcsn-plane）。
3. 对$X/\sigma$使用该定理，再乘以$\sigma$。规则是$\big( 1 - \frac{(d - 2) \sigma^2}{\lvert X \rvert^2} \big) X$，其在$0$处的风险为$2 \sigma^2$。
:::

::: answer chk:dcsn-finite
1. 先验$(\frac23, \frac13)$。在$X = 2$处，先验与概率的乘积为$\frac23 \cdot \frac{6}{27}$和$\frac13 \cdot \frac{12}{27}$，二者相等，因此两个答案均为最优。在$X = 3$处，答案$\frac23$最优，在$X \le 1$处，答案$\frac13$最优。两个规则的贝叶斯风险均为$\frac{7}{27}$。
2. 答案相反的规则是：“若$X < m$，则说$\frac23$”。点$(1, 1)$不在$S$中。若$R_1 = 1$，则规则对每个$X$都说$\frac23$，于是$R_2 = 0$。
3. 规则可以在两个支集上分别选择答案。因此$S = [0, 1]^2$，且$V = 0$。每个先验都有$r(\pi) = 0 = V$，所以每个先验都是最不利先验。
:::

::: answer chk:dcsn-equivariance
1. 最大值、截尾均值和$\bar X + 1$都是等变的。平移$c$只会使$\frac{1}{n + 1} \sum_i X_i$增加$\frac{n c}{n + 1}$。
2. 等变规则为$X + c$。最佳规则无偏，因此$\delta_P = X - \mathbb{E} \, \varepsilon$。
3. 每个等变规则都是$X + c$，且$\mathbb{E}(\varepsilon + c)^2 = \infty$。因此没有等变规则具有有限风险。
:::

::: answer chk:dcsn-computing
1. 我们需要$\frac{\ln 2}{2N} \le 10^{-6}$，因此$N \ge 346{,}574$。
2. 将所有风险除以$5$，最后再将$V_-$和$V_+$乘以$5$。差距的上界是$5 \sqrt{\ln k/(2N)}$。
3. 我们有$\lvert \tanh u \rvert < 1$，且当$u \to 0$时$\tanh(u)/u \to 1$。因此$\delta_m(x)/x = m^2 \, \frac{\tanh(mx)}{mx} \to m^2$。当$m$较小时，最佳因子$c = \frac{m^2}{1 + m^2}$近似为$m^2$，所以当$m$较小且$x$适中时，两个规则几乎一致。
:::

## 练习题

::: solution exr:dcsn-half
风险是$(p - \frac12)^2$。令$t = (p - \frac12)^2$，则$p(1 - p) = \frac14 - t$。于是$t < \frac{1}{n}(\frac14 - t)$等价于$t < \frac{1}{4(n + 1)}$。常数风险更小，当且仅当$\lvert p - \frac12 \rvert < \frac{1}{2 \sqrt{n + 1}}$。
:::

::: solution exr:dcsn-weighted
在$X = x$之后，后验密度是$p^x (1 - p)^{n - x}$的常数倍。因此，$a$的后验损失是常数乘以
$$ \int_0^1 (p - a)^2 \, p^{x - 1} (1 - p)^{n - x - 1} \, dp . $$
对于$1 \le x \le n - 1$，这等于常数乘以$(p - a)^2$在$\operatorname{Beta}(x, n - x)$下的均值。它在该分布的均值$\frac{x}{n}$处最小。

对于$x = 0$，若$a \ne 0$，因子$p^{-1}$使积分发散。对于$a = 0$，该积分为$\int_0^1 p (1 - p)^{n - 1} \, dp < \infty$。因此$a = 0 = \frac{x}{n}$是唯一的最小值点。同样，$a = 1$是$x = n$时的唯一最小值点。$X/n$的风险为$\frac{p(1 - p)/n}{p(1 - p)} = \frac1n$，因此其贝叶斯风险有限，由@thm:dcsn-bayes可知它是贝叶斯规则。
:::

::: solution exr:dcsn-plus-one
规则$X$对所有$\theta$的风险都是$1$。规则$X + 1$的方差为$1$，偏差为$1$，因此对所有$\theta$，其风险为$2$。
:::

::: solution exr:dcsn-risk-set
设$\phi_i$为在点$i$处说$2$的概率。则$R_1 = \frac12 (\phi_1 + \phi_2)$，且$R_2 = 1 - \frac12 (\phi_2 + \phi_3)$。不随机抽样的八条规则给出点$(0, 1)$、$(\frac12, 1)$、$(0, \frac12)$、$(\frac12, \frac12)$（两次）、$(1, \frac12)$、$(\frac12, 0)$和$(1, 0)$。因此$S$是以$(0, \frac12)$、$(\frac12, 0)$、$(1, 0)$、$(1, \frac12)$、$(\frac12, 1)$和$(0, 1)$为顶点的六边形。

对于$\phi_1 = 0$、$\phi_3 = 1$和$\phi_2 = \frac12$，两种风险都是$\frac14$。对于先验$(\frac12, \frac12)$，规则的贝叶斯风险为$\frac12 + \frac14 (\phi_1 - \phi_3) \ge \frac14$。因此值为$\frac14$，且该先验是最不利先验（@thm:dcsn-minimax）。最小最大规则在第一个点说$1$，在第三个点说$2$，在第二个点抛公平硬币。
:::

::: solution exr:dcsn-weighted-minimax
对每个$p \in (0, 1)$，$X/n$的风险都是$\frac1n$。因此它等于均匀先验下$X/n$的贝叶斯风险，而$X/n$是该先验的贝叶斯规则。由@thm:dcsn-minimax可知它是最小最大规则。
:::

::: solution exr:dcsn-constant-risk
设$\delta$具有常数风险$c < \infty$，并假设它不是最小最大规则。则存在规则$\delta'$满足$\sup_\theta R(\theta, \delta') < c$。因此对所有$\theta$有$R(\theta, \delta') < R(\theta, \delta)$。于是$\delta'$优于$\delta$，且$\delta$不可容许。
:::

::: solution exr:dcsn-uniform-prior
$X/n$的贝叶斯风险是$\int_0^1 \frac{p(1 - p)}{n} \, dp = \frac{1}{6n}$。$\delta_n$的贝叶斯风险是其常数风险$\frac{1}{4(\sqrt n + 1)^2}$。前者更小，当且仅当$2 (\sqrt n + 1)^2 < 3 n$，因此$\sqrt n \, (\sqrt{1.5} - 1) > 1$。这意味着$\sqrt n > 4.449$和$n > 19.8$，所以$n \ge 20$。该先验下的最佳规则是后验均值$\frac{X + 1}{n + 2}$。
:::

::: solution exr:dcsn-linex
对勒贝格测度，后验分布是$N(x, 1)$。对于$\vartheta$，在该分布下$\mathbb{E} \, e^{a - \vartheta} = e^{a - x + \frac12}$，因此后验损失是
$$ \rho(a \mid x) = e^{a - x + \frac12} - (a - x) - 1 . $$
其导数$e^{a - x + \frac12} - 1$在$a = x - \frac12$处为$0$且单调递增，因此这是最小值点。

设$Z = X - \theta$，其分布为$N(0, 1)$。规则$X - \frac12$的风险为$\mathbb{E} \, e^{Z - \frac12} + \frac12 - 1 = \frac12$。规则$X$的风险为$\mathbb{E} \, e^Z - 1 = e^{\frac12} - 1 = 0.649$。两个数都不依赖于$\theta$，因此$X - \frac12$更好，$X$不可容许。
:::

::: solution exr:dcsn-affine
风险是$a^2 + \big( (a - 1) \theta + b \big)^2$。对于$a > 1$，风险至少为$a^2 > 1$，因此$X$更好。

设$a < 0$，且$c = \frac{b}{1 - a}$。则$(a - 1) \theta + b = -(1 - a)(\theta - c)$，且$1 - a > 1$。因此风险为$a^2 + (1 - a)^2 (\theta - c)^2 > (\theta - c)^2$，即常数规则$c$的风险。
:::

::: solution exr:dcsn-quantile
设$q$是后验分布$\Pi$的$\alpha$分位数：$\Pi(\theta \le q) \ge \alpha$且$\Pi(\theta \ge q) \ge 1 - \alpha$。所有后验损失都有限，因为$\Pi$有均值。设$a > q$。当$\theta \le q$时，差值$L(\theta, a) - L(\theta, q)$为$(1 - \alpha)(a - q)$。当$\theta > q$时，该差值至少为$-\alpha (a - q)$；当$q < \theta < a$时为$(a - \theta) - \alpha (a - q)$，当$\theta \ge a$时为$-\alpha(a - q)$。因此
$$ \rho(a) - \rho(q) \ge (a - q) \big( (1 - \alpha) \, \Pi(\theta \le q) - \alpha \, \Pi(\theta > q) \big) = (a - q) \big( \Pi(\theta \le q) - \alpha \big) \ge 0 . $$
对于$a < q$，将两边交换后得到$\rho(a) - \rho(q) \ge (q - a) \big( \Pi(\theta \ge q) - (1 - \alpha) \big) \ge 0$。
:::

::: solution exr:dcsn-common-mean
设$O$为正交矩阵，其第一行为$\frac{1}{\sqrt d} (1, \ldots, 1)$，并设$U = OX$。则$U$服从分布$N(O \theta, \mathbf{1}_d)$。$U$的第一个坐标为$U_1 = \sqrt d \, \bar X$，且$O(\bar X \mathbf{1}) = (U_1, 0, \ldots, 0)$。因此$OY = (0, U')$满足$U' = (U_2, \ldots, U_d)$，且$\lvert Y \rvert = \lvert U' \rvert$。

旋转$O$保持总平方误差不变。它把规则改为：第一个坐标用$U_1$，其余$d - 1$个坐标用$\big( 1 - \frac{d - 3}{\lvert U' \rvert^2} \big) U'$。第一部分的风险为$1$。第二部分是$d - 1 \ge 3$维的 James–Stein 规则，因为$(d - 1) - 2 = d - 3$。由@thm:dcsn-james-stein，其风险为$(d - 1) - (d - 3)^2 E_\theta \lvert U' \rvert^{-2}$。总风险为$d - (d - 3)^2 E_\theta \lvert Y \rvert^{-2} < d$。
:::

::: solution exr:dcsn-exponential
设$x_{(1)} = \min_i x_i$。似然为：当$\theta < x_{(1)}$时是$e^{n \theta - \sum_i x_i}$，否则是$0$。除以它的积分后得到$n \, e^{-n (x_{(1)} - \theta)}$。所以在这个分布下，$x_{(1)} - \theta$服从均值为$\frac1n$的指数分布，且$\delta_P = X_{(1)} - \frac1n$。

在$P_\theta$下，变量$X_{(1)} - \theta$是$n$个独立指数变量中最小的那个。它服从均值为$\frac1n$、方差为$\frac{1}{n^2}$的指数分布。所以$\delta_P$的风险为$\frac{1}{n^2}$。规则$\bar X - 1$是等变的，其风险为$\frac1n$，是$n$倍。
:::

::: solution exr:dcsn-not-closed
设$\Theta = \{1, 2\}$、$A = (0, 1]$、$L(1, a) = 1 + a$和$L(2, a) = 1$，并设$P_1 = P_2$。若某规则的作用均值为$s$，则其风险向量为$(1 + s, 1)$。这里$s \in (0, 1]$，且每个这样的$s$都可能出现。所以$S = \{(1 + s, 1) : 0 < s \le 1\}$，它不闭。

最大风险是$1 + s$。它的下确界是$V = 1$，没有规则能达到。常数规则$\frac{s}{2}$好于均值为$s$的规则。所以没有规则是可容许的。
:::

::: solution exr:dcsn-plane
*第一部分.* 若$h = 0$，则两边都是$0$。否则处处有$m > 0$。我们可以在积分号下求导，因为$h$有界，且在某个圆盘外是$0$。由$\nabla_x \varphi(x - \theta) = (\theta - x) \, \varphi(x - \theta)$可得
$$ \nabla m(x) = \int (\theta - x) \, \varphi(x - \theta) \, h(\theta)^2 \, d\theta = m(x) \big( \delta_\pi(x) - x \big) , $$
其中$\delta_\pi$是后验均值。所以$\delta_\pi(x) = x + \frac{\nabla m(x)}{m(x)}$。由@eq:dcsn-posterior-mean，$x$的后验损失比$\delta_\pi(x)$的大$\lvert x - \delta_\pi(x) \rvert^2$。按@eq:dcsn-bayes-exchange的方式，用密度$m$积分：
$$ r(\pi, X) - r(\pi) = \int \frac{\lvert \nabla m(x) \rvert^2}{m(x)} \, dx . $$

函数$h^2$是利普希茨的，且在圆盘外$0$。逐坐标分部积分，把导数从$\varphi$移到$h^2$上：
$$ \nabla m(x) = \int \varphi(x - \theta) \, \nabla (h^2)(\theta) \, d\theta = 2 \int \varphi(x - \theta) \, h(\theta) \, \nabla h(\theta) \, d\theta . $$
由柯西-施瓦茨不等式得$\lvert \nabla m(x) \rvert^2 \le 4 \, m(x) \int \varphi(x - \theta) \lvert \nabla h(\theta) \rvert^2 \, d\theta$。两边除以$m(x)$，再对$x$积分。由于$\int \varphi(x - \theta) \, dx = 1$，由托内利定理得界$4 \int \lvert \nabla h \rvert^2 \, d\theta$。

*第二部分.* 设$j \ge 2$，并设$\pi_j$的密度为$h_j^2$。函数$h_j$是利普希茨的，在$1 < \lvert \theta \rvert < j$处$\lvert \nabla h_j(\theta) \rvert = \frac{1}{\lvert \theta \rvert \ln j}$，在$\lvert \theta \rvert < 1$和$\lvert \theta \rvert > j$处$0$。在极坐标下
$$ r(\pi_j, X) - r(\pi_j) \le 4 \int_1^j \frac{2 \pi r}{r^2 (\ln j)^2} \, dr = \frac{8 \pi}{\ln j} \to 0 . $$
这是@thm:dcsn-blyth的性质3。性质1成立，因为$X$的风险为$2$，且$\pi_j$的质量有限。对固定的$\theta$，$h_j(\theta)$随$j$增大，并趋于$1$。设$U$非空且为开集。则对某个$j_0$有$\pi_{j_0}(U) > 0$，且对所有$j \ge j_0$有$\pi_j(U) \ge \pi_{j_0}(U)$。这是性质2。

还需证明有限风险函数是连续的。@thm:dcsn-mean-admissible的证明仍然适用。对正方形内的$\theta$，凸函数$\theta \mapsto e^{\langle \theta, x \rangle}$不超过它在四个顶点处的值之和。所以$\theta$处风险的被积函数不超过一个常数乘以四个顶点处被积函数之和，再加一个可积函数。由控制收敛定理得连续性，且$X$是可容许的。
:::

::: solution exr:dcsn-three-points
函数`ThreePoints(1.5)`用二分法求出$w$，风险由`MeanRisk`给出。结果为$w = 0.3117$。在$0$和$\pm 1.5$处的风险于是都为$0.5562$。在$[0, 1.5]$上取$601$个点的网格，没有任何风险超过该值；由对称性，在$[-1.5, 0]$上也一样。

所以风险处处不超过贝叶斯风险$0.5562$。由@thm:dcsn-minimax，该规则是最小最大规则，先验是最不利先验——至少就网格计算所能显示的范围而言。最优规则$cX$的最大风险为$0.6923$。
:::

::: solution exr:dcsn-lean
`hd`左边是$c$，因为先验的和为$1$。右边是`e`的风险的平均值，因此至多等于其中最大的一个。

```lean
example {Θ D : Type*} [Fintype Θ] [Nonempty Θ] (R : Θ → D → ℝ) (p : Θ → ℝ)
    (hp : ∀ t, 0 ≤ p t) (hsum : ∑ t, p t = 1) (d : D) (c : ℝ) (hc : ∀ t, R t d = c)
    (hd : ∀ e, ∑ t, p t * R t d ≤ ∑ t, p t * R t e) (e : D) :
    ⨆ t, R t d ≤ ⨆ t, R t e := by
  have h1 : ∑ t, p t * R t d = c := by simp [hc, ← Finset.sum_mul, hsum]
  have h2 : ∀ t, R t e ≤ ⨆ t, R t e := le_ciSup (Set.finite_range _).bddAbove
  have h3 : ∑ t, p t * R t e ≤ ⨆ t, R t e := by
    calc ∑ t, p t * R t e ≤ ∑ t, p t * ⨆ t, R t e :=
          Finset.sum_le_sum fun t _ ↦ mul_le_mul_of_nonneg_left (h2 t) (hp t)
      _ = _ := by rw [← Finset.sum_mul, hsum, one_mul]
  calc ⨆ t, R t d = c := by simp [hc]
    _ ≤ _ := h1 ▸ (hd e).trans h3
```
:::

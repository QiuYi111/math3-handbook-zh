---
title: 答案与解法
---

## 自我检测

::: answer chk:cms-opening
1. 球是$\{-1, 1\}$。对于$\varepsilon > 0$，帽是点$u$，其测度为$\frac12$。边界是$e^{-\varepsilon^2/2} \ge e^{-1/2} > 0.6$。
2. $e^{-n/200} \le 10^{-6}$对$n \ge 200 \cdot 6 \log 10 = 2763.1$成立，因此也对$n \ge 2{,}764$。
3. 这个圆锥的点靠近原点。它们到$\varepsilon u$的距离接近$\varepsilon$，且$\varepsilon > \sqrt{1 - \varepsilon^2}$适用于$\varepsilon > 1/\sqrt2$。
:::

::: answer chk:cms-function
1. 一个测度至少为$\frac12$的集合包含一个点或两个点。对于一个点的情形$a$，当$t \le 1$时有$\{a\}_t = \{a\}$，且$\{a\}_t$是整个空间当$t > 1$成立。因此$\alpha(t) = \frac12$适用于$t \le 1$，而$\alpha(t) = 0$适用于$t > 1$。
2. 函数$f/L$在中位数$Mf/L$处是$1$-Lipschitz的。因此$\mu(f \ge Mf + t) = \mu(f/L \ge Mf/L + t/L) \le \alpha(t/L)$。
3. 常数函数就是自己的中位数，因此三个集合都是空集，这些界成立。
:::

::: answer chk:cms-gauss
1. 它是$\lVert A \rVert$。我们有$\big\lvert \lvert Ax \rvert - \lvert Ay \rvert \big\rvert \le \lvert A(x - y) \rvert \le \lVert A \rVert \, \lvert x - y \rvert$，且以$y = 0$为常数时，无法取得更小的常数。
2. 它用于把$\mathbb{R}^{2n}$中的标准高斯向量$(h, g)$的分布律变为标准形式，从而使旋转后向量对的分布不变。第二步再次使用它来分解乘积的均值。
3. 在$g_\varphi$取固定值时，对$\dot g_\varphi$进行平均的步骤。直线路径的速度为$g - h$，其坐标与点的坐标具有协方差$s - (1 - s) = 2s - 1$。因此，点与速度仅在$s = \frac12$时相互独立。
:::

::: answer chk:cms-sphere
1. 它给出$\lvert f \rvert \le 2$，因此$F$是利普希茨连续的，且它给出$\mathbb{E} F(g) = 0$，使得指数中不再有平均值。
2. 该界限仅在 $t > 3\pi \sqrt{\log2} = 7.8$ 时低于 $1$。$f$ 的两个值相差至多为 $2$，因此对于这些 $t$，概率无论如何都是 $0$。该定理对 $n = 1$ 没有说明。
3. 函数$\xi \mapsto f(\sqrt n \, \xi)/\sqrt n$在单位球上是$1$-Lipschitz的。因此，$f(\sqrt n \, \theta)$与其均值的偏差至少为$t$，其概率最多为$2e^{-cn(t/\sqrt n)^2} = 2e^{-ct^2}$。
:::

::: answer chk:cms-isoperimetry
1. 这里$a = 0.674$，而$A_a = \{ x \ne 0 \}$的度量是$1$。
2. 一个满足$\xi_1 = \sin\varphi > 0$的点到$A$的距离为$2\sin\frac\varphi2$。当$\varphi < \frac\pi2$时，它小于$\sqrt2$，因此只缺少点$e_1$，测度为$1$。
3. 距离$t$是弦的长度。该距离对应的点的高度为$t\sqrt{1 - t^2/4}$，它小于$t$，且至少为$t/\sqrt2$，适用于$t \le \sqrt2$。$1/\sqrt2$的平方是缺失的因子。
:::

::: answer chk:cms-spaces
1. 该映射是$\frac a{\sqrt{2\pi}}$-李普希茨的，因此$\mathbb{P}(f(U) - \mathbb{E} f(U) \ge t) \le e^{-4t^2/(\pi a^2)}$。
2. 对于$f(x) = x_1$，当$t \le \frac12$时，我们有$\mathbb{P}(\lvert U_1 - \frac12 \rvert \ge t) = 1 - 2t$，这在任意维度都成立。
3. 正交矩阵 $U^{\mathsf T}V$ 的行列式为 $-1$，因此它有一个特征值 $-1$。设 $v$ 为单位特征向量，则有 $Vv = -Uv$ 和 $\lvert (U - V)v \rvert = \lvert 2Uv \rvert = 2$。对于单位向量 $v$，柯西-施瓦茨不等式给出 $\lvert (U - V)v \rvert \le \lvert U - V \rvert$。所以，两个行列式不同的矩阵至少相距 $2$，且它们的行列式相差 $2$。
:::

::: answer chk:cms-projection
1. 投影是恒等映射，所以$\lvert Px \rvert = \lvert x \rvert$恒成立。该定理仅给出了概率的一个上界。这是正确的，但较弱。
2. 由因子 $\log 10^6/\log 10^3 = 2$。
3. 不对。矩阵$A$的核非零，因为$m < n$。如果$x_1 - x_2 \ne 0$在核中，则$Ax_1 = Ax_2$，且下界不成立。
:::

::: answer chk:cms-limits
1. 是的，根据@prop:cms-lp的第一部分结合$L_1 = \sqrt n$。
2. 指数是 $4 \cdot 10^{-4} \cdot 10^6/\pi^3 = 12.9$，上界是 $2e^{-12.9} = 5.0 \cdot 10^{-6}$。
3. 是的：$\lvert f(X) - \mathbb{E} f(X) \rvert \le \sup f - \inf f$。但这个界限来自$f$的取值范围，而不是来自集中性。
:::

::: answer chk:cms-computing
1. 第一步得到$b = \varepsilon$和$d = \frac14\varepsilon(1 - \varepsilon^2)$，循环一步得到$b = \varepsilon + \frac12\varepsilon(1 - \varepsilon^2) = \frac{3\varepsilon - \varepsilon^3}2$。
2. 两个项的商接近$1 - \varepsilon^2$，因此步骤数的量级为$\varepsilon^{-2} \log(10^{17}/\varepsilon^2)$。对于$\varepsilon = 10^{-3}$，此估计约为$5 \cdot 10^7$，而对于$n = 10$，循环执行$3.7 \cdot 10^7$步。对于$n = 10$，帽子几乎占据了半数的测度，所以$(1 - b)/2$不会丢失有效数字。
3. 到任意非空集合的距离是$1$-Lipschitz的，由@prop:cms-equivalence的第2部分的证明可知。
:::

## 练习题

::: solution exr:cms-cap-bound
1. 这个上界是$e^{-12.5} = 3.73 \cdot 10^{-6}$。它比实际值大了$13.2$倍。
2. 两个帽的界为$7.5 \cdot 10^{-6}$。第二章的界为$2e^{-3 \cdot 25/8} = 1.7 \cdot 10^{-4}$。
3. $n\varepsilon^2/2 = 6\log10$给出$\varepsilon = \sqrt{12 \log 10/n} = 0.0526$。
:::

::: solution exr:cms-which-lipschitz
$\lvert x \rvert$：是的，由三角不等式可知，常数 $1$ 是最小的那个（$y = 0$）。$\lvert x \rvert^2$：它不是利普希茨连续的，因为 $\lvert re_1 \rvert^2 - \lvert 0 \rvert^2 = r^2$ 不能被 $r$ 的倍数所限制。$\max_i x_i$：是的，由 @ex:cms-maximum 可知。点 $0$ 和 $e_1$ 之间的距离为 $1$，函数值分别为 $0$ 和 $1$，因此常数 $1$ 是最小的那个。$\lVert x \rVert_1$：由柯西-施瓦茨不等式 $\big\lvert \lVert x \rVert_1 - \lVert y \rVert_1 \big\rvert \le \sum_i \lvert x_i - y_i \rvert \le \sqrt n \, \lvert x - y \rvert$ 可得，当且仅当 $x = (1, \ldots, 1)$ 和 $y = 0$ 成立时取等号。因此最小常数为 $\sqrt n$，该函数仅在 $n = 1$ 时是 $1$-利普希茨连续的。
:::

::: solution exr:cms-archimedes
1. 对于$n = 3$和$k = 1$，在@eq:rvd-coordinates中$1 - y^2$的指数是$0$。因此，$\theta_1$在$(-1, 1)$上的密度是常数，该常数为$\frac12$。该区域的测度是$\int_a^b \frac12 \, dy$。
2. 这些点的高度介于$\sin 30^\circ = \frac12$和$1$之间。所以它是四分之一。
3. 该算法从$b = \varepsilon$和$d > 0$开始。对于$n \ge 5$，它至少进行一步，每步都加上正数$2d$。
:::

::: solution exr:cms-uniform-map
1. 函数$\Phi$连续，从$0$递增到$1$。因此对每个$x$，都有$\mathbb{P}(\Phi(g_1) \le \Phi(x)) = \mathbb{P}(g_1 \le x) = \Phi(x)$，且$\Phi(g_1)$具有全变差。导数$\frac1{\sqrt{2\pi}} e^{-x^2/2}$在$0$处取得最大值$\frac1{\sqrt{2\pi}}$。由中值定理，这就是一个李普希茨常数。在$0$处的商趋于它，所以它是最小的那个。
2. 由于$F$不是常数，$L > 0$。设$\alpha'$为均匀分布的浓度函数。集合$[0, \frac12]$给出$\alpha'(t) \ge \frac12 - t$对于$t \le \frac12$。$\gamma^1$的浓度函数由@prop:cms-half-measure得到为$1 - \Phi(t)$。因此@prop:cms-lipschitz-image的第一部分给出$\frac12 - t \le 1 - \Phi(t/L)$，即$\Phi(t/L) - \Phi(0) \le t$。除以$t$，并令$t \to 0$。结果是$\frac1{L\sqrt{2\pi}} \le 1$。
:::

::: solution exr:cms-median-mean
1. 对尾部（@prop:fub-layer-cake）积分，得到
$$ \mathbb{E} \lvert Y - m \rvert = \int_0^\infty \mathbb{P}(\lvert Y - m \rvert \ge t) \, dt \le \int_0^\infty 2e^{-t^2/K^2} \, dt = \sqrt\pi \, K . $$
所以$Y$是可积的且$\lvert \mathbb{E} Y - m \rvert \le \sqrt\pi \, K$。假设是@thm:sgv-equivalence中的陈述（1）对$Y - m$成立。因此$\lVert Y - m \rVert_{\psi_2} \le \sqrt3 K$。由@prop:sgv-norm的第4部分可知，变量$Y - \mathbb{E} Y = (Y - m) - \mathbb{E}(Y - m)$的范数至多为$2\sqrt3 K$。带有该常数的陈述（1）即为结论，因为$(2\sqrt3 K)^2 = 12K^2$。
2. 设$m$是一个中位数，满足$m = \mathbb{E} Y + s$且$s > 0$。则$\frac12 \le \mathbb{P}(Y \ge m) = \mathbb{P}(Y - \mathbb{E} Y \ge s) \le 2e^{-s^2/K^2}$，所以$s \le K\sqrt{\log4}$。当$m < \mathbb{E} Y$时，用$-Y$。由@thm:sgv-equivalence得$\lVert Y - \mathbb{E} Y \rVert_{\psi_2} \le \sqrt3 K$。常数$\mathbb{E} Y - m$的范数至多为$K\sqrt{\log4}/\sqrt{\log2} = \sqrt2 K$（由@prop:sgv-norm的第2部分）。所以$\lVert Y - m \rVert_{\psi_2} \le (\sqrt3 + \sqrt2)K$，且$(\sqrt3 + \sqrt2)^2 = 5 + 2\sqrt6 < 10$。
:::

::: solution exr:cms-sets-functions
1. 函数$-f$在中位数$-Mf$处是$1$-Lipschitz的。$-f$的第一个上界是$\mu(-f \ge -Mf + t) \le \alpha(t)$，也就是$f$的第二个上界。集合$\{ \lvert f - Mf \rvert \ge t \}$是两个集合的并集，由此得到第三个上界。
2. 函数$f/L$在中位数$Mf/L$处是$1$-Lipschitz的。因此$\mu(\lvert f - Mf \rvert \ge t) \le 2\alpha(t/L)$。
3. 设$m < m'$为中位数，并假设$m' - m \ge Lt$。则$\frac12 \le \mu(f \ge m') \le \mu(f \ge m + Lt) \le \alpha(t) < \frac12$，矛盾。
:::

::: solution exr:cms-great-subspheres
1. 设$\eta$为$\xi$在$V$上的投影。若$\eta = 0$，则$d(\xi, V) = 1$成立，且$S_V$上每一点到$\xi$的距离为$\sqrt2$。设$\eta \ne 0$，设$\varphi \in [0, \frac\pi2)$为$\xi$与$\eta$之间的夹角。则$d(\xi, V) = \sin\varphi$成立，且$S_V$上的点$\eta/\lvert \eta \rvert$到$\xi$的距离为$2\sin\frac\varphi2$。由于$\cos\frac\varphi2 \ge \frac1{\sqrt2}$，
$$ \sin\varphi = 2\sin\tfrac\varphi2 \cos\tfrac\varphi2 \ge \sqrt2 \, \sin\tfrac\varphi2 , \qquad \text{so} \quad 2\sin\tfrac\varphi2 \le \sqrt2 \sin\varphi . $$
2. 函数$f(\xi) = d(\xi, V)$是$1$-Lipschitz的，并且$\mathbb{E} f(\theta) \le (\mathbb{E} f(\theta)^2)^{1/2} = \sqrt{k/n}$由@ex:cms-subspace得出。由第1部分可知，该事件包含于$\{ f \ge \sqrt{k/n} + t \} \subseteq \{ f - \mathbb{E} f(\theta) \ge t \}$。现在使用@thm:cms-sphere中关于单尾的界。
3. 取$t = 0.02$。概率最多为$e^{-400/(9\pi^2)} < 0.012$，且$\delta = \sqrt2(\sqrt{0.001} + 0.02) < 0.0731$。
:::

::: solution exr:cms-psi2-lipschitz
1. @thm:sgv-equivalence的第（4）条对$f(g) - \mathbb{E} f(g)$成立，取$K = \frac{\pi L}{2\sqrt2}$。因此范数至多为$\frac4{\sqrt3} K = \pi\sqrt{2/3} \, L < 2.57 L$。
2. 对于$f(x) = x_1$和$L = 1$，范数是$\lVert g_1 \rVert_{\psi_2} = \sqrt{8/3}$。
3. 由@thm:cms-sphere的陈述（1）可知@thm:sgv-equivalence成立，且$K^2 = \frac{9\pi^2}n$成立。因此范数至多为$\sqrt3 K = \frac{3\sqrt3 \, \pi}{\sqrt n}$。
:::

::: solution exr:cms-l1-norm
1. $\mathbb{E} \lvert g_1 \rvert = \sqrt{2/\pi}$和$\mathbb{E} g_1^2 = 1$。所以$\mathbb{E} Y = \sqrt{2/\pi} \, n$和$\operatorname{Var} Y = (1 - \frac2\pi)n$。比值是$\sqrt{\frac\pi2 - 1}/\sqrt n = 0.756/\sqrt n$。对于$n = 1{,}000$，这是$0.024$，如@fig:cms-lp所示。
2. 最小常数是$\sqrt n$，这由@exr:cms-which-lipschitz得出。@thm:cms-gauss取$L^2 = n$和$t = \varepsilon \, \mathbb{E} Y$，对每条尾部给出的指数是$\frac{2t^2}{\pi^2n} = \frac{4\varepsilon^2n}{\pi^3}$。
3. 由@prop:sgv-norm的第4部分可知，$\lVert \lvert g_i \rvert - \mathbb{E} \lvert g_i \rvert \rVert_{\psi_2} \le 2\sqrt{8/3}$。因此，@thm:sgv-hoeffding与$\sum K_i^2 = \frac{32n}3$结合可得指数。
$$ \frac{3t^2}{128n} = \frac{3\varepsilon^2n}{64\pi} = 0.0149 \, \varepsilon^2n . $$
Lipschitz函数定理给出$\frac4{\pi^3}\varepsilon^2n = 0.129 \, \varepsilon^2n$，在因子$8.6$上更优。两者在$\varepsilon$和$n$中均具有正确的量级。
:::

::: solution exr:cms-signs
1. 行是独立的，因此变量也是独立的。我们有 $\mathbb{E} \langle r_i, x \rangle^2 = \sum_j x_j^2 = 1$，因为混合项的均值为 $0$。由 @eq:sgv-signs 和 $\lVert \langle r_i, x \rangle \rVert_{\psi_2} \le \sqrt{8/3}$，所以 @lem:sgv-product 得到 $\lVert \langle r_i, x \rangle^2 \rVert_{\psi_1} \le \frac83$。中心化后最多得到因子 $2$（见 @def:sgv-psi1 之后的文字）。
2. $\lvert Ax \rvert^2 - 1 = \sum_{i=1}^m \frac1m (\langle r_i, x \rangle^2 - 1)$. 使用 @eq:sgv-bernstein-weights 与 $K = \frac{16}3$、$a_i = \frac1m$ 和 $t = \varepsilon$。指数是 $\frac{\varepsilon^2m}{4K^2} = \frac{9\varepsilon^2m}{1024}$ 和 $\frac{\varepsilon m}{2K} = \frac{96\varepsilon m}{1024}$ 中较小的一个。对于 $\varepsilon < 1$，取第一个。
3. 如果对某个$z \ge 0$有$\lvert z^2 - 1 \rvert < \varepsilon$，则$\lvert z - 1 \rvert \le \lvert z - 1 \rvert (z + 1) < \varepsilon$。当$x_i = x_j$时无须证明。对其余配对，对单位向量$\frac{x_i - x_j}{\lvert x_i - x_j \rvert}$用第2部分。由并集界，@eq:cms-distances失败的概率至多为$N^2 e^{-9\varepsilon^2m/1024}$。若$m \ge \frac{1024}3 \varepsilon^{-2} \log N$，这至多为$\frac1N$，所以$C = 342$就够了。证明未用到$m \le n$。当$m > n$时命题成立，但这样的映射不降低维数。
:::

::: solution exr:cms-exponent
1. 由@prop:rvd-gallery得$\mathbb{E}\theta_1^2 = \frac1n$，且$\mathbb{E}\theta_1 = 0$。所以
$$ \frac1n = \int_0^\infty 2t \, \mathbb{P}(\lvert \theta_1 \rvert \ge t) \, dt \le \int_0^\infty 4te^{-at^2} \, dt = \frac2a . $$
2. 固定$s > 0$。由假设取$t = s/\sqrt n$，得$\mathbb{P}(\lvert \sqrt n \, \theta_1 \rvert \ge s) \le 2e^{-a_ns^2/n}$。由@thm:rvd-maxwell，左边趋于$2(1 - \Phi(s)) > 0$。所以对每个$s > 0$，都有$\limsup \frac{a_n}n \le -\frac1{s^2} \log(1 - \Phi(s))$。$N(0, 1)$的密度在$[s, s + 1]$上递减，所以$1 - \Phi(s) \ge \frac1{\sqrt{2\pi}} e^{-(s+1)^2/2}$。因此
$$ \limsup_{n \to \infty} \frac{a_n}n \le \frac{(s + 1)^2 + \log(2\pi)}{2s^2} \to \frac12 \qquad (s \to \infty) . $$
:::

::: solution exr:cms-two-sets
1. 设$f(\xi) = d(\xi, A)$，并令$\kappa = \mathbb{E} f(\theta)$。由@thm:cms-sphere，集合$D = \{ \lvert f - \kappa \rvert \ge \delta \}$的测度至多为$2e^{-cn\delta^2}$。所以$A$和$B$不全包含于$D$。存在$a' \in A$满足$\lvert 0 - \kappa \rvert < \delta$，所以$\kappa < \delta$。存在$b \in B$满足$f(b) < \kappa + \delta < 2\delta$。由距离的定义，存在$a \in A$满足$\lvert a - b \rvert < 2\delta$。
2. 设$B$是$A_{2\delta}$的补集。它的所有点到$A$的距离都至少为$2\delta$。所以对$A$和$B$不可能属于情形1，且$\sigma_{n-1}(B) \le 2e^{-cn\delta^2}$。
:::

::: solution exr:cms-average-lipschitz
1. 对于$\lvert \cdot \rvert^p$在@eq:cms-path中的詹森不等式给出
$$ \lvert f(g) - f(h) \rvert^p \le \frac2\pi \int_0^{\pi/2} \Big( \frac\pi2 \Big)^p \lvert \langle \nabla f(g_\varphi), \dot g_\varphi \rangle \rvert^p \, d\varphi . $$
取均值并与积分交换次序。固定$\varphi$及$\nabla f(g_\varphi)$的一个取值$v$，则$\langle v, \dot g_\varphi \rangle$与$\lvert v \rvert Z$同分布。所以被积函数的均值为$\big( \frac\pi2 \big)^p \, \mathbb{E} \lvert Z \rvert^p \, \mathbb{E} \lvert \nabla f(g_\varphi) \rvert^p$，且$g_\varphi$与$g$同分布。
2. 由第1部分及托内利定理，对几乎所有$y$有$\mathbb{E} \lvert f(g) - f(y) \rvert^p < \infty$。取这样的一个$y$。则$f(g)$具有有限的$p$阶矩，因而可积。固定$g$时，变量$f(g) - \mathbb{E} f(h)$是$f(g) - f(h)$关于$h$的均值。所以由詹森不等式得$\mathbb{E} \lvert f(g) - \mathbb{E} f(g) \rvert^p \le \mathbb{E} \lvert f(g) - f(h) \rvert^p$。对$p$次幂用马尔可夫不等式即得结论。
3. 这里 $\lvert \nabla f(g) \rvert^4 = 16 \lvert g \rvert^4$、$\mathbb{E} \lvert g \rvert^4 = n^2 + 2n$ 和 $\mathbb{E} Z^4 = 3$。这个上界是
$$ \frac{\pi^4}{16} \cdot 3 \cdot \frac{16(n^2 + 2n)}{\delta^4n^4} = \frac{3\pi^4(n + 2)}{\delta^4n^3} . $$
它的量级是$n^{-2}$。这个界趋于$0$，但只是按$n$的幂衰减。对这个函数，@eq:sgv-chi-squared给出指数型界。
:::

::: solution exr:cms-second-moment
1. 由@exr:cms-average-lipschitz与$p = 2$可知，$f(g)$具有有限的二阶矩，且$\mathbb{E}(f(g) - f(h))^2 \le \frac{\pi^2}4 \, \mathbb{E} \lvert \nabla f(g) \rvert^2$，因为$\mathbb{E} Z^2 = 1$。左边是$2\operatorname{Var} f(g)$，因为$f(g)$与$f(h)$相互独立且分布相同。
2. @lem:cms-smoothing中的函数$f_\varepsilon$满足$\lvert \nabla f_\varepsilon \rvert \le L$，所以$\operatorname{Var} f_\varepsilon(g) \le \frac{\pi^2}8 L^2$。由于处处有$\lvert f_\varepsilon - f \rvert \le \varepsilon L \sqrt n$，当$\varepsilon \to 0$时方差趋于$\operatorname{Var} f(g)$。
3. 对$f(x) = x_1$，方差为$1$，右边为$\frac{\pi^2}8 = 1.23$。对$f(x) = \lvert x \rvert^2$，方差为$2n$，右边为$\frac{\pi^2}8 \cdot 4n = 4.93n$。线性函数表明，低于$1$的常数不可能。第5章证明了常数为$1$的不等式。
:::

::: solution exr:cms-extension-constant
1. 设$a = \lvert x \rvert$，$b = \lvert y \rvert$，且设$\varphi$为$x$与$y$之间的夹角。则
$$ \lvert x - y \rvert^2 - b^2 \Big\lvert \frac xa - \frac yb \Big\rvert^2 = (a^2 + b^2 - 2ab\cos\varphi) - (2b^2 - 2b^2\cos\varphi) = (a - b)(a + b - 2b\cos\varphi) . $$
最后一个因数至少为 $a - b$，所以乘积至少为 $(a - b)^2 \ge 0$。等号成立当且仅当 $a = b$。
2. 对于$\xi \in S^{n-1}$，我们有$\lvert f(\xi) \rvert \le \mathbb{E} \lvert \xi - \theta \rvert \le (\mathbb{E} \lvert \xi - \theta \rvert^2)^{1/2}$。这里$\mathbb{E} \lvert \xi - \theta \rvert^2 = 2 - 2\,\mathbb{E}\langle \xi, \theta \rangle = 2$。在@thm:cms-sphere的证明中，第一项最多为$\sqrt2 \, \lvert x - y \rvert$。第二项最多为$\lvert x - y \rvert$，由第1部分可知，而对于$y = 0$，我们有$\lvert F(x) \rvert \le \sqrt2 \lvert x \rvert$。
3. 将$L$代入$3$的位置，证明得到$c = \frac1{L^2\pi^2}$。对于$L = 1 + \sqrt2$，这是将$\frac1{(3 + 2\sqrt2)\pi^2} = 0.0174$代入$0.0113$的位置。
4. 极坐标给出$w(r)^n = na \int_0^r s^{n-1} e^{-s^2/2} \, ds$。因子$e^{-s^2/2}$介于$e^{-r^2/2}$与$1$之间，由此得到两个界。所以$w(r)/r \le a^{1/n}$。对$w^n$求导，并使用下界：
$$ w'(r) = \frac{a \, r^{n-1} e^{-r^2/2}}{w(r)^{n-1}} \le a^{1/n} \exp\Big( -\frac{r^2}2 + \frac{(n-1) r^2}{2n} \Big) \le a^{1/n} . $$
在$x \ne 0$处，$F$的导数是（对称）矩阵。它在方向$x$上的特征值为$w'(\lvert x \rvert)$，在与$x$垂直的方向上的特征值为$w(\lvert x \rvert)/\lvert x \rvert$。因此它的算子范数至多为$a^{1/n}$。取一条不经过$0$的线段。由中值不等式（@thm:mean-value-inequality），其两端点的像之间的距离至多为其长度的$a^{1/n}$倍。由于$F$是连续的，沿该线段取极限，可得到对一端在$0$处的线段也有同样的结论。将通过$0$的线段在点$0$处分成两段，并把两个估计相加。

还需估计$a$。对于$x > 0$，我们有$\Gamma(x + 1) \ge \int_x^\infty s^x e^{-s} \, ds \ge x^x e^{-x}$。由@prop:cvar-sphere-area$\omega_n = \pi^{n/2}/\Gamma(\frac n2 + 1) \le (2\pi e/n)^{n/2}$，所以$a^{1/n} \le \sqrt{e/n}$。
:::

::: solution exr:cms-two-point
证明参见@benyamini1984。反射$\rho$保持距离和测度$\sigma$（@thm:cvar-polar）。

1. 集合$A$、$\rho A$和$S_+$是闭集，所以$A^u$是闭集。对于一点$x$满足$\langle x, u \rangle > 0$，考察点对$\{ x, \rho x \}$。集合$A$和$A^u$中的点数相同。因此$\mathbf{1}_A(x) + \mathbf{1}_A(\rho x) = \mathbf{1}_{A^u}(x) + \mathbf{1}_{A^u}(\rho x)$。在这些$x$上积分。集合$\langle x, u \rangle = 0$保持不变。

2. 对于$x, y \in S_+$我们有$\langle x, \rho y \rangle = \langle x, y \rangle - 2\langle x, u \rangle \langle y, u \rangle$，所以$\lvert x - \rho y \rvert^2 - \lvert x - y \rvert^2 = 4\langle x, u \rangle\langle y, u \rangle \ge 0$。

现在设$x \in (A^u)_{\le t}$。集合$A^u$是紧集，因此存在$y \in A^u$满足$\lvert x - y \rvert \le t$。在下面每种情形中，我们证明$x$属于$(A_{\le t})^u$。

*$y$和$\rho y$都在$A$中。* 由于$\lvert \rho x - \rho y \rvert = \lvert x - y \rvert$，$x$和$\rho x$都在$A_{\le t}$中。所以$x \in A_{\le t} \cap \rho A_{\le t}$。

*两者中恰有一个在$A$中，且$x \in S_+$。* 则$y \in S_+$。若$y \in A$，则$x \in A_{\le t}$。若$\rho y \in A$，则$\rho x \in A_{\le t}$。在两种情形下都有$x \in S_+ \cap (A_{\le t} \cup \rho A_{\le t})$。

*两者中恰有一个在$A$中，且$x \notin S_+$。* 则$y$和$\rho x$在$S_+$中。由第一个结论可知$\lvert \rho x - y \rvert \le \lvert \rho x - \rho y \rvert = \lvert x - y \rvert \le t$。所以$x$和$\rho x$到$y$的距离都不超过$t$，反射后两者到$\rho y$的距离都不超过$t$。$y$和$\rho y$中有一个在$A$中，所以$x \in A_{\le t} \cap \rho A_{\le t}$。

集合$A_{\le t}$是闭集，因此由第1部分可得$\sigma((A^u)_{\le t}) \le \sigma((A_{\le t})^u) = \sigma(A_{\le t})$。

3. 该类包含$A$。设$M$为$\sigma(C \cap B)$在$\mathcal{C}$上的上确界，并设$C_k \in \mathcal{C}$满足$\sigma(C_k \cap B) \to M$。函数$f_k = d(\cdot, C_k)$是$1$-Lipschitz 的，取值于$[0, 2]$。由@thm:asc-arzela-ascoli，存在子列一致收敛到函数$f$。我们沿用记号$f_k$表示这个函数。设$C = \{ f = 0 \}$，它是闭集。

设$\delta > 0$。当$k$较大时，处处有$\lvert f_k - f \rvert \le \delta$，因此$C_k \subseteq \{ f \le \delta \}$。由此得到$\sigma(\{ f \le \delta \}) \ge \sigma(A)$，而当$\delta \to 0$时，得到$\sigma(C) \ge \sigma(A)$。特别地，$C$非空。同理可得$\sigma(C \cap B) \ge M$。

设 $t \ge 0$ 和 $x \in C_{\le t}$。存在一个 $y \in C$，满足 $\lvert x - y \rvert \le t$。对于大的 $k$，其不依赖于 $x$，有 $f_k(x) \le f_k(y) + t \le t + \delta$。因此 $C_{\le t} \subseteq (C_k)_{\le t + \delta}$ 且 $\sigma(C_{\le t}) \le \sigma(A_{\le t + \delta})$。集合 $A_{\le t + \delta}$ 随着 $\delta \to 0$ 减少到 $A_{\le t}$。所以 $\sigma(C_{\le t}) \le \sigma(A_{\le t})$。对于 $t = 0$，这给出 $\sigma(C) \le \sigma(A)$。因此 $C \in \mathcal{C}$，且 $\sigma(C \cap B) = M$。

4. *两者之差的测度为$0$。* 设$\sigma(B \setminus C) > 0$。由于$\sigma(B) = \sigma(C)$，也有$\sigma(C \setminus B) > 0$。这两个集合上的锥体都有正体积。由勒贝格密度定理（@thm:ldiff-density），几乎所有这些点都是密度点。设$K = \{ r\xi : 0 < r \le 1, \ \xi \in E \}$是一个锥体，并设$0 < r < 1$。乘以$\frac1{2r}$把$K$中靠近$r\xi$的点恰好映到$K$中靠近$\frac12\xi$的点，因为这两个点的长度都不超过$1$。所以，若$r\xi$是$K$的密度点，则$\frac12\xi$也是密度点。因此存在$x \in C \setminus B$和$y \in B \setminus C$，使得$\frac12x$和$\frac12y$分别是这两个锥体的密度点。

我们有$\langle x, e \rangle < s \le \langle y, e \rangle$。设$u = (y - x)/\lvert y - x \rvert$。则$\langle u, e \rangle > 0$，且$\rho x = y$，这是因为$\lvert x \rvert = \lvert y \rvert$；并且$\langle y, u \rangle = (1 - \langle x, y \rangle)/\lvert y - x \rvert > 0$。映射$\rho$是线性的，并且保持距离。所以$\frac12y$是$\rho(C \setminus B)$上的锥体和$B \setminus C$上的锥体的密度点。在以$\frac12y$为中心的小球中，这两个锥体各自占有一半以上的体积。所以它们的交也有正体积，并且在$\{ \langle \cdot, u \rangle > 0 \}$内也是如此。这意味着集合
$$ Z = \{ z : \langle z, u \rangle > 0 , \ z \in B \setminus C , \ \rho z \in C \setminus B \} $$
具有正测度。

在一对$\{ z, \rho z \}$与$\langle z, u \rangle > 0$上比较$C$和$C^u$。由于$\langle z, e \rangle - \langle \rho z, e \rangle = 2\langle z, u \rangle\langle u, e \rangle > 0$，$\rho z \in B$蕴含$z \in B$。所以$C^u$在$B$中至少包含这对点在$C$中的那么多点。对于$z \in Z$，集合$C$在$B$中没有这对点，而$C^u$包含点$z$。所以$\sigma(C^u \cap B) \ge \sigma(C \cap B) + \sigma(Z) > M$。但由第1和第2部分可知$C^u \in \mathcal{C}$，矛盾。

*集合$C$包含$B$。* 由于$0 < \sigma(B) < 1$，我们有$-1 < s < 1$。集合$\{ \langle \xi, e \rangle > s \} \setminus C$在球面上是开集，其测度为$0$，因此它是空集。$B$是$\{ \langle \xi, e \rangle > s \}$的闭包，而$C$是闭集，所以$B \subseteq C$。

5. 对于闭集$A$，第4部分给出对所有$t \ge 0$都有$\sigma(B_{\le t}) \le \sigma(C_{\le t}) \le \sigma(A_{\le t})$。现在设$A$是 Borel 集。测度$\sigma$在紧致球面上是有限的，所以是内正则的（@thm:rmk-regular，@prop:rmk-inner-finite）。因此存在闭集$A_k \subseteq A$满足$\sigma(A_k) > 0$和$\sigma(A_k) \to \sigma(A)$。设$B_k = \{ \langle \xi, e \rangle \ge s_k \}$的测度为$\sigma(A_k)$。测度$\{ \langle \xi, e \rangle \ge s' \}$关于$s' \in [-1, 1]$连续且严格递减。所以$s_k \ge s$且$s_k \to s$。

设$x \in B_t$。存在$y \in B$满足$\lvert x - y \rvert < t$。由于$B$是$\{ \langle \xi, e \rangle > s \}$的闭包，我们可以在这个开集中取$y$。所以当$k$较大时，有$y \in B_k$和$\lvert x - y \rvert \le t - \frac1k$。这意味着$B_t$中的每个点对所有较大的$k$都在$(B_k)_{\le t - 1/k}$中。由控制收敛定理
$$ \sigma(B_t) \le \liminf_{k \to \infty} \sigma\big( (B_k)_{\le t - 1/k} \big) \le \liminf_{k \to \infty} \sigma\big( (A_k)_{\le t - 1/k} \big) \le \sigma(A_t) . $$
:::

::: solution exr:cms-least-dimension
1. 我们对$m = 100, 120, \ldots, 220$每个$m$做了$50$次投影，共运行`Keeps`次。份额依次是$0$、$0.02$、$0.22$、$0.62$、$0.96$、$1$和$1$。它们不独立，因为一次投影对每个$m$都使用同一组基向量。对一半而言，最小的$m$接近$160$，而对几乎所有的投影它都接近$180$。这些点和投影是随机的，所以再运行一次，结果可能移动一步。
2. 这个界是$24 \cdot 25 \cdot \log 100 = 2{,}763$。它比实际大了十倍以上。它甚至高于$n$，所以在这里给不出更小的维数。这个界必须对所有由$100$个点组成的集合成立，且以概率$0.99$成立，而并集界和单个向量的界都会有所损失。
3. 有$4{,}950$个距离和两个符号，因此取$9{,}900$个误差的最大值。由@prop:sgv-maximum，这个最大值的均值至多为其标准差的$\sqrt{2 \log 9{,}900} = 4.29$倍。方程$\frac15 = 4.29 \sqrt{(1 - m/n)/(2m)}$在$n = 1{,}000$下的解为$m = 187$。这高于第1部分中的$160$，因为$4.29$只是均值的上界。在@sec:cms-computing的表中，取$10{,}000$个变量，代入均值$3.86$，解为$157$。两者都是预测而非证明，因为误差只是近似服从高斯分布。
:::

::: solution exr:cms-lean-direction
两边均非负，所以只需比较平方。由$a = \lvert x \rvert$、$b = \lvert y \rvert$和$q = \langle x, y \rangle/(ab) \le 1$，平方差为$(a - b)^2 + 2(ab - 1)(1 - q) \ge 0$。

```lean
open scoped RealInnerProductSpace

example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E] {x y : E}
    (hx : 1 ≤ ‖x‖) (hy : 1 ≤ ‖y‖) :
    ‖‖x‖⁻¹ • x - ‖y‖⁻¹ • y‖ ≤ ‖x - y‖ := by
  have ha : 0 < ‖x‖ := by linarith
  have hb : 0 < ‖y‖ := by linarith
  have h1 : ‖‖x‖⁻¹ • x‖ = 1 := by
    rw [norm_smul, norm_inv, norm_norm, inv_mul_cancel₀ ha.ne']
  have h2 : ‖‖y‖⁻¹ • y‖ = 1 := by
    rw [norm_smul, norm_inv, norm_norm, inv_mul_cancel₀ hb.ne']
  have hp : ⟪x, y⟫ ≤ ‖x‖ * ‖y‖ := real_inner_le_norm x y
  have hq : ‖x‖⁻¹ * (‖y‖⁻¹ * ⟪x, y⟫) = ⟪x, y⟫ / (‖x‖ * ‖y‖) := by
    field_simp
  have hab : 1 ≤ ‖x‖ * ‖y‖ := one_le_mul_of_one_le_of_one_le hx hy
  have hr : ⟪x, y⟫ / (‖x‖ * ‖y‖) ≤ 1 := (div_le_one (by positivity)).2 hp
  have hs : ⟪x, y⟫ / (‖x‖ * ‖y‖) * (‖x‖ * ‖y‖) = ⟪x, y⟫ :=
    div_mul_cancel₀ _ (by positivity)
  refine le_of_sq_le_sq ?_ (norm_nonneg _)
  rw [norm_sub_sq_real, norm_sub_sq_real, h1, h2, real_inner_smul_left,
    real_inner_smul_right, hq]
  nlinarith [sq_nonneg (‖x‖ - ‖y‖), mul_nonneg (sub_nonneg.2 hab) (sub_nonneg.2 hr)]
```
:::

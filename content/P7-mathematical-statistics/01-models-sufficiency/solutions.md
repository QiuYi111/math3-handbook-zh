---
title: 答案与解法
---

## 自我检测

::: answer chk:smod-opening
1. 用两个盒子的@eq:smod-given-sum，概率是$\frac{6!}{4! \, 2!} \, 2^{-6} = \frac{15}{64}$。
2. 最大值是$1$，对应配对$(1, 0)$、$(0, 1)$和$(1, 1)$，概率分别为$p(1 - p)$、$p(1 - p)$和$p^2$。已知是$1$时，配对$(1, 1)$的概率为$\frac{p^2}{2p(1 - p) + p^2} = \frac{p}{2 - p}$。这取决于$p$，因此没有人可以在没有$p$的情况下抽取配对。
3. 前五个计数的总和与后五个计数的总和。已知这两个总和，每半部分的粒子会以相等的概率落入其对应的五个时间段内。
:::

::: answer chk:smod-models
1. 取 $\theta_j = j$。若 $N$对每一个均匀分布于 $(0, j)$上的分布均为零，则 $N \cap (0, \infty)$具有勒贝格测度 $0$，因此 $N$对模型中的每一个分布均为零。单个值 $\theta_1$不足以说明问题：区间 $(\theta_1, \theta_1 + 1)$对 $P_{\theta_1}$为零，而对 $P_{\theta_1 + 1}$则非零。
2. 第一个家族不被支配。它在每个实数点处取单位质量，因此支配测度在每一点都为正，而@ex:smod-not-dominated中的论点排除了这种情况。第二个家族被计数测度所支配。
3. 第一步中，用$\mu$替换一个有限测度。然后得到$\mu(S_C) \le \mu(\mathcal{X}) < \infty$，因此上确界$s$是有限的，而$s - s = 0$在@eq:smod-largest中是有意义的。
:::

::: answer chk:smod-sufficiency
1. 取$T(x) = (t_1, t_2) = \big( \sum_i x_i, \sum_i x_i^2 \big)$、$h = 1$和$g_{m, \sigma}(t_1, t_2) = (2\pi\sigma^2)^{-n/2} \exp\big( \frac{m t_1}{\sigma^2} - \frac{t_2}{2\sigma^2} - \frac{n m^2}{2\sigma^2} \big)$。
2. 是的，核函数$\kappa(t, \cdot)$是在$t$处的单位质量。该命题几乎必然给出$X' = X$，因此新样本与旧样本相同。
3. 设 $T = t_0$。核 $\kappa(t_0, \cdot) = N(0, 1)$满足 @eq:smod-sufficient。相对于 $P^* = N(0, 1)$的密度为 $1$，它是 $T$的函数。相对于勒贝格测度的密度不是常数。在 @eq:smod-factorization中，该因子为 $h$。
:::

::: answer chk:smod-minimal
1. 和由 @eq:smod-poisson-joint 和 @thm:smod-factorization 所保证。所有分布具有相同的零集，且由 $p_2(x)/p_1(x) = e^{-10} \, 2^s$ 和 @eq:smod-poisson-joint 可得。因此 $s = 10/\ln 2 + \log_2 (p_2/p_1)$ 是一个比值的函数，且 @cor:smod-ratio-test 成立。
2. $S$是数对的第一个分量，因此它是数对的函数。数对不是$S$的函数：两个总和为$36$的样本可能具有不同的第一个分量，且两者都有正的概率。
3. 第一行。没有主导测度，因此@lem:smod-halmos-savage无法给出$P^*$，且不存在密度$f_\theta$。
:::

::: answer chk:smod-exponential
1. $A''(\eta) = n \frac{e^\eta}{(1 + e^\eta)^2} = n p (1 - p)$.
2. 指数是$(\eta_1 + 2\eta_2) x$，其中$h$是$N(0, 1)$的密度。它不是满秩的，因为$\langle (2, -1), T \rangle = 2x - 2x = 0$是常数。映射$\eta \mapsto P_\eta$不是一一对应的：所有满足$\eta_1 + 2\eta_2 = \theta$的$\eta$都给出分布$N(\theta, 1)$。
3. 在$\Xi$的边界上的某一点，$T$的均值可能是无穷大。例如，取$h(x) = \frac{1}{1 + x^2}$是定义在$(0, \infty)$上的分布，以$T(x) = x$和勒贝格测度为参照。这里$\Xi = (-\infty, 0]$，且$\int_0^\infty \frac{x}{1 + x^2} dx = \infty$。
:::

::: answer chk:smod-completeness
1. $X$不是完备的，因为$E_\theta X = 0$对所有$\theta$和$X$都不等于$0$。统计量$\lvert X \rvert$是完备的：设$\varphi(0)(1 - 2\theta) + 2\theta \varphi(1) = 0$对所有$\theta$在$(0, \frac12)$中成立。左边是$\theta$的多项式，因此$\varphi(0) = 0$，进而得到$\varphi(1) = 0$。
2. $U$是充分的，因此$a$不依赖于$\theta$，而$a(U)$是一个统计量。$T$是充分的，因此$b$不依赖于$\theta$。只有在此时，$b - J$才成为单一函数，从而适用完备性。
3. $c_1 = -W_1 = -3$，并且$2 c_2 = -(W_1 c_1 + W_2) = 9 - 5 = 4$，所以$P(z) = 1 - 3z + 2z^2 = (1 - z)(1 - 2z)$。零点是$1$和$\frac12$，所以$x_1 = 1$和$x_2 = 2$。
:::

::: answer chk:smod-basu
1. 最大值是充分的，因为密度$\theta^{-n} \mathbf{1}\{x_{(n)} < \theta\}$在$(0, \infty)^n$上是它的函数。它是完备的。如果所有值都乘以$\theta$，商$X_{(1)}/X_{(n)}$不变，因此对所有$\theta$其分布相同。Basu 定理给出独立性。
2. 在单个分布下，除去零测集，答案是“否”。这样的统计量$V$与自身独立，因此$P_\theta(V \in D) = P_\theta(V \in D)^2$对每个博雷尔集$D$成立。这些概率只能是$0$或$1$。因此$V$的分布函数只取$0$和$1$，且$V$在$P_\theta$下几乎必然为常数。该常数可以依赖$\theta$：对$(j, j + 1)$上以整数$j$为参数的均匀分布，取$V = \lfloor X \rfloor$。
3. 已知$R = 0.5$的差值$M - \theta$在$(-0.25, 0.25)$上服从均匀分布。份额为$0.225/0.25$，即$90$%。
:::

::: answer chk:smod-conditional
1. 条件概率服从二项分布，有$6$次试验，每次成功的概率为$\frac{e^\theta}{1 + e^\theta} = \frac23$。因此，出现$6$的概率是$\big( \frac23 \big)^6 = \frac{64}{729} = 0.088$。
2. 概率$p$和$p'$变为$1 - p$和$1 - p'$。两个概率都变为它们的倒数，所以$\psi$变为$1/\psi$。
3. 测度$\mu$可以是无穷的，如同勒贝格测度一样，甚至集合$\{T \in C\}$也可以具有无穷测度。此时在$\mu$下不存在条件分布。一个模型的规律是概率，因此@thm:cexp-regular-exists适用。
:::

::: answer chk:smod-computing
1. 这里$T(x) = x$和$K = [0, \infty)$。估计存在当且仅当平均值$\bar x$为正。这一点几乎必然成立。
2. $\ell(\eta) = 2\eta - e^\eta$，所以$\ell'(0) = 1$，$A''(0) = 1$和$d = 1$。新值是$\ell(1) = 2 - e = -0.718$，大于$\ell(0) = -1$，也大于程序的界限$-1 + \frac14 = -0.75$。因此这一步没有减半。它越过了解：$\lambda = e$大于$\bar t = 2$。
3. 观测集合是这些$B + 1$集合中的一个，其$D$至少与它本身一样大。当取值为$0$时，对每个$\alpha > 0$，$p$值至多为$\alpha$的概率为正；而当$\alpha < \frac{1}{B + 1}$时，这个概率可能大于$\alpha$。
:::

## 练习题

::: solution exr:smod-uniform-likelihood
在$(0, \infty)^n$上，密度为$p_\theta(x) = \theta^{-n} \mathbf{1}\{x_{(n)} < \theta\}$。它是$\theta$和$T(x) = x_{(n)}$的函数，所以由@thm:smod-factorization，当$h(x) = \mathbf{1}\{x_{(1)} > 0\}$时取得最大值。对于样本$0.5$，$2$，$1.2$，当$\theta \le 2$时似然函数为$0$，当$\theta > 2$时为$\theta^{-3}$。图像在$\theta = 2$处从$0$跃升到$\frac18$，然后下降。
:::

::: solution exr:smod-beta
密度在$\frac{\Gamma(a + b)}{\Gamma(a) \Gamma(b)} x^{a - 1} (1 - x)^{b - 1}$上为$(0, 1)$。取$\eta = (a, b)$、$T(x) = (\ln x, \ln(1 - x))$和$h(x) = \frac{1}{x(1 - x)}$关于$(0, 1)$上的勒贝格测度。然后
$$ A(\eta) = \ln \Gamma(\eta_1) + \ln \Gamma(\eta_2) - \ln \Gamma(\eta_1 + \eta_2) . $$
$x^{\eta_1 - 1} (1 - x)^{\eta_2 - 1}$的积分在两个数都为正时是有限的，因此$\Xi = (0, \infty)^2$。由@eq:smod-cumulants
$$ E \ln X = \partial_1 A(a, b) = \frac{\Gamma'(a)}{\Gamma(a)} - \frac{\Gamma'(a + b)}{\Gamma(a + b)} . $$
:::

::: solution exr:smod-exponential-split
映射$(x_1, x_2) \mapsto (x_1, x_1 + x_2)$的行列式为$1$。因此$(X_1, S)$在$0 < x_1 < s$上的密度为$b^2 e^{-bs}$，在$0$其他地方为零。$S$的密度是$x_1$上的积分，即$b^2 s e^{-bs}$。商在$(0, s)$上为$\frac1s$，是均匀密度。它不包含$b$。要得到一个新的配对，从$(0, 1)$上的均匀分布中抽取$U$，并取$(sU, s(1 - U))$。
:::

::: solution exr:smod-geometric
我们有 $p (1 - p)^x = e^{x \ln(1 - p) + \ln p}$。所以关于计数测度，有 $\eta = \ln(1 - p)$、$\Xi = (-\infty, 0)$、$h = 1$，以及 $A(\eta) = -\ln p = -\ln(1 - e^\eta)$。然后
$$ E X = A'(\eta) = \frac{e^\eta}{1 - e^\eta} = \frac{1 - p}{p} , \qquad \operatorname{Var} X = A''(\eta) = \frac{e^\eta}{(1 - e^\eta)^2} = \frac{1 - p}{p^2} . $$
:::

::: solution exr:smod-one-to-one
1. 设$\kappa$为$T$的核，设$V = f(T)$，设$D$为$f$的像，固定一个值$t_0$。将$\kappa'(v, B) = \kappa(f^{-1}(v), B)$定义为$v \in D$，将$\kappa'(v, B) = \kappa(t_0, B)$定义为$v \notin D$。这是一个概率核，因为$D$和$f^{-1}$是可测的。事件$V \in C$就是事件$T \in f^{-1}(C)$。所以
$$ P_\theta(X \in B, \, V \in C) = \int_{f^{-1}(C)} \kappa(t, B) \, P_\theta^T(dt) = \int_{f^{-1}(C)} \kappa'(f(t), B) \, P_\theta^T(dt) = \int_C \kappa'(v, B) \, P_\theta^V(dv) . $$
核$\kappa'$与$\theta$无关，因此$V$是充分的。
2. 设$T = t_0$为常数。若$T$是充分的，则把整个空间作为$C$代入@eq:smod-sufficient，可得$P_\theta(X \in B) = \kappa(t_0, B)$对所有$\theta$成立，因此所有分布相同。若所有分布都等于$P$，则$\kappa(t_0, \cdot) = P$是对所有$\theta$都适用的核。
:::

::: solution exr:smod-three-normals
和$s = \sum_i x_i$是充分的，因为$p_\theta(x) = e^{\theta s - n\theta^2/2} \, p_0(x)$。这三个分布有相同的零测集，且$p_1(x)/p_0(x) = e^{s - n/2}$。因此$s$是这个比值的函数，由@cor:smod-ratio-test可知它是最小充分的。

它不是完备的。设$\varphi = c_1 \mathbf{1}_{[0, 1)} + c_2 \mathbf{1}_{[1, 2)} + c_3 \mathbf{1}_{[2, 3)} + c_4 \mathbf{1}_{[3, 4)}$。对$\theta = 0, 1, 2$的条件$E_\theta \varphi(S) = 0$是关于四个数的三个线性方程。因此存在一个不为$0$的解。这个$\varphi$是有界的，而$\varphi(S)$几乎必然不为$0$。所以这个和甚至不是有界完备的。
:::

::: solution exr:smod-uniform-max
当$0 < t < \theta$时，我们有$P_\theta(X_{(n)} \le t) = (t/\theta)^n$，因此最大值在$(0, \theta)$上的密度为$n t^{n - 1} \theta^{-n}$。设$E_\theta \varphi(X_{(n)}) = 0$对所有$\theta > 0$成立。则
$$ \int_0^\theta \varphi^+(t) \, t^{n - 1} dt = \int_0^\theta \varphi^-(t) \, t^{n - 1} dt < \infty \qquad \text{for all } \theta > 0 . $$
所以，测度$\nu_\pm(dt) = \varphi^\pm(t) \, t^{n - 1} dt$在$(0, \infty)$上对每个区间$(0, \theta]$一致，且取有限值。这些区间对交封闭，并生成Borel集，因此$\nu_+ = \nu_-$。其中一个测度在$\{\varphi > 0\}$上为$0$，另一个测度在其补集上为$0$，所以两者都是$0$。因此$\varphi = 0$在$(0, \infty)$上几乎处处成立，且对每个$\theta$，$\varphi(X_{(n)}) = 0$几乎必然成立。
:::

::: solution exr:smod-shifted
固定 $b$，仅让 $a$变化。样本的密度是
$$ e^{nba} \, \mathbf{1}\{x_{(1)} > a\} \cdot b^n e^{-b \sum_i x_i} , $$
所以$X_{(1)}$对这个模型是充分的，由@thm:smod-factorization可知。对于$t > a$，我们有$P(X_{(1)} > t) = e^{-nb(t - a)}$，因此$X_{(1)}$在$(a, \infty)$上的密度为$nb \, e^{-nb(t - a)}$。

*它是完备的。* 设$E_a \varphi(X_{(1)}) = 0$对所有$a$成立。则测度$\varphi^\pm(t) \, e^{-nbt} dt$在每条半直线$(a, \infty)$上一致，且取有限值。因此它们在所有区间$(a, a']$上一致，进而在所有Borel集上一致，并且与上一个解中一样，$\varphi = 0$几乎处处成立。

*第二个统计量是辅助统计量。* 如果从所有数值中减去$a$，和$\sum_i (X_i - X_{(1)})$不变。因此，对每个$a$，它具有与$a = 0$相同的分布。由@thm:smod-basu可知，对每个$a$和固定的$b$，这两个统计量相互独立。由于$b$是任意的，它们在模型的每种分布下都相互独立。
:::

::: solution exr:smod-bounded-only
设$E_\theta \varphi(X) = 0$对所有$\theta$∈$(0, 1)$成立。这表示
$$ \sum_{x = 0}^\infty \varphi(x) \, \theta^x = -\varphi(-1) \, \frac{\theta}{(1 - \theta)^2} = -\varphi(-1) \sum_{x = 0}^\infty x \, \theta^x . $$
两个在$(0, 1)$上相同的幂级数具有相同的系数，因此$\varphi(x) = -x \, \varphi(-1)$对$x \ge 0$成立。若$\varphi$有界，则$\varphi(-1) = 0$且$\varphi = 0$。所以$X$是有界完备的。对于$\varphi(-1) = -1$，我们得到$\varphi(x) = x$对所有值成立。因此$E_\theta X = 0$对所有$\theta$成立，$\lvert X \rvert$的均值是有限的，且$X$不是$0$。因此$X$不是完备的。
:::

::: solution exr:smod-space-shapes
我们考察$\int e^{\eta x} h(x) \, dx$在$\infty$附近和在$-\infty$附近。

- 对于$h(x) = \frac{e^{-\lvert x \rvert}}{1 + x^2}$，当$x > 0$时，被积函数是$\frac{e^{(\eta - 1) x}}{1 + x^2}$，它恰好当$\eta \le 1$时可积。同样，在$x < 0$的部分需要$\eta \ge -1$。所以$\Xi = [-1, 1]$。
- 令$h(x) = \frac{e^{-x}}{1 + x^2}$对于$x \ge 0$，且$h(x) = e^x$对于$x < 0$。第一部分需要$\eta \le 1$。第二部分是$\int_{-\infty}^0 e^{(\eta + 1) x} dx$，其有限性恰好当$\eta > -1$成立。因此$\Xi = (-1, 1]$。
- 对于$h(x) = \frac{1}{1 + x^2}$，当$\eta = 0$时，积分是$\pi$。对于$\eta > 0$，当$x \to \infty$时被积函数趋于$\infty$；而当$\eta < 0$时，它在$x \to -\infty$处趋于该值。所以$\Xi = \{0\}$。
:::

::: solution exr:smod-double-exponential
有序样本由@ex:smod-ordered可知是充分的。所有分布都有正密度，因此它们有相同的零测集。设$\theta_1, \theta_2, \ldots$为有理数的一个列表。对有理数$\theta$，比值$p_\theta(x)/p_0(x)$是序列@cor:smod-ratio-test中两项之商，且等于$e^{-D(\theta)}$，其中
$$ D(\theta) = \sum_i \lvert x_i - \theta \rvert - \sum_i \lvert x_i \rvert . $$
因此，在一个零测集之外，该序列对每个有理数$\theta$确定了$D(\theta)$。函数$D$是分段线性的，在$\theta$的右侧，其斜率等于$x_i \le \theta$的个数减去$x_i > \theta$的个数。设$r(\theta)$为$x_i \le \theta$的个数。对于有理数$\theta$，
$$ 2 r(\theta) - n = \lim_{m \to \infty} m \Big( D\big( \theta + \tfrac1m \big) - D(\theta) \Big) , $$
它是该序列的可测函数。对于$1 \le j \le n$，值$x_{(j)}$是所有满足$r(\theta) \ge j$的有理数$\theta$的下确界。可数集上的下确界是可测的：$x_{(j)} < c$成立当且仅当存在有理数$\theta < c$，使$r(\theta) \ge j$成立。因此，有序样本是该序列的可测函数，而@cor:smod-ratio-test表明它是最小充分的。
:::

::: solution exr:smod-subfamily
恒等统计量$T(x) = x$对每个模型都是充分的，对应的核是位于$t$处的单位质量。对于$\{P_1, P_2\}$，两个分布有相同的零测集，比值$P_1(x)/P_2(x)$在$0$处为$\frac32$，在$1$处为$\frac34$。集合$\{2, 3\}$对这个模型是零测集。因此，在一个零测集之外，$x$是比值的函数，并且由@cor:smod-ratio-test可知，$T$是$\{P_1, P_2\}$的最小充分统计量。

现在取三个分布和$S(x) = \min(x, 2)$。它是充分的：核是位于$0$和$1$处的单位质量，对于$t = 2$，它给$2$和$3$各$\frac12$的概率。但$T$在零测集之外不是$S$的函数，因为$2$和$3$在$P_3$和$S(2) = S(3)$下都有正概率。所以$T$不是最小的。在@thm:smod-minimal-ratio的第2部分中，子族必须具有整个模型的零测集。这里$\{2, 3\}$对$P_1$和$P_2$是零测集，对$P_3$则不是。

统计量$S$是最小充分的。序列$P_1, P_2, P_3, P_3, \ldots$给出$P^* = \frac12 P_1 + \frac14 P_2 + \frac14 P_3$。密度$\frac{dP_1}{dP^*}$在$0$处为$\frac32$，在$1$处为$\frac65$，在$2$和$3$处为$0$。这是三个不同的数，所以$S$是该密度的函数，且适用@cor:smod-ratio-test。
:::

::: solution exr:smod-koopman
1. 设$g$是中心为$c$的开圆盘上的连续实值函数，取以$c$为中心、半径为$r > 0$的圆，该圆位于圆盘内。设$f(t) = g(c + r(\cos t, \sin t))$和$k(t) = f(t) - f(t + \pi)$。则$k(\pi) = f(\pi) - f(2\pi) = -k(0)$。因此，连续函数$k$在$[0, \pi]$内有一个零点$t$。函数$g$在圆上两个相对的点处取相同的值，所以它不是单射。
2. 假设说明，对每个$P$，$\sum_i q_P(x_i)$是$T(x)$的函数，因为它是比值的对数。假设对某些$P$、$R$、$x$和$y$，$q_P'(x) \, q_R'(y) \ne q_P'(y) \, q_R'(x)$成立。固定$c \in I$，令$x_3 = \cdots = x_n = c$。考虑映射
$$ \Phi(u, v) = \big( q_P(u) + q_P(v), \ q_R(u) + q_R(v) \big) \qquad (u, v \in I) . $$
它有连续的偏导数。其导数在$(x, y)$处的行列式为$q_P'(x) \, q_R'(y) - q_P'(y) \, q_R'(x) \ne 0$。由@thm:inverse-function可知，$\Phi$在$(x, y)$附近的开圆盘上是单射。但$\Phi(u, v)$是$T(u, v, c, \ldots, c)$的函数，因为求和中的其他项是常数。因此，连续实值函数$(u, v) \mapsto T(u, v, c, \ldots, c)$在这个圆盘上是单射。这与第1部分矛盾。
3. 若对所有$P$都有$q_P' = 0$在$I$上成立，则每个比值$p_P/p_{P_0}$都是常数。该常数为$1$，因为两种密度的积分都是$1$，所以$\mathcal{P}$是单一分布，命题成立。否则，取$R \in \mathcal{P}$和$y \in I$，使$q_R'(y) \ne 0$成立。由第2部分可知，对所有$x \in I$都有$q_P'(x) = a(P) \, q_R'(x)$，其中$a(P) = q_P'(y)/q_R'(y)$。在$x$上积分：存在常数$c(P)$，使得$q_P = a(P) \, q_R + c(P)$成立。因此
$$ p_P(x) = \exp\big( a(P) \, q_R(x) + c(P) \big) \, p_{P_0}(x) . $$
这是一个指数族，其统计量为$q_R$，函数为$h = p_{P_0}$，自然参数为$a(P)$。
:::

::: solution exr:smod-fit-compute
十个计数的平均值是$3.6$，平方和为$150$，因此方差是$\frac{150 - 10 \cdot 3.6^2}{9} = 2.27$。对于泊松分布，方差等于平均值，所以接近$3.6$的数值是常见的，而$2.27$并不大。所有数据组的总和相同。因此，较大的方差等同于较大的平方和，程序可以比较整数。经过$100{,}000$个新数据组后，$p$值约为$0.81$：大约五分之四的新数据组具有至少$2.27$的方差。数据没有反对恒定速率的证据。模拟的标准误差约为$\sqrt{0.81 \cdot 0.19 / 100{,}000} = 0.0012$，因此更换种子会使结果在第三位小数变化几个单位。精确值为$0.8072$。
:::

::: solution exr:smod-lean
条件$f(T(y)) = f(T(x))$等同于$T(y) = T(x)$。因此核$\kappa'(v, x) = \kappa(T(x), x)$有效，并且不需要$v$的值。

```lean
example {Θ X 𝒯 𝒱 : Type*} [Fintype X] [DecidableEq 𝒯] [DecidableEq 𝒱]
    (P : Θ → X → ℝ) (T : X → 𝒯) (f : 𝒯 → 𝒱) (hf : Function.Injective f)
    (h : ∃ κ : 𝒯 → X → ℝ, ∀ θ x,
      P θ x = (∑ y with T y = T x, P θ y) * κ (T x) x) :
    ∃ κ : 𝒱 → X → ℝ, ∀ θ x,
      P θ x = (∑ y with f (T y) = f (T x), P θ y) * κ (f (T x)) x := by
  obtain ⟨κ, hκ⟩ := h
  refine ⟨fun _ x => κ (T x) x, fun θ x => ?_⟩
  simp only [hf.eq_iff]
  exact hκ θ x
```
:::

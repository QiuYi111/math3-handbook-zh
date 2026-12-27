---
title: 答案与解法
---

## 自我检测

::: answer chk:wconv-histograms
1. 是的。正态分布函数$\Phi$在$0$处连续，所以$\mathbb{P}(X_n \le 0) \to \Phi(0) = \frac12$。另外$\mathbb{P}(X_n < 0) = \mathbb{P}(X_n \le 0) - \mathbb{P}(X_n = 0)$，而$0$处的原子质量为二项分布中心项的概率，约为$0.7979/\sqrt{n}$。因此$\mathbb{P}(X_n < 0) \to \frac12$也成立。
2. $\mu_n \Rightarrow \delta_0$，因为$\int f \, d\mu_n$是$f$在$[0, 1/n]$上的平均值，且当$f$连续时趋于$f(0)$。这里对每个$n$都有$\mu_n(\{0\}) = 0$，而$\delta_0(\{0\}) = 1$。
3. 收敛$F_n(x_i) \to F(x_i)$只知道在$D$中的点成立。在$F$的不连续点处它可能失效，如$\delta_{1/n}$在$0$处所示。
:::

::: answer chk:wconv-portmanteau
1. $F = \{0\}$。每个$\mu_s$有密度，所以$\mu_s(\{0\}) = 0$，而$\delta_0(\{0\}) = 1$。
2. 泊松分布给每个整数$k \ge 0$赋予正质量，其他地方为零。因此$(a, b]$是连续集当且仅当$a$和$b$都不是整数$k \ge 0$。
3. 函数$f_k$由@eq:wconv-fk给出，它只对闭集$F$递减到$\mathbf{1}_F$。对于$\overline{F} \setminus F$中的点$x$，对每个$k$都有$d(x, F) = 0$和$f_k(x) = 1$，所以极限为$\mathbf{1}_{\overline{F}}$。
:::

::: answer chk:wconv-mapping
1. 是的。函数$h(x) = 1/x$除$D_h = \{0\}$外连续（在$0$处的取值可以任意），所以$\mathbb{P}(Z = 0) = 0$。因此$1/X_n \Rightarrow 1/Z$。
2. 不对。函数$\lfloor x \rfloor$在整数处不连续，而$X$把全部质量放在$0$和$1$上。结论可能失效：取$X_n = X - 1/n$，则对每个$n$都有$\lfloor X_n \rfloor = X - 1$，它不依分布收敛到$\lfloor X \rfloor = X$。
3. 函数$h(x) = \max(x, 0)$在$\mathbb{R}$上连续，因此@thm:wconv-mapping适用于$D_h = \emptyset$。
:::

::: answer chk:wconv-helly
1. $F_n(x) = (x + n)/(2n)$，对$|x| \le n$成立，所以对每个$x$都有$F_n(x) \to \frac12$，并且$G = \frac12$。于是$G(\infty) - G(-\infty) = 0$：全部质量逃逸，一半逃向一侧，一半逃向另一侧。
2. 沿偶数$n$，有$\mu_n = \delta_n$，且对每个$x$都有$F_n(x) \to 0$。沿奇数$n$，有$\mu_n = \delta_{-n}$，且$F_n(x) \to 1$。两个极限都是亏损的，全部质量分别逃向右侧和左侧。
3. 在第3步中，对于下界：存在一个点$y < x$，满足$G(y) > G(x) - \varepsilon$，因为$G$在$x$处从左连续。上界仅使用右连续性，而右连续性处处成立。
:::

::: answer chk:wconv-prokhorov
1. 对$\lambda \le 5$是：由 Markov 不等式，对均值为$\lambda$的泊松变量$N$有$\mathbb{P}(N > a) \le \lambda / a \le 5/a$。对所有$\lambda$则不是：由切比雪夫不等式，对$\lambda > a$，有$\mathbb{P}(N \le a) \le \mathbb{P}(|N - \lambda| \ge \lambda - a) \le \lambda / (\lambda - a)^2$，当$\lambda \to \infty$时趋于$0$。因此不存在一个区间$[-a, a]$能容纳所有概率测度的大部分质量。
2. 由切比雪夫不等式，$\mathbb{P}(|X_n| > a) \le \mathbb{E}[X_n^2]/a^2 \le C/a^2$，其中$C = \sup_n \mathbb{E}[X_n^2]$，且当$a \to \infty$时它趋于$0$，该收敛对$n$一致。
3. 端口定理的闭集形式应用于紧空间$Q$，因此集合$\iota(F \cap K_m)$在$Q$中必须是闭集。紧集的像仍是紧集，故为闭集。像$\iota(F \cap S_0)$仅在$\iota(S_0)$中是闭集，而在$Q$中未必是闭集。
:::

::: answer chk:wconv-skorokhod
1. $F_n^{-1}(u) = 1/n$，且对每个$u \in (0, 1)$都有$F^{-1}(u) = 0$。所以$X_n$是常数$1/n$，$X$是常数$0$，且处处有$X_n \to X$。
2. $F_n^{-1}(u) = \lceil nu \rceil / n$，即满足$k/n \ge u$的最小点$k/n$。所以对每个$u$都有$0 \le F_n^{-1}(u) - u < 1/n$。
3. 不能。设$X_n = n$以概率$1/n$取值，否则取$X_n = 0$，如@ex:wconv-mean-abs中那样。则对每个$n$有$\mathbb{E}|X_n| = 1$，且$X_n \Rightarrow 0$，但$\mathbb{E}[X_n] = 1$不趋于$0$。一阶矩有界推不出一致可积。
:::

::: answer chk:wconv-slutsky
1. $X_n Y_n + Y_n \Rightarrow Z + 1$是正态分布律$N(1, 1)$，由@thm:wconv-slutsky和$Y_n \to 1$得出。
2. 柯尔莫哥洛夫距离为$1$，在每个$x \in [0, 0.3)$处取到。莱维距离为$0.3$，由@def:wconv-levy-distance之后的计算得到。
3. $\delta_c$的分布集中在一点上。由@thm:pexp-modes第6部分可知，依分布收敛于常数意味着依概率收敛。利用@thm:wconv-portmanteau中的式(4)：$\liminf_n \mathbb{P}(|Y_n - c| < \varepsilon) \ge \delta_c((c - \varepsilon, c + \varepsilon)) = 1$。
:::

## 练习题

::: solution exr:wconv-uniform-grid
1. 令$F_n(x) = \lfloor nx \rfloor / n$对$0 \le x \le 1$成立，并令$F_n(x) = 0$对$x < 0$成立、$F_n(x) = 1$对$x > 1$成立。由于$nx - 1 < \lfloor nx \rfloor \le nx$，我们得到$x - 1/n < F_n(x) \le x$。
2. $U$的分布函数是连续的，且对每个$x$有$F_n(x) \to F(x)$，因此由@prop:wconv-cdf得$X_n \Rightarrow U$。但$\mathbb{P}(X_n \in \mathbb{Q}) = 1$且$\mathbb{P}(U \in \mathbb{Q}) = 0$。这并不矛盾：$\mathbb{Q}$的闭包是$\mathbb{R}$，其内部为空，所以$\partial \mathbb{Q} = \mathbb{R}$具有质量$1$，而$\mathbb{Q}$不是均匀分布的连续集。
:::

::: solution exr:wconv-dirac
设$\delta_{x_n} \Rightarrow \delta_x$，且设$\varepsilon > 0$。函数$f(y) = \max(0, 1 - d(y, x)/\varepsilon)$有界且连续，当$d(y, x) \ge \varepsilon$时，有$f(x) = 1$和$f(y) = 0$。则$f(x_n) = \int f \, d\delta_{x_n} \to \int f \, d\delta_x = 1$。所以$f(x_n) > 0$对所有充分大的$n$成立，这意味着$d(x_n, x) < \varepsilon$。因此$x_n \to x$。
:::

::: solution exr:wconv-normal-tight
将族中的一个分布律写成$m + sZ$的分布律，其中$Z$是标准正态变量。对$a > M$，
$$ \mathbb{P}(|m + sZ| > a) \le \mathbb{P}(s |Z| > a - M) \le \mathbb{P}\big(|Z| > (a - M)/s_0\big) . $$
由于$\mathbb{P}(|Z| > 2.5758) = 0.01$，区间$[-a, a]$其中$a = M + 2.5758 \, s_0$，包含每个分布律至少$0.99$的质量。族$N(0, s^2)$（$s > 0$）不是紧的：对每个$a$，当$s \to \infty$时，$N(0, s^2)([-a, a]) = 2\Phi(a/s) - 1 \to 0$。
:::

::: solution exr:wconv-closed-open
1. 设$V$在$(0, 1)$上服从均匀分布。则$\mu_n$是$V/n$的分布律，且对$f \in C_b(\mathbb{R})$有$\mathbb{E}[f(V/n)] \to f(0)$，由控制收敛定理（@thm:mct-dominated）可得。
2. $F = \{0\}$是闭集，具有$\mu_n(F) = 0 < 1 = \delta_0(F)$。$G = (0, 1)$是开集，对每个$n$具有$\mu_n(G) = 1 > 0 = \delta_0(G)$。
3. 边界是$\{-1, 1\}$、$\{0, 1\}$、$\{0, 2\}$和$\{1/2\}$。因此$(-1, 1)$和$\{1/2\}$是$\delta_0$的连续集，而$[0, 1]$和$(0, 2)$不是。对于$(-1, 1)$和$\{1/2\}$，质量收敛到$1$和$0$。对于$[0, 1]$，它们也收敛，$1 \to 1$，尽管该集合不是连续集。对于$(0, 2)$，它们并不收敛：$\mu_n((0, 2)) = 1$和$\delta_0((0, 2)) = 0$。
:::

::: solution exr:wconv-discontinuity-set
1. 设$x \in D_h$。存在$\varepsilon > 0$和点$y_j \to x$满足$d'(h(y_j), h(x)) \ge \varepsilon$。取$k$满足$1/k \le \varepsilon$。对每个$\delta > 0$，点$y = y_j$对充分大的$j$成立，且$z = x$，这表明$x \in A_k$。反之，设$h$在$x$处连续且$k \ge 1$成立。选取$\delta$，使得当$d(y, x) < \delta$时有$d'(h(y), h(x)) < 1/(2k)$。则对以$x$为中心、半径为$\delta$的球中所有$y, z$，都有$d'(h(y), h(z)) < 1/k$，因此$x \notin A_k$。
2. 设$x \notin A_k$。存在$\delta > 0$，使得对所有满足$d(x, y) < \delta$且$d(x, z) < \delta$的$y, z$，有$d'(h(y), h(z)) < 1/k$。设$d(x', x) < \delta/2$。以$x'$为中心、半径为$\delta/2$的球位于以$x$为中心、半径为$\delta$的球内，因此$x' \notin A_k$。$A_k$的补集是开集。所以$D_h$是可数个闭集的并，是博雷尔集。该论证没有用到$h$的任何可测性。
:::

::: solution exr:wconv-shrinking-family
1. 设$Z$为标准正态变量。$N(0, 1/n)([-a, a])^c$具有质量$\mathbb{P}(|Z| > a\sqrt{n}) \le \mathbb{P}(|Z| > a)$，当$a \to \infty$在$n$上一致趋于无穷时，它趋于$0$。
2. 设$\mu_j = N(0, 1/n_j)$是该族中弱收敛于分布律$\nu$的序列。若$n_j \to \infty$，则$\nu = \delta_0$，如@ex:wconv-shrinking-normal所示。否则，某个值$m$作为$n_j$对无穷多个$j$出现，沿这些$j$分布律为$N(0, 1/m)$，因此由极限的唯一性得$\nu = N(0, 1/m)$。所以极限就是该族的分布律和$\delta_0$。分布律$\delta_0$不在该族中，因为该族的每个分布律都有密度，且$\delta_0(\{0\}) = 1$。
3. 该族是紧的，因此由@thm:wconv-prokhorov它是相对紧的。它不是闭的，因为$\delta_0$是该族分布律的极限，却不在该族中。
:::

::: solution exr:wconv-wald
1. 由弱大数定律（@thm:weak-law），$\hat p_n \to p$依概率成立。函数$g(t) = \sqrt{t(1-t)}$在$p$处连续：给定$\varepsilon > 0$，选取$\delta > 0$使得当$|t - p| < \delta$时有$|g(t) - g(p)| < \varepsilon$。则$\mathbb{P}(|g(\hat p_n) - g(p)| \ge \varepsilon) \le \mathbb{P}(|\hat p_n - p| \ge \delta) \to 0$。
2. 由@thm:de-moivre-laplace得$X_n = \sqrt{n} \, (\hat p_n - p) \Rightarrow \sqrt{p(1-p)} \, Z$。由于$Y_n = \sqrt{\hat p_n (1 - \hat p_n)} \to c = \sqrt{p(1-p)} \ne 0$依概率成立，由@thm:wconv-slutsky得$X_n / Y_n \Rightarrow \sqrt{p(1-p)} \, Z / c = Z$。商在$\{Y_n = 0\}$上的值无关紧要，因为直线$\{y = 0\}$在$(X, c)$的分布律下具有质量$0$。
3. 由中心极限定理$Y_n \Rightarrow N(0, \frac14)$。令$Y_n' = -Y_n$。由于$N(0, \frac14)$是对称的，也有$Y_n' \Rightarrow N(0, \frac14)$。但$Y_n / Y_n' = -1$在所有$Y_n \ne 0$处成立，且$\mathbb{P}(Y_n = 0) \to 0$，所以$Y_n / Y_n' \Rightarrow \delta_{-1}$。@thm:wconv-slutsky要求分母依概率收敛于常数。这里它依分布收敛于一个非点质量分布，而二元组的联合分布律不能由这两个极限确定。
:::

::: solution exr:wconv-delta-method
1. 写成$\hat\theta_n - \theta = n^{-1/2} \cdot \sqrt{n} \, (\hat\theta_n - \theta)$。由@thm:wconv-slutsky，在常数$n^{-1/2} \to 0$下，乘积依分布收敛于$0$。依分布收敛于常数就是依概率收敛（@thm:pexp-modes，第6部分）。
2. 对$t \ne \theta$和$r(\theta) = 0$设$r(t) = (g(t) - g(\theta))/(t - \theta) - g'(\theta)$。则由导数定义，$r$在$\theta$处连续。如同@exr:wconv-wald的第1部分，$r(\hat\theta_n) \to 0$依概率成立。
3. $\sqrt{n} \, (g(\hat\theta_n) - g(\theta)) = \big(g'(\theta) + r(\hat\theta_n)\big) \cdot \sqrt{n} \, (\hat\theta_n - \theta)$。第一个因子依概率收敛于$g'(\theta)$，第二个因子依分布收敛于$N(0, \sigma^2)$。由@thm:wconv-slutsky，乘积依分布收敛于$g'(\theta) \, W$，其中$W \sim N(0, \sigma^2)$，即$N(0, g'(\theta)^2 \sigma^2)$。
4. 均值为$\theta$的指数分布方差为$\theta^2$，因此由@thm:clt得$\sqrt{n} \, (\bar X_n - \theta) \Rightarrow N(0, \theta^2)$。取$g(t) = 1/t$和$g'(\theta) = -1/\theta^2$，极限为$N(0, \theta^2/\theta^4) = N(0, 1/\theta^2)$。
:::

::: solution exr:wconv-quantile-gap
这里$F_n^{-1}(u) = \lceil nu \rceil / n$和$F^{-1}(u) = u$。在每个区间$((k-1)/n, k/n]$上，间隙为$k/n - u$，积分为$\int_0^{1/n} v \, dv = 1/(2n^2)$。$n$个区间给出$\mathbb{E}|X_n - X| = 1/(2n)$。另一方面，在$[0, 1]$上为$F(x) - F_n(x) = x - \lfloor nx \rfloor / n$，在外面为$0$，同样的计算得到$\int |F_n(x) - F(x)| \, dx = 1/(2n)$。
:::

::: solution exr:wconv-wasserstein
设 $R_1 = \{(x, u) \in \mathbb{R} \times (0, 1) : G(x) < u \le F(x)\}$。根据切换规则，$u \le F(x)$当且仅当 $F^{-1}(u) \le x$，且 $G(x) < u$当且仅当 $x < G^{-1}(u)$。所以
$$ R_1 = \{(x, u) : F^{-1}(u) \le x < G^{-1}(u)\} . $$
同样地，$R_2 = \{F(x) < u \le G(x)\} = \{G^{-1}(u) \le x < F^{-1}(u)\}$。集合$R_1$和$R_2$是不相交的博雷尔集。对固定的$x$，$R_1 \cup R_2$的截面是一个长度为$|F(x) - G(x)|$的区间。对固定的$u$，它是一个长度为$|F^{-1}(u) - G^{-1}(u)|$的区间。由托内利定理（@thm:fub-tonelli），两个积分都等于$R_1 \cup R_2$的面积。均值有限使面积有限，但该恒等式在$[0, \infty]$中无论何时都成立。
:::

::: solution exr:wconv-semicontinuous
1. 加一个常数会使两边改变同样的量，因此设$f \ge 0$。由@prop:fub-tail-formula得$\int f \, d\mu_n = \int_0^\infty \mu_n(f > t) \, dt$。每个集合$\{f > t\}$都是开集，因此由@thm:wconv-portmanteau中的形式（4）得$\liminf_n \mu_n(f > t) \ge \mu(f > t)$。对$t$中的积分应用法图引理（@thm:mct-fatou），
$$ \liminf_n \int f \, d\mu_n \ge \int_0^\infty \liminf_n \mu_n(f > t) \, dt \ge \int_0^\infty \mu(f > t) \, dt = \int f \, d\mu . $$
2. 对闭集$F$，函数$-\mathbf{1}_F$是下半连续的：$\{-\mathbf{1}_F > t\}$是$S$、$S \setminus F$或$\emptyset$。它有下界，且第1部分给出$\liminf_n (-\mu_n(F)) \ge -\mu(F)$，这就是形式（3）。函数$|x|$连续且非负，因此第1部分给出$\liminf_n \mathbb{E}|X_n| \ge \mathbb{E}|X|$，即@eq:wconv-fatou。
:::

::: solution exr:wconv-helly-compact
1. 映射$x \mapsto \arctan x$，其中$\pm\infty \mapsto \pm\pi/2$，是$\bar{\mathbb{R}}$到$[-\pi/2, \pi/2]$的等距映射，因此$\bar{\mathbb{R}}$是紧度量空间。它上面的每个分布律族对$K = \bar{\mathbb{R}}$都是紧的，所以由@thm:wconv-prokhorov第1部分它是相对紧的。
2. 把$\mu_n$中$F_n$的分布律视为$\bar{\mathbb{R}}$上的分布律，在$\pm\infty$处无质量。由第1部分，一个子列在$\bar{\mathbb{R}}$上弱收敛于分布律$\nu$。令$G(x) = \nu([-\infty, x])$，其中$x \in \mathbb{R}$。它非递减且右连续，因此是缺陷分布函数。若$G$在$x$处连续，则$\nu(\{x\}) = 0$，且$[-\infty, x]$是$\nu$的连续集，其边界为$\{x\}$。由@thm:wconv-portmanteau的形式（5），$F_{n_k}(x) = \mu_{n_k}([-\infty, x]) \to G(x)$。$G$在$\mathbb{R}$上的测度为$\nu$，损失的质量为$1 - \nu(\mathbb{R}) = \nu(\{-\infty, \infty\})$。
:::

::: solution exr:wconv-prokhorov-real
设 $\mu_{n_k} \Rightarrow \mu$。固定 $m$。对于 $n_k \ge m$，$(-m, m) \subseteq [-n_k, n_k]$，因此 $\mu_{n_k}((-m, m)) \le 1 - \varepsilon$。集合 $(-m, m)$是开集，所以由 @thm:wconv-portmanteau的第(4)种形式，
$$ \mu((-m, m)) \le \liminf_k \mu_{n_k}((-m, m)) \le 1 - \varepsilon . $$
设 $m \to \infty$。则 $\mu(\mathbb{R}) \le 1 - \varepsilon < 1$，这对一个定律来说是不可能的。所以 $\mathcal{F}$是紧的。
:::

::: solution exr:wconv-levy-metric
1. @eq:wconv-levy的条件随着$\varepsilon$的增长而变弱，因此对每个$\varepsilon > L(F, G)$都成立。对称性在@def:wconv-levy-distance之后被证明。若$L(F, G) = 0$，则对每个$\varepsilon > 0$有$G(x) \le F(x + \varepsilon) + \varepsilon$，右连续性给出$G(x) \le F(x)$。由对称性得$F(x) \le G(x)$，所以$F = G$。对于三角不等式，设其对$(F, G)$满足条件$\varepsilon_1$，并对$(G, H)$满足条件$\varepsilon_2$。则
$$ H(x) \le G(x + \varepsilon_2) + \varepsilon_2 \le F(x + \varepsilon_1 + \varepsilon_2) + \varepsilon_1 + \varepsilon_2 , $$
同样地，$H(x) \ge F(x - \varepsilon_1 - \varepsilon_2) - \varepsilon_1 - \varepsilon_2$。因此，$L(F, H) \le \varepsilon_1 + \varepsilon_2$，令$\varepsilon_1 \downarrow L(F, G)$和$\varepsilon_2 \downarrow L(G, H)$得$L(F, H) \le L(F, G) + L(G, H)$。
2. $F$的连续点是稠密的，因此存在点$x_i$。由@prop:wconv-cdf，选取$N$，使得对所有$i$和所有$n \ge N$都有$|F_n(x_i) - F(x_i)| < \varepsilon$。令$n \ge N$。对于$x_{i-1} \le x \le x_i$，有$x_i < x + \varepsilon$和$x_{i-1} > x - \varepsilon$，所以
$$ F(x - \varepsilon) - \varepsilon \le F(x_{i-1}) - \varepsilon < F_n(x_{i-1}) \le F_n(x) \le F_n(x_i) < F(x_i) + \varepsilon \le F(x + \varepsilon) + \varepsilon . $$
对于$x < x_0$、$F_n(x) \le F_n(x_0) < F(x_0) + \varepsilon < 2\varepsilon$和$F(x - \varepsilon) - \varepsilon < 0$。对于$x > x_k$、$F_n(x) \ge F_n(x_k) > F(x_k) - \varepsilon > 1 - 2\varepsilon$和$F(x + \varepsilon) + \varepsilon > 1$。在所有情况下，条件@eq:wconv-levy成立且满足$2\varepsilon$，因此$L(F_n, F) \le 2\varepsilon$。
:::

::: solution exr:wconv-prokhorov-1956
Prokhorov 研究完备可分度量空间上的分布律，并引入了 @def:wconv-levy-prokhorov 度量；在这个度量下，这些分布律又构成一个完备可分度量空间。他提出的家族相对紧致的判据是 @def:wconv-tight 的条件：对每个 $\varepsilon$，存在一个紧集，使得每个分布律在紧集之外的质量都小于 $\varepsilon$。他证明了两个方向，如 @thm:wconv-prokhorov 所示。本章没有证明该度量使分布律空间完备且可分（@prop:wconv-metric 的第3部分）。随后论文把该判据应用于 $C[0, 1]$ 和 $D[0, 1]$ 空间中的随机过程，这一部分在 P4 中结合 Donsker 定理讨论。
:::

::: solution exr:wconv-skorokhod-1956
Skorokhod 指出：若完备可分度量空间上的分布律弱收敛，则存在定义在单位区间上的随机元，具有这些分布律，并且几乎必然收敛，如@thm:wconv-skorokhod所示。他的过程的路径有跳跃，例如泊松过程的路径。两条路径若分别在相近的时间 $t$ 和 $t + h$ 跳跃，则无论 $h$ 多小，在一致距离下它们的距离都等于跳跃的高度。因此，在一致距离下，看起来相似的路径可能相距很远，这个空间不可分。Skorokhod 在比较路径之前，允许对时间轴作微小变形，使两个跳跃可以匹配。由此得到以他名字命名的 $D[0, 1]$ 上的拓扑。
:::

::: solution exr:wconv-distance-compute
`examples/P3/weakconv` 中的 Go 测试 `TestDistances` 输出：

| $n$ | $10$ | $100$ | $1000$ | $10^4$ |
| --- | --- | --- | --- | --- |
| $K_n$, $p = 0.1$ | $0.23610$ | $0.08316$ | $0.02660$ | $0.00842$ |
| $L_n$, $p = 0.1$ | $0.16900$ | $0.05945$ | $0.01901$ | $0.00602$ |

在$n = 10^4$处，乘积分别取值为$\sqrt{n} \, K_n = 0.8421$和$\sqrt{n} \, L_n = 0.6020$。对于$p = 0.1$，有$\rho = pq(p^2 + q^2) = 0.0738$和$\sigma^3 = (0.09)^{3/2} = 0.027$，因此 Berry-Esseen 界为$0.4748 \cdot 2.733 / \sqrt{n} = 1.298/\sqrt{n}$。实际距离约为该界的$65\%$。

$p = 0.5$、$0.3$与$0.1$的乘积分别为$0.3989$、$0.4933$与$0.8421$。当$p$远离$\frac12$时，它们增长，因为大小约为$\phi(0)/\sqrt{npq}$的跳跃变大，分布变得更偏斜。三者在$0.0001$范围内与$\phi(0) (3 + q - p) / (6\sqrt{pq})$一致，其中$\phi(0) = 1/\sqrt{2\pi}$是标准正态密度在$0$处的值。部分$\phi(0)/(2\sqrt{pq})$是中央跳跃的一半，部分$\phi(0)(q - p)/(6\sqrt{pq})$来自偏度。比值$L_n / K_n$在所有三种情形下均接近$0.715$。
:::

::: solution exr:wconv-lean
这个陈述就是引理本身，因此一句话即可结束：

```lean
open MeasureTheory Filter Topology

example {Ω : Type*} [MeasurableSpace Ω] [TopologicalSpace Ω] [OpensMeasurableSpace Ω]
    [HasOuterApproxClosed Ω] {μ : ProbabilityMeasure Ω} {μs : ℕ → ProbabilityMeasure Ω}
    (hμ : Tendsto μs atTop (𝓝 μ)) {F : Set Ω} (hF : IsClosed F) :
    limsup (fun n ↦ (μs n : Measure Ω) F) atTop ≤ (μ : Measure Ω) F :=
  ProbabilityMeasure.limsup_measure_closed_le_of_tendsto hμ hF
```

开集形式（4）为：`ProbabilityMeasure.le_liminf_measure_open_of_tendsto hμ hG`，其中`G` 是开集，且 `hG : IsOpen G`。Mathlib 用与@thm:wconv-portmanteau相同的方式证明闭集形式：它用有界连续函数从上方逼近 $\mathbf{1}_F$，这正是类 `HasOuterApproxClosed` 所提供的内容。每个度量空间都属于这个类。
:::

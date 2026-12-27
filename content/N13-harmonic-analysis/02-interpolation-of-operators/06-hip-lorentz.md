---
title: 洛伦兹空间
---

强范数和弱范数 $L^p$ 的 $f$ 仅依赖于 $d_f$。因此，我们可以用半直线上的递减函数替代 $f$，且该函数的水平集具有相同的大小。

::: definition def:hip-rearrangement (降序重排) {lean="none: Mathlib has no rearrangement of functions"}
设$\mu$在$X$上是$\sigma$-有限且$f$可测的。函数$f$的**递减重排**是函数
$$ f^*(t) = \inf \{ \alpha \ge 0 : d_f(\alpha) \le t \} \qquad (t > 0) , $$
其中$\inf \emptyset = \infty$。
:::

在图@fig:hip-rearrangement中，函数$f$在$[0, 2]$上达到高度为$2$的峰值，在$[\frac52, \frac92]$上达到高度为$1$的峰值。因此，当$\alpha \le 1$时$d_f(\alpha) = (2 - \alpha) + (2 - 2\alpha)$，当$1 \le \alpha \le 2$时$d_f(\alpha) = 2 - \alpha$。其逆函数是：当$t \le 1$时$f^*(t) = 2 - t$；当$1 \le t \le 4$时$f^*(t) = \frac{4 - t}{3}$。

::: figure fig:hip-rearrangement {fig=n13-hip-rearrangement width=0.95}
一个具有两个峰的函数$f$及其重排$f^*$。在每个高度上，两个水平集长度相同。在高度$\frac12$时，这个和为$\frac32 + 1 = \frac52$。
:::

::: proposition prop:hip-rearrangement (重排规则) {lean="none: Mathlib has no rearrangement of functions"}
设$f, g$可测，$\alpha \ge 0$且$s, t > 0$。则有：

1. $f^*(t) > \alpha$当且仅当$d_f(\alpha) > t$。因此，$f$和$f^*$有相同的分布函数，且对$1 \le p \le \infty$，$\lVert f \rVert_p = \lVert f^* \rVert_{L^p(0, \infty)}$。
2. $\sup_{t > 0} t^{1/p} f^*(t) = \lVert f \rVert_{p,\infty}$对于$1 \le p < \infty$。
3. $(f + g)^*(s + t) \le f^*(s) + g^*(t)$.
4. $\int_X |f g| \, d\mu \le \int_0^\infty f^*(t) \, g^*(t) \, dt$.
:::

::: proof
1. 如果$\alpha_k$递减到$\alpha$，那么集合$\{ |f| > \alpha_k \}$递增到$\{ |f| > \alpha \}$。所以$d_f$是右连续的，并且是递减的。因此，$\{ \alpha \ge 0 : d_f(\alpha) \le t \}$为空集，或者是闭半直线$[f^*(t), \infty)$。这就证明了第一个结论。所以$\{ t : f^*(t) > \alpha \}$是区间$(0, d_f(\alpha))$，并且由层饼公式可知，范数相等。

2. 若$t < d_f(\alpha)$，则$t^{1/p} f^*(t) \ge \alpha t^{1/p}$，且$t \to d_f(\alpha)$给出“$\ge$”。若$\alpha < f^*(t)$，则$d_f(\alpha) > t$和$\alpha \, d_f(\alpha)^{1/p} \ge \alpha t^{1/p}$，且$\alpha \to f^*(t)$给出“$\le$”。

3. 设$a = f^*(s)$和$b = g^*(t)$均为有限值。集合$\{ |f + g| > a + b \}$包含于$\{ |f| > a \} \cup \{ |g| > b \}$中，因此它的测度至多为$s + t$。

4. 由托内利定理，$\int |fg| \, d\mu = \int_0^\infty \! \int_0^\infty \mu\big( \{ |f| > \alpha \} \cap \{ |g| > \beta \} \big) \, d\alpha \, d\beta$。被积函数至多为$\min(d_f(\alpha), d_g(\beta))$。这就是$\{ f^* > \alpha \} \cap \{ g^* > \beta \}$的长度，因为两个区间都从$0$开始。对$f^*$和$g^*$使用同样的公式，即可完成证明。
:::

由第1部分和第2部分可知，强范数和弱范数是$t^{1/p} f^*(t)$在测度$\frac{dt}{t}$下的两个范数。二者之间存在一个尺度关系。

::: definition def:hip-lorentz (洛伦兹空间) {lean="none: Mathlib has no Lorentz spaces"}
设$1 \le p < \infty$和$1 \le q \le \infty$。**洛伦兹空间**$L^{p,q}(\mu)$是满足下列条件的可测函数$f$的集合：
$$ \lVert f \rVert_{p,q} = \Big( \int_0^\infty \big( t^{1/p} f^*(t) \big)^q \, \frac{dt}{t} \Big)^{1/q} \quad (q < \infty) , \qquad \lVert f \rVert_{p,\infty} = \sup_{t > 0} t^{1/p} f^*(t) $$
是有限的。
:::

因此，$L^{p,p} = L^p$的范数相同，且$L^{p,\infty}$是弱$L^p$。

::: proposition prop:hip-lorentz (第二个指数) {lean="none: Mathlib has no Lorentz spaces"}
设 $1 \le p < \infty$。

1. 当$q < \infty$时，$\lVert 1_E \rVert_{p,q} = (\frac pq)^{1/q} \mu(E)^{1/p}$；并且$\lVert 1_E \rVert_{p,\infty} = \mu(E)^{1/p}$。
2. 如果 $1 \le q_1 < q_2 \le \infty$，那么 $\lVert f \rVert_{p,q_2} \le (\frac{q_1}{p})^{\frac{1}{q_1} - \frac{1}{q_2}} \lVert f \rVert_{p,q_1}$。所以 $L^{p,q_1} \subseteq L^{p,q_2}$。
3. $\lVert f + g \rVert_{p,q} \le 2^{1/p} \big( \lVert f \rVert_{p,q} + \lVert g \rVert_{p,q} \big)$.
:::

::: proof
1. 这里$f^* = 1_{(0, \mu(E))}$，且$\int_0^{\mu(E)} t^{q/p - 1} \, dt = \frac pq \mu(E)^{q/p}$。

2. 由于$f^*$是递减的，因而对每个$t > 0$，
$$ \big( t^{1/p} f^*(t) \big)^{q_1} = \frac{q_1}{p} \int_0^t \big( s^{1/p} f^*(t) \big)^{q_1} \frac{ds}{s} \le \frac{q_1}{p} \lVert f \rVert_{p,q_1}^{q_1} . $$
这是$q_2 = \infty$的情形。对于$q_2 < \infty$，我们写成$(t^{1/p} f^*)^{q_2} = (t^{1/p} f^*)^{q_2 - q_1} (t^{1/p} f^*)^{q_1}$，并用$\lVert f \rVert_{p,\infty}^{q_2 - q_1}$估计第一个因子。

3. 由@prop:hip-rearrangement的第3部分，$(f + g)^*(t) \le f^*(\frac t2) + g^*(\frac t2)$。我们在$L^q(\frac{dt}{t})$中使用闵可夫斯基不等式，并作代换$t = 2s$，从而得到因子$2^{1/p}$。
:::

第3部分多了一个因子。在$1 \le q \le p$时，三角不等式不需要这个因子也成立；但在$q > p$时，它可能不成立。所以一般地，$\lVert \cdot \rVert_{p,q}$只是一个拟范数。下面的证明避免了$L^{p,q}$中的无穷和。

::: example ex:hip-lorentz (仅在弱$L^p$中的幂函数)
在$\mathbb{R}^n$上令$f(x) = |x|^{-n/p}$。则$\{ |f| > \alpha \}$是半径为$\alpha^{-p/n}$的球，所以$d_f(\alpha) = \omega_n \alpha^{-p}$且$f^*(t) = (\omega_n / t)^{1/p}$。因此$t^{1/p} f^*(t) = \omega_n^{1/p}$，而$f$处于弱$L^p$中。但它不属于任何$L^{p,q}$与$q < \infty$的交集，因为$\int_0^\infty \frac{dt}{t} = \infty$。
:::

## 在指示函数上已知的算子

对于某些算子，我们只能对$T 1_E$进行估计。这足够吗？

::: definition def:hip-restricted (受限弱型) {lean="none: Mathlib has no notion of weak type on indicator functions"}
设$T$将$S(\mu)$线性映到$Y$上的可测函数空间。对于$1 \le p, q \le \infty$，如果对每个有限测度的集合$E$，都有$\lVert T 1_E \rVert_{q,\infty} \le M \mu(E)^{1/p}$，则称$T$是**受限弱型**$(p, q)$的算子，常数为$M$。
:::

弱型$(p, q)$蕴含受限弱型$(p, q)$，且常数相同。

::: theorem thm:hip-restricted (受限弱型的插值) {lean="none: new; Mathlib has no interpolation theorem for operators"}
设$\mu$和$\nu$是$\sigma$有限的。设$T$在$S(\mu)$上是线性的，它具有受限弱型$(p_0, q_0)$，常数为$M_0$；同时具有受限弱型$(p_1, q_1)$，常数为$M_1$，其中$1 \le p_0, p_1 \le \infty$、$1 < q_0, q_1 \le \infty$、$p_0 \ne p_1$、$q_0 \ne q_1$。对于$0 < \theta < 1$，按@eq:hip-theta中的方式取$p$和$q$，并假设$p \le q$。那么存在一个只依赖于$p_0, q_0, p_1, q_1$和$\theta$的常数$C$，使得
$$ \lVert Tf \rVert_q \le C M_0^{1-\theta} M_1^{\theta} \lVert f \rVert_p \qquad (f \in S(\mu)) . $$
所以$T$恰好可以延拓为从$L^p(\mu)$到$L^q(\nu)$的有界算子。
:::

证明把$f$和一个检验函数都切成若干块，每块都接近于指示函数乘以某个倍数。每一对小块都有两个上界。应用 Schur 检验，把其中较好的上界相加。

::: proof
因为$p_0 \ne p_1$且$q_0 \ne q_1$，所以$1 < p < \infty$且$1 < q < \infty$。如果某个$M_j$为$0$，则假设对任意常数$\varepsilon > 0$都成立；在估计中取$\varepsilon \to 0$时得到$Tf = 0$。因此可以假设$M_0, M_1 > 0$。

*第1步：两个指示函数。* 设$E$和$F$的测度都有限。由@prop:hip-rearrangement的第4部分和第2部分，并取$1_F^* = 1_{(0, \nu(F))}$，
$$ \int_F |T 1_E| \, d\nu \le \int_0^{\nu(F)} (T 1_E)^*(t) \, dt \le M_j \mu(E)^{1/p_j} \int_0^{\nu(F)} t^{-1/q_j} \, dt = K_j \, \mu(E)^{1/p_j} \nu(F)^{1/q_j'} , $$
其中$K_j = q_j' M_j$。最后一个积分有限，因为$q_j > 1$。所以对每个$f \in S(\mu)$，$Tf$在每个有限测度集合上都可积。

*第二步：$0$与$1$之间的函数。* 设$\varphi$为简单函数，满足$0 \le \varphi \le 1$，且在$E$之外有$\varphi = 0$；设$\psi$对$F$同样如此。若$0 = c_0 < c_1 < \dots < c_m \le 1$取$0$，且$\varphi$的取值满足，则$\varphi = \sum_i (c_i - c_{i-1}) 1_{\{\varphi \ge c_i\}}$成立。系数之和至多为$1$。$\psi$也同样成立。由线性和第一步，$\big| \int_Y (T\varphi) \psi \, d\nu \big| \le K_j \, \mu(E)^{1/p_j} \nu(F)^{1/q_j'}$对$j = 0, 1$成立。

*第3步：分块。* 设$f \in S(\mu)$，其中$f \ge 0$。对$k \in \mathbb{Z}$，令$E_k = \{ f^*(2^{k+1}) < f \le f^*(2^k) \}$。按$f^*$的定义，$\mu(E_k) \le d_f(f^*(2^{k+1})) \le 2^{k+1}$。函数$f^*$在$t = 0$附近为$\lVert f \rVert_\infty$，而对$t \ge \mu\{ f \ne 0 \}$等于$0$。所以只有有限多个$E_k$非空，并且几乎处处有$f = \sum_k f^*(2^k) \, \varphi_k$，其中$0 \le \varphi_k \le 1_{E_k}$是简单函数。令$a_k = 2^{k/p} f^*(2^k)$。由于$f^*$递减，有$2^{k-1} f^*(2^k)^p \le \int_{2^{k-1}}^{2^k} (f^*)^p \, dt$；对$k$求和得$\lVert a \rVert_{\ell^p} \le 2^{1/p} \lVert f \rVert_p$。同样，把$h \in S(\nu)$、$h \ge 0$写成$h = \sum_l h^*(2^l) \psi_l$，且$b_l = 2^{l/q'} h^*(2^l)$满足$\lVert b \rVert_{\ell^{q'}} \le 2^{1/q'} \lVert h \rVert_{q'}$。

*第4步：核。* 由第2步，取$L_j = 2^{1/p_j + 1/q_j'} K_j$，
$$ \Big| \int_Y (Tf) \, h \, d\nu \Big| \le \sum_{k, l} a_k b_l N(k, l) , \qquad N(k, l) = \min_{j = 0, 1} L_j \, 2^{k (\frac{1}{p_j} - \frac1p) + l (\frac{1}{q_j'} - \frac{1}{q'})} . $$
设$a = \frac{1}{p_0} - \frac{1}{p_1}$，$b = \frac{1}{q_1} - \frac{1}{q_0}$，$w = ak + bl$。由@eq:hip-theta，对$j = 0$指数为$\theta w$，对$j = 1$指数为$-(1 - \theta) w$。选取实数$w_0$使$2^{w_0} = L_1 / L_0$。当$w = w_0$时，最小值中的两个数都等于$L = L_0^{1-\theta} L_1^\theta$。所以$N(k, l) \le L \, 2^{-\eta |ak + bl - w_0|}$，其中$\eta = \min(\theta, 1 - \theta)$。这里$a$和$b$都不是$0$。固定$l$时，$ak + bl - w_0$中满足$k \in \mathbb{Z}$的各数两两相距$|a|$，因此$\sum_k N(k, l) \le L D_a$，其中$D_a = 2 / (1 - 2^{-\eta |a|})$。固定$k$时，对$l$求和至多为$L D_b$。

*第5步：求和。* 由@prop:hip-schur（取计数测度）与$u = v = 1$，矩阵$N$在$\ell^p$上的范数至多为$LD$，其中$D = \max(D_a, D_b)$。所以双重和至多为$L D \lVert a \rVert_{\ell^p} \lVert b \rVert_{\ell^{p'}}$。由于$p \le q$，有$q' \le p'$和$\lVert b \rVert_{\ell^{p'}} \le \lVert b \rVert_{\ell^{q'}}$。合并得
$$ \Big| \int_Y (Tf) \, h \, d\nu \Big| \le 2^{1/p + 1/q'} L D \, \lVert f \rVert_p \lVert h \rVert_{q'} \qquad (f, h \ge 0) . $$
复值的$f \in S(\mu)$是四个这类函数的组合，系数为$1, -1, i, -i$，且每个的范数都不更大。$h$也同样如此。这至多付出因子$16$。现在@lem:hip-converse给出带$C = 16 \cdot 4^{1/p + 1/q'} D \, (q_0')^{1-\theta} (q_1')^{\theta}$的界。由于$S(\mu)$在$L^p(\mu)$中稠密，延拓随之成立。
:::

若$T$也是某个$L^r(\mu)$（$r < \infty$）上的有界算子，则其延拓在$L^p \cap L^r$上与它一致（@rem:hip-extension）。当$q_j = 1$时，函数$T 1_E$未必可积，第1步失效。由@ex:hip-limits可见，条件$q_0 \ne q_1$和$p \le q$是必需的。

::: check chk:hip-lorentz
1. 在直线上设$f = 3 \cdot 1_{[0, 1]} + 1_{[5, 7]}$。求$f^*$、$\lVert f \rVert_{1,\infty}$和$\lVert f \rVert_1$。
2. 当$q$取何值时，函数$x^{-1/2} 1_{(0,1)}(x)$属于$L^{2,q}(0, \infty)$？
3. 一个线性算子是受限弱型 $(2, 2)$ 和 $(4, 4)$。它在 $L^p$ 上有界当且仅当是 $p$？
:::

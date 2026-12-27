---
title: 奇异积分
---

设$T$是一个卡尔德龙-齐格蒙德算子，具常数$A$和$\delta$，核为$K$（@def:hcz-operator），例如希尔伯特变换。当$w \in A_p$时，$T$在$L^p(w)$上是否有界？@thm:hcz-weak的证明中各部分在测度$dx$下均值为零，而在测度$w \, dx$下并非如此。因此，Coifman 和 Fefferman 改为比较$T$与$M$。他们在测度为$dx$的小立方体上进行论证，再由@eq:hwt-a-infinity把结果过渡到测度$w \, dx$。

## 好 lambda 不等式

我们研究最大截断算子 $T^* f = \sup_{\varepsilon > 0} |T_\varepsilon f|$，其中 $T_\varepsilon f(x) = \int_{|x - y| > \varepsilon} K(x, y) f(y) \, dy$（@eq:hcz-maximal-truncation）。@fig:hwt-good-lambda展示了引理中的集合。

::: lemma lem:hwt-coifman-fefferman (科伊夫曼–费弗曼) {lean="none: new; Mathlib has neither singular integrals nor classes of weights"}
设$w$是$A_\infty$权重，在@eq:hwt-a-infinity中满足$D \ge 1$和$\theta > 0$。存在仅依赖于$n$和$\delta$的常数$C_0$，使得对所有$f \in L^1(\mathbb{R}^n)$、$\alpha > 0$和$\gamma > 0$成立。
$$ w(\{T^* f > 2\alpha, \ Mf \le \gamma \alpha\}) \le D \, (C_0 A \gamma)^\theta \, w(\{T^* f > \alpha\}) . $$ {#eq:hwt-good-lambda}
:::

::: figure fig:hwt-good-lambda {fig=n13-hwt-good-lambda width=0.95}
希尔伯特变换在直线上的集合@eq:hwt-good-lambda，以及$f = 1$在$[-1, -\frac12]$和$[\frac12, \frac32]$（灰色块）上的集合；还有$\alpha = 0.3$和$\gamma = 2$。曲线是$H^* f$。其下方的条形表示$\{H^* f > \alpha\}$、$\{H^* f > 2 \alpha\}$，以及第二个集合中满足$Mf \le \gamma \alpha$的部分。它们的长度分别是$2.76$、$0.93$和$0.54$。
:::

想法是把$U = \{T^* f > \alpha\}$分成若干立方体$Q$，每个都靠近某个点$z \notin U$。远离$Q$的那部分$f$，在$Q$上的$T^* f$与在$z$处几乎相同，并且至多是$\alpha$。所以$T^* f > 2\alpha$来自$f$靠近$Q$的部分。这部分在$L^1$中小，因为$Mf \le \gamma \alpha$在$Q$的某处成立。

::: proof
*集合$U$。* 对$f \in L^1$，函数$T_\varepsilon f$是连续的。事实上，当$x' \to x$时，由@def:hcz-kernel的条件 3 得$K(x', y) \to K(x, y)$，其中$y \ne x$。被积函数由$A \varepsilon^{-n} |f|$控制，且$|x' - y| > \varepsilon$的指示函数在$|x - y| \ne \varepsilon$时收敛。因此可用控制收敛定理。于是$U$作为开集的并是开集。由@eq:hcz-maximal-bounds得$|U| \le \frac{C A}{\alpha} \lVert f \rVert_1 < \infty$。

*立方体。* 设$Q_1, Q_2, \dots$是满足$3 \bar Q \subset U$的极大二进立方体$Q$。它们存在，因为$|U| < \infty$；它们两两不交，其并为$U$，因为$U$是开集。对$j$和@eq:hwt-a-infinity求和后，只需对每个$Q = Q_j$证明。
$$ |\{x \in Q : T^* f(x) > 2 \alpha, \ Mf(x) \le \gamma \alpha\}| \le C_0 A \gamma \, |Q| . $$ {#eq:hwt-local-lambda}
不妨设左边的集合含有点$x_0$。也不妨设$C_0 A \gamma < 1$，因为$D \ge 1$，否则两个界都是平凡的。

一个位于 $U$ 外的点。设 $\ell = \ell(Q)$。$Q$ 的父节点 $P$ 有一条边 $2 \ell$，且 $3 \bar P$ 包含点 $z \notin U$。因此 $T^* f(z) \le \alpha$。设 $\rho = 4 \sqrt n \, \ell$。那么对所有的 $x \in Q$，都有 $|x - z| \le \rho$ 和 $|x - x_0| \le \rho$。设 $f_1 = f 1_{B_{3\rho}(z)}$ 和 $f_2 = f - f_1$。

*近处部分。* 由于$B_{3\rho}(z) \subseteq B_{4\rho}(x_0)$，我们有$\lVert f_1 \rVert_1 \le \omega_n (4\rho)^n \, Mf(x_0) \le C \gamma \alpha \, |Q|$。因此@eq:hcz-maximal-bounds给出
$$ \big|\big\{ T^* f_1 > \tfrac\alpha2 \big\}\big| \le \frac{2 C A}{\alpha} \lVert f_1 \rVert_1 \le C A \gamma \, |Q| . $$ {#eq:hwt-near}

*远端部分。* 我们断言，存在一个仅依赖于 $n$ 和 $\delta$ 的常数 $C_1$，
$$ T^* f_2(x) \le T^* f(z) + C_1 A \, Mf(x_0) \qquad (x \in Q) . $$ {#eq:hwt-far}
设 $\varepsilon > 0$ 和 $\varepsilon' = \max(\varepsilon, 3 \rho)$。则 $T_\varepsilon f_2(x)$ 是 $K(x, y) f(y)$ 在 $G = \{|x - y| > \varepsilon, \ |y - z| \ge 3 \rho\}$ 上的积分。我们把它与 $T_{\varepsilon'} f(z)$（即 $K(z, y) f(y)$ 在 $G' = \{|y - z| > \varepsilon'\}$ 上的积分）作比较。

在$G \cap G'$上，我们有$|y - z| \ge 3 \rho > 2 |x - z|$。因此由条件3可知，核函数之差至多为$A \rho^\delta |y - z|^{-n-\delta}$。我们把$\{|y - z| \ge 3\rho\}$分成壳层$3 \cdot 2^i \rho \le |y - z| < 3 \cdot 2^{i+1} \rho$，其中$i \ge 0$。每个壳层都包含在球$B_{2^{i+3} \rho}(x_0)$内。所以$A \rho^\delta |y - z|^{-n-\delta} |f(y)|$的积分至多为
$$ \sum_{i=0}^\infty \frac{A \rho^\delta}{(2^i \rho)^{n + \delta}} \, \omega_n (2^{i+3} \rho)^n \, Mf(x_0) = 8^n \omega_n A \, Mf(x_0) \sum_{i=0}^\infty 2^{-i\delta} . $$

还需处理只属于集合$G$和$G'$中一个集合的点$y$。若$\varepsilon < 2 \rho$，则由$|y - z| \ge 3 \rho$得$|x - y| \ge 2 \rho > \varepsilon$。因此$G$与$G'$只相差一个球面，即一个零测集。设$\varepsilon \ge 2 \rho$。对于$y \in G' \setminus G$，有$|y - z| > \varepsilon$和$|y - z| \le |x - y| + \rho \le \frac32 \varepsilon$。对于$y \in G \setminus G'$，有$|y - z| \ge |x - y| - \rho > \frac12 \varepsilon$和$|y - z| \le \varepsilon' \le \frac32 \varepsilon$。两种情况都有$|y - z| \ge 3 \rho$，所以$|x - y| \ge \frac23 |y - z| \ge \frac13 \varepsilon$。由条件1可知，核的绝对值至多为$A \big( \frac3\varepsilon \big)^n$。这些点位于$B_{2 \varepsilon}(x_0)$内。因此它们的贡献至多为$6^n \omega_n A \, Mf(x_0)$。

综合起来，得 $|T_\varepsilon f_2(x)| \le |T_{\varepsilon'} f(z)| + C_1 A \, Mf(x_0)$。对 $\varepsilon$ 取上确界，得 @eq:hwt-far。

*结尾。* 式@eq:hwt-far的右边至多为$\alpha + C_1 A \gamma \alpha$。令$C_0 \ge 2 C_1$。则$C_1 A \gamma < \frac12$，且在$Q$上$T^* f_2 \le \frac32 \alpha$。因此，$T^* f(x) > 2 \alpha$蕴含$T^* f_1(x) > \frac\alpha2$；而只要$C_0$不小于该处的常数，@eq:hwt-near就给出@eq:hwt-local-lambda。
:::

## 奇异积分的界

::: theorem thm:hwt-singular (带权奇异积分) {lean="none: new; Mathlib has neither singular integrals nor classes of weights"}
设$T$是Calderón-Zygmund算子，常数为$A$和$\delta$。设$1 < p < \infty$且$w \in A_p$。存在常数$C$，只依赖于$n$、$p$、$\delta$、$A$和$[w]_{A_p}$的上界，使得对所有有界且具有紧支集的$f$，有
$$ \lVert T^* f \rVert_{L^p(w)} \le C \lVert f \rVert_{L^p(w)} , \qquad \lVert Tf \rVert_{L^p(w)} \le C \lVert f \rVert_{L^p(w)} . $$ {#eq:hwt-singular}
所以$T$在$L^p(w)$上恰有一个连续延拓。它在$L^p(w) \cap L^2(\mathbb{R}^n)$上与$T$一致。
:::

::: proof
设$f$有界，且在$B_R(0)$外$f = 0$。

*有限积分。* 当$|x| \ge 2R$且$|y| < R$时，有$\frac12 |x| \le |x - y| < 2 |x|$。所以在那里$T^* f(x) \le A \big( \frac{2}{|x|} \big)^n \lVert f \rVert_1$且$Mf(x) \ge \frac{\lVert f \rVert_1}{\omega_n (2 |x|)^n}$，从而$T^* f \le 4^n \omega_n A \, Mf$。对$N > 0$，令$I_N = \int_0^N p \, \alpha^{p-1} \, w(\{T^* f > \alpha\}) \, d\alpha$。该集合在$B_{2R}(0)$内的部分贡献至多为$N^p \, w(B_{2R}(0)) < \infty$，在外面的部分贡献至多为$(4^n \omega_n A)^p \int (Mf)^p \, w \, dx$，由@thm:hwt-muckenhoupt知其为有限值。所以$I_N < \infty$。

*吸收。* 集合$\{T^* f > 2\alpha\}$包含在集合@eq:hwt-good-lambda与$\{Mf > \gamma \alpha\}$的并集中。我们乘以$p \alpha^{p-1}$，并在$(0, N)$上积分。左边代入$2 \alpha$：
$$ 2^{-p} I_{2N} \le D \, (C_0 A \gamma)^\theta I_N + \gamma^{-p} \int (Mf)^p \, w \, dx . $$
选取$\gamma$，使$D (C_0 A \gamma)^\theta = 2^{-p-1}$。由于$I_N \le I_{2N} < \infty$，我们可以相减得到$I_{2N} \le 2^{p+1} \gamma^{-p} \int (Mf)^p \, w \, dx$。令$N \to \infty$。由@eq:hmx-layer-cake和@thm:hwt-muckenhoupt
$$ \int (T^* f)^p \, w \, dx \le 2^{p+1} \gamma^{-p} \int (Mf)^p \, w \, dx \le C \int |f|^p \, w \, dx . $$ {#eq:hwt-t-by-m}

从$T^*$到$T$。我们证明几乎处处
$$ |Tf| \le T^* f + C A \, Mf + 2^{n/2} A \, |f| . $$ {#eq:hwt-t-by-truncation}
固定 $x$ 和 $\varepsilon > 0$，令 $f_1 = f 1_{B_\varepsilon(x)}$ 和 $f_2 = f - f_1$。由 @prop:hcz-kernel-formula，得 $Tf_2(y) = \int K(y, u) f_2(u) \, du$ 几乎处处成立于 $y \in B_{\varepsilon/2}(x)$。对 $|y - x| < \frac\varepsilon2$ 的条件3以及壳层上的求和，如同前一证明，可得 $|Tf_2(y) - T_\varepsilon f(x)| \le C A \, Mf(x)$。因此，$|Tf(y)| \le T^* f(x) + C A \, Mf(x) + |Tf_1(y)|$ 几乎处处成立于 $y \in B_{\varepsilon/2}(x)$。我们对这个球取平均。由柯西-施瓦茨不等式及 $T$ 在 $L^2$ 上的界，可知 $|Tf_1|$ 的平均值至多为 $\big( \frac{1}{|B_{\varepsilon/2}|} \int |Tf_1|^2 \, dy \big)^{1/2} \le 2^{n/2} A \, \big( \frac{1}{|B_\varepsilon|} \int_{B_\varepsilon(x)} |f|^2 \, dy \big)^{1/2}$。令 $\varepsilon \to 0$。由 $|Tf|$ 和 $|f|^2$ 的勒贝格微分定理（@thm:ldiff-lebesgue-differentiation）得，@eq:hwt-t-by-truncation 几乎处处成立于 $x$。由于 $|f| \le Mf$ 几乎处处成立，故 @eq:hwt-singular 成立。

*扩展。* 设 $f \in L^p(w)$，且设 $g_i = f$，其中 $|x| \le i$ 和 $|f(x)| \le i$，其余部分为 $g_i = 0$。由控制收敛定理得 $g_i \to f$在 $L^p(w)$中成立。因此，有界紧支函数是稠密的，线性算子 $T$ 恰好有一个连续延拓 $\tilde T$。若也满足 $f \in L^2$，则 $g_i \to f$在 $L^2$中成立。所以 $Tg_i \to \tilde T f$在 $L^p(w)$中成立，且 $Tg_i \to Tf$在 $L^2$中成立。子列几乎处处收敛，且 $w \, dx$与 $dx$具有相同的零测集。因此，$\tilde T f = Tf$几乎处处成立。
:::

@eq:hwt-t-by-m的第一个不等式对每个$A_\infty$权重成立。

对于希尔伯特变换，条件$A_p$也是必要的。

::: proposition prop:hwt-necessary (希尔伯特变换的必要性) {lean="none: new; Mathlib has no Hilbert transform"}
设$1 < p < \infty$，设$w$为$\mathbb{R}$上的权函数，且对所有有界$f$，其支撑集为紧集成立$\int |Hf|^p \, w \, dx \le B^p \int |f|^p \, w \, dx$。则$w \in A_p$满足$[w]_{A_p} \le (2\pi B)^{2p}$。
:::

证明见@exr:hwt-necessary。如果$f \ge 0$在区间$I$外为零，那么核在邻近区间$J$上同号，因此$|Hf|$在该区间上至少是$f_I$的某个倍数。关于里斯变换，请参见@exr:hwt-riesz。

::: check chk:hwt-singular
1. 为什么我们对$T^*$而不是对$T$证明@eq:hwt-good-lambda？
2. 在@thm:hwt-singular的证明中，哪里用到了$w \in A_p$？哪里只用$w \in A_\infty$就够了？
3. $H$在$L^2(|x| \, dx)$上有界吗？
:::
